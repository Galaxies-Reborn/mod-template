# Instructions for agents and mod authors

## Choose the package boundary

One repository represents one independently versioned installable package. Keep the install manifest at the repository root. The launcher discovers a catalog separately, fetches the selected revision and imports the declared package. A simple clone remains usable without the parent checkout. Use a separate repository for a total conversion with its own installation and server lifecycle.

## Maintain the manifest

- Use schema 1 and a permanent lowercase ASCII ID consisting of letters, digits and hyphens, up to 64 characters. Avoid Windows device names. A fork that should coexist needs its own ID.
- Supply a three-component numeric version, title, description, supported eras and at least one category. Supported eras are pre-cu, cu and nge. Categories are skin, animation, building, planet and vehicle.
- Declare dependencies as exact ID/version pairs. Install and enable each dependency in the same game folder. Changing the ID, version or payload can invalidate a dependent mod. Two enabled packages claiming the same path conflict. Give each package its own resource prefix where the game format permits.
- Place installable resources under `files/<virtual-path>`. Each files entry has `path`, `bytes` and lowercase hexadecimal `sha256`. Paths in the manifest omit `files/`. Supply each resource once. Keep paths relative, lowercase, slash-delimited and at most 240 characters.
- Use allowed resource paths from `validate.py`. Place an authored interior layout in `files/interiorlayout/*.ilf`. Maintain native references between layout, building, portal and appearance resources when changing a structure.
- Use a maximum of 1,024 resources, 32 MiB per file and 512 MiB per package. Symlinks, junctions, submodules, Git LFS pointer files and executable installation hooks are unsuitable payloads.
- A custom pre-CU planet needs its own ID, title, three-axis spawn and heading in radians, plus matching terrain and snapshot entries. Keep its ID distinct from the ten stock scenes. Test arrival and traversal in the client.

## Settings

A mod may declare up to 16 `options` the player changes from its gear in the launcher, once the mod is on. Each option is `{"id", "title", "description"?, "kind": "toggle" | "choice", "default", "choices"?: [{"id", "title"}]}`: a toggle defaults to `true` or `false`, a choice to one of its 2 to 16 choice IDs. The chosen values, or the defaults, reach the client in the session file's `options` object (`{mod id: {option id: value}}`).

## Modules

A module adds an entry to the launcher's Star Wars Galaxies menu that starts a mode of the client. The launcher shows the entry only while the module is installed and switched on. Set `"kind": "module"` and a root `module` object:

```json
"module": {
  "launch": "frontier_city",
  "menu": { "name": "CITY PLANNER", "state": "City builder", "color": "#ffba72" },
  "panel": { "kicker": "CITY BUILDER · BEVY CLIENT", "pitch": "One or two sentences for the panel." },
  "footage": ["launcher/roads.mp4"]
}
```

- `launch` names a client mode the launcher knows how to start. Today that is `frontier_city`. A module naming another mode needs a newer launcher, which says so when it is installed.
- `menu` is the menu entry: its name (up to 40 bytes), the line under it (up to 40 bytes) and the sigil colour. `panel` is the kicker above the panel title and the pitch under it.
- `footage` lists panel videos under `files/launcher/`, which only a module may use. Each one is H.264 MP4 without audio, about 1772 × 524 (the panel is roughly 3.4:1). It can have a poster JPEG of the same name, which is declared in `files` like any resource. The launcher plays them in a shuffled order. Nothing under `launcher/` is mounted into the client.
- A module contains no executables. The mode's code ships with the client; the module is what offers it to the player.

## Reference installed base content

Set the optional root requires_kit object to the required kit id and exact version. The launcher checks the active kit before creating the mount lock. Ask consumers to install the base kit and build local content from their own retail installation. Reference a base resource by its native virtual name from an authored material or layout. For kits exposing named resources, pin the kit ID and version and use the kit's local composition utility. Store references and recipes in Git. Player-owned textures, rooms, snapshots, generated layouts and content caches remain on each player's machine.

## Verify a change

1. Regenerate the digest and byte count for each changed resource. On PowerShell use `(Get-FileHash -Algorithm SHA256 $path).Hash.ToLowerInvariant()` and `(Get-Item -LiteralPath $path).Length`.
2. Run `python validate.py` from a fresh clone. Inspect `git ls-files` and the staged diff for generated output, credentials and third-party material.
3. Install the commit using the launcher's Git link control. Enable it, save, reopen the settings and launch a compatible exploration session. Inspect the visible result where the resource is actually used.
4. Disable the mod, save and launch again. Record the client revision, selected era, scene, package revision and observed behavior. Label solo playtests explicitly.
5. Shared gameplay belongs to a compatible SpacetimeDB authority. Client presentation packages cannot grant abilities, import server population, set admission or replace authority data. Test shared content with two separately authenticated identities in the same realm before claiming multiplayer support.

## Publish and maintain the feed

Publish only files you can distribute. Never commit retail assets, extracted packs, local databases, access tokens, saves or identity files. Keep private repositories private. A public catalog reveals the metadata it contains. Use a private feed for restricted projects.

Bump the manifest version when changing the distributed payload. Tag the tested revision and submit its full commit ID to the parent catalog. Keep the matching parent submodule at that revision. Test the feed and also direct install from an independent Git host. HTTPS uses the user's configured Git credential helper. SSH uses their SSH configuration and agent. Give the launcher a clean clone URL. Keep tokens and passwords out of the URL, catalog, Windows shortcut and issue reports.
