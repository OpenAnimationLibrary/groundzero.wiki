Main tools available in OpenToonz and selected forks. The tables compare tool presence; individual options and behaviors can be compared on later pages.

**Checked:** October 25, 2026. **Basis:** the development branches listed under Sources, rather than a particular released installer.

**Yes** = tool registered and included in the build. **No** = no separate tool of that name in the checked source. **?** = not yet verified. A named equivalent is shown where the application uses another name. Toolbar visibility can depend on the room, selected level type, and expanded/collapsed tool list.

## Drawing and painting

| Tool | OpenToonz | Tahoma2D | Ztoryc | Groundzero |
|---|---|---|---|---|
| Selection | Yes | Yes | Yes | Yes |
| Brush | Yes | Yes | Yes | Yes |
| Geometric / Geometry | Geometric | Geometry | Geometry | Geometric |
| Type | Yes | Yes | Yes | Yes |
| Fill | Yes | Yes | Yes | Yes |
| Paint Brush | Yes | Smart Raster Paint | Smart Raster Paint | Yes |
| Eraser | Yes | Yes | Yes | Yes |
| Tape | Yes | Yes | Yes | Yes |
| Finger | Yes | Yes* | Yes* | Yes |

**Finger note (*):** Tahoma2D and Ztoryc retain the Finger tool implementation and command, but omit its button from the main toolbar.

## Vector editing

| Tool | OpenToonz | Tahoma2D | Ztoryc | Groundzero |
|---|---|---|---|---|
| Control Point Editor | Yes | Yes | Yes | Yes |
| Pinch | Yes | Yes | Yes | Yes |
| Pump | Yes | Yes | Yes | Yes |
| Magnet | Yes | Yes | Yes | Yes |
| Bender | Yes | Yes | Yes | Yes |
| Iron | Yes | Yes | Yes | Yes |
| Cutter | Yes | Yes | Yes | Yes |

## Animation and rigging

| Tool | OpenToonz | Tahoma2D | Ztoryc | Groundzero |
|---|---|---|---|---|
| Animate | Yes | Yes | Yes | Yes |
| Skeleton | Yes | Yes | Yes | Yes |
| Tracker | Yes | Yes | Yes | Yes |
| Hook | Yes | Yes | Yes | Yes |
| Plastic | Yes | Yes | Yes | Yes |

## Picking, measurement, and drawing guides

| Tool | OpenToonz | Tahoma2D | Ztoryc | Groundzero |
|---|---|---|---|---|
| Style Picker | Yes | Yes | Yes | Yes |
| RGB Picker | Yes | Yes | Yes | Yes |
| Ruler | Yes | Yes | Yes | Yes |
| Perspective Grid | No† | Yes | Yes | No† |
| Symmetry | No† | Yes | Yes | No† |
| Edit Assistants | Yes | No | Yes | Yes |

† OpenToonz and Groundzero provide perspective and replication/mirror guides through Edit Assistants. “No” here refers to the separate Perspective Grid and Symmetry tools used by Tahoma2D and Ztoryc; it does not mean those drawing workflows are unavailable. Ztoryc includes both systems. Their detailed capabilities need a separate comparison.

## Viewer navigation

| Tool | OpenToonz | Tahoma2D | Ztoryc | Groundzero |
|---|---|---|---|---|
| Zoom | Yes | Yes | Yes | Yes |
| Rotate | Yes | Yes | Yes | Yes |
| Hand | Yes | Yes | Yes | Yes |

## Sources

Source inspection confirms tool registration, toolbar entries, and build inclusion. It does not certify identical behavior or interactive testing in every application.

| Application | Branch | Source snapshot |
|---|---|---|
| OpenToonz | master | [b2ebe16b6e9d](https://github.com/opentoonz/opentoonz/tree/b2ebe16b6e9d5fb5caaed28f11dfa6e639b8ebae) |
| Tahoma2D | master | [0ca33cb8af95](https://github.com/tahoma2d/tahoma2d/tree/0ca33cb8af95d8b1648889d336e50e23dd9cfb2b) |
| Ztoryc (matitanimata) | master | [f1606b0bd5c2](https://github.com/matitanimata/ztoryc/tree/f1606b0bd5c2df45be280128a423365368825ce4) |
| Groundzero | edition | [d3da98fdc5f7](https://github.com/OpenAnimationLibrary/groundzero/tree/d3da98fdc5f7de4508a86f3f7ed895273838f7f2) |

In each snapshot, tool names and command registration are in `toonz/sources/toonz/mainwindow.cpp`; build inclusion is in `toonz/sources/tnztools/CMakeLists.txt`. Toolbar entries are in `toonz/sources/toonz/toolbar.cpp` for OpenToonz/Groundzero and `toonz/sources/toonz/toolbar.h` for Tahoma2D/Ztoryc.
