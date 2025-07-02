<!-- @format -->

# Historia de Linux

## Antecedentes de Linux

### Los sistemas mainframes

Los **sistemas mainframes** fueron aquellas computadoras gigantes y costosas
utilizadas principalmente por las compañías. En un principio las _mainframes_
solo tenían soporte para solo un usuario, para solo una terminal.

<div align="center">
  <figure>
    <img
      src="./img/mainframe.webp"
      alt="Mainframe"
    >
    <figcaption>Fig. 1: Mainframe</figcaption>
  </figure>
</div>

La **terminal** es un dispositivo electrónico utilizado para mandar comandos
(input) al mainframe y visualizar los resultados (output). Existen dos tipos de
terminal:

- **Teletipo (tty)**: Tipo de terminal en la que los comandos se introducían a
  través de una especie de máquina de escribir. El comando es escrito en papel y
  a continuación el resultado es impreso.

  <div align="center">
    <figure>
      <img
        src="./img/tty.webp"
        alt="Teletipo"
      >
      <figcaption>Fig. 2: Teletipo</figcaption>
    </figure>
  </div>

- **Terminal de video (vt)**: Tipo de terminal en la que los comandos se
  introducían a través de un teclado. Tanto el comando como el resultado se
  visualizan en una pantalla.

  <div align="center">
    <figure>
      <img
        src="./img/vt.webp"
        alt="Terminal de video"
      >
      <figcaption>Fig. 3: Terminal de video</figcaption>
    </figure>
  </div>

### El sistema operativo Multics

En 1964 empezó a ser desarrollado el proyecto **Multics**, conocido
informalmente como **Multix**. Multics fue un sistema operativo desarrollado con
el fin de que un sistema mainframe pudiera atender peticiones de múltiples
usuarios. Sin embargo, Multix utilizaba lo que hoy se conoce como _procesamiento
por lotes_, lo cual traía consigo muchos problemas, por ejemplo, los _tiempos
muertos_.

> [!NOTE]
>
> El **procesamiento por lotes** es un método de ejecución de procesos (jobs),
> en el cual los procesos se forman y se ejecutan secuencialmente (a través de
> una cola).

### El Proyecto UNIX

**UNIX** fue un proyecto desarrollado en los laboratorios AT&T bell en los 70s.
Fue iniciado por **Ken Thompson** en 1969. UNIX planteaba ser un sistema que
permitiese ejecutar tareas de forma concurrente en las computadoras.

> [!NOTE]
>
> La **concurrencia** es un método de ejecución de procesos el cual intercala la
> ejecución de los procesos existentes.

Para las primeras versiones de UNIX, era necesario portearlo para las diferentes
arquitecturas. Sin embargo, con la llegada del lenguaje de programación C y con
el pasar del tiempo, **Ken Thompson** y **Dennis Ritchie** fueron capaz de
desarrollar un UNIX portable.

  <div align="center">
    <figure>
      <img
        src="./img/ken-thompson_dennis-ritchie.webp"
        alt="Ken Thompson y Dennis Ritchie"
      >
      <figcaption>Fig. 4: Ken Thompson y Dennis Ritchie</figcaption>
    </figure>
  </div>

#### Innovaciones de UNIX

El SO **UNIX** trajo una serie de características que fueron un pilar
fundamental para el desarrollo de SO's, entre ellas se encuentran:

- **Usuario root**:
  - uid: 0
  - gid: 0

- **Fork**: Función que permitió la gestión de procesos _multitasking_.
  Implementó un sistema de procesos jerárquico.

- **Sistema de archivos jerárquico**: Dónde el sistema parte de la raíz y tiene
  una serie de carpetas con un propósito específico.

- **La forma de interactuar con la terminal**
  - Capacidad de utilizar la salida de un comando como la entrada de otro
    comando.

- **Filosofía de diseño**:
  - Todo es un archivo
  - Haz una cosa y hazla bien

> [!NOTE]
>
> Los SO's operativos que adoptan todos los requisitos de las especificaciones
> de UNIX, se les denomina sistemas UNIX-like y aquellas que han sido
> certificadas por el **Open Group** se les considera un sistema UNIX. Linux es
> un sistema UNIX-like.

## Orígenes de Linux

### El Proyecto GNU

