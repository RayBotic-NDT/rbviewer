# RayBotic Viewer - Preview

A fast desktop viewer for X-ray CT data from robot-guided scans, for Windows
x64. Open a scan, play through its projections and look at the reconstructed
volume - in slices, in 3D, or together with the projections along the scan
path.

This is an early, deliberately small preview of the viewer RayBotic uses in
its robot CT cells. It only reads data: scans are never modified.

> This repository holds the releases only. The viewer itself is developed
> elsewhere; there is no source code here.

## Features

| | |
| :--- | :--- |
| **Projections** | Play through a projection series frame by frame or as a movie. Window/level, gamma, colour maps, inversion, filters, intensity profiles, sinogram. Full float precision on the GPU, no JPEG round trips. |
| **Volumes** | Slices in three planes and a ray-cast 3D volume view. |
| **Trajectory** | Projections and volume together in 3D, along the source and detector positions of the scan. Click a position to jump to its projection. |
| **Annotations & reports** | Markers, distances, angles and sections on projections and volume slices. Generate an HTML report (with your name, company and logo) or export the measurements as CSV. Annotations are not saved in the preview. |
| **Formats** | [rbscan](https://raybotic-ndt.com) as the base format: scans (`scan.rbscan.h5`) and `*.rbscan` archives. Import of FhG projections (`.raw`) and volumes (`.rek`). |

Not part of the preview: reconstruction, saving annotations and sessions, conversion between formats, and the connection to the CT cell.

## Getting started

1. Download from the [latest release](../../releases/latest) either the
   installer `RayBotic-Viewer-Preview-<version>-win64-setup.exe` or the
   portable `RayBotic-Viewer-Preview-<version>-win64.zip`.
2. Run the installer (installs for the current user, no administrator rights)
   and start *RayBotic Viewer Preview* from the Start menu - or unzip the ZIP
   anywhere and run `bin\raybotic_viewer.exe`.
3. **File > Open Folder** and pick
   - the folder holding `scan.rbscan.h5` for an rbscan scan, or
   - a folder of FhG `.raw` projections.

   **File > Load Session** opens `*.rbscan` archives.

Requirements: Windows 10 or 11 (x64) and a graphics driver with OpenGL 3.3.

If Windows SmartScreen warns about an unknown app, choose *More info > Run
anyway*. To check the download, compare its checksum with the one in the
release notes:

```powershell
Get-FileHash .\RayBotic-Viewer-Preview-<version>-win64.zip -Algorithm SHA256
```

### Keyboard and mouse

| Key | Action |
| :--- | :--- |
| Space | Play / pause |
| Left / Right | Previous / next projection |
| Home / End | First / last projection |
| R | Reset the view |
| Mouse wheel | Zoom |
| Right mouse button | Pan |

The interface is available in German and English (switch top right).

## Versions

The version follows the rbscan release the viewer reads: viewer 0.3.x opens
rbscan 0.3 scans. Versions 0.x are previews; a preview stops starting some
weeks after its release, so please use the newest one. Changes are listed in
[CHANGELOG.md](CHANGELOG.md).

## License and feedback

Free to use under the terms in [LICENSE.md](LICENSE.md). Third-party
components are listed in `THIRD_PARTY_NOTICES.md` inside the download, with
their license texts in `licenses/`.

Questions, feedback and bug reports: support@raybotic-ndt.com -
[raybotic-ndt.com](https://raybotic-ndt.com)
