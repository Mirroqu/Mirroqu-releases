# Mirroqu releases

This repository hosts the official release binaries for **Mirroqu** —
an iPhone screen mirroring + input + recording tool for Windows.

**Source code is closed-source** and lives in a separate private
repository. This repo is binary distribution only.

## Download

Latest release: https://github.com/Mirroqu/Mirroqu-releases/releases/latest

Files in each release:

| File | Purpose |
|---|---|
| `Mirroqu-amd64-installer.exe` | NSIS installer (recommended) |
| `Mirroqu.exe` | Portable single executable |
| `SHA256SUMS.txt` | Integrity hashes for the binaries above |

## Verifying integrity

```powershell
certutil -hashfile Mirroqu-amd64-installer.exe SHA256
```

Compare the output against the hash on the corresponding line in
`SHA256SUMS.txt` for that release.

## Documentation / support

- Website: https://mirroqu.online/
- Bug reports / feature requests: please file an [issue](https://github.com/Mirroqu/Mirroqu-releases/issues)

Pull requests are not accepted on this repository — the source code is
maintained in a separate private repo. Issues are reviewed and folded
back into the source.
