# BasicRNA: plan del bloque de atención (páginas 14 a 18)

Escrito el 27 de noviembre de 2026, en Claude web, después de la revisión de
Claude Code (CC) a `INICIO-bloque-atencion.md`. Sustituye la tabla de la
secuencia de ese documento.

Quién midió cada cifra:

- **Medido por Claude en el chat:** Python, binary64, sobre todas las tiras
  que se nombran. Los programas no están en el repositorio.
- **Medido por CC:** Python, en su revisión.
- **De la especificación anterior** (`ESPEC-14-Atencion.md`, la de las cuatro
  flechas): medido en JavaScript; el documento no dice quién. Claude recomprobó
  en el chat cuatro de sus cifras: 148 de 256, 36 errores, 1620 de 4096 y 0 de
  256. Las cuatro coinciden.
- **Demostrado:** se sigue de las fórmulas, sin medir.

## La secuencia

Una idea por página. Cada página existe por un límite de la anterior.

| Página | Idea | Tarea | Límite que deja para la siguiente |
|---|---|---|---|
| 14 | Consultar en lugar de guardar | el marcado | la consulta es fija y la clave es la marca, que da la entrada |
| 15 | Consulta, clave y valor en el plano | las cuatro flechas | no sabe el orden |
| 16 | Atención y posición | el primero | pregunta un solo momento |
| 17 | Autoatención | ¿igual al anterior? | una cabeza consulta un solo lugar a la vez |
| 18 | Varias cabezas | dos marcas | (fin del bloque) |

Queda para un bloque siguiente, de transformers: la red por posición, las
conexiones residuales, la normalización, la máscara causal y la predicción
autorregresiva.

**El dibujo propio del bloque** es la matriz de atención: una fila por
consulta, una columna por momento, y cada fila suma 1. Al seleccionar una
celda se iluminan la consulta, la clave, el producto punto y lo que aporta el
valor. En la 14, la 15 y la 16 hay una sola consulta, así que la matriz es un
renglón; en la 17 aparece completa.

**Regla heredada de la especificación anterior:** lo que se calcula no se
selecciona como parámetro. Las líneas de atención van en gris pizarra, sin
azul ni rojo, y su grosor es α contra un tope fijo de 1.

## Página 14. Consultar en lugar de guardar

**Hereda.** La tarea «el marcado» de la 12 y la 13: una tira de píxeles
(blanco 0, negro 1) y una marca, una segunda entrada que vale 1 en un solo
momento. Los datos: las 896 tiras de 7 y las 40 tiras de 40. El valor de cada
momento es el candidato de la 12 sin lazo, v_t = tanh(2·píxel_t − 1), que vale
+0.76 o −0.76. La salida es ŷ = σ(4·r).

**El límite que resuelve.** La celda de la 12 guarda: la compuerta de entrada
se abre con la marca y la memoria lleva el píxel hasta el final. Con el sesgo
de olvido b_f = 6 acierta todo; con b_f = 1 olvida y falla en 10 de las 40
tiras de 40 (medido por Claude en el chat). Guardar obliga a decidir al
escribir; consultar decide al leer.

**La red.** Para cada momento t:

- puntaje s_t = q·m_t, donde m_t es la marca (0 o 1) y q es el único número
  que mueve el alumno;
- peso α_t = e^(s_t) / Σ_j e^(s_j), y los pesos suman 1;
- lo consultado r = Σ_t α_t·v_t;
- la salida ŷ = σ(4·r), y la clase es 1 cuando r ≥ 0.

**Lo demostrado.**

- El momento marcado recibe el peso e^q / (e^q + T − 1), donde T es el largo
  de la tira. No depende de dónde está la marca.
- Como todos los valores miden lo mismo (0.76), si ese peso pasa de 1/2 el
  signo de r es el del píxel marcado. Eso pasa cuando q > ln(T − 1):
  q > ln 6 = 1.79 en la tira de 7, y q > ln 39 = 3.66 en cualquier tira de 40,
  no sólo en las 40 de la muestra.
