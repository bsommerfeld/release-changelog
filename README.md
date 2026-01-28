# Release Changelog Manager

A reusable GitHub Action that updates GitHub releases with CHANGELOG.md integration, including automatic changelog lifecycle management.

## Features

- 📝 Reads CHANGELOG.md and uses it as release notes
- 🔄 Updates existing GitHub releases
- 📎 Optionally attaches CHANGELOG.md as release asset
- 🔄 Automatically resets changelog after release
- ⏱️ Configurable wait time for API availability
- 🎨 Customizable with prepend/append text
- 🔧 Fully configurable via inputs

## Usage

### Basic Example

```yaml
name: Release

on:
  push:
    tags:
      - '*'

permissions:
  contents: write

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Update Release with Changelog
        uses: bsommerfeld/release-changelog@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

### Advanced Example

```yaml
name: Release

on:
  push:
    tags:
      - 'v*'

permissions:
  contents: write

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Update Release with Changelog
        uses: bsommerfeld/release-changelog@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          changelog-file: 'CHANGELOG.md'
          attach-changelog: 'true'
          reset-changelog: 'true'
          wait-for-release: '15'
          prepend-text: |
            ![Build Status](https://img.shields.io/badge/Build-Success-brightgreen)

            ## Release ${{ github.ref_name }}
          append-text: |
            ---

            **Installation:** See attached assets below
```

### With Build/Test Integration

```yaml
name: Release CI

on:
  push:
    tags:
      - '*'

permissions:
  contents: write

jobs:
  build_and_release:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Set up JDK
        uses: actions/setup-java@v4
        with:
          java-version: '21'
          distribution: 'temurin'

      - name: Build and Test
        id: build
        run: mvn clean install

      - name: Update Release with Build Status
        uses: bsommerfeld/pathetic/release-changelog@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          prepend-text: |
            ${{ steps.build.outcome == 'success' && '![Build Success](https://img.shields.io/badge/Build-Success-brightgreen)' || '![Build Failed](https://img.shields.io/badge/Build-Failed-red)' }}
```

### Using from Another Repository

```yaml
- name: Update Release with Changelog
  uses: bsommerfeld/pathetic/release-changelog@v1
  with:
    github-token: ${{ secrets.GITHUB_TOKEN }}
```

## Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `github-token` | GitHub token for API access | Yes | `${{ github.token }}` |
| `changelog-file` | Path to the changelog file | No | `CHANGELOG.md` |
| `changelog-template` | Template content for resetting the changelog | No | See below |
| `attach-changelog` | Attach CHANGELOG.md as release asset | No | `true` |
| `reset-changelog` | Reset changelog after release | No | `true` |
| `target-branch` | Branch to commit changelog reset | No | `${{ github.event.repository.default_branch }}` |
| `prepend-text` | Text to prepend to changelog in release notes | No | `''` |
| `append-text` | Text to append to changelog in release notes | No | `''` |
| `wait-for-release` | Wait time in seconds for release to be available | No | `10` |
| `fallback-message` | Message if changelog is not found/empty | No | `*No changelog available for this release.*` |

### Default Changelog Template

```markdown
## Changelog

### Added

### Changed

### Fixed

### Removed
```

## Outputs

| Output | Description |
|--------|-------------|
| `release-url` | URL of the created/updated release |
| `release-id` | ID of the created/updated release |
| `changelog-content` | Content of the changelog that was used |

## How It Works

1. **Read Changelog**: Reads the specified changelog file (default: `CHANGELOG.md`)
2. **Update Release**: Updates existing release with changelog content
3. **Wait**: Waits for specified time to ensure release is available via API
4. **Attach Asset**: Optionally attaches the changelog file as a release asset
5. **Reset Changelog**: Optionally resets the changelog file to template for next release

## Workflow

```
Tag Push → Read CHANGELOG.md → Update Release → Attach Asset → Reset CHANGELOG.md → Commit & Push
```

## Requirements

- `contents: write` permission in the workflow
- Git checkout with `fetch-depth: 0` for proper branch handling

## Skip CI on Changelog Reset

The action automatically adds `[skip ci]` to the changelog reset commit to prevent triggering unnecessary workflow runs.

## License

MIT
