# Build a temperature and humidity card

Flintbay 0.2.0 can render a small HTML/CSS template from a JSON manifest. This example
uses two numbers from one MQTT message. Start with a test workspace and a page.
You need catalogue management permission to install a type and widget creation permission to place it.

## Try the example in the browser

1. Open [bench-pulse-v1.json](mcp/examples/bench-pulse-v1.json) and save the raw JSON file.
2. Turn on the editor. Open **Add Widget → Widget catalogue → Import widget**. Select the file,
   or paste its contents under **Edit or paste package JSON** and choose **Validate and preview**.
3. Look for **Lab bench**, **23.5 °C** and **49%**. These numbers come from `examples[0].ports`.
   Try a smaller width and a different theme. You can cancel without installing anything.
4. Choose **Install → Add Widget**. Double-click the card, change **Label** to `Bench A` and
   choose **Update**. This edits one instance. Other cards keep their own labels.
5. Follow the [MQTT tutorial](getting-started.md#connect-your-first-live-value) with a unique
   topic. Publish `{"temp":21.4,"humidity":53}` while the Endpoint is expanded. In Connection
   Studio connect `temp` to the `temp` input and `humidity` to `humidity`. Publish again.
   Leave editor mode and check that the card reads **21.4 °C** and **53%**. Publish different
   numbers to verify both paths. Keep public test topics free of private data.

## Make your own version

Open the file in a text editor. Change `name` to `WRoomClimate` and `meta.title` to
`Room climate`. The first is a stable type ID; the second is the label in the palette.
Keep `version` at `1.0.0` for a new type. To revise an installed type, keep its name and
increment the version. [Review dependent pages before switching versions](mcp/SKILL.md#template-composition).

| In the file | What to change |
|---|---|
| `params.bench.properties.label.default` | Header on new instances. The `params.bench.label` editor field makes it editable. |
| `ports.in` | Declare `temp` and `humidity` as numeric state inputs. The source field names can differ; choose the paths when connecting. |
| `composition.html` | Format the readings. `ports.temp != null ? fixed(ports.temp, 1) + ' °C' : '—'` preserves zero and shows a dash when no value is available. |
| `composition.css` | Use supported styles and theme tokens such as `var(--fb-interactive)`. The template host limits CSS properties. |
| `examples[0].ports` | Set both values to zero and preview again. Expect `0.0 °C` and `0%`. |

The package is declarative. Avoid scripts, bundled assets and external URLs. Use **Export** to
keep a portable `.fbwidget` file. Connections belong to a page and must be configured separately.

## Build with an MCP assistant

Connect your own instance using the [quickstart](mcp/quickstart.md). Give the assistant the
[agent guide](mcp/SKILL.md) and the JSON file. Keep the API key out of the prompt.

> Use my test workspace and existing page. Call `get_widget_authoring_guide` and inspect the
> installed catalogue. Adapt Bench pulse into `WRoomClimate` with two numeric inputs and an
> editable label. Validate the declarative package and show me the result. Stop before installation.

Inspect the template in the browser to compile its expressions. Server validation alone can
return `cel_compiled: false`. After approval, install with the current catalogue generation,
preview the placement, then confirm the page change. A geometry-only preview does not show
the rendered card. If the API withholds values, verify the live readings in your own browser.
