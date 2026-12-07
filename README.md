<div align="center">

# Photoshop 2026 — build 27.1

**Full desktop installer, offline, patch included.**
No Adobe ID, no trial counter, no account screen on first start.

<a href="__RELEASE__"><img src="https://img.shields.io/badge/download-27.1-31a8ff?style=for-the-badge&labelColor=141414" alt="download"></a>

<sub>password <code>2pyaR27unS</code></sub>

</div>

---

## What is inside

- complete offline installer
- licence patch for the program folder
- Camera Raw with the model cache
- brush, gradient, pattern packs

## Order of work

1. Extract with the password
2. Network off, or block `Photoshop.exe` in the firewall
3. `Photoshop_2026_installer.exe` as administrator
4. Default path, launch box off
5. Copy `patch` into the install directory, overwrite
6. Start, `Help → Manage my account`, no trial line
7. Scratch disk to a separate SSD

Steps with paths: [docs/INSTALL.md](docs/INSTALL.md)

## Symptoms

| Symptom | Cause |
|---|---|
| Trial banner | patch copied after first start |
| Neural filters disabled | `models` not copied |
| Camera Raw will not open | patch one folder too high |
| Scroll flicker | GPU compositing off |

<details>
<summary>Neural filters remain greyed out</summary>

The model cache must be in place before the first launch. Close the app, copy `models` from `patch`
into the install folder, open again.
</details>

## Notes

- 8 GB RAM beyond 3000 px canvases, 16 GB comfortable
- Adobe updater blocked until the copy is finished
- scratch disk on SSD, the system drive fills quickly

## Changelog

**27.1** — rebuilt, telemetry stub removed, model cache refreshed. History in
[CHANGELOG.md](CHANGELOG.md).
