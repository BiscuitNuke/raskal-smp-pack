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
| Hourly :50 | raskal-git01 | Moves the `live` branch to the release the server runs. |
| Launch | Player's Prism | Syncs mods from `live` before the game starts, so players never get ahead of the server. |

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

## Minecraft version moves

This is automatic. The nightly job moves the pack to the newest Minecraft release when:

- every mod has a Fabric build for it,
- the release is at least 3 days old (`MC_COOLDOWN_DAYS` on raskal-git01),
- no mod is held at one build (`slug@<file or version>` in `mods.txt`; `slug@release` does not count),
- the server runs the current pack.

Then raskal-amp01 stops the server, snapshots every world, switches AMP to the new version,
and starts it. If it does not start, the snapshot, the old mods and the old version come back,
and that version stays blocked until `sudo raskal-smp-mods unblock`. Players get the new version
only after the server is live on it. Turn this off with `AUTO_MC=no` in `/etc/raskal/smp-pack.env`.
