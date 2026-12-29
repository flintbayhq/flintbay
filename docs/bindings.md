# Bindings — Connecting Widgets to Data

A connection carries data between an endpoint field and a widget port. For the ordinary path, use
Connection Studio: pick the field in **Data**, pick the port in **Widgets**, and choose **Connect**.
Flintbay creates or reuses the underlying Binding Group and Mapping for you.

## Connect a Field to a Port

1. Open the dashboard page that contains the widget, then open **Connection Studio**.
2. In **Data**, expand a Source and Endpoint and select the field you want to use.
3. In **Widgets**, expand the widget and select its destination port.
4. Review the proposed direction and choose **Connect**.

Connection Studio can also start from the widget port and then ask for a field. When you expand a
readable Endpoint with no stored payload, Connection Studio starts a short preview and waits for its
first frame. Publish or fetch a sample while that Endpoint is expanded; its nested JSON fields appear
as soon as the frame arrives. If the preview times out or the connector fails, use the Endpoint's
refresh action to try again.

For example, after an Endpoint observes `{"temperature": 23.5}`, connect its `temperature` field to
a Gauge's `value` port. Advanced editors remain available when you need to control grouping,
payload paths, transforms, triggers, delivery policy, history, or acknowledgement.

The grid icon beside an Endpoint counts distinct widgets on the current page, including attached
media. A widget that uses three fields counts once. The count is hidden when the inventory is
unavailable. When you create an Endpoint, a warning names an existing Endpoint on the same Source
with the same direction, address and settings. You can still save a separate Endpoint.

In the advanced Mapping editor, follow the arrows to see where a value goes. For incoming data the
group transform runs first, followed by the field path and the port transform. The preview uses the
last observed payload. For example, scaling `temperature` by 10 shows `23.5 → 235`. For outgoing
data the per-port preview uses the widget value, before the group assembles its full command. No
command is sent. Stateful filters start with fresh state for each preview.

## Automatic discovery

In **Connection Studio → Data**, expand a configured source. With permission to read its data,
you can see saved endpoints and, where supported, **Offered** resources. Expanding a source can
contact that system. Discovery only looks at the selected source; it does not scan your network.

| Source | Where suggestions come from |
|---|---|
| REST | Operations in the server’s OpenAPI document |
| MQTT | Topics observed during a short subscription, subject to broker permissions and configured filters |
| ROS 2 | Topic and service information available through `rosapi` on the bridge |
| WebSocket | An AsyncAPI document or identifiable messages observed on the socket |
| Media | Configured stream metadata and available gateway information |

Review an offer and choose **Save … as an endpoint** to keep it. Then expand the saved endpoint
to pick a field. Discovery finds resources; the payload preview shows the data inside one resource.

If a topic is missing, check that the device is publishing while you use **Look again**.
A quiet broker, missing API description, restricted permissions or disabled discovery can leave
the list incomplete. You can always add an endpoint manually if you have edit access.

## Architecture

```
Source → Endpoint → Binding Group → Binding Mapping → Widget Port
                                         ↕
                                    Transform (optional)
```

## Binding Groups

A binding group connects **one endpoint** to **one or more widget ports**. It defines the overall
direction of data flow. Connection Studio creates or reuses a suitable group for a normal
field-to-port connection; edit the group directly for advanced behavior.

### Directions

| Direction | Data Flow | Use Case |
|-----------|-----------|----------|
| **in** | Endpoint → Widget | Display sensor readings, status |
| **out** | Widget → Endpoint | Send commands, set values |
| **bidir** | Both directions | Control + feedback (e.g., slider that shows current position) |

### Advanced Group Editing

Use the Binding Group editor when the automatic Connection Studio path is not enough. Select the
endpoint and direction, configure policy or trigger behavior, then add or edit its Mappings. This is
an advanced configuration surface, not a prerequisite for connecting one observed field to one port.

## Binding Mappings

Each Mapping connects a specific **widget port** to a **payload path** within the Endpoint's data.

### Payload Path

The payload path extracts a specific value from the Endpoint's JSON payload using dot notation:

| Payload | Path | Extracted Value |
|---------|------|-----------------|
| `23.5` | *(empty)* | `23.5` |
| `{"temperature": 23.5}` | `temperature` | `23.5` |
| `{"data": {"sensors": [{"temp": 23.5}]}}` | `data.sensors.0.temp` | `23.5` |
| `{"x": 0.5, "y": -0.3}` | `x` | `0.5` |

