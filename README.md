# lumo-code snap

Snap packaging for [Lumo Code](https://github.com/ProtonLumo/lumo-code), Proton's privacy-first coding agent for your terminal, built on [Proton Lumo](https://lumo.proton.me). The snap is named `lumo-code` and the installed command is `lumo-code` (plus the `lumo` alias once the Snap Store grants it).

## Building

```
snapcraft
```

This builds for `amd64` and `arm64`. Upstream can't currently be built from source outside Proton (it depends on crates from Proton's internal registry), so the snap packages the official static release binary instead. It builds the latest release. `snap/local/fetch-lumo-release` also honours `LUMO_VERSION` (for example `LUMO_VERSION=0.6.2`) when run directly, which is handy for testing a specific release.

## Installing

Build natively on the target architecture, then install the matching snap:

```
sudo snap install --classic lumo-code_<version>_amd64.snap --dangerous   # x86_64
sudo snap install --classic lumo-code_<version>_arm64.snap --dangerous   # ARM64
```

Prebuilt snaps for each version are attached to this repository's [GitHub releases](https://github.com/kenvandine/lumo-code-snap/releases).

## Usage

```
lumo-code                  # start in the current project (first run signs you in)
lumo-code login            # sign in with your Proton account
lumo-code -p "summarise src/"   # one-shot, for scripts (needs LUMO_API_KEY)
```

Lumo Code runs `git` a lot, and uses the host's copy (classic confinement), so install `git` if you don't have it.

## Design notes

**Prebuilt release binary** — `snap/local/fetch-lumo-release` downloads the release tarball for the build architecture from Proton's release host and verifies it the way upstream's `install.sh` does: `release.txt` must carry a valid Ed25519 signature from Proton's release key (the same key built into `lumo`), and the archive must match the SHA-256 in that signed manifest. Nothing is extracted unless both checks pass. When fetching the latest release, the version is resolved first and everything is then taken from that version's own folder, so a release being published mid-build can't mix files from two versions. The snap version is the release version.

**No patching needed** — Linux releases are static musl builds, so unlike the Python/Node agent snaps there's no interpreter, stdlib or dynamic linker to bundle or patch.

**Self-update disabled** — the snap sets `LUMO_NO_UPDATE_CHECK=1`. `$SNAP` is read-only, so `lumo update` couldn't replace the binary anyway; updates arrive through `snap refresh`.

**Classic confinement** — a coding agent needs to read and write your projects, run build tools and talk to the host's `git` and keyring, so classic confinement is used.

## CI

| Workflow | Purpose |
| --- | --- |
| `pr.yaml` | Build and smoke-test on amd64 and arm64 for pull requests |
| `edge.yaml` | Publish to `edge` on packaging changes and daily |
| `candidate.yaml` | Publish to `candidate` when upstream has a release newer than the store's candidate |
| `promote.yaml` | Manually promote `candidate` to `stable` |
| `release.yaml` | Attach built snaps to a GitHub release for side-loading |
| `automated-snap-build.yml` | Build and publish to `candidate` (triggered by snap-dashboard) |

Publishing needs a `SNAPCRAFT_STORE_CREDENTIALS` repository secret, and the `lumo-code` name must be registered in the Snap Store with classic confinement approved.

## Links

- Upstream project: <https://github.com/ProtonLumo/lumo-code>
- Snap packaging: <https://github.com/kenvandine/lumo-code-snap>
- Report a snap issue: <https://github.com/kenvandine/lumo-code-snap/issues>

## License

Lumo Code is licensed under **GPL-3.0-or-later**. This snap packaging lives in [kenvandine/lumo-code-snap](https://github.com/kenvandine/lumo-code-snap).
