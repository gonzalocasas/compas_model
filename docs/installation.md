# Installation

COMPAS Model requires Python 3.12 or newer. The project is continuously tested
with Python 3.12, 3.13, and 3.14.

## Minimal

```bash
pip install compas_model
```

## Viewer

```bash
pip install "compas_model[viz]"
```

The viewer is optional and is not required for model construction, geometry
algorithms, collision detection, contact detection, or headless tests.

## Precise mesh collision

Precise mesh-surface collision uses the optional Coal backend. Coal is
available from PyPI, so it can be installed through the project extra:

```bash
pip install "compas_model[collision]"
```

PyPI wheel availability depends on the Python version and operating system. A
source installation additionally requires Coal's native build dependencies.
For a predictable compiled installation across supported platforms, use
conda-forge instead:

```bash
conda install -c conda-forge coal
```

See the [Coal package on PyPI](https://pypi.org/project/coal/) for the currently
published source distribution and platform wheels.

## BRep backends

BRep elements, precise BRep collision, BRep contacts, sectioning, and clipping
use the core COMPAS `Brep`, which needs a backend to plug into it. COMPAS Model
works with any backend that implements the operations it uses, and does not
depend on one. Install one of them in the same environment:

```bash
pip install compas_model "compas_brep[occ]"
```

```bash
pip install compas_model compas_occt
```

```bash
conda install -c conda-forge compas_occ
```

COMPAS BRep and COMPAS OCCT are installed from PyPI, and COMPAS OCC from
conda-forge. The backend has to implement `Brep.from_polygon` and
`Brep.distance_to_brep` of COMPAS 3.1. Install only one OCC backend per
environment.

## Complete optional setup

To use precise mesh collision, BRep operations, and the viewer in one
environment:

```bash
pip install "compas_model[collision,viz]" "compas_brep[occ]"
```

## Development

```bash
git clone https://github.com/blockresearchgroup/compas_model.git
cd compas_model
uv sync --frozen --group dev --group docs
```

Run the same non-optional checks used by continuous integration:

```bash
uv run ruff check .
uv run ruff format --check .
uv run pyright --project .github/pyright-core.json
uv run pytest
```

The core Pyright configuration covers the package source and typing consumer
examples that do not require optional backends. Executable examples under
`examples/` are checked in the separate viewer and OCC environments described
below, so every example is checked without making an optional dependency part
of the core environment.

Thin Invoke aliases remain available, for example `uv run invoke test` and
`uv run invoke docs`. The direct commands above are authoritative.

The locked core environment intentionally excludes Coal, BRep backends, and
COMPAS Viewer. Add one PyPI-installable capability explicitly when working on
it:

```bash
uv sync --frozen --group dev --extra collision
uv sync --frozen --group dev --extra viz
uv run pyright --project .github/pyright-viewer.json
uv run mkdocs build --strict
```

For the BRep integration, add a backend to the environment:

```bash
uv sync --frozen --group dev --extra viz
uv pip install "compas_brep[occ]"
uv run --no-sync pytest
uv run --no-sync pyright --project .github/pyright-brep.json
```

The standard CI matrix uses only the locked core environment. Separate jobs
verify PyPI-installed Coal, the locked COMPAS Viewer, and a BRep backend.

BRep collision, contact conversion, sectioning, and clipping need a backend
only when they are used. Without one, they raise `PluginNotInstalledError`.
