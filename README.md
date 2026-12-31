<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/header-dark.svg">
  <img src="docs/header-light.svg" width="100%" alt="mp4trim">
</picture>
</p>

A video trimmer for Windows. Drag two handles, then export a lossless cut, an
MP4 that fits Discord's upload limit, or a GIF.

<img src="docs/screenshot.png" width="100%" alt="The mp4trim window: a video with a thumbnail timeline below it and the kept range marked by two handles">

## what it does

| Button | Result | Size |
| --- | --- | --- |
| **Trim** | A lossless cut (stream copy). Every track and all Dolby Vision and HDR10 metadata stay as they were. Takes seconds. | Same bitrate as the source. A 67 Mbps clip is about 8 MB per second. |
| **Discord** | An H.264 MP4 (NVENC on NVIDIA GPUs, x264 otherwise) at a bitrate worked out from your Discord limit. The real size is checked afterwards, and the clip is encoded again at a lower bitrate if it came out too big. | Under the limit you picked, or it tells you to pick a shorter range. |
| **GIF** | A palette GIF. Size and frame rate step down until it fits. | Under the limit, or it tells you to pick a shorter range. |

Every export is copied to the clipboard as a file, so Ctrl+V puts it straight
into Discord. **Show in folder** appears in the status bar.

Pick your limit (Free 20 MB, Nitro Basic 50 MB, Nitro 1 GB) in the box beside
the export buttons, or under **Options → Discord upload limit**. It is
remembered between runs.

## install

