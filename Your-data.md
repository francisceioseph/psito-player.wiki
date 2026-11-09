# Your data

The player sends nothing anywhere.

- The library, including favorites, ratings, playlists and settings, is in `~/.local/share/psito/player`.
- Cover thumbnails are in `~/.cache/psito/player`.
- The player only changes your music files when you edit their tags or organize them. What undoes that is kept in `tag-undo` and `organize-undo`, in the library folder, for 7 days.

On Windows, the library is in `%APPDATA%\Psito Player` and the thumbnails in `%LOCALAPPDATA%\Psito Player`. Uninstalling keeps both.

`tool/install-local.sh --uninstall` removes the player and keeps your library.
