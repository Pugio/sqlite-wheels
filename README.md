# sqlite-wheels

Prebuilt [`pysqlite3`](https://github.com/coleifer/pysqlite3) wheels, **statically
linked against a pinned build of [SQLite](https://sqlite.org)**, for CPython on
Linux (`manylinux_2_17_x86_64`) and macOS (`arm64`).

## Why

The SQLite version a Python process uses is whatever its interpreter happens to
link — which differs across machines, OSes, and base images. That means code can
pass tests against one SQLite and fail at *prepare* time against another (a query
using syntax the older engine rejects). These wheels pin **one** SQLite build so
your code — and anything that talks to the stdlib `sqlite3` DB-API, such as
[`sqlite-utils`](https://sqlite-utils.datasette.io) — runs the identical engine
everywhere.

`pysqlite3` is CPython's `_sqlite3` DB-API module repackaged as a standalone
import, so these wheels are a drop-in backend for `sqlite3`.

## Use

Reference the wheel for each platform. With `uv`:

```toml
[project]
dependencies = ["pysqlite3"]

[tool.uv.sources]
pysqlite3 = [
  { url = "https://github.com/Pugio/sqlite-wheels/releases/download/sqlite-3.53.3/pysqlite3-0.6.0-cp314-cp314-macosx_11_0_arm64.whl",
    marker = "sys_platform == 'darwin' and platform_machine == 'arm64'" },
  { url = "https://github.com/Pugio/sqlite-wheels/releases/download/sqlite-3.53.3/pysqlite3-0.6.0-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.whl",
    marker = "sys_platform == 'linux'" },
]
```

Then make it the process-wide backend, **before any `import sqlite3`** (put this
at your package's earliest import seam):

```python
import sys
import pysqlite3.dbapi2 as _sqlite
sys.modules["sqlite3"] = _sqlite
sys.modules["sqlite3.dbapi2"] = _sqlite
```

After that, every `import sqlite3` (yours, the stdlib's, a dependency's) resolves
to the pinned build.

## Build

[`.github/workflows/build-wheels.yml`](.github/workflows/build-wheels.yml)
downloads the pinned SQLite amalgamation (URL + SHA256, verified before build),
compiles `pysqlite3` against it with [cibuildwheel](https://cibuildwheel.pypa.io)
(loadable extensions off), verifies each wheel reports the pinned version, and
attaches the wheels to a `sqlite-<version>` GitHub Release.

Bump SQLite: edit the four `env` values (version, amalgamation URL, SHA256,
`pysqlite3` version) and push a `sqlite-<version>` tag.

## Releases

Each release `sqlite-<version>` holds the wheels built against that SQLite
version. Releases are public, so the `.whl` URLs download anonymously — no token
required.

## License

MIT (the build scripts here). SQLite is public domain; `pysqlite3` is MIT.
