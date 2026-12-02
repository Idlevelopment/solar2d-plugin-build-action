# Solar2D Plugin Build Action

Builds a Solar2D native plugin in CI and publishes it as a GitHub release, in the same
`<build>-<platform>.tgz` layout as [solar2d/directory-plugin-action](https://github.com/solar2d/directory-plugin-action).
Unlike that action, it **builds** the binaries (Android AAR, Lua bytecode) instead of expecting them committed.

What it does:

1. Downloads (cached) and mounts the Solar2D macOS DMG for `solar2d-build`, and links its `Native` folder to
   `~/Library/Application Support/Corona/Native`, where standard Solar2D plugin Gradle files find `Corona.aar` and `luac`.
2. Runs `gradle-task` (default `:plugin:refreshDirectoryPlugin`) with JDK 17.
3. Tars every `plugins/<build>/<platform>/` into `<build>-<platform>.tgz`.
4. On pushes to the default branch (`release: auto`), creates release `v<N>` (highest existing `v<N>` + 1) with
   those tarballs, and optionally asks [plugins.solar2d.com](https://plugins.solar2d.com) to refresh.

Requires a **macOS** runner. Your Gradle task must write the built files into `plugins/<build>/<platform>/`.

## Usage

```yaml
name: Build and Publish Plugin
on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:

jobs:
  build:
    runs-on: macos-26
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@v7
      - id: plugin
        uses: Idlevelopment/solar2d-plugin-build-action@v1
        with:
          solar2d-build: '2026.3736'
          directory-pat: ${{ secrets.ISSUE_PAT }}   # optional
      - uses: actions/upload-artifact@v6
        with:
          name: plugin-tarballs
          path: ${{ steps.plugin.outputs.tarballs-dir }}/*.tgz
```

Apps can then use a release without the plugin directory:

```lua
["plugin.foo"] = { publisherId = "com.example", supportedPlatforms = {
    android = { url = "https://github.com/<owner>/<repo>/releases/download/v<N>/<build>-android.tgz" } } },
```

## Inputs

| Input | Default | Description |
|---|---|---|
| `solar2d-build` | — (required) | Solar2D build to compile against, e.g. `2026.3736` |
| `gradle-task` | `:plugin:refreshDirectoryPlugin` | Task that builds into `plugins-dir` |
| `android-dir` | `android` | Directory with the Gradle wrapper |
| `plugins-dir` | `plugins` | Root of `<build>/<platform>/` folders |
| `java-version` | `17` | Temurin JDK version |
| `release` | `auto` | `auto` (default branch, non-PR), `true`, or `false` |
| `directory-pat` | empty | Token with `repo` scope for the plugins.solar2d.com refresh |
| `github-token` | `github.token` | Needs `contents: write` to release |

## Outputs

| Output | Description |
|---|---|
| `tarballs-dir` | Directory with the `.tgz` files |
| `tag` | Created release tag, empty if none |

## Releasing this action

Run the **Release** workflow on `main` (Actions → Release → Run workflow) and pick major/minor/patch. It tags
`vX.Y.Z`, moves the major tag `vX` that consumers reference (`@v1`), and publishes a GitHub release. The first run
creates `v1.0.0`.

## License

MIT
