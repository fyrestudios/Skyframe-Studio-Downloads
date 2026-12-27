# Skyframe Studio

Skyframe Studio is a Windows app for stacking telescope exposures and finishing astrophotography images. Choose a folder of FITS files, click **Stack and Finish**, and watch the image come together.

## Download

[Download the latest Windows installer](https://github.com/fyrestudios/Skyframe-Studio-Downloads/releases/latest)

On the release page, choose the file ending in **Windows-x64-Setup.exe** under Assets. Run Setup to install the app and create desktop and Start menu shortcuts. Everything you need is included. You can skip the ZIP and source archives. The installer is unsigned, so Windows may display a SmartScreen warning.

## What's new in 3.2.1

In **Studio → Export 3D motion**, **Gentle zoom** starts on the full photograph and moves in and out over 12 seconds with a little sideways drift. Choose **Zoom only** to keep the camera centered. Use **Reduce noise** and **Black sky** to compare the sky and faint details before saving. Skyframe now tries Windows H.264 first for cleaner video.

[Read the 3.2.1 release notes](CHANGELOG.md#321)

## Also in 3.2

- **[Export 3D motion](CHANGELOG.md#320)** in Studio creates a looping MP4 from your finished photo. Use simulated depth offline or opt into Gaia parallax matching for supported star fields.

- **Seestar mosaic scans.** Open a folder of overlapping exposures. Skyframe follows the stars to group pointings and verify joins. Check **Stack maps** for uneven coverage or missing areas.
- **Faint detail in Auto Finish.** Skyframe checks bright and dark structure across two groups of exposures before changing how strongly it darkens the sky.
- **Live review.** Click a preview in **This run** to inspect a step as the stack builds. Play or scrub through the measured stages in **What changed?**
- **Moon and planet video.** See the incoming frame alongside the running stack. The quality chart reflects the frames selected for different areas of the surface.
- **Sensor lines.** Compatible Bayer captures get an extra check for persistent bright and dark rows or columns.

[Read the 3.2 release notes and limits](CHANGELOG.md#320)

## Inside Skyframe

- Watch stars align, exposures combine and transient pixels get rejected. **Review frames** lets you inspect a frame by clicking its point on a quality graph.
- Skyframe uses paired measurements to decide where sharper exposures can improve detail. **Deep Sky** protects repeatable bright edges and dark dust lanes as it smooths the background.
- Click a region in **Skyframe Proof** to inspect agreement between groups of exposures. Open **What changed?** to see the measured processing stages.
- Open lunar and planetary AVI, MP4 or supported SER recordings. Skyframe can choose different frames for different parts of the surface.
- Give **Stack and Finish** a folder with multiple clearly named targets for a temporary gallery. Save all photos before closing it.
- In **Studio**, compare three looks, monitor incoming FITS files, protect matching structures with a local survey FITS, or make a short MP4 replay. See the [changelog](CHANGELOG.md) for requirements and limits.
- Read **Capture notes** to see what happened and what might help next time. Use **Split view** to compare your finish to a basic stretch at the same zoom.
- Fine-tune color and curves, undo an adjustment or save a local project to reopen later. You can also open and save linear FITS and supported linear TIFF stacks.
- Turn on **Sky labels** for supported images with celestial coordinates. Export a separate labeled PNG or choose **Safe to share** on a linear FITS export to remove original metadata. The pixels themselves can still identify the field.
- Processing runs on your computer. Optional catalog color can use an online lookup.

Each **Stack and Finish** run builds a fresh stack. See the [changelog](CHANGELOG.md) and [historical release notes](RELEASE_HISTORY.md) for details and limitations.

## License and third-party components

Skyframe Studio is free for personal, noncommercial use under the [Personal Use License](LICENSE). Commercial and organizational use and redistribution require separate permission. This repository contains documentation and downloads. The application source is maintained privately. Third-party components retain their own licenses and notices, which are included with the installer. See the [FFmpeg source information](OPENCV_FFMPEG_SOURCE.md).

Sky labels use selected object coordinates from the [SIMBAD database](https://simbad.cds.unistra.fr/simbad/), operated at CDS, Strasbourg, France.

## Feedback

Use [GitHub Issues](https://github.com/fyrestudios/Skyframe-Studio-Downloads/issues) to report a problem or suggest an improvement. Please avoid sharing personal information or private files in public issues.
