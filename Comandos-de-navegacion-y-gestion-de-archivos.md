<!-- @format -->

# Comandos de navegación y gestión de archivos

## Navegación de archivos

### Desplazamiento

| Comando       | Descripción                                                                    |
| ------------- | ------------------------------------------------------------------------------ |
| `pwd`         | Muestra la ruta completa del directorio actual de trabajo (cwd)                |
| `cd` o `cd ~` | Te posisiona en el directorio home del usuario actual                          |
| `cd dir`      | Te posisiona en el directorio especificado                                     |
| `cd -`        | Te posisiona en el directorio previo al cwd, es decir, antes de moverte al cwd |
| `cd ..`       | Te posisiona en el directorio padre del directorio actual                      |

### Listado de archivos

| Comando   | Descripción                                                                           |
| --------- | ------------------------------------------------------------------------------------- |
| `ls`      | Lista los archivos y directorios del directorio actual (o especificado)               |
| `ls -l`   | Lista los archivos y directorios en _long (table) format_                             |
| `ls -ld`  | Lista la información del directorio actual (o especificado)                           |
| `ls -a`   | Lista todos los archivos y directorios, incluyendo los ocultos                        |
| `ls -A`   | Lista lo mismo que `ls -a` exceptuando a cwd (`.`) y al directorio padre (`..`)       |
| `ls -la`  | Lista `ls -a` en _long (table) format_                                                |
| `ls -lA`  | Lista `ls -A` en _long (table) format_                                                |
| `ls -lh`  | Lista `ls -l` mostrando el tamaño (_size_) de los archivos en _human readable format_ |
| `ls -lt`  | Lista `ls -l` ordenado de la fecha de modificación más reciente a la menos reciente   |
| `ls -r`   | Lista los archivos en el orden contrario al original                                  |
| `ls -lSr` | Lista `ls -l` ordenado del más pequeño al más grande en tamaño (_size_)               |
| `ls -lR`  | Lista los archivos de todos los directorios recursivamente                            |

| Comando       | Descripción                                                                                 |
| ------------- | ------------------------------------------------------------------------------------------- |
| `tree`        | Genera un árbol del sistema de archivos empezando por el directorio actual (o específicado) |
| `tree -d`     | Aplica `tree` mostrando solo los directorios                                                |
| `tree -L num` | Aplica `tree` mostrando el árbol hasta cierto nivel (subdirectorio)                         |
| `tree -a`     | Muestra adicionalmente los archivos ocultos                                                 |

### Muestreo de contenido de archivos

| Comando                  | Descripción                                                                                | Ejemplo                         |
| ------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------- |
| `head archivo...`        | Imprime las primeras 10 líneas de un archivo                                               | `head nota.md`                  |
| `head -n num archivo...` | Imprime las primeras `num archivo...` líneas de un archivo                                 | `head -n 5 archivo.txt`         |
| `tail archivo...`        | Imprime las últimas 10 líneas de un archivo. Usa `-n` para especificar el número de líneas | `tail log.txt`                  |
| `tail -n num archivo...` | Imprime las últimas `num archivo...` líneas de un archivo                                  | `tail -n 20 archivo.log`        |
| `more archivo...`        | Imprime el contenido de un archivo página por página                                       | `more log`                      |
| `less archivo`           | Similar a `more`, pero con funcionalidad extra (e.g., búsqueda interactiva)                | `less main.c`                   |
| `cat archivo...`         | Concatena el contenido de archivos y lo imprime                                            | `cat archivo1.txt archivo2.txt` |
| `tac archivo...`         | Similar a `cat`, pero imprime el contenido en orden inverso                                | `tac archivo.txt`               |

### Muestro de información sobre archivos

