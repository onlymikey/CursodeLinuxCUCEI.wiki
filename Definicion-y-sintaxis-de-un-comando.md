<!-- @format -->

# Definición y sintaxis de un comando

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

## Referencias

- Trailhead (s.f.). _Explore la estructura de comandos y la navegación_.
  Recuperado el 07 de diciembre de 2023 de
  <https://trailhead.salesforce.com/es-MX/content/learn/modules/cli-basics/cli-2>

- UofABioinformaticsHub (s.f.). _Linux Command Structure_. Recuperado el 07 de
  diciembre de 2023 de
  <https://uofabioinformaticshub.github.io/BASH-Intro/notes/extra_command_syntax.html>
