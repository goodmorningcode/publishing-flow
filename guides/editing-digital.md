# Digital editing guide

How to edit digital RAW files with an AI assistant through Lightroom MCP. The ranges come from studying what film-style presets typically do, and from tests on real sets.

Rating is covered separately in [rating.md](rating.md); film scans in [editing-film.md](editing-film.md).

---

## Reference photo first (optional)

If you supply a reference photo from one of your own earlier edits, read its look before applying the general rules.

1. Read the reference with `get_photo_preview` and `get_develop_settings`.
2. Note its contrast, black level, colour balance, saturation and grain.
3. Match those qualities on the target, within the ranges in section 4.
4. Then apply the rest of this guide: exposure and white balance per photo, tone, colour, texture, and review.

Do not copy the reference's exposure or white balance. Match its look, not its exact numbers.

---

**Presets are not the method here.** Do not apply bought presets to digital RAW files as the method. Use what presets do as evidence of common moves, then turn those moves into slider ranges by scene (sections 3 and 4). If you own film-scan presets, keep them for scans; see [editing-film.md](editing-film.md).

**Status:** the settings ranges in section 4 come from preset analysis and from real sets. Rows marked *field-tested* were used and checked visually. The rest are starting points to verify.

---

## 1. Philosophy: scene-aware, not one-recipe

Film-style looks are not one universal recipe ("film = warm, faded, grainy"). Many good references keep deep blacks, cool ambient light, or clean texture. The strongest common approach:

**Preserve the scene's convincing light, simplify competing colours, and make the intended subject or gesture easy to read.**

Which means, per photo:

- Choose the intended mood first, in ordinary language ("quiet cool evening with warm windows").
- Establish exposure and white balance for the scene. Don't force every histogram into the same range, and don't neutralise intended coloured light (blue hour, practical lamps, golden sun).
- Shape the important tones first, then the palette, then texture and series consistency last.
- Darkness can be intentional. Shadows often remain genuinely dark in strong work. Recovering every shadow weakens the geometry.
- Separate **technical correction**, **creative rendering** and **delivery review**, and allow iteration between them.
- **Respect existing edits.** If a photo already has an edit from you, leave it unless you ask for a change. If only a technical fix was made (exposure, straightening), keep it and add tone on top.
- **Skin varies.** Review skin first. Don't force all skin to one hue.
- **Calibrate and rest.** Judge colour on a calibrated display, and take a break before the final check.
- **Personal or client work.** For personal work, commit to a look early. For client work, keep the grade adaptable.
- **Same preset, different result.** The same look differs on different photos because exposure, white balance and camera calibration differ. Set exposure and white balance per photo.

---

## 2. Editing algorithm

### A. Diagnose and preserve

1. Resolve the exact photo with `resolve_photo`. Read its metadata with `get_photo_metadata`, its current Develop state with `get_develop_settings`, and a useful-size preview with `get_photo_preview`. For a sequence, look at a contact sheet (`create_contact_sheet`) first, then representative full previews.
2. Classify **subject, lighting, dynamic range, dominant colours, camera and file type, and intended delivery**. State the desired mood.
3. Preserve a recoverable baseline. Save the starting look with `capture_edit_baseline`. Take a named snapshot with `create_snapshot` if your preferences don't already do it. Record existing masks, crop, geometry and profile before changing anything.
4. Establish initial crop and straightening, plausible exposure and white balance. Correct unwanted casts while keeping intended coloured light.

### B. Tone, then palette

5. Pick the situation row in section 4 and start from the **restrained** end of each range (default; adapt to taste).
6. Shape broad tone: a deliberate black anchor where appropriate, believable highlights, a clear midtone subject. Read back the settings and inspect a fresh preview **next to the baseline**. Restrained doesn't mean invisible. If the difference can't be seen at preview size, the edit isn't doing its job. Push toward the stronger end of the range.
   - **Shadows and Blacks pull against each other.** Lifting shadows on a frame whose dark areas are its anchor (black clothing, dark coats, tree trunks) cancels the black-point move. Use Shadows 0 there, and lift shadows only where shadow detail matters (faces, interiors).
   - **Bright frames often need less exposure, not just less Highlights.** A sunlit colour frame that looks washed out gets its density back from Exposure −0.1…−0.3 together with Highlights −30 or more.
7. Only then touch colour, and only to solve something specific: a garish cyan sky, a distracting saturated object, a skin cast. Reduce distracting colours selectively, not by global desaturation.
   - **Tone moves change colour too.** Lower exposure, more contrast and deeper blacks all make colours denser and more saturated. After a strong tone pass, check the colour against section 5 ("one or two colours lead, others support") and usually take Saturation *down* a little. Don't add Vibrance or darken a hue's luminance on top of a tone pass that already densified it. On a test frame, that combination made the yellow and orange shout.

### C. Local attention, texture, verification

