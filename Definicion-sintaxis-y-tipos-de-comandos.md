<!-- @format -->

# Definición, sintaxis y tipos de comandos

## Qué es un comando

Un **comando** en un _instrucción_ que enviamos a través de la _terminal_ hacia
la _shell_ para que el ordenador realice cierta acción.

El _comando_ puede estar acompañado de _opciones_, _parámetros_ y otros
elementos.

## Sintaxis de un comando

La sintaxis de un _comando_ puede variar según el tipo y su función, sin embargo
existe una _sintaxis básica_ que todos, sino la mayoría de los comandos
comparten:

```shell
Comando [opciones] [argumentos]
```

> [!NOTE]
>
> Existen comandos que permiten escribir los _argumentos_ antes de las
> _opciones_

1. **Nombre del comando:** La primera parte de un comando es el _nombre del
   comando_ a ejecutar

2. **Opciones:** Puedes incluir _opciones_ para modificar el comportamiento del
   comando.
   1. **Cortas:** Letra de la _flag_. Le precede un guión medio `-`. Puedes
      incluir varias opciones juntando las letras. Por ejemplo:

      ```bash
      ls -a -l
      ls -al
      ```

   2. **Largas:** Nombre descriptivo de la _flag_. Le precede dos guiones medios
      `--`. Por ejemplo:

      ```bash
      ls --all --long
      ```

3. **Argumentos:** Dato de entrada sobre los que actúa el comando. Por ejemplo:

   ```bash
   cat main.c
   ```

Un ejemplo de un comando con argumentos y banderas es el siguiente:

```bash
rm -ri archivos
```

## El comando type y los tipos de comandos

El comando `type` es un comando que, dado el nombre de un comando, devuelve
información sobre el comando para determinar qué tipo de comando es. Existen
cuatro tipos de comandos:

- **Ejecutables:** Programas compilados o interpretados. Se encuentran
  típicamente en el directorio `/bin` o `/usr/bin/`. Por ejemplo:
  - **Programa compilado:** Archivo binario generado al compilar un código,
    capaz de ser ejecutado.

  - **Programa interpretado:** Scripts de programas escritos en lenguajes
    interpretados (e.g., shell, Perl, Python, Ruby).

  ```bash
  mkdir folder1
  ```

  Al usar el comando `type` indica la ruta en dónde se encuentra el programa, lo
  cual implícitamente indica que es un o un script o un programa compilado.

  ```bash
  type mkdir
  ```

  ```text
  mkdir is /usr/bin/mkdir
  ```

- **Función de shell:** Función establecida por el usuario durante la sesión
  (temporalmente) o a través de los archivos de configuración de la _shell_
  (permanentemente). Por ejemplo, creando la siguiente función:

  ```bash
  function myfunc() {
      echo "Hola, soy una función de shell."
  }
  ```

  La salida del comando `type` indicaría que es una función:

  ```bash
  type myfunc
  ```

  ```text
  myfunc is a function
  myfunc ()
  {
  echo "Hola, soy una función de shell."
  }
  ```

- **Alias:** Un comando que, al ser creado, establece un nombre alternativo para
  un comando existente. Esencialmente, crea un sinónimo para el comando
  original. Por ejemplo, creando el siguiente alias:

  ```bash
  alias la="ls -A"
  ```

  Al usar `type`, indica que `ll` es un alias del comando `ls -l`.

  ```bash
  type la
  ```

  ```text
  la is aliased to 'ls -A'
  ```

  > [!NOTE]
  >
  > Cabe destacar que puedes crear alias con comillas simples `'` o comillas
  > dobles `"`

- **Comando de utilidad del shell:** Una función o comando predeterminado que
  está integrado en la _shell_. Por ejemplo:

  ```bash
  cd /home/user/Documents
  ```

  Al usar el comando `type` indica que es una utilidad integrada en la _shell_.

  ```bash
  type cd
  ```

  ```text
  cd is a shell builtin
  ```

## Alias y funciones persistentes

Al crear un alias o una función en la terminal, esta solo es válida durante la
sesión de la terminal, es decir, es temporal. Para asegurarnos de que estas sean
permanentes, es necesario declararlos en los archivos de configuración de la
shell tal como `.bashrc` y `.zshrc`. Por ejemplo:

```bash
...
# Aliases
alias ll='ls -l'
alias la='ls -A'
alias l='ls -CF'

# Functions
hello_user() {
    if [ "$#" -eq 1 ]; then
        local user=$1
        echo "hello, $user"
    elif [ "$#" -eq 0 ]; then
        echo "No argument provided."
    else
        echo "Too many arguments provided."
    fi
}
```

## Referencias

- Trailhead (s.f.). _Explore la estructura de comandos y la navegación_.
  Recuperado el 07 de diciembre de 2023 de
  <https://trailhead.salesforce.com/es-MX/content/learn/modules/cli-basics/cli-2>

- UofABioinformaticsHub (s.f.). _Linux Command Structure_. Recuperado el 07 de
  diciembre de 2023 de
  <https://uofabioinformaticshub.github.io/BASH-Intro/notes/extra_command_syntax.html>

- Devars E. (s.f.). _Cómo configurar variables de entorno_. Recuperado el 07 de
  diciembre de 2023 de
  <https://platzi.com/new-home/clases/2292-terminal/37350-variables-de-entorno/>