**Installer, for any 64-bit Windows 10 or 11 PC:** download
`mp4trim-*-win64.msi` from the
[releases page](https://github.com/blarer/mp4trim/releases) and run it. Python,
Qt, the Visual C++ runtime and ffmpeg are all inside, so nothing else is
needed. It installs for your user only, without admin rights, and adds a Start
Menu shortcut. A newer version replaces the old one in place.

- With an NVIDIA GPU, Discord exports use NVENC, which is fast.
- With any other GPU, or none, they use the x264 CPU encoder. The size targets
  are the same; it is only slower.
- **Help → About** shows which ffmpeg and encoder are in use.

**From source**, with Python 3.11 or newer:

```
pip install PySide6
python fetch_ffmpeg.py        # once: downloads ffmpeg into ./ffmpeg
python mp4trim.py [file.mp4]
```

Without `./ffmpeg` it uses the ffmpeg on your `PATH`
(`winget install Gyan.FFmpeg`). The app tells you if it finds neither.

**Updates:** on launch the app checks the GitHub releases page. If there is a
newer version it downloads the installer in the background and shows an
**Update to** button in the status bar; one click installs it and restarts.
**Help → Check for updates** does the same by hand. Set `MP4TRIM_NO_UPDATE=1`
to turn it off.

## use

- **Timeline:** thumbnails, a time ruler, a green in-handle and a red
  out-handle. Scroll to zoom around the cursor, Shift+scroll to pan,
  double-click to reset. The thin strip underneath is always the whole file,
  with your range and the zoom window on it.
- **Fine scrubbing:** while you drag the playhead or a handle, pull the mouse
  further below the timeline to slow the drag: ½ speed, ¼ speed, then fine. A
  badge above the playhead shows the speed. Moving back up returns to full
  speed without a jump.
- **Exact frames:** while you drag, the preview shows the true frame at the
  playhead. Decoded frames are kept in memory for this, up to about 420 MB.
- **Next clip:** « and » (or PgUp and PgDn) open the previous or next video in
  the same folder. The status bar shows "clip N of M".
- **Keyframes:** a lossless cut can only start on a keyframe. If your in-point
  is between two, the label says how much earlier the clip will start; press
  **K** to snap to it. **Options → Frame-accurate trim** cuts exactly instead,
  but it re-encodes and drops Dolby Vision.
- **Playback:** hardware decoding with sound. If Windows cannot decode a file,
  the app switches to previews decoded by ffmpeg. HDR is tone-mapped for
  previews, snapshots, GIFs and Discord exports.
- **Snapshot:** takes the current frame at full resolution. Drag to crop, then
  copy it or save a PNG.
- **Several audio tracks:** Discord exports use track 1. **Options → Mix all
  audio tracks in Discord MP4** mixes them instead. Turn it on only if the
  tracks differ, such as game and microphone, or the sound doubles in volume.

Exports never overwrite a file. They are named like
`clip_trim_0m14s-0m36s.mp4` or `clip_discord50mb_0m14s-0m36s.mp4`, then
`… (2).mp4` if that name is taken.

### speed and crop

**FX**, or the F key, opens an editor in its own window:

- **Speed ramps:** keyframe the speed from 25% to 400%. Double-click the speed
  lane to add a keyframe, drag it to change its time or speed, right-click for
  presets and interpolation (hold, linear, ease). Sound follows with its pitch
  corrected, and a checkbox mutes it in slowed parts. **HQ slow-mo** adds
  in-between frames for smoother slow motion; the export takes much longer.
- **Crop and pan:** drag a crop window over the video and keyframe it so the
  picture follows the action. A smaller window zooms in.

FX apply to all three exports. **Trim** re-encodes while FX are active, because
a stream copy cannot apply filters. The range label shows the output length
(`KEEP 8.0s → 12.4s`), and sizes are planned from it. Keyframes are saved next
to the clip in `<name>.fx.json` and come back when you open it again.

### how the Discord export picks quality

The label shows the plan as you drag, for example
`Lossless ≈ 415 MB · Discord 50 MB → 1080p60 · 7.0 Mbps`.

1. The budget is 93% of the limit, minus sound (128 kbps, or 96 on the free
   tier).
2. The video bitrate is the budget divided by the length, never above the
   source's own bitrate.
3. The highest resolution and frame rate that still look clean at that bitrate
   are used: 1440p60, 1080p60, 1080p30, 720p60, 720p30, 540p30, 480p30.
4. The clip is encoded, measured, and encoded again lower if it is too big.

If a selection is too long to look acceptable even at 480p, the app warns you
first and tells you the longest length that fits.

One 1440p60 AV1 clip as an example, 51.5 s long and 415 MB lossless:

| Limit | Result |
| --- | --- |
| 20 MB | about 19 MB, 720p60 |
| 50 MB | 47.3 MB, 1080p60 |
| 1 GB | 439 MB, 1440p60 (the source bitrate, so nothing to reduce) |

### keyboard

Most of these also have a button or a menu entry. **F1** shows a list in the app.

| Key | Action |
| --- | --- |
| `Space` | play or pause |
| `I` / `O` | set in / out at the playhead |
| `Home` / `End` | jump to in / out |
| `,` / `.` | previous / next frame |
| `Left` / `Right` | 1 s back / forward (`Shift` for 10 s) |
| `PgUp` / `PgDn` | previous / next video in the folder |
| `K` | snap the in-point to a keyframe |
| `Z` | reset the timeline zoom |
| `Ctrl+R` | reset in and out to the whole file |
| `Enter` | trim |
| `D` | Discord MP4 |
| `G` | GIF |
| `S` | snapshot |
| `F` | FX editor |
| `M` | mute |
| `F11` | fullscreen (`Esc` leaves it) |
| `Ctrl+O` | open (drag and drop and **File → Open Recent** work too) |

### environment variables

For debugging and tests:

| Variable | Effect |
| --- | --- |
| `MP4TRIM_NO_UPDATE=1` | Skip the update check. |
| `MP4TRIM_UPDATE_FEED=<url or file>` | Read releases from somewhere else (the tests use a local JSON file). |
| `MP4TRIM_NO_NVENC=1` | Use the x264 encoder even on an NVIDIA GPU. |
| `MP4TRIM_USE_PATH=1` | Ignore the bundled ffmpeg and use the one on `PATH`. |
| `MP4TRIM_SETTINGS=<file.ini>` | Keep settings in an ini file instead of the registry. The tests set this so they never touch your own. |

## build

```
pip install PySide6 cx_Freeze
python fetch_ffmpeg.py
python setup.py bdist_msi
```

The installer lands in `dist/`. The build stops if `./ffmpeg` is missing, so an
installer cannot ship without it.

## tests

They run against a real clip and encode video, so they take a while:

```
python tests/run_all.py <clip.mp4>          # the main suites, with a summary table
python tests/run_all.py --fast <clip.mp4>   # without the two slow export suites
```

`run_all.py` runs these, and each also runs on its own:

```
python tests/check_update.py                # updater: feed rules, download, UI
python tests/check_v21.py <clip.mp4>        # fine scrubbing, folder navigation, theme
python tests/check_glass.py <clip.mp4>      # panels: auto-hide, volume, mute, fullscreen
python tests/check_responsive.py <clip.mp4> # panel layout at several window widths
python tests/check_fx.py <clip.mp4>         # speed ramps and crop
python tests/check_scrub.py <clip.mp4>      # scrubbing: latency, exact frames, cache
python tests/check_misc.py <clip.mp4>       # GIF steps, frame-accurate trim, snapshot
python tests/ui_smoke.py <clip.mp4>         # drives the window: marks, zoom, export, cancel
python tests/check_exports.py <clip.mp4>    # every limit: size, codec, sound, length
python tests/check_tiers.py <clip.mp4>      # Discord limits on a real clip
```

These are run by hand:

```
python tests/quality_compare.py <clip.mp4>            # side-by-side frames and colour tags
python tests/check_portable.py <app_dir> <clip.mp4>   # built app, no ffmpeg on PATH, no NVENC
python tests/accept_installed.py <clip.mp4>           # the installed app, with real key presses
python tests/make_screenshot.py <clip.mp4>            # redraws docs/screenshot.png
```

## layout

```
mp4trim.py           entry point; re-exports the modules below
mp4trim_app.py       main window and playback
mp4trim_core.py      probing, export planning, ffmpeg commands
mp4trim_workers.py   background jobs: thumbnails, scrubbing, exports
mp4trim_widgets.py   timeline, snapshot dialog, panels
mp4trim_fx.py        speed and crop keyframes
mp4trim_fxwin.py     the FX window
mp4trim_updater.py   updates from GitHub releases
setup.py             cx_Freeze build: exe and MSI
fetch_ffmpeg.py      downloads the ffmpeg that the installer bundles
make_icon.py         redraws icon.ico and icon.png
tests/               the checks above
docs/                pictures
```
