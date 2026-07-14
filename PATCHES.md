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

## Verified
- `python3 -c "import py_compile; py_compile.compile('terradev_mcp.py', doraise=True)"` — clean.
- Real MCP handshake via the `mcp` Python SDK: `initialize` + `tools/list` succeeds;
  server reports **"Loaded 192 tools successfully"** (exposed as 35 compressed namespace
  tools by the bundled optimizer) and stays alive.
- Registered in Claude Code at **user scope** and shows **✔ Connected**:
  `claude mcp add -s user terradev -- python3 /Users/nick/terradev-mcp/terradev_mcp.py`

## Not covered (out of scope)
Getting the server to *run and connect* is done. Actually *provisioning GPUs* still needs
the backend the tools shell out to — the `terradev` CLI (`pip install terradev-cli`) and
provider keys such as `TERRADEV_RUNPOD_KEY`. The server logs warnings about these at
startup; that's expected until they're configured.

## Maintenance
If upstream republishes a fixed version, diff it against this fork before adopting. To
re-point Claude Code elsewhere: `claude mcp remove terradev -s user` then re-add.
