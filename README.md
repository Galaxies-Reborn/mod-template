# Reborn mod template

Use GitHub’s **Use this template** to start a mod for the Reborn client. Everything the launcher adds beyond the clients a player installs is a mod. That includes the Reborn features such as City Planner. A mod is one of two kinds:

- **Add-on** (the default): content mounted into the client, such as textures, buildings or planets. This example installs a 2 × 2 original TGA swatch at `texture/reborn_example.tga`. A material that references that virtual path can use the swatch. Installing the sample alone does not change an existing surface.
- **Module** (`"kind": "module"`): an entry in the launcher's Star Wars Galaxies menu, with its own panel and footage, that starts a mode of the client. [City Planner](https://github.com/Galaxies-Reborn/mod-city-planner) is one. See the [author guide](AGENTS.md#modules).

1. Give your repository a stable package ID and replace the example metadata in `mod.json`.
2. Put original resources under `files/` using their lowercase virtual paths. Record their byte sizes and lowercase SHA-256 digests in the manifest.
3. Run `python validate.py` with Python 3.11 or newer. Commit the files and tag the version.
4. In the Reborn launcher open **SWG settings → Advanced**, paste the repository’s HTTPS or SSH clone URL under **Install a mod from Git**, and install. You can also choose an extracted `mod.json`. Then pick an era the mod supports, switch the mod on and save.
5. To join a launcher catalog, submit the repository URL and exact commit to the catalog maintainer. Once it is listed, players see it in each era it supports and install it with its switch.

The example payload and documentation were written for this template. Follow the [agent and author guide](AGENTS.md) when adapting them.
