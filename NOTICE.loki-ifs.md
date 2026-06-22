# loki-ifs — PyPI distribution notice

This package, distributed on PyPI as **`loki-ifs`**, is an *unofficial*
republication of **ECMWF Loki** (https://github.com/ecmwf-ifs/loki) at
upstream tag `0.3.7`, under the terms of the Apache License 2.0.

## Why a separate PyPI name?

- The PyPI namespace `loki` is held by an unrelated astronomy package.
- ECMWF Loki does not currently publish to PyPI itself.
- PEP 715 forbids direct git-URL dependencies in published metadata,
  so downstream packages (e.g. `fortranspire`) cannot pin Loki via
  `loki @ git+https://github.com/ecmwf-ifs/loki@0.3.7` in their PyPI
  releases. A PyPI-resolvable name is required.

## What changed vs upstream 0.3.7

- Distribution name: `loki` → `loki-ifs`
- Explicit version `0.3.7` (upstream used setuptools_scm)
- Pydantic upper-bound `<2.10.0` removed for compatibility with
  pydantic 2.10+ (no API changes affecting Loki are involved)
- Added project URLs pointing at the redistribution repo and upstream
- Added Loïc Maurin as **maintainer** (ECMWF retained as author)

The **Python import name remains `loki`** — code written for ECMWF
Loki imports unchanged: `from loki import Sourcefile, Frontend, ...`.

## License & attribution

ECMWF Loki is distributed under the Apache License 2.0. The full
license text is preserved in `LICENSE` and contributor attribution
in `AUTHORS.md`, both shipped with this wheel. See `LICENSE` for the
complete terms.

## Reporting issues

- Issues specific to the redistribution (packaging, PyPI metadata):
  https://github.com/maurinl26/loki-ifs/issues
- Issues with Loki itself (parser, transformations, IR): please file
  upstream at https://github.com/ecmwf-ifs/loki/issues — this package
  vendors upstream source unchanged at tag 0.3.7.
