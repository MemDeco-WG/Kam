# Kam - CLI toolkit for KernelSU, APatch, Magisk, and AnyKernel3 modules

<!-- readmeter:views -->
![README](https://github.com/LIghtJUNction/gh-readmeter/releases/download/portfolio-readmeters/repo-1092789415.gif)![README views (estimated)](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FLIghtJUNction%2Fgh-readmeter%2Freleases%2Fassets%2F872069976&query=%24.download_count&label=README%20%E6%9F%A5%E7%9C%8B%E6%AC%A1%E6%95%B0%EF%BC%88%E4%BC%B0%E7%AE%97%EF%BC%89&style=flat-square&labelColor=24292f&color=087f70)
<!-- /readmeter:views -->

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

English | [中文](README.zh-CN.md)

Kam is a CLI toolkit for scaffolding, building, packaging, installing, and
publishing Android root module projects. It supports KernelSU, APatch, Magisk,
and AnyKernel3 workflows, with templates for both full source repositories and
metadata-only module registry repositories.

Kam is under active development. Use the latest release or build from source
when testing new template, workflow, and device-development features.

## Supported Targets

- KernelSU modules, including KernelSU Modules Repo full-source and
  reference-only layouts.
- APatch modules with compatible install and runtime scripts.
- Magisk modules using the standard root-level `module.prop` layout.
- AnyKernel3 kernel ZIP projects through `ak3_template` / `-t ak3`.

The standard `kam_template` / `-t kam` template creates a Magisk-style module
ZIP that can work across Magisk-compatible managers, including KernelSU and
APatch, when the module scripts themselves are manager-compatible.


Compatibility follows each manager's current interfaces. KernelSU requires a mounting metamodule for `system/` overlays; scripts, `system.prop`, and sepolicy rules do not require one. Depending on a mounting provider does not make an ordinary module a metamodule: do not set `metamodule=true` for that reason. The standard template targets APatch AndroidPatch Modules (APM), not KernelPatch Modules (KPM). Lifecycle entrypoints such as `post-mount.sh` and `boot-completed.sh` are manager-specific; use kamfw lifecycle adapters for portable scripts.

Official references: [KernelSU module guide](https://kernelsu.org/guide/module.html), [metamodules](https://kernelsu.org/guide/metamodule.html), [APatch APM](https://apatch.dev/apm-guide.html), [Magisk developer guide](https://topjohnwu.github.io/Magisk/guides.html), and [AnyKernel3](https://github.com/osm0sis/AnyKernel3). Last checked: 2026-11-13.

## Develop a Magisk module with AI skills

Install the Kam CLI, then install this repository's skills globally for Codex
(compare existing skill directories before replacing them):

```bash
git clone https://github.com/MemDeco-WG/Kam.git
mkdir -p ~/.codex/skills
cp -R Kam/.agents/skills/magisk-module-development ~/.codex/skills/
cp -R Kam/.agents/skills/kamfw-framework-usage ~/.codex/skills/
cp -R Kam/.agents/skills/kam-template-development ~/.codex/skills/
cp -R Kam/.agents/skills/setup-kam-workflow ~/.codex/skills/
```

If already working in this checkout, copy from its `.agents/skills/` directory.
The skills are available on the next turn. Start Codex in the intended parent
folder and ask:

```text
$magisk-module-development Create a hello_root Magisk module with Kam.
Write a boot record inside the module directory using kamfw lifecycle and
logging helpers. Check, build, verify the ZIP, and report the artifact path.
```

The skill uses the template, kamfw, and workflow skills as needed. To scaffold
and package a module manually:

```bash
kam init hello_root -t kam --id hello_root --project-name "Hello Root" \
  --author Example --version v1.0.0 --description "Example Magisk module"
cd hello_root
# Implement behavior under src/hello_root/ using the generated kamfw entrypoints.
kam check
kam build
unzip -t dist/hello_root.zip
unzip -p dist/hello_root.zip module.prop
```

Read the `kam check` report as well as its exit code; resolve or explain reported findings before claiming validation passed.

When GitHub CI is needed, ask for `kam workflow install owner/repo`.
Report local packaging separately from installation and post-reboot device tests.

## Features

- Fast project initialization from built-in, local, archive, and cached
  templates.
- Release-oriented module ZIP builds.
- Development sessions with adb sync, hot update, logs, forwarding, and MCP.
- Metadata sync from `kam.toml` to `module.prop`, `update.json`, `module.json`,
  `repo.json`, `track.json`, and `config.json`.
- Template import, export, cache, pull, and update flows.
- GitHub Actions workflow installation for build/release or release mirroring.
- Project-local and global configuration via `kam config`.

## Installation

Recommended installer for Linux, macOS, Termux, and Windows Git Bash/MSYS:

```bash
git clone https://github.com/MemDeco-WG/Kam.git
cd Kam
./install.sh
```

Manual Cargo install:

```bash
cargo install kam
```

Build from source without installing:

```bash
git clone https://github.com/MemDeco-WG/Kam.git
cd Kam
cargo build --release
```

Platform notes:

- macOS requires `curl` and a C compiler. If Xcode Command Line Tools are
  missing, the installer starts `xcode-select --install`.
- Termux installs required packages with `pkg install -y curl git clang make
  pkg-config openssl perl`.
- Windows should use Git Bash or MSYS2. If native compilation fails, install
  the MSYS2 mingw-w64 toolchain or Visual Studio Build Tools.

## Quick Start

Create a standard KernelSU/APatch/Magisk-compatible module:

```bash
kam init my_module -t kam
cd my_module
kam build
```

Create an AnyKernel3 kernel module:

```bash
kam init my_kernel_module -t ak3
```

Create a KernelSU Modules Repo full-source repository:

```bash
kam init my_module \
  --repo-mode full \
  --source-url https://github.com/you/my_module \
  -t kam_template
```

Create a KernelSU Modules Repo reference-only repository:

```bash
kam init my_module \
  --repo-mode reference \
  --source-url https://github.com/you/my_module-source \
  --project-name "My Module" \
  --description "Short module summary"
```

For KernelSU Modules Repo compatibility, the repository name must match
`module.prop` `id`, releases must be immutable non-draft GitHub Releases, and
release ZIP assets must contain a root-level `module.prop` with `id`, `version`,
and `versionCode`.

## Templates

Built-in template aliases:

| Alias | Full template | Use case |
| --- | --- | --- |
| `-t kam` | `kam_template` | Standard user-space module |
| `-t meta` | `meta_template` | Metadata/metamodule workflows |
| `-t ak3` | `ak3_template` | AnyKernel3 kernel ZIP projects |
| `-t zygisk` | `zygisk_template` | Native Zygisk module with four Android ABIs |
| `-t lsposed` | `lsposed_template` | LSPosed hook APK with optional companion ZIP |
| `--tmpl` | `tmpl_template` | Template authoring project |

Examples:

```bash
kam tmpl list
kam tmpl pull
kam init my_module -t kam
kam init my_module -t ./tmpl/my_template
kam init my_module -t ./templates/my_template.tar.gz
kam init my_module -t kam --var repository=https://github.com/you/my_module
```

Template resolution order is direct local path, built-in template asset,
project-local `tmpl/` or `templates/`, then global template cache. If a simple
name does not end with `_template`, Kam also tries `<name>_template`.

See:

- [Template documentation index](docs/templates.md)
- [Template development specification](docs/template-development.md)
- [Kam TOML specification](docs/kam-toml.md)

## Common Commands

```bash
kam init my_module -t kam
kam add script service
kam add hook pre-build sync-version --order 20
kam add kamfw watchdog --phase service
kam add webui
kam check
kam build
kam install dist/my_module.zip
kam dev --watch --hot --mcp --logs
kam diff --device auto
kam sync
kam workflow install https://github.com/you/my_module
kam repo status # inspect the local module package index/cache
```

Pacman-style registry shortcuts:

```bash
kam -Sy           # refresh the local module package index
kam -Ss magic     # search the local synced module index
kam -Si module_id # show local package metadata
kam -Sl           # list packages in the local synced index
kam -Sp module_id # print the selected release ZIP URL without downloading
kam -Sw module_id # download the selected release ZIP into Kam's package cache
kam -S module_id  # download a module by id from local package metadata
kam -Syu module_id # refresh index, then download
kam -Sc           # clean the local module package index cache
kam -U module.zip # install a local module package
kam -R module_id  # mark an installed module for removal
```

Installed module query shortcuts:

```bash
kam -Q                 # list installed modules on the connected device
kam -Qs magic          # search installed module metadata
kam -Qi module_id      # show installed module.prop metadata
kam -Qu                # show installed modules with cached updates
kam -Qm                # show installed modules outside the cached index
kam -Qn                # show installed modules present in the cached index
kam -Qk module_id      # check installed module integrity
kam -Qo /data/adb/modules/MagicNet/cli # show which module owns a path
kam -Ql module_id      # list files inside an installed module
kam -Qp module.zip     # show module.prop metadata from a local package
kam -Qpl module.zip    # list files inside a local package
kam -Q --device serial # query a specific adb device
```

Full command documentation lives in [docs/commands.md](docs/commands.md).

`kam diff` compares the installed device module with the current source tree
and filters out binary payloads before running diff.

## Module Configuration

Edit `kam.toml`:

```toml
[prop]
id = "my_module"
name = "My Module"
version = "1.0.0"
versionCode = 1
author = "YourName"
description = "An Android root module"
updateJson = "https://example.com/update.json"

[mmrl.repo]
repository = "https://github.com/you/my_module"
changelog = "https://github.com/you/my_module/blob/main/CHANGELOG.md"
```

Or use `kam config` / `kam toml`:

```bash
kam config set prop.author "YourName"
kam config --global set prop.author "YourName"
kam toml get mmrl.repo.repository
kam toml set prop.version=1.2.3
```

## Development Sessions

`kam build` is for release packaging. `kam dev` is for fast real-device
iteration:

```bash
kam dev
kam dev --watch
kam dev --sync-only
kam dev --install
kam dev --logs
kam dev --mcp
kam dev doctor
```

`kam dev --mcp` uses the Kam Dev Runtime Contract v1:

- Module root: `/data/adb/modules/<module_id>`
- Standard CLI: `/data/adb/modules/<module_id>/cli`
- Commands: `cli mcp enable`, `cli mcp disable`, `cli mcp status`,
  `cli mcp status --json`
- Transport: Streamable HTTP
- Default endpoint: `http://127.0.0.1:8765/mcp`

See [docs/commands.md](docs/commands.md) for command options and
[docs/advanced-usage.md](docs/advanced-usage.md) for hook/runtime details.

## Agent Skills

Kam includes repo-local agent skills for module and template work.

Install the template development skill in another agent workspace:

```bash
npx skills add https://github.com/MemDeco-WG/Kam --path .agents/skills/kam-template-development
```

If your skills installer expects a skill name:

```bash
npx skills add https://github.com/MemDeco-WG/Kam --skill kam-template-development
```

## Project Structure

```text
my_module/
├── kam.toml
├── src/
│   └── my_module/
│       ├── module.prop
│       ├── customize.sh
│       ├── service.sh
│       └── system/
├── hooks/
│   ├── pre-build/
│   └── post-build/
├── webui/
├── dist/
├── update.json
└── README.md
```

## More Documentation

- [Commands reference](docs/commands.md)
- [Advanced usage](docs/advanced-usage.md)
- [Kam TOML specification](docs/kam-toml.md)
- [Template development specification](docs/template-development.md)
- [Template documentation index](docs/templates.md)
- [setup-kam workflow skill](.agents/skills/setup-kam-workflow/SKILL.md)
- [Kam module development skill](.agents/skills/magisk-module-development/SKILL.md)
- [kamfw framework skill](.agents/skills/kamfw-framework-usage/SKILL.md)

## Contributing

Issues and pull requests are welcome.

1. Fork this repository.
2. Create a feature branch.
3. Run formatting, checks, tests, and clippy.
4. Commit scoped changes.
5. Open a pull request.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).

## Acknowledgments

- [Magisk](https://github.com/topjohnwu/Magisk)
- [KernelSU](https://github.com/tiann/KernelSU)
- [APatch](https://github.com/bmax121/APatch)
- [MMRL](https://github.com/MMRLApp/MMRL)

## Contact

- GitHub Issues: <https://github.com/MemDeco-WG/Kam/issues>
- Author: LightJunction
