# BasicRNA: plan del bloque de transformers (páginas 19 a 24)

Escrito el 4 de diciembre de 2026 en Claude web, después de cerrar el bloque de
atención (14 a 18). Las páginas van en `TRANSF/` y su teoría en `TRANSF/doc/`.

Nada de este plan está medido todavía. Lo que dice «demostrado» se sigue de
las fórmulas; lo que dice «conocido» viene de la literatura; lo demás es
propuesta de Claude y se mide antes de especificar cada página.

## El criterio

- BasicRNA muestra los elementos esenciales: qué es cada pieza y qué hace.
  Cómo cambia el resultado al variar los hiperparámetros va a SuiteRNA
  (TalleAttn y TalleTransf). Decidido por Miguel.
- Ninguna página entrena. Los pesos se dan colocados a mano o hallados por
  búsqueda, como en el bloque de atención.
- Una idea por página; cada página existe por un límite de la anterior.
- Se conservan las convenciones de la serie: un archivo HTML sin
  dependencias, Canvas 2D, binary64, verificaciones con control negativo antes
  de crear ningún lienzo, entrada de dos frases y un renglón de fórmulas, pie
  de a lo más dos frases, etiquetas como cajas medidas.

## La cadena completa

Un transformer que sólo predice el siguiente símbolo (sólo decodificador), de
la entrada a la salida, y dónde se ve cada pieza:

| pieza | dónde |
|---|---|
| el símbolo se vuelve vector (embedding) | 19 |
| se le suma la posición | 16 y 19 |
| de ese vector salen consulta, clave y valor (W_Q, W_K, W_V) | 20 |
| la atención y su matriz | 14 a 17 |
| varias cabezas | 18 |
| la conexión residual y la normalización | 21 |
| la red por posición | 22 |
| la máscara causal | 23 |
| la salida sobre el vocabulario y la predicción autorregresiva | 23 |
| apilar capas | 24 |

Quedan fuera: el entrenamiento; el escalamiento 1/√d (lo cubre β); la
atención cruzada codificador–decodificador (se menciona en la teoría); la
tokenización.

## La secuencia

| página | idea | límite que deja para la siguiente |
|---|---|---|
| 19 | del símbolo al vector | la consulta, la clave y el valor siguen diseñados a mano |
| 20 | tres matrices desde el mismo vector | lo consultado sustituye al momento y se pierde su propio símbolo |
| 21 | la conexión residual y la normalización | comparar dos cosas guardadas en el momento no es lineal |
| 22 | la red por posición | la red contesta preguntas, no genera |
| 23 | la máscara causal y el siguiente símbolo | con una capa sólo mira una relación a la vez |
| 24 | dos capas: la cabeza de inducción | (fin del bloque) |

## Una decisión de todo el bloque: cómo se dibuja el vector de cada momento

En la 14 a la 18 cada momento llevaba un número (el valor era el píxel) o un
punto del plano. En un transformer cada momento es un vector x_t de varias
componentes, y aquí crece de página en página: el símbolo (2), la posición
(2), lo que escribe la atención (2).

**Sugerencia:** x_t se dibuja como planos de R² puestos uno al lado del otro,
cada uno con su nombre («símbolo», «posición», «lo consultado»). Sumar dos
vectores que viven en planos distintos es lo mismo que ponerlos juntos; la
teoría lo dice en una línea. Así no se mezclan en un solo plano el símbolo y
la posición, que es lo que pasaría si se sumaran en R².

## Página 19. Del símbolo al vector

**Hereda.** Las flechas de la 15, que ya eran vectores de R² puestos a mano, y
la posición en el círculo de la 16.

**El límite que resuelve.** Con más de dos símbolos un solo número no sirve: si
se numeran, el producto de dos números no dice si los símbolos se parecen.

**La idea.** El embedding es una tabla E con un renglón por símbolo del
vocabulario; cada renglón es un punto de R².

- Buscar en la tabla es multiplicar: el vector con un 1 en el lugar del símbolo
  y 0 en los demás (one-hot), por E, da su renglón. Es una capa lineal sin
  sesgo (demostrado). La matriz se escribe como arreglo.
- Los símbolos que se usan parecido quedan cerca, y el producto punto mide el
  parecido: es el mismo producto de la consulta con la clave.
- x_t = el renglón del símbolo junto con la posición p_t de la 16.

**El ejemplo.** Un vocabulario de 8 símbolos en dos grupos visibles (por
ejemplo, 4 animales y 4 frutas), tratados como nombres: su dibujo no entra en
el cálculo. Si el vector se sacara de los píxeles del icono sería extraer
características, como en la CNN de la 5, y no un embedding.

**Controles.** La tabla abre colocada («aprendida», con los grupos separados)
y el alumno puede arrastrar los puntos. Un clic en un símbolo da su renglón y
su producto punto con los demás.

**Abierto.**
- Palabras o iconos. Sugerencia: palabras cortas, que se proyectan bien.
- El mismo vocabulario en todo el bloque. Sugerencia: sí.

## Página 20. Tres matrices desde el mismo vector

**Hereda.** El vector x_t de la 19.

