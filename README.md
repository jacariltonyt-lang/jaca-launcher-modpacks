# Jaca Launcher — Modpacks

Repositório dos modpacks do **Jaca Launcher**. O launcher baixa tudo daqui
sem precisar de login: cada modpack é uma **release** do GitHub.

## Baixar o Jaca Launcher (download oficial)

- **Instalador (Windows):** [JacaLauncher-Setup-3.4.0.exe](https://github.com/jacariltonyt-lang/jaca-launcher-modpacks/releases/download/launcher-v3.4.0/JacaLauncher-Setup-3.4.0.exe)
- **Versão portátil (Windows, sem instalar):** [JacaLauncher-Portable-3.4.0.exe](https://github.com/jacariltonyt-lang/jaca-launcher-modpacks/releases/download/launcher-v3.4.0/JacaLauncher-Portable-3.4.0.exe)

Versão atual: **3.2** — com Java automático: ao apertar Jogar, o launcher baixa sozinho o Java certo pra versão do Minecraft se ele não estiver no PC. Ninguém precisa instalar Java na mão. A partir da 3.0, o launcher se atualiza sozinho por dentro: quando sair uma versão nova, ele avisa, baixa e instala com um clique. Quem ainda está numa versão anterior à 3.0 precisa instalar esta uma última vez na mão. (A versão portátil continua atualizando na mão.)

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
| Reincarnação dos colegas | 0.3.3 | 1.21.1 | NeoForge 21.1.268 |
| Aventuras e Desventuras dos Colegas | 1.11.0 | 1.21.1 | NeoForge 21.1.268 |

Nada aqui contém segredos: o repositório é público de propósito, para que o
download funcione sem autenticação.
