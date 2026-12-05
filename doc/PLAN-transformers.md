# BasicRNA: plan del bloque de transformers (páginas 19 a 24)

Escrito el 4 de diciembre de 2026 en Claude web, después de cerrar el bloque de
atención (14 a 18). Revisado el mismo día con el análisis de OpenAI que pasó
Miguel; los cambios aprobados están incorporados. Las páginas van en `TRANSF/`
(D57) y su teoría en `TRANSF/doc/`.

Lo que dice «demostrado» se sigue de las fórmulas; lo que dice «conocido» viene
de la literatura; lo demás es propuesta de Claude y se mide antes de
especificar cada página. Las cifras de la 19 están en su especificación.

## El criterio

- BasicRNA muestra los elementos esenciales: qué es cada pieza y qué hace.
  Cómo cambia el resultado al variar los hiperparámetros va a SuiteRNA
  (TalleAttn y TalleTransf). Decidido por Miguel.
- Ninguna página entrena. Los pesos se dan colocados a mano o hallados por
  búsqueda, como en el bloque de atención, y la página no dice que la red los
  aprendió.
- Una idea por página; cada página existe por un límite de la anterior.
- Lo que el alumno ya sabe de la 14 a la 18 (consulta, clave, valor, softmax,
  varias cabezas) no se vuelve a enseñar: se usa.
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
| se le suma la posición | 16 y 20 |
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
| 23 | la máscara causal y el siguiente símbolo | una capa no puede usar lo que otra cabeza de la misma capa acaba de calcular |
| 24 | dos capas: la cabeza de inducción | (fin del bloque) |

## Decisiones de todo el bloque

**El vector de cada momento** (aprobado por Miguel, 4 dic 2026). Cada momento
es un vector x_t de dimensión fija en todo el bloque, partido en planos de R²
con nombre: «símbolo», «posición», «lo consultado» y los que hagan falta.
Al principio sólo están ocupados algunos planos; las capas escriben en los
demás. Es una suma directa de subespacios. En un transformer convencional el
embedding y la posición se suman en el mismo espacio; aquí van en planos
distintos, y la página y la teoría lo dicen como simplificación. La dimensión
total se fija en la especificación de la 20, que es donde entra la posición.
La 24 puede pedir un plano más: la salida lee el plano del símbolo y la segunda
capa escribe lo que copia.

**La normalización** (aprobado por Miguel, 4 dic 2026). Pre-LN: se normaliza
antes de cada subcapa, x ← x + F(N(x)), de modo que la suma residual queda
como camino directo. La normalización es RMSNorm: divide el vector entre la
raíz del promedio de sus cuadrados, sin restar la media. LayerNorm, que resta
la media de todas las componentes, mezclaría los planos, y con dos
componentes deja sólo un signo: (a, b) pasa a (±1, ∓1). La teoría explica
LayerNorm y por qué aquí no se usa.

**El producto punto** mide compatibilidad, no parecido: un vector puede tener
con otro un producto mayor que consigo mismo (en la 19, fresa·uva = 1.235 y
fresa·fresa = 1.0525). Las páginas dicen «compatibilidad»; la teoría dice que
el coseno mediría parecido.

## Página 19. Del símbolo al vector

Especificada en `ESPEC-19-Embedding.md`. Resumen: el embedding es una tabla
E de 8 × 2 (el plano del símbolo), dada a mano; buscar es multiplicar por un
one-hot; el producto punto es la compatibilidad; con un número por palabra
a lo más 4 de 8 palabras encuentran a su pareja, con dos números las 8. La
suma con la posición pasa a la 20.

## Página 20. Tres matrices desde el mismo vector

**Hereda.** El vector x_t: el plano del símbolo de la 19 y el de la posición
de la 16.

**El límite que resuelve.** En la 14 a la 18 la consulta, la clave y el valor
salen de fuentes diseñadas a mano: la marca, el ángulo ψ, el píxel. En un
transformer las tres salen del mismo x_t:
q_t = W_Q·x_t, k_t = W_K·x_t, v_t = W_V·x_t.

**Lo que muestra.**
- El giro φ de la 15 es una matriz de rotación dentro de W_Q (demostrado).
- La atención por posición de la 16 y la 17 es W_Q y W_K actuando sólo sobre el
  plano de la posición; la atención por contenido actúa sobre el plano del
  símbolo.

**La tarea.** Una pregunta de contenido, como «¿apareció antes un símbolo del
mismo grupo que el último?». Cuidado: el último momento, si es a la vez
consulta y clave, se encuentra a sí mismo. Opciones: excluir el propio momento,
agregar un símbolo de consulta al final, o una tarea donde encontrarse a sí
mismo no conteste. Se decide al especificar.

**Por medir.** Errores de la tarea con las matrices propuestas y con su
control; la dimensión total del vector.

## Página 21. La conexión residual y la normalización

