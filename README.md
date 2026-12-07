# Sentral Printer — instaladores

Este repositorio solo publica los instaladores de **Sentral Printer**. El código fuente está en
un repositorio privado.

## Descargar

Descarga **`SentralPrinter-Setup.exe`** de la [última versión](../../releases/latest) y ejecútalo
en el equipo donde están las impresoras. Instala la aplicación y el servicio de Windows, que
arranca con el equipo.

Una vez instalado, Sentral Printer **se actualiza solo**. Cada pocas horas consulta el archivo
`latest.json` de la última versión publicada aquí. Si hay una versión nueva, la instala cuando no
se está imprimiendo.

## Cómo se publica

No subas archivos a mano. Las versiones las publica el workflow `Release` del repositorio privado
al crear un tag `vX.Y.Z`. Cada release contiene:

- `SentralPrinter-Setup.exe`: el instalador.
- `latest.json`: versión, URL y SHA-256 del instalador, lo que lee el actualizador.
"# aisentral-printer-releases" 
