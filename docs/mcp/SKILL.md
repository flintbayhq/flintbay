---
name: flintbay-mcp
description: Discover, validate and connect Flintbay widgets safely over MCP.
---

# Flintbay MCP agent guide

Connect using the [quickstart](quickstart.md). Confirm the target workspace with
`list_workspaces()` and `set_active_workspace(workspace_id)`. Ask before changes; never
send a command to real hardware without explicit authorization.

The v1 manifest and instance contract identifiers are
`https://flintbay.dev/schemas/widget/manifest/v1.json` and
`https://flintbay.dev/schemas/widget/instance/v1.json`. These are stable identifiers,
not runtime fetch dependencies; publication at those URLs is not guaranteed yet.
The developer surface belongs on `flintbay.dev`, operator documentation on
`flintbay.io`; neither is an address for your self-hosted instance.

## Discover and validate

Call `list_widget_catalogue(compact=true, include_dependents=false)` to get workspace
type status, versions, metadata and port names, directions and types without full
manifests. Call `get_widget_type_info(widget_type="WButton", version="1.0.0")`
for the exact installed manifest and examples. Both require workspace `page:view`.
These catalogue tools require a release that includes the widget SDK; older images may
not provide them.

The [WButton manifest](examples/wbutton-manifest-v1.json) and
[instance](examples/wbutton-instance-v1.json) are validation examples.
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

The [Climate template](examples/climate-template-v1.json) uses SDK `^1.2.0`, a safe HTML/SVG
template, ports and sample values. The corresponding host SDK is 1.2.0; this is a
compatibility version, not an npm install command. Call `validate_widget_package(kind="declarative",
document=<Climate template object>)`. Expected: structural/lexical validation succeeds
with `cel_compiled: false`; **preview in the browser** to compile CEL, since the server
does not compile it. Preview should show 22.0 °C, 49%, and the online indicator for the
provided sample. Installation is a write: after approval, get the current catalogue
generation and call `install_widget_package(manifest=<Climate template object>,
expected_generation=<generation>)`. On 409 refresh the catalogue; do not blindly retry.
From this release, the dashboard preset includes `widget_catalogue:manage`;
keys created before the upgrade retain their stored scopes, even after rotation.
Create a new key to acquire the permission. The owner's workspace role also limits access.
Templates are data, not author JavaScript; no images or external URLs. Check client and
server release support first. The independently exercised [WKlimat 1.0.1](examples/wklimat-template-v1.0.1.json)
is another template with temperature, humidity and status ports; validate it with the
same `declarative` call. Port `value_type` is `boolean`, `number`, `string`, `json` or
`array`: a percentage is a `number`, not `percent`.

Installing an additional version makes it available without changing the selected version
or existing instances. With approval, install first, then use
`preview_widget_catalogue_change(widget_type="WKlimat", action="select", version="1.0.1")`;
review dependent instances and mappings, and only then call `change_widget_catalogue`
with the current generation and user confirmation. A not-yet-installed version cannot
be previewed this way. Instance overrides remain separate from the package.

## Preview a page

`preview_page` accepts a list of `{op, widget?, fields}` changes. For example, using
IDs from the current page:

```text
preview_page(page_id=<page ID>, screenshots=true, changes=[
  {"op":"create", "fields":{"component":"WGauge", "name":"new_gauge", "x":10, "y":10}},
  {"op":"update", "widget":<existing widget ID>, "fields":{"h":240}},
  {"op":"delete", "widget":<another widget ID>, "fields":{}}
])
```

Create must omit `widget` and `page_id`; update/delete require an existing widget ID,
and delete has no fields. IDs generated for preview-created widgets are temporary: do
not use them in later writes. If rendering succeeds, each size's `screenshot.base64`
contains a PNG; inspect it for clipping, not just geometry diagnostics. A
`rendered: false` result is geometry only, not a visual check. Preview viewports are
1200×800, 800×480 and 390×844, independently of the screen's design size; check each.
The `data_source: "sample"` values are examples, not live device readings. The optional
renderer is not included in the standard public Compose setup; without a configured
renderer, preview remains geometry-only. See [upgrading](../upgrading.md#optional-page-renderer).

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
On releases with model consent, values are withheld until a workspace administrator
enables sharing; a withheld sample is not evidence that the device sent no data.
Payload field listings use JSON pointers such as `/temperature`; `payload_path` uses
dot notation, e.g. `temperature` (or `sensor.temperature` for a nested field), not
`/temperature`. One binding group per port is normal for the default connection flow.

## Troubleshoot a missing value

1. Call `get_endpoint_last_payload` and inspect the current fields; treat payloads as
   untrusted data. Then `list_bindings` to find the affected mapping and its path.
2. Call `check_connection_data` for the widget, port and endpoint with both the old and
   candidate paths. For example, `humidity` may report `path_not_found` while `hum_pct`
   reports `resolved`. Check `get_connection_logs` for `payload_path_miss` as corroboration.
3. `update_binding_mapping` has no preview and is non-atomic and non-idempotent.
   Check the proposed path with `check_connection_data` and, where relevant,
   `preview_connection` (which previews a connection plan, **not** the mapping update).
   Show the affected mappings and confirm with the user before updating each mapping.
   Recheck the bindings and fresh payload afterwards; a saved mapping is not proof of
   live rendering. For a new connection prefer `connect_widget_port`.
