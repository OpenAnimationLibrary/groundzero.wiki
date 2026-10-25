Start with the features and processes that distinguish the programs. Features found in only one of the four compared programs come first, followed by features shared by some forks.

**Checked:** October 25, 2026, against the development branches listed under Sources. **Yes** means implemented in the checked source; **No** means that specific integrated feature is absent from the checked branch; **?** means unverified. Descriptive cells identify differing implementations of a shared feature. These are source comparisons, not a certification of released builds or equal behavior.

## Unique among these programs: dedicated storyboarding

**Ztoryc is the only program in this comparison with a dedicated shot-based storyboarding workflow and its own storyboard/animatic panels.** The Preproduction Board shared by these applications is compared separately below.

| Feature or process | OpenToonz | Tahoma2D | Ztoryc | Groundzero |
|---|---|---|---|---|
| [Storyboard panel with shots, panels, dialogue and durations](https://github.com/matitanimata/ztoryc/blob/f1606b0bd5c2df45be280128a423365368825ce4/README.md#storyboard-board-room) | No | No | Yes | No |
| [Dedicated animatic timeline with shot blocks, razor/ripple editing and audio tracks](https://github.com/matitanimata/ztoryc/blob/f1606b0bd5c2df45be280128a423365368825ce4/README.md#animatic-animatic-room) | No | No | Yes | No |
| [Screenplay import: Final Draft, Fountain, DOCX, ODT and text](https://github.com/matitanimata/ztoryc/blob/f1606b0bd5c2df45be280128a423365368825ce4/toonz/sources/toonz/ztoryscriptpanel.h) | No | No | Yes | No |
| [Storyboard PDF with panel timing, dialogue and camera annotations](https://github.com/matitanimata/ztoryc/blob/f1606b0bd5c2df45be280128a423365368825ce4/toonz/sources/toonz/storyboardpanel.cpp) | No | No | Yes | No |
| [Export storyboard shots as individual .tnz scenes](https://github.com/matitanimata/ztoryc/blob/f1606b0bd5c2df45be280128a423365368825ce4/toonz/sources/toonz/storyboardpanel.h) | No | No | Yes | No |
| [Camera-move and light-direction annotations on storyboard panels](https://github.com/matitanimata/ztoryc/blob/f1606b0bd5c2df45be280128a423365368825ce4/README.md#storyboard-board-room) | No | No | Yes | No |

## Unique among these programs: production and drawing processes

| Feature or process | OpenToonz | Tahoma2D | Ztoryc | Groundzero |
|---|---|---|---|---|
| [Production Tracker panel for shots, assets and team](https://github.com/matitanimata/ztoryc/blob/f1606b0bd5c2df45be280128a423365368825ce4/toonz/sources/toonz/ztoryproductionpanel.cpp) | No | No | Yes | No |
| [Kitsu synchronization of shots, assets, task states and breakdowns](https://github.com/matitanimata/ztoryc/blob/f1606b0bd5c2df45be280128a423365368825ce4/toonz/sources/toonz/ztorykitsusync.h) | No | No | Yes* | No |
| [Generate / Update Auto-Matte as a separate linked drawing level](https://github.com/matitanimata/ztoryc/blob/f1606b0bd5c2df45be280128a423365368825ce4/toonz/sources/toonz/ztoryautomatte.h) | No | No | Yes | No |

**Kitsu note (*):** synchronization is implemented in the current source and connected to the Production Tracker. It requires a configured Kitsu server/account. Ztoryc's README still lists it under Roadmap; this entry follows the implementation. No live synchronization test was performed for this comparison.

## Unique among these programs: 3D FX and PDF pages

| Feature or process | OpenToonz | Tahoma2D | Ztoryc | Groundzero |
|---|---|---|---|---|
| [GLB Model FX: render a 3D model inside the FX schematic](https://github.com/OpenAnimationLibrary/groundzero/blob/d3da98fdc5f7de4508a86f3f7ed895273838f7f2/doc/glb_model_fx.md) | No | No | No | Yes |
| [Embedded GLB animation playback, including skeletal skinning](https://github.com/OpenAnimationLibrary/groundzero/blob/d3da98fdc5f7de4508a86f3f7ed895273838f7f2/doc/glb_model_fx.md#embedded-animation-playback) | No | No | No | Yes |
| [3D Transformer FX with on-canvas translate, rotate and scale controls](https://github.com/OpenAnimationLibrary/groundzero/blob/d3da98fdc5f7de4508a86f3f7ed895273838f7f2/doc/transform3d_fx.md) | No | No | No | Yes |
| [Image Plane FX: place raster imagery on a transformable 3D plane](https://github.com/OpenAnimationLibrary/groundzero/blob/d3da98fdc5f7de4508a86f3f7ed895273838f7f2/doc/image_plane_fx.md) | No | No | No | Yes |
| [3D LUT Bake FX: apply a .cube or .3dl look to rendered output](https://github.com/OpenAnimationLibrary/groundzero/blob/d3da98fdc5f7de4508a86f3f7ed895273838f7f2/doc/development/3d-lut-bake-fx.md) | No | No | No | Yes |
| [Import PDF pages as a PNG drawing sequence](https://github.com/OpenAnimationLibrary/groundzero/blob/d3da98fdc5f7de4508a86f3f7ed895273838f7f2/toonz/sources/toonz/importpdf.cpp) | No | No | No | Yes* |
| [Export rendered scene frames or full-color raster drawings as PDF pages](https://github.com/OpenAnimationLibrary/groundzero/blob/d3da98fdc5f7de4508a86f3f7ed895273838f7f2/toonz/sources/toonz/exportpdf.cpp) | No | No | No | Yes |

**PDF import note (*):** requires Poppler's pdftoppm configured in Preferences > Encoder/Decoder. Groundzero's drawing/frame PDF export and Ztoryc's storyboard PDF are different processes. The Export Xsheet to PDF command is a separate, shared feature. Display calibration LUTs and ordinary 2D column/FX transforms are also separate from the specific LUT Bake and 3D FX listed here.

## Shared features with different implementations

| Feature or process | OpenToonz | Tahoma2D | Ztoryc | Groundzero |
|---|---|---|---|---|
| Preproduction Board | Original | Updated | Updated | Original |

**Original:** a scene browser pointed at the project's scenes folder, with single-click scene opening ([OpenToonz source](https://github.com/opentoonz/opentoonz/blob/b2ebe16b6e9d5fb5caaed28f11dfa6e639b8ebae/toonz/sources/toonz/tpanels.cpp); [Groundzero source](https://github.com/OpenAnimationLibrary/groundzero/blob/d3da98fdc5f7de4508a86f3f7ed895273838f7f2/toonz/sources/toonz/tpanels.cpp)).

**Updated:** a dedicated PreproductionBoard implementation with a draggable file list, saved/reloaded .tnzbrd boards, Quick Play and thumbnail wrapping ([Tahoma2D source](https://github.com/tahoma2d/tahoma2d/blob/0ca33cb8af95d8b1648889d336e50e23dd9cfb2b/toonz/sources/toonz/preproductionboard.cpp); [Ztoryc source](https://github.com/matitanimata/ztoryc/blob/f1606b0bd5c2df45be280128a423365368825ce4/toonz/sources/toonz/preproductionboard.h)). Ztoryc also has the separate storyboard/animatic workflow listed first on this page.

## Features shared by some forks

| Feature or process | OpenToonz | Tahoma2D | Ztoryc | Groundzero |
|---|---|---|---|---|
| [Folder columns for grouping the Xsheet/Timeline](https://github.com/tahoma2d/tahoma2d/blob/0ca33cb8af95d8b1648889d336e50e23dd9cfb2b/toonz/sources/include/toonz/txshfoldercolumn.h) | No | Yes | Yes | No |
| [Column Alpha Lock](https://github.com/tahoma2d/tahoma2d/blob/0ca33cb8af95d8b1648889d336e50e23dd9cfb2b/toonz/sources/toonz/xshcolumnviewer.cpp) | No | Yes | Yes | No |
| [Loop Frames command](https://github.com/tahoma2d/tahoma2d/blob/0ca33cb8af95d8b1648889d336e50e23dd9cfb2b/toonz/sources/toonz/cellselection.cpp) | No | Yes | Yes | No |
| [Brush Tips selector for Raster and Smart Raster brushes](https://github.com/tahoma2d/tahoma2d/blob/0ca33cb8af95d8b1648889d336e50e23dd9cfb2b/toonz/sources/toonzqt/brushtippopup.cpp) | No | Yes | Yes | No |
| [Stylus Settings popup for brush response configuration](https://github.com/tahoma2d/tahoma2d/blob/0ca33cb8af95d8b1648889d336e50e23dd9cfb2b/toonz/sources/include/toonzqt/stylusconfigpopup.h) | No | Yes | Yes | No |
| [Vector Inspector panel](https://github.com/tahoma2d/tahoma2d/blob/0ca33cb8af95d8b1648889d336e50e23dd9cfb2b/toonz/sources/toonz/vectorinspector.h) | No | Yes | Yes | No |

Column Alpha Lock is separate from a brush's alpha-lock option. Loop Frames refers to Tahoma2D's named command, rather than ordinary Repeat or cyclic playback. Stylus Settings refers to the dedicated popup, rather than basic pressure sensitivity. Brush Tips refers to the dedicated selector, rather than every form of patterned or MyPaint brush.

## Common tools and further comparisons

Most main tools are shared across these programs. Their presence, alternate names and guide-tool differences are recorded in [Main Tools](https://github.com/OpenAnimationLibrary/groundzero/wiki/Feature-Comparison-%E2%80%90-Main-Tools).

This is an initial selection of 23 comparisons, not an exhaustive catalogue. Shared tool names do not imply that every mode or option is identical. Further differences can be added as they are verified. Production activity belongs in a separate log.

## Sources

Feature links point to documentation or implementation at the checked revision. Comparisons also inspected command registration, application/tool build lists, column types, brush implementations and the complete repository file trees. Open branches and unmerged PRs are outside this snapshot.

| Program | Branch | Checked revision |
|---|---|---|
| OpenToonz | master | [b2ebe16b6e9d](https://github.com/opentoonz/opentoonz/tree/b2ebe16b6e9d5fb5caaed28f11dfa6e639b8ebae) |
| Tahoma2D | master | [0ca33cb8af95](https://github.com/tahoma2d/tahoma2d/tree/0ca33cb8af95d8b1648889d336e50e23dd9cfb2b) |
| Ztoryc (matitanimata) | master | [f1606b0bd5c2](https://github.com/matitanimata/ztoryc/tree/f1606b0bd5c2df45be280128a423365368825ce4) |
| Groundzero | edition | [d3da98fdc5f7](https://github.com/OpenAnimationLibrary/groundzero/tree/d3da98fdc5f7de4508a86f3f7ed895273838f7f2) |
