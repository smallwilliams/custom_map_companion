# Custom Map Companion

An unofficial companion app for **Prehistoric Hunt** custom maps and custom objects, by SmallWilliams. It works directly with the files the game's map editor saves in its `maps` folder.

![Screenshot](screenshot_hunters_retreat.png)

## Download

Get the latest version from the **[Releases page](https://github.com/smallwilliams/custom_map_companion/releases/latest)**. Download `CustomMapCompanion.exe`, put it anywhere you like and run it. Nothing needs installing.

## What it does

- **Export:** pick a map from your maps folder and save any of its custom objects as `.pho` object files. Each file holds the object's settings (scale, colliders, materials) plus its model and texture files, so it can be added to another map.
- **Add:** pick a map and see the custom objects already in it, with how many copies are placed. Add object files to it, remove objects (and their placed copies), reload an object from its updated file (or **Reload all** of them in one go), or clear out object folders the map no longer uses. Backups are made before anything changes, and **Delete all backups** moves a map's old backups to the Recycle Bin when you no longer need them.
- **Build:** turn a folder holding an `.obj`, its `.mtl` and textures into an object file. It builds box colliders automatically, with smooth ramps on stairs, and sets each material's metallic and smoothness values. It can also open an existing object file so you can edit its colliders and materials.
- **Map:** turn the game's plain grey in-game map into a coloured one. Pick a green or desert-sand land colour and add sandy beaches, then save. It writes `map.png` (the in-game map) and a matching `preview_image.png`, the main picture for your map on the Steam Workshop. You can also mark the map's special locations (camps) with pins and names on `preview_image.png`. Any map picture you made yourself is backed up first.
  The **Locations & Dinosaurs** tab lists the map's special locations with their descriptions, and the dinosaur species set for the map.
- **Player:** your hunter's progress read from the game's own data: level and XP, coins, lodge trophies with their medals, a skin-type checklist for every dinosaur, and your Steam achievements. This page only reads files and never changes your game.
- Light and dark mode, and one maps folder for every page, set on the Welcome page.

## Good to know

- Close the map in the game's editor before changing it in the app. It's safest to close the game too, and start it again afterwards.
- To colour a map: press **Generate** in the editor first, save the map on the Map page, then go back to the game and click **Publish to Workshop**. Pressing Generate again replaces `map.png` with a new grey one, so save it again on the Map page afterwards.
- After changing a map, open it in the editor and press **Generate**.
- If the game shows "Null refObject" errors after you re-open a map you just changed, restart the game fully.
- Prehistoric Hunt can't show transparent materials. Glass looks best at full metallic and full smoothness.

## Windows SmartScreen

The app isn't code-signed, so Windows may show *"Windows protected your PC"* when you run it. Click **More info**, then **Run anyway**.

You can check your download is genuine by comparing its SHA-256 checksum, listed on each release, with the output of this PowerShell command:

```powershell
Get-FileHash ".\CustomMapCompanion.exe" -Algorithm SHA256
```

## Requirements

Windows 10 or 11 (64-bit) and Prehistoric Hunt on Steam.

## Disclaimer

Prehistoric Hunt is made by Antiproto. This is an unofficial fan tool and is not affiliated with or endorsed by Antiproto or Valve. Always keep your own backups of maps you care about.

## Licence

[MIT](LICENSE)
