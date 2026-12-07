# Licoy Scoop Bucket

Official [Scoop](https://scoop.sh) bucket for projects by [Licoy](https://github.com/Licoy).

## Usage

Add this bucket:

```powershell
scoop bucket add licoy https://github.com/Licoy/scoop-bucket
```

Install an app:

```powershell
scoop install licoy/huncrow
```

Update to the latest release:

```powershell
scoop update huncrow
```

## Available Apps

| App | Description | Repository |
| --- | --- | --- |
| `huncrow` | A fast, lightweight native code editor built in Go with no WebView | [Licoy/huncrow](https://github.com/Licoy/huncrow) |

## Automatic Updates

Manifests are checked and updated automatically via GitHub Actions (`Excavator`), triggered both on every new upstream release and on a 4-hour fallback schedule.