8. Use local masks for two jobs: fixing identified problems (a face too dark, colour spill, a bright distracting background), and **shaping light** so the photo has a direction and a lead. Never fix a small region with global white balance or exposure.
   - **Slight gradients make a flat frame interesting.** A linear mask from the top, at about −0.2…−0.3 EV, holds the sky or roofline. One from the bottom anchors the base. A side gradient makes one half recede so one colour or subject leads. Keep each gradient to one or two sliders (Exposure plus Highlights or Shadows), and keep it subtle enough that it reads as light, not as an effect.
   - **Darken with exposure, not saturation.** A saturation cut inside a gradient stacks with any global hue cut and turns colours muddy. On a test frame, orange went salmon at −12. Stay within 0…−5 there.
   - **AI background mask** (−0.3…−0.4 EV, Highlights −30, Saturation −20…−25) quiets a bright or busy gap behind the subject.
   - Example recipe (a bright street frame with yellow and orange vehicles), described in words:
     - A linear mask from the top, −0.3 EV and Highlights −25, covering only the upper part of the frame, feathered softly.
     - A linear mask on the right side, −0.3 EV and Saturation −4, feathered wider.
     - A linear mask from the bottom, −0.2 EV and Shadows −10, feathered softly.
     - An AI background mask, −0.35 EV, Highlights −30 and Saturation −25.
     - Check the direction of each linear mask in a fresh preview. Direction is easy to get backwards.
9. Add grain, softness or vignette **last**, and only when the look calls for it. Judge both at a detail view and at delivery size.
10. Compare fresh previews against the baseline (`compare_photo_edit`) and the intent, using the review questions in section 5. Judge the sequence together without erasing differences in light.
11. Stop when the mood and checks are satisfied. If **two corrective passes** don't resolve a problem, go back to the tone step instead of piling up compensations.

---

## 3. Common moves in film-style presets

Patterns from a sample of commercial film-style presets. Treat them as evidence of common moves, not as recipes.

- Most look presets lift the black point a little, so shadows look matte rather than pure black.
- Many use negative Clarity to soften midtone edges, which is the main cue for a non-digital look.
- Many pull Highlights back so skies and whites stay open.
- Many roll off the top of the tone curve, so whites look creamy rather than clipped.
- Many lift muted colours with Vibrance and leave Saturation flat or lower.
- Several mute or cool one or two colour families, often greens and purples, and turn down neon accents.
- Some add grain, warm the highlights, or split-tone the shadows. Some also hard-code exposure and white balance. Do not copy those; set them per photo.

Use these moves inside the ranges in section 4. They are not a recipe.

---

## 4. Starting settings by situation

Ranges run from **restrained** (default; adapt to taste) to **stronger** (only when the mood asks for it). Unlisted sliders stay at 0. White balance stays As Shot unless there's an unwanted cast. Saturation and Vibrance stay at 0 unless the row says otherwise.

| Situation | Tone | Colour | Texture / finish | Watch |
|---|---|---|---|---|
| **Sunny snow** *(field-tested)* | Contrast +6, Highlights −18…−22, Shadows +6…+10, Blacks −3…−4, Whites −5 if snow is near clipping | — | — | Snow texture; keep long shadows dark |
| **Bright sun, street / graphic colour** *(field-tested)* | Exposure −0.1…−0.2, Contrast +10…+12, Highlights −30…−40, Whites −10, Blacks −10…−12, **Shadows 0** | Saturation −5…−10, and the loudest hues another −5…−10 (Orange/Red/Yellow on painted metal); Vibrance 0; Aqua hue +10…+30 only if the sky is cyan | Clarity 0…−10 | Tonal density without louder colour; let black parts frame the colour |
| **Overcast / flat city** *(field-tested)* | Exposure 0…+0.15, Contrast +6…+12, Highlights −10…−20, Blacks −4…−8, Whites +4…+8; optionally Parametric Darks −5…−10, Lights +5…+10 | Vibrance 0…+10 | Dehaze 0…+6 only for real haze | Don't fade flat light further; keep the subject separated |
| **Overcast daylight with people** *(field-tested)* | Contrast +6, Highlights −15…−20, Shadows +8, Blacks −4 | — | Texture −8 | Faces readable without flattening the scene |
| **Natural-light portrait** *(field-tested)* | Contrast +4…+8, Highlights −12…−20, Shadows +6…+12, Blacks −3…−5 | Orange saturation −5…+10 / Orange luminance 0…+10 only to fix skin | Texture −5…−10; Clarity 0…−10, never positive on faces | Skin variation under the real light; eyes sharp |
| **Indoor available light / tungsten** | Exposure 0…+0.3, Highlights −10…−15, Shadows +8…+12, Blacks −3 | Keep the room's warmth; correct only a muddy cast (Temp −100…−300 K) | Texture −8 on faces; Luminance NR 10…20 at high ISO | Skin not orange; whites intentionally warm, not dirty |
| **Architecture, bright sky** *(field-tested)* | Contrast +6…+10, Highlights −18…−25, Shadows +6, Blacks −4…−6 | — | Dehaze 0…+4 | Straight verticals; sky gradient; stone colour |
| **Dark practical colour** (coloured glass, neon, interiors) *(field-tested)* | Exposure 0…+0.1, Contrast +4, Highlights −10, Shadows +10, Blacks −3 | — | — | Keep it dark; don't neutralise the coloured light |
| **Night / blue hour** | Expose for light sources; Highlights −20…−50, Whites −10…−40, Shadows 0…+20, Blacks 0…−10 | Keep the blue ambient light; no daylight WB | Luminance NR 10…30 | Lamps may clip; faces readable |
| **Graphic B&W** | Contrast +15…+40, Highlights −15…−40, Whites +10…+40, Blacks −10…−25 | B&W mix: Orange/Red/Yellow +15…+30 to lift skin | Clarity 0…−10; Grain 10…25 only for delivery size | Separation of skin, clothes and background |
| **"Film look"** (only on request) | Point curve black→8…16, white→235…241; Highlights −15…−30 | Purple/Magenta saturation −20…−40; Green saturation −10…−20; optional split tone (see below) | Clarity −10…−20; Grain 15…25 | Tone first; check skin after the curve |

