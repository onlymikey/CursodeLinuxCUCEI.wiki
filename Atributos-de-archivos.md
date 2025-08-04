<!-- @format -->

# Atributos de archivos

## Tipos de archivos

Antes de discutir, qué son los _atributos de archivos_, hablaremos un poco
acerca sobre los tipos de archivos.

En Linux y UNIX, **todo es un archivo**: archivos normales, directorios,
terminales, dispositivos de almacenamiento (e.g., HDD, SSD, USB) periféricos
(e.g., mouses, teclados, impresoras), etc.

A continuación se muestra una tabla con los diferentes _tipos de archivos_:

| Atributo | Tipo de Archivo              | Descripción                                                                                                                                                                      |
| :------: | ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|    -     | Archivo regular              |                                                                                                                                                                                  |
|    d     | Directorio                   | Contiene archivos y otros directorios dentro de él (lógicamente)                                                                                                                 |
|    l     | Link simbólico               | Apunta (hace referencia) a otro archivo o directorio. Nótese que el _modo de archivo_ siempre es `rwxrwxrwx`. Los atributos reales del archivo son los del archivo al que apunta |
|    c     | Archivo especial de caracter | Archivos que manejan datos como un stream de bytes, tal como una terminal o `/dev/null`                                                                                          |
|    s     | Socket                       | Archivos usados para la comunicación de redes entre procesos                                                                                                                     |
|    p     | Tubería nombrada             | Representa archivos FIFO, usados para la comunicación entre procesos                                                                                                             |
|    b     | Archivo de bloque especial   | Archivos que manejan información en bloques, como discos duros o unidades USB. Se encuentran ubicados en `/dev`                                                                  |

## Qué son los atributos de archivos

En Linux por defecto se utiliza el _sistema de archivos_ **ext4** y, en
distribuciones antiguas, el **ext3**. Estos sistemas de archivos implementan los
_atributos de archivo_ a todos los archivos sin importar su tipo.

Para visualizar los _atributos de un archivo_, podemos utilizar el comando
`ls -l`:

```console
admin@server:~$ touch main.c
admin@server:~$ ls -l main.c
total 0
-rw-r--r-- 1 admin admin 0 Jul  8 07:21 main.c
```

Los primeros diez caracteres del archivo (`-rw-r--r--`) representan los
**atributos del archivo**, siendo el primer carácter el **tipo de archivo** `-`
y los siguientes nueve caracteres (`rw-r--r--`) el **modo del archivo**
(permisos del archivo).

## Modo del archivo (permisos del archivo)

Los **permisos de archivos** son permisos que se le asigna (automáticamente o
manualmente) a un archivo. Un archivo puede tener permisos de **lectura
(read)**, **escritura (write)**, y **ejecución (execution)** representados como
**rwx**.

Un archivo puede tener

- **Owner**
- **Grupos**
- **Otros**

## Visualizando los atributos de un archivo

```console
admin@server:~$ touch main.c
admin@server:~$ ls -l main.c
total 0
-rw-r--r-- 1 admin admin 0 Jul  8 07:21 main.c
```

Donde:

- El primer carácter representa el tipo de archivo. En este caso `-`, el cual
  indica que un archivo normal

- Los siguientes tres caracteres indican los permisos del propietario. En este
  caso `rwx` indica que tiene permisos de lectura (r), escritura (w), y
  ejecución (x)

- Los siguientes tres caracteres indican los permisos de otros. En este caso
  `r--` indica que tienen únicamente permisos de lectura (r).

- Después tenemos 1

- Luego tenemos al propietario del archivo. En este caso el usuario `admin`

- Enseguida tenemos al grupo propietario del archivo. En este caso el grupo
  `admin`

- Después tenemos 0

- Luego tenemos las siguientes tres palabras que hacen referencia a la fecha de
  creación. En este caso `Jul 8`

- Enseguida tenemos la hora de creación. En este caso `00:40`

- Por último tenemos el nombre del archivo. En este caso `main.c`

# Gestión de Usuarios

| Comando    | Descripción                                                       | Argumento          | Ejemplo                     |
| ---------- | ----------------------------------------------------------------- | ------------------ | --------------------------- |
| `useradd`  | Crea un nuevo usuario                                             | Nombre de usuario  | `useradd usuario1`          |
| `groupadd` | Crea un nuevo grupo                                               | Nombre de grupo    | `groupadd contadores`       |
| `usermod`  | Modifica la configuración de un usuario                           | Opciones y usuario | `usermod -aG sudo usuario1` |
| `userdel`  | Elimina un usuario (opción `-r` para eliminar su directorio home) | Nombre de usuario  | `userdel -r usuario1`       |
| `groupdel` | Elimina un grupo                                                  | Nombre de grupo    | `groupdel contadores`       |

<div style="page-break-after: always;"></div>

---

## Referencias

- Platzi (s.f.). _Command Line Cheat Sheet_. Consultado el 04 de diciembre de
  2023 de
- <https://static.platzi.com/media/public/uploads/command-line-cheat-sheet_93c5cbb9-8acf-423e-a92e-351a461f15ae.pdf>

- [Imran Afzal](https://www.udemy.com/course/complete-linux-training-course-to-get-your-dream-it-job/#instructor-1)
  (s.f) _Linux File Types_. Complete Linux Training Course to Get Your Dream IT
  Job 2024. Consultado el 08 de diciembre de 2024 de
  <https://www.udemy.com/course/complete-linux-training-course-to-get-your-dream-it-job/learn/lecture/10173348>

- [Imran Afzal](https://www.udemy.com/course/complete-linux-training-course-to-get-your-dream-it-job/#instructor-1)
  (s.f) _User Account Management (useradd, groupadd, usermod, userdel,
  groupdel)_. Complete Linux Training Course to Get Your Dream IT Job 2024.
  Consultado el 08 de diciembre de 2024 de
  <https://www.udemy.com/course/complete-linux-training-course-to-get-your-dream-it-job/learn/lecture/9165636>