**El límite que resuelve.** Si lo consultado sustituye a x_t, el momento pierde
su propio símbolo. La 17 lo resolvió sin decirlo: comparaba v_t con r_t, y v_t
venía de fuera de la atención.

**La idea.**
- La residual, en Pre-LN: x_t ← x_t + W_O·Atención(N(x))_t. W_O escribe lo
  consultado en el plano «lo consultado» sin borrar los demás.
- La normalización N es RMSNorm (decisión de bloque). La página muestra qué
  hace: el vector antes y después, y su raíz del promedio de los cuadrados.
- El camino del gradiente por la suma no pasa por la normalización ni se
  multiplica por factores: es el papel de la línea de la celda en la 12 y la
  13 con el olvido abierto (conocido). Va en la teoría, no en la página.

**La tarea.** La de la 17, «¿igual al anterior?»: después de la residual el
momento t guarda su píxel y el del anterior.

## Página 22. La red por posición

**El límite que resuelve.** «¿Igual al anterior?» con las dos cosas guardadas
en el momento es la función XNOR de dos componentes (XOR sería «¿distintos?»):
no la separa una recta (demostrado), así que una salida lineal no basta.

**La idea.** Una red pequeña con una capa oculta, aplicada a cada momento por
separado con los mismos pesos en todos. La atención recupera; la red por
posición transforma lo que tiene cada momento. Lleva su propia residual, en
Pre-LN.

**Por medir.** La red mínima que contesta en todas las tiras (sugerencia: 2
neuronas ocultas ReLU) y su control (sin capa oculta no baja de cierto número
de errores).

## Página 23. La máscara causal y el siguiente símbolo

**El límite que resuelve.** Hasta aquí la red contesta una pregunta sobre la
tira. Para generar, cada momento predice el símbolo siguiente, y no puede
mirarlo.

**La idea.**
- La máscara causal: antes del softmax, a los puntajes hacia momentos futuros
  se les suma −∞ (no se tocan los pesos ya normalizados); la matriz de atención
  queda triangular. Resuelve también el momento 1 de la 17, cuya consulta daba
  la vuelta al círculo y apuntaba al 7: con la máscara el momento 1 sólo se ve
  a sí mismo.
- La salida sobre el vocabulario: el producto punto del vector del momento con
  el renglón de cada símbolo (la misma tabla E, transpuesta) y un softmax dan
  una probabilidad por símbolo.
- La predicción autorregresiva: un botón agrega el símbolo predicho a la tira y
  la red vuelve a correr.

**Dos demostraciones separadas.**
- La máscara, con una prueba contrafactual: se fija un prefijo, se cambia lo
  que viene después, y la predicción del prefijo no cambia con máscara y sí
  cambia sin ella. Hace falta una configuración en la que sin máscara la
  atención sí mire el futuro: se mide.
- La generación, con una regla fija de sucesor (cada símbolo tiene un
  siguiente), que sólo necesita el símbolo actual.

**Abierto.** Si hace falta un símbolo de inicio (BOS): en la 23 el momento 1
se ve a sí mismo y basta; se decide en la 24, donde «el anterior» del momento
1 no existe.

## Página 24. Dos capas: la cabeza de inducción

**El límite que resuelve.** Una capa puede tener varias cabezas, pero ninguna
puede usar lo que otra cabeza de la misma capa acaba de calcular. Copiar lo que
siguió la vez anterior («… A B … A → B») compone dos operaciones: primero
saber qué símbolo precedió a cada momento, después buscar dónde estuvo antes
el símbolo actual.

**La idea.**
- Capa 1: una cabeza que mira el momento anterior (la de la 17) escribe por la
  residual, en cada momento j, el símbolo que lo precedió.
- Capa 2, en el momento actual t (símbolo A): la consulta es el símbolo
  actual; la clave de cada momento j es «el símbolo que precedió a j»; el valor
  de j es el símbolo de j mismo. La cabeza encuentra el j precedido por A y
  copia el símbolo de j, que es B, el que siguió a la coincidencia, no el que
  coincidió.
- La salida de la 23 lo predice.

La cabeza de inducción clásica compone estas dos operaciones en dos capas
(conocido: Olsson y otros, 2022). No se afirma que ninguna red de una capa
pueda resolver la tarea: se mide si la configuración de una capa que
propongamos la resuelve. Es la página donde se ve el bloque completo, con la
normalización y la residual en su lugar; no compara profundidades.

**Por medir.** Errores con dos capas y con la configuración de una capa
(control), en tiras de 7 con el vocabulario de la 19.

## Abierto en todo el bloque

- La dimensión total de x_t (en la 20) y cómo cabe en 1196 × 940.
- Las tareas de la 20 y la 23.
- El símbolo de inicio (en la 24).
- Quién construye cada página, Claude en el chat o CC. Se decide en cada una.

## Fuera del bloque

La página de la matriz de información de Fisher está especificada aparte
(`ESPEC-MatrizFisher.md`) y se construye después de este bloque.
