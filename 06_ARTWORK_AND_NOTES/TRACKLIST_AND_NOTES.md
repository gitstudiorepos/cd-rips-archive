# Tracklist & Baseline Notes — cd rips archive

## Rip Provenance & Archive Policy
- **Source:** Two audio CDs ripped with `cdparanoia 10.2` (full paranoia) on `stereo-au` (Apple SuperDrive), encoded to `FLAC -8` (44.1 kHz / 16-bit / 2-ch) and verified.
- **Total Raw Archive:** 14 `.flac` files + 2 `rip.log` files (`486.7 MB` decimal / `94:27.61` total audio).
- **Read-Only Raw Guarantee:** Everything inside `01_RAW_RIPS/` is the untouched bit-perfect CD archive. Never overwrite or edit files in `01_RAW_RIPS/`. All future AutoMagicTube selective cleanup outputs will be written separately (e.g. under `02_AUDIO_MIX_BOUNCES/autoMagicTube_Cleanup/`).

---

## Disc 1 — `01_RAW_RIPS/disc1_2-em/` (`1 - 2 Em`, 9 tracks, 41:54, 202.7 MB)
- **CD-TEXT Album / Artist:** `2 Em` / `1` (per `rip.log`).
- **Baseline Characteristics:** Nearly dual-mono across all tracks (`L/R` stereo correlation `0.995–1.000`), wide mean RMS range (`-10.5` to `-18.6 dB`), with digital clipping and sub-40 Hz / 50 Hz rumble concentrated in specific tracks.

| File | Duration | Size | Mean Vol | Peak | Clip Runs / Samples | DC Offset | Stereo Corr | Planned AutoMagicTube Triage |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `01 - 3 Em1.flac` | 3:50.92 | 19.6 MB | -10.5 dB | -0.2 dB | 0 / 0 | +0.011003 | 0.998 | `light_polish` (DC offset removal only; do not de-clip) |
| `02.flac` | 3:09.40 | 15.0 MB | -14.4 dB | 0.0 dB | 6 / 84 | +0.003994 | 0.998 | `skip` / leave raw (very light clipping; audition first) |
| `03 - 3 Em2.flac` | 2:55.75 | 14.2 MB | -13.8 dB | 0.0 dB | 13 / 111 | +0.004820 | 0.998 | `skip` / leave raw (very light clipping; audition first) |
| `04 - 4 Em.flac` | 6:17.20 | 26.9 MB | -15.4 dB | 0.0 dB | 47 / 973 | +0.002381 | 0.997 | `declip_restore` (de-clip + gentle sub-40 Hz / 50 Hz rumble control) |
| `05 - howl1.flac` | 4:39.96 | 20.8 MB | -18.6 dB | 0.0 dB | 30 / 199 | +0.001356 | 0.997 | `skip` / leave raw (quietest track; audition first) |
| `06 - 2nd take.flac` | 5:21.87 | 25.7 MB | -13.7 dB | 0.0 dB | 100 / 921 | +0.002811 | 1.000 | `declip_restore` (moderate clipping) |
| `07 - 3 Howl.flac` | 3:22.23 | 16.9 MB | -14.7 dB | 0.0 dB | 8 / 129 | +0.003090 | 0.997 | `skip` / leave raw (very light clipping) |
| `08 - howl3 actual 1st take.flac` | 4:37.73 | 22.9 MB | -12.6 dB | 0.0 dB | 159 / 2,723 | +0.001631 | 0.995 | `declip_restore` (noticeable clipping + strong sub-40 Hz / 50 Hz rumble) |
| `09 - howl3 1st take.flac` | 7:37.12 | 40.7 MB | -11.2 dB | 0.0 dB | 1,078 / 20,055 | +0.001570 | 0.995 | `declip_restore` (heavily clipped + strong sub-40 Hz / 50 Hz rumble) |

---

## Disc 2 — `01_RAW_RIPS/disc2_2026-12-09/` (`CD 2026-12-09 1236`, 5 tracks, 52:35, 284.0 MB)
- **CD-TEXT:** None on disc (tracks `01`–`05`).
- **Baseline Characteristics:** True stereo (`L/R` correlation `0.522–0.751`), negligible DC offset, consistent mean RMS (`-18.6` to `-21.1 dB`), and zero consecutive clipping runs (`05.flac` touches `0.0 dB` on isolated peaks only).

| File | Duration | Size | Mean Vol | Peak | Clip Runs / Samples | DC Offset | Stereo Corr | Planned AutoMagicTube Triage |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `01.flac` | 9:45.81 | 56.9 MB | -18.6 dB | -0.4 dB | 0 / 0 | -0.000073 | 0.751 | `skip` / leave raw (L-R -0.95 dB natural stereo) |
| `02.flac` | 6:24.05 | 37.9 MB | -19.5 dB | -1.2 dB | 0 / 0 | -0.000084 | 0.656 | `skip` / leave raw (L-R +0.66 dB) |
| `03.flac` | 13:16.64 | 66.2 MB | -21.1 dB | -0.3 dB | 0 / 0 | -0.000136 | 0.569 | `skip` / leave raw (3.64 s trailing silence < -50 dB) |
| `04.flac` | 5:56.80 | 31.8 MB | -20.9 dB | -1.5 dB | 0 / 0 | -0.000083 | 0.522 | `skip` / leave raw (5.48 s trailing silence < -50 dB) |
| `05.flac` | 17:12.13 | 91.2 MB | -19.0 dB | 0.0 dB | 0 / 818 | -0.000340 | 0.602 | `skip` / leave raw (7.23 s trailing silence < -50 dB) |
