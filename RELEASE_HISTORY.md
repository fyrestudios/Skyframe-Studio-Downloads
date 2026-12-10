# Archived release notes

These are the original notes for prior versions. The changelog is maintained in [CHANGELOG.md](CHANGELOG.md). Historical installer links and checksums refer to old downloads; use the [latest release](https://github.com/fyrestudios/Skyframe-Studio-Downloads/releases/latest) for the current installer.

## Skyframe Studio 2.14.0 (v2.14.0)

Skyframe Studio 2.14 adds a built-in C++ routine for part of local detail restoration. It applies the same image calculations with fewer passes over each tile. A numerical fallback is included.

Stack and Finish processes your chosen original FITS exposures, shows its progress, and finishes your photo. The free Windows installer includes the runtime and creates desktop and Start menu shortcuts.

The isolated tile operation measured about 2.9× faster on the tested machine. Overall restoration improved modestly because other work dominates processing time. Image comparisons on a Helix stack were pixel-identical to the fallback.

Setup is unsigned and Windows may show a SmartScreen prompt.

**SHA-256**

- Setup.exe `7df4486f6fc019b626351cf70828e851f461ab12097699117b0203e5edba29ef`
- Portable ZIP `de361db60bb2b21e87c6384fbf7b704d30db42a7d0d702baf52981d8b894ba54`

[FFmpeg corresponding source](OPENCV_FFMPEG_SOURCE.md)

## Skyframe Studio 2.13.0 (v2.13.0)

**Stack and Finish** now runs new built-in tools for restoring local detail, cleaning up uneven sky and noise, and separating stars from the subject.

- **Local detail restoration** uses nearby measured star shapes and applies changes where separate groups of exposures support the detail. Open **View checks** to see the same subject crop before and after.
- **Star separation** fits neighboring stars together when their recorded profiles support it. Use **Star reduction** or view and export the separate subject and star layers.
- **Dark sky** checks for residual gradients and estimates fine grain and larger variations separately.
- **Open stack or video** can apply the new finish to a saved linear FITS. Choose a FITS folder for a fresh stack.

The tools run locally inside Skyframe and come with the free app. **Windows x64 Setup** includes Python and creates a desktop shortcut. The portable ZIP runs from an extracted folder. Setup is unsigned and Windows may show a SmartScreen prompt.

**SHA-256**

- Setup.exe `7e6c8ee69b33fbfb62d8fdbd215215add5440accade726ac353696cf5594916a`
- Portable ZIP `bae5b3a89adf9b7241e2b66a6f2eca3883b336eeeb040adeafc4805d4e8a5756`

[FFmpeg corresponding source](OPENCV_FFMPEG_SOURCE.md)

## Skyframe Studio 2.12.0 (v2.12.0)

Choose your FITS folder and click **Stack and Finish**. Open **View checks** while processing or after the photo is ready.

- Watch the stack grow on a consistent brightness scale, see the accumulated exposure time, and inspect where transient samples were rejected. Pin a stage while the run continues.
- Compare the basic stretch and Auto Finish at the same framing. Revisit the coverage map, estimated sky gradient and faint-detail checks when the data supports them.
- Stack multiple nights in one folder. Skyframe compares the same sky in independent groups of exposures and tests the correction on held-out regions. **Frame report** explains the decision.
- See the calibration, mixed-filter contributions, mosaic joins, comet positions, recovered highlights, or video alignment when those stages run.

**Windows x64 Setup** includes Python and creates a desktop shortcut. The **portable ZIP** runs from an extracted folder. Setup is unsigned and Windows may show a SmartScreen prompt.

**SHA-256**

- Setup `676beea345791352b664077ffa4d5c25d1950e565bb86f9466e7735a884be696`
- Portable ZIP `80c77e6fa1367a9bd6e11b483a80f99156e584edfe946eddc68964ead4671c0c`

[FFmpeg corresponding source](OPENCV_FFMPEG_SOURCE.md)

## Skyframe Studio 2.11.0 (v2.11.0)

## What's new in Skyframe Studio 2.11

- **Mix compatible Seestar filters automatically.** Skyframe stacks broadband and dual-band exposures separately, checks their shared stars and repeatable emission, and retains the broadband star colors. Unsupported combinations fall back to a single filter.
- **Improve corner stars in Auto Finish.** The correction runs where independent measurements agree and protects star centers and diffuse detail.
- **Protect faint mosaic detail.** When the panels have enough exposures, Signal Check carries independent exposure groups across the mosaic to help Auto Finish distinguish repeatable detail from noise.
- **Apply matching calibration frames.** Skyframe can use explicitly identified dark, flat, and bias frames from the selected folder. It checks compatibility and reports the corrections used.
- **Verify sky coordinates offline.** The included Gaia DR3 star positions can solve a supported field when FITS metadata or a recognized target gives an approximate pointing. Automatic color can still use online photometry.
- **Align Moon and planet details locally.** Watch verified alignment points appear where Skyframe can track the surface within a frame.
- **Keep adjustments sharp.** The last sharp preview stays on screen with an Applying adjustments indicator until the newest render is ready. Long alignment runs also refresh the provisional stack as more frames register.

## Windows downloads

- **Setup.exe** bundles the runtime and adds desktop and Start menu shortcuts. No separate Python install is needed.
- **Portable ZIP** can run from an extracted folder.
- Setup is unsigned. Windows may show a SmartScreen prompt.
- The bundled astrometry data use Gaia DR3. The included attribution notice identifies the catalog and its CC BY-NC 3.0 IGO terms.
- The Windows package uses the same FFmpeg decoder as 2.10. Its [corresponding source and build files](OPENCV_FFMPEG_SOURCE.md) remain available.

## SHA-256

| Download | SHA-256 |
| --- | --- |
| Portable ZIP | `bfd0ee4c869ce6463cd63ac66851bc91810a7f36b521a30c7501d580ed5326f6` |
| Windows Setup | `37794aeb5dcc47bcb4b07e2084380883b02b82158a57c07a7ff0f48dca97448e` |

## Skyframe Studio 2.10.0 (v2.10.0)

## What's new in 2.10.0

- **One-click mosaics from raw FITS.** Open a folder of overlapping pointings and click **Stack and Finish**. Skyframe stacks the fields, verifies shared stars, matches sky and brightness across the overlaps, and applies Auto Finish.
- **Watch the mosaic come together.** The preview updates as panels join. **Frame report** shows which panels contributed and which could not be connected. Supported Seestar files can be matched using shared stars even when their headers repeat the same target coordinates.
- **Single-field folders still stack normally.** Raw mosaics use native panel resolution. FITS built from relative alignment alone leaves out absolute celestial coordinates.

## Also new since 2.8.0

- Auto Finish better protects repeatable faint detail while smoothing uneven glow. Recognized galaxies get stronger bright-core protection, and compatible short exposures can recover clipped highlights.
- Moon and planet AVI or MP4 recordings can be ranked, aligned, and stacked automatically. Recognized comet sequences can use measured motion. Overlapping, plate-solved linear FITS stacks can also be combined.

## Windows downloads

- **Setup.exe** includes Python and the app runtime. Run Setup and click **Install** to get desktop and Start menu shortcuts.
- **Portable ZIP** is available for people who prefer to run from an extracted folder.
- Setup is unsigned, so Windows may show a SmartScreen prompt.
- The Windows downloads use FFmpeg under the LGPL 2.1 or later. The attached corresponding-source archive includes the exact upstream source snapshots and build notes.

## SHA-256

| Download | SHA-256 |
| --- | --- |
| Windows Setup | `f37cb58c95ee44226b9fa66f22c35d1df4f10e7684a100cdb5d4099b30ddb1e0` |
| Portable ZIP | `56286621f6ff98437e389e6628c257134b471f5f3dbf6d76c17f55bfaf3f86be` |
| FFmpeg corresponding source | `f43f0aeb4f88ccf0ea0aaea8f29394210b474d25f1b31119bf23f2ca4a2498d8` |

## Skyframe Studio 2.8.0 (v2.8.0)

## What’s new

- **Automatic cloud weighting.** Stack and Finish compares matched stars and gives locally dimmed areas less weight. Clear areas retain their usual contribution in both native stacks and 2× Bayer drizzle.
- **Visible during stacking.** The Cloud weighting preview shows the exposure beside its weight map. Frame report counts adjusted exposures.
- **Easier manual adjustments.** The controls are grouped under Light and sky, Color, and Detail. Enter an exact value or double-click a tone control label to restore its starting value.

## Windows downloads

- **Setup.exe** includes the runtime and creates desktop and Start menu shortcuts.
- **Portable ZIP** can run from an extracted folder.
- The Setup executable is unsigned and Windows may display a SmartScreen warning.

## SHA-256

| Download | SHA-256 |
| --- | --- |
| Windows Setup | `0cd29ed9dca61fc0e571444417a2ee2f9a27091fa75f9b48d68ae0a883dd3a2a` |
| Portable ZIP | `3a18480a67fd1efc4d14458824e3f24e5eb0dbbe997ce96f09d77e705383e1ba` |

## Skyframe Studio 2.7.0 for Windows (v2.7.0)

- **Stack and Finish** checks for long aircraft and satellite streaks. Detected streak pixels are omitted from native stacking and 2× Bayer drizzle, so the surrounding pixels can still contribute.
- Skyframe checks for streak candidates that recur at the same sky location. **Trail rejection** shows a detected streak and its mask, and **Frame report** summarizes affected exposures.
- The app header now shows the Skyframe Studio name by itself.

Download **Setup.exe** for a Windows installer with desktop and Start menu shortcuts. The portable ZIP also includes the runtime.

## Skyframe Studio 2.6.0 for Windows (v2.6.0)

- See an early image from the first aligned FITS exposures while registration continues. Select **Star matches** to see the measured matches.
- **Stack and Finish** starts from the raw exposures every time. Frame preparation overlaps integration when memory permits.
- Auto Finish checks faint structure recorded in both exposure groups before accepting the sky grade and noise reduction.

Download **Setup.exe** for the Windows installer with desktop and Start menu shortcuts. The portable ZIP also includes the runtime.

## Skyframe Studio 2.5.0 for Windows (v2.5.0)

- **Stack and Finish** and **Stack frames** start from the raw exposures every time. Export a linear FITS if you want to keep it for later editing.
- Follow real star matches, the running integration, rejected samples, and measured 2× Bayer brightness and coverage in the live view.
- Stacking corrects smooth camera-fixed glow when separate exposure groups confirm the pattern. Check **Frame report** for the result.

Download **Setup.exe** for the Windows installer with desktop and Start menu shortcuts, or **Windows-x64.zip** for the portable build. Both include the runtime.

## Skyframe Studio 2.4.9 for Windows (v2.4.9)

First public Windows release of Skyframe Studio, a one-click FITS stacker and photo editor for Seestar and other telescope captures.

## Install on Windows

1. Download Windows Setup (historical download).
2. Run Setup and click **Install**. Skyframe opens and adds a desktop and Start menu shortcut.

Setup installs for your Windows account and includes Python and the app runtime. The portable ZIP (historical download) is also available. The app processes images locally. Automatic star catalog color uses an optional online lookup.

Setup is unsigned. SHA-256 `5d1752f101e2432ec03e4b1e70ccf96fa91357b79f6760ca9577ed416fd5b3fd`.

## Changes in 2.4.9

- The finished stack opens fitted to the full frame. Suggested framing is optional.
- Color and levels preview during adjustments, then refine when you stop.
- Auto Finish measures noise in the subject across separate exposure groups and strengthens detail where those groups agree.
- Auto Finish protects highlights more strongly in recognized galaxy cores.
- Live stacking shows star alignment, the running stack, and rejected pixels.

[View the changelog](https://github.com/fyrestudios/Skyframe-Studio-Downloads/blob/main/CHANGELOG.md).

