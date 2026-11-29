# ApexSankey

A JavaScript library to create Sankey diagrams built on SVG

<img width="752" alt="apex-sankey-chart" src="https://github.com/apexcharts/projects/assets/17950663/51e00ff0-79d1-45eb-8815-f8d11e2dd981">

## Dependency

Include svg.js

```bash
<script src="https://cdn.jsdelivr.net/npm/@svgdotjs/svg.js"></script>
```

## Installation

To add the ApexSankey to your project and its dependencies, install the package from npm.

```bash
npm install apexsankey
```

## Usage

```js
import ApexSankey from 'apexsankey';
```

To create a basic sankey with minimal configuration, write as follows:

```html
<div id="sankey-container"></div>
```

```js
 const data = {
   ...(data with format provided below)
 }
 const options = {
    width: 800,
    height: 800,
    canvasStyle: 'border: 1px solid #caced0; background: #f6f6f6;',
    spacing: 100,
    nodeWidth: 20,
 };
 const sankey = new ApexSankey(document.getElementById('sankey-container'), options);
 const graph = sankey.render(data);
```

## Setting the License

To use ApexSankey with a commercial license, set your license key before creating any chart instances:

```js
import ApexSankey from 'apexsankey';

// set license key before creating any charts
ApexSankey.setLicense('your-license-key');

const sankey = new ApexSankey(document.getElementById('sankey-container'), options);
const graph = sankey.render(data);
```

## Methods

Methods available on an `ApexSankey` instance:

