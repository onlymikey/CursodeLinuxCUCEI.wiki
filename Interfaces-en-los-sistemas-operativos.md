<!-- @format -->

# Interfaces de usuario en los sistemas operativos

En los SOs, una **interfaz de usuario** es simplemente un conjunto de programas
que permiten a un usuario interactuar y comunicarse con una computadora.

## Tipos de interfaces

### GUI

La **GUI (Graphic User Interface) o Interfaz gráfica** es una interfaz basada en
elementos visuales tales como ventanas, iconos, botones, menús, cursores, etc.,
con los que el usuario interactúa para realizar tareas de manera visual e
intuitiva.

<div align="center">
  <figure>
    <img
      src="./img/ubuntu-desktop.webp"
      alt="Escritorio de Ubuntu"
    >
    <figcaption>Fig. 1: Escritorio de Ubuntu</figcaption>
  </figure>
</div>

> [!NOTE]
>
> Existen algunos programas con interfaz gráfica que internamente funcionan con
> comandos que se le envían a una _shell_

### CLI

La **CLI (Command Line Interface), Línea de Comandos o Intérprete de Comandos**
es una interfaz basada en texto en la que se escriben _comandos_ o
_instrucciones_ a una _shell_ para que los interprete y regrese una resultado,
una respuesta.

Aunque requiere el uso de texto, la **CLI** puede ser más eficiente para
usuarios avanzados, principalmente porque permite ejecutar _scripts_ para la
_automatización de tareas_ (_shell scripting_).

#### Tipos de terminales

- **Terminal**: Dispositivo electrónico utilizado para mandar comandos (input)
  al mainframe y visualizar los resultados (output).
  - **Teletipo (tty)**: Tipo de terminal en la que los comandos se introducían a
    través de una especie de máquina de escribir. El comando es escrito en papel
    y a continuación el resultado es impreso.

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

- **Terminal virtual o emulador de terminal:** Terminal integrada en el SO,
  aparece cuando no hay interfaz gráfica.

  <div align="center">
    <figure>
      <img
        src="./img/os-terminal.webp"
        alt="Terminal virtual"
      >
      <figcaption>Fig. 4: Terminal virtual</figcaption>
    </figure>
  </div>

- **Pseudoterminal**: Terminal proporcionada a través de una aplicación de
  interfaz gráfica.

  <div align="center">
    <figure>
      <img
        src="./img/ubuntu-terminal.webp"
        alt="Terminal de Ubuntu"
      >
      <figcaption>Fig. 5: Terminal de Ubuntu</figcaption>
    </figure>
  </div>

> [!NOTE]
>
> En la actualidad utilizamos los términos **CLI**, **terminal** y **consola**
> para referirnos a la **terminal virtual**, o a la **pseudoterminal**. De ahora
> en adelante los utilizaremos de esta manera.

## Referencias

- Manz (s.f.). _¿Qué es una terminal?_. Recuperado el 04 de diciembre de 2023 de
  <https://terminaldelinux.com/terminal/introduccion/que-es-terminal/>

- Commit That Line (octubre 11, 2021). _LA TERMINAL: ¿Qué es y para qué sirve?
  \| Introducción a la terminal Ep. 1_. \[Archivo de video\]. Youtube.
  <https://www.youtube.com/watch?v=3xQRR3iNqDQ>

- IONOS (enero 28, 2021). _¿Qué es una interfaz gráfica de usuario (GUI)?_.
  Recuperado el 04 de diciembre de 2023 de
  <https://www.ionos.mx/digitalguide/paginas-web/desarrollo-web/que-es-una-gui/>

- eminwux (abril 29, 2025). _La Transmutación de la Terminal: De la Teletipo al
  Kernel Linux_. \[Archivo de video\]. Youtube.
  <https://www.youtube.com/watch?v=xD8p3PNhChE>
