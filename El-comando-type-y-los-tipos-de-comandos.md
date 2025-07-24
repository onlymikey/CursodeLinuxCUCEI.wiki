<!-- @format -->

# El comando type y los tipos de comandos

El comando `type` es un comando que, dado el nombre de un comando, devuelve
información sobre el comando para determinar qué tipo de comando es. Existen
cuatro tipos de comandos:

- **Ejecutables:** Programas compilados o interpretados. Se encuentran
  típicamente en el directorio `/bin` o `/usr/bin/`. Por ejemplo:
  - **Programa compilado:** Archivo binario generado al compilar un código,
    capaz de ser ejecutado.

  - **Programa interpretado:** Scripts de programas escritos en lenguajes
    interpretados (e.g., shell, Perl, Python, Ruby).

  ```console
  admin@server:~$ mkdir folder1
  ```

  Al usar el comando `type` indica la ruta en dónde se encuentra el programa, lo
  cual implícitamente indica que es un o un script o un programa compilado.

  ```console
  admin@server:~$ type mkdir
  mkdir is /usr/bin/mkdir
  ```

- **Función de shell:** Función establecida por el usuario durante la sesión
  (temporalmente) o a través de los archivos de configuración de la _shell_
  (permanentemente). Por ejemplo, creando la siguiente función:

  ```console
  admin@server:~$ myfunc() {
      echo "Hola, soy una función de shell."
  }
  ```

  La salida del comando `type` indicaría que es una función:

  ```console
  admin@server:~$ type myfunc
  myfunc is a function
  myfunc ()
  {
      echo "Hola, soy una función de shell."
  }
  ```

- **Alias:** Un comando que, al ser creado, establece un nombre alternativo para
  un comando existente. Esencialmente, crea un sinónimo para el comando
  original. Por ejemplo, creando el siguiente alias:

  ```console
  admin@server:~$ alias la="ls -A"
  ```

  Al usar `type`, indica que `ll` es un alias del comando `ls -l`.

  ```console
  admin@server:~$ type la
  la is aliased to 'ls -A'
  ```

  > [!NOTE]
  >
  > Cabe destacar que puedes crear alias con comillas simples `'` o comillas
  > dobles `"`

- **Comando de utilidad del shell:** Una función o comando predeterminado que
  está integrado en la _shell_. Por ejemplo:

  ```console
  admin@server:~$ cd /home/admin/Documents
  ```

  Al usar el comando `type` indica que es una utilidad integrada en la _shell_.

  ```console
  admin@server:~$ type cd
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

- Devars E. (s.f.). _Cómo configurar variables de entorno_. Recuperado el 07 de
  diciembre de 2023 de
  <https://platzi.com/new-home/clases/2292-terminal/37350-variables-de-entorno/>
