---
name: flintbay-mcp
description: Discover, validate and connect Flintbay widgets safely over MCP.
---

# Flintbay MCP agent guide

Connect using the [quickstart](quickstart.md). Confirm the target workspace with
`list_workspaces()` and `set_active_workspace(workspace_id)`. Ask before changes; never
send a command to real hardware without explicit authorization.

## Discover and validate

Call `list_widget_catalogue(compact=true, include_dependents=false)` to get workspace
type status, versions, metadata and port names, directions and types without full
manifests. Call `get_widget_type_info(widget_type="WButton", version="1.0.0")`
for the exact installed manifest and examples. Both require workspace `page:view`.
These catalogue tools require a release that includes the widget SDK; older images may
not provide them.

The [WButton manifest](examples/wbutton-manifest-v1.json) is an exact copy of core
`contracts/widget/examples/wbutton-manifest-v1.json`. The
[instance](examples/wbutton-instance-v1.json) mirrors the core validation test fixture.
Pass the loaded JSON objects to:

```text
validate_widget_package(kind="manifest", document=<WButton manifest object>)
validate_widget_package(kind="instance", document=<instance object>, manifest=<WButton manifest object>)
```

Expected: valid with no issues. The instance is a package validation document, not the
`create_widget` request body. To place it on a page, use `create_widget(page_id=<page ID>,
widget_type="WButton", name="start", x=10, y=10, param_json={"button":{"label":"Start"}})`.
Expect a widget object with an ID and component `WButton`.

## Template composition

The [Climate template](examples/climate-template-v1.json) mirrors core
`contracts/widget/examples/climate-template-v1.json`: SDK `^1.2.0`, a safe HTML/SVG
template, ports and sample values. Call `validate_widget_package(kind="declarative",
document=<Climate template object>)`. Expected: structural/lexical validation succeeds
with `cel_compiled: false`; **preview in the browser** to compile CEL, since the server
does not compile it. Preview should show 22.0 °C, 49%, and the online indicator for the
provided sample. Installation is a write: after approval, get the current catalogue
generation and call `install_widget_package(manifest=<Climate template object>,
expected_generation=<generation>)`. On 409 refresh the catalogue; do not blindly retry.
Templates are data, not author JavaScript; no images or external URLs. Check client and
server release support first. Custom Climate port binding is not yet verified; use a
built-in widget for the connection below.

## Bind a built-in gauge

On a page, create `WGauge` named `temperature_gauge`. Choose a saved endpoint receiving
an object like `{"temperature":22}`. Use `get_endpoint_last_payload` or
`check_connection_data(widget_id=<gauge ID>, port="value", endpoint_id=<endpoint ID>,
direction="in", payload_path="temperature")`; expect `resolved` and the value 22 when
the sample is present. Preview with `preview_connection` using the same arguments; only
apply an appliable plan, after approval, with `connect_widget_port` and the same arguments.
Expected: created IDs and activation `active` or `degraded`; `degraded` means saved but
not yet active. Repeating the identical call is idempotent. No sample, missing path or
type mismatch is not success: inspect the endpoint and fix the plan first.
