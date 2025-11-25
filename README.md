# Fish Farm Updated

Server-side upgrade of Afro1967's classic Fish Farm for Don't Starve Together. The pond now follows modern beebox logic, includes minimap/inventory art, and exposes difficulty knobs so you can balance it for casual bases or crunchy megacolonies.

## Highlights

- **Self-feeding pond:** Bees nurture freshwater fish so the farm slowly refills without bait or micromanagement.
- **Recipe presets:** Easy, Normal, and Hard blueprints tweak the amount of lumber, fish, bees, and rope you need to invest.
- **Upgradeable growth:** Tweak growth speed and the flower search radius directly from the mod configuration screen.
- **Cleaned-up codebase:** Prefab logic mirrors current DST APIs (AddRecipe2, childspawner hooks, minimap atlas registration) so it plays nicely with modern servers.

## Configuration

All options live in the standard DST mod config UI:

- `Recipe Difficulty` – swaps between the three crafting costs shown above.
- `Growth Speed` – multiplies the honey/fish growth timer so you can slow the farm down or speed it up by 50%.
- `Flower Distance` – changes how far the farm searches for flowers to decide whether it should keep growing.

## Changelog

**Version 1.1.0 — Tunable Ponds**

- Added configurable settings for growth speed and flower distance.
- General code clean-up to stay aligned with current DST prefabs.

**Version 1.0.3 — Seasonal Stability**

- Fixed a crash when leaving the farm off-screen and returning during a different season.

**Version 1.0.2 — Recipe Realignment**

- Corrected the Easy/Hard recipe swap so the difficulty menu matches the crafting cost.

**Version 1.0.1 — Freshwater Fidelity**

- Updated the recipe and harvest output to require/produce proper freshwater fish.

**Version 1.0 — Modernization Pass**

- Rebuilt most of the mod to use the latest beebox and fish prefab code paths.

## Credits

- Original concept by **Afro1967**.
- Update/maintenance by **Im So HM02** and contributors.
