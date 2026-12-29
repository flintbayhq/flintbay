# Widget Catalog

Flintbay 0.2.0 includes 44 built-in widget types across 6 categories. Use [Connection Studio](bindings.md)
to link their **ports** to endpoints. For a custom display, see [Widget SDK](#widget-sdk).

## Port Directions

| Direction | Meaning |
|-----------|---------|
| **in** | Receives data from endpoint → widget displays it |
| **out** | Widget sends data → endpoint (e.g., sensor readings from browser) |
| **bidir** | Both directions — display + control |
| **emit** | Widget fires one-shot events (button click, joystick move) |

## Categories

### 🎮 Control

These widgets send commands to your devices. All controls except **WEmergencyStop** also accept
`disabled` (in). The emergency stop has protected styling and its disabled state is managed by
the runtime. Use a hardware safety system wherever a physical emergency stop is required.

| Widget | Description | Key Ports |
|--------|-------------|-----------|
| **WButton** | Momentary push button | `click` (emit) |
| **WToggleButton** | Toggle with on/off state | `value` (bidir, boolean) |
| **WToggleSwitch** | Switch with on/off state | `value` (bidir, boolean) |
| **WSlider** | Numeric value slider | `value` (bidir), `min`, `max`, `step` |
| **WKnob** | Rotary knob for precise adjustment | `value` (bidir), `min`, `max` |
| **WNumberInput** | Numeric input with +/- buttons | `value` (bidir), `min`, `max`, `step` |
| **WJoystick** | Two-axis directional control | `position` (emit, {x, y} in −100…100, y grows downward); `twist` (emit, `geometry_msgs/Twist`, from 0.1.7) |
| **WDPad** | Directional pad (up/down/left/right) | `up`, `down`, `left`, `right` (emit) |
| **WEmergencyStop** | Latching E-Stop with confirmation | `trigger` (emit), `active` (in) |
| **WColorPicker** | RGB/LED color control | `color` (bidir), `change` (emit) |
| **WDropdown** | Select from options list | `value` (bidir), `options` (in), `change` (emit) |
| **WRadioGroup** | Radio button single-select | `value` (bidir), `options` (in), `change` (emit) |
| **WSelectButton** | Button group selection | `active` (bidir), `options` (in), `click` (emit) |
| **WTextInput** | Text input with submit | `value` (bidir), `submit` (emit) |

### 📊 Display

Widgets that show data from your devices.

| Widget | Description | Key Ports |
|--------|-------------|-----------|
| **WGauge** | Arc gauge for numeric values | `value` (in), `min`, `max`, `color` |
| **WValueDisplay** | Large number with unit and trend | `value` (in), `unit`, `label`, `color` |
| **WBattery** | Battery level indicator | `level` (in, 0-100), `charging` (in) |
| **WProgressBar** | Progress bar (or indeterminate) | `value` (in, 0-100) |
| **WIndicator** | Status light (on/off/blink) | `active` (in), `color`, `blink`, `label` |
| **WSemaphore** | Traffic light with N sections | `active_index` (in), `blink` |
| **WSignalStrength** | Cellular bars, Wi-Fi arcs or segments. Choose percent, RSSI (−100 to −30 dBm) or a custom range. Thresholds use percent of the range. | `value` (in, number) |
| **WCompass** | Heading/direction indicator | `heading` (in, 0-360) |
| **WLevelTank** | Animated tank fill level | `level` (in, 0-100), `color` |
| **WText** | Display text content | `text` (in) |
| **WHtml** | Custom HTML content | `content` (in), `data` (in) |
| **WIframe** | Embed external content | `url` (in) |

### 📈 Chart

Widgets for time-series and data visualization.

| Widget | Description | Key Ports |
|--------|-------------|-----------|
| **WChart** | Real-time line chart | `value` (in), `label`, `clear` |
| **WSparkline** | Compact mini-chart (no axes) | `value` (in), `clear` |
| **WBarChart** | Bar/column chart | `values` (in, array), `labels`, `color` |
| **WOscilloscope** | Compare 2–8 signals with independent scales, edge triggering, cursors and CSV export | `ch1`, `ch2`, `ch3`, `ch4`, `ch5`, `ch6`, `ch7`, `ch8` (in, numbers), `samples` (in, array) |

For example, connect voltage to `ch1` and current to `ch2`. Increase **Number of channels**
from its default of two before using `ch3` through `ch8`. For batches, bind `samples` to
an array such as `[{"ts":1700000000000,"ch1":15.8,"ch2":2.4}]`. Each row needs at least
one numeric channel and a nonnegative timestamp in milliseconds. Timestamps must increase
per channel, even across batches. Fractional milliseconds are supported. Use epoch
milliseconds when combining batches with individual readings. Each channel retains up to
4,096 points. CSV export covers the displayed time window.

### 🎬 Media

Use **Attach here** in Connection Studio for the `stream`, `audio` and `microphone` ports.
They select a media endpoint. For an IP camera, follow the [RTSP setup](rtsp-proxy.md).

| Widget | Description | Key Ports |
|--------|-------------|-----------|
| **WStream** | Live video | `stream` (attachment), `disabled` (in), `playing`, `muted` (bidir) |
| **WVideo** | Video player (YouTube/Vimeo/mp4) | `url`, `disabled` (in), `playing`, `muted` (bidir) |
| **WAudioPlayer** | Audio playback + streaming | `audio` (attachment), `disabled` (in), `playing`, `volume`, `muted`, `loop` (bidir), `current_time`, `duration` (out) |
| **WAudioCapture** | Microphone capture + stream | `microphone` (attachment), `disabled` (in), `active`, `gain`, `muted` (bidir), `permission_granted`, `voice_detected` (out), `recording_started`, `recording_stopped` (emit) |
| **WImage** | Dynamic image display | `src` (in), `visible` |
| **WMap** | 2D floorplan with markers | `markers` (in), `position`, `heading` |

Microphone capture requires a local action and browser permission. A binding can stop or mute
capture. Enable voice activity detection to use `voice_detected`. For files, `duration` reports
seconds; a live stream may have no finite duration.

### 📋 Data

Widgets for structured data display.

| Widget | Description | Key Ports |
|--------|-------------|-----------|
| **WTable** | Data table with columns | `rows` (in), `columns` (in) |
| **WLog** | Auto-scrolling console output | `message` (in, event), `clear` |
| **WAlarmList** | Active alarms with severity | `alarms` (in), `alarm` (event), `clear` |
| **WTimeline** | Chronological event list | `events` (in), `event` (event), `clear` |
| **WKeyValue** | Key-value pair list | `data` (in, object) |

### 🧱 Layout

Widgets for visual structure.

| Widget | Description | Key Ports |
|--------|-------------|-----------|
| **WPanel** | Frame that groups widgets, with an optional header | `title` (in) |
| **WDivider** | Connector: separator, arrow, pipe, wire or bus | `active` (in), `value` (in, signed speed multiplier since 1.1.0) |
| **WShape** | Closed shapes for diagrams | — |

## System Ports

The **States** tab shows runtime information separately from bindable ports. All built-ins
declare `error`. Controls and some media widgets also have `pending`. Stream, Audio Player
and Audio Capture report `connected` and `reconnecting`. To lock a control from a device,
look for an explicit `disabled` input in **Bindings**.

## Submit Modes

A control widget's submit mode governs **when it emits a value and how it behaves afterwards**. It
belongs to the interaction, not to delivery: whether a command is confirmed, and on what evidence, is
decided by the Binding Group's ACK policy. The two are separate concerns — see
[Acknowledged Commands](./bindings.md#acknowledged-commands).

| Mode | Behavior |
|------|----------|
| **Immediate** (`fire`) | Emit without waiting for an outcome |
| **Wait for ACK** (`ack`) | Emit and wait for the binding’s acknowledgement |
| **Manual submit** (`submit`) | Let the operator edit the value, then send it explicitly |

Choose **Mode** in the widget parameters where available. Manual submit is available for
Color Picker, Knob, Number Input, Slider and Text Input.

In `ack` mode what counts as the acknowledgement is defined by the Binding Group's policy — transport
acceptance, or matched device state — not by the widget.

## Example Data

A widget you just dropped on a page has nothing bound yet, so instead of an empty `--` most display,
chart and data widgets render **example data** — a plausible reading, a curve, a few table rows — with
a small diagonal `example` ribbon in the corner.

- It only appears in **edit mode**. In operation mode an unbound widget shows its normal empty state,
  so a number on a live dashboard is always a real number.
- It disappears as soon as you bind **any** port of that widget.
- It is generated in the browser. Nothing is stored, nothing is sent to a device, and no endpoint is
  created for it.

Media widgets (WStream, WVideo, WAudioPlayer, WAudioCapture, WIframe, WImage) never get example
content — a fake source would mean real network requests.

## Appearance

In **Parameters → Appearance**, use **Widget** for type-specific settings, **Theme** for shared
styling and **Frame** for background, opacity, border, radius, padding and shadows. The editor
omits sections that do not apply. For example, keep a page’s theme and remove the frame from a
gauge over a video feed.

Settings pass from workspace to screen to page to widget. Reset a field to follow its parent
again. An explicit zero or **Off** overrides the parent. Resetting **Frame** leaves **Theme** intact.

## Widget SDK

The workspace catalogue and template import are features of builds newer than 0.1.12 that include
the Widget SDK. Check your [release notes](../CHANGELOG.md). You need permission to manage the
workspace catalogue to install a widget.

### Import a widget

1. Download the [Climate template](mcp/examples/climate-template-v1.json) as a raw JSON file.
2. Open **Add widget → Widget catalogue → Import widget** and select the file.
3. Selecting a file starts validation automatically. If you pasted the JSON instead, choose
   **Validate and preview**. Look for **22.0 °C**, **49%** and the online indicator.
   You can cancel here without installing anything.
4. Choose **Install**. When you see **Installed**, choose **Add Widget** to place Climate on the
   current page. Double-click or double-tap it to change **Parameters → Core → Label** and choose
   **Update**. Check **Bindings** to see the three inputs.
5. In Connection Studio, connect the numeric `temperature` and `humidity` inputs and the boolean
   `status` input. For the [MQTT tutorial](getting-started.md#connect-your-first-live-value), publish
   `{"temp":23.5,"humidity":49,"status":true}` on the same topic. Map `temp` to `temperature` and
   the other fields by name. Publish again to see the live values.

### Create a widget from a template

1. In the editor, open **Add Widget → Widget catalogue → Create widget**. Select **Stat card**.
2. Choose **Customize**. Use `WLabHumidity` for **Type**, `Lab humidity` for **Title**,
   `Humidity` for **Label** and `%` for **Unit**. Keep version `1.0.0` for this new type.
3. Choose **Validate and preview**. Choose **Export** to save a portable copy, or **Install → Add
   Widget** to use it here. Expand the tutorial Endpoint and publish `{"temp":23.5,"humidity":49}`
   on its topic. Refresh the preview if necessary. Connect `humidity` to `value` in Connection Studio.

An installed type and version identify immutable content. To change the package, use a new
`version` for the same type or a new `name` for an independent copy. Validate again and review
dependent pages before switching versions. You can change an individual widget's label in the
page editor without publishing a package version.

The catalogue accepts declarative `.fbwidget` or `.json` files up to 1 MiB without scripts or bundled assets.
The [template guide](mcp/SKILL.md#template-composition) explains the host compatibility range
(`sdkRange`) and validation through MCP. The experimental Vue SDK is a separate local development
tool for trusted source code. The catalogue cannot run a Vue component or npm package.

## Widget Sizing

- Check **Snap to grid** and the canvas layout mode when arranging a page.
- Minimum size varies by widget type. Check the page on the target screen, especially touch controls.

## Tips

- Use **WPanel** to visually group related widgets
- **WSparkline** is great for compact dashboards — same data as WChart but fits in 100×40px
- **WHtml** with `data` port + template interpolation (`{{field}}`) is powerful for custom displays
- For **WStream**, attach a stream from a Media source in Connection Studio.
- Bind `disabled` port to a condition endpoint to lock controls based on device state
