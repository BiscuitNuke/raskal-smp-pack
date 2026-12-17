# Join Raskal SMP

Raskal SMP is a modded server. Your mods must match the server's mods.
Prism Launcher does this for you. Each time you start the game, it gets the
current mods from this repo.

You need a Minecraft Java account and a spot on the whitelist. Ask Kieran.

## One-time setup

1. Install [Prism Launcher](https://prismlauncher.org/download/) and sign in with your Microsoft account.
2. Add Instance → Vanilla → version **26.3** (not 26.4). Name it `Raskal SMP`. OK.
3. Right-click the instance → Edit → Version → Install Fabric → pick the newest version → OK.
4. Download `packwiz-installer-bootstrap.jar` from the
   [packwiz-installer-bootstrap releases](https://github.com/packwiz/packwiz-installer-bootstrap/releases/latest).
5. Right-click the instance → Folder. Open the `minecraft` folder (or `.minecraft`). Put the jar there.
6. Edit → Settings → Custom commands → tick the box. In **Pre-launch command**, paste this line:

   ```
   "$INST_JAVA" -jar packwiz-installer-bootstrap.jar https://raw.githubusercontent.com/BiscuitNuke/raskal-smp-pack/live/pack.toml
   ```

7. Close the window and launch the instance. A small window installs the mods, then the game starts.
8. Multiplayer → Add Server → `mc.raskal.dev`.

## After that

Launch the instance as usual. If a mod changed, it updates before the game starts.

If you cannot join and the error lists mods, close the game and launch again.
The server updates around 5:15 AM Eastern. Your launcher updates when you start the game.

When the server moves to a new Minecraft version, a window asks to update the instance's
Minecraft version. Click **Update**. If the game then crashes or will not join, launch it once more.

Use this instance for Raskal SMP only. Extra mods can stop you from joining.
Use a different instance for other mods.
