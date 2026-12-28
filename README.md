# Farlink

**Fly together in X4: Foundations.** Farlink is a co-op multiplayer mod: one player hosts their universe, and friends join it with their own characters and ships.

> This is an unofficial fan project. It is not affiliated with, endorsed, or supported by Egosoft.

**The first Farlink download, 0.9.0, is being tested.** It will appear on the [releases page](https://github.com/h34tsink/farlink/releases). Until then, that page only has an old X4 Tether test build, which cannot play with Farlink.

[What is changing](CHANGELOG.md) · [Report a problem](https://github.com/h34tsink/farlink/issues)

## Early version

Farlink is in testing. Expect bugs, and keep a separate save for multiplayer.

**What you can do**
- Host a new or existing world, or join one from the main menu.
- See the other players' ships move in real time.
- Create a character. The host remembers it, with its faction and last ship.
- Start player factions, make alliances and declare war.
- Chat, share a journal, plot a course to a friend, teleport to them or ride along.

**What does not work yet**
- Each player's game runs its own enemies, traffic and fights. You cannot fight the same enemy together yet.
- Damage and kills are not shared. Weapon fire between players is off by default.
- Stations, trade, money and missions are separate too. A joining player cannot save, so only their character, last ship type and place are kept.
- Time is not synchronized. Do not use SETA while friends are connected.
- A player who leaves the pilot's seat disappears for the others.

## What you need

- X4: Foundations 9.00 on Windows, through Steam.
- The same Farlink version for everyone. Use the same DLC and mods too: Farlink does not check them yet.
- A local network, or a VPN such as [Tailscale](https://tailscale.com) to play over the internet.

## Install

1. Download **Farlink.zip** and unzip it into its own folder, not into Program Files or the game folder.
2. Close X4 and run **FarlinkLauncher.exe**. Windows may warn about an unknown publisher, because the launcher has no paid Windows certificate.
3. Press **Play**. The launcher installs the mod, offers to turn off X4's Protected UI Mode (the mod cannot load with it on) and starts the game.
4. In X4's main menu, choose **Multiplayer (Farlink)** and create a character.

**To host:** open **Host**, set a password if you want one, and start a new world or load a save. Friends on your network see it on their **Join** page. Others type your address.

**To join:** open **Join**, then pick the host or type the address. Farlink downloads the host's world.

In the game, **F10** opens the Farlink menu.

## Updates

The launcher installs new versions by itself when X4 is closed. You can turn that off. If a new version causes trouble, **Go back** on the Settings page restores the one before it. Updates are signed, and the launcher refuses any that are not.

## Stay safe

- **Traffic is not encrypted.** Play on your own network or a VPN. Do not open the port to the internet.
- **Never share `identity.json`.** It is in your X4 profile under `x4native\x4tether` and holds your private login key.
- Do not reuse a password from anywhere else for a session.

## Something went wrong?

| Problem | Try this |
| :--- | :--- |
| No **Multiplayer (Farlink)** in the main menu | Close X4 and press **Play** in the launcher, so it can check Protected UI Mode and the installed files |
| "UDP port is taken" when hosting | Choose another port on the Host page. Friends then type it after your address, such as `192.168.1.20:50123` |
| Friends cannot connect | Open **Friends** in the launcher, add the firewall rule if it is missing, and check that you all have the same version |

Still stuck? [Open an issue](https://github.com/h34tsink/farlink/issues) and say what you did, what happened and when. `x4tether.log` helps, but logs can contain names and network addresses, so check them before you post them.

## Remove Farlink

Close X4 and delete `x4tether` from the game's `extensions` folder. Delete `x4native` too if no other mod uses it. Then turn Protected UI Mode back on in X4 under Settings > Extensions.

## Credits

Farlink runs on [X4Native](https://github.com/eg3r/X4Native) by eg3r (MIT license). Licenses are in `THIRD_PARTY_NOTICES.txt` in the download. X4: Foundations is a game by Egosoft. Farlink's own source is not public.

Farlink was called X4 Tether until December 2026, and some files still use that name.