- El límite es justo: en el peor caso, todos los demás píxeles son contrarios
  al marcado. Medido por Claude en el chat, en las 896 tiras de 7: con q = 1.79
  hay 14 errores; con q = 1.80, 0. Con q = 0 (promedio simple) hay 308, y con
  q = 1, 98.
- La derivada de r respecto del valor de cada momento es α_t: un solo factor,
  sin el producto de factores de la 9 y la 13.

**Lecciones que dice la página.** La celda falla por distancia; la atención
falla por dilución: con la tira más larga hay más competidores y hace falta un
q mayor. En esta tarea la recurrente no aporta nada, porque basta el candidato
sin lazo. Eso justifica quitarla en la 15.

**El dibujo.** El desenrollado de la 12 y la 13, con ŷ calculada desde todos
los momentos y no sólo desde el último. Debajo, la matriz como renglón: los
α_t.

**Por medir.** Los errores en las 40 tiras de 40 con q entre ln 6 y ln 39 (por
ejemplo, q = 3). Con eso la página muestra la dilución con cifras de su propia
muestra.

**Abierto.**

- El nombre del archivo. Sugerencia: `14-Consultar.html`.
- Si la celda que olvida se dibuja junto a la atención o sólo se cita con su
  cifra. Sugerencia: sólo la cifra, para que la página tenga un solo dibujo.

## Página 15. Consulta, clave y valor en el plano

**Hereda.** La especificación anterior completa (`ESPEC-14-Atencion.md`). Ese
documento queda como especificación de la 15, con los cambios de abajo.

**El límite que resuelve.** En la 14 la consulta es un número fijo, y la clave
es la marca, que viene dada en la entrada. Aquí la consulta sale de la entrada
misma: la última flecha de la tira pregunta y las anteriores responden.

**La red** (de la especificación anterior). Cada flecha es su dirección en el
círculo unitario, e(θ) = (cos θ, sin θ), con θ en 0°, 90°, 180° o 270°.

- la consulta q = e(θ_T + φ): la última flecha girada un ángulo φ;
- el puntaje de cada anterior s_j = β·(q·e_j) = β·cos(θ_j − θ_T − φ);
- el peso α_j = softmax(s)_j;
- lo encontrado o = Σ α_j·e_j, un punto dentro del círculo;
- r = q·o y ŷ = σ(a·r + c).

Cuatro parámetros: φ (hacia dónde mira), β (qué tan fijamente: la temperatura
del softmax), a y c (la salida, como siempre). El giro φ hace el papel del
producto de las matrices de consulta y clave.

**Tres tareas:** «¿apareció antes la misma flecha?» (φ = 0°), «¿la girada
90°?» (φ = 90°) y «¿la opuesta?» (φ = 180°).

**Lo medido** (especificación anterior; recomprobado por Claude donde se
dice arriba).

- Con β = 0 (promedio) hay 36 errores de 256 tiras de 4 con el mejor umbral.
- Con umbral 0.5 (a = 6, c = −3), el β mínimo sin errores es ½ ln 6 = 0.896 con
  4 flechas y ln 4 = 1.386 con 6. Con β = 1.0 hay 0 errores de 256 y 1620 de
  4096. Es la misma dilución de la 14, ahora con otro mecanismo.
- La solución escrita β = 6, a = 6, c = −3 da 0 errores en todas las tiras de
  4 y de 6.

**Cambios respecto de la especificación anterior.**

1. **El valor.** CC propone agregar un valor distinto de la clave. Claude
   sugiere no agregarlo: en la 14 la clave (la marca) y el valor (el píxel) ya
   eran distintos, y en la 16 y la 17 vuelven a serlo (la posición y el
   píxel). La 15 dice en una línea que aquí el valor es la flecha misma (V es
   la identidad). Así la 15 no agrega una pieza que no usa.
