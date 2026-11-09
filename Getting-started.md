# Getting started

## Install

### On Windows

On Windows 10 version 1809 or newer, or Windows 11, on x64. Download [the installer](https://github.com/francisceioseph/psito-player/releases/latest/download/psito-player-windows-x64-setup.exe) and run it. It doesn't ask for administrator rights.

The installer isn't signed with a paid certificate, so SmartScreen may warn about an unknown publisher: choose **More info**, then **Run anyway**. To update, install the new version over the old one. Your library stays.

The installer adds the player to **Open with** for your music files. To make it the default, use the Windows **Default apps** settings.

### From the APT repository

On Debian 13 or newer, Ubuntu 24.04 or newer, or Mint 22 or newer. It updates along with the system, and you don't need Flutter:

```bash
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://francisceioseph.github.io/psito-player/psito-player.asc | sudo tee /etc/apt/keyrings/psito-player.asc >/dev/null
printf 'Types: deb\nURIs: https://francisceioseph.github.io/psito-player\nSuites: stable\nComponents: main\nArchitectures: amd64\nSigned-By: /etc/apt/keyrings/psito-player.asc\n' | sudo tee /etc/apt/sources.list.d/psito-player.sources >/dev/null
sudo apt update
sudo apt install psito-player
```

The [project page](https://francisceioseph.github.io/psito-player/) has the same commands, with a button to copy them.

### From the DNF repository

On Fedora, on x86_64 (tested on Fedora 45). It updates along with the system, and the first install asks you to accept the signing key:

```bash
sudo curl -fsSL -o /etc/yum.repos.d/psito-player.repo https://francisceioseph.github.io/psito-player/psito-player.repo
sudo dnf install psito-player
```

### From the source

You need Flutter 3.47 and the system libraries. On Debian, Ubuntu or Mint:

```bash
sudo apt install libmpv2 libsqlite3-0 libgles2 libegl1 libgtk-3-dev ninja-build cmake clang pkg-config
```

Then install it for your account, without `sudo`:

```bash
tool/install-local.sh
```

It shows up in your applications menu. `tool/install-local.sh --uninstall` removes it and keeps your library.

Or build a package that installs for everyone and needs no Flutter to run:

```bash
tool/build-deb.sh
sudo apt install ./build/deb/psito-player_*_amd64.deb
```

## Add your music

Press **Add folder** at the top of the side bar and choose a folder. The player reads it in the background, and what it has already found can play right away. You can pause or cancel the reading.

Under **Folders** you can add more, check for changes and remove them. Your files stay where they are.

External drives work too. A folder on a drive that is unplugged is shown as missing, and nothing is deleted from the library.