- Leave path **empty** to use the entire payload as-is (for raw numeric/string values)
- Use **dot notation** for nested objects: `data.temperature`
- Use **numeric indices** for arrays: `sensors.0.value`

### Multiple Mappings per Group

One Binding Group can have multiple Mappings. This is useful when a single Endpoint publishes a JSON
object with multiple fields:

```
Endpoint: sensors/esp32 → {"temperature": 23.5, "humidity": 45.2}

Binding Group: "ESP32 Readings" (direction: in)
├── Mapping 1: WGauge (temp)    → port: value → path: temperature
├── Mapping 2: WGauge (humid)   → port: value → path: humidity
└── Mapping 3: WChart (history) → port: value → path: temperature
```

## Endpoint Configuration

### history_size — Time-Series Buffer

Set `history_size` in Endpoint config to enable server-side ring-buffer storage. This is essential for
chart widgets.

```json
{"history_size": 60}
```

**What it does:**
- Stores the last N payloads in a Redis ring-buffer
- New clients receive **backfill** on subscribe (chart immediately shows history)
- Keeps the Endpoint collecting at full speed even with no viewer
- Ideal for WChart, WSparkline, WBarChart

**Without history_size:** Charts only show data received after the page loads.
**With history_size: 60:** Charts immediately display the last 60 data points.

### Protocol-Specific Config

**REST endpoints:**
```json
{
  "method": "GET",
  "poll_interval_ms": 3000,
  "response_path": "data"
}
```
- `poll_interval_ms`: Configured time between polls (20–3600000 ms in the API)
- `response_path`: Extract nested data from HTTP response before processing

**MQTT endpoints:**
```json
{
  "qos": 1,
  "retain": false,
  "payload_format": "json"
}
```

**ROS 2 endpoints:**
```json
{
  "message_type": "geometry_msgs/Twist",
  "queue_size": 10
}
```

**WebSocket endpoints:**
```json
{
  "message_type": "telemetry",
  "message_path": "type"
}
```

## Shared subscriptions and request deduplication

Reuse an existing endpoint when adding a widget. In one API worker, the binding groups that read
that endpoint share one connector subscription. For REST, this means one polling loop. For MQTT,
WebSocket and ROS 2, each incoming message goes to the groups that use it.

In the [weather example](examples/rest-api-polling.md), four widgets use two fields of one response.
With a 60-second interval, expect about one scheduled GET per minute in the API’s access log.
Opening another dashboard does not create another poller. Removing one binding leaves the others live.