2. **«Barajar las anteriores»** se mueve a la 16.
3. **«Sin codificación de posición»** y **«varias cabezas fuera»** ya no son
   simplificaciones de la serie: son la 16 y la 18.
4. **La decisión «no habrá una página que entrene esta red»** se mantiene para
   la 15. El entrenamiento del bloque se decide en la 16.

**Abierto** (heredado de la especificación anterior): mapa, galería o ambos;
cómo se mueve φ y las unidades de su deslizador; el recorrido de β y su sorteo
inicial; la semilla y el muestreo de las 40 tiras de 6. También el nombre del
archivo. Sugerencia: renombrar la especificación a
`ESPEC-15-ConsultaClave.md` y la página a `15-ConsultaClave.html`. (La especificación está
hoy en el Project de Claude web, en `claude/ESPEC-15-ConsultaClave.md`.)

## Página 16. Atención y posición

**Hereda.** Una sola consulta, como en la 14 y la 15. El gesto «barajar» de la
especificación anterior. La tarea «el primero» de la 9: ¿el primer píxel de la
tira es negro?

**El límite que resuelve.** Con una consulta fija, lo consultado es el mismo
para cualquier permutación de la tira (demostrado: la suma Σ α_t·v_t no cambia
si se reordenan sus términos). Por eso «el primero» no se puede contestar.

**Lo medido** (Claude en el chat, las 128 tiras de 7).

- **Sin posición.** Cualquier red que no distinga el orden ve sólo cuántos
  píxeles negros tiene la tira. La mejor regla con esa información comete 44
  errores de 128. Es una cota para toda red insensible al orden, no sólo para
  ésta.
- **Con posición en el plano.** A cada momento t se le da el vector
  p_t = e(t·ω), un punto del círculo como las flechas de la 15, con ω = 360°/7.
  La clave es p_t, el valor es el píxel (v_t = tanh(2·píxel_t − 1)) y la
  consulta es q = β·e(k·ω), que apunta al momento k por el que se pregunta.
  Con β = 4: 0 errores para «el primero», 0 para «el último» y 0 para «el
  cuarto». Con β = 2: 8 errores en cada una.

**Lo que dice la página.** La marca de la 14 era una posición dada como
entrada; aquí la posición es un vector, y la consulta elige el momento girando
en el círculo. La recurrente es la otra forma de dar orden: el orden está en
el lazo.

**Por medir.**

- El candidato a entrenar. La recurrente de la 9 aprende «el primero» en 2 de
  20 arranques (cabecera de la 9). Se mediría si la atención con posición lo
  aprende con la misma tasa y los mismos datos. Los parámetros serían el
  ángulo de la consulta y β.
- Qué pasa con tiras de 40. Con ω = 360°/7 la posición da la vuelta completa
  en 7 momentos, así que en 40 se repite. Hay que decidir si la 16 usa sólo
  tiras de 7 o elige otro ω.

**Abierto.**

- Si la 16 entrena (sería la única del bloque) o no.
- Cómo se muestran los dos estados, con y sin posición, y el botón «barajar».

## Página 17. Autoatención

**Hereda.** La posición en el plano de la 16. El giro de la 15 como producto
de las matrices de consulta y clave.

**El límite que resuelve.** En la 16 pregunta un solo momento. Aquí pregunta
cada momento, y la matriz de atención aparece completa: 7 filas por 7
columnas.

**La tarea.** Para cada momento t de 2 a 7: ¿su píxel es igual al del momento
anterior?

**La red.** La consulta del momento t es su posición girada un paso hacia
atrás: q_t = β·e((t − 1)·ω). El puntaje con la clave del momento j es
β·cos((j − (t − 1))·ω). Es el giro φ de la 15, con φ = −ω. Lo consultado r_t
es casi el valor del momento anterior, y la salida compara: la clase es «igual»
cuando v_t·r_t > 0. Es la comparación r = q·o de la 15, ahora con valores.

**Lo medido** (Claude en el chat, las 128 tiras de 7, 6 preguntas por tira:
768 en total), con ω = 360°/7.

