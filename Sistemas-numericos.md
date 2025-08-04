<!-- @format -->

# Sistemas numéricos

Si bien en Linux no es esencial aprender sobre los sistemas numéricos, considero
importante aprender sobre ellos al momento de trabajar con archivos o texto,
especialmente en programación.

Cabe destacar que incluyo este documento para posteriormente hablar acerca de la
codificación de caracteres.

## Qué es un sistema numérico

Un **sistema numérico** es un conjunto de símbolos y reglas que se utilizan para
representar cantidades numéricas.

- **Base**: Cantidad de unidades o símbolos con los que se cuenta para formar un
  dígito

- **Numerales**: Conjunto de símbolos con los que se representan los números

- **Normas de combinación**: Conjunto de reglas para formar números. A cada
  cifra se le asocian dos propiedades:
  - **Valor intrínseco absoluto**: Valor del dígito sin importar su posición
  - **Valor posicional o relativo**: Valor del dígito dependiendo su posición

### Cómo calcular el valor relativo de un número

Para conocer el **valor relativo** de un número, podemos aplicar la siguiente
fórmula a cada dígito:

$$A \cdot B^P$$

donde:

- $A$ es el _valor absoluto_
- $B$ es la _base del sistema numérico_
- $P$ es la _posición_ (empezando desde 0 de derecha a izquierda)

### Notación matemática de los sistemas numéricos

Cuando estamos trabajando con diferentes sistemas numéricos, es posible que dos
cantidades diferentes se expresen de la misma manera en algunos sistemas
numéricos. Para evitar confusiones se puede añadir la base ($B$) del sistema
numérico como subíndice, con o sin paréntesis, por ejemplo:

$$
\begin{array}{c}
    \text{Número} && \text{Equivalencia en decimal} && \text{Sistema Numérico} \\
    1011_{(2)}    &&   11_{10}                      && \text{binario} \\
    1011_{(8)}    &&  521_{10}                      && \text{octal} \\
    1011_{(10)}   && 1011_{10}                      && \text{decimal} \\
    1011_{(16)}   && 4113_{10}                      && \text{hexadecimal}
\end{array}
$$

## Sistema decimal

El **sistema decimal**, o **base 10** es aquel con el que estamos
familiarizados. Se encuentra conformado por los 10 dígitos (o símbolos) 0, 1, 2,
3, 4, 5, 6, 7, 8, y 9.

### Valor relativo de un dígito decimal

> [!NOTE]
>
> $B = 10$ porque estamos trabajando con el _sistema numérico en base 10_
> (decimal)

Aplicando la **fórmula del valor relativo** en el número $1824$ (o $1824_{10}$),
tenemos que:

$$
\begin{array}{lllll}
    1 \cdot 10^3 &=& 1 \cdot 1000 &=& 1000 \\
    8 \cdot 10^2 &=& 8 \cdot 100  &=& 800 \\
    2 \cdot 10^1 &=& 2 \cdot 10   &=& 20 \\
    4 \cdot 10^0 &=& 4 \cdot 1    &=& 4
\end{array}
$$

## Sistema binario

El **sistema binario**, o **base 2** es aquel con el que las computadoras
trabajan. Se encuentra conformado por los 2 dígitos (o símbolos) 0 y 1.

En la computación, el 0 representa la ausencia de corriente y el 1 el paso de
corriente.

