# Primeiros passos

## Instalar

Você precisa do Flutter 3.47 e das bibliotecas do sistema. No Debian, Ubuntu ou Mint:

```bash
sudo apt install libmpv2 libsqlite3-0 libgles2 libegl1 libgtk-3-dev ninja-build cmake clang pkg-config
```

Depois, instale para a sua conta, sem `sudo`:

```bash
tool/install-local.sh
```

Ele aparece no menu de aplicativos. `tool/install-local.sh --uninstall` remove e mantém a sua biblioteca.

Ou gere um pacote que instala para todos e não precisa do Flutter para rodar:

```bash
tool/build-deb.sh
sudo apt install ./build/deb/psito-player_*_amd64.deb
```

## Adicionar suas músicas

Aperte **Adicionar pasta** no alto da barra lateral e escolha uma pasta. O player lê em segundo plano, e o que ele já encontrou pode tocar na hora. Dá para pausar ou cancelar a leitura.

Em **Pastas** você adiciona mais, confere mudanças e remove. Os arquivos continuam onde estão.

Discos externos também funcionam. Uma pasta num disco desligado aparece como ausente, e nada é apagado da biblioteca.
