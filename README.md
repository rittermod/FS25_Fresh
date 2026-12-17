[![Read User Guide](https://img.shields.io/badge/Read-User_Guide-blue?style=for-the-badge&logo=materialformkdocs&logoColor=white)](https://rittermod.github.io/FS25_Fresh/)
[![Download Latest Release](https://img.shields.io/badge/Download-Latest_Release-orange?style=for-the-badge&logo=github)](https://github.com/rittermod/FS25_Fresh/releases/latest/download/FS25_Fresh.zip)

# Fresh

Fresh adds shelf life to crops and products: stock ages from the moment it comes in, and spoils if you do not sell or use it in time.

Every new load of a product is a batch with its own age, and the oldest stock leaves first. How fast a product ages depends on what it is and where it is kept: fresh produce and milk spoil first, grain keeps far longer, and canned goods keep longest. The Fresh Menu (Right Shift+F) shows what is about to expire, where it is, and what you have lost.

## Features

- Ready-made shelf lives for base game and DLC crops and products
- Stock ages in vehicles, bales, pallets, big bags, silos, production points, animal buildings, and object storages
- Storage classes: storages are detected as Exposed, Sheltered, Indoor, or Cooled, and better storage slows aging
- Bales, pallets, big bags, and parked trailers under a building roof age as Sheltered; a covered load ages as Sheltered while its tarp is closed
- Wrapped bales start to age once fermentation is done
- Oldest stock leaves storage first, and a load keeps its age when you move it
- Freshness bars and expiry times in the info box for vehicles, bales, and storages
- A warning when stock is about to expire, with an adjustable threshold
- Fresh Menu: Overview, Product Details, Storage Details, Loss Statistics, Shelf Life, and Settings tabs
- Loss log and a daily notification of what expired
- Difficulty presets (Very Easy, Easy, Normal, Hard), or Custom to set each product's shelf life and how much storage can help it
- Override any storage's class in Settings, including Frozen and Disabled (no aging)
- Shelf lives for map and mod crops: set them in Settings, or in an optional config file that survives mod updates (modSettings/FS25_Fresh/customDefaults.xml)
- Multiplayer support: the server ages all stock, and the host or an admin changes the settings

## Credits

- Menu and storage class icons from [Lucide](https://lucide.dev) (ISC license)
- Translations: Italian by FirenzeIT, German by Roleplayboy, Ukrainian by sava4903-coder

## Notes

- Crops added by maps and mods do not expire until you give them a shelf life
- Loose piles on the ground do not age
- A silo extension keeps its own stock, separate from its silo

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for the full version history.

## Support

Found a bug or have a feature request? [Open an issue](https://github.com/rittermod/FS25_Fresh/issues)
