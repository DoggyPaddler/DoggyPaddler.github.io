# Front Panel Icons

A self-contained Web Components library with 58 devices and decorative objects. Copy **front-panel-icons.js** to your site. No other file is required at runtime.

```html
<script src="./front-panel-icons.js" defer></script>
<device-icon name="imac-m6" color="blue" size="128"></device-icon>
<device-icon name="nokia-3310" size="64" animated></device-icon>
<device-icon name="art-tides" size="240" view="device"></device-icon>
```

`name` is the icon identifier (not the HTML `id`). Repeat tags freely. Original IDs such as `c-imacm6` also work as aliases.

- `size`: the square display box in pixels, default 64. Artwork is centered, aspect ratio preserved. CSS width/height may override the host for responsive layouts.
- `view="icon"` (default): uses the original square icon drawing. `view="device"`: uses the full drawing at its original proportions, fitted inside the box. Decorative objects use their original drawing in either mode.
- `color`: use a color ID from the demo or `FrontPanelIcons.get(name).colors`. It can be changed at runtime. Omit to use the current source default.
- `animated`: play continuously. Omit for hover/focus motion. `animated="false"` also disables continuous motion. The user's reduced-motion preference takes precedence.
- `aria-label`: optional custom accessible label.

```js
const icon = document.querySelector('device-icon');
icon.color = 'green';
icon.size = 160;
icon.animated = true;
FrontPanelIcons.list(); // names, labels, palette IDs, source card IDs, and dimensions
FrontPanelIcons.get('imac-m6');
```

Styles are isolated in Shadow DOM. A constructed stylesheet and lazily parsed templates are shared across instances; SVG references receive unique IDs. Offscreen animations pause. No source-page UI or event handlers are imported. Color controls stay in the host page: set the `color` attribute to choose a variant.

`icons-demo.html` is the visual catalog and snippet builder. `manifest.json` lists every name and palette. The generated bundle includes screen and logo data, and is approximately 4 MiB before HTTP compression. Serve it with normal JavaScript MIME type and compression on a website; local files also work in modern browsers. No hosting or deployment is performed.

Front Panel.html consumes the library for its cards and detail view. scenes.html is the independent arrangement editor and uses the same library for every placed object. It contains object metadata and controls, not duplicated device artwork or device-specific drawing CSS. Copy HTML exports a component tag. The library is the shared artwork source; rebuild it after changing or adding an icon. Standalone pages do not depend on Front Panel.html. The original artwork/animation remains as authored; packaging is not a redraw.

## Scenes

Open Scenes from Front Panel to carry over the previous wall layout. The standalone scenes.html has no icon/device/size mode controls. Create blank scenes, copy the current arrangement, or start with the hi-fi wall preset; rename, switch, and delete scenes from its top toolbar. Each scene stores its own dimensions, objects, per-object colors, starting layout, and camera. Layouts save to this browser automatically. Existing wall data is imported without overwriting existing scenes.

Use Export JSON in Scenes to download a backup of all scenes (including object colors, positions, dimensions, camera, and starting layout). Import JSON validates the entire file and appends its scenes without replacing existing scenes; duplicate names are renamed. Invalid JSON or unavailable objects leave the collection unchanged.

The Scenes Background tab provides Wall, Brick, Paint, Wood, Marble, and Metal panels. Material, color, texture strength, and world-relative pattern scale are saved per scene, copied with scenes, and included in JSON backups. Older files use the compatible light wall default.

Environment replaces the Background tab: Wall, Wall + Floor, or Floor. Each surface has its own material, color and texture settings. In split layouts, adjust Floor height with the slider or drag the divider (arrow keys adjust it while focused). Switching environment modes never moves objects. Environment settings and the floor proportion are stored per scene, copied/reset with its layout, and included in JSON backups. Legacy background-only files retain wall-only layouts.


## Page inventory: JSON manifest

`front-panel-icons.js` supplies drawings and animation. `front-panel-icons.manifest.json` is the authoritative inventory and presentation metadata for Front Panel (Icon Library), Scenes, and Icons Demo. Page lists use `FrontPanelManifest`, not `FrontPanelIcons.list()`.

Manifest entries include name/sourceId, category, finishes and swatch styles, faces, and `presentation`: gallery visibility/order, title, spec, year suffix, motion, reference, drawing dimensions, and scene visibility/order/uniform mm conversion/warning. Keep sourceId stable to preserve existing scene files.

When served over HTTP the pages fetch the JSON on every load. For direct file:// use, browser security blocks ordinary JSON fetch; the pages use a generated `fp-manifest-cache` copied from that same JSON. Never edit the cache manually. After changing the manifest or icon library, synchronize/build with:

```sh
python3 /Users/dondondog/Projects/retro-disk-portfolio-fixed/front-panel-components/build.py --install
```

This retains presentation metadata from the manifest, rebuilds the drawing library, updates the manifest, installs the shared loader/card renderer, and refreshes the three HTML caches. No per-device HTML edits are required. The manifest is exported as plain JSON, not mixed with executable drawing code. Scenes creates detail cards on demand.
