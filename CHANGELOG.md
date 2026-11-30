# Changelog

All notable changes to Fotowache. Versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Security
- **Dependencies refreshed (`cargo update`, lock file only):** clears the two
  high advisories on the XML parser used when building the Wayland bindings
  (RUSTSEC-2026-0194/0195, build-time only), plus advisories on the URL
  parser, the browser launcher and the bundled root certificates, and the
  yanked / unsound crates. The security audit of the lock file now reports no
  findings (five transitive "unmaintained" notices remain, no fix upstream).
  Major upgrades (egui/eframe 0.37, wgpu 30, rfd 0.18, pollster 1.0) need code
  changes and are left for a separate piece of work.

### Tests
- Updater: more unit tests (version comparison edge cases, package suffix per install kind, failed swap leaves nothing half-done, nested copy).

### Fixes
- **Top toolbar at the smallest window size:** at the minimum window width
  the toolbar was wider than the window, so "Batch develop…" was cut off and
  "Panorama…" could not be reached. The toolbar now wraps onto a second row.
- **Filmstrip:** the file names below the thumbnails were half hidden by the
  status bar; the strip is now tall enough to show them.
- **Panorama window:** the star rating bar floated over the first line of the
  window; the window now sits above the floating bars (same for the AI log).
- **Sliders in the right-hand panel:** every slider row now uses the same
  label, slider and value columns, so the slider edges line up across all
  groups (before, each group started its sliders at a different position).
- **Batch dialog:** "resize to" next to "full resolution" read like a
  contradiction. The option is now "Limit size" with "longest side" next to
  the pixel value, and "full resolution" while it is off.
- **Remove objects:** switching the tool on no longer widens the bottom tool
  bar and moves its buttons. The brush size, the options and the undo button
  sit in a second bar above it; the undo button is capitalised like the others.

## [2.2.2] - 2026-11-11

### Fixes
- **Command line image generator:** a relative output path (`--ziel bild.png`)
  was written into the runtime's own folder, and the command reported a
  failure although the image had been created. Output paths are now resolved
  against the current folder.

## [2.2.1] - 2026-10-21

### Fixes
- **Crash when opening a photo:** clicking a thumbnail could close the app
  instantly. The multi-core runtime used by the raw decoder
  shut itself down whenever the thread that had used it last ended, and the
  next photo's decoder then accessed a lock that no longer existed. The main
  thread now keeps the runtime alive for the whole session.
- **Reset gave no feedback:** the confirmation in the status bar was replaced
  by the photo counter at the next automatic save, a few milliseconds later,
  so a reset looked as if nothing had happened. Messages now stay visible for
  a few seconds; the same applied to resetting several selected photos.
- **Image generator window slowed the interface:** it checked the system
  version by starting a helper program on every redraw. The result is now
  determined once.

### Image generator
- **Unrestricted mode creates photos by default:** without a style in the
  description the open model tended to paint (illustration and comic look,
  with German and English descriptions alike). It is now asked for a
  photograph unless the description names a drawing style such as comic,
  drawing, painting or watercolour. A hint in the window says so.
- Descriptions in English are understood more precisely by this model than
  other languages.

## [2.2.0] - 2026-10-21

