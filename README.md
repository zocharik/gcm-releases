# Ghost Crew Manager (GCM)

[Slovensky](README.sk.md)

GCM is a free Windows app for running **ARK: Survival Ascended** dedicated servers. It installs, starts, watches and updates the servers of the computer it runs on, and takes care of backups, mods, plugins and settings.

> **This is a beta.** Keep your own copy of your saves and settings before you let GCM manage a live server.

## What you need

- 64-bit Windows 10 or 11, or Windows Server 2019 or newer.
- A folder GCM can write to, for example `D:\GCM`. Not `Program Files`: GCM could not update itself there.

Nothing else has to be installed; .NET is included.

## Install

1. Open [Releases](https://github.com/zocharik/gcm-releases/releases) and download **`GCM-win-Portable.zip`** from the newest one. The other files are for GCM's own updates.
2. Extract the whole ZIP into an empty folder, for example `D:\GCM`.
3. Start **`GCM.exe`** in that folder.
4. Add a server with **Import existing server…** or **New server…**. GCM never adds servers on its own.

If another tool or script restarts the same server after a crash, turn it off first. Two watchdogs would fight over one server.

### Windows warns about an unknown publisher

GCM is not code-signed yet, so Windows SmartScreen may show **Windows protected your PC**. If you downloaded the ZIP from this page, click **More info** and then **Run anyway**.

## Updates

GCM looks for new versions here on its own and needs no account or token. It downloads a new version and asks before installing it. You can change this in **Settings › General**.

If you installed version 0.7.1-beta.91 or older, set **Settings › General › Update channel** to **Beta**. Otherwise GCM will not find any updates while only betas are out.

## Report a problem

Open an [issue](https://github.com/zocharik/gcm-releases/issues) in English or Slovak and include:

- the GCM version, shown in the window title,
- your version of Windows,
- what you did, what you expected and what happened.

The `Logs` folder next to `GCM.exe` often helps. **Issues are public:** remove passwords, keys, webhook links, IP addresses and player names first, and never attach the `Data` folder.

## License

GCM is free to use, without a warranty. See the [terms of use](LICENSE.txt). The licenses of the libraries it contains are in `current\licenses` of every installation.

GCM is an independent project. It is not made, endorsed or supported by Studio Wildcard or Snail Games.
