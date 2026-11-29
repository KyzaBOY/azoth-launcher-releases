# Azoth Launcher: downloads

This repository only hosts the **installers** of the Azoth Launcher, the desktop app of
[Project Azoth](https://projectazoth.com). There is no source code here.

## Download

Get the latest version from the [Releases page](https://github.com/KyzaBOY/azoth-launcher-releases/releases/latest)
and run `AzothLauncherSetup-<version>.exe`. It installs for your Windows user only (no admin prompt).

Once installed, the launcher updates itself: it checks `projectazoth.com` for the latest version and downloads
the installer from this repository. Every download is checked against the SHA-512 published by our server before it
is installed.

## Linux (Steam Deck, Steam, Lutris, Heroic, Bottles, Wine)

The launcher is the same Windows installer. Run it with Proton or Wine, the same way you run New World.
It needs **Proton or Wine 11 or newer**: older ones open the launcher to a black window, and the setup warns you.

**Steam / Steam Deck (Proton).** On the Deck, do this in Desktop Mode.

1. Download `AzothLauncherSetup-<version>.exe` from the [latest release](https://github.com/KyzaBOY/azoth-launcher-releases/releases/latest).
2. In Steam: *Games → Add a Non-Steam Game to My Library → Browse…*, set the file type to *All Files* and pick the setup file.
3. Right-click it → *Properties → Compatibility* → *Force the use of a specific Steam Play compatibility tool* → *Proton Experimental* (or GE-Proton 11 or newer).
4. Press *Play*. The first time it installs the launcher and opens it. After that the same entry just opens the launcher, and the launcher updates itself.

**Lutris, Heroic, Bottles:** with GE-Proton or a Wine 11+ runner, add the setup file as a Windows game (Lutris: *Add locally installed game*, runner Wine, the setup as the executable; Heroic: *Add Game*, Windows; Bottles: a *Gaming* bottle, *Run Executable*). Launching it again opens the installed launcher.

**Plain Wine** (11 or newer: Ubuntu 24.04's `wine` package is 9.0, use the stable Wine from winehq.org): `WINEPREFIX=~/.azoth winetricks dxvk`, then `WINEPREFIX=~/.azoth wine AzothLauncherSetup-<version>.exe`.

**Getting New World 1.400:** *Download game* uses Steam for Linux. Keep Steam open and signed in with the account that owns New World.
Steam saves the game in its own folder (`steamapps/content/app_1063730`, about 75 GB free needed on that disk), in 2 steps.
The launcher hands each step to Steam by itself ("sent to Steam"). If nothing starts within a minute, press *Copy & open console* and paste the command in Steam's console (Ctrl+V, Enter).
If the console doesn't open, open `steam://open/console` in your browser. Already have 1.400? *Find game*, or *I have it in another folder* (your Linux files are drive Z:).

**Known limits**

- Discord doesn't show that you're playing (Discord for Linux can't see programs running in Wine).
- If the region ping in the game stays empty: `sudo sysctl -w net.ipv4.ping_group_range="0 2147483647"`.

## Checking a download

Each release lists the SHA-256 of its files in `SHA256SUMS.txt`. On Windows:

```
certutil -hashfile AzothLauncherSetup-<version>.exe SHA256
```

On Linux: `sha256sum AzothLauncherSetup-<version>.exe`.

The result must match the line in `SHA256SUMS.txt` of the same release.

## "My antivirus flagged it"

The installer is not code-signed yet, and the launcher patches the game in memory when it starts it (that is how it
points the client at our servers). Some antivirus products flag that pattern on unsigned programs. If yours does,
please tell us in the Discord with the name of the antivirus and the detection, so we can report the false positive.
