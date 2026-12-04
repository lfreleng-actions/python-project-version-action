<!--
SPDX-License-Identifier: Apache-2.0
SPDX-FileCopyrightText: 2025 The Linux Foundation
-->

# 🐍 Python Project Current Version

> [!WARNING]
> **Deprecated:** this action will get no further development. The
> repository will become archived; workflows that reference its
> existing tags and commits keep working after that.
> [`lfreleng-actions/build-metadata-action`](https://github.com/lfreleng-actions/build-metadata-action)
> replaces it: see
> [Migrating to build-metadata-action](#migrating-to-build-metadata-action).

Returns the current version of a Python project, derived from any of the
supported metadata locations:

- `pyproject.toml` (PEP 621 `[project].version`, or `[tool.poetry].version`)
- `setup.cfg` (`[metadata] version`)
- `setup.py` (regex-based, single- and double-quoted forms)

The action recognises dynamic versioning providers and reports them via
the `dynamic_provider` output:

- **pbr** — OpenStack / LFIT convention (`pbr = True`, `setup_requires =
  ['pbr']`, or a `[pbr]` section in `setup.cfg`)
- **setuptools-scm** — `use_scm_version`, `setup_requires` containing
  `setuptools_scm`, or `setuptools-scm` listed in `[build-system].requires`
- **versioneer** — `versioneer.get_version` / `get_cmdclass`
- **setuptools-dynamic** — `version = attr:` / `version = file:` in
  `setup.cfg`
- **hatch-vcs** — `hatch-vcs` listed in `[build-system].requires`
- **pyproject-dynamic** — `dynamic = ["version"]` declared without a
  recognised provider
- **runtime-attr** — `version=__version__` style indirection in `setup.py`

## Migrating to build-metadata-action

Use release v0.13.5 or later of
[`build-metadata-action`](https://github.com/lfreleng-actions/build-metadata-action),
the release this mapping holds for.

Replace the steps that called this action with:

<!-- markdownlint-disable MD013 -->

```yaml
- name: 'Read the Python project version'
  id: version
  uses: lfreleng-actions/build-metadata-action@0000000000000000000000000000000000000000  # REPLACE: vX.Y.Z
  with:
    project_type: 'python'
    use_version_extract: 'false'
    include_environment: 'false'
    artifact_upload: 'false'
    output_format: ''
    python_offline_mode: 'true'

- name: 'Print version info'
  env:
    PROJECT_VERSION: ${{ steps.version.outputs.project_version }}
    VERSION_SOURCE: ${{ steps.version.outputs.version_source }}
    VERSIONING_TYPE: ${{ steps.version.outputs.python_versioning_type }}
    DYNAMIC_PROVIDER: ${{ steps.version.outputs.python_dynamic_provider }}
  run: |
    echo "version:  $PROJECT_VERSION"
    echo "source:   $VERSION_SOURCE"
    echo "type:     $VERSIONING_TYPE"
    echo "provider: $DYNAMIC_PROVIDER"
```

<!-- markdownlint-enable MD013 -->

- Pin the action to the commit SHA of the release you choose, in place
  of the placeholder.
- `project_type: 'python'` stops a `package.json` or `go.mod` beside
  the Python files from naming a different project.
- `use_version_extract: 'false'` keeps `project_version` to the version
  the project's files declare. With the default, a project that
  declares none reports a version taken from its tags or its commit.
- The other four inputs keep the step as quiet as this action: no probe
  of the runner, no uploaded artefact, no job summary and no query for
  current Python releases.
- Add `path_prefix` when the project does not sit at the repository
  root.
- The second step passes the outputs through `env:` rather than
  expanding them inside `run:`, which keeps their values out of the
  shell script.

Expect the step to take longer than this action did: it sets up Go and
builds the action's binary on each run.

### Output mapping

<!-- markdownlint-disable MD013 -->

| This action                          | `build-metadata-action`                         |
| ------------------------------------ | ----------------------------------------------- |
| `python_project_version`             | `project_version`                               |
| `source`                             | `version_source`                                |
| `dynamic_version`: `true` or `false` | `python_versioning_type`: `dynamic` or `static` |
| `dynamic_provider`                   | `python_dynamic_provider`                       |

<!-- markdownlint-enable MD013 -->

`python_dynamic_provider` takes the same seven values as
`dynamic_provider`, from the same signals, and stays empty for a static
version.

### Differences

1. **No literal `dynamic`.** For a dynamically versioned project this
   action reports the word `dynamic` as the version.
   `build-metadata-action` leaves `project_version` empty, or reports a
   version the files also hold: a `[tool.poetry]` version beside
   `dynamic = ["version"]`, say. Read `python_versioning_type` first.
2. **No failure for a missing version.** This action fails when it
   finds no version. `build-metadata-action` succeeds and leaves
   `project_version` empty. Where the directory holds no Python project
   it leaves `python_versioning_type` empty too. Test for the empty
   value.
3. **Where the search stops.** When `pyproject.toml` names the project
   but holds no version, this action reads on to `setup.cfg` and then
   `setup.py`. `build-metadata-action` reads no further, and reports no
   version.
4. **A name, not a path.** `source` is the path of the file, under
   `path_prefix`. `version_source` is the name of the file alone, with
   `(poetry)` after it for a version from `[tool.poetry]`. It stays
   empty when the files declare no version, which includes a
   dynamically versioned project: there this action names the file
   that showed the versioning to be dynamic.

## Inputs

<!-- markdownlint-disable MD013 -->

| Input         | Required | Default | Description                                    |
| ------------- | -------- | ------- | ---------------------------------------------- |
| `path_prefix` | False    | `.`     | Directory path to the repository/project files |

<!-- markdownlint-enable MD013 -->

## Outputs

<!-- markdownlint-disable MD013 -->

| Output                   | Description                                                                                            |
| ------------------------ | ------------------------------------------------------------------------------------------------------ |
| `python_project_version` | Current version of the project, or the literal `dynamic` when a dynamic versioning provider is in use. |
| `source`                 | Path to the file that supplied the version (`pyproject.toml`, `setup.cfg`, or `setup.py`).             |
| `dynamic_version`        | `true` when the project uses dynamic versioning, `false` otherwise.                                    |
| `dynamic_provider`       | Identifier of the dynamic versioning provider (see list above). Empty when `dynamic_version` is false. |

<!-- markdownlint-enable MD013 -->

## Implementation

The action delegates version detection to `scripts/extract_version.py`,
a small Python helper bundled with the action. The helper uses the
standard library's `tomllib` for `pyproject.toml` and `configparser`
for `setup.cfg`, and falls back to regex for `setup.py`. The full
unit-test suite lives under `tests/`.

The action runs the helper on a Python 3.12 interpreter it provisions
with `actions/setup-python` and `update-environment: false`, in
isolated mode (`-I`). The Python found on the caller's `PATH` never
runs it, and the action leaves the caller's own Python setup untouched.
