# Raskal SMP modpack

This repo is the mod list for the Raskal SMP Minecraft server (`mc.raskal.dev`).
It is a [packwiz](https://packwiz.infra.link/) pack. The server and the players'
launchers install mods from it. Everyone gets the same versions.

To play, read [players/README.md](players/README.md).

## How updates work

| Time  | Where          | What happens |
|-------|----------------|--------------|
| 04:30 | raskal-git01   | Adds new slugs from `mods.txt`, updates all mods for the pinned Minecraft version, signs `RELEASE`, pushes to GitLab. GitLab mirrors to GitHub. |
| 05:05 | raskal-amp01   | Checks the signature and the hashes, installs the new mods in a sandbox, puts them in place. |
| 05:15 | AMP scheduler  | Warns players, restarts the server. |
| 05:25 | raskal-amp01   | Checks the server started. If it did not, puts the old mods back and restarts. |
| Launch | Player's Prism | Syncs mods from `main` before the game starts. |

Discord `#raskal-ops` gets a message from each step.

## Rules

- GitLab (`raskal/smp-pack`) is the source. GitHub is a read-only mirror. Do not push to GitHub.
- Mods come from Modrinth only. The nightly job stops if a file comes from another host.
- The Minecraft version changes only by hand (see below). The nightly job never changes it.
- Every commit from the nightly job has a signed `RELEASE`. The server installs nothing without a valid signature.

## Add a mod

1. Find the slug in the Modrinth URL (`modrinth.com/mod/<slug>`).
2. Add the slug to `mods.txt`, commit, and push to GitLab.
3. The next morning it is live, with its required dependencies.

## Remove a mod

On a machine with packwiz:

```
packwiz remove <slug>
```

Then delete its line in `mods.txt`, commit, and push. Do not remove world generation mods
(Tectonic, Terralith) from a world that uses them.

## Change the Minecraft version

The nightly job posts a readiness report when a newer Minecraft version is out. It lists
the mods that have a build for it. When all of them do:

1. Take an AMP backup.
2. On a machine with packwiz: `packwiz migrate minecraft <version>`, commit, push.
3. In AMP, set the Minecraft version to the same value.
4. Tell the players to set the same version in Prism.
