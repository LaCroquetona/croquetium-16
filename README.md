# Croquetium 16

Un ordenador de 16 bits diseñado desde cero para montarlo con chips de lógica 74HC, sin microprocesador. Mezcla el ordenador de 8 bits en protoboard de Ben Eater y el ordenador Hack del curso Nand2Tetris. El objetivo es una máquina completa (CPU, vídeo, teclado y un BASIC propio) que funcione en hardware real, al estilo de una consola de fantasía como PICO-8 o TIC-80.

Ahora mismo hay:

- Un **ensamblador y emulador** en Python (`croquetium.py`).
- Un **IDE** de escritorio para escribir programas y ejecutarlos paso a paso (`croquetium_ide.py`).
- La **CPU entera en el simulador Digital**, bloque a bloque, con tests que la comparan ciclo a ciclo con el emulador (`circuitos/logica/`), y pasando a chips 74HC (`circuitos/chips/`): ya están la ALU y los módulos A y M y B y N.
- La **placa de la ALU** en KiCad, lista para pedir (`placas/alu/`), y la **placa de A y M / B y N** enrutada (`placas/a_y_m/`), cada una con su datasheet (`placas/datasheets/`).

Todavía no hay nada montado en protoboard. Vídeo, teclado de verdad y el BASIC vienen después.

![La CPU completa en Digital](docs/img/logica/cpu.png)

## Índice

