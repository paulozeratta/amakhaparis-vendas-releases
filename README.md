# Amakha Vendas — Release Artifacts (público)

Repositório público de **distribuição** do Amakha Vendas Desktop. Contém apenas:

- AmakhaSetup.exe — instalador Windows (NSIS)
- AmakhaSetup.exe.blockmap — metadata para delta-updates do electron-updater
- latest.yml — manifest lido pelo electron-updater

## Por que esse repo existe

O código-fonte é privado em outro lugar. Esse repo serve apenas pra hospedar
os binários publicamente, permitindo que o auto-update do .exe funcione sem
precisar embutir tokens GitHub no executável distribuído.

## Como instalar

Baixe a release mais recente em [Releases](https://github.com/paulozeratta/amakhaparis-vendas-releases/releases/latest)
e execute o `AmakhaSetup.exe`. Atualizações futuras chegam automaticamente
via electron-updater.