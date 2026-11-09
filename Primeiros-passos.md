# Primeiros passos

## Instalar

### No Windows

No Windows 10 versão 1809 ou mais novo, ou no Windows 11, em x64. Baixe [o instalador](https://github.com/francisceioseph/psito-player/releases/latest/download/psito-player-windows-x64-setup.exe) e abra. Ele não pede administrador.

O instalador não tem certificado pago, então o SmartScreen pode avisar que o editor é desconhecido: escolha **Mais informações** e depois **Executar assim mesmo**. Para atualizar, instale a versão nova por cima da antiga. A sua biblioteca fica.

O instalador põe o player em **Abrir com** nos arquivos de música. Para deixar como padrão, use **Aplicativos padrão** nas configurações do Windows.

### Pelo repositório APT

No Debian 13 ou mais novo, no Ubuntu 24.04 ou mais novo, ou no Mint 22 ou mais novo. Ele atualiza junto com o sistema, e você não precisa do Flutter:

```bash
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://francisceioseph.github.io/psito-player/psito-player.asc | sudo tee /etc/apt/keyrings/psito-player.asc >/dev/null
printf 'Types: deb\nURIs: https://francisceioseph.github.io/psito-player\nSuites: stable\nComponents: main\nArchitectures: amd64\nSigned-By: /etc/apt/keyrings/psito-player.asc\n' | sudo tee /etc/apt/sources.list.d/psito-player.sources >/dev/null
sudo apt update
sudo apt install psito-player
```

A [página do projeto](https://francisceioseph.github.io/psito-player/) tem os mesmos comandos, com um botão para copiar.

### Pelo repositório DNF

No Fedora, em x86_64 (testado no Fedora 45). Ele atualiza junto com o sistema, e a primeira instalação pede para aceitar a chave de assinatura:

```bash
sudo curl -fsSL -o /etc/yum.repos.d/psito-player.repo https://francisceioseph.github.io/psito-player/psito-player.repo
sudo dnf install psito-player
```

### Pelo código-fonte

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
