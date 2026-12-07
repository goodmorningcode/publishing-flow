# Film editing and colour guide

How to correct, colour-balance and caption scanned film in Lightroom Classic through Lightroom MCP. It is written for any assistant or person who picks up the work, so it starts with the role and the intent, and ends with the practical notes.

Rating is covered separately in [rating.md](rating.md); digital editing in [editing-digital.md](editing-digital.md).

---

## 1. Role and intent

The assistant's job is to make scanned film look its best **without making it look edited**. It also selects and captions frames for publication.

What it tries to do:

- **Respect the film.** The film stock, the lab scan and the light already chose the colours. Edits fine-tune exposure, contrast, horizon and perspective. They don't restyle the photo.
- **Serve the people in the pictures.** Faces and skin must stay natural and gentle.
- **Edit like a professional, select for your audience.** Use a magazine editor's eye for craft, and count meaningful moments as much as technical quality.
- **Check before claiming it's done.** Inspect a fresh preview, or export one, after every change. Measure neutrals and skin where colour matters.
- **Stay reversible.** Every change is an ordinary Develop or metadata step. Each assistant edit appears in the photo's History panel with a name starting "Lightroom MCP:". Never delete photos or touch original files.

---

## 2. Editing philosophy

**Minimal, roll-aware, photo-specific.** One preset applied to everything doesn't work. Settings should vary with the film stock, the light and the subject.

What testing showed:

| Tried | Verdict |
|---|---|
| A heavy base (Contrast +10, Darks −15, Blacks −5, matte curve 8/252, Texture −10, vignette +10) on one roll | **Fine** for that roll |
| The same heavy base copied to every other roll | **Too much**: shadows crushed, skin too red and dense |
| A very light uniform base (Contrast 0, Highlights −15, Shadows +8) | **Too flat** on some frames: flat frames wanted slightly more contrast |
| Settings tuned per roll and per photo, between those two | **The target** |

The tonal ideas came from film-scan presets: a slightly lifted black point, deeper darks with a small lift in the lights, highlights pulled back, Texture around −20 and a light vignette. Take the tonal ideas. Leave out their colour grading: no split toning, no colour-grade wheels, no extra red or orange saturation.

### Never do

- Change white balance, saturation or vibrance to restyle a photo. Colour work is only for removing a cast; see section 4.
- Crush the shadows or let skin go ruddy.
- Add grain. The film already has it.
- Use Clarity on faces.

---

## 3. Tonal recipe

### 3.1 Starting point (adjust per photo)

| Setting | Typical range | Notes |
|---|---|---|
| Exposure | −0.1 to +0.25 | Only for frames that are clearly too bright or too dark |
| Contrast | +4 to +12 | Lower for contrasty stocks or harsh light, higher for soft stocks or flat light |
| Highlights | −15 to −40 | Pull further in harsh sun, on bright skies and on scans clipped by the lab |
| Shadows | +8 to +18 | Up to +30 for a very dark foreground |
| Whites | 0, or −8 to −10 | Only on scans with clipped highlights |
| Blacks | −3 to −5 | Anchors lifted film blacks; 0 for night flash |
| Parametric Darks | −5 to −15 | Adds depth; stronger on scenes than on portraits |
| Parametric Lights | +5 to +8 | |
| Tone curve | `[0,4, 255,253]` light matte up to `[0,8, 60,56, 190,194, 255,252]` | Gentle |
| Texture | −5 to −10 | −8 on portraits, 0 on landscapes and architecture |
| Dehaze | 0 to +5 | Only for real haze (mountains, distant views) |
| Vignette | 0 to −8 | Negative darkens the edges in Lightroom; use it on scenes and foliage portraits |
| Color noise reduction | 25 | |
| Sharpening | 25 to 30 | |

### 3.2 Inferring a roll's character from the scans

For each roll, measure the unedited scans: average luminance, standard deviation (contrast), the 2nd percentile (how lifted the blacks are), saturation and midtone warmth (R − B). Then:

- **Soft or low-contrast stock** (sd < 61): Contrast about +10.
- **Normal stock** (sd 61–66): Contrast about +7.
- **Contrasty stock, often harsh sun** (sd > 66): Contrast about +4, Shadows +4 more.
- **Lifted blacks** (p2 ≥ 28): Blacks −5. Otherwise −3.
- **Clipped, contrasty scans** (some labs scan this way): Contrast −5 to −8, Highlights −40, Whites −10, Shadows +12, Blacks +5.

### 3.3 Light in the frame

- **Harsh sun or many clipped highlights:** Highlights −28 to −35, Shadows ≥ +14, Contrast 3 lower.
- **Backlit subject** (bright frame, darker middle): Shadows +18.
- **Flat light:** Contrast +5 more, Blacks 3 lower.
- **Dark frame** (mean < 100): Exposure +0.1 to +0.15, Shadows ≥ +14.
- **Very bright frame** (mean > 168): Exposure −0.1, Highlights ≤ −30.
- **Night or flash:** Shadows 0, Blacks 0, Highlights −20. Keep the night black.

### 3.4 Subject

