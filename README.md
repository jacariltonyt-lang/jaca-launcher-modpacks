# Jaca Launcher — Modpacks

Repositório dos modpacks do **Jaca Launcher**. O launcher baixa tudo daqui
sem precisar de login: cada modpack é uma **release** do GitHub.

## Baixar o Jaca Launcher (download oficial)

- **Instalador (Windows):** [JacaLauncher-Setup-4.1.0.exe](https://github.com/jacariltonyt-lang/jaca-launcher-modpacks/releases/download/launcher-v4.1.0/JacaLauncher-Setup-4.1.0.exe)
- **Versão portátil (Windows, sem instalar):** [JacaLauncher-Portable-4.1.0.exe](https://github.com/jacariltonyt-lang/jaca-launcher-modpacks/releases/download/launcher-v4.1.0/JacaLauncher-Portable-4.1.0.exe)

Versão atual: **4.1.0** — reparo automático de instalação NeoForge incompleta (sem os jars do cliente, o jogo fechava com erro LoadingOverlay; agora o launcher reinstala sozinho ao abrir). Com mods locais, clonar modpack, aviso de RAM inteligente, minimizar automático em PC fraco e tela de erro amigável. Com Java automático e atualização por dentro do próprio launcher a partir da 3.0. (A versão portátil continua atualizando na mão.)

## Como adicionar um modpack novo (dono)

1. Monte o pacote:
   - `manifest.json` no formato Jaca (veja o exemplo na release v0.3.2):
     `name`, `version`, `minecraft_version`, `modloader: {type, version}`,
     `mods_zip_url`, `overrides_zip_url` e a lista `mods` com
     `filename`, `sha1` e `size` de cada mod.
   - `<nome>-mods-<versão>.zip` com os `.jar` dos mods na raiz do ZIP.
   - `<nome>-overrides-<versão>.zip` com as pastas `config/`, etc.
2. Crie uma release com a tag da versão (ex.: `v0.3.2`) e suba os 3 arquivos
   como assets:
   `gh release create v0.3.2 <nome>-mods-<versão>.zip <nome>-overrides-<versão>.zip manifest.json`
3. Pronto: na próxima verificação (a cada 60 s) o launcher lista o modpack
   novo e os usuários baixam com um clique.

## Como trocar o background do launcher (dono)

Substitua o arquivo `background.png` na raiz deste repositório por uma imagem
PNG ou JPG. O launcher baixa a versão nova automaticamente e passa a exibir
para todos os usuários. O arquivo precisa se chamar `background.png`.

## Modpacks publicados

| Modpack | Versão | Minecraft | Loader |
| --- | --- | --- | --- |
| Reincarnação dos colegas | 0.3.8 | 1.21.1 | NeoForge 21.1.268 |
| Aventuras e Desventuras dos Colegas | 1.13.3 | 1.21.1 | NeoForge 21.1.268 |

Nada aqui contém segredos: o repositório é público de propósito, para que o
download funcione sem autenticação.