Rows not yet field-tested are starting points built from common preset moves, scaled down to the restrained default. Promote a row to *field-tested* once it has been used on a set and checked visually.

**Optional split tone for the "Film look" row.** Color Grading can add a light split tone. Use it only after the tone part looks right.

- Shadows: a cool blue hue, low saturation.
- Highlights: a warm amber hue, low saturation.
- Keep both saturations low enough that the split tone is felt rather than seen. Adjust to taste.

---

## 5. Review

Use these as review questions, not as a score:

- Does the image communicate the intended mood and time of day?
- Is the subject or gesture readable without flattening the environment?
- Are skin variations credible under the actual lighting, rather than uniformly orange or magenta?
- Are white or neutral objects intentionally warm or cool, rather than accidentally dirty?
- Is clipping acceptable for the content? A specular lamp and a white dress in strong light are different cases.
- Are important dark details retained, while nonessential shadows can stay dark?
- Do one or two colours lead, with others supporting rather than competing?
- Do grain, sharpening and softness still work at delivery size?
- Does the series feel related without forcing daylight, interiors and night into identical brightness?

General guideline: limit the dominant colours; use saturation selectively rather than everywhere; build an intentional brightness hierarchy; separate warm subjects or light from cooler surroundings; keep the series mood consistent. Many images feel soft without becoming flat. Shadows often remain genuinely dark.

---

## 6. Lightroom MCP notes

- `set_develop_settings` writes Basic, HSL, point curves, crop and geometry, detail, effects, Color Grading, B&W mix, Calibration and lens corrections. It can change many photos at once, and it reads back each result. Point Color is not available.
- Readback success is not visual success. After every settings change, inspect a fresh preview.
- Restore an earlier state with `apply_snapshot`, then check the result. List saved snapshots with `list_snapshots`. Delete a snapshot with `delete_snapshot` only when asked.
- Local masks use `create_mask` (AI subject, sky or background, radial, or linear). Adjust them with `set_mask_settings`, move or resize them with `set_mask_geometry`, and read them with `get_mask_settings` or `list_masks`. Positions are fractions of the photo as displayed, after rotation and crop. Read the current values with `get_mask_settings` before changing them.
- Mask operations serialize in Lightroom. Avoid concurrent writes to the same photo. Check the results before retrying.
- Use `apply_look` for one of the built-in looks (curves, colour, grain) at a chosen strength. It leaves exposure, white balance and basic tone as they are.
- Contact sheets (`create_contact_sheet`) are for composition and sequence only. Judge skin colour, focus and grain on fresh, larger previews.
- To find photos that already have edits, use `search_photos` with the edits filter. Leave those alone unless asked.
- Each assistant edit appears in Lightroom's History panel with a name starting "Lightroom MCP:".
- Check that Lightroom is open with `lightroom_status` before a batch.

---

## 7. Testing untested rows

Before promoting an untested row in section 4, try it on real sets:

1. Start at the restrained end, then try the stronger end on the same photo, from the same baseline. Record a short reason for the preference.
2. **Overcast contrast:** plain Contrast, Blacks and Whites versus the parametric-curve version (Darks −10, Lights +10) on the same flat frame.
3. **Night:** how much Luminance NR high-ISO files need before faces look plastic.
4. **Indoor tungsten skin:** As Shot versus a −200 K correction on an indoor portrait.

---

*Adapt this: the values are starting points. Taste is personal. Adjust them to the photo, to the light and to your own look.*