**El límite que resuelve.** En la 14 a la 18 la consulta, la clave y el valor
salen de fuentes diseñadas a mano: la marca, el ángulo ψ, el píxel. En un
transformer las tres salen del mismo x_t:
q_t = W_Q·x_t, k_t = W_K·x_t, v_t = W_V·x_t.

**Lo que muestra.**
- El giro φ de la 15 es una matriz de rotación dentro de W_Q (demostrado).
- La atención por posición de la 16 y la 17 es W_Q y W_K actuando sólo sobre el
  plano de la posición; la atención por contenido actúa sobre el plano del
  símbolo.

**La tarea.** Por elegir. Sugerencia: una pregunta de contenido, como
«¿apareció antes un símbolo del mismo grupo que el último?», para que la clave
salga del símbolo y no de la posición.

**Por medir.** Errores de la tarea con las matrices propuestas y con su control.

## Página 21. La conexión residual y la normalización

**El límite que resuelve.** Si lo consultado sustituye a x_t, el momento pierde
su propio símbolo. La 17 lo resolvió sin decirlo: comparaba v_t con r_t, y v_t
venía de fuera de la atención.

**La idea.**
- La residual: x_t ← x_t + W_O·r_t. La capa agrega una corrección. W_O escribe lo
  consultado en un plano libre («lo consultado») sin borrar los demás.
- La normalización: se reescala el vector de cada momento a media 0 y
  varianza 1. La página muestra sólo qué hace (el largo del vector antes y
  después); por qué estabiliza una red profunda va a la suite.
- El camino del gradiente por la suma no se multiplica por factores: es el
  papel de la línea de la celda en la 12 y la 13 con el olvido abierto
  (conocido). Va en la teoría, no en la página.

**La tarea.** La de la 17, «¿igual al anterior?»: después de la residual el
momento t guarda su píxel y el del anterior.

## Página 22. La red por posición

**El límite que resuelve.** «¿Igual al anterior?» con las dos cosas guardadas
en el momento es la función XOR de dos componentes: no la separa una recta
(demostrado), así que una salida lineal no basta.

**La idea.** Una red pequeña con una capa oculta, aplicada a cada momento por
separado con los mismos pesos en todos. La atención mezcla entre momentos; la
red por posición procesa lo que tiene cada momento. Lleva su propia residual.

**Por medir.** La red mínima que contesta en todas las tiras (sugerencia: 2
neuronas ocultas) y su control (sin capa oculta no baja de cierto número de
errores).

## Página 23. La máscara causal y el siguiente símbolo

**El límite que resuelve.** Hasta aquí la red contesta una pregunta sobre la
tira. Para generar, cada momento predice el símbolo siguiente, y no puede
mirarlo.

**La idea.**
- La máscara causal: antes del softmax se anulan los pesos hacia momentos
  futuros; la matriz de atención queda triangular. Resuelve también el momento
  1 de la 17, cuya consulta daba la vuelta al círculo y apuntaba al 7.
- La salida sobre el vocabulario: el producto punto del vector del momento con
  el renglón de cada símbolo (la misma tabla E, transpuesta) y un softmax dan
  una probabilidad por símbolo. La misma tabla convierte símbolos en vectores a
  la entrada y vectores en símbolos a la salida.
- La predicción autorregresiva: un botón agrega el símbolo predicho a la tira y
  la red vuelve a correr.

**La tarea.** Sugerencia: una regla fija de sucesor (cada símbolo tiene un
siguiente) que sólo necesita el símbolo actual, para que la página se ocupe de
la máscara, la salida y el lazo.

## Página 24. Dos capas: la cabeza de inducción

**El límite que resuelve.** Con una capa la red mira una relación a la vez.
Copiar lo que siguió la vez anterior («… A B … A → B») necesita dos: primero
saber qué símbolo precedió a cada momento, después buscar dónde estuvo antes
el símbolo actual.

**La idea.** Capa 1: una cabeza que mira el momento anterior (la de la 17)
escribe por la residual el símbolo previo en cada momento. Capa 2: una cabeza
cuya consulta es el símbolo actual y cuya clave es «el símbolo previo» de cada
momento encuentra el lugar y copia su símbolo; la salida de la 23 lo predice.
Que la tarea exige dos capas es conocido (Olsson y otros, 2022, sobre
cabezas de inducción); en esta red pequeña se mide. Es la página donde se ve el
bloque completo, con la normalización y la residual en su lugar; no compara
profundidades.

**Por medir.** Errores con dos capas y con una (control), en tiras de 7 con el
vocabulario de la 19.

## Abierto en todo el bloque

- La dimensión total de x_t y cómo cabe en 1196 × 940 cuando lleva tres planos.
- Las tareas de la 20 y la 23.
- Quién construye cada página, Claude en el chat o CC. Se decide en cada una.

## Fuera del bloque: la matriz de información de Fisher

Pedido por Miguel el 4 dic 2026. En la teoría se habla de los valores
singulares o propios de la matriz de información de Fisher y nunca se ve
construida. Una página atómica: una red pequeña y, a su lado, su matriz de
Fisher, con 3 o 4 modelos fijos de los pequeños. Por definir: qué modelos son
y en qué bloque va.

## Siguiente trabajo

Escribir `ESPEC-19-Embedding.md` con las decisiones de la 19.