| Comando  | Descripción                                                                                         |
| -------- | --------------------------------------------------------------------------------------------------- |
| `file`   | Muestra información (referente al tipo de archivo) del archivo especificado                         |
| `stat`   | Muestra estadísticas de un archivo (e.g., fecha de modificación, tamaño, etc.)                      |
| `du`     | Muestra el uso de espacio de archivos y directorios                                                 |
| `du`     | Muestra el espacio en kb que ocupa un archivo o un directorio (recursivamente)                      |
| `du -h`  | Muestra el espacio que ocupa un archivo o un directorio (recursivamente) en _human readable format_ |
| `du -s`  | Muestra el espacio en kb que ocupa un archivo o un directorio (en total)                            |
| `du -hs` | Muestra el espacio en kb que ocupa un archivo o un directorio (en total) en _human readable format_ |

## Manipulación de archivos

> [!TIP]
>
> Al trabajar con archivos en Linux, se recomienda trabajar con archivos que no
> incluyan espacios o caracteres especiales como metacaracteres (`\*?[]{}|()^$`)
> u otros caracteres especiales como `#$@!~`, entre otros
>
> Esto ayudará a evitar problemas al utilizar comandos de Linux, debido a que
> estos caracteres están reservados para un uso específico.
>
> Si realmente requieres utilizar estos caracteres especiales, será necesario
> escaparlos (e.g. `Actividad\ \(1\).docx`) o escribirlos entre comillas simples
> o dobles (e.g., `'Actividad (1).docx'`)

| Comando                             | Descripción                                                                                                                                   |
| ----------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `touch archivo(s)`                  | Crea un archivo vacío si no existe, en caso contrario, cambia el _timestamp_ del archivo a la hora actual                                     |
| `mkdir directorio(s)`               | Crea una directorio vacío                                                                                                                     |
| `mkdir -p jerarquia/de/directorios` | Crea una jerarquía de directorios. Crea los directorios padres que sean necesarios si no existen                                              |
| `cp archivo-fuente archivo-destino` | Copia uno o más archivos a una ruta destino                                                                                                   |
| `cp -r dir-fuente dir-destino`      | Copia un directorio recursivamente a un ruta destino                                                                                          |
| `mv archivo-fuente archivo-destino` | Mueve un archivo o directorio en la ruta especificada. También es utilizado para renombrar archivos y directorios                             |
| `rm archivo(s)`                     | Elimina archivos permanentemente                                                                                                              |
| `rm -i archivo(s)`                  | Elimina archivos interactivamente, es decir, te permite escoger cuáles eliminar                                                               |
| `rm -r directorio(s)`               | Elimina directorios recursivamente. Utilizado para eliminar directorios con archivos                                                          |
| `rm -f archivo(s)`                  | Elimina archivos, ignorando los archivos u opciones no existentes                                                                             |
| `rm -ri directorio(s)`              | Elimina directorios de manera recursiva e interactiva. Usado para escoger qué archivos eliminar dentro de un directorio                       |
| `rm -rf directorio(s)`              | Elimina directorios de manera recursiva. Ignora los directorios y opciones no existentes                                                      |
| `rmdir directorio(s)`               | Elimina los directorios                                                                                                                       |
| `ln fuente destino`                 | Crea un enlace fuerte de un archivo. Un enlace fuerte es un archivo que apunta hacia los mismos datos (o inode) de otro archivo               |
| `ln -s fuente destino`              | Crea un enlace símbolico de un archivo o directorio. Un enlace símbolico esun archivo que apunta a otro archivo (similar a un acceso directo) |

## Referencias

- Deyimar A. (noviembre 21, 2024). _Los 40 comandos de Linux más populares e
  imprescindibles_. Consultado el 04 de diciembre de 2023 de
  <https://www.hostinger.mx/tutoriales/linux-comandos>

- Geeksforgeeks (julio 12, 2024). _ZIP command in Linux with examples_.
  Consultado el 08 de diciembre de 2024 de
  <https://www.geeksforgeeks.org/zip-command-in-linux-with-examples/>

- GoalKicker (s.f.) _Linux Notes for Professionals_.
  <https://goalkicker.com/LinuxBook>
