# enozunu setup GitHub Action

`tooppoo/enozunu-actions/setup` installs the `enozunu` CLI by running the upstream installer script.

## Usage

Check out the caller repository before running the action.

```yaml
- uses: tooppoo/enozunu-actions/setup@v0.1.0
```

Install a specific release:

```yaml
- uses: tooppoo/enozunu-actions/setup@main
  with:
    version: v0.1.2
```

## Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `version` | no | latest | GitHub Release tag of the `enozunu` CLI to install. |

When `version` is omitted, the action delegates version resolution to `install.sh`, which installs the latest release.

## Supported runners

This action relies on the same platform support as `tooppoo/enozunu`'s `install.sh`:

| `runner.os` | `runner.arch` |
| --- | --- |
| `Linux` | `X64` |
| `Linux` | `ARM64` |
| `macOS` | `X64` |
| `macOS` | `ARM64` |

`Windows` runners are not supported.
