## This is a test with a second change

# KiCad library collection

This folder holds your own KiCad parts.

- `Symbols/` holds one `Atomic_<KiCad symbol library>.kicad_sym` file per category, such as `Atomic_Connector`.
- `Footprints/Atomic_Footprints.pretty/` holds every footprint.
- `3DModels/` holds the 3D models, one `<MPN>.<ext>` file per part, linked as `${CUSTOM_3DMODEL_DIR}/<file>`.

Every part in an `Atomic_` library follows the atomic rule:

- `MPN` and `Manufacturer` are set
- `Footprint` resolves to exactly one `Lib:FP`
- `Value` is the `MPN`
- `Datasheet` and `Description` are set
- its 3D model file exists

This folder is its own git repository on branch main. Nothing was committed when it was created: commit your first part from the import window.
