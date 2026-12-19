# MyFolderMenu 1.1.0

[![English](https://img.shields.io/badge/lang-English-blue.svg)](RELEASE_1.1.0.md)
[![Português](https://img.shields.io/badge/lang-Português-green.svg)](RELEASE_1.1.0.pt.md)

Versão nativa em C++/Win32 com foco na separação dos botões do mouse na bandeja.

## Novidades

- **Clique esquerdo no ícone da bandeja** agora abre diretamente a **lista de pastas** configuradas.
- **Pastas e arquivos são ativados apenas com o botão esquerdo** nesse menu.
- **Clique direito no ícone da bandeja** abre o menu restante de gestão (`Pastas`, `Configurações...`, `Sobre`, `Sair`), que continua aceitando o botão direito.
- O menu da lista de pastas não responde mais à ativação com o botão direito, enquanto os comandos de gestão continuam respondendo.

## Downloads

- `MyFolderMenu-1.1.0-win64.zip` — executável, README, arquivo de versão e notas.
- `SHA256SUMS.txt` — checksum SHA-256.

## Instalação

1. Baixe `MyFolderMenu-1.1.0-win64.zip`.
2. Extraia em qualquer pasta.
3. Execute `MyFolderMenu.exe`. O app inicia na bandeja.

Não é necessário instalar runtime: o executável usa CRT estática.

## Requisitos

- Windows 10 ou 11, x64.
- Nenhuma dependência adicional.

## Verificação do download

```powershell
Get-FileHash .\MyFolderMenu-1.1.0-win64.zip -Algorithm SHA256
```

Compare com o hash em `SHA256SUMS.txt` anexado à release.

## Notas

- A versão exibida em **Sobre** é lida do `VERSIONINFO` do executável.
- Configuração e logs não são enviados a lugar nenhum; tudo fica local.
- Baseado no comportamento do MyFolderMenu original em C# WinForms.
