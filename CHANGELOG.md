# Changelog

Changes to the public preview of the RayBotic Viewer. The version follows the
rbscan release the viewer reads.

<!-- Maintained by hand; only what users of the preview see. Each release tag
     vX.Y.Z published to GitHub needs a section "## [X.Y.Z]" here:
     scripts/publish_github_release.ps1 takes it as the release notes and
     copies this file to the GitHub repository as CHANGELOG.md. -->

## [Unreleased]

## [0.3.8] - 2026-12-07

### Added
- **Show and hide overlays.** Right-click the projection, the volume slice
  (also each MPR plane) or the 3D volume view and use *Overlays*. Switch each
  layer on or off: markers, measurements, sections, crosshair, axes, scale
  bar and more. *Alle einblenden* / *Alle ausblenden* switch all layers.
  Hidden markers cannot be picked or dragged. The viewer keeps the choice per
  view after a restart.

### Fixed
- **Closing a dataset or opening a session starts clean.** The volume, the
  comparison and the results of the old data no longer stay and mix with the
  next dataset.

## [0.3.6] - 2026-12-07

### Added
- **Annotate a volume on its own.** With only a volume open (FhG `.rek`/`.raw`
  or rbscan, no projections), set markers, measure distances and angles, draw
  sections and make reports in the volume slice.
- **MPR planes in their own windows.** *Eigene Fenster* in the MPR bar puts
  the three planes into windows that you can dock anywhere. Close all three
  to go back to the tiles.

### Changed
- **Reports in the report language.** *Firma & Berichte › Berichtssprache*
  sets the language of the HTML reports, independent of the UI language.
- **Layout files per user.** The window layout is saved in
  `%APPDATA%\RayBotic\`, so it is kept also when the viewer is installed in a
  read-only folder.
- **Volume file in the slice toolbar.** The open volume's file name is a chip
  at the start of the *Volumen-Schnitt* toolbar. Click it to load or close a
  volume.
- **Windowing in one place.** Window and level are set in *Fenster / Kontrast*
  (right-drag and *Auto* in the image stay). *Profillinie* and *Profil A→B*
  are one *Profil* button.

### Fixed
- Folders, scans and volumes with characters outside the Windows code page
  (e.g. Greek, Cyrillic, Japanese) in their path no longer crash the viewer.
- Too little memory for a dataset or volume shows a message instead of
  closing the viewer.
- Closing or switching a dataset during playback could crash the viewer.
- Picking another scan in the projection view could crash the viewer.
- Images larger than the graphics card's largest texture (more than 16384
  projections in a sinogram) are shown reduced instead of black.
- Upper-case `.RAW` projections next to a `.rek` volume no longer load the
  volume as a projection.
- CSV exports are safe for Excel: a field that starts with `=`, `+`, `-` or
  `@` is not run as a formula.
- Region reports whose names give the same file name no longer overwrite
  each other.
- English texts for write errors and file dialog filters.
- Frames shown again stay in the cache (least-recently-used).

## [0.3.5] - 2026-11-26

### Added
- **Compare Reconstructions** panel (View menu): two volumes, A and B, side by
  side or as tabs (`X` blinks between them), always on the same slice - also
  when their voxel sizes or boxes differ. Window, colormap and zoom are shared.
- 3D metrics in the comparison: A against B (grey-value fit, MAE, RMSE, PSNR,
  correlation, SSIM) and each volume on its own (noise, SNR/CNR, histogram,
  edge sharpness and MTF). Run on the GPU, on the CPU without it. *Save
  report…* writes an HTML report and a CSV with every value.
- Dynamic `0.3.4+` version readout in the start screen, loading screen, and About dialog, plus a **Geometry calibration** module availability entry on the loading screen (marked unavailable in the public preview).

## [0.3.4] - 2026-11-13

### Added

- Start screen: open an rbscan scan or a FhG folder (.raw/.rek) or a session,
  and reopen recently opened datasets with one click.
- Loading screen at start that lists the viewer's modules; the ones not part
  of the preview are marked as not available. A click or key skips it.
- The window's title bar is now the viewer's own menu bar (drag, double-click
  to maximise, minimise / maximise / close).

## [0.3.3] - 2026-11-12

### Added

- Windows installer (`RayBotic-Viewer-Preview-<version>-win64-setup.exe`)
  beside the portable ZIP: installs for the current user without administrator
  rights, with Start menu entry and uninstaller.

### Fixed

- Icons and the UI fonts were missing in the preview; the package now ships
  them.

## [0.3.2] - 2026-11-12

### Added

- Annotations and reports: set markers, measure distances and angles, draw
  sections and generate an HTML report from them (with your name, company and
  logo), or export the measurements as CSV. Annotations are not saved in the
  preview; the report and the CSV are written next to the scan.

## [0.3.1] - 2026-11-05

First public preview.

### Added

- Projection view: play through a series, window/level, colour maps, filters,
  intensity profile, sinogram.
- Volume slices in three planes and a 3D volume view.
- Trajectory view: the projections and the volume together in 3D, with the
  source and detector positions of the scan.
- Open rbscan scans (scan format 1.0) and FhG projections and
  volumes. Scans are only read, never modified.
