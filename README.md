# Bazarr for Olares

Olares chart packaging for [Bazarr](https://bazarr.media/) — the subtitle
manager that scans your media libraries, downloads subtitles from configured
providers (**built-in SubsDump provider since Bazarr 1.6.1**), and writes
sidecar files (`.srt` / `.ssa`) next to the media.

> Unofficial community packaging by **abidals**. Upstream:
> [Bazarr](https://github.com/Bazarr/Bazarr) (GPL-3.0-or-later), container
> image [linuxserver/bazarr](https://github.com/linuxserver/docker-bazarr).
> This repo ships only the Olares chart.

## Why a custom packaging

The Market Bazarr chart does not mount your External (NAS) storage, so it can
neither see your media libraries nor write subtitles next to them — and
cross-namespace in-cluster HTTP is rejected by the mesh (504), so it cannot
reach another app's service (e.g. SubsDump) directly. This chart fixes both:

- **Media share mount**: `sharedlib` (External storage base) + `media.subPath`
  (default `Media`) is mounted at `/mnt/media/Media` — the same folders your
  media server (e.g. Silo) serves. Bazarr writes sidecars there; media servers
  pick them up.
- **In-cluster reach**: pod annotation `config.linkerd.io/opaque-ports: '8080'`
  (with the matching annotation on the callee, e.g. the SubsDump chart) makes
  plaintext HTTP to `http://<app>-svc.<namespace>.svc.cluster.local:8080`
  work end-to-end instead of 504ing at linkerd.
- `/config` on userspace **Data** storage: survives restarts and upgrades; an
  uninstall without `--delete-data` keeps it.

## Requirements

- Olares **1.12.6+**
- An External (NAS) share connected via LarePass, with your media libraries
  inside it (default sub-directory: `Media`)
- ~512 MiB RAM

## Install

```sh
curl -fsSLO https://github.com/abidals/Bazarr-Olares/releases/latest/download/bazarr-0.1.0.tgz
olares-cli market upload bazarr-0.1.0.tgz
olares-cli market install bazarr -s upload --version 0.1.0 --watch
```

Or from source: `olares-cli chart lint bazarr && olares-cli chart package
bazarr && olares-cli market upload bazarr-0.1.0.tgz && olares-cli market
install bazarr -s upload --watch`.

Replacing a Market-installed Bazarr: uninstall it first (default uninstall
keeps the userspace config folder, which this chart reuses), then install.

## First configuration (in Bazarr's UI)

1. Open Bazarr from the Desktop (Olares sign-in, then Bazarr's own login —
   create the admin account on first start; Bazarr's authentication can be
   disabled in Settings → General if you prefer single sign-in).
2. **Settings → Providers**: add **SubsDump** (or any other provider); for a
   co-installed SubsDump chart use Base URL
   `http://subsdump-svc.<your-subsdump-namespace>.svc.cluster.local:8080`
   (no `/api/v1`), API key empty unless SubsDump authentication is on.
3. **Settings → Languages**: enable the languages you need.
4. **Libraries**: add folders under `/mnt/media/Media/...` (the share you
   mounted). Bazarr scans them and starts fetching.

## Values

| Key | Default | Purpose |
|---|---|---|
| `media.subPath` | `Media` | Sub-directory of the External share holding your libraries |
| `workloads.bazarr.replicaCount` | `1` | Scales the app; keep at 1 (single config owner) |

## Upgrades / data survival

- Bump `version` in `Chart.yaml` + `metadata.version`, re-package, upload,
  `market install --version`.
- `/config` (Bazarr DB, provider settings) lives in userspace Data: it
  survives upgrades and reinstalls without `--delete-data`.
- The media share is never touched destructively by the chart; Bazarr only
  writes subtitle sidecars.

## Credits & license

- Bazarr © the Bazarr team — GPL-3.0-or-later
- Container image: linuxserver.io (see upstream for bundled-component
  notices)
- Olares packaging: © abidals