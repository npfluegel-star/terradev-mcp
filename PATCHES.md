# terradev-mcp — local fork with upstream fixes

This is a vendored, version-controlled fork of the npm package **`terradev-mcp`**,
repaired because **every published version (2.0.3–2.0.8) crashes at startup** and cannot
complete an MCP handshake. The upstream GitHub repo (`github.com/theoddden/terradev-mcp`)
is private/404, so this fork is the only working source.

Baseline = pristine **2.0.8** (the latest, 192-tool release). Each fix below is a
separate commit on top of that baseline.

## Per-version failure survey (as published)

| Version | Startup failure |
|---|---|
| 2.0.8, 2.0.7 | `SyntaxError` — file won't parse (see Fix 1) |
| 2.0.6, 2.0.5 | `NameError: name 'false' is not defined` (see Fix 2) |
| 2.0.4, 2.0.3 | `AttributeError: 'NoneType'.prompts_changed` (see Fix 3) |

## Fixes applied

### 1. `SyntaxError` — incomplete concurrency wrapper in `handle_call_tool`
2.0.7/2.0.8 wrapped the tool handlers in `async with _request_semaphore: try: …
finally: _concurrent_requests -= 1`. On the small sibling `handle_list_tools` this was
done correctly. On the ~3,500-line `handle_call_tool`, only the first ~8 lines were
re-indented into the `try`; the rest of the body stayed at the old indentation and the
`finally:` was never added — so Python hit a dedented statement where it expected the
`try`'s `except`/`finally`.
**Fix:** re-indent the whole `handle_call_tool` body into the `try` and add the missing
`finally: _concurrent_requests -= 1`, mirroring `handle_list_tools`.

### 2. `NameError: false` — JS literal in a Python schema
`skip_preflight`'s tool schema used JavaScript `false` (`"default": false`) where Python
needs `False`.
**Fix:** change the single bare `false` **NAME token** to `False`, done via a Python
`tokenize` pass so the 14 other `true`/`false`/`null` occurrences — all inside embedded
**Terraform HCL string literals** (`sensitive = true`, `default = null`, …) — are left
untouched. A plain text find-replace here would corrupt the generated Terraform.

### 3. `AttributeError: 'NoneType'.prompts_changed` — bad stdio startup
`run_stdio()` called `server.get_capabilities(notification_options=None, …)`, but the SDK
dereferences `notification_options.prompts_changed`. The SSE path already passed
`NotificationOptions()` correctly.
**Fix:** pass `NotificationOptions()` in the stdio path too.

### 4. Interactive onboarding wizard blocks non-interactive tool calls
On first run the `terradev` CLI launches an interactive provider-setup wizard
(`Ready to set up your cloud providers? [Y/n]`) that writes `~/.terradev/credentials.json`.
An MCP server invokes the CLI with piped stdin and can never answer it, so every tool
call would hang or abort.
**Fix:** `execute_terradev_command` always passes the CLI's global `--skip-onboarding`
flag. Read-only/public tools (e.g. `quote_gpu`) then work with no keys; key-gated ops
fail with a clear message instead of hanging.

### 5. Stale handler signatures vs the installed `mcp` SDK
`handle_call_tool`, `handle_read_resource`, and `handle_get_prompt` were written for the
**pre-1.0** low-level API (`handler(request)`), but the installed `mcp` (1.27.2, satisfying
the loose `mcp>=1.0.0` pin) invokes them as `handler(name, arguments)` /`handler(uri)` /
`handler(name, arguments)`. `list_tools`/`initialize` worked; tool *calls* raised
`handle_call_tool() takes 1 positional argument but 2 were given`.
**Fix:** update all three signatures to the 1.x convention.

### 6. `UnboundLocalError: optimizer` on every tool call
`handle_call_tool` uses the module-global `optimizer` (an `MCPOptimizer`) at its top, but
the `egress`/`cost` branches locally assign `optimizer = EgressOptimizer()/CostOptimizer()`.
That makes Python treat `optimizer` as a function-local everywhere, so the top-of-function
`optimizer.expand_call(...)` raised `UnboundLocalError` on *every* call.
**Fix:** rename the shadowing locals to `egress_optimizer` / `cost_optimizer` (using
`global` would be wrong — the branches would clobber the shared optimizer).

## Runtime dependency
The tools shell out to the **`terradev` CLI** (`pip install terradev-cli`, installed into
the same Python that runs the server — currently pins to 5.1.5 on Python 3.14). Without it,
every tool returns "terradev CLI not found". Provider **API keys** (e.g. `TERRADEV_RUNPOD_KEY`,
Lambda, Vast, AWS…) are needed for provisioning and for most providers' quotes; a few
providers (e.g. Crusoe) expose public pricing that works key-free. Optional: `pip install
boto3` to include AWS in quotes.

## Verified
- `python3 -c "import py_compile; py_compile.compile('terradev_mcp.py', doraise=True)"` — clean.
- Real MCP handshake via the `mcp` Python SDK: `initialize` + `tools/list` succeeds;
  server reports **"Loaded 192 tools successfully"** (exposed as 35 compressed namespace
  tools by the bundled optimizer) and stays alive.
- **Real tool call end-to-end:** `quote_gpu {gpu_type: H100}` through the MCP server returns
  live pricing (Crusoe $2.85/hr), `isError: False` — key-free.
- Registered in Claude Code at **user scope** and shows **✔ Connected**:
  `claude mcp add -s user terradev -- python3 /Users/nick/terradev-mcp/terradev_mcp.py`

## Not covered (out of scope)
Getting the server to *run and connect* is done. Actually *provisioning GPUs* still needs
the backend the tools shell out to — the `terradev` CLI (`pip install terradev-cli`) and
provider keys such as `TERRADEV_RUNPOD_KEY`. The server logs warnings about these at
startup; that's expected until they're configured.

## Known limitations — wrapper↔CLI version drift (NOT yet fixed)
A parallel read-only smoke test across the tool branches found that this 2.0.8-era wrapper
was written against an **older `terradev-cli`** and calls internals that don't exist in the
installed 5.x CLI:
- `price action=trends|spot_risk` → imports `terradev_cli.core.price_intelligence.PriceIntelligence` — **class missing**.
- `cost action=analyze|optimize_recommend` → imports `terradev_cli.core.cost_optimizer.CostOptimizer` — **module gone**.
- `egress` → imports `terradev_cli.core.egress_optimizer.EgressOptimizer` — **class missing**.
- `price action=intel` → runs `terradev analytics --price-intel` — **flag doesn't exist** in 5.x.

Each branch **catches the ImportError and mislabels it "❌ terradev CLI not found"**, which is
misleading (the CLI is installed and working). Proven working key-free: `quote_gpu`,
`price action=discovery`, `status`, `active_context`. Provisioning + key-gated providers +
`hf` need API keys.

**Fix options (undecided):** pin `terradev-cli` to the ~2.x version this wrapper targeted
(may fix a whole class at once, but risks the working quote path / py3.14 install), or fix
each drifted branch against the 5.x API. At minimum, the "CLI not found" except-handlers
should stop masking `ImportError` as a missing-CLI error.

## Maintenance
If upstream republishes a fixed version, diff it against this fork before adopting. To
re-point Claude Code elsewhere: `claude mcp remove terradev -s user` then re-add.
