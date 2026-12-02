# NxS ox_inventory Redesign

A full visual and quality-of-life upgrade for [ox_inventory](https://github.com/overextended/ox_inventory) (v2.48.1) by **NxS Scripts / NOCKDxSCRIPTS**.
Drop it in, restart the resource, and your players get a cleaner, faster inventory that they can customize themselves, with no changes to how items, weights or the server side work.

![Inventory with the ground panel open](screenshots/01-inventory-ground-panel.png)

## Download

**[Download ox_inventory-redesign.zip (v1.0.0)](https://github.com/iNOCKD/ox_inventory-redesign/releases/download/v1.0.0/ox_inventory-redesign.zip)**
Or grab the same files straight from this repository.

The zip contains a ready-to-run `ox_inventory` folder (ox_inventory 2.48.1 with the redesigned UI already in place).

## Features

- **Works on Qbox, QB-Core and ESX**, the same as regular ox_inventory, and fits any screen resolution.
- **Per-player theme, right in game.** Each player picks their own accent color, panel color, slot opacity, UI size and cursor trail (style, length and intensity). It saves automatically and is still there next time they open their inventory.
- **Durability rings** on every item show its condition at a glance.
- **Category colors.** Every item gets a colored line by type (weapons, ammo, food, drinks, medical and more). Server owners can add their own categories by editing one file, with no rebuild.
- **Docked tooltip.** Hovering an item shows a neat tooltip that does not cover your slots. Weapons show their full info, including ammo and attachments.
- **Instant search and sort.** Search dims everything that doesn't match, and one click sorts by name, weight or category.
- **Color-coded weight bar.** It changes color as you fill up, so you know you're close to the limit before you get stuck.
- **Drop zone under your inventory** for dropping items on the ground.
- **Ground panel that opens by itself** when there are items on the ground, and closes by itself once it's empty.
- **Shop prices** shown right on each item.
- **Built-in controls guide** with one click, so new players learn every shortcut.

## Screenshots

### Theme settings
Players change their colors, glow and cursor trail in game.

![Theme settings](screenshots/02-theme-settings.png)

### A few theme colors

| Cyan | Violet |
| --- | --- |
| ![Cyan theme](screenshots/03-theme-cyan.png) | ![Violet theme](screenshots/03-theme-violet.png) |
| **Emerald** | **Gold** |
| ![Emerald theme](screenshots/03-theme-emerald.png) | ![Gold theme](screenshots/03-theme-gold.png) |

### Weapon tooltip
Docked beside the inventory, with durability, ammo, serial number and attachments.

![Weapon tooltip](screenshots/04-weapon-tooltip.png)

### Search and sort

| Search | Sort menu |
| --- | --- |
| ![Search](screenshots/05-search.png) | ![Sort menu](screenshots/05-sort-menu.png) |

### Weight bar near full
The weight turns red as you get close to your limit.

![Weight near full](screenshots/06-weight-near-full.png)

### Shop with prices

![Shop](screenshots/07-shop-prices.png)

### Controls guide

![Controls guide](screenshots/08-controls-guide.png)

### Durability rings and category colors

![Durability rings and category colors](screenshots/09-durability-and-categories.png)

## Installation

1. Stop `ox_inventory` (or stop your server).
2. **Easy way:** download the zip, unzip it, and replace your current `ox_inventory` folder with the `ox_inventory` folder from the zip. Keep a backup of your old one first, and copy over any changes you made to `data/` (items, shops, stashes, etc.).
3. **Or, keep your own ox_inventory:** copy just these into your existing resource:
   - `web/build/` (the whole folder)
   - `web/images/` (item images, if you want the same icons)
   - `fxmanifest.lua` from this repo, **or** add the line `'web/build/categories.json',` to the `files { ... }` list of your own fxmanifest (see the note below).
4. Start `ox_inventory` again (or restart your server).

**Note about `categories.json`:** the stock ox_inventory `fxmanifest.lua` does **not** list `web/build/categories.json`. The `fxmanifest.lua` in this repo already has the line added. If you keep your own fxmanifest, add it after the `.css` line:

```lua
files {
    'client.lua',
    'server.lua',
    'locales/*.json',
    'web/build/index.html',
    'web/build/assets/*.js',
    'web/build/assets/*.css',
    'web/build/categories.json', -- add this line
    'web/images/*.png',
    -- ...
}
```

Without that line the UI still works, but it uses its built-in category list and your edits to `categories.json` will not be picked up.

## Adding your own categories

Open `web/build/categories.json`. It controls the colored line under each item (looks only, it never changes items or weights).

**Add an item to a category:** put the item's name (the name from `data/items.lua`, not the label) in the category's `items` list:

```json
"food": {
  "label": "Food",
  "color": "#84cc16",
  "items": ["burger", "donut", "my_new_snack"]
}
```

**Make a new category:** add a new block with a label and a hex color:

```json
"drugs": {
  "label": "Drugs",
  "color": "#a855f7",
  "items": ["weed", "cocaine", "meth"]
}
```

**Prefixes:** any item whose name starts with a prefix gets that category automatically:

```json
"prefixes": {
  "WEAPON_": "weapon",
  "ammo-": "ammo"
}
```

Save the file and reopen the inventory (or restart the resource). No rebuild needed. If the file has a mistake, the UI falls back to its built-in list and prints a warning in the F8 / NUI console.

## Credits

- **ox_inventory** by [Overextended](https://github.com/overextended) (Linden, Luke, Dunak and contributors), licensed under GPL-3.0. See `LICENSE` and `NOTICE.md`.
- **Inventory UI redesign** by **NxS Scripts / NOCKDxSCRIPTS**.

## Support and community

Join the Discord: **https://discord.gg/qkuuBpkD8X**
