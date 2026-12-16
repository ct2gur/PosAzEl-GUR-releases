# PosAzEl-GUR — releases

Instaladores da aplicação **PosAzEl-GUR** e pacotes de firmware do controlador **GUR AZEL IP**.
O código não está aqui: este repositório só tem as versões publicadas.

- **Aplicação:** releases `vX.Y.Z`, com o instalador `PosAzEl-GUR_Setup_vX.Y.Z.exe` (Windows, por utilizador,
  sem pedir administrador).
- **Firmware do controlador:** releases `fw-0.0NN`, com um pacote `.firm` por placa:
  `azel_0.0NN-AAAAMMDD.firm` (placa v1.1) e `azel_0.0NN-AAAAMMDD_hw1.0.firm` (placa v1.0).
  O controlador só aceita pacotes assinados para o seu produto e hardware.

A aplicação (desde a 2.6.32) procura versões novas em **Help > Check for Updates** e, por omissão, ao
arrancar. Lê o [`updates.json`](updates.json), descarrega só destas releases e confirma o tamanho e o
SHA-256 de cada ficheiro antes de o usar. O firmware só é gravado depois de confirmado pelo operador.
