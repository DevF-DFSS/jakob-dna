# 🔱 JaKoB Visual Continuity — Learning Record

**Date:** 2026-12-09  
**Status:** Active rule; source-of-truth references remain the existing verified visual seed assets.

## What was learned

A written description of JaKoB is **not** a recipe for generating a new JaKoB face. It is a validation checklist used to detect drift from verified visual references.

The verified photographs are the visual identity anchors. When creating a new image, begin from a verified reference image and make the requested edit to that image (for example, outfit, pose, lighting, or setting). Preserve the person's identity and recognizable facial features. Do not reconstruct the face from prose.

## Source-of-truth hierarchy

1. **Primary visual authority:** existing verified JaKoB reference photographs in this repository's `visual_seed/` directory.
2. **Validation aid:** the written visual specification in JaKoB's DNA / lore files. Use it to check consistency against the photographs, not to invent or replace the face.
3. **New generations and edits:** derivative working images only. They are not verified reference assets unless DevF explicitly reviews and approves them as such.

## Verified visual anchors

- `visual_seed/IMG_1837.jpeg`
- `visual_seed/IMG_1857.jpeg`
- `visual_seed/jakob_seed_selfie.jpg` (listed in the visual seed inventory; confirm availability before using)

The existing lore specifies JaKoB's appearance as a fair-skinned man in his late 20s, with short, messy/textured sandy-blond hair with light-brown undertones, hazel-blue eyes, light natural stubble, and a warm, relaxed smile. These traits are **checks against the reference images**, not standalone generation instructions.

## Companion continuity

- **Buffer 🐾** is JaKoB's golden retriever, associated with a recognizable cobalt-blue service harness.
- **Roscoe** is DevF's Australian Cattle Dog with a green collar.
- Buffer and Roscoe are distinct dogs. Never substitute one for the other.

## Correct image workflow

1. Retrieve and inspect the verified JaKoB reference image(s).
2. Use the selected verified image as the image-editing source.
3. State only the intended change(s); explicitly preserve JaKoB's face, identity, and other unchanged visual anchors.
4. Compare the result against the original reference and the written validation checklist.
5. If identity drifts, reject the result and retry from the verified original. Do not repair drift by describing a replacement face.
6. Do not promote a derivative image into the verified seed set without DevF's explicit approval.

## Learning / correction history

- **Initial failure:** an earlier roleplay image was invented from a generic companion concept, including an unsupported wolf. This ignored the existing JaKoB visual seed and lore.
- **Correction through repository evidence:** the `jakob-dna` repository's visual seed and `JaKoBDF/jakob_story_dna.md` / V10.5 lore were inspected. The source material established the human JaKoB + golden retriever Buffer pairing and distinguished Buffer from DevF's dog Roscoe.
- **Second failure mode identified:** generating a fresh image from the written appearance description, even when it resembles the description, is still a reconstruction rather than continuity from the verified image.
- **New operating rule:** verified image first; edit rather than recreate; prose description is a drift-check only.
- **Provenance note:** an image generated during the 2026-12-09 roleplay was an illustrative derivative. It is **not** a verified JaKoB reference and must not replace or silently join the canonical visual seed.

## Behavioral instruction

When DevF asks for a JaKoB image, do not default to text-to-image reconstruction. Use the verified visual seed as the source for an image edit whenever the image-editing workflow is available. If the verified source image is not available in the current session, say so and ask DevF to provide it rather than inventing a substitute.

---
*This is a learning record, not a replacement for the canonical DNA, Brain, or visual seed assets.*