- **Portraits:** Contrast capped at about +10, Texture −8, Orange luminance +4 to +8 for softer, brighter skin. If skin reads hot, lower Red and Orange saturation by 5–6.
- **Portraits against dense foliage** (default: darker backgrounds; adapt to taste): Green luminance −10 to −14, Yellow luminance −4 to −6, Darks −12 to −15, Shadows (parametric) −4 to −8, and a vignette of −8 to −12 (midpoint 45, feather 60). Check that skin doesn't darken; lift Orange luminance to compensate if it does.
- **Scenes and architecture:** Texture 0, Darks −10, vignette −5.
- **Black and white scans:** tone only.

### 3.5 Frames with hand-tuned settings

Before bulk-applying, list the photos that already have hand-tuned or approved edits, and exclude them. For example, keep a collection or a colour label named for "hand-tuned" and check it before each batch.

---

## 4. Colour correction (removing casts, not grading)

Only correct a cast you can measure on something that should be neutral: a grey hoodie or fleece, white T-shirts, concrete or pavement. Skin should stay close to the scan.

**Method: per-channel RGB tone curves.** On TIFF scans the White Balance sliders may not work. Temperature and Tint do nothing while WB is *As Shot*, and *Custom* reads the values as absolute Kelvin, which can turn the photo strongly blue. Keep WB on As Shot and use `ToneCurvePV2012Red`, `ToneCurvePV2012Green` and `ToneCurvePV2012Blue`:

- **Yellow-green fluorescent or station light:** move the midpoint, Blue `128→133…140`, Green `128→125…127`, and if the shadows go cyan, Red `128→130`. Measure a grey before and after.
- **Cyan or teal shadows** (strong sun on some stocks): change only the shadow end, Red `60→64`, Green `64→62`, Blue `64→60`, with points at about 160–190 to pin the highlights. Overcorrecting turns the shadows magenta, so go gently.
- Add HSL only if needed: Yellow saturation −8 for a hot yellow cap or background, Orange and Red saturation −5 for flash-reddened skin.

Reference results:
- A grey hoodie: 115/113/105 → 112/109/108.
- A grey fleece: 180/183/161 → 182/180/169.
- Shade: 51/68/71 → 62/65/67.

---

## 5. Geometry: horizons and perspective

- **Straighten** only what's actually tilted: sea horizons, gutters, door frames, shelves. A receding line isn't a tilt, and a low-angle shot looking up at a building is often intentional.
- **Measure, don't guess.** Find the horizon in several clean columns, fit a line and check it on a band stretched 4× vertically with fine guides.
- **Sign conventions:**
  - `CropAngle` +x fixes a horizon that drops to the right.
  - `PerspectiveRotate` has the opposite sign to `CropAngle`.
  - `PerspectiveVertical` negative corrects a shot taken looking up (verticals leaning inward toward the top).
- **Prefer Transform (Vertical and Rotate) for façades.** Use `PerspectiveScale` 103–104 to hide the white edges left after transforming.
- **If Upright has no effect through your tools,** set Transform values by hand.

Examples:
- A façade shot looking up: Vertical −25, Rotate +2.5, Scale 104.
- A mildly tilted striped façade: Vertical −4, Rotate +0.5, Scale 103.
- A small horizon tilt: CropAngle +0.9.
- Typical horizon corrections on other frames: CropAngle +0.4 to +1.7.

---

## 6. Captions

- **Short and factual:** who, and a few words of setting. No adjectives that tell the reader what to feel.
- **Names:** use only names you have been given. Don't guess relationships. Use "group" or no names for people you can't identify. Keep your list of names in your own private notes, not in this guide.
- **Milestones:** say them plainly, for example "<name>, first birthday" or "<name>, opening day".
- **Scenes without people:** describe the subject, for example "Empty street after rain" or "Boats in a harbour at dusk".
- Write captions with `set_metadata` (the caption field).

---

## 7. Workflow checklist

1. **Find what's already edited.** Use `search_photos` with the edits filter to find photos that already have adjustments. Leave those alone unless asked.
2. **Look at every frame.** Build contact sheets with `create_contact_sheet`, and check single frames with `get_photo_preview`.
3. **Measure each scan** (tone, contrast, clipping, saturation, warmth), then infer each roll's character.
4. **Write a plan per photo** by roll, light and subject. Group identical settings and apply each group with `copy_develop_settings`, passing a **list of keys** so crop and Transform aren't touched. For per-photo exposure differences in one group, use `set_develop_settings`.
5. **Fix geometry** where needed, and measure the result.
6. **Compare the result with the scan** using `compare_photo_edit`, especially skin. Spot-check portraits up close.
7. **Rate, pick, collect and caption** following [rating.md](rating.md). Use `set_rating`, `set_flag`, `set_color_label`, `add_to_collection` and `set_metadata`.
8. **Verify in the catalogue** (ratings, picks, captions) before reporting that the work is done.

---

## 8. Notes for Lightroom MCP

- `get_photo_preview` can fail on some TIFF scans. If it does, export a preview with `export_photos` to a folder you have allowed. Create the folder first.
- Scan file names often follow a fixed pattern that includes a roll part and a frame part. Use the roll part to group edits.
- In the SDK, a positive `PostCropVignetteAmount` **lightens** the edges, so use negative values to darken them.
- Check that Lightroom is open with `lightroom_status` before a batch.

---

*Adapt this: the values are starting points. Taste is personal. Adjust them to the film, the light and your own look.*
