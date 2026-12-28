# Silk

Silk is an open-source Minecraft server platform focused on smooth multithreaded performance and practical plugin compatibility.

It preserves Folia's regional multithreading architecture while presenting Silk as its own project, with upstream attribution kept to the places where it is legally and technically required.

## Download

Get the latest build from [Releases](https://github.com/tame-gg/Silk/releases). Run `silk-paperclip-<version>.jar`:

```bash
java -Xms4G -Xmx4G -jar silk-paperclip-v0.2.9-alpha.jar nogui
```

Each release also ships `silk-patches-<version>.zip` with every patch that release is built from.

## Goals

- Preserve high-throughput regional multithreading.
- Maximize compatibility with Paper, Bukkit, and Spigot plugins.
- Keep vanilla gameplay stable: redstone, AI, chunk loading, combat, scoreboards, commands, world generation, and networking.
- Prefer safe fallbacks, detailed warnings, and maintainable architecture over risky hacks.

## Current state

- Minecraft: `26.4.1` (the 26.2 line is maintained on the [`dev/26.2`](https://github.com/tame-gg/Silk/tree/dev/26.2) branch)
- Upstream baseline: Paper `26.4.1` (`2f41c8a`, beta) with Folia's region threading ported forward (Folia has not released 26.4 yet; its open [26.4 pull request](https://github.com/PaperMC/Folia/pull/557) was used as a reference)
- Project stage: `v0.2.9-alpha`
- Java toolchain: JDK 25
- Build system: Gradle + Paperweight patch workflow

## Compatibility stance

Silk is compatibility-focused by default.

- Plugins marked with `silk-supported: true` are treated as compatibility-aware.
- Legacy `folia-supported: true` metadata is still honored for upstream interoperability.
- Unmarked plugins can be allowed with warnings through Silk compatibility policy instead of being hard-blocked immediately.
- Unsafe assumptions still fail safely where the server cannot preserve correctness.

See [docs/compatibility.md](docs/compatibility.md) and [docs/migration/plugin-developers.md](docs/migration/plugin-developers.md).

## Build

```powershell
$env:JAVA_HOME='C:\Program Files\Eclipse Adoptium\jdk-25.0.2.10-hotspot'
$env:Path="$env:JAVA_HOME\bin;$env:Path"
./gradlew applyAllPatches
./gradlew build
./gradlew :silkmc-server:createPaperclipJar
```

Use the runnable Paperclip-style server jar for local testing. Local builds keep the internal `silkmc-*` module names; release assets are renamed to `silk-*`.

```powershell
java -Xms4G -Xmx4G -jar .\silkmc-server\build\libs\silkmc-paperclip-26.4.1.local-SNAPSHOT.jar nogui
```

The plain `silkmc-server` jar is a module artifact and is not intended to be launched standalone.

## Repository layout

- `silkmc-api/` - maintained API patches and module build logic
- `silkmc-server/` - maintained server patches and module build logic
- `paper-api/` and `paper-server/` - generated working trees from patch application
- `.github/` - CI, release automation, templates
- `docs/` - architecture, compatibility, benchmarking, and contributor docs
- `examples/server/` - example setup and config snippets

## Commands

| Command | Permission | Purpose |
| --- | --- | --- |
| `/silk status` | `silkmc.command` | Region count, worst-region MSPT, and compatibility classification totals |
| `/silk plugins [page]` | `silkmc.command` | Paged list of cached plugin compatibility reports |
| `/silk report <plugin>` | `silkmc.command` | Full stored report for one plugin, including override details |
| `/silk reload` | `silkmc.command` | Reload `silkmc-compatibility.yml` and `silkmc-plugin-overrides.yml` |
| `/tpsbar` | `silkmc.bars` | Toggle a live boss bar with TPS, MSPT, and ping for your own region |
| `/rambar` | `silkmc.bars` | Toggle a live boss bar with heap usage |

Both permissions default to operators. The status bars are per-player and persist across
reconnects and restarts.

## Development workflow

```powershell
./gradlew applyAllPatches
./gradlew build
./rb.bat
```

`rb.bat` rebuilds maintained patch files after editing the generated `paper-*` source trees.

## Documentation

- [Architecture](docs/architecture.md)
- [Compatibility Guide](docs/compatibility.md)
- [Plugin Migration Guide](docs/migration/plugin-developers.md)
- [Compatibility Testing](docs/testing/compatibility-matrix.md)
- [Plugin Compatibility Reports](docs/testing/plugin-compatibility-reports.md)
- [Benchmarking](docs/benchmarking.md)
- [Upstream and Attribution](docs/development/upstream.md)
- [Alpha Release Notes (v0.2.9)](docs/releases/v0.2.9-alpha.md)
- [Alpha Release Notes (v0.2.8)](docs/releases/v0.2.8-alpha.md)
- [Alpha Release Notes (v0.2.7)](docs/releases/v0.2.7-alpha.md)
- [Alpha Release Notes (v0.2.6)](docs/releases/v0.2.6-alpha.md)
- [Alpha Release Notes (v0.2.5)](docs/releases/v0.2.5-alpha.md)
- [Alpha Release Notes (v0.2.4)](docs/releases/v0.2.4-alpha.md)
- [Alpha Release Notes (v0.2.3)](docs/releases/v0.2.3-alpha.md)
- [Alpha Release Notes (v0.2.2)](docs/releases/v0.2.2-alpha.md)
- [Alpha Release Notes (v0.2.1)](docs/releases/v0.2.1-alpha.md)
- [Alpha Release Notes (v0.2.0)](docs/releases/v0.2.0-alpha.md)
- [Alpha Release Notes (v0.1.5)](docs/releases/v0.1.5-alpha.md)
- [Alpha Release Notes (v0.1.4)](docs/releases/v0.1.4-alpha.md)
- [Alpha Release Notes (v0.1.3)](docs/releases/v0.1.3-alpha.md)
- [Alpha Release Notes (v0.1.2)](docs/releases/v0.1.2-alpha.md)

## Attribution

Silk is derived from Folia and Paper. Upstream names are retained only where required for license compliance, attribution, or developer-facing upstream maintenance notes.
