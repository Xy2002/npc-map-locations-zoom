# NPC Map Locations (zoom fork)

A fork of [Bouhm's NPC Map Locations](https://github.com/Bouhm/stardew-valley-mods)
(MIT) for Stardew Valley / SMAPI, adding zoom to the world map page.

## What changed

Only `NPCMapLocations/Framework/Menus/ModMapPage.cs` differs from upstream 3.5.2:

- **Mouse wheel** on the big map (M key): zoom 1x-3x, centered on the cursor
- **Left-drag** while zoomed: pan (clamped to the map)
- **Right-click**: reset zoom
- NPC markers and hover tooltips follow the zoom; the minimap is unchanged
- Zoom resets every time the map page is opened

## Download

Grab the zip from [Releases](../../releases), unzip, and put the
`NPCMapLocations` folder into your game's `Mods` folder, replacing the
original mod (keep your existing `config.json`). The UniqueID is unchanged,
so it replaces the original cleanly; UpdateKeys are removed so SMAPI won't
prompt to overwrite it with the Nexus version.

## Building

Building from source needs a local Stardew Valley + SMAPI install
(ModBuildConfig references the game assemblies), so CI cannot compile it.
`dist/NPCMapLocations.dll.b64` is the prebuilt DLL (base64) built from this
source; the release workflow decodes it, fetches `assets/buildings.png` from
upstream, and packages the zip. To ship a new version: rebuild locally,
replace the `.b64`, bump the version in the workflow/manifest, and push a
`v*` tag.

## License

MIT, same as upstream. Original mod by Bouhm.
