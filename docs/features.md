# What you can do with Flintbay

Say a sensor returns `{"temperature":23.5,"humidity":48}`. You want a gauge for the current
temperature, a chart for its history and a humidity readout on a second screen. Create **one
endpoint** and connect its fields to all three widgets. A colleague can open the dashboard
without adding another polling loop to the sensor.

[Try it with a REST API](examples/rest-api-polling.md) · [Use an MQTT sensor](examples/mqtt-temperature.md) · [Install Flintbay](../README.md#quick-start)

> **Version check:** These guides cover the development branch. The workspace widget catalogue,
> template imports and newer MCP tools require a release after 0.1.12. Check your
> [image version](upgrading.md) and [release notes](../CHANGELOG.md) before following those steps.

## Connect equipment

| Feature | How to use it |
|---|---|
| [Protocol adapters](bindings.md#protocol-specific-config) | Add a REST, MQTT, ROS 2 or WebSocket source. Select a route or topic and connect its fields in Connection Studio. |
| [Automatic discovery](bindings.md#automatic-discovery) | Expand a configured source to see what it offers. Review a suggested endpoint before saving it. You can also enter a known address yourself. |
| [Shared subscriptions](bindings.md#shared-subscriptions-and-request-deduplication) | Reuse one MQTT endpoint for a chart and a gauge. Both receive the same reading through one upstream subscription. |
| [Request deduplication](bindings.md#shared-subscriptions-and-request-deduplication) | Map several fields from one REST endpoint. Each polling cycle reads the response once for all its bindings. Separate endpoints have independent schedules. |

## Build the operator view

| Feature | How to use it |
|---|---|
| [Binding engine](bindings.md#connect-a-field-to-a-port) | Connect `temperature` to the gauge’s `value` port. If the sensor moves from REST to MQTT, reconnect the port and keep the layout. |
| [Binding groups](bindings.md#payload-building) | Combine a speed setting and an on/off switch into one outgoing message. Choose when to send it and [how to confirm it](bindings.md#binding-ack-modes). |
| [Transformations](transforms.md) | Scale a raw value of `2350` by `0.01` to show `23.5`. You can also transform outgoing values or reshape the whole message. |
| [Realtime WebSocket](realtime-performance.md#behavioral-evidence) | The browser receives live readings and command feedback over WebSocket even when the sensor uses REST. Under load, a newer pending state can replace an older one. Use [endpoint history](bindings.md#endpoint-configuration) for chart backfill. |
| [MediaMTX](rtsp-proxy.md) | Attach an RTSP camera to a Stream widget. The gateway shares one camera feed across viewers and serves WebRTC with an LL-HLS fallback. The browser must support the codec. |

## Share, extend and run it

| Feature | How to use it |
|---|---|
| [Workspaces](workspace-sharing.md#workspace-isolation) | Keep a test bench and a deployed installation in separate workspaces, each with its own sources, pages and members. |
| [Role-based access control (RBAC)](workspace-sharing.md#roles) | Give observers **viewer**, people who operate controls **operator**, dashboard builders **editor** and workspace managers **admin**. |
| [Model Context Protocol (MCP)](mcp/quickstart.md) | Give an assistant a scoped API key and ask it to build a dashboard. Review proposed connections before applying them. Saved bindings keep running after the assistant disconnects. |
| [Widget SDK](widgets.md#widget-sdk) | Preview a custom display with sample data and install a declarative template in the workspace. The experimental Vue tooling is for trusted local development. |
| [Self-hosting](../README.md#works-offline) | Run the container on an ARM64 or AMD64 host. Local devices and dashboards can work offline. External APIs and cloud AI clients still need access to their services. |
