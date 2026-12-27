# Changelog

Get the current Windows installer from [GitHub Releases](https://github.com/fyrestudios/Skyframe-Studio-Downloads/releases). For the full historical release descriptions, see [archived release notes](RELEASE_HISTORY.md).

## 3.2.1

- **Gentle zoom** is the new default in **Studio → Export 3D motion**. It starts on your full photo, eases closer with a small sideways drift and returns over 12 seconds. The camera stays level with no vertical bobbing.
- **Zoom only** keeps the view centered and the stars fixed to the photo. Orbit and Side to side are still available.
- The preview now targets 30 frames per second and limits sudden jumps after a delay. You can still adjust motion strength and choose a 5, 8 or 12 second loop.
- **Reduce noise** reduces faint yellow-green sky glow, grain and isolated color specks once before the camera moves. It starts on for deep-sky photos. If you want to keep more faint light, toggle it off in the preview.
- **Black sky** gives the video a darker background and switches on automatically when Skyframe detects a widespread dim yellow-green cast. Turn it off to keep more faint light around your subject.
- Skyframe now tries the Windows H.264 encoder directly to reduce compression artifacts around stars. If that encoder is unavailable, Skyframe tries the existing MP4 options.

The change applies to new video exports. Your still photo, stack and existing videos stay unchanged.

## 3.2.0

Pick a FITS folder and click **Stack and Finish**. Skyframe starts from your original files every time. No additional plugins or saved stack cache are needed.

- **Export 3D motion** in the Studio menu turns the finished edit into a silent 5, 8 or 12 second MP4 loop. Preview an orbit or a side-to-side move. Offline depth is simulated. With a reliable sky solution, optionally send the field center and search radius to VizieR to match Gaia DR3 parallaxes. In Gaia mode, only matched stars move relative to the background. Camera travel is exaggerated. This is a visualization, and the original still stays unchanged.

- **Seestar mosaics** can now follow a moving scan. Skyframe locates exposures with matching stars, groups overlapping views and weights their contribution by local coverage. An on-screen map shows where the frames landed. Unverified or missing areas stay unfilled.
- **Auto Finish** checks faint bright filaments and dark dust lanes in two groups of exposures. When the sky correction hides repeating detail, Skyframe tries gentler settings and checks the sky, grain, bright stars and clipping before accepting a change.
- **This run** shows clickable previews while stacking. Inspect a step without interrupting processing, or open **What changed?** to play or scrub through sampled stages. These small previews live in memory.
- **Moon and planet video** shows decoded input early, then the incoming frame alongside the running stack. The quality chart follows the selected frames, including local selections. A new C++ operation combines aligned color samples and weights.
- **Sensor correction** checks for isolated bright and dark rows or columns on compatible Bayer data. It requires movement across the line and confirmation in separate sets of exposures. Each frame is checked again before correction.

### Limits

Mosaic stitching depends on shared stars, frame coverage and available memory. A scan may produce a single field or a partial mosaic. Check Capture notes and Stack maps before exporting. Exposure time across panels is the sum of accepted exposures. Individual regions may have less time. The new faint-detail check requires a usable split stack and can leave the original finish unchanged. Some glow, uneven backgrounds and star fringes may remain.

## 3.1.0

Choose a FITS folder and click **Stack and Finish** as usual. Every run reads the original exposures. No saved stack is automatically reused.

- **Early preview** can show three aligned lights during the folder scan. It is provisional and precedes calibration and rejection.
- **Multi-scale stacking** keeps a deep color integration and builds paired brightness estimates with different weights for star sharpness. Additional fine contrast needs agreement across both exposure groups. The standard stack remains available when support or memory is insufficient.
- **Deep Sky** blends smoothing and contrast across the frame using repeated bright and dark structure. Full-resolution trials now check star widths, surrounding light and color. **Studio → Compare looks** previews Natural, Deep Sky and Dramatic. Remembering the selected look is optional.
- **Capture checks** can compare several real reference orientations, identify persistent isolated detector pixels and test for radial sensitivity changes with independent stars. A short matching broadband set of 4–11 lights can supply repeatable relative colors for individual stars in a deeper dual-band stack.
- **Skyframe Proof** lets you click to inspect local agreement and variation, blink between groups and review sampled aligned lights. Night and sensor comparisons depend on coverage and are available during the original run. **What changed?** shows the recorded processing stages, including amplified changes from denoising where available.
- **Multiple targets** with distinct FITS object names can be processed as a temporary gallery. Save the photos before closing it. **Studio → Watch FITS folder** shows a provisional live view and starts a fresh final scan after three quiet minutes. It requires incoming files on disk.
- **Moon and planets** can keep different frames for different regions and correct supported color offsets. SER accepts 8-bit samples and standard right-aligned 9–16 bit samples in 16-bit words. Packed formats and unknown raw layouts are unsupported.
- **Studio** can use a local, plate-solved survey FITS file to exclude corroborated regions from the sky fit. Only sky-sampling exclusions are transferred. Survey pixels never enter the photograph. Capture notes now include a rough exposure-time estimate under comparable conditions.
- **Export image** offers presets for social media, wallpapers and printing, plus a JPEG simulation. **Studio → Save stacking replay** exports an optional MP4 using measured previews in landscape, portrait or square format.

### Limits

Regional processing depends on evidence in the exposures. Full-resolution candidate selection still uses selected crops. Reference checks require suitable coordinates. Star-color estimates are relative, and the sensor model does not replace matched calibration frames. Live monitoring reads a folder without controlling the telescope. Replays use inspection-resolution stage images. Resizing for display adds no new captured detail. The application remains free for personal, noncommercial use.

## 3.0.0

- **Stack and Finish** still starts fresh. For supported Dark sky stacks, Auto Finish compares up to five edits on selected full-resolution areas. It checks fine variation, star contrast, faint detail and clipping. It keeps the original finish when the measurements are inconclusive.
- **Star and sky detail** gets local color-fringe control and more selective smoothing. Faint fields, galaxies and star fields get different trials. The standard preview stays lightweight. Use **100%** to inspect the full render.
- **Multiple nights** can contribute different weights. Skyframe checks for inconsistent detail across separate nights and shifted sensor positions when possible. It limits extra enhancement where the groups disagree. It never deletes source frames.
- **Alignment** can correct position-dependent errors when separate stars confirm the improvement. Fields that need this correction use native resolution. Other eligible Bayer fields can still use 2× drizzle. Compatible, explicitly identified raw master calibration files are now accepted under strict matching rules.
- **Moon and planets** support standard 8-bit and 16-bit SER in addition to AVI and MP4. Skyframe chooses how many frames to keep from measured sharpness and adjusts the finish at three scales.
- **Capture notes** explains decisions and suggests improvements. A rough remaining time appears after enough progress. If finishing fails after integration, the completed stack stays available in memory for export or another Auto Finish attempt.
- **Save project** in Edits makes an optional local .skyframe file containing the image and editing settings. Open it to resume work. Fresh stacking never loads a previous project automatically.
- **Sky labels** places selected catalog objects on images with suitable celestial coordinates. Export a separate 8-bit labeled PNG or choose **Safe to share** for linear FITS to strip the original metadata, including the sky solution.
- A new C++ OpenCL path tests selected blur operations on compatible GPUs. Skyframe checks speed and numerical agreement and keeps CPU processing when needed. No GPU setup is required.

## 2.18.0

- Recovering clipped highlights from short exposures can now work alongside 2× Bayer drizzle. The recovered cores retain the native measurements while the rest of the field gets finer sampling where coverage supports it.
- **Stack and Finish** keeps the one-click workflow. Skyframe checks for identical pixels in each field so a renamed copy of the same exposure cannot inflate the stack or the faint-detail check.
- **Star quality** compares the same stars across two groups of exposures. Where several nearby stars are consistently wider in one frame, that area can contribute less while sharper areas still count. A C++ routine measures elongation at any angle. Files are prepared in small batches on systems with enough memory.
- **Auto Finish** uses differences between independent groups of exposures to estimate fine grain and broader noise before the image is stretched. The Dark sky finish uses those measurements when supported. See **Noise by scale** under **View checks**.
- The redesigned workspace separates **Stack** and **Adjust**. Drag the **Split view** divider to compare the basic stretch and current edit at the same zoom. Preview levels show how many displayed pixels reach black or peak brightness.
- **Review frames** adds clickable star width, roundness and weight plots, filtering, search and a CSV report.
- **Edits** adds slider undo and redo, plus reusable tone presets. **Advanced finish → Curves** adds a brightness curve and controls for red and cyan saturation.
- Open single-page, unprofiled linear 16-bit unsigned or 32-bit float TIFF stacks. Export 32-bit linear TIFF for other photo tools. Linear FITS remains the format for keeping split checks, coverage and sky coordinates when available.

## 2.17.0

- Skyframe samples reference candidates across the session, and can refine small alignment errors when separate stars, including stars near the edges, independently support the correction.
- **Review frames** shows which exposures were stacked or skipped and previews the originals. You can ask Skyframe to retry a frame skipped for quality on the next fresh stack; other safety checks still apply.
- A C++ routine evaluates alignment measurements, with a portable fallback. The one-click workflow still stacks the selected exposures afresh.
- Added the Skyframe Studio Personal Use License; bundled third-party components retain their own terms.

## 2.16.0

- Auto Finish can test several noise-reduction strengths and selects a cleaner result only when the existing checks for faint detail, stars and sky are satisfied. It keeps the earlier setting when the tests do not support a change.
- A brief **Your result** explanation appears after Auto Finish. It summarizes available frame counts and checks, and says when a faint-detail comparison was unavailable.
- Stack and Finish still builds a fresh stack from the selected exposures; the new finish checks do not add a saved-stack cache.

## 2.15.0

- Auto Finish measures recognized galaxy cores and applies additional, smoothly blended highlight protection when the core is especially bright.
- When faint-detail checks soften a sky finish, Skyframe can still evaluate a cleaner result against its detail, color and star safeguards.
- Explicit color gains take precedence over automatic catalog color.

## 2.14.0

- A built-in C++ processing routine accelerates the local detail restoration pass while retaining the same measured signal safeguards.
- The portable numerical fallback remains available when the native routine is unavailable.

## 2.13.0

- Auto Finish uses measurements from different areas of the frame to restore supported nebula and galaxy detail.
- Improved star separation uses locally fitted profiles, including overlapping stars.
- Dark sky finishing checks uneven residual gradients and uses separate estimates of fine grain and coarser noise.
- **View checks** shows matched previews for supported detail restoration and the measured star separation.

## 2.12.0

- **View checks** makes measured previews from the current run available during and after processing. Integration keeps its brightness scale as exposure accumulates.
- Multi-night sky matching tests smooth background differences on independent exposures and held-out regions before applying a correction.
- Supported calibration, filter combination, mosaic assembly, video processing and automatic finishing expose additional measurements.

## 2.11.0

- **Stack and Finish** can stack compatible Seestar broadband and dual-band exposures separately, then combine them when shared stars and repeatable emission agree. Broadband supplies the star colors. Skyframe uses one filter when the comparison falls short.
- Skyframe uses compatible dark, flat and bias exposures recognized from FITS metadata. **Frame report** shows what calibration was applied.
- Auto Finish can correct mild star blur near the edges when independent star measurements agree. Eligible raw mosaics retain independent exposure groups for **Signal Check**.
- The Windows downloads include Gaia DR3 star positions for offline sky-coordinate checks when the FITS header or a recognized target supplies an approximate pointing. Gaia catalog color can still use online photometry.
- Lunar and planetary videos can align multiple surface regions and show **Alignment points** as they stack. Finish adjustments keep the previous sharp preview visible until the new image is ready, and long registrations refresh the provisional stack as more exposures align.

## 2.10.0

- Make a mosaic from one folder of raw FITS exposures with **Stack and Finish**. Skyframe detects overlapping pointings, stacks each field, and uses shared stars to align them. It then matches brightness and sky levels across the overlaps before Auto Finish.
- Supported Seestar captures can be grouped by the stars even when each FITS header repeats the same target coordinates. The live preview shows each panel joining the mosaic, and **Frame report** lists any panels it could not join.
- Raw mosaics use native sampling. A linear FITS built from relative alignment alone has no absolute celestial coordinates. Single-field folders use regular stacking.

## 2.9.0

- Auto Finish uses separate exposure groups to protect repeating faint detail and stars while smoothing uneven glow. This also works on saved linear FITS files that retain those groups.
- Recognized galaxies get stronger protection in bright cores and improved local contrast where the exposures support it. Auto can prefer compatible broadband Seestar exposures for galaxy color. Matching short exposures can recover highlights clipped in longer exposures.
- Open lunar or planetary AVI and MP4 files for automatic frame ranking, alignment and stacking. Recognized comet captures can use measured motion. Multiple overlapping, plate-solved FITS stacks can be joined as a mosaic.

## 2.8.0

- Automatically give locally dimmed areas less weight when matched stars provide enough evidence. Clear areas keep their usual contribution. This works with standard stacking and 2× Bayer drizzle.
- See the affected exposure and its **Cloud weighting** map during stacking. **Frame report** counts the exposures adjusted.
- Find manual adjustments under **Light and sky**, **Color**, and **Detail**. Drag a slider for a live preview or type an exact value. Double-click a tone control's label to restore its starting value.

## 2.7.0

- Automatically detect and mask long aircraft and satellite streaks in native and 2× Bayer stacking. Usable pixels from affected exposures still contribute.
- Check candidate streaks for features that repeat in the same sky location. View the mask during stacking and find the exposure count in Frame report.
- Simplified the app header to show the Skyframe Studio name by itself.

## 2.6.0

- An early preview from the first aligned exposures appears while registration continues. Switch to Star matches for the alignment diagnostic.
- Faster fresh stacks through more efficient per-frame processing and overlapping preparation with integration when memory permits.
- Auto Finish checks faint structure against both exposure groups. It can soften the sky grade or adjust denoising when the measurements support the change.

## 2.5.0

- **Stack and Finish** and **Stack frames** process the selected exposures every time. Export a linear FITS when you want to keep a stack for later editing.
- A stage strip follows the work as it happens. The live views label measured star matches, the running integration, rejected samples, and all-channel coverage during 2× Bayer drizzle.
- Stacking can correct smooth camera-fixed glow when separate exposure groups confirm the pattern. Frame report shows when the correction applied.

## 2.4.9

- Added a per-user Windows Setup executable with desktop and Start menu shortcuts. Setup includes the Python runtime.
- Auto Finish adapts brightness and color noise reduction to the fine grain measured in faint diffuse emission.
- Local contrast follows detail recorded in both exposure groups. Auto Finish gives recognized galaxy cores stronger highlight protection.
- The final image fits the full frame even if the basic preview was zoomed in. Suggested framing can be applied and reversed from the preview.
- Color and levels respond while you drag, then the preview refines after you stop adjusting.

## 2.4.8

- Improved contrast in diffuse detail that repeats across separate exposure groups, with protection for stars and bright areas.
- Added live stacking views for star alignment, the running integration, and rejected samples.
- Switched the interface to a black-and-white theme while displaying photos in color.

## 2.4.7

- Reduced uneven raised brightness patches in the dim sky near emission, with added protection for repeating detail and stars.

## 2.4.6

- Reduced colored mottling at two scales while preserving the dark sky and using the split stacks to protect faint structure.

## 2.4.5

- Improved detection of small dark pits in the outer wings of bright stars and corrected clustered dips while preserving the star cores.

## 2.4.4

- Reduced color grain and blotches after stretching. Added a restrained first pass for small dark dips near bright stars.

## 2.4.3

- Feathered the transition between protected diffuse emission and the darkened background.

## 2.4.2

- Reduced memory pressure during 2× Bayer drizzle by using temporary disk storage for integration weights.
- Further reduced weak diffuse glow near emission while protecting repeatable detail.

## 2.4.1

- Deepened weak background glow and used separate exposure groups to protect real, faint outer detail.

## 2.4.0

- Added automatic catalog-guided color and supported 2× Bayer drizzle using the original detector samples.
- Used the native stack as a color reference for drizzle to protect stellar colors.

## Earlier milestones

- **2.3.0** introduced optional automatic framing and reuse of the most recent matching stack.
- **2.2.2** introduced inspection and crop export at native pixel scale.
- **2.2.1** improved automatic galaxy-core protection and used the split exposures to guide fine-grain reduction.
- **2.2.0** added automated transparency normalization and supported sky-background matching across exposures.
