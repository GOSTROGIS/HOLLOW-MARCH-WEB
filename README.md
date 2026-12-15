# The Hollow March

[Enter the March](https://gostrogis.github.io/HOLLOW-MARCH-WEB/) · [The forms](https://gostrogis.github.io/HOLLOW-MARCH-WEB/models/) · [The peoples](https://gostrogis.github.io/HOLLOW-MARCH-WEB/factions/) · [The Sill Yard](https://gostrogis.github.io/HOLLOW-MARCH-WEB/fight/) · [World map](https://gostrogis.github.io/HOLLOW-MARCH-WEB/overworld/world.html)

GitHub Pages serves the root of main. Keep changes scoped to the route you are publishing. The [source repository](https://github.com/GOSTROGIS/HOLLOW-MARCH) contains the game, the review build and the full-resolution artwork.

## Publish a character

Follow [the gallery guide](https://github.com/GOSTROGIS/HOLLOW-MARCH/blob/main/tools/gallery/forms/README.md) in the source checkout. Use a clean WEB checkout on the latest main. Confirm that the thumbnail, painting and four views belong to the same catalog key. The viewer checks the downloaded GLB against the pinned byte count and SHA-256.

- `models/` pairs the artwork with the animation viewer and links to the Yard.
- `model-catalog/` supplies the Yard’s model records. Keep both catalog copies in sync.
- `march-roster/` holds the March portraits and review records. Preserve their existing paths.
- `fight/` has web-specific imports and links. Keep these when updating clips, opponents and equipment.
- `factions/` holds the peoples page and its artwork.
- `overworld/` comes from [HOLLOW-MARCH-OVERWORLD](https://github.com/GOSTROGIS/HOLLOW-MARCH-OVERWORLD). The [regional networks](https://github.com/GOSTROGIS/HOLLOW-MARCH-UTILITIES) publish independently.

Before pushing, check the staged file list and the published site size. After deployment, open the painting, play an attack, follow the fighter into the Yard and verify the profile link returns to the same entry. Check the narrow layout too.
