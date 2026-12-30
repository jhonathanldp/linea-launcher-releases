# Linea Launcher - releases

Este repositório guarda **somente os arquivos publicados** do launcher Linea
(APKs assinados e o `update.json`). O código-fonte fica em outro repositório, privado.

- Cada [release](https://github.com/jhonathanldp/linea-launcher-releases/releases) traz o
  `linea-launcher-<versão>.apk`, o `linea-wifi-<versão>.apk` e o `update.json`.
- A central multimídia verifica sozinha a última versão em
  `https://github.com/jhonathanldp/linea-launcher-releases/releases/latest/download/update.json`
  e baixa os APKs da mesma release.

Não há código aqui; as releases são geradas pelo script de publicação do projeto.
