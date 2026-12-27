# Drawing a missing bird

Each [open issue](https://github.com/DanMattox/perch-bird-art/issues) names a bird that needs a
picture. This guide makes one by hand with an AI image app. Nothing here runs by itself.

The bird has to be right. People who know birds will see these pictures, so no picture is
better than a wrong one.

## 1. Collect reference images

- **Two or three photos of the exact species.** Use the scientific name in the issue to find it on
  [iNaturalist](https://www.inaturalist.org/). Choose Research Grade observations from North
  America that show an adult, in sharp focus, with the bill, legs and wings visible.
- **Photos you may reuse.** Look for CC0 or CC BY, and keep each photo's link and photographer
  for the credit.
- **One style example.** Use
  [the Black-billed Magpie](masters/emviary-ai-pica-hudsonia-v1.png) from this collection.

## 2. Write down the field marks

List what separates this bird from the ones it is confused with: bill shape and color, legs, eye,
wingtips, size and seasonal plumage. Check the list against a field guide and your photos.

Starting notes for some birds:

| Bird | Field marks |
|---|---|
| Tundra Swan (*Cygnus columbianus*) | North American (Whistling) form. All-black bill with at most one small yellow teardrop just in front of the eye, slightly concave bill profile, black legs and feet, plain white plumage. |
| Glaucous-winged Gull (*Larus glaucescens*) | Large, heavy gull. Wingtips the same gray as the back, with white spots, never black. Heavy yellow bill with a red spot near the tip, dark eye, pink legs. In winter the head and neck are smudged brown. |
| Short-billed Gull (*Larus brachyrhynchus*) | Small, slim gull with a rounded head and dark eye. Short, thin, dull-yellow bill without a bold ring or red spot. Medium-gray back, black wingtips with large white spots, greenish-yellow legs. In winter the head and neck are smudged brown. |
| Least Sandpiper (*Calidris minutilla*) | Tiny sandpiper with yellowish-green legs, never black. Thin black bill that droops slightly at the tip, brown-washed breast, white belly. In winter the upperparts are plain brownish gray. |

## 3. Generate the picture

Start a new chat in an image app that accepts reference images. Attach the photos first and the
magpie last. Replace everything in `[brackets]`, then paste:

```text
Create one natural-history illustration of a single adult [COMMON NAME] ([SCIENTIFIC NAME]), as it looks in North America in [MONTH].

The first attached images are photos of the correct species. Take the bill shape and color, leg color, eye, wing pattern, wingtips and proportions from them exactly, but don't copy any one photo's composition.

The last attached image is a different bird. Use it only for drawing style: ink contours, feather detail, and flat, readable color. Don't copy its species, markings or pose.

Field marks that must be right: [FIELD MARKS]

Side view, standing naturally, with the whole bird visible, including legs, feet and tail. Use clear dark outlines so pale plumage stands out against white. Landscape format, plain pure white background. No scenery, shadow, text, border or signature. It will be shown on a six-color e-paper screen.
```

For a bird normally seen swimming, change "standing naturally" to "swimming naturally" and
remove "legs, feet and".

In a test with one Tundra Swan each, Muse did best, ahead of Nano Banana 3 and OpenAI. That is
only one bird, so try another app if the result isn't right.

## 4. Check it against the photos

- [ ] **Bill:** shape, length and color, including small spots
- [ ] **Legs and feet:** color, length, and webbing if the bird has it
- [ ] **Wingtips and wing pattern**
- [ ] **Head, neck and body shape**
- [ ] **Plumage** for an adult at that time of year
- [ ] **Whole bird,** with nothing cut off and no extra toes or feathers

Mistakes seen so far:

- A Tundra Swan with a long, straight bill, which suggests a Trumpeter Swan
- A Tundra Swan with too much yellow on the bill, like the Eurasian form
- A Glaucous-winged Gull with black wingtips
- A Least Sandpiper with black legs

To fix one, reply in the same chat with the single most important correction, for example
"Make the legs yellowish green. Change nothing else." Then check the whole bird again.

## 5. Prepare the file

- Download the original file, not a screenshot.
- Remove the white background, but only the white *around* the bird. Background removers can
  eat into white plumage, so look at the result on a dark color.
- Trim the empty space, leaving a small margin.
- Save it as a PNG named `masters/drawn-[scientific-name].png`, such as
  `masters/drawn-cygnus-columbianus.png`. It must be 20 MB or less.

## 6. Add it to the catalog

Get the file's SHA-256:

```bash
shasum -a 256 masters/drawn-cygnus-columbianus.png
```

Add an entry to `artworks` in `catalog.json`:

```json
{
  "id": "drawn-cygnus-columbianus",
  "scientific_name": "Cygnus columbianus",
  "common_name": "Tundra Swan",
  "months": [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12],
  "asset": "masters/drawn-cygnus-columbianus.png",
  "asset_sha256": "SHA-256 of the file",
  "approved": true,
  "news_only": true,
  "generated": true,
  "kind": "cutout",
  "depicted_birds": 1,
  "source": "AI illustration (name of the app or model)",
  "source_url": "https://link-to-the-first-reference-photo.example",
  "reference_urls": ["https://link-to-each-reference-photo.example"],
  "license": "MIT",
  "credit": "AI illustration drawn from reference photos by NAME (LICENSE, LINK)",
  "review_status": "Compared with reference photos by WHO"
}
```

Use the names exactly as the issue gives them. The [README](README.md#adding-a-picture) explains
the other rules. Check the image app's terms before choosing a license.

Commit the picture and `catalog.json` together, with `Closes #` and the issue number in the
message. Frames that copy this collection pick it up on their next check.
