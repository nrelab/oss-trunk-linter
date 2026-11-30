# oss-trunk-linter

Shared [Trunk.io](https://trunk.io) linter configuration for Cognix repositories, distributed as a [Trunk plugin](https://docs.trunk.io/code-quality/overview/cli/getting-started/configuration/plugins).

Forked from Trunk.io's [config repository](https://github.com/trunk-io/configs) (MIT licensed — see [LICENSE](./LICENSE)) and extended with Cognix-specific rules.

## Repository layout

```text
├── plugin.yaml        # Trunk plugin manifest: enabled linters + exported configs
├── .trunk/
│   ├── trunk.yaml     # This repo's own Trunk config (dogfoods the plugin)
│   └── .gitignore
├── configs/           # Linter config files exported to consumer repos
└── LICENSE
```

## Usage in a consumer repo

Add this repo as a plugin source in the repo's `.trunk/trunk.yaml`:

```yaml
version: 0.1
plugins:
  sources:
    - id: trunk
      uri: https://github.com/trunk-io/plugins
    - id: oss-trunk-linter
      uri: https://github.com/nrelab/oss-trunk-linter
```

Then run:

```bash
trunk install   # or: trunk check --install
trunk check
```

Sourcing the plugin will:

- **Enable** the linters listed in `plugin.yaml` (`ruff`, `clang-tidy`, `mypy`, `pylint`, `prettier`, `shellcheck`, `yamllint`, etc.).
- **Export** the config files in `configs/` — Trunk symlinks them into the repo root when the applicable linter runs, so tools like `clangd` and `ruff` find them automatically.

### Overriding configs per project

Place a file with the same name in the consumer repo's `.trunk/configs/` directory to override the shared config without forking this repo. To disable an individual linter, add it to `lint.disabled` in the repo's `.trunk/trunk.yaml`.

### Pinning a version

Pin the plugin to a ref for reproducibility:

```yaml
- id: oss-trunk-linter
  uri: https://github.com/nrelab/oss-trunk-linter
  ref: v1.0.0 # git tag or branch
```

## Configuration inventory

All files live in `configs/` and are listed under `exported_configs` in `plugin.yaml`.

| File                     | Linter / tool        | Notes                                                                               |
| ------------------------ | -------------------- | ----------------------------------------------------------------------------------- |
| `ruff.toml`              | Ruff (lint + format) | Strict rule set targeting Python 3.10; all rules auto-fixable                       |
| `.mypy.ini`              | mypy                 | Strict-ish settings; some error codes disabled for pragmatism                       |
| `.pylintrc`              | Pylint               | Formatting/docstring/order rules delegated to other tools                           |
| `.flake8`                | flake8               | Formatting rules disabled (autoformatter-friendly)                                  |
| `.isort.cfg`             | isort                | Black profile, one import per line                                                  |
| `.clang-format`          | clang-format         | Google base, 100-col limit, protobuf support                                        |
| `.clang-tidy`            | clang-tidy           | Full bugprone/cppcoreguidelines/google/misc/modernize/performance/readability suite |
| `.clangd`                | clangd               | Inlay hints, strict unused-include diagnostics (LSP, not a Trunk linter)            |
| `.editorconfig`          | Editors              | UTF-8, LF, 2-space indent, final newline                                            |
| `.prettierrc.yaml`       | Prettier             | `proseWrap: never`, compact JSON (`printWidth: 1`)                                  |
| `.stylelintrc.yaml`      | Stylelint            | standard-scss + prettier configs                                                    |
| `.markdownlint.yaml`     | markdownlint         | Formatting rules disabled (autoformatter-friendly)                                  |
| `.yamllint.yaml`         | yamllint             | Full rule set; `yaml-files` scoped to `*.yaml`/`*.yml`                              |
| `.shellcheckrc`          | ShellCheck           | `enable=all`, script-relative sourcing                                              |
| `.hadolint.yaml`         | hadolint             | Ignores unfollowable `source` directives                                            |
| `svgo.config.js`         | SVGO                 | Keeps `viewBox`, sorts attributes, drops off-canvas paths                           |
| `.git-blame-ignore-revs` | Git                  | Revs to skip in `git blame` (e.g. autoformat commits)                               |
| `.pr-labels.yaml`        | Trunk                | Auto-label PRs by changed file type                                                 |

## Maintaining this repo

- Configs here apply to **every** Cognix repo that sources the plugin, so prefer disabling noisy rules via `ignore`/`disable` lists over deleting checks outright.
- When bumping linter versions, update the pins in `plugin.yaml` and sanity-check with `trunk check` on a real project — watch for removed-rule warnings (rules that no longer exist produce startup warnings).
- Mutually exclusive rule pairs (e.g. ruff's `D203`/`D211`, `D212`/`D213`) must have exactly one member ignored or ruff emits incompatibility warnings.
- Formatter-conflicting rules (e.g. `COM812`) should be ignored so `ruff format` owns them.
- This repo dogfoods its own plugin via `.trunk/trunk.yaml`, so `trunk check` here validates the configs against themselves.

## Migrating consumers from the legacy layout

This repo previously used the legacy flat layout (configs at the repo root, cloned into a project's `.trunk` directory). To migrate a consumer repo:

1. Remove the cloned `.trunk/configs` checkout (or the files copied from it).
2. Add the plugin source shown above to `.trunk/trunk.yaml`.
3. Run `trunk install && trunk check` and reconcile any new linter findings — the plugin now _enables_ linters, not just shares configs, so repos may see linters they didn't run before.
