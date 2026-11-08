# Seus dados

O player não envia nada a lugar nenhum.

- A biblioteca, com favoritos, notas, playlists e ajustes, fica em `~/.local/share/psito/player`.
- As miniaturas das capas ficam em `~/.cache/psito/player`.
- O player só altera os seus arquivos de música quando você edita as tags. O que desfaz uma edição fica em `tag-undo`, na pasta da biblioteca, por 7 dias.

`tool/install-local.sh --uninstall` remove o player e mantém a sua biblioteca.
