# Getting started

## Install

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