### Reset
- **Reset to how the photo was imported:** a Reset button next to before/after
  and in the toolbar (Ctrl/⌘ + Shift + R) returns all sliders, crop, rotation,
  retouching and added content to the state the photo had when it was opened
  (automatic settings, or the settings of another application's XMP file).
  Undo brings the edits back.
- Works on all selected photos at once; star ratings are kept.
- Every slider group has its own reset (↺ next to the group name), shown only
  when something in the group was changed.
- Double-clicking a slider name now returns it to its imported value instead of
  zero — the automatic settings already set values on import, so zero was never
  where the photo started.
- A photo moved back exactly to its imported state counts as unedited again.

### Sharpness
- **The fitted view on high-density screens was soft:** it showed the reduced
  working copy stretched to the screen. It now shows a section developed from
  the full raw data at the exact screen resolution (recomputed when you let go
  of a slider).
- **1:1 and the zoom percentage** now refer to physical screen pixels; before,
  1:1 on such screens was really 200 % and interpolated.
- **Export and 100 % view:** the lens correction now samples with a Lanczos
  filter instead of bilinear interpolation, which cost fine detail on every
  photo with a lens profile. Noise reduction behind the correction was widened
  to match, so high-ISO photos are not noisier than before.
- Holding before/after now also switches the full-resolution section; the
  clipping warning (J) appears there too.

### Image generator
- **Unrestricted mode (18+), optional:** a second open image model without a
  content filter, unlocked after confirming your age with your date of birth
  (only the confirmation is stored). Fixed limits: descriptions aimed at
  children or teenagers are refused before the model starts, the model is
  always told that everyone shown is an adult, and it only creates images from
  a description, never from your photos. Separate download of about 8.5 GB.
- Command line: `--frei-bestaetigen DD.MM.YYYY`, `--frei-installieren`,
  `--frei-entfernen`, `--bild "…" --frei`.
- The generator window opens centred instead of under the rating bar.

### Fixes
- Undoing a retouch or added content now also removes it from the picture.
- Changes to detail, effects and lens sliders are saved right away, not only
  when switching photos.

## [2.1.0] - 2026-10-21

### Local AI
- New optional **local AI**, installed with one click (about 3.3 GB, pinned
  versions, SHA-256 verified, resumable). It runs entirely on the computer; the
  previous server-based AI is gone.
- **Develop with AI:** the AI describes and classifies the photo (scene, light,
  people, sky, haze, colour cast, suitable look); Fotowache turns that into
  slider changes on top of the automatic settings, checks brightness by
  rendering the result, and keeps all guard rails. Strength gentle / normal /
  strong, AI log with what was seen and changed.
- **AI fill** for the object removal brush: removes large objects by
  recreating the area from its surroundings.
- **Add:** paint an area and describe what should appear (e.g. clouds); the new
  content is placed into the raw data and follows all sliders.
- **Image generator** (bonus, separate download of about 5.2 GB): create images
  from a description, locally.
- Command line: `--ki-installieren`, `--ki-entfernen`, `--ki` (batch with AI),
  `--hinzufuegen`, `--bild`, `--generator-installieren`, `--ki-laufzeit-pruefen`,
  `--ohne-automatik` (all sliders at zero).

### Panorama
- New **Panorama…** for two or more selected photos, built on the published
  methods for this task: overlaps are found automatically in any order, photos
  that do not fit are left out with a reason, all photos are aligned together
  as rotations around one point with one shared focal length (bundle
  adjustment), the horizon is straightened, brightness is matched, seams are
  placed where the photos agree (moving people come from one photo only) and
  blended across several frequency bands.
- **Parallax correction:** where nearby and distant objects do not line up
  (handheld series), the photos are adjusted along the seams with a
  content-preserving mesh warp that keeps straight lines straight. If the
  photos were taken from clearly different positions, the report says so.
- Lens distortion, colour fringing and vignetting are corrected from the
  camera's or the database's lens profile before stitching; the panorama keeps
  the capture date.
- Projections cylinder, sphere and flat.
- Empty edges are either cropped to the largest fully covered rectangle (as an
  editable crop) or filled by the local AI.
- The panorama is saved as a linear DNG next to the photos and is developed
  like any other raw file.
- Command line: `--panorama <files…>` with `--projektion`, `--raender-fuellen`,
  `--ohne-zuschnitt`, `--ohne-parallaxe`, `--voll`.

### Updates
- Fotowache looks for a newer release at start and offers it with one button;
  the update is checked against the release checksums and installed in place
  (app bundle, setup, AppImage or command-line install), then Fotowache
  restarts. `FOTOWACHE_KEINE_UPDATES=1` turns the check off; command line
  `--update`.

### Fixes
- The status bar no longer shows a stray separator for files without a camera
  name.
- Very large images (panoramas, medium format above about 60 megapixels or
  wider than 16384 pixels) no longer crash the export: they are developed in
  tiles that share the whole image's tone base and noise level, so the result
  matches a single-piece development.
- Two developments of the same photo could differ in thin rows by a few
  levels; the development and output stages now run strictly one after the
  other.

## [2.0.0] - 2026-10-20

First public release.

### Rendering
- New processing pipeline ("process 2") in a linear wide-gamut working space
  (ROMM RGB) following the DNG specification: dual-illuminant camera profiles with forward matrices,
  hue/saturation maps and look tables, the DNG standard base tone curve,
  Kelvin/tint white balance with Bradford adaptation, gamut mapping on output.
- Local tone mapping for highlights, shadows, whites, blacks and clarity on an
  edge-aware base layer, tuned against finished reference edits (average
  difference about 0.3 EV on photos that were not used for tuning).
- Automatic settings per photo, learned from real finished edits.
- XMP sidecars are read: exposure, tone, white balance, crop and other basic
  settings become the starting point. Vibrance above +15 from XMP sidecars is
  scaled down, so portraits edited with high vibrance keep natural skin tones.
- Sharpening and texture work in sensor pixels, so the preview, 100 % zoom and
  the full-size export look the same.

### Cameras and lenses
- Every camera the built-in RAW decoder supports — more than a thousand
  models, from compact cameras to medium format, drones and phones that save
  DNG — checked on samples from more than 25 models.
- DCP camera profiles and LCP lens profiles that other software installed on
  the same computer are used; they are never bundled.
- Camera profiles embedded in DNG files are used when no installed profile
  exists, and can be chosen explicitly.
- Lens corrections from the camera file, DNG correction opcodes, installed
  lens profiles or the bundled open lens database, including chromatic
  aberration. Without a profile no correction is guessed.
- Reduced-size raws that are already demosaiced in the camera are
  white-balanced correctly.

### Editing
- Basic panel: profile, white balance in Kelvin with presets and an
  eyedropper, exposure in stops, tone and presence sliders.
- Clipping warning, one undo step per slider drag, copy and paste of settings,
  keyboard shortcuts for all frequent actions.
- English and German user interface.

### Packages
- Self-contained packages for all three major desktop systems (installer,
  disk image, AppImage and portable archives), with install commands that
  verify SHA-256 checksums.
- Falls back to the system's software renderer on computers without a
  supported graphics card.
