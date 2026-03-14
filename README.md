# flutter-setup

Install and set up Flutter SDK for OpenCI workflows.

## Usage

```yaml
steps:
  - uses: open-ci-io/flutter-setup@v1
    with:
      flutter-version: "3.29.2"
```

## Inputs

| Input | Description | Default |
|---|---|---|
| `flutter-version` | Flutter version to install (e.g. `3.29.2`, `stable`, `beta`) | `stable` |
| `channel` | Flutter channel: `stable`, `beta`, or `master` | `stable` |

## What it does

1. Checks if Flutter is already installed
2. Clones the Flutter SDK (if not installed)
3. Adds Flutter to `PATH`
4. Runs `flutter doctor -v`
5. Disables analytics

## License

MIT
