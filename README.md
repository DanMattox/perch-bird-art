# Perch bird art

Bird and mammal pictures for [Emviary](https://github.com/lstepnio/Emviary)-style
e-paper frames. A frame's server reads `catalog.json` and copies the pictures it names.

## Missing birds

An open issue titled with a bird's name means a frame needed that bird and had no
picture of it. The issue links to the bird's eBird page.

## Adding a picture

1. Check the picture against the species' field marks: bill, legs, wing pattern,
   and the North American form where it differs. A wrong bird is worse than none.
2. Save it under `masters/` as a PNG, WebP or JPEG, 20 MB or less, ideally a cutout
   on a transparent background.
3. Add an entry to `artworks` in `catalog.json`:

```json
{
  "id": "news-cygnus-buccinator",
  "scientific_name": "Cygnus buccinator",
  "common_name": "Trumpeter Swan",
  "months": [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12],
  "asset": "masters/news-cygnus-buccinator.webp",
  "asset_sha256": "SHA-256 of the file",
  "approved": true,
  "news_only": true,
  "kind": "cutout",
  "depicted_birds": 1,
  "source": "Artist or tool",
  "source_url": "https://where-it-came-from.example",
  "license": "CC-BY-SA-4.0",
  "credit": "Who to credit",
  "review_status": "Who checked it, and how"
}
```

- Use eBird's current names.
- `id` is lowercase letters, digits and hyphens, and must be unique.
- `news_only: true` shows the bird only when it is reported nearby, not in daily rotation.
- `license` is one of `MIT`, `Public-Domain`, `CC-BY-SA-4.0` or `CC-BY-NC-SA-4.0`.
- An entry that fails a check is skipped; the others still work.

## Credits and licenses

There is no single license for this collection. Each entry in `catalog.json` gives its
own source, credit and license, and the notices are in `licenses/`,
`FUGLERAMME-ATTRIBUTION.md` and `COLORADO-ATTRIBUTION.md`. Entries marked
[CC-BY-NC-SA-4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) may not be used
commercially. Entries marked
[CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/) must be shared under
the same license. Many pictures are AI-generated, as their entries say.

Picture files are unmodified copies from the listed sources and from Emviary's library.
