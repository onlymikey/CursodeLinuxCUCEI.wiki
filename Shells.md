<!-- @format -->

# Shells

La **shell** es un programa que provee una interfaz de usuario que permite
interactuar con el SO para la realización de tareas (e.g., trabajar con
archivos, reproducir música, navegar por internet).

La **shell** es la encargada de convertir los comandos introducidos, a través de
la terminal, en instrucciones con las que el computador pueda trabajar, para
conseguir una respuesta y proporcionarsela al usuario a través de la terminal.

## Shells en Linux y macOS

### Predeterminadas

- **BASH (Bourne Again Shell):** BASH es el shell predeterminado en la mayoría
  de sistemas Unix, incluyendo Linux y macOS. Ofrece una amplia gama de
  características y es ampliamente utilizado.

  <div align="center">
    <figure>
      <img
        src="./img/ubuntu-terminal.webp"
        alt="BASH"
      >
      <figcaption>Fig. 1: BASH</figcaption>
    </figure>
  </div>

- **Zsh (Z shell):** Zsh es otro shell popular que mejora y amplía las
  características de BASH. Es conocido por su potencia y flexibilidad.

### Alternativas

- **PowerShell Core:** Es una versión multiplataforma de PowerShell que se
  ejecuta en SO's como Windows, Linux y macOS.

- **Fish Shell:** Es un shell que se centra en la facilidad de uso y la
  interactividad.

- **Ksh (Korn Shell):** Ofrece características combinadas de shells como Bash y
  Csh. Es utilizado en algunos entornos empresariales.

- **Csh (C Shell):** Un shell que proporciona una sintaxis diferente y algunas
  características adicionales.

- **Tcsh:** Es una versión mejorada de Csh y se utiliza en algunos entornos,
  especialmente por usuarios que prefieren ciertas características adicionales,
  como la capacidad de autocompletar utilizando la tecla Tab.

## Shells en Windows

- **CMD (Command Prompt) o Símbolo del Sistema:** CMD es el terminal
  predeterminado en versiones antiguas de Windows. Aunque ha sido superado en
  funcionalidad por PowerShell, todavía está presente por razones de
  compatibilidad.

  <div align="center">
    <figure>
      <img
        src="./img/cmd.webp"
        alt="CMD"
      >
      <figcaption>Fig. 2: CMD</figcaption>
    </figure>
  </div>

- **PowerShell:** El shell más avanzado y potente en el entorno Windows.
  Proporciona capacidades de scripting y administración del sistema más amplias
  que CMD. Es compatible con todos, sino la mayoría de los comandos de **CMD**.
  Además, **PowerShell** admite ciertos comandos de **Bash**.

  <div align="center">
    <figure>
      <img
        src="./img/pwsh.webp"
        alt="CMD"
      >
      <figcaption>Fig. 3: PowerShell</figcaption>
    </figure>
  </div>

### Versiones de PowerShell

- **_Windows PowerShell_ (Powershell 5.1):** Versión que viene instalada por
  defecto en _Windows 10_ y _Windows 11_ debido a su estabilidad.

- **PowerShell Core (PowerShell 6.0):** Diseñado para ser compatible con
  Windows, Linux y macOS. Continuó evolucionando, y la última versión estable es
  PowerShell 7.x, que es compatible con múltiples plataformas.

- **PowerShell (PowerShell 7.0 y posteriores):** A partir de la versión 7.0,
  Microsoft cambió el nombre de PowerShell Core a simplemente PowerShell para
  reflejar la compatibilidad y la igualdad de características en todas las
  plataformas.

> [!IMPORTANT]
>
> Debido a las deficiencias de CMD, Microsoft convirtió a **PowerShell** en su
> terminal predeterminado en Windows. A pesar de esto, Microsoft no ha removido
> **CMD** de Windows ya que diversos programas antiguos dependen de él para su
> correcto funcionamiento. No obstante, se recomienda utilizar **PowerShell** en
> lugar de **CMD** siempre que sea posible.

### Alternativas

- **WSL (Windows Subsystem for Linux):** No es un shell por sí mismo, pero
  proporciona acceso a varios shells de Linux, como Bash, dentro de un entorno
  Windows.

  <div align="center">
    <figure>
      <img
        src="./img/wsl.webp"
        alt="CMD"
      >
      <figcaption>Fig. 4: WSL</figcaption>
    </figure>
  </div>

- **Git Bash:** Proporciona una interfaz de línea de comandos para Git, y
  también incluye un entorno Bash que permite ejecutar comandos Bash y utilizar
  herramientas de Unix en Windows.

  <div align="center">
    <figure>
      <img
        src="./img/git-bash.webp"
        alt="Git Bash"
      >
      <figcaption>Fig. 5: Git Bash</figcaption>
    </figure>
  </div>

- **Cygwin:** Proporciona un entorno similar al de Unix en Windows, incluyendo
  un shell Bash.

  <div align="center">
    <figure>
      <img
        src="./img/cygwin.webp"
        alt="Cygwin"
      >
      <figcaption>Fig. 6: Cygwin</figcaption>
    </figure>
  </div>

- **Fish Shell:** Es un shell que se centra en la facilidad de uso y la
  interactividad.

<div style="page-break-after: always;"></div>

## Referencias

- Contando Bits (marzo 09, 2021). _Descubre Qué es la SHELL de LINUX y BASH
  (Terminal) en 5 Minutos!!. 🐧_. Recuperado el 04 de diciembre de 2023 de
  <https://www.youtube.com/watch?v=YUCXzp8n93U>

- ThioJoe (julio 25, 2020). _Windows Powershell vs Command Prompt: What's The
  Difference Anyway?_. Recuperado el 04 de diciembre de 2023 de
  <https://www.youtube.com/watch?v=H0gwnFV_SFs>

- TioJoe (septiembre 07, 2022). _Windows PowerShell vs PowerShell Core - What Is
  It?_. Recuperado el 04 de diciembre de 2023 de
  <https://www.youtube.com/watch?v=PqHfuaF2EiY>

- Microsoft (junio 28, 2023). _What is PowerShell?_. Recuperado el 04 de
  diciembre de 2023 de
  <https://learn.microsoft.com/en-us/powershell/scripting/overview?view=powershell-7.4>

- Microsoft (noviembre 06, 2023). What is Windows PowerShell? Recuperado el 04
  de diciembre de 2023 de
  <https://learn.microsoft.com/en-us/powershell/scripting/windows-powershell/overview?view=powershell-7.4>

- DavidOchoBits (marzo 25, 2019) _Las 5 mejores shell para GNU/Linux_.
  Recuperado el 04 de diciembre de 2023 de
  <https://www.ochobitshacenunbyte.com/2019/03/25/las-5-mejores-shell-para-gnu-linux/>

- Mcfarlin T. (mayo 01, 2018) _A Quick Guide to Shells in macOS_. Recuperado el
  04 de diciembre de 2023 de <https://tommcfarlin.com/shells-in-macos/>
