# Elan 333 3D model

An unofficial 3D model of the Elan 333, a cruiser-racer with a hull length of 9.99 m, designed by Rob Humphreys and built by Elan in Slovenia.

![Exterior seen from the bow](images/exterior_forward.jpg)

## Disclaimer

**These are not official dimensions or shapes.** The model has been recreated from photographs, brochure drawings and published main dimensions. It is not based on yard drawings, CAD data or a survey of a boat.

- Shapes, positions and dimensions are approximate, and some details are estimates.
- Equipment and layout follow one particular boat and may differ from other boats, model years and versions.
- Do not use the model for manufacturing, structural or stability calculations, navigation, or ordering parts that must fit. Measure the actual boat instead.
- The files are provided as is, without warranty of any kind.

This project is not affiliated with or endorsed by Elan or the designer. Product and company names belong to their respective owners.

## Files

| File | Content |
|---|---|
| `elan333_exterior.usdz`, `.glb`, `_obj.zip` | Hull, deck, keel, rudder, rig and deck equipment, without sails |
| `elan333_interior.usdz`, `.glb`, `_obj.zip` | Interior and hull with keel, rudder and saildrive; deck and headliner removed |
| `elan333_hull_keel_rudder.step` | Hull, keel and rudder only, as NURBS surfaces |

- **CAD:** start with the STEP file. The other formats are triangle meshes.
- **Blender and other 3D tools:** use GLB or OBJ.
- **iPhone, iPad and Mac:** USDZ opens directly in Quick Look, including AR.

## Units and axes

| Format | Unit | Forward | Up | Sideways |
|---|---|---|---|---|
| USDZ, GLB | metre | +X | +Y | +Z is starboard |
| OBJ | metre | +X | +Z | +Y is port |
| STEP | millimetre | +X | +Z | +Y is port |

The origin is on the centreline at the waterline, 5 m aft of the bow. OBJ files do not store units, and some CAD programs ignore them, so check the scale after import: the hull is 9.99 m long, as stated in the brochure.

## Images

| | |
|---|---|
| ![Exterior from astern](images/exterior_aft.jpg) | ![Side view with rig](images/exterior_side.jpg) |
| ![Interior cutaway](images/interior_cutaway.jpg) | ![Saloon](images/interior_saloon.jpg) |
| ![Galley](images/interior_galley.jpg) | |

The saloon and galley images show the headliner, windows and curtains, which are not included in the interior files.

## License

Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). See [LICENSE](LICENSE).

You may share and adapt the model, also commercially, if you give credit, link to the license and indicate any changes. Suggested credit:

> "Elan 333 3D model" by johansolve, https://github.com/johansolve/elan333-3d-model, CC BY 4.0
