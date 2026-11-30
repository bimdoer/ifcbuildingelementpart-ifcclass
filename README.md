# IfcBuildingElementPart → IfcWall / IfcCovering

Layer-based walls are often exported to IFC as an `IfcWall` that aggregates one `IfcBuildingElementPart` per layer (e.g. Archicad *"Split complex elements"*). The parts have `PredefinedType = NOTDEFINED`, so a receiving application cannot tell a load-bearing core from a render or an insulation layer.

This repository shows two ways to fix that:

| Notebook | What it does | Dependencies |
|---|---|---|
| [`add_cset_customproperties.ipynb`](notebooks/add_cset_customproperties.ipynb) | Keeps the structure and adds `Cset_CustomProperties` (`IfcClassification`, `PreDefinedType`) to each layer as a classification hint. | Python standard library only |
| [`reclassify_building_element_parts.ipynb`](notebooks/reclassify_building_element_parts.ipynb) | Turns each part into a real `IfcWall` (`SOLIDWALL`) or `IfcCovering` (`CLADDING`), removes the parent container and recalculates `Qto_WallBaseQuantities` / `Qto_CoveringBaseQuantities` from the geometry (IFC4 definitions). | `ifcopenshell`, `numpy`, `pandas` |

The reclassification uses this priority: explicit `Cset_CustomProperties` on the part → material/name keywords → thickest layer becomes the wall.

## Quick start

Requires [uv](https://docs.astral.sh/uv/getting-started/installation/).

```bash
git clone <repo-url>
cd ifcbuildingelementpart-ifcclass
uv sync                 # creates .venv with Python 3.12 and all dependencies
uv run jupyter lab      # open and run the notebooks
```

In VS Code, select the interpreter in `.venv` as the notebook kernel instead.

To run a notebook headless:

```bash
uv run jupyter nbconvert --to notebook --execute --inplace notebooks/reclassify_building_element_parts.ipynb
```

## Repository structure

```
├── data/        source IFC model
├── notebooks/   the two notebooks
├── output/      IFC files written by the notebooks
├── pyproject.toml
└── uv.lock
```

| File | Description |
|---|---|
| `data/AC28_reference-view-comparison-walls-coverings-etics-layerbased.ifc` | Source model (Archicad 28, IFC4 Reference View). The same ETICS wall build-up modelled three ways: layer-based wall with parts, separate elements, wall with typed parts. |
| `output/AC28_…_cset.ifc` | Output of `add_cset_customproperties.ipynb`. |
| `output/AC28_…_reclassified.ifc` | Output of step 1 of `reclassify_building_element_parts.ipynb` (reclassified, parent removed). |
| `output/AC28_…_reclassified_qto.ifc` | Output of step 2 (with recalculated base quantities). |

Paths in the notebooks are relative to the `notebooks/` folder (Jupyter and VS Code run notebooks there by default).

To use your own model, put it in `data/` and change `SRC` / `DST` or `INPUT_IFC` in the parameter cell of the notebook. In the reclassification notebook, the rules (`KEYWORD_RULES` etc.) are in the **Configuration** cell.

Running a notebook again overwrites its output files with new GlobalIds.
