# Totem

Totem is experimental smartphone GNSS positioning software for Android. This
repository contains the current Totem APK release, user manual, and release
checksums.

## Download

- APK: [totem-release-dec03-2026.apk](https://github.com/YangRiverJiang/totem-release/raw/refs/heads/main/totem-release-dec03-2026.apk)
- User manual: [docs/Totem_User_Manual.pdf](docs/Totem_User_Manual.pdf)
  ([Word version](docs/Totem_User_Manual.docx))
- Build date: Dec03-2026
- Release date: December 3, 2026
- App version: 2026.12.03-guest
- Android package: `com.sleepy.totem.guest`
- Source commit: `2f170a440ebc`
- Embedded Sleepy commit: `763611b0`
- SHA-256: `421BA83B7D5977AE0877325623ECE1D90679022FD27129EBEB4230EAE5EF31E3`

## APK Changelog

### 2026.12.03-guest

- Restored date-based app versions and aligned the installed version, About
  information, user manual, and release metadata.
- Updated the embedded Sleepy engine and improved startup, shutdown, and
  preparation of local replay datasets.
- Improved saved Engine Options, NTRIP/TCP stream handling, and support
  diagnostics.
- Adjusted the main tabs for the four-page public interface and refined
  the Solution and Dataset Log layouts.
- Fixed periodic Dataset Log flashing; dataset names now display in full with
  adaptive font sizing or wrapping.
- Restored the complete AMap renderer in the APK and verified release
  packaging and installation.
- Updated the user manual, current interface figures, release metadata, and
  checksums for source commit `2f170a440ebc`.

### 2026.09.15-guest

- Added configurable Android and TCP GGA location sources, including a map
  reference marker and epoch-aligned ENU error comparison.
- Reorganized the lower-left Map display into aligned directional Phone/Totem
  STD and reference-error tables, with independent visibility controls and an
  optional compact 3D STD legend.
- Improved map marker prediction, track continuity, camera following, and map
  provider switching for smoother high-zoom field use.
- Prevented zero-satellite DR fallback frames from replacing the last valid
  GNSS marker type or changing its solution color.
- Updated the Totem and embedded Sleepy build dates and aligned this APK with
  source commit `5ff5735`.

### 2026.08.23-guest

- Added built-in NTRIP and TCP stream profiles while preserving saved endpoint
  and processing settings.
- Improved NTRIP account validation, fresh-position GGA delivery, reconnect
  behavior, and correction-stream relay handling.
- Expanded RTCM3 observation and metadata decoding for broader caster and base
  station compatibility, including common legacy and MSM message variants.
- Added optional solution-type counts and a compact Phone/Totem ENU standard
  deviation comparison on the Map page.
- Improved map accuracy presentation and aligned the East, North, and Up STD
  table columns across changing values.
- Updated release metadata, checksum, and source alignment for commit
  `2db5b07`.

### 2026.07.22-guest

- Updated the default broadcast ephemeris endpoint to the Jul22 validation
  stream at `70.72.235.104:17003`.
- Added build-variant map key routing so debug builds and release builds use
  separate Google/AMap API keys.
- Updated release metadata, checksum, and source alignment for commit
  `8cb26bb`.

### 2026.07.17-guest

- Fixed replay and post-process preparation for exported Totem datasets,
  including packages that contain masked internal files.
- Added a fallback export path when Android cannot create a Downloads entry, so
  users can still share the generated package.
- Improved AMap coordinate alignment by applying WGS-84 and GCJ-02 conversion
  for map markers, camera state, tracks, and overlays.
- Persisted engine options so replay and post-process pages can reuse the
  latest app-side processing settings more reliably.
- Corrected the Android package version name to `2026.07.17-guest`.
- Updated release metadata, checksum, and user manual for the Jul17-2026 APK.

## Install

Install with ADB:

```powershell
adb install -r totem-release-dec03-2026.apk
```

Or copy the APK to an Android phone and open it from the system file manager.
If Android blocks installation, enable installation from the current source in
system settings and retry.

## Device Requirements

- Android device with raw GNSS measurement support.
- Android 10 or newer is required. This APK is for ARM64 devices.
- Location permission must be allowed while using the app. It is recommended to enable the "Force full GNSS measurements" option in the Android "Developer options" menu.
- Internet access is required for online maps, broadcast ephemeris streams, and
  network correction streams.

## First Run

1. Open Totem.
2. Grant location permission when Android asks for it.
3. If Google Maps is unavailable on the device, switch the map provider to AMap
   or OSM from the map selector.
4. Wait outdoors until the phone GNSS marker appears on the Map page.
5. Follow any battery-optimization or special-access prompts shown by the app
   before a long-running field session.

## Configure Processing Before Solving

Open Options before starting a field session and select the processing mode:

- SPP: Standard point positioning. Broadcast ephemeris is required. Network
  correction streams are not required.
- SPK: Standard point kinematic positioning. Network correction streams are not
  required, but broadcast ephemeris is required.
- RTK: rover-base relative positioning. Configure broadcast ephemeris and the
  correction/base stream first.
- DSPP: differential SPP. Configure broadcast ephemeris and the correction/base
  stream first.

The Control page can collect measurements without solving. To produce live
Totem solutions, configure the mode, broadcast ephemeris, and any required
correction streams, then press Collect and then Solve.
For each broadcast ephemeris or correction stream, choose the source type
that matches the service:

| Source type | Connection settings | Check before Solve |
|---|---|---|
| TCP | Server host/IP and port | The endpoint must provide the required RTCM data. |
| NTRIP | Caster, port, mountpoint, and account | Validate the selected stream and check that valid RTCM data arrive. |

For NTRIP, tap Browse mountpoints, select a mountpoint with Use stream, and
then tap Validate selected stream. Account authorization alone does not prove
that usable correction data are arriving. Some services require a fresh GGA
position before sending data, so begin outdoors with a valid phone position.

The profile menu includes NTRIP-based and TCP-based starting points, Save as
profile, Apply profile, and Restore defaults. Enter your own service details.
Restore defaults clears active NTRIP passwords while keeping saved profiles.
Check the selected mode and streams after applying a profile.

## Collect Data

1. Open the Control page.
2. Check Battery, Memory, Temperature, Measurements, Solutions, Failure Rate,
   and Duration.
3. Press Collect to record phone GNSS measurements.
4. Press Solve if live positioning is needed.
5. Keep the app open during the field session.
6. Stop Solve first if it is running, then stop Collect when the session is
   complete.

For replay, every mode needs phone measurements and broadcast ephemeris data.
For RTK and DSPP replay, the dataset must also include correction/base data.
Collect with Solve enabled and the required streams configured if you want
post-process replay later.

A Reachable stream status is a transport check, not proof of usable GNSS data
or successful positioning. In Log output, retain broadcast ephemeris and any
required base/correction inputs for later replay. Keep verbose traces off for
ordinary field sessions.

## Export Data

1. Open Log and locate the recorded dataset.
2. Tap the share/export icon on its row to create an export package.
3. Choose a compatible app from Android sharing, or copy the saved ZIP file.
4. For multiple datasets, select their checkboxes and use Actions > Share selected.

The bottom Export action can also export the current or latest session when
available.

Measurement text files and solution files are kept readable. Internal
diagnostic files may use a binary masking format.

## Replay And Post-process

1. Open Log and choose a dataset recorded by this installation of Totem.
2. Tap its circular-arrow replay icon to open Replay logged data.
3. Leave Use current options off to reuse saved processing options, or turn it
   on and open Options to choose the desired replay settings and mode.
4. Press Process to start processing.
5. Wait for the completion message, then use Export if results are needed.

Every replay mode requires recorded phone measurements and broadcast
ephemeris. If the dataset does not contain broadcast ephemeris data, it cannot
be replayed in any mode. If the selected mode is RTK or DSPP but the dataset
does not contain correction/base data, Totem stops before launching the engine
and asks you to switch to SPP/SPK or use a complete dataset.

This public build supports replay of locally recorded datasets; external ZIP
import and external post-processing are unavailable.

## Main Pages

- Map: phone position, Totem solution position, map provider, legend, recenter,
  and zoom controls.
- Control: measurement collection, solving, session counters, export, and
  compact console messages.
- Solution: current solution, timing, position, accuracy, geometry, and motion.
- Satellites: skyplot and constellation legend. View list opens the full-screen
  satellite signal table.

Map settings can show or hide the directional STD table, reference-error table,
and compact legend independently. Solution-type counts are optional. Location
providers lets you choose Phone and Reference sources, leave Phone unselected,
or add a TCP GGA source. Reference data are used for error evaluation.

## Troubleshooting

- No map: switch map provider, check network access, or move to an area with
  available map data.
- No phone position: confirm location permission and move outdoors.
- No Totem solution: confirm Solve is enabled, broadcast ephemeris is available,
  and the selected mode has any required correction stream.
- RTK or DSPP replay is blocked: use a dataset collected with Solve and
  broadcast ephemeris plus correction/base streams, or switch replay mode to
  SPP/SPK when correction/base data is unavailable.
- Export fails: check available storage and retry after closing other apps.
- Unsupported device: the phone may not expose Android raw GNSS measurements
  required by Totem.
- NTRIP is authorized but produces no usable data: check the mountpoint,
  RTCM stream validation, and whether the service requires a fresh GGA position.

## Publications

- Author profile: [Yang Jiang on Google Scholar](https://scholar.google.ca/citations?user=vfQfXkMAAAAJ&hl=en)
- Thesis: Yang Jiang, [High-accuracy Smartphone RTK Positioning: Major
  Challenges and Innovative Solutions](https://ucalgary.scholaris.ca/items/31d85cbd-6270-4948-8a76-007c54df7d70),
  PhD thesis, University of Calgary, 2025.

## Repository Files

- `totem-release-dec03-2026.apk`: installable Android release APK.
- `docs/`: Totem user manual in PDF and Word formats.
- `media/totem-demo-placeholder.gif`: placeholder for a future usage GIF.
- `checksums.sha256`: checksums for the current APK and both manual files.
- `release.json`: current version, package, source commits, and artifact metadata.
- `LICENSE`: release license notice.

## Use Notice

Totem is an experimental smartphone GNSS positioning software. Results depend on
device hardware, Android raw GNSS behavior, satellite visibility, correction
availability, and the surrounding signal environment. Do not use this preview
build for safety-critical navigation.

This preview has a six-calendar-month app access window. The native engine
separately rejects data epochs newer than its compiled 180-day horizon;
historical data remain eligible while app access is valid. Use a current build
for later field sessions and check About for installed build information.