1. [La máquina en resumen](#la-máquina-en-resumen)
2. [Formato de instrucción](#formato-de-instrucción)
3. [La ALU](#la-alu)
4. [Saltos](#saltos)
5. [Instrucciones de sistema](#instrucciones-de-sistema)
6. [La pantalla](#la-pantalla)
7. [El teclado](#el-teclado)
8. [El ensamblador](#el-ensamblador)
9. [El IDE y el emulador](#el-ide-y-el-emulador)
10. [Demos y rendimiento](#demos-y-rendimiento)
11. [Los circuitos en Digital](#los-circuitos-en-digital)
12. [Bloque a bloque](#bloque-a-bloque)
13. [La ALU en chips](#la-alu-en-chips)
14. [A y M y B y N en chips](#a-y-m-y-b-y-n-en-chips)
15. [La palabra de control](#la-palabra-de-control)
16. [Velocidad](#velocidad)
17. [Qué falta](#qué-falta)
18. [De dónde sale cada idea](#de-dónde-sale-cada-idea)

## La máquina en resumen

- Palabras de 16 bits. Cada instrucción ocupa una palabra y se ejecuta en **un ciclo de reloj**.
- Control **cableado**, sin microcódigo: los bits de la instrucción mandan directamente sobre el hardware. Dos ROMs pequeñas traducen la operación de la ALU y las instrucciones de sistema a señales.
- Registros:
  - **A**: dato y dirección de la RAM M. Los números escritos en el programa solo entran por A.
  - **B**: dato y dirección de la RAM N.
  - **C**: guarda a dónde se salta. No es de propósito general.
  - **PC**: contador de programa.
  - **R**: pila de retornos de 16 niveles para las funciones. No se lee directamente; se saca con `R => A`.
- Memorias:
  - **RAM M** y **RAM N**, de 64K × 16 cada una y separadas. M es la casilla a la que apunta A (`M = RAM M[A]`) y N, la casilla a la que apunta B. La mitad alta de N, desde 0x8000, es la pantalla.
  - **ROM de programa**.
  - **RAM de programas**, para cargar y ejecutar código desde un programa.
- No hay registro de flags (igual que en Hack). Los saltos miran el resultado de la ALU en la misma instrucción.
- Hay un biestable de **carry** y dos modos (**rotar** y **encadenar**) que se encienden y apagan con instrucciones de sistema.

Por qué dos RAM: así en una misma instrucción se puede operar con un dato de M y otro de N, y cada una tiene su puntero (A y B). La costumbre al programar es usar A de puntero y B de dato. A y M nunca entran juntos en una operación (un bit elige uno de los dos) y B y N tampoco.

## Formato de instrucción

```
bit:  15  14 13  12..8   7..3    2..0
      1   n  n   nnnnn   nnnnn   nnn     número: A = los 15 bits de abajo
      0   X  Y   OOOOO   DDDDD   JJJ     operación de ALU
      0   s  s   sssss   00000   000     instrucción de sistema (código = bits 8 a 14)
```

**Número (bit 15 = 1).** Los otros 15 bits van a A, así que se cargan números de 0 a 32767. Mientras tanto D y J quedan bloqueados para que los bits del número no escriban en ningún sitio ni provoquen saltos. Los negativos se sacan con `-A => A`.

**Operación de ALU (bit 15 = 0):**

| Campo | Bits | Qué hace |
|---|---|---|
| X | 14 | entrada x de la ALU: 0 = A, 1 = M |
| Y | 13 | entrada y de la ALU: 0 = B, 1 = N |
| OOOOO | 12..8 | una de las 32 operaciones |
| DDDDD | 7..3 | dónde se guarda el resultado: D0 = A, D1 = B, D2 = C, D3 = M, D4 = N (varios a la vez) |
| JJJ | 2..0 | condición de salto |

M y N se escriben en la dirección que tenían A y B **antes** de la instrucción. Si se salta, el PC carga el C de antes de la instrucción.

**Instrucción de sistema.** Con D = 0 y J = 0 una operación de ALU no tendría ningún efecto: no guarda nada y no salta. Esas 128 combinaciones se aprovechan como instrucciones de sistema. `0x0000` es NOP.

## La ALU

Funciona como la de Hack, con una etapa más. Cada entrada se puede doblar (`s`), poner a 0 (`z`) y negar (`n`). Luego se suma o se hace AND (`f`), y el resultado se puede negar (`no`).

Una ROM de 32 × 8 traduce los 5 bits de la operación a esas 8 señales (SX ZX NX SY ZY NY F NO). Las operaciones 08, 0A, 0C y 0E además dividen el resultado entre 2. Las detecta una puerta (O3 = 1, O4 = 0, O0 = 0), así que la ROM no necesita una novena señal.

| Op | Hace | Op | Hace | Op | Hace | Op | Hace |
|---|---|---|---|---|---|---|---|
| 00 | 0 | 08 | x/2 | 10 | y+1 | 18 | 2x-y |
| 01 | 1 | 09 | !y | 11 | x-1 | 19 | x-2y |
| 02 | -1 | 0A | y/2 | 12 | y-1 | 1A | 2x-2y |
| 03 | x | 0B | -x | 13 | x+y | 1B | y-x |
| 04 | 2x | 0C | (x+y)/2 | 14 | 2x+y | 1C | y-2x |
| 05 | y | 0D | -y | 15 | x+2y | 1D | 2y-x |
| 06 | 2y | 0E | (x-y)/2 | 16 | 2x+2y | 1E | x&y |
| 07 | !x | 0F | x+1 | 17 | x-y | 1F | x\|y |

Doblar no necesita sumador: es cablear cada bit una posición más a la izquierda, con un multiplexor para elegir si se dobla o no. Dividir entre 2 es lo mismo hacia la derecha.

**Carry y modos:**

- El carry se guarda en cada operación de ALU. Los números y las instrucciones de sistema no lo tocan. Qué guarda depende de la operación:
  - en sumas y restas, el bit 17 del sumador;
  - en `2x` y `2y`, el bit que se cae por la izquierda;
  - en las de `/2`, el bit que se cae por la derecha.
  - en `x+1` y `x-1` sale al revés (0 cuando se pasa), por cómo las hace la ALU con negaciones.
- **ROTAR**: al doblar o dividir, el bit que se cae vuelve a entrar por el otro lado.
- **ENCADENAR**: el sumador suma también el carry. Sirve para números de varias palabras, haciendo la misma operación en la mitad de abajo y en la de arriba.

Al dividir entre 2 entra por arriba el bit 17 del sumador (un 0 en `x/2` e `y/2`), así que `(x+y)/2` da la media aunque la suma se pase. Con negativos, las de `/2` no dan la mitad.

Ojo: cualquier operación de ALU pisa el carry, también `A => C`. El destino del salto hay que prepararlo antes de la operación que da el carry.

## Saltos

| JJJ | Se escribe | Salta si el resultado es |
|---|---|---|
| 000 | | nunca |
| 001 | `>0` | mayor que 0 |
| 010 | `=0` | 0 |
| 011 | `>=0` | mayor o igual que 0 |
| 100 | `<0` | negativo |
| 101 | `!=0` | distinto de 0 |
| 110 | `<=0` | menor o igual que 0 |
| 111 | `jmp` | siempre |

Siempre se salta a la dirección que hay en C.

## Instrucciones de sistema

Todo esto está en `sistema.json`, que leen el ensamblador, el emulador y el IDE. Cada instrucción enciende unos "cables": las salidas de la ROM de sistema. Combinar cables que ya existen es solo cambiar la ROM; algo nuevo necesita un circuito nuevo en una salida libre.

| Código | Instrucción | Qué hace |
|---|---|---|
| 1 | `PARA` | para la máquina |
| 2 | `LANZA` | salta a C dentro de la RAM de programas y guarda la vuelta en R |
| 3 | `VUELVE` | salta a C dentro de la ROM y guarda la vuelta en R |
| 4 | `RETORNA` | vuelve a donde dice R, en su banco |
| 5 | `GRABA` | copia M[A] en la RAM de programas, en la dirección B (solo ejecutando desde la ROM) |
| 6 | `PC+1 => C` | guarda en C la dirección de la siguiente línea (inicio de bucle) |
| 7 | `TECLA => A` | lee la tecla pulsada (0 si no hay); tarda 2 ciclos |
| 8 | `SI CARRY` | salta a C si la última operación de la ALU dio carry |
| 9 | `SI NO CARRY` | salta a C si no dio carry |
| 10 | `ROTAR` | enciende el modo rotar |
| 11 | `NO ROTAR` | lo apaga |
| 12 | `ENCADENAR` | enciende el modo encadenar |
| 13 | `NO ENCADENAR` | lo apaga |
| 14 | `R => A` | saca la cima de la pila R a A; tarda 2 ciclos |

La RAM de programas va con la idea de que no se pueda escribir y ejecutar a la vez: `GRABA` solo funciona cuando se ejecuta desde la ROM. El reset vuelve a la ROM sin borrar la RAM.

## La pantalla

Blanco y negro, mapeada en la mitad alta de la RAM N, igual que la pantalla de Hack está dentro de su RAM. Cada palabra son 16 píxeles en horizontal, con el bit 15 a la izquierda; 1 es blanco y 0 negro. Las filas van seguidas.

| Modo | Palabras por fila | Ocupa |
|---|---|---|
| 640×480 | 40 | N[0x8000] a N[0xCAFF] (19200 palabras) |
| 320×240 | 20 | N[0x8000] a N[0x92BF] (4800 palabras) |

El píxel (x, y) está en `N[0x8000 + y * palabras por fila + x / 16]`, bit `15 - x % 16`.

Por qué en N y en la mitad alta: el puntero de N es B, y `@` no lo machaca como a A. En el hardware, el bit 15 de B elegirá entre la RAM normal y la de vídeo, así que la pantalla puede ser un chip aparte sin tocar el resto de N. Cómo se reparten la CPU y la señal VGA ese chip (doble puerto o buzón) está por decidir. Por ahora el modo se elige en el IDE.

### La fuente

Para escribir en 320×240 hay una fuente de 8×8 con 256 letras: 40 columnas y 30 filas de texto. Está dibujada a mano en `fuente.txt` (`#` encendido, `.` apagado). De 0x20 a 0x7E es ASCII; el resto son cajas, marcos, iconos del sistema, símbolos de mates y la croqueta del logo, que también gira para el "cargando".

| Qué | Dónde en M | Dibujo en |
|---|---|---|
| Fuente derecha | 0x7000 a 0x77FF | bits 7-0 |
| Fuente izquierda | 0x7800 a 0x7FFF | bits 15-8 |

La fila r de la letra c está en `M[0x7000 + c * 8 + r]` y `M[0x7800 + c * 8 + r]`. Una palabra de pantalla lleva dos letras: la de la columna par con la fuente izquierda y la de la impar con la derecha, juntas con `M|N => N`. `programas/arranque.cro` pinta la pantalla de arranque con el logo y la croqueta girando.

## El teclado

`TECLA => A` copia la última tecla pulsada a A y deja TECLA a 0: un 0 es que no hay tecla nueva. Tarda 2 ciclos, como `R => A`: en el segundo, el *hold*, la ROM de programa suelta el bus de instrucciones, el PC espera y la tecla entra en A por ese bus con sus 16 bits. Es la base para la entrada y salida: cada aparato pone su dato en el bus con un búfer. Solo se guarda una, así que si se pulsan dos antes de leer, la primera se pierde.

Cada letra entra con su código de la fuente (`a` es 0x61, `ñ` es 0x0B), así que se puede pintar tal cual sin traducir. Como la fuente ya usa de 0x00 a 0xFF, las teclas que no se pintan van de 0x100 en adelante: si la tecla es mayor que 255, es especial.

| Tecla | Código |
|---|---|
| Intro | 0x100 (256) |
| Borrar | 0x101 (257) |
| Esc | 0x102 (258) |
| Arriba | 0x103 (259) |
| Abajo | 0x104 (260) |
| Izquierda | 0x105 (261) |
| Derecha | 0x106 (262) |
| Tab | 0x107 (263) |

En el IDE, un clic en la pestaña Pantalla hace que lo que se teclea en el portátil vaya a TECLA (se enciende el borde). Un clic en el editor lo devuelve. F5, F6, F10 y los atajos con Ctrl siguen siendo del IDE.

Falta decidir la interfaz en hardware (teclado PS/2 o matriz de teclas) y si lleva una cola para no perder teclas.

## El ensamblador

Los programas son archivos `.cro`.

| Forma | Ejemplo | Hace |
|---|---|---|
| `@número` | `@20`, `@0x14` | A = número (0 a 32767) |
| `@variable` | `@vidas` | A = dirección de la variable (las reparte el ensamblador desde la 16) |
| `@ETIQUETA` / `(ETIQUETA)` | `@BUCLE` | A = dirección de esa línea / marca la línea |
| `OP => DEST` | `M+B => M` | calcula y guarda; varios destinos juntos: `AM` |
| `OP => DEST COND` | `M-1 => AM >0` | guarda y salta a C si se cumple |
| `OP COND` | `M-B <=0` | salta sin guardar |
| `jmp` / `NOP` | | salta siempre / no hace nada |

Comentarios con `//`. Trampas típicas:

- `@` machaca A.
- Un número que va a memoria tiene que pasar por B: `@7`, `A => B`, `@cont`, `B => M`.
- No hay desbordamiento controlado: 32767 + 1 da -32768.
- `M =0` es un salto; guardar un 0 es `0 => M`.

Ejemplo, Fibonacci en M (de `programas/fibonacci.cro`):

```
0=>M            // M[0] = 0
1=>B            // B = F(1), el primero que se guarda
PC+1=>C
A+1=>A          // <- C: avanza
B=>M            // guarda el número que ya sabemos que es bueno
A-1=>A
M=>B            // B = el anterior
A+1=>A
M+B=>B >0       // calcula el siguiente; si es positivo, vuelve a guardarlo
PARA
```

## El IDE y el emulador

Hace falta Python 3 con Tkinter (el instalador normal de Python en Windows ya lo trae).

- **IDE**: doble clic en `IDE Croquetium.bat`, o `python croquetium_ide.py`.
  - Editor con la dirección de cada línea y paso a paso con velocidad regulable.
  - Ves los registros y la instrucción desmontada por campos.
  - Las RAM M y N se recorren enteras, siguiendo a A o B o fijas en una dirección.
  - Vista tablero: los bits de varias palabras como una rejilla.
  - Pestaña Pantalla: enseña la pantalla en 640×480 o 320×240 mientras corre el programa; al pasar el ratón dice el píxel, la casilla de N y el bit. Con un clic en ella, el teclado del portátil escribe en TECLA.
  - Pestaña Benchmarks: mide los programas de `programas/benchmarks/` (ver [Demos y rendimiento](#demos-y-rendimiento)).
  - Casilla "Fuente en M": con ella marcada, cada reset carga `fuente.txt` en M.
  - Pestaña Fuente: las 256 letras dibujadas; al pasar el ratón dice el código, qué es y dónde está en M. Con un clic copia el código y la abre en el editor de al lado, donde se pinta píxel a píxel (espejo, invertir, mover). Lo que cambias entra ya en M; "Guardar fuente.txt" lo deja en el archivo.
  - Pestaña Diseño: pantallas de texto de 40×30 dibujadas con la fuente, como los editores de PICO-8 o TIC-80. Lápiz, texto, cajas (fina, doble, redonda o pegada al borde), líneas que se unen solas con las cajas (┬ ├ ╠ ┼...), relleno y Ctrl+Z. Se guardan como `.pan`, se ven en la pestaña Pantalla o se convierten en un `.cro` que las pinta.
  - Puntos de parada: clic en el margen de una línea y al correr se para justo antes de ella. F5 sigue.
  - Velocidad de 1 a 250.000 instrucciones por segundo, y 1 MHz, la de la máquina real. Si el PC no llega, al lado sale la velocidad que consigue de verdad.
  - Pestañas con las ROMs, las instrucciones de sistema (editables) y la datasheet.
- **Línea de comandos**:

```
python croquetium.py programas/fibonacci.cro            ensambla, guarda .bin y .hex y lo ejecuta
python croquetium.py programas/fibonacci.cro --traza    enseña cada ciclo
python croquetium.py programas/arranque.cro --fuente    lo mismo, con la fuente cargada en M
python croquetium.py --datasheet                        escribe DATASHEET.md
python croquetium.py --rom-alu --rom-sistema            escribe las ROMs en .hex
```

El `.hex` usa el formato v2.0 raw de Logisim, que también lee Digital.

## Demos y rendimiento

Programas para ver hasta dónde llega la máquina, en `programas/benchmarks/`: cada uno en dos versiones, `320/` y `640/`. Los tiempos son a 1 MHz, la velocidad que se espera del hardware (ver [Velocidad](#velocidad)), con los ciclos contados por el emulador.

| Programa | 320×240 | A 1 MHz | 640×480 | A 1 MHz |
|---|---|---|---|---|
| `sierpinski.cro`: Sierpinski, 16 píxeles por palabra y sin saltos | 49.888 | 0,05 s | 213.633 | 0,21 s |
| `dragon.cro`: curva del dragón, el giro sale de `n & -n` | 4.096 tramos: 210.028 | 0,21 s | 32.768 tramos: 1.458.284 | 1,46 s |
| `criba.cro`: criba de Eratóstenes sobre la pantalla | 76.800 números, 7.550 primos: 594.091 | 0,59 s | 307.200 números, 26.588 primos: 2.387.393 | 2,39 s |
| `mandelbrot.cro`: Mandelbrot entero | 32 vueltas: 6.635.640 | 6,6 s | 48 vueltas: 27.949.300 | 28 s |
| `mandelbrot_zoom.cro`: zoom al Mandelbrot pequeño de la antena | 10 fotos, hasta ×22: 23.095.195 | 23 s | 11 fotos, hasta ×44: 119.555.446 | 2 min |

**Pestaña Benchmarks del IDE.** Lista estos programas con lo que dice su cabecera (`// benchmark:` y `// pantalla:`). *Ver* lo abre y pone la pantalla que pide. *Medir* lo corre a tope sin pintar el IDE en cada paso y apunta los ciclos, el tiempo a 1 MHz, lo que ha tardado el PC y a cuántas instrucciones por segundo emula; mientras, la pestaña Pantalla enseña cómo dibuja. Los resultados se guardan por equipo en `benchmarks.json` (no se sube), para comparar un PC con otro.

**Mandelbrot sin multiplicar.** Al arrancar hace una tabla de cuadrados en M, alrededor de M[0x7FFF]. Los cuadrados salen de la tabla y el producto también: 2xy = (x+y)² - x² - y². Lo que más ahorra:
- las coordenadas se guardan ya sumadas al centro de la tabla, así que mirar un cuadrado son 3 instrucciones;
- la tabla guarda el cuadrado menos 1.0, y así x² + y² >= 4 es solo mirar el signo de la suma;
- dos vueltas por bucle con x en dos casillas que se turnan: C se recarga menos y la x nueva no pisa la vieja;
- el corazón y el círculo grande se reconocen con su fórmula, solo en las filas que pasan por ellos;
- la mitad de abajo se copia en espejo.

Sale a unas 35 instrucciones por vuelta (la primera versión iba a 45 y tardaba 9,9 s). La de 320 va en coma fija con 2048 = 1.0 y la de 640 con 4096 = 1.0 y la tabla redondeada; el zoom acaba donde el redondeo de 16 bits ya se ve como grano. Más hondo haría falta coma fija de 32 bits con `ENCADENAR`.

**Criba.** La pantalla es la tabla de bits y empieza con los impares en blanco, así que cada primo solo tacha sus múltiplos impares. Por cada primo prepara 16 nodos, uno por bit, con la máscara, cuánto avanzar y a qué nodo se llega: el bucle de tachar solo sigue punteros, 6 instrucciones por número.

**Dragón.** El píxel va como palabra de pantalla y una máscara de un solo bit. A la derecha, la máscara se divide entre 2 con `ROTAR`: el bit que se cae entra por arriba y deja carry, y con `ENCADENAR` la palabra suma ese carry. Sin saltos, 6 instrucciones por píxel. Cada tramo salta a su bloque con una tabla de saltos en M.

## Los circuitos en Digital

La carpeta `circuitos/` tiene la CPU dibujada en [Digital](https://github.com/hneemann/Digital), un simulador de lógica gratuito hecho en Java. Está partida en dos:

- `circuitos/logica/`: la CPU entera con componentes genéricos (registros, multiplexores, sumadores). Es la que se describe abajo. Arriba está `cpu.dig` y sus bloques van en `bloques/`.
- `circuitos/chips/`: los mismos bloques pasados a chips 74HC reales, con sus patas numeradas y los mismos tests, en una carpeta por módulo (`alu/`, `registros/`); `prueba_conjunta.dig` los junta. De momento están la ALU entera (48 chips) y los módulos A y M y B y N (17 chips cada uno): ver [La ALU en chips](#la-alu-en-chips) y [A y M y B y N en chips](#a-y-m-y-b-y-n-en-chips).

Cómo están dibujados:

- `cpu.dig` es la hoja general. Cada bloque está en su propio archivo y se abre con doble clic.
- La palabra de control (36 bits) va por arriba como un bus, y cada bloque coge sus bits con un splitter.
- La instrucción va de PROGRAMA a SISTEMA por el bus de instrucciones. En el hold la ROM lo suelta (ROM ~OE) y entran por él la tecla o la cima de R.
- El resultado de la ALU (bus RES) baja por el centro, y de él leen A y M, B y N y SALTOS.
- Lo que vuelve hacia atrás (X, Y, B, M, el salto y su destino) pasa por abajo.
- Todo va con cables de verdad. Solo CLK y reset llevan etiqueta, como en la protoboard de Ben Eater.
- Las señales van de izquierda a derecha: las entradas entran por la izquierda, el control por arriba y el reloj por abajo.

**Tests.** Cada archivo lleva los suyos. Los de `cpu.dig` cargan los programas de `programas/` (más dos de prueba) y comparan A, B, C y PC en cada ciclo con lo que da el emulador. Un cable mal puesto en cualquier camino que usen esos programas hace fallar el test. Se pasan desde el menú de tests de Digital o por consola:

```
java -cp Digital.jar CLI test -circ circuitos/logica/cpu.dig
```

**Para verlo funcionar:** abre `cpu.dig` y arranca la simulación. Cada clic en `Clk` cambia el reloj (dos clics, un ciclo). Con `manual` a 1, el reloj avanza con el botón `paso`. Las salidas PC, A, B y C enseñan los registros.

La tecla es una entrada; la salida `tecla leída` se enciende en el hold de `TECLA => A` para que el teclado de verdad borre la suya. Diferencia conocida con el emulador: si se saca de la pila R vacía da basura (el emulador da 0 y avisa).

## Bloque a bloque

### PROGRAMA

![PROGRAMA](docs/img/logica/programa.png)

El PC elige entre tres cosas: PC+1, el destino si salta, o 0 con reset. En el ciclo de hold se queda quieto. La instrucción sale de la ROM o, si el banco vale 1, de la RAM de programas. `GRABA` escribe M en la RAM de programas, en la dirección B, y solo deja hacerlo con el banco en ROM.

El banco cambia de tres formas: `LANZA` lo pone en RAM, `VUELVE` lo pone en ROM y `RETORNA` recupera el que se guardó en la pila.

### SISTEMA

![SISTEMA](docs/img/logica/sistema.png)

Decide si la instrucción es de sistema: bit 15 a 0 y D = J = 0. Si lo es, su código (bits 8 a 14) va a la ROM de sistema, que saca los 16 cables. Si no, la ROM lee la dirección 0, que tiene todos los cables a 0. También saca `esALU`, que indica que es una operación de ALU de verdad y es lo que deja guardar el carry. La instrucción sigue tal cual hacia el decodificador.

Aquí está también el registro de **hold**: guarda en el flanco los cables A_TECLA y A_R de la instrucción. Durante el ciclo siguiente el bus no trae una instrucción sino un dato, así que HOLD apaga esALU y los cables de sistema. HOLD, HOLD-T y HOLD-R van al decodificador, que los mete en la palabra de control.

### DECODIFICADOR

![DECODIFICADOR](docs/img/logica/decodificador.png)

Corta la instrucción en campos y arma la palabra de control. Con un número (bit 15 = 1) bloquea D y J. Además decide:

- **Qué carga A** (selA, 1 bit): 0 el número, 1 el resultado de la ALU. Con un número (bit 15) o en el hold, D y J se bloquean y A carga el número; en el hold, con los 16 bits del bus (la tecla o la cima de R).
- **Si se escribe A**: con D0, o si carga cualquier cosa que no sea el resultado.
- **Si se escribe C**: con D2, o con `PC+1 => C`.

### ALU

![ALU](docs/img/logica/alu.png)

La ROM de la ALU traduce la operación a las 8 señales, y una puerta detecta las de dividir entre 2. Abajo están los tres biestables de estado: carry, rotar y encadenar. El sumador recibe el carry solo con el modo encadenar encendido.

También saca `~Z`, que vale 0 cuando el resultado es 0 (la raya o el `~` significan activa a nivel bajo: avisa con un 0). Va a SALTOS. Así, cuando haya varias ALUs, cada una lleva su propio Z.

Por dentro, el núcleo (`alu_nucleo.dig`) usa dos veces el mismo camino de entrada (`camino.dig`), uno para x y otro para y. Cada camino lleva los 16 bits de su entrada: doblar, poner a 0 y negar. Después vienen la suma o el AND, la negación final y el desplazamiento a la derecha para las de /2.

![Núcleo de la ALU](docs/img/logica/alu_nucleo.png)

![Camino de una entrada](docs/img/logica/camino.png)

Un detalle: el bit que se cae al doblar va al carry. Las operaciones que no suman (f = 0) nunca doblan las dos entradas a la vez, así que basta un OR de los dos bits para saber cuál se cayó.

### PILA R

![PILA R](docs/img/logica/pila.png)

Es una memoria de 16 palabras con un contador que apunta a la cima (SP).

- `LANZA` y `VUELVE` apilan PC+1 y el banco.
- `RETORNA` desapila y devuelve los dos a PROGRAMA.
- `R => A` pide el hold: en el ciclo siguiente la cima sale al bus de instrucciones, entra en A y se desapila.

Si se apilan más de 16, se pisa la más vieja.

### A y M

![A y M](docs/img/logica/A_y_M.png)

Contiene el registro A, la RAM M (con A como dirección) y el multiplexor X, que elige entre A y M según el bit X de la instrucción. A carga el número o el resultado de la ALU, según selA. M se escribe con el resultado de la ALU.

### B y N

![B y N](docs/img/logica/B_y_N.png)

Igual que A y M, pero más sencillo: B solo carga el resultado de la ALU. Y es B o N según el bit Y.

### SALTOS

![SALTOS](docs/img/logica/saltos.png)

Contiene el registro C y la lógica de salto.

Primero saca los flags del resultado, como en Hack: Z llega de la ALU (como `~Z`), N es el bit 15 de RES y P (mayor que 0) es ni Z ni N, con una NOR. Unas AND los cruzan con lo que pide la instrucción (J, `SI CARRY` o `SI NO CARRY`), y si alguno coincide, se salta.

Además:

- `SALTO-C` salta siempre.
- `SALTO-R` (`RETORNA`) salta a la cima de la pila en vez de a C.
- C carga el resultado de la ALU, o PC+1 con `PC+1 => C`.

### RELOJ

![RELOJ](docs/img/logica/reloj.png)

Va como en Ben Eater: automático (`Clk`) o paso a paso (botón `paso`), según el interruptor `manual`. `PARA` lo detiene, como el HLT de Ben Eater.

`PARA` no corta el reloj directamente: se guarda en un biestable en el flanco de bajada, y el reloj solo se para si ese biestable y `PARA` siguen a 1. Así, un pico de `PARA` mientras cambia la instrucción no puede colar un flanco de más; en la simulación eso pasaba y la máquina se paraba un ciclo antes. Reset lo vuelve a arrancar.

En protoboard serían tres 555 y unas puertas.

## La ALU en chips

La ALU de `logica/bloques/alu.dig` pasada a chips reales en `circuitos/chips/alu/`: 48 chips, todos 74HC menos la ROM. Cada archivo lleva el mismo test que su versión lógica y todos pasan. Será la primera placa.

| Pieza | Chips | Cuántos |
|---|---|---|
| Caminos de X e Y | un 74HC157 y un 74HC86 por cada 4 bits, y un 74HC08 para los extremos | 17 |
| Suma | 74HC283 | 4 |
| AND, F, NO y mitad | 74HC08, 74HC157, 74HC86 y 74HC157 por cada 4 bits | 16 |
| Bit 17 y extremos | un 74HC32 y tres 74HC157 | 4 |
| Control | SST39SF010A, 74HC27, 74HC02, 74HC157 y 74HC175 | 5 |
| Flag Z | dos 74HC688 en cadena | 2 |
| **Total** | | **48** |

### Camino

![Camino de 4 bits](docs/img/chips/alu/camino4.png)

Cada 4 bits de una entrada pasan por un 74HC157 y un 74HC86. El 157 elige entre el número tal cual o doblado (cada bit coge el de su derecha), y su pata G a 1 pone la salida a 0: así hace s y z con un solo chip. Las cuatro XOR del 86 dan la vuelta a los bits cuando n vale 1.

![Camino de 16 bits](docs/img/chips/alu/camino_chips.png)

Cuatro trozos en fila (`camino_chips.dig`). Un 74HC08 saca el bit que entra por abajo al doblar (bit 15 y rotar) y el que se cae (bit 15 y s). En el núcleo ese 08 lo comparten X e Y.

### Suma

![Suma de 16 bits](docs/img/chips/alu/suma_chips.png)

Cuatro 74HC283 (sumadores de 4 bits) en cadena: el acarreo de cada uno entra en el siguiente. La resta sale como en Hack: x - y = !(!x + y).

### Núcleo en rebanadas

![Rebanada de 4 bits](docs/img/chips/alu/nucleo4.png)

El núcleo va cortado en rebanadas de 4 bits, como el 74181 (`nucleo4.dig`). Cada una lleva sus dos caminos, su suma, el AND (74HC08), F (74HC157: AND o suma), NO (74HC86) y mitad (74HC157: tal cual o un bit a la derecha). Nueve chips por rebanada.

![Núcleo de 16 bits](docs/img/chips/alu/nucleo_chips.png)

Cuatro rebanadas en fila (`nucleo_chips.dig`). Entre ellas solo pasan tres cables: el acarreo de la suma y el bit que entra al doblar, hacia los bits altos, y el bit que entra al dividir, hacia los bajos. Debajo van los extremos: el 74HC08 de los dos caminos, un 74HC32 que junta los bits que se caen y tres 74HC157 de un canal que eligen el bit 17, lo que entra por arriba al dividir y lo que va al carry. Esos tres 157 van casi vacíos; en la placa se pueden cambiar por algo más pequeño.

### Control y ALU entera

![ALU en chips](docs/img/chips/alu/alu_chips.png)

`alu_chips.dig` junta el núcleo con el control:

- **ROM de la ALU:** una SST39SF010A (flash de 70 ns) con la tabla en las 32 primeras casillas. A0-A4 reciben la operación; el resto de direcciones, ~CE y ~OE van a masa, y ~WE a VCC. En la placa irá en un zócalo DIP-32 y se graba sacándola, en la placa de pruebas. Las patas 1 y 30 van a masa: así valen también la SST39SF020A, la 040 o un PicoROM. Está dibujada como chip propio, con su patillaje, en `sst39sf010.dig`.
- **74HC27** (tres NOR de 3 entradas): una hace de inversor (!O3), otra saca `mitad` = NOR(!O3, O0, O4) y la tercera el cin = NOR(/encadenar, /carry), que es encadenar AND carry.
- **74HC175:** los tres biestables (rotar, encadenar y carry) con el mismo reloj. Su reset (~CL) está de momento a VCC; irá al reset de la CPU, porque al encender un biestable arranca con cualquier valor.
- **74HC02** (cuatro NOR): rotar y encadenar se encienden con SI, se apagan con NO y si no se quedan como estaban: D = NOR(NO, NOR(SI, Q)).
- **74HC157:** deja pasar el cout al carry solo con `esALU` = 1; si no, el biestable vuelve a guardar el que tenía.
- **Dos 74HC688** (comparadores de 8 bits, con las patas Q a masa): comparan RES con 0. El primero mira los bits 0-7 y su salida habilita al segundo, que mira los 8-15; la salida del segundo es `~Z`. El 74HC4078, una NOR de 8 entradas, ya no se fabrica.

**Pruebas.** Además del test de cada archivo, la ALU entera pasa 6000 ciclos al azar sacados del emulador y el núcleo 24 576 filas con las 32 operaciones. Para ver que los tests pillan fallos se estropearon chips a propósito (un 86 por un 32, el 02 por un 32, el 27 por un 11, un bit de la ROM, el segundo 688 siempre habilitado): siempre fallan. Con `~Z`, la CPU de `logica/` sigue pasando todos sus programas. Lo que no miran son tiempos ni electricidad; eso se mide en la placa.

### La placa en KiCad

![Placa de la ALU, vista isométrica](docs/img/placas/alu_isometrica.png)

En `placas/alu/` está el proyecto de KiCad de la ALU con LEDs (versión 5.0): el esquema en varias hojas (conectores, control, una por cada rebanada de 4 bits, extremos, flag Z y LEDs) y la placa de 100 × 100 mm y 4 capas, enrutada, con cuatro taladros M3. Las conexiones salen de las mismas que `alu_chips.dig`. En `gerber/` y `jlc/` están los archivos para pedirla montada (gerbers, taladros, lista de piezas y posiciones).

Lleva un chip más que en Digital: un **74HCT541** entre la ROM y las 8 señales. La ROM saca niveles TTL (un 1 puede ser solo 2,4 V) y un PicoROM saca 3,3 V, pero los 74HC necesitan unos 3,5 V para leer un 1. El 541 lee niveles TTL y saca 5 V; además mueve los LEDs de esas señales.

- 64 LEDs con 2,2 kΩ: RES en rojo; Z, N y P en verde; las 8 señales de la ROM, mitad y cin en amarillo; carry, rotar y encadenar en azul; X e Y en blanco. Uno más, verde, avisa de que hay alimentación.
- Reset al encender: una resistencia, un condensador y un diodo ponen carry, rotar y encadenar a 0. También se puede resetear desde fuera por el pin 14 del conector de control (`~RST`).
- 11 puntos de medida en el borde derecho, en tres grupos, para medir los tiempos con la placa montada.
- Conectores por grupos, por debajo de la placa: X a la izquierda, Y a la derecha, RES + carry + ~Z abajo, control y alimentación arriba. Las entradas llevan pull-downs de 10 kΩ para que no floten sin la placa de pruebas.
- Un condensador de 100 nF junto a cada chip y tres de 10 µF de reserva; planos de GND y VCC en las capas de dentro.
- Chips en TSSOP, resistencias de los LEDs en redes de 4 y conectores de 1,27 mm: así cabe en 100 × 100 mm. Los bits van en columnas como un número (el 15 a la izquierda) y los datos bajan en el orden en que se calculan; los LEDs de X e Y quedan encima de sus bits y los de RES debajo.
- Cada pieza lleva el fabricante, la referencia y su número de LCSC. Por detrás lleva serigrafiadas las 32 operaciones con sus señales, los modos y el logo.

Todo lo de la placa (patillaje de los conectores, tiempos, consumo, LEDs, lista de piezas y medidas) está en su datasheet: [`placas/datasheets/CQ-ALU16_Rev0.4.pdf`](placas/datasheets/CQ-ALU16_Rev0.4.pdf).

## A y M y B y N en chips

Los módulos de registro y memoria (`logica/bloques/A_y_M.dig` y `B_y_N.dig`) pasados a chips reales en `circuitos/chips/registros/`: 17 chips cada uno. Los dos son la misma placa, para no pedir dos placas distintas. En B y N el selector de entrada queda fijo en RES, y NUM queda sin usar, con pull-downs.

| Pieza | Chips | Cuántos |
|---|---|---|
| Selector de entrada (número o RES) | 74HC157 | 4 |
| Registro | 74HC377 | 2 |
| RAM (se usan 64K de los 128K) | AS6C1008 | 2 |
| RES hacia la RAM al escribir | 74HC541 | 2 |
| MEM quieta mientras se escribe | 74HC573 | 2 |
| Selector de salida (registro o MEM) | 74HC157 | 4 |
| Reloj y escritura | 74HC00 | 1 |
| **Total** | | **17** |

Van por capas y cada archivo lleva su test:

- `sel8.dig`, `reg8.dig` y `mem8.dig`: 8 bits con los chips de verdad. Los buses corren en carriles a los lados de cada chip y una toma lleva cada bit a su pata con un cable recto; los bits de salida bajan hasta el splitter que los junta. Todo va con cables, sin etiquetas: los cruces que quedan son rectos y en orden (con el patillaje del 157, que tiene A, B e Y de cada canal juntos, no se pueden quitar del todo).
- `sel16.dig`, `reg16.dig` y `mem16.dig`: dos de 8 cada uno.
- `A_y_M_chips.dig` y `B_y_N_chips.dig`: selector de entrada, registro y selector de salida en fila, la memoria debajo y el 74HC00.

![A y M en chips](docs/img/chips/registros/A_y_M_chips.png)

![Memoria de 8 bits](docs/img/chips/registros/mem8.png)

- **74HC00:** saca ~RELOJ = NAND(RELOJ, RELOJ), ~E = NAND(en, en), ~WE = NAND(we, ~RELOJ) y el reloj del registro = NAND(~RELOJ, ~RELOJ). Este último va dos puertas por detrás de RELOJ: la escritura en la RAM acaba antes de que el registro cambie la dirección.
- **RAM, 541 y 573:** con RELOJ alto la RAM saca el dato (~OE = ~RELOJ) y el 573 lo deja pasar. Con RELOJ bajo se escribe RES en la dirección de antes (el 541 lo mete en las patas de datos) y el 573 deja MEM quieta, así `M+1 => M` lee el valor viejo durante todo el ciclo.
- **Orden de las patas:** el orden de las patas de datos y de dirección de la RAM da igual, porque se lee igual que se escribe; se eligió para que los cables vayan rectos. Por lo mismo, el biestable c del 377 guarda el bit 7 - c.

**Pruebas.** Cada módulo pasa el test de su versión lógica, pasado al reloj de la placa. Estropeando a propósito una toma de un 157, los dos fallan. `circuitos/chips/prueba_conjunta.dig` junta los dos módulos con la ALU en chips y el selector de reloj del tester (74HC153), y hace lo que hará el ESP32: mete números, llena M y N, las relee y hace sumas y restas con todas las combinaciones de X e Y.


### La placa en KiCad

En `placas/a_y_m/` está el proyecto de KiCad (versión 1.0): el esquema en seis hojas (conectores, entrada, registro, memoria, salida y LEDs) y la placa de 100 × 100 mm y 4 capas, enrutada con Freerouting, con los taladros M3 en el mismo sitio que la ALU. Las conexiones salen de las mismas que `A_y_M_chips.dig` y se comprobaron chip a chip con su test.

- **Una placa, dos módulos.** El puente de soldadura `JP1` decide cuál es: soldado, el selector de entrada lo manda el conector (`SEL_IN`) y es **A y M**; abierto, una resistencia de 10 kΩ deja el selector en RES y es **B y N**.
- Cuatro conectores en el sitio exacto de los de la ALU (NUM en el de X, RES en el de Y, XY en el de RES y control en el de control), así que se pincha en el mismo tester. Un quinto conector (`J5`) saca el registro y la memoria hacia el resto de la CPU.
- 36 LEDs: el registro en rojo, la casilla de memoria en blanco y `X=M`, `>A`, `>M` y `NUM` en amarillo.
- Chips en TSSOP, RAM en SOP-32, redes de resistencias y conectores de 1,27 mm por debajo. Cada pieza lleva su número de LCSC.

Patillaje, tiempos, el puente `JP1`, consumo, piezas y medidas: [`placas/datasheets/CQ-RM16_Rev0.1.pdf`](placas/datasheets/CQ-RM16_Rev0.1.pdf).

## La palabra de control

Son 36 bits que salen del decodificador y van a todos los bloques:

| Bits | Señal |
|---|---|
| 0 | esALU |
| 1 | PARA |
| 2 | SALTO_C |
| 3 | SALTO_R |
| 4 | GUARDA_R |
| 5 | BANCO_RAM |
| 6 | BANCO_ROM |
| 7 | GRABA_PROG |
| 8 | GUARDA_C |
| 9 | A_TECLA |
| 10 | SI_CARRY |
| 11 | SI_NO_CARRY |
| 12 | ROTAR_SI |
| 13 | ROTAR_NO |
| 14 | ENCADENAR_SI |
| 15 | ENCADENAR_NO |
| 16 | A_R |
| 17 | selA (0 número, 1 RES) |
| 18 | enA (se escribe A) |
| 19 | enC |
| 20 | weM (se escribe M) |
| 21 | enB |
| 22 | weN |
| 23-25 | J |
| 26-30 | O (operación) |
| 31 | bit X |
| 32 | bit Y |
| 33 | HOLD (este ciclo es de hold) |
| 34 | HOLD-T (hold de la tecla) |
| 35 | HOLD-R (hold de la pila R) |

Los bits 1 a 16 son los cables de la ROM de sistema, en el orden de `sistema.json`.

## Velocidad

Son cálculos con los peores casos de las hojas de datos de cada chip; no hay nada medido todavía. En cada ciclo la señal tiene que atravesar, una detrás de otra:

1. la ROM de programa;
2. la ROM de la ALU;
3. la ALU (con un sumador de 4 chips en cadena);
4. la lógica de salto;
5. la llegada al PC.

Con ROMs de 70 ns (SST39SF010A), la ALU en chips tarda unos 395 ns desde que le llega la operación y el ciclo entero sale de unos 620 ns: **1,6 MHz**, más rápido que un Commodore 64 o un Apple II. Con una 28C256 (150 ns) bajaría a unos 1,3 MHz. El desglose de la ALU, chip a chip, está en su datasheet.

Si algún día hace falta más velocidad, hay tres opciones:

- **Sumadores más rápidos.** Los 74F283 tienen el mismo patillaje que los 74HC283 y dejan el ciclo en unos 500 ns (2 MHz).
- **Sacar la ROM de la ALU del camino.** Se graban sus 8 señales ya traducidas junto a cada instrucción, en una ROM de programa más ancha.
- **Ejecutar desde la RAM de programas** si es una SRAM rápida.

## Qué falta

- Pedir la placa de la ALU y probarla con un tester: otra placa con un ESP32 que mete operaciones, lee el resultado y también graba ROMs.
- Pasar el resto de bloques de Digital a chips 74HC reales (la ALU, A y M y B y N ya están), con los mismos tests.
- Comparar también M, N y el carry ciclo a ciclo, y probar con programas aleatorios.
- Decidir si los movimientos (`A => C`, `M => B`) dejan de pisar el carry.
- Contar chips, medir la ruta crítica de la CPU entera y montar la CPU mínima.
- Vídeo en hardware: la señal VGA de 640×480 a 60 Hz, cómo comparten la CPU y el vídeo la RAM de pantalla, y modos con tiles más adelante.
- Teclado en hardware (PS/2 o matriz, con o sin cola) y el BASIC (Croquetium BASIC).

Cambios ya decididos que todavía no están en el emulador ni en los circuitos:

- La pila R pasa a 256 niveles, con una instrucción nueva `A => R` para usarla también como pila de datos.
- Almacenamiento en cartuchos de flash, sin microcontrolador: 2 MB cada uno y dos ranuras.

## De dónde sale cada idea

- [Ben Eater, ordenador de 8 bits en protoboard](https://eater.net/8bit): montaje por módulos con chips 74xx, reloj con 555 y la instrucción HLT.
- [Nand2Tetris](https://www.nand2tetris.org/): la ALU de Hack con sus señales zx, nx, zy, ny, f, no; el registro A como puntero a M; los saltos sin registro de flags.
- [Digital, de Helmut Neemann](https://github.com/hneemann/Digital): el simulador de los circuitos.

Hecho por Javier Meneses Perez.