![Codificación de la señal binaria usando pulsos regulares](https://w3.ual.es/~vruiz/Docencia/Apuntes/Transmission/01-Senhales_Digitales/ejemplo_senhal_digital.png)

Con estos dos estados es posible codificar cualquier cosa: colores, sonidos,
texto, imágenes, videos, etc., por ejemplo:

- Un color RGB tal como (73, 16, 119) su equivalente en binario (número con el
  que trabaja el ordenador) sería `01001001 00010000 01110111`.

> [!NOTE]
>
> Nótese que para el ejemplo anterior cada componente RGB se representa con
> exactamente 8 bits (1 byte), permitiendo valores de 0 a 255. Esto es
> fundamental porque las computadoras trabajan con bytes como unidad básica de
> información.

### Valor relativo de un dígito binario

> [!NOTE]
>
> $B = 2$ porque estamos trabajando con el sistema numérico en base 2 (binario).

Aplicando la **fórmula del valor relativo** en el número $1011_2$, tenemos que:

$$
\begin{array}{lllll}
    1 \cdot 2^3 &=& 1 \cdot 8 &=& 8 \\
    0 \cdot 2^2 &=& 0 \cdot 4 &=& 0 \\
    1 \cdot 2^1 &=& 1 \cdot 2 &=& 2 \\
    1 \cdot 2^0 &=& 1 \cdot 1 &=& 1
\end{array}
$$

## Sistema octal

El **sistema octal**, o **base 8** es aquel que utilizamos en computación e
informática para representar, de una forma más legible, números grandes. Se
encuentra conformado por los 8 dígitos (o símbolos) 0, 1, 2, 3, 4, 5, 6, y 7.

> [!NOTE]
>
> El _sistema octal_ no es muy utilizado en la informática y computación
> moderna, en su lugar, es más común el sistema _hexadecimal_. Sin embargo, es
> importante en Linux para representar permisos de archivos (e.g., `chmod 755`).

### Valor relativo de un dígito octal

> [!NOTE]
>
> $B = 8$ porque estamos trabajando con el sistema numérico en base 8 (octal).

Aplicando la **fórmula del valor relativo** en el número $755_8$, tenemos que:

$$
\begin{array}{lllll}
    7 \cdot 8^2 &=& 7 \cdot 64 &=& 448 \\
    5 \cdot 8^1 &=& 5 \cdot 8  &=& 40 \\
    5 \cdot 8^0 &=& 5 \cdot 1  &=& 5
\end{array}
$$

## Sistema hexadecimal

El **sistema hexadecimal**, o **base 16** es aquel que utilizamos en computación
e informática para representar, de una forma más legible, números enormes. Se
encuentra conformado por los 16 símbolos: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A (10),
B (11), C (12), D (13), E (14), y F (15).

> [!NOTE]
>
> Los números hexadecimales pueden ser escritos con mayúsculas o minúsculas. En
> este documento utilizaremos los ejemplos con mayúsculas.

Este sistema es ampliamente utilizado para representar direcciones de memoria,
códigos de color, y valores en debugging.

### Valor relativo de un dígito hexadecimal

> [!NOTE]
>
> $B = 16$ porque estamos trabajando con el sistema numérico en base 16
> (hexadecimal).

Aplicando la **fórmula del valor relativo** en el número $A2FF_{16}$, tenemos
que:

$$
\begin{array}{lllll}
    A \cdot 16^3 &=& 10 \cdot 4096 &=& 40960 \\
    2 \cdot 16^2 &=&  2 \cdot  256 &=& 512 \\
    F \cdot 16^1 &=& 15 \cdot   16 &=& 240 \\
    F \cdot 16^0 &=& 15 \cdot    1 &=& 15
\end{array}
$$

## Notaciones de los sistemas numéricos en informática

A continuación veremos la notación utilizada en informática de los números
decimales, binarios, octales y hexadecimales.

### Notaciones informáticas de un número decimal

Por lo general, en informática, un número decimal viene implícito, es decir, no
es necesario una notación especial para definirlo. Sin embargo, existen ciertas
notaciones en algunos lenguajes de ensamblador (e.g., NASM) para definir
explícitamente un número decimal tales como:

- **Sufijo d**: Decimal explícito. Por ejemplo:

  ```text
  0200d
  ```

- **Prefijo 0d**: Decimal explícito. Por ejemplo:

  ```text
  0d200
  ```

### Notación informática de un número binario

En informática podemos encontrar diferentes notaciones para los números
binarios, tales como:

- **Prefijo 0b, y 0B**: Utilizados en lenguajes de programación. Por ejemplo:

  ```text
  0b1001
  0B1001
  ```

- **Sufijo b, y B**: Utilizados en lenguajes de ensamblador. Por ejemplo:

  ```text
  1001b
  1001B
  ```

#### Más notaciones informáticas de un número binario

En algunos lenguajes de ensamblador (e.g., NASM) podemos encontrar notaciones
adicionales, tales como:

- **Sufijo y**: Alternativa al sufijo b. Por ejemplo:

  ```text
  1001y
  ```

- **Prefijo 0y**: Alternativa al prefijo 0b. Por ejemplo:

  ```text
  0y1001
  ```

### Notación informática de un número octal

En informática podemos encontrar diferentes notaciones para los números octales,
tales como:

- **Prefijo 0**: Notación tradicional de C (cero seguido del número). Por
  ejemplo:

  ```text
  0755
  0644
  ```

- **Prefijo 0o**: Notación explícita moderna. Por ejemplo:

  ```text
  0o755
  0o644
  ```

> [!WARNING]
>
> Ten cuidado con la notación de cero inicial: `010` no es igual a `10` en
> muchos lenguajes de programación. Preferentemente utiliza otra notación para
> evitar ambigüedades.

#### Más notaciones informáticas de un número octal

En algunos lenguajes de ensamblador (e.g., NASM) podemos encontrar notaciones
adicionales, tales como:

- **Sufijo q**: Alternativa al sufijo o. Por ejemplo:

  ```text
  310q
  ```

- **Prefijo 0q**: Alternativa al prefijo 0o. Por ejemplo:

  ```text
  0q310
  ```

### Notación informática de un número hexadecimal

En informática podemos encontrar diferentes notaciones para los números
hexadecimales, tales como:

- **Prefijo 0x, y 0X**: Utilizados en lenguajes de programación. Por ejemplo:

  ```text
  0xA2FF
  0XA2FF
  ```

- **Sufijo h, y H**: Utilizados en lenguajes de ensamblador. Por ejemplo:

  ```text
  A2FFh
  A2FFH
  ```

#### Más notaciones informáticas de un número hexadecimal

En algunos lenguajes de ensamblador (e.g., NASM) podemos encontrar notaciones
adicionales, tales como:

- **Prefijo 0h**: Hexadecimal explícito. Por ejemplo:

  ```text
  0hC8
  ```

- **Prefijo $**: Utilizado en algunos lenguajes de ensamblador. Por ejemplo:

  ```text
  $A2FF
  ```

## Recursos recomendados

- [Nate Gentile - Sistema binario y puertas lógicas](https://www.youtube.com/watch?v=RVGIXfC4Xeg)
- [GeeksforGeeks - Literals in C](https://www.geeksforgeeks.org/c/literals-in-c-cpp-with-examples)
- [Rust Book - Integer Types](https://doc.rust-lang.org/book/ch03-02-data-types.html#integer-types)
- [NASM - 3.4.1 Numeric Constants](https://www.nasm.us/xdoc/2.16.03/html/nasmdoc3.html#section-3.4.1)

## Referencias

- Ohnsonbaugh, R. (2005). 5.2 Representaciones de enteros y algoritmos enteros.
  _Matemáticas Discretas_ (6ta edición). Editorial Pearson.

- hiru.eus (s.f.). _Sistemas De Numeración_ Recuperado el 03 de junio de 2024 de
  <https://www.hiru.eus/es/matematicas/sistemas-de-numeracion>

- Ok diario (agosto 29, 2023). _Qué es el sistema hexadecimal, para qué sirve y
  ejemplos_. Recuperado el 03 de junio de 2024 de
  <https://okdiario.com/curiosidades/como-funciona-sistema-hexadecimal-3556445>

- nzaratep (febrero 21, 2023). _Sistema Octal_. Recuperado el 03 de junio de
  2024 de <https://niixer.com/index.php/2023/02/21/sistema-numerico-octal/>

- NASM (s.f.). _NASM - The Netwide Assembler_. Chapter 3: The NASM Language.
  <https://www.nasm.us/xdoc/2.16.03/html/nasmdoc3.html#section-3.4.1>
