# Reborn mod template

Use GitHub’s **Use this template** to start a compatible content add-on. This example installs a 2 × 2 original TGA swatch at `texture/reborn_example.tga`. A material that references that virtual path can use the swatch. Installing the sample alone does not change an existing surface.

1. Give your repository a stable package ID and replace the example metadata in `mod.json`.
2. Put original resources under `files/` using their lowercase virtual paths. Record their byte sizes and lowercase SHA-256 digests in the manifest.
3. Run `python validate.py` with Python 3.11 or newer. Commit the files and tag the version.
4. In the Reborn launcher open **SWG Config Tool → Community add-ons**, paste the repository’s HTTPS or SSH clone URL, and install. Check the installed package and save defaults. You can also select an extracted `mod.json`.
5. To join a launcher feed, submit the repository URL and exact commit to the feed maintainer.

The example payload and documentation were written for this template. Follow the [agent and author guide](AGENTS.md) when adapting them.