Sharing is keyed by **endpoint ID**. Two endpoints with the same URL still poll separately.
Manual reads and retries can add requests. A steady reading can arrive on every poll. Outgoing
commands have their own [policies](#policies); repeated clicks can send separate commands.

## Demand-Aware Activity

Flintbay reduces connector work when no browser is using an Endpoint, but idle behavior depends on
the protocol and deployment configuration:

- **REST** continues polling. With no UI subscriber, its configured interval is clamped to the
  background minimum rather than stopped. The product default minimum is 1000 ms; the public
  all-in-one image's default `edge` profile uses a 5000 ms floor.
- **MQTT, WebSocket, and ROS 2** stay subscribed for enabled inbound widget mappings and for
  telemetry needed to confirm commands, even with all browser tabs closed. For subscriptions
  with no persistent demand, `off` suspends them when the last viewer leaves and resumes them
  when a viewer returns. `on` keeps them open. `edge` uses `off`; `balanced` uses `on`.
- An Endpoint with `history_size > 0` stays active at its configured rate in either profile so it can
  collect time-series backfill.

To keep push subscriptions active at zero demand explicitly:

```yaml
environment:
  FLINTBAY_MQTT_BACKGROUND_ENABLED: "on"   # Keep MQTT subscribed
  FLINTBAY_WS_BACKGROUND_ENABLED: "on"     # Keep WebSocket subscribed
  FLINTBAY_ROS2_BACKGROUND_ENABLED: "on"   # Keep ROS 2 subscribed
```

## Outbound Bindings (Commands)

For `out` and `bidir` bindings, widget events are sent to the Endpoint.

### Trigger Modes

Choose **when** a command fires. Each required port must first have a value.

| Trigger | Behavior |
|---------|----------|
| **any_change** | Fire when any mapped port changes (default) |
| **all_change** | Fire only when all mapped ports have new values |
| **debounce_all** | Send the latest values after `debounce_ms` of silence. Each change restarts the timer. |
| **on_ports** | Fire only when specific named ports change |

### Policies

| Policy | Effect |
|--------|--------|
| **throttle** | Limit send rate (e.g., max 10 msgs/sec for joystick) |
| **send_on_change** | Suppress repeated state payloads. After a failed send you can explicitly retry the same value. Discrete events bypass this check. |

### Payload Building

On an outbound binding, the payload path says where a port's value is **written**, and the payload
is built from every Mapping in the group:

```
Binding Group: "Pump" (direction: out)
├── Mapping 1: WSlider       → port: value → path: pump.speed
└── Mapping 2: WToggleSwitch → port: value → path: pump.enabled

Result payload sent to endpoint:
  {"pump": {"speed": 40, "enabled": true}}
```

An **empty** path on an outbound Mapping writes the value under the port's own name, so a slider
with no path sends `{"value": 40}`. That is the opposite of inbound, where empty means "the whole
payload".

There is one exception: a port whose value is already a complete message is sent as the payload
itself when its path is empty or is the port's own name. WJoystick's `twist` port works this way,
so a `geometry_msgs/Twist` reaches `cmd_vel` unwrapped, and the key Connection Studio proposes
(`twist`) is the right one. Any other path nests it as usual. Paths from other Mappings in the same
group are added into the message. The `twist` port exists from 0.1.7; see the
[TurtleBot example](examples/ros2-turtlebot.md).

A port path can only be the port name as a whole, so one Mapping cannot send `position.x` and
another `position.y`. Per-port transforms run on the port's whole value, and no transform can
rescale an object's fields.

## Acknowledged Commands

Keep two concerns separate: widget interaction controls **when the widget emits a value**, while the
Binding Group's delivery policy controls **how that command is acknowledged**. Widget submit behavior,
described in [Submit Modes](./widgets.md#submit-modes), is not a list of Binding ACK modes.

### Binding ACK Modes

Acknowledgement is off by default — the command is dispatched and nothing waits for confirmation,
which is what fire-and-forget means. Switch it on in the Binding Group's policy and choose what
counts as proof:

| Mode | Confirmation |
|------|--------------|
| **Transport** | The connector accepted the command, such as a successful HTTP response or accepted connector write. This does not prove the hardware executed it. |
| **Execution** | Later incoming telemetry matched the configured device-state criteria. |

### How Execution Confirmation Works

```
User changes a control
    → Widget emits a value
    → Binding sends the command
    → Connector accepts the write
    → Device publishes new telemetry
    → Flintbay matches the configured state field and expected value
    → Command is confirmed
```

Execution confirmation selects a field path in the incoming state and an expected value. The
expected value may be fixed or reference the value sent from a widget port with `PORT:<port>`.
Configure timeout and the desired failure, revert, and retry behavior in the Binding policy. If no
matching telemetry arrives before the timeout, Flintbay reports failure according to that policy.

A transport-level acknowledgement—including MQTT delivery acknowledgement—only says the transport
or connector accepted the message. It is not evidence that the device carried out the command; use
Execution confirmation when reported hardware state is the required proof.

## Transforms on Bindings

Each Mapping can have a transform applied. See [Data Transforms](./transforms.md) for the full list.

Transforms are applied **per Mapping**, so different widgets connected to the same Endpoint can show
different scales:

```
Endpoint: motor/speed → raw value 0–4095

Mapping 1: WGauge (RPM)     → transform: map_range [0,4095] → [0,3000]
Mapping 2: WProgressBar (%) → transform: map_range [0,4095] → [0,100]
```

## Tips

- **One endpoint, many widgets**: Use multiple Mappings in one Binding Group
- **Same widget, multiple endpoints**: Create separate Binding Groups for each Endpoint
- **Charts need history**: Set `history_size` on Endpoints feeding WChart/WSparkline
- **Joystick → ROS 2**: Use `throttle` policy to limit message rate, and the joystick's own **dead zone** setting to eliminate drift
- **Toggle feedback**: Use `bidir` direction so the switch reflects actual device state, not just what you clicked
- **Debugging**: Expand the Endpoint in **Data** to inspect observed fields before connecting one to a port
