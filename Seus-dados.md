# Seus dados

O player não envia nada a lugar nenhum.

- A biblioteca, com favoritos, notas, playlists e ajustes, fica em `~/.local/share/psito/player`.
- As miniaturas das capas ficam em `~/.cache/psito/player`.
- O player só altera os seus arquivos de música quando você edita as tags ou organiza os arquivos. O que desfaz fica em `tag-undo` e `organize-undo`, na pasta da biblioteca, por 7 dias.

`tool/install-local.sh --uninstall` remove o player e mantém a sua biblioteca.