| Method | Description |
| --- | --- |
| `render(data)` | Build the diagram from `data` (`{ nodes, edges }`) and write the SVG into the container. Returns the internal graph renderer, which exposes `exportToSvg()` and `getResolvedOptions()` (the styling options this render resolved from the options, the variables, the tokens and the theme, for page code that matches its own DOM to the diagram). |
| `update(data)` | Transition an already-rendered instance to new `data`. When the new layout shares the current topology (same nodes and flows, only different values or positions), the nodes and ribbons spring smoothly to their new places. When the topology differs, it morphs through the change: entering flows grow out of their source node, survivors slide to their new places, and removed flows retract and dissolve. When animation is disabled or the user prefers reduced motion, it redraws instantly. |
| `refreshTokens()` | Re-read the theme (the `--apex-sankey-*` variables, the `--apx-*` tokens, the named or registered theme and the page's design system) and repaint the diagram: node colours follow the palette as it resolves now (a node's own `color` stays), and so do the labels, the tooltip, the focus ring and the particles. The diagram reads its theme on every render and `update()` takes only data, so call this after a stylesheet swap (an Ignite UI light/dark switch, say), a class that sets the variables, or the `apexsankey/ignite-ui` add-on loaded after the first render. Nodes stay where they are, dragged ones included, and the view does not move. A no-op before `render()`. |
| `pauseParticles()` | Stop the `particleFlow` particles where they are. They stay paused through `update()` and `refreshTokens()`, still riding along with their ribbons as an update moves them, until `resumeParticles()`. Called before the particles exist, it takes effect when they appear. |
| `resumeParticles()` | Set paused particles moving again from where they are. |
| `ApexSankey.setLicense(key)` | Static. Set the commercial license key before creating any chart instances. |
| `ApexSankey.registerTheme(name, theme)` | Static. Register (or override) a named theme (a `SankeyTheme`), then reference it by name via the `theme` option. Use for brand presets. |
| `ApexSankey.collapseGroups(data, groups, collapsed)` | Static. Project a detailed `{ nodes, edges }` to an aggregated one by collapsing the listed groups into super-nodes (re-routing and merging their flows). The pure transform behind the `drillDown` plugin; use it to seed the initial collapsed render. |
| `ApexSankey.compare(element, config)` | Static. Render two linked diagrams (a "before" and an "after") side by side, outlining each flow by how it changed and highlighting the twin node or flow across both panels on hover. Returns a `SankeyComparison` handle (`before` / `after` / `diff` / `destroy()`). See [Comparison split-view](#comparison-split-view). |
| `on(event, handler)` | Subscribe to an instance event (see [Plugins & Events](#plugins--events)). Returns an unsubscribe function. |
| `off(event, handler)` | Remove a handler previously registered with `on`. |
| `use(plugin)` | Install a `SankeyPlugin`. Its `install` runs immediately; any teardown it returns runs on `destroy()`. Returns the instance. |
| `destroy()` | Tear down the chart: run plugin teardowns, emit `destroyed`, drop all handlers, and remove injected DOM (tooltip container). |

## ApexSankey Options

The layout can be configured by passing a second argument to `ApexSankey` with the properties listed below.

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `width` | `number \| string` | `'100%'` | Width of the canvas. Accepts a pixel number or CSS percentage string. |
| `height` | `number \| string` | `'auto'` | Height of the canvas. `'auto'` derives height from width at a 1.6:1 ratio. |
| `canvasStyle` | `string` | built-in border | Arbitrary CSS injected onto the SVG root container element. |
| `type` | `'sankey' \| 'chord'` | `'sankey'` | Which projection of the flow model to draw. `'chord'` renders a radial diagram (nodes as arcs on a ring, flows as ribbons across the interior) for dense many-to-many relationships. See [Chord](#chord). |
| `arcCornerRadius` | `number` | `6` | Chord only. Corner radius (px) for the rounded outer corners of each node arc (the inner edge, where ribbons meet, stays flush). `0` gives sharp corners; clamped to the ring band width. |
| `theme` | `string \| SankeyTheme` | `undefined` | A named built-in theme (`'light'`, `'dark'`, `'midnight'`, `'mint'`, `'sunset'`), a name registered via `ApexSankey.registerTheme`, or an inline `SankeyTheme`. Seeds coordinated visual defaults (palette, colors, background); options you set explicitly still win. See [Themes](#themes). |
| `tokens` | `boolean` | `true` | `false` stops the diagram reading the `--apx-*` family tokens and the page's design system (including its variant). |
| `designSystem` | `boolean` | `true` | `false` stops the diagram reading the page's design system (Ignite UI's `--ig-*` tokens, including its variant). The `--apx-*` tokens still apply. Has an effect only while the `apexsankey/ignite-ui` add-on is loaded; see [Design systems](#design-systems-ignite-ui). |
| `spacing` | `number` | `20` | Horizontal spacing between node columns in pixels. |
| `nodeWidth` | `number` | `20` | Width of each node rectangle in pixels. |
| `nodeBorderWidth` | `number` | `1` | Border width of each node in pixels. |
| `nodeBorderColor` | `string \| null` | `null` | CSS color for the node border. `null` disables the border. |
| `nodePalette` | `string[]` | `undefined` | Ordered fill colors cycled across nodes that do not set their own `color`. Overrides the built-in palette; a `theme` sets this for you. |
| `draggableNodes` | `boolean` | `false` | Allow nodes to be repositioned by dragging with a pointer (mouse, touch, or pen). Connected flows follow the node live; the manual position holds until the next `render()`/`update()` recomputes the layout. |
| `onNodeClick` | `(node: SankeyNode) => void` | `undefined` | Callback fired when the user clicks a node. |
| `edgeOpacity` | `number` | `0.4` | Opacity of edges (0–1). |
| `edgeGradientFill` | `boolean` | `true` | Fill edges with a gradient between source and target node colors. |
| `particleFlow` | `boolean \| ParticleFlowOptions` | `false` | Animate particles drifting along each flow ribbon. Purely decorative; skipped under `prefers-reduced-motion`. The particles keep moving through `update()`, each holding its place along its ribbon. `true` uses the built-in density (one particle per 9 px of thickness, 1 to 16 per flow); an object turns them on with its rules: `unitsPerParticle` (one particle per that many units of value, rounded, no per-flow limit, so counts compare across flows and updates) and `minValue` (a flow below it carries none). Counts are worked out when an update starts. At most 600 particles are drawn: with `unitsPerParticle`, a frame that needs more scales every count down by one factor (a flow that had a particle keeps one), warns once in the console with a setting that fits, and keeps that factor for the later frames. Chord diagrams draw no particles. |
| `edgeGap` | `number` | `0` | Gap in pixels between adjacent edges at node connection points. |
| `whitespace` | `number` | `0.18` | Fraction of vertical space used as margins between nodes (0–1). Lower = taller nodes. |
| `orientation` | `'horizontal' \| 'vertical'` | `'horizontal'` | Flow direction. `'horizontal'` lays ranks out in columns (flows left→right); `'vertical'` lays them in rows (flows top→bottom). |
| `axisTitles` | `string[]` | `undefined` | Titles drawn above each column (or beside each row when vertical), one per rank — the axis/dimension labels of an alluvial diagram. Index `i` labels rank `i`. See [Alluvial](#alluvial). |
| `maxValue` | `number` | `undefined` | Draw every render and `update()` at one fixed scale instead of fitting each to the chart, so the same value draws the same thickness in every frame. Set it to the largest column total across all your data. A lighter column packs to the top (the left when vertical) with the gaps it has at `maxValue`, rather than spreading out, as long as it keeps the same nodes (keep a node's flows at 0 rather than leaving them out). Ignored, with a console warning, by chord diagrams and when not a positive number. See [Comparing frames](#comparing-frames-fixed-scale-and-input-order). |
| `nodeOrder` | `'auto' \| 'input'` | `'auto'` | Order of the nodes within each column. `'auto'` reorders them to cut crossings, weighing each crossing by the values of the two flows so wide ribbons are kept apart first. A `render()` of the same data always gives the same order. An `update()` keeps the order on screen while every column holds the same nodes, unless the new data allows an order with at most half the weighted crossings, so a change of values alone seldom moves a node; when a column gains or loses a node the order is chosen afresh. `'input'` keeps the order of `nodes`. See [Comparing frames](#comparing-frames-fixed-scale-and-input-order). |
| `viewPortWidth` | `number` | `800` | Internal SVG viewport width in pixels. |
| `viewPortHeight` | `number` | `500` | Internal SVG viewport height in pixels. |
| `highlightConnectedPath` | `boolean` | `true` | Highlight connected flows on interaction. Hovering a node or flow gives a one-hop preview; clicking a node or flow pins an isolate of its full upstream/downstream path (click again, or click another, to change/release). |
| `dimOpacity` | `number` | `0.2` | Opacity for dimmed (unrelated) elements when path highlighting is active. |
| `animation` | `{ enabled: boolean, duration: number }` | `{ enabled: true, duration: 800 }` | Entrance animation. Automatically disabled when `prefers-reduced-motion` is set. |
| `enableTooltip` | `boolean` | `true` | Show edge tooltips on hover. |
| `enableToolbar` | `boolean` | `true` | Show the zoom/pan toolbar. |
| `tooltipId` | `string` | `'apexsankey-tooltip-container'` | HTML `id` for the tooltip container element. |
| `tooltipTemplate` | `(content: TooltipContent) => string` | built-in | Custom function returning an HTML string for the edge (source→target) tooltip. |
| `nodeTooltipTemplate` | `(content: NodeTooltipContent) => string` | built-in | Custom function returning an HTML string for the per-node tooltip. |
| `tooltipTheme` | `'light' \| 'dark'` | `undefined` | `'dark'` replaces the default `tooltipBGColor`/`tooltipBorderColor`/`tooltipFontColor` with a dark preset, which ranks as a named theme: colours you pass yourself still win, and so do the `--apex-sankey-tooltip-*` variables and the `--apx-*` tokens for any colour you did not pass. Left unset, it follows a design system that declares a dark variant. |
| `tooltipBorderColor` | `string` | `'#E2E8F0'` | Border color of the tooltip. |
| `tooltipBGColor` | `string` | `'#FFFFFF'` | Background color of the tooltip. |
| `tooltipFontColor` | `string` | `'#1a1a1a'` | Font color inside the tooltip. |
| `fontColor` | `string` | `'#212121'` | CSS color for node labels. |
| `fontFamily` | `string` | `''` | CSS font-family for node labels. Falls back to the page default when empty. |
| `fontSize` | `string` | `'14px'` | CSS font-size for node labels. |
| `fontWeight` | `string` | `'400'` | CSS font-weight for node labels. |
| `nodeLabel` | `{ formatter?: (content: NodeLabelContent) => string, position?: 'inside' \| 'outside' \| 'start' \| 'end', minHeight?: number }` | `undefined` | Node label text, side and visibility. Unset, a label is the node's title cut to 15 characters (18 when vertical), on the side facing the middle of the diagram, on nodes taller than `fontSize`. See [Node labels](#node-labels). |
| `a11y` | `{ enabled?: boolean, diagramLabel?: string, description?: string }` | `{ enabled: true }` | WCAG 2.1 AA accessibility options. The SVG is a labelled `group` holding a list of nodes and the flows as images, so all of them stay exposed to screen readers. Nodes are Tab stops in reading order (column by column, top to bottom); the arrow keys move to a node's flows. Zero-value nodes and flows draw nothing and are skipped. `description` fills a `<desc>` with an id unique to the diagram. |
| `locale` | `{ direction?: 'ltr' \| 'rtl' \| 'auto', messages?: Partial<SankeyMessages> }` | `{ direction: 'ltr' }` | Localization and text-direction. `direction: 'rtl'` mirrors the diagram horizontally (flows read right-to-left) and sets `dir="rtl"` on the container (`'auto'` defers to the document). `messages` overrides the screen-reader strings the diagram generates. |

### Chord

Set `type: 'chord'` to draw the radial projection of the same `{ nodes, edges }` model: each node becomes an arc on a ring (its span proportional to total incident flow) and each edge a ribbon crossing the interior. It suits dense many-to-many or symmetric relationships (migration, co-occurrence, adjacency) where a layered Sankey turns into spaghetti. Hovering an arc or ribbon focuses its connections and dims the rest. The arcs' outer corners are rounded by default (`arcCornerRadius`); set it to `0` for sharp corners.

```js
const sankey = new ApexSankey(el, {type: 'chord'});
sankey.render({
  nodes: [
    {id: 'A', title: 'A'},
    {id: 'B', title: 'B'},
    {id: 'C', title: 'C'},
  ],
  edges: [
    {source: 'A', target: 'B', value: 12, type: 'x'},
    {source: 'B', target: 'C', value: 8, type: 'x'},
    {source: 'C', target: 'A', value: 5, type: 'x'},
  ],
});
```

Chord mode reuses the tooltip, node/edge click events, and color palette. Sankey-only features (multi-orientation, RTL mirror, animated relayout, node dragging, particle flow) do not apply to it.

### Alluvial

An alluvial diagram is the same engine as a Sankey, reached through the same `{ nodes, edges }` model. `ApexSankey.buildAlluvialData` (also exported as `buildAlluvialData`) turns categorical records-across-dimensions into that model so you do not hand-build it: it creates one node per (dimension, category) and one edge per adjacent-dimension transition, with each category keeping the same color across every dimension so a cohort reads as one continuous stream. Pair it with `axisTitles` for the dimension labels.

```js
const input = {
  dimensions: ['2019', '2022', '2025'],
  records: [
    {values: {2019: 'Free', 2022: 'Pro', 2025: 'Pro'}},
    {values: {2019: 'Free', 2022: 'Free', 2025: 'Churned'}},
    {values: {2019: 'Pro', 2022: 'Pro', 2025: 'Team'}, value: 3},
  ],
};

const sankey = new ApexSankey(el, {axisTitles: input.dimensions});
sankey.render({...ApexSankey.buildAlluvialData(input), options: sankey.options});
```

`AlluvialInput` fields:

| Field        | Type               | Description                                                    |
| ------------ | ------------------ | -------------------------------------------------------------- |
| `dimensions` | `string[]`         | Ordered dimension (axis) ids, left → right.                    |
| `records`    | `AlluvialRecord[]` | The subjects flowing across the dimensions.                    |
| `palette`    | `string[]`         | Optional category color palette, cycled per distinct category. |

Each `AlluvialRecord` is `{ values: Record<string, string>, value?: number }` — the category at each dimension (keyed by dimension id), and the weight it contributes (default `1`). A record missing a category at some dimension simply skips that adjacency.

### Comparing frames: fixed scale and input order

By default every `render()` and `update()` fits the diagram to the chart: the largest column fills the height. That is right for one diagram, but across a series of updates (one frame per year, say) a small year is scaled up as far as a large one, so ribbon widths cannot be compared between frames. Two options make the frames comparable:

- `maxValue` fixes the scale. Set it to the largest column total across all the frames you will show. A column that totals `maxValue` fills the height as the largest column does by default; a lighter one is drawn in proportion, packed to the top (the left when vertical) with the same gaps, and the unused space collects below it. A column that totals more draws past the edge of the chart, with a one-time console warning. The gaps are shared among the nodes the column has in that frame. A node whose flows are left out of a frame leaves the layout, and the others move to share its gap, so keep such a node's flows in the data with a value of 0: it then keeps its slot at zero height.
- `nodeOrder: 'input'` keeps every column in the order the nodes are listed in `nodes`, so a flow that appears or disappears never reshuffles them. The column a node sits in still follows its flows.

```js
const sankey = new ApexSankey(el, {maxValue: 100, nodeOrder: 'input'});
sankey.render({nodes, edges: edges1950, options: sankey.options});
// later: the same value draws the same thickness, and the nodes keep their order
sankey.update({nodes, edges: edges2007, options: sankey.options});
```

Both work horizontally and vertically, in circular and alluvial diagrams, and in a [comparison](#comparison-split-view) (pass them in `options` and both panels share one scale and one order). A chord diagram always fills its ring and keeps the order of `nodes`, so it ignores `maxValue` (with a warning) and needs no `nodeOrder`.

Flows whose value is zero can stay in the data from frame to frame:

- A node whose flows are all zero is drawn at zero height. It is not a tab stop and screen readers do not announce it; a zero flow is skipped the same way, and is left out of its nodes' descriptions and of the diagram's node and flow counts.
- When an update takes the focused node or flow to zero, focus moves to the nearest one still drawn: a flow hands it to its source node (then its target), a node to the next node in reading order (then the previous one). A node removed from the data hands focus to the node now in its place in reading order.
- While an animated update runs, keyboard focus stays on the node or flow it was on, and the frame being drawn shows it: the node's focus ring and the connected-path highlight.
- When a flow rises from zero, it unfurls out of its source node, as a new flow does. When it falls to zero, it thins away in place.
- A frame in which every flow is zero draws nothing, without errors.

### Plugins & Events

Subscribe to instance events with `on` (it returns an unsubscribe function), or package reusable behaviour as a `SankeyPlugin` and install it with `use`.

```js
// events
const off = sankey.on('node:click', ({id, node, originalEvent}) => {
  console.log('clicked', id);
});
// ...later
off();

// a reusable plugin: log every clicked node, cleaned up on destroy()
sankey.use({
  name: 'click-logger',
  install: ({chart, on}) => on('node:click', ({id}) => console.log('clicked', id)),
});
```

Emitted events and their payloads:

| Event | Payload | When |
| --- | --- | --- |
| `node:click` | `{ id, node, originalEvent }` | A node is clicked. |
| `node:mouseenter` | `{ id, node, originalEvent }` | The pointer enters a node. |
| `node:mouseleave` | `{ id, node, originalEvent }` | The pointer leaves a node. |
| `edge:click` | `{ source, target, value, originalEvent }` | A flow (edge) is clicked. |
| `edge:mouseenter` | `{ source, target, value, originalEvent }` | The pointer enters a flow. |
| `edge:mouseleave` | `{ source, target, value, originalEvent }` | The pointer leaves a flow. |
| `rendered` | none | After the initial render and after each `update()` settles. |
| `destroyed` | none | On `destroy()`. |
| `playback:frame` | `{ index, frame }` | The `timePlayback` plugin showed a frame (a playback step, a scrub or `goTo()`). |

A `SankeyPlugin` is `{ name, install(ctx) }`. `install` receives `{ chart, on, emit }` and may return a teardown function that runs on `destroy()`. Every subscription made through `ctx.on` is also released automatically on `destroy()`. `ctx.emit(event, payload)` sends an event to the chart's subscribers, as `timePlayback` does with `playback:frame`.

#### Built-in plugins

`pathTrace` ships with the library (importable as `pathTrace`, or `ApexSankey.plugins.pathTrace`). Installing it makes a bright pulse cascade along the connected flow path when a node is picked, ribbon by ribbon, cueing the eye to where the flow goes. It is skipped under `prefers-reduced-motion` and applies to the Sankey projection (not chord).

```js
sankey.use(pathTrace({direction: 'downstream'}));
```

| `PathTraceOptions` | Type | Default | Description |
| --- | --- | --- | --- |
| `trigger` | `'click' \| 'hover'` | `'click'` | What starts a trace. |
| `direction` | `'downstream' \| 'upstream' \| 'both'` | `'downstream'` | Which way flow is traced from the picked node. |
| `color` | `string` | `'#ffffff'` | Pulse color. |
| `duration` | `number` | `700` | Milliseconds for a pulse to cross one ribbon. |
| `stagger` | `number` | `220` | Milliseconds added per hop, so the trace cascades outward. |

`timePlayback` steps the diagram through a sequence of data frames, driven by the chart's own `update()` so topology-stable frames spring smoothly from one to the next. It ships a small control bar (play/pause + a scrubber). Importable as `timePlayback` or `ApexSankey.plugins.timePlayback`.

```js
sankey.render({...frames[0], options: sankey.options});
sankey.use(timePlayback({frames, interval: 1500, loop: true}));
```

| `TimePlaybackOptions` | Type | Default | Description |
| --- | --- | --- | --- |
| `frames` | `TimePlaybackFrame[]` | required | Ordered frames (`{ nodes, edges, label?, hold? }`). Share topology across frames for a smooth morph. |
| `interval` | `number` | `1600` | Milliseconds each frame is shown before advancing, unless the frame sets its own `hold`. |
| `autoplay` | `boolean` | `false` | Start playing on install. Ignored when the user prefers reduced motion. |
| `loop` | `boolean` | `false` | Loop back to the first frame after the last. |
| `controls` | `boolean` | `true` | Render the built-in control bar. |
| `mount` | `HTMLElement` | after the chart | Where to render the control bar. |
| `onFrame` | `(index, frame) => void` | none | Called each time the plugin shows a frame: a playback step, a scrub or `goTo()`. Not called on install. |
| `announce` | `boolean` | `true` | Announce frame changes to screen readers through a polite live region, with the frame's label. A scrub or `goTo()` is announced at once. While playing, announcements are at least 1.5 s apart so speech keeps up: the frame on screen when the gap ends is spoken, and so is the frame playback pauses or stops on. Skipped while the scrubber has focus, since it reads its own value out. |

A frame's `label` is what the bar shows, what the scrubber reads out as its value (`aria-valuetext`) and what the announcement speaks; a frame without one uses the `playbackFrameLabel` message (`Frame 2 / 75`). A frame's `hold` (milliseconds) replaces `interval` for that frame, so a story can stop on the frames it is about:

```js
const frames = years.map((y) => ({...y, label: String(y.year), hold: y.year === 2007 ? 4000 : 800}));
```

Under `locale.direction: 'rtl'` the bar is mirrored too: the button sits on the right and the scrubber runs right to left, the way the flows do.

`timePlayback()` returns the plugin, which is also its controller. Keep the reference to drive it from the page; `use()` still returns the chart, so chaining is unchanged:

```js
const playback = timePlayback({frames, controls: false, onFrame: (i, frame) => console.log(i, frame.label)});
sankey.use(playback);
playback.goTo(57); // show frame 57; playback, if running, continues from it
playback.play();
playback.pause();
playback.index; // the frame on screen
playback.playing; // whether playback is running
sankey.on('playback:frame', ({index, frame}) => {}); // the same as onFrame, as an event
```

| `TimePlaybackController` | Type | Description |
| --- | --- | --- |
| `play()` | `() => void` | Play from the frame on screen (from the first when the last is on screen and `loop` is off). |
| `pause()` | `() => void` | Stop on the frame on screen. |
| `goTo(index)` | `(index: number) => void` | Show a frame; the index is rounded and clamped, and a non-number is ignored. Called from `onFrame` or a `playback:frame` handler, it runs once every handler has seen the frame it was called for, and a call for that same frame is ignored. |
| `index` | `number` | 0-based index of the frame on screen. |
| `playing` | `boolean` | Whether playback is running. |

Before `use()` and after `destroy()` the controller does nothing, `index` reads `0` and `playing` reads `false`. Install each `timePlayback()` on one chart.

The control bar's play and pause glyphs are hidden from screen readers, and the button is named by the `playbackPlayLabel` and `playbackPauseLabel` messages, the scrubber by `playbackSliderLabel` (see [Localization & RTL](#localization--rtl)). The bar follows the diagram's theme: its text takes the label colour (`fontColor`, `--apex-sankey-label-color`, `--apx-fore`, the theme or the design system) once something sets it, and with light labels it renders its native parts dark and sits on the canvas colour the theme paints. The button and its border take `--apx-surface` and `--apx-grid`, and the scrubber `--apx-accent`. With nothing themed it keeps its light look.

`drillDown` turns a large diagram into a set of super-nodes you expand on demand: click a super-node to reveal its constituent flows, click any of its children to collapse it back. The drillable nodes get a `pointer` cursor so they read as clickable. Expanding animates the children **growing out of the super-node** (and shrinking back into it on collapse) with their ribbons — driven through the chart's own `update()` (which accepts an optional `SankeyTransition` hint for this). It is built on the pure `ApexSankey.collapseGroups` transform (also exported as `collapseGroups`), which re-routes and merges the flows of a collapsed group. Importable as `drillDown` or `ApexSankey.plugins.drillDown`; applies to the Sankey projection (not chord). Seed the initial collapsed render with `ApexSankey.collapseGroups` so there is no load-time morph.

```js
const detail = {nodes, edges};
const groups = [{id: 'Fossil', title: 'Fossil', children: ['Coal', 'Gas', 'Oil']}];
sankey.render({...ApexSankey.collapseGroups(detail, groups, ['Fossil']), options: sankey.options});
sankey.use(drillDown({...detail, groups}));
```

| `DrillDownOptions` | Type | Default | Description |
| --- | --- | --- | --- |
| `nodes` | `SankeyGraphNode[]` | required | The full, detailed leaf nodes before any collapsing. |
| `edges` | `SankeyGraphEdge[]` | required | The full, detailed flows between the leaf nodes. |
| `groups` | `DrillDownGroup[]` | required | Group definitions (`{ id, title, color?, children }`); each collapses its children into one super-node. |
| `expanded` | `string[]` | `[]` | Group ids expanded on install; every other group starts collapsed. |

### Comparison split-view

`ApexSankey.compare(element, config)` renders two diagrams of the same flow model side by side — a "before" and an "after". It outlines each flow by how it changed between them (added, removed, or changed, from the pure `diffGraphs` transform, also exported), draws a legend, and links the panels so hovering a node or flow highlights its twin in the other. It is built on the public surface only (two ordinary `ApexSankey` instances plus their `node:*` and `edge:*` events) and returns a `SankeyComparison` handle exposing `before`, `after`, the computed `diff`, and `destroy()`.

```js
const cmp = ApexSankey.compare(el, {
  before: {nodes, edges: edges2024, title: '2024'},
  after: {nodes, edges: edges2025, title: '2025'},
});
// later: cmp.destroy();
```

| `ComparisonConfig` | Type | Default | Description |
| --- | --- | --- | --- |
| `before` | `{ nodes, edges, title? }` | required | The left panel's flow graph and optional heading. |
| `after` | `{ nodes, edges, title? }` | required | The right panel's flow graph and optional heading. |
| `options` | `Partial<SankeyOptions>` | `{}` | Base options shared by both panels (each manages its own width). |
| `syncHighlight` | `boolean` | `true` | Highlight the twin node or flow in the other panel on hover (a cursor lands on a ribbon at least as readily as on a node). |
| `showDiff` | `boolean` | `true` | Outline added / removed / changed flows in each panel. |
| `showLegend` | `boolean` | `true` | Render the diff color legend below the panels. |
| `diffColors` | `{ added?, removed?, changed? }` | greens/reds/ambers | Override the diff outline colors. |

### Themes

Pass `theme` to seed a coordinated set of visual defaults in one shot. Built-in themes: `'light'` (the default look), `'dark'`, `'midnight'`, `'mint'`, and `'sunset'`. A theme ranks as a named theme: anything you set yourself still wins, and so do the `--apex-sankey-*` variables and the `--apx-*` family tokens (see [Family theme tokens](#family-theme-tokens---apx-)).

```js
const sankey = new ApexSankey(el, {theme: 'dark'});
```

Register a brand preset once, then reference it by name:

```js
ApexSankey.registerTheme('acme', {
  nodePalette: ['#ff5a5f', '#087f8c', '#5d2e8c'],
  fontColor: '#1a1a1a',
  canvasStyle: 'background: #faf7f2; box-sizing: border-box;',
});
const sankey = new ApexSankey(el, {theme: 'acme'});
```

You can also pass an inline `SankeyTheme` object directly as `theme`. A `SankeyTheme` may set any subset of the following (each maps to the option of the same name; omitted fields keep their default):

| `SankeyTheme` field | Type                | Description                                                              |
| ------------------- | ------------------- | ------------------------------------------------------------------------ |
| `nodePalette`       | `string[]`          | Ordered node fill colors, cycled across nodes without their own `color`. |
| `fontColor`         | `string`            | CSS color for node labels.                                               |
| `edgeOpacity`       | `number`            | Opacity of the flow ribbons (0–1).                                       |
| `edgeGradientFill`  | `boolean`           | Fill ribbons with a source→target gradient.                              |
| `nodeBorderColor`   | `string \| null`    | CSS color for the node border (`null` disables).                         |
| `canvasStyle`       | `string`            | CSS on the SVG root container, typically the background and border.      |
| `tooltipTheme`      | `'light' \| 'dark'` | Tooltip color preset.                                                    |

### Node labels

`nodeLabel` sets what each node's label says, which side of the node it sits on, and how small a node can be and still get one. Every field is optional.

| `NodeLabelOptions` field | Type | Default | Description |
| --- | --- | --- | --- |
| `formatter` | `(content: NodeLabelContent) => string` | `undefined` | Returns the label text. `content.node` is the node's data and `content.value` its value (the larger of its incoming and outgoing totals, unrounded). The text is never truncated; an empty string leaves that node unlabelled. |
| `position` | `NodeLabelPosition` | `'inside'` | `'inside'` faces the middle of the diagram (downstream for the first half of the columns, upstream for the rest), `'outside'` the other way, `'start'` always upstream and `'end'` always downstream. These follow the flow, so they hold under RTL and `orientation: 'vertical'` (`'start'` is above a vertical bar). Labels past the outer columns sit in the `spacing` margin: raise `spacing` until they fit. |
| `minHeight` | `number` | `undefined` | Labels nodes at least this many pixels along the value axis (height, or width when vertical); `0` labels every node with a value. A zero-value node draws nothing and is never labelled. Unset, a node must be taller than `fontSize`. |

```ts
const sankey = new ApexSankey(el, {
  nodeLabel: {
    formatter: ({node, value}) => `${node.title} ${value.toFixed(1)}`, // "Coal 7.8"
    position: 'end',
    minHeight: 4,
  },
});
```

During an animated `update()`, a label shows the new value from the first frame, and whether a node is labelled follows the height it is moving to. A label therefore appears or goes once, as the update starts, instead of popping in or out when the node crosses `minHeight` part way through.

### Localization & RTL

The diagram's screen-reader strings live in `SankeyMessages`; pass a `Partial<SankeyMessages>` via `locale.messages` to translate any subset (unset keys keep their English defaults, exported as `DEFAULT_SANKEY_MESSAGES`). Visible tooltips are localized separately via `tooltipTemplate` / `nodeTooltipTemplate`.

A message whose default is a function also takes a string template, whose `{name}` placeholders take the fields of the message's context: `playbackFrameLabel: '{position} of {total}'`, `diagramLabel: '{nodeCount} nodes, {flowCount} flows'`. This is the form the Blazor wrapper sends.

The English defaults speak numbers in English formatting, rounded to at most three decimals (three significant digits below 1, so a small flow is never read as 0). A message you supply receives the raw numbers. Zero-value flows, and nodes whose flows are all zero, are left out of the counts and summaries.

| `SankeyMessages` key | Type | Description |
| --- | --- | --- |
| `diagramLabel` | `(ctx: SankeyDiagramLabelContext) => string` | SVG root aria-label summary (node/flow counts + largest flow). |
| `nodeAriaLabel` | `(ctx: SankeyNodeLabelContext) => string` | Per-node aria-label (incoming/outgoing flow summary). |
| `edgeAriaLabel` | `(ctx: SankeyEdgeLabelContext) => string` | Per-edge aria-label. Default: `Flow from {source} to {target}: {value} units`, with `{value}` rounded (`1 unit` for exactly one). |
| `nodesGroupLabel` | `string` | aria-label for the `<g>` wrapping all nodes. Default: `'Sankey nodes'`. |
| `playbackFrameLabel` | `(ctx: SankeyPlaybackFrameContext) => string` | `timePlayback` text for a frame without a `label` (`ctx` is `{ position, total }`, 1-based). Default: `Frame {position} / {total}`. |
| `playbackPlayLabel` | `string` | aria-label of the `timePlayback` button while paused. Default: `'Play'`. |
| `playbackPauseLabel` | `string` | aria-label of the `timePlayback` button while playing. Default: `'Pause'`. |
| `playbackSliderLabel` | `string` | aria-label of the `timePlayback` scrubber. Default: `'Time frame'`. |

```ts
const sankey = new ApexSankey(el, {
  locale: {
    direction: 'rtl',
    messages: {nodesGroupLabel: 'العقد'},
  },
});
```

Default tooltip template (the built-in one rounds `value` to at most three decimals, three significant digits below 1; a template you supply gets the raw number)

```js
const tooltipTemplate = ({source, target, value}) => {
    return `
      <div style='display:flex;align-items:center;gap:5px;'>
        <div style='width:12px;height:12px;background-color:${source.color}'></div>
        <div>${source.title}</div>
        <div>=></div>
        <div style='width:12px;height:12px;background-color:${target.color}'></div>
        <div>${target.title}</div>
        <div>: ${value}</div>
      </div>
    `;
  },
```

### Expected data format

Passed data should be an object containing nodes, edges and options. Nodes, edges and options should be in below format.

- _nodes_ : Passed node object should contain id and title. _Id_ is for uniquely identifying nodes and _title_ is for node titles. It will be also used for showing tooltips for node-to-node connections.

```json
{
  "id": "1", // required
  "title": "A" // required
}
```

- _edges_ : Passed edge object should contain source, target, value and type. _source_ is id value of source node for edge, _target_ is id value of target node for edge, _value_ indicates edge size and _type_ is for grouping nodes.

```json
{
    "source": "a",    // required
    "target": "b",    // required
    "value": 1,       // required
    "type": "x",      // optional
},
```

- _options_ : ApexSankey supports two options order and alightLinkTypes.

  - _order_: optional list of layers

    If order is not specified, the nodes are automatically assigned to layers. If order is specified, it is used directly and no rank assignment or ordering algorithm takes place.

    The order structure has three nested lists: order is a list of layers, each of which is a list of bands, each of which is a list of node ids. For example,

    ```json
    {
        "order": [
            [["a", "b"]],
            [["c"]],
        ],
    },
    ```

**Example**

```js
const data = {
  nodes: [
    {
      id: 'a',
      title: 'AAA',
    },
    {
      id: 'b',
      title: 'BBB',
    },
    {
      id: 'c',
      title: 'CCC',
    },
  ],
  edges: [
    {
      source: 'a',
      target: 'c',
      value: 1,
      type: 'A',
    },
    {
      source: 'b',
      target: 'c',
      value: 2,
      type: 'A',
    },
  ],
  options: {
    order: [[['a', 'b']], [['c']]],
  },
};
```

### CSS variables

Set these on the container or any ancestor. Each ranks below an option you pass and above the `--apx-*` tokens, a named theme and the defaults.

| Variable | Sets |
| --- | --- |
| `--apex-sankey-label-color` | `fontColor` |
| `--apex-sankey-label-font-size` | `fontSize` |
| `--apex-sankey-font-family` | `fontFamily` |
| `--apex-sankey-node-width` | `nodeWidth` |
| `--apex-sankey-node-border-color` | `nodeBorderColor` |
| `--apex-sankey-node-border-width` | `nodeBorderWidth` |
| `--apex-sankey-edge-opacity` | `edgeOpacity` |
| `--apex-sankey-edge-gradient` | `edgeGradientFill` (`true` or `false`) |
| `--apex-sankey-tooltip-bg` | `tooltipBGColor` |
| `--apex-sankey-tooltip-border-color` | `tooltipBorderColor` |
| `--apex-sankey-tooltip-font-color` | `tooltipFontColor` |
| `--apex-sankey-tooltip-theme` | `tooltipTheme` (`light` or `dark`) |
| `--apex-sankey-focus-color` | The keyboard focus ring (default `#005FCC`; with the [Ignite UI add-on](#design-systems-ignite-ui) loaded, `--apx-accent` or the design system's primary below it) |
| `--apex-sankey-particle-color` | The `particleFlow` particles (default `rgba(255,255,255,0.9)`) |

After changing them without a render, call `refreshTokens()`.

## Family theme tokens (`--apx-*`)

Every chart in the ApexCharts family reads the same five root tokens, so a page can state its brand once and have trees, flow diagrams, Gantt charts and plots all follow:

| Token                               | Role                                                             |
| ----------------------------------- | ---------------------------------------------------------------- |
| `--apx-accent`                      | The colour that means interactive or selected                    |
| `--apx-fore`                        | Text and anything that must stay legible on the surface          |
| `--apx-grid`                        | Hairlines: borders, gridlines, connectors                        |
| `--apx-surface`                     | The plane content sits on                                        |
| `--apx-series-1` … `--apx-series-N` | An ordered categorical palette (1-based, stops at the first gap) |

```css
:root {
  --apx-accent: #5b21b6;
  --apx-fore: #101828;
  --apx-grid: #e4e7ec;
  --apx-surface: #ffffff;
}

@media (prefers-color-scheme: dark) {
  :root {
    --apx-fore: #f8fafc;
    --apx-grid: #334155;
    --apx-surface: #0f172a;
  }
}
```

Custom properties inherit, so declaring them on `:root` reaches every chart on the page. Every styling option resolves through the same order as the rest of the family, higher wins:

```
option you passed  >  --apex-sankey-* variable  >  --apx-* token  >  named theme  >  design system  >  built-in default
```

An option counts as passed when it is in the options you gave the constructor, even at its default value. Options you did not pass rank last, so a variable or a token themes them. "Named theme" covers a Sankey theme (`theme: 'dark'`), the dark tooltip preset (`tooltipTheme: 'dark'`, which the `dark` and `midnight` themes set) and a family theme registered under the same name. `--apx-font-family` sets `fontFamily` the same way.

### Named themes

`registerTheme` from `apex-commons` records a named set of tokens on a registry shared by the whole family, so a brand theme registered once from any product is resolvable by name from all of them:

```js
import {registerTheme} from 'apex-commons';

registerTheme('acme', {
  tokens: {accent: '#5b21b6', fore: '#101828', grid: '#e4e7ec', surface: '#ffffff'},
});
```

A named theme's tokens sit one layer below the CSS `--apx-*` tokens, so the cascade still wins over the registry.

Reference it through the `theme` option, alongside the Sankey-specific named themes described in [Themes](#themes). The two registries are complementary: a Sankey theme carries diagram-specific defaults (palette, edge opacity, canvas style), while a family theme carries the cross-product token roles.

### Design systems (Ignite UI)

Ignite UI theming is an add-on. Load it once and diagrams follow the Ignite UI theme on the page: the node palette, label text, the focus ring, the font, the tooltip, light or dark.

```js
import 'apexsankey/ignite-ui';
```

Without a bundler, load `apexsankey.ignite-ui.min.js` with a script tag, before or after `apexsankey.min.js`. Load it before the first render: a diagram rendered earlier picks it up on its next `render()` or `refreshTokens()`. `designSystem: false` turns it off for one diagram. Without the add-on the `--ig-*` tokens are ignored, with no error; the `--apx-*` tokens work either way.

The add-on also themes ApexTree and ApexGantt on the same page; with several of them, load it from the newest package. ApexCharts charts take their own add-on, `apexcharts/features/ignite-ui`. That one themes diagrams as well, but from a script tag only once `apexcharts.js` has loaded, so on a script-tag page load `apexsankey.ignite-ui.min.js` (or `apex-commons.ignite-ui.min.js`) for the diagrams.

With the add-on loaded, on a page that loads an Ignite UI theme, the diagram reads its tokens as the lowest-ranked layer above the built-in defaults: the node palette from the theme's colour families (`--ig-primary-seed`, `--ig-secondary-seed`, and so on, with the built-in palette filling any row the theme does not declare), label text from `--ig-gray-800`, `fontFamily` from `--ig-font-family`, the keyboard focus ring from `--ig-primary-seed`, the tooltip border from `--ig-gray-300`, and (from Ignite UI 7.5.0) the tooltip surface and text from `--ig-surface-overlay` and its contrast colour. Anything above it (an option you passed, an `--apex-sankey-*` variable, an `--apx-*` token, a named theme) still wins.

When the sheet declares a dark variant and nothing set `tooltipTheme`, the tooltip renders dark. Tooltip colours from the design system apply only while the tooltip theme matches the sheet's variant. Turn the layer off with `designSystem: false`, or every token read with `tokens: false`.
