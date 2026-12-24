# Packaging

Manifests for the package managers. Nothing here is submitted automatically: these are the
files to hand to winget and Scoop when a release is ready.

Both manifests pin the SHA256 of the executable **attached to the release**, which is not
the same file you get from a local build — MSVC does not produce bit-identical binaries
across builds, so two compilations of the same source have the same size and different
hashes. Always hash the released asset (the hashes currently pinned in the manifests are
from the original project's release and must be replaced with those of `Barctl.exe`):

```powershell
gh release download v1.1.0 --repo c5az1/Barctl --pattern Barctl.exe --dir .
Get-FileHash Barctl.exe -Algorithm SHA256
```

## winget — `winget/`

Three files, as winget requires: version, installer, and default locale. The package is
declared `portable`, which is what Barctl is: winget puts the executable under its own
Links directory and creates a `barctl` command, with nothing written to the registry.

Before submitting, validate them with the winget client itself:

```powershell
winget validate --manifest packaging\winget
```

To submit, open a pull request against [microsoft/winget-pkgs](https://github.com/microsoft/winget-pkgs)
with the three files under `manifests/c/c5az1/Barctl/1.1.0/`. The
[wingetcreate](https://github.com/microsoft/winget-create) tool automates that:

```powershell
wingetcreate update c5az1.Barctl --version 1.1.0 --urls <url-of-the-new-exe> --submit
```

The repository must be public and the release reachable without authentication, otherwise
the automated validation in winget-pkgs cannot download the installer.

## Scoop — `scoop/barctl.json`

This file is the source of truth; the copy people actually install from lives in the bucket
at [c5az1/scoop-bucket](https://github.com/c5az1/scoop-bucket), which is what these
instructions in the README point at:

```powershell
scoop bucket add c5az1 https://github.com/c5az1/scoop-bucket
scoop install barctl
```

Publishing a new version means copying this file into that repository — the bucket expects
the manifest at its root, named `barctl.json` — and pushing. A pull request to
[ScoopInstaller/Extras](https://github.com/ScoopInstaller/Extras) is the other option, and
would drop the `scoop bucket add` step for users, but then the manifest lives on somebody
else's release schedule.

`checkver` and `autoupdate` are wired to the GitHub releases, so `scoop update` and the
bucket's own automation pick up a new version by themselves — as long as the asset keeps
the name `Barctl.exe` and the tag keeps the form `v<version>`.

`persist` is set on `Barctl.ini`: Scoop installs each version in its own directory, so
without it the configuration — mode, position, size, chosen player — would be lost at every
update.

## When a new version goes out

1. Tag `v<version>` and let the release go out. **Wait for the CI to finish**: the workflow
   runs `gh release upload --clobber` on a tag, so the executable that ends up attached to
   the release is the one the CI built, overwriting anything uploaded by hand. Hashing
   before that finishes gives you the hash of a file that is about to be replaced.
2. Hash the released asset, as above.
3. In `winget/`, bump `PackageVersion` in all three files, and update `InstallerUrl`,
   `InstallerSha256`, `ReleaseDate` and `ReleaseNotesUrl` in the installer and locale
   manifests. Re-run `winget validate`.
4. In `scoop/barctl.json`, bump `version`, `url` and `hash`, then copy it into the bucket
   repository and push.
