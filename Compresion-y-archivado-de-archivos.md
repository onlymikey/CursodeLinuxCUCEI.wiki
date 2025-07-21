<!-- @format -->

# Compresión y archivado de archivos

## Compresión de archivos (archivos de compresión)

La **compresión de archivos** consiste en convertir un archivo en uno más
pequeño al eliminar datos redundantes. Estos datos son reestructurados de tal
manera que ocupan menos espacio. Sin embargo, estos archivos comprimidos no
pueden ser utilizados como sus versiones originales, sino solo sirven como
**archivos de respaldo**. Si se requiere utilizar el archivo original, es
necesario descomprimir el archivo.

### Utilidades para compresión de archivos

Existen muchas utilidades de compresión de archivos. A continuación algunas de
las más populares:

| Comando                                     | Descripción                                                                    | Ejemplo                               |
| ------------------------------------------- | ------------------------------------------------------------------------------ | ------------------------------------- |
| `compress archivo`                          | Reemplaza el archivo original con una versión comprimida con la extensión `.Z` | `compress receta.txt`                 |
| `gzip archivo`                              | Reemplaza el archivo original con una versión comprimida en el formato `gzip`  | `gzip todo.txt`                       |
| `gzip -d archivo(s)`<br>`gunzip archivo(s)` | Descomprime un archivo con formato `gzip`                                      | `gzip -d todo.txt.gz imagenes.tar.gz` |
| `xz`                                        | Comprime archivos usando el formato `xz`                                       | `xz archivo.txt`                      |
| `unxz`                                      | Descomprime archivos comprimidos con `xz`                                      | `unxz archivo.txt.xz`                 |

## Archivado/empaquetado de archivos

El **archivado de archivos**, o **empaquetado de archivos** consiste en
empaquetar una serie de archivos y directorios dentro de un único archivo. El
archivado por sí solo no comprime los archivos. Al desempaquetar dicho archivo,
puedes recuperar los archivos.

### Archivado con tar

| Comando                             | Descripción                                                         | Ejemplo                                                                           |
| ----------------------------------- | ------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `tar`                               | Utilidad para archivar archivos y directorios en formato `tar`      |                                                                                   |
| `tar -cf archivo.tar archivo(s)`    | Crea un archivo `tar` a partir de archivos o directorios            | `tar -cf imagenes.tar imagen.jpg imagen.png`<br>`tar -cf Documents.tar Documents` |
| `tar -xf archivo.tar [archivos(s)]` | Extrae todos los archivos (o los especificados) de un archivo `tar` | `tar -xf Documents.tar`<br>`tar -xf imagenes.tar imagen.jpg`                      |
| `tar -xf archivo.tar -C directorio` | Extrae un archivo `tar` en un directorio específico                 | `tar -xf imagenes.tar -C imagenes`                                                |
| `tar -tf archivo.tar`               | Lista los archivos de un archivo `tar`                              | `tar -tf imagenes.tar`                                                            |

## Archivado y compresión

### Archivado y compresión con tar

> [!IMPORTANT]
>
> Con el comando `tar` puedes crear un archivo `tar` y, a su vez, comprimirlo
> haciendo uso de las siguientes opciones:
>
> - `-a --auto-compress`: Usa el sufijo del archivo para determinar el programa
>   de compresión
> - `-j --bzip2`: Comprime el archivo usando `bzip2`
> - `-J --xz --lzma`: Comprime el archivo usando `xz`
> - `-z --gzip`: Comprime el archivo usando `gzip`
>
> En la siguiente tabla, incluimos comandos que usan `gzip` para la compresión
> de archivos `tar`. Si requieres utilizar otro programa de compresión, puedes
> sustituir la opción `-z` por alguna de las opciones previas (e.g., `-a`, `-j`,
> `-J`)

| Comando                                | Descripción                                                            | Ejemplo                                                                                   |
| -------------------------------------- | ---------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `tar`                                  | Utilidad para archivar archivos y directorios en formato `tar`         |                                                                                           |
| `tar -czf archivo.tar.gz archivos(s)`  | Crea un archivo `tar` y lo comprime usando `gzip`                      | `tar -czf tareas.tar.gz tarea-1.docx tarea-2.docx`<br>`tar -czf proyecto.tar.gz proyecto` |
| `tar -xzf archivo.tar.gz [archivo(s)]` | Extrae todos los archivos (o los especificados) de un archivo `tar.gz` | `tar -xzf proyecto.tar.gz`<br>`tar -xzf tareas.tar.gz tarea-2.docx`                       |
| `tar -xzf archivo.tar -C directorio`   | Extrae un archivo `tar.gz` en un directorio específico                 | `tar -xzf tareas.tar.gz -C tareas`                                                        |
| `tar -tzf archivo.tar.gz`              | Lista los archivos de un archivo `tar.gz`                              | `tar -tzf tareas.tar.gz`                                                                  |

### Archivado y compresión con zip

| Comando          | Descripción                                         | Ejemplo                               |
| ---------------- | --------------------------------------------------- | ------------------------------------- |
| `zip archivo(s)` | Comprime un archivo/directorio con el formato `zip` | `zip consultas.zip doc1.txt doc2.txt` |
| `unzip`          | Descomprime un archivo `zip`                        | `unzip consultas.zip`                 |