El proyecto **GNU (GNU's Not UNIX)** fue iniciado por **Richard Stallman** en
1983 con el objetivo de desarrollar un SO basado en UNIX, completamente libre y
de código abierto denominado GNU.

<div align="center">
  <figure>
    <img
      src="./img/GNU-project.webp"
      alt="Proyecto GNU"
    >
    <figcaption>Fig. 5: Proyecto GNU</figcaption>
  </figure>
</div>

<div align="center">
  <figure>
    <img
      src="./img/richard-stallman.webp"
      alt="Richard Stallman"
    >
    <figcaption>Fig. 6: Richard Stallman</figcaption>
  </figure>
</div>

El proyecto **GNU** desarrolló muchas de utilidades (herramientas) esenciales
que se utilizan en los SO's modernos, tales como GCC (compilador de C/C++), Bash
(shell), Emacs (editor de texto), GDB (debugger), glibc (bibliotecas del
sistema), GRUB bootloader, etc.

Richard Stallman, había desarrollado todos los componentes del SO's, a excepción
del kernel. Como parte del desarrollo del proyecto GNU, Richard Stallman en 1990
comenzó a desarrollar el proyecto **GNU Hurd**, el cual planteaba desarrollar el
kernel del proyecto **GNU**.

### El Proyecto Linux

El filandes **Linus Torvalds** en 1991, cansado de las licencias del SO Minix
(sistema UNIX-like desarrollado con fines educativos) empezó a desarrollar, como
pasatiempo, un kernel gratuito y libre basado en UNIX. Porteó herramientas del
proyecto GNU, validando que estas funcionaban en su kernel. Por último, envío un
correo a los usuarios del foro de Minix anunciando su proyecto. Esto ayudó a
construir una comunidad interesada en estudiar y colaborar en el proyecto, lo
cual transformó su pasatiempo en uno de los proyectos de software más
importantes de la historia.

> [!NOTE]
>
> Linus originalmente nombró al proyecto Freax, sin embargo, un administrador
> del servidor donde los archivos de desarrollo estaban subidos, lo renombró
> **Linux**, una combinación de las palabras Linus y UNIX. El nombre se mantuvo

<div align="center">
  <figure>
    <img
      src="./img/linus-torvalds-nvidia.webp"
      alt="Linus Torvalds"
    >
    <figcaption>Fig. 7: Linus Torvalds</figcaption>
  </figure>
</div>

<div align="center">
  <figure>
    <img
      src="./img/linus-os-project-email.webp"
      alt="Linus Torvalds' email about is OS project"
    >
    <figcaption>
      Fig. 8: Email de Linus Torvalds anunciando su proyecto de su SO
    </figcaption>
  </figure>
</div>

> [!IMPORTANT]
>
> Este proyecto desarrolló la pieza clave que le hacia falta al proyecto GNU, el
> kernel. Este kernel se terminó llamando **Linux**.

### GNU/Linux

Del proyecto de Linux y GNU nació una familia de SO's operativos llamados
**GNU/Linux**, los cuales añaden herramientas del proyecto GNU al kernel de
Linux, para formar un SO completo. A estos sistemas operativos se les llama
distribuciones (o distros), o sabores (flavors) de Linux.

> [!NOTE]
>
> - El término "Linux" coloquialmente se refiere a los SO's GNU/Linux, pero
>   técnicamente solo es el kernel.
> - Usaremos "Linux" para referirnos a los sistemas GNU/Linux de ahora en
>   adelante.

## Referencias

- Imran Afzal (s.f.). _What is Linux?_. Complete Linux Training Course to Get
  Your Dream IT Job 2024. Recuperado el 30 de marzo de 2025 de
  <https://www.udemy.com/course/complete-linux-training-course-to-get-your-dream-it-job/learn/lecture/9176134>

- MaheshShukla1 (mayo 16, 2024). _Introduction to Linux Operating System_.
  Recuperado el 30 de marzo de 2025 de
  <https://github.com/MaheshShukla1/Linux-Basic-to-Advanced-Notes/wiki/Introduction-to-Linux-Operating-System>

- Contando Bits (abril 08, 2024). _✅ Curso de LINUX Ubuntu Básico Desde Cero
  Gratis en Español \[Completo\] 2024_. \[Archivo de video\]. Youtube.
  <https://www.youtube.com/watch?v=woLS7yc95j0&list=PLG1hKOHdoXktPkbN_sxqr1fLqDle8wnOh>

- Stallman, R. (s.f.). _The GNU Project_. Recuperado el 30 de marzo de 2025 de
  <https://www.gnu.org/gnu/thegnuproject.html>

- Linux.com (s.f.). _What is Linux?_. Recuperado el 30 de marzo de 2025 de
  <https://www.linux.com/what-is-linux/>

- Branka (febrero 17, 2024). _Linux Statistics - 2024_. Recuperado el 30 de
  marzo de 2025 de <https://truelist.co/blog/linux-statistics/>

- Google (s.f.). _More Linux distributions_ Recuperado el 28 de abril de 2024 de
  <https://www.coursera.org/learn/linux-and-sql/supplement/wJh3U/more-linux-distributions>

- eimnwux (abril 18, 2025). _Cómo UNIX Sentó las Bases de GNU/Linux_. \[Archivo
  de video\]. Youtube. <http://www.youtube.com/watch?v=R4znx49SLxA&t=2s>

- eimnwux (abril 18, 2025). _Cómo Nació GNU/Linux: Software Libre y una Chispa
  Explosiva_. \[Archivo de video\]. Youtube.
  <https://www.youtube.com/watch?v=Rch039H0SL4>

- _ELI5: What exactly GNU/Linux and what's the difference between them? What is
  GNU?_. \[Comentario en foro\].
  <https://www.reddit.com/r/linuxquestions/comments/1dcvvrx/eli5_what_exactly_gnulinux_and_whats_the/>
