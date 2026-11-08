# Your data

The player sends nothing anywhere.

- The library, including favorites, ratings, playlists and settings, is in `~/.local/share/psito/player`.
- Cover thumbnails are in `~/.cache/psito/player`.
- The player only changes your music files when you edit their tags. What undoes an edit is kept in `tag-undo`, in the library folder, for 7 days.

`tool/install-local.sh --uninstall` removes the player and keeps your library.