- β = 2: 48 errores de 768.
- β = 4: 0 errores; el menor |v_t·r_t| es 0.215.
- β = 8: 0 errores; el menor |v_t·r_t| es 0.476.

En la matriz completa la solución se ve como una diagonal corrida un lugar.

**Gesto.** Apagar la posición y barajar: la matriz se permuta junto con la
tira, y las respuestas también (la salida se permuta igual que la entrada).

**Abierto.**

- Qué hace el momento 1, que no tiene anterior. Con ω = 360°/7 su consulta
  apunta al momento 7. Opciones: no preguntar en el momento 1 (sugerencia), o
  mostrar que la respuesta ahí no tiene sentido.
- Si la salida por momento se dibuja como una columna de neuronas o como un
  renglón debajo de la matriz.

## Página 18. Varias cabezas

**Hereda.** La tarea «el marcado» con dos marcas distintas, A y B, en
momentos distintos. Datos: las 5376 tiras de 7 (las 128 tiras, con A y B en
cada par de posiciones distintas).

**La pregunta.** ¿El píxel marcado con A es 1 y el marcado con B es 0?

**Lo que se sabe.**

- **Con la restricción (a), una cabeza no basta (demostrado).** Si la clave sale
  sólo de las marcas y el valor es lineal en el píxel y las marcas, sin
  productos entre ellos, lo consultado crece con el píxel A y con el píxel B a
  la vez, y la pregunta pide que crezca con uno y baje con el otro.
- **Sin la restricción, una cabeza basta.** Medido por CC y recomprobado por
  Claude: con puntaje 2·píxel + 10·(marca A) + 10·(marca B) y valor
  píxel − 3·(marca B), 0 errores de 5376; el control sin el píxel en el
  puntaje, 1344. Medido por Claude: con la clave sin el píxel pero con valor
  píxel·(marca A − marca B), que tiene un producto, también 0 errores.
- **Con dos cabezas**, una que consulta A y otra que consulta B, los pesos de
  salida pueden tener signos distintos y la pregunta se contesta. Sin medir.

**Dos salidas** (propuestas por CC; Claude agregó la segunda condición de la
(a)):

- **(a)** Fijar como regla del bloque que la clave sale sólo de la marca o de
  la posición, y que el valor es lineal en lo que entra. Es lo que pasa en un
  transformer cuando la representación de cada momento es una suma de vectores
  (uno por el píxel, otro por la marca). El alumno tiene que aceptar la regla.
- **(b)** Buscar una tarea en la que una cabeza falle aunque la clave dependa
  del contenido. No hay ninguna medida todavía.

**Abierto.** Elegir entre (a) y (b), después de buscar una tarea para (b).

## Decisiones de todo el bloque

**Decidido.**

- La secuencia y el orden de la tabla de arriba (posición en la 16,
  autoatención en la 17), propuestos por CC y aceptados.
- El título de la 14 es «Consultar en lugar de guardar», y se compara con la
  celda que olvida (b_f = 1).
- La especificación anterior de las cuatro flechas pasa a ser la 15.
- Se conservan las convenciones del primer bloque: un archivo HTML por página,
  sin dependencias; Canvas 2D y binary64; splitmix32 con semillas fijas;
  verificaciones antes de crear ningún lienzo, cada una con un control
  negativo que tiene que fallar; párrafo corto de entrada.

**Abierto.**

- Si alguna página entrena. La candidata es la 16.
- (a) o (b) en la 18.
- Quién construye cada página, Claude en el chat o CC. Se decide en cada una.

## Siguiente trabajo

Escribir la especificación de la 14 (hoy en el Project de Claude web, en
`claude/ESPEC-14-Consultar.md`) con sus cifras medidas, incluida la que falta
(los errores en las 40 tiras de 40 con q entre ln 6 y ln 39). Para medirla en
el chat hace falta el código exacto de splitmix32 de las páginas, o que CC la
mida con el código del repositorio.
