# Dowel Dome Connectors

Organic, 3D-printable hubs for building geodesic domes and polyhedra from plain wooden dowels. Each hub is a soft blend of a core and one sleeve per strut, with blind holes that keep their exact size no matter how the shape is tuned. Optional eyelets in every triangle corner take a canopy or a sail.

**[Open the generator](https://itsjute.github.io/dowel-dome-connectors/)**: pick a dome, set the dowel size, fly through the dome station by station and download a ZIP with one STL per hub type, a cut list and a parts list.

![The generator, showing the six-way hub of a 2V dome with eyelets](docs/img/generator.jpg)

## What the generator does

| Station | What you set | What you get |
| --- | --- | --- |
| Shape | Geodesic 1V–6V, dodecahedron, cube, octahedron, tetrahedron; height (full hemisphere or a flatter cap); size by base Ø or sphere radius | Height, base Ø, hub and strut counts |
| Dowel | Diameter, clearance per side, socket depth, minimum stop | Socket Ø and the stop, which grows on its own when struts sit close together |
| Hubs | Wall, core radius, blend, end rounding | Identical hubs grouped into types, a single STL per type |
| Eyelets | On/off, opening Ø, ring thickness, offset | One ring per triangle corner, never cutting into a socket |
| Cut | Stock length, saw kerf | Cut length per strut type and a cutting plan (first-fit decreasing) |
| Export | Mesh resolution (0.45 / 0.6 / 0.9 mm grid) | `hubs/*.stl`, `cut-list.csv`, `parts-list.md`, `parameters.json` |

Cut length = distance between hub centres − 2 × stop. In the STL files the hub axis (+Z) points away from the dome centre. A 2V hemisphere with a 0.6 m sphere radius needs 26 hubs in four types and 65 struts in two lengths (30 × A, 35 × B, chord factors 0.54653 and 0.61803).

The hubs are built in the browser from a signed distance field (core sphere and rounded sleeves joined with a smooth minimum, eyelets as tori), meshed with marching tetrahedra and smoothed back onto the surface. The meshes are closed and manifold, and the sockets hold their diameter to 0.001 mm.

Print one hub first and check the fit; adjust the clearance if needed.

## Blender model

`hardware/dowel-connectors.blend` (Blender 5.x, units in mm) holds the same idea as Geometry Nodes, plus a cross connector for two dowels passing each other:

| Scene | Modifier | Parameters |
| --- | --- | --- |
| Dome Hub | `Dome Hub` | Reference solid (cube, octahedron, dodecahedron, icosahedron, geodesic 2V/4V or a custom mesh whose edges are the struts), dome radius, hub index, dowel diameter, clearance, socket depth, stop, wall, core radius, blend, rotation. The info line shows strut count, smallest angle, stop and dowel cut lengths. |
| Cross Connector | `Cross Connector` | Dowel A/B diameter, clearance, crossing angle, axis distance, wall, sleeve lengths, bridge radius, blend |

Both shapes are blended in a volume, turned into a mesh and only then get their holes subtracted as exact cylinders, so the fit never changes with the form. Turn off **Show dowels** before exporting an STL.

![Five-way hub of a 2V dome](docs/img/dome-hub-2v-five-way.jpg)

![Cross connector for two 10 mm dowels](docs/img/cross-connector.jpg)

Both scenes come with a bright product-shot studio (sage backdrop, soft boxes, film grain on the background only). The textures are CC0, see `hardware/textures/SOURCES.md`.

## Files

| File | What it is |
| --- | --- |
| `docs/index.html` | The generator (Three.js, one self-contained page), served by GitHub Pages |
| `hardware/dowel-connectors.blend` | Parametric Geometry Nodes model with materials, lights and cameras |
| `hardware/textures/` | CC0 wood and plastic textures used by the model |
| `docs/img/` | Product shots and a screenshot of the generator |

## License

MIT, see [LICENSE](LICENSE). The textures are CC0 (Poly Haven, ambientCG).
