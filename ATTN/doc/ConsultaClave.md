# Consulta, clave y valor en el plano: la teoría de la página 15

Este documento acompaña a `15-ConsultaClave.html`. Explica lo que en clase se
dice de palabra, para quien no estuvo. Usa los mismos símbolos que la página.
Sigue a `Consultar.md`, el de la página 14.

Las cifras las mide la página al abrirse; las midió también Claude Code (CC) en
Node.js, sobre todas las tiras de 4 y de 6 flechas. Lo que se sigue de las
fórmulas sin medir se marca como demostrado.

## 1. La tarea

La tira es de flechas. Cada flecha apunta en una de cuatro direcciones:

    →  0°      ↑  90°      ←  180°      ↓  270°

La última flecha **pregunta** y las anteriores **responden**. Hay tres tareas,
y las tres preguntan por la última flecha:

| tarea | pregunta |
|---|---|
| La misma | ¿Apareció antes la misma flecha? |
| La girada | ¿Apareció antes la flecha girada 90° (en sentido antihorario)? |
| La opuesta | ¿Apareció antes la flecha opuesta? |

Los datos son las 256 tiras de 4 flechas (todas) y una muestra de 40 tiras de 6.

## 2. Qué cambia respecto de la página 14

En la 14 la consulta era un número fijo, q, y la clave era la marca, que venía
dada en la entrada: a la red le decían dónde mirar. Aquí:

- **la consulta sale de la tira:** es la última flecha, girada;
- **la clave sale de lo que hay en cada momento:** es la flecha misma;
- **la consulta, las claves y los valores son vectores de dos componentes**, no
  números.

## 3. Las flechas como vectores

Cada flecha se escribe como el punto del círculo de radio 1 en su dirección:

  e(θ) = (cos θ, sin θ).

Así → = (1, 0), ↑ = (0, 1), ← = (−1, 0) y ↓ = (0, −1). La página construye estos
cuatro vectores con 0 y ±1 exactos; la razón está en la sección 9.

**El producto punto de dos flechas es el coseno del ángulo entre ellas:**

  e(θ)·e(θ′) = cos θ·cos θ′ + sin θ·sin θ′ = cos(θ − θ′).

| las dos flechas son | producto punto |
|---|---|
| iguales | 1 |
| perpendiculares | 0 |
| opuestas | −1 |

En la 14, con números, sólo había dos casos: mismo signo o signo contrario.
Aquí aparece un tercero, el perpendicular, y con una consulta girada a medias
(por ejemplo 12°) el producto puede valer cualquier número entre −1 y 1.

## 4. Consulta, clave y valor

- **La consulta (q)** es la última flecha girada un ángulo φ (el giro):
  q = e(θ_T + φ). Con φ = 0° busca la misma flecha; con 90°, la girada; con
  180°, la opuesta.
- **La clave** de cada flecha anterior j es la flecha misma, e_j.
- **El valor** de cada flecha anterior también es la flecha misma, e_j.

**El puntaje** de cada anterior es

  s_j = β·(q·e_j) = β·cos(θ_j − θ_T − φ),

donde β (la concentración) es un número que no es negativo.

**Los pesos** salen del softmax, como en la 14:

  α_j = e^(s_j) / Σ_i e^(s_i).

**Lo encontrado** es la suma de los valores pesados:

  o = Σ_j α_j·e_j.

**La salida** compara lo encontrado con lo buscado:

  r = q·o,  ŷ = σ(a·r + c),

y contesta «Sí» cuando a·r + c ≥ 0. Con a = 6 y c = −3, eso es r ≥ 0.5.

### Cómo se lee la notación general en dimensión 2

| En general | En la página 15 |
|---|---|
| consulta, clave y valor son vectores de dimensión d_k y d_v | son vectores del plano: d_k = d_v = 2 |
| la consulta sale de la entrada con una matriz aprendida (W_Q) | sale de la última flecha con un giro fijo φ |
| la clave sale de la entrada con una matriz aprendida (W_K) | es la flecha misma |
| el valor sale de la entrada con una matriz aprendida (W_V) | es la flecha misma: W_V es la identidad |
| puntaje qᵀk_j / √d_k | β·(q·e_j) |
| resultado c = Σ α_j v_j (vector de contexto) | o = Σ α_j e_j |
| a la salida, una capa lineal lee c | se compara o con lo buscado: r = q·o |

## 5. El giro φ es una matriz

Girar un vector del plano un ángulo φ es multiplicarlo por la matriz de rotación

  R(φ) = [ cos φ   −sin φ ]
         [ sin φ    cos φ ]

Entonces q = R(φ)·e_T, y el puntaje es

  s_j = β·(R(φ)·e_T)·e_j.

Entre la flecha que pregunta (e_T) y la que responde (e_j) hay una sola matriz,
β·R(φ). En el transformer, entre la entrada que pregunta y la que responde
están las dos matrices de consulta y de clave, y lo que importa es su producto
(W_Q·W_Kᵀ). Aquí ese producto es una rotación multiplicada por β (o su
transpuesta, según se escriban los vectores como renglones o como columnas). Por eso un
solo parámetro, φ, decide qué se busca, y un solo cambio de φ pasa de una tarea
a otra.

## 6. La concentración β

Con β = 0 todos los puntajes valen 0 y todas las anteriores pesan igual: la red
promedia. Mientras más grande es β, más se concentra el peso en las anteriores
que más se parecen a la consulta.

En el transformer los puntajes se dividen entre √d_k, la raíz de la dimensión
de las claves, para que no crezcan con la dimensión. Aquí β hace el mismo
papel al revés: multiplica. Con d_k = 2 el factor del transformer valdría
1/√2 = 0.707, y se puede pensar que β ya lo incluye.

## 7. Lo encontrado es un punto dentro del círculo

Como los pesos son positivos y suman 1, o es el centro de masa de las flechas
anteriores, cada una con su peso. Por eso o queda dentro del círculo (dentro de
la figura que forman las anteriores sobre él), nunca afuera.

- Con β = 0, o es el promedio de las anteriores, y suele quedar cerca del centro.
- Con β grande, o salta a la anterior que más se parece a la consulta.

La comparación r = q·o es la proyección de o sobre q: qué tanto avanzó lo
encontrado en la dirección de lo buscado. La página dibuja la raya del umbral
perpendicular a q, a la distancia 0.5 del centro.

### Ejemplo: la tira con la que abre la página

La tira es → ← ↑ → y la tarea es «La misma», con φ = 0°, a = 6 y c = −3. La
última flecha pregunta por →, que sí apareció antes (la primera). La respuesta
correcta es «Sí».

| β | α de → | α de ← | α de ↑ | o | r | ŷ | contesta |
|---|---|---|---|---|---|---|---|
| 0 | 0.333 | 0.333 | 0.333 | (0, 0.333) | 0 | 0.047 | No |
| 1 | 0.665 | 0.090 | 0.245 | (0.575, 0.245) | 0.575 | 0.611 | Sí |
| 6 | 0.998 | 0.000 | 0.002 | (0.998, 0.002) | 0.998 | 0.952 | Sí |

Con β = 0 la flecha buscada (→) y su opuesta (←) se cancelan, y sólo queda la
tercera parte de ↑, que es perpendicular a lo buscado: r = 0. (Cifras de
Claude, en Node.js.)

## 8. Cuándo acierta

### Sin la buscada, nunca dice «Sí» (demostrado)

Con φ en el ángulo de la tarea (0°, 90° o 180°): si la flecha buscada no
aparece, cada anterior es perpendicular u opuesta a q,
así que q·e_j vale 0 o −1. Entonces r = Σ α_j·(q·e_j) ≤ 0, que nunca llega a 0.5.
Los errores sólo pueden ser tiras con la buscada a las que la red les dice «No».

### Con la buscada, hace falta concentrarse (demostrado)

Con umbral 0.5, el peor caso en las tiras de 4 es la buscada contra dos
opuestas. Con x = e^β, sus pesos son x, 1/x y 1/x (entre la suma), y

  r = (x − 2/x) / (x + 2/x) > 0.5  cuando  x² > 6,  es decir,  β > ½ ln 6 = 0.896.

En las tiras de 6, el peor caso es la buscada contra cuatro perpendiculares:

  r = x / (x + 4) > 0.5  cuando  x > 4,  es decir,  β > ln 4 = 1.386.

### La dilución

| | 4 flechas (256) | 6 flechas (4096) |
|---|---|---|
| tienen la buscada | 148 | 3124 |
| errores con β = 0, mejor umbral | 44 | 628 |
| β mínimo sin errores, umbral 0.5 | 0.90 | 1.39 |

Con β = 1.0 hay 0 errores en las 256 tiras de 4, pero 1620 en las 4096 de 6, y
18 o 19 (según la tarea) en la muestra de 40. Es la misma lección de la 14:
con más momentos compitiendo por el peso, hace falta mirar más concentrado.

### El giro elige la tarea

Con β = 5, a = 6 y c = −3, en las tiras de 6, cada tarea tiene 0 errores con su
φ y 1688 de 4096 con el φ de cualquiera de las otras dos. Las soluciones que
trae la página (β = 6, a = 6, c = −3, y φ = 0°, 90° o 180°) dan 0 errores en
todas las tiras de 4 y de 6, con confianza mínima 0.9498 en la clase correcta.

## 9. Una nota de aritmética

La página construye las flechas con 0 y ±1 exactos, no con Math.cos y Math.sin.
Con β = 0 muchas tiras distintas dan exactamente el mismo r, y una regla de
umbral no puede separarlas. Pero en binary64 cos 90° no da 0 sino 6·10⁻¹⁷, y
esa diferencia, que no existe en la red, separaría los empates. Con cos y sin,
la cuenta «errores con β = 0 y mejor umbral» en las tiras de 4 da 36 (35 en «La
opuesta») en lugar de 44 (medido por CC).

## 10. Lo que se simplifica

1. **Sólo la última flecha pregunta.** En un transformer pregunta cada momento;
   eso es la página 17.
2. **Las proyecciones no se aprenden.** El giro φ hace el papel de W_Q·W_Kᵀ, y
   W_V es la identidad.
3. **La salida compara** lo encontrado con lo buscado (r = q·o) en lugar de
   leerlo con una capa lineal.
4. **β multiplica** los puntajes donde el transformer los divide entre √d_k.

## 11. El límite: la red no sabe el orden

Lo encontrado es una suma, y una suma no cambia si se reordenan sus términos
(demostrado). Si se revuelven las flechas anteriores, o, r y ŷ quedan iguales.
Por eso la red no puede contestar preguntas como «¿cuál fue la primera
flecha?». Eso lo resuelve la página 16, dándole a cada momento un vector de
posición.

## 12. Puente con la literatura

### La forma matricial

En Vaswani y otros (2017):

  Atención(Q, K, V) = softmax(Q·Kᵀ / √d_k)·V.

En la página 15, con los vectores escritos como renglones:

- Q es 1×2: el renglón q;
- K es (T − 1)×2: un renglón por flecha anterior;
- V = K, porque el valor es la flecha misma;
- Q·Kᵀ es 1×(T − 1): un renglón de puntajes, que la página multiplica por β.

La matriz de atención sigue siendo un renglón, porque hay una sola consulta. En
la 17 aparece completa.

### Correspondencia de nombres

| Página 15 | En la literatura |
|---|---|
| q = R(φ)·e_T | consulta (query) |
| e_j como clave | clave (key) |
| e_j como valor | valor (value) |
| β·(q·e_j) | puntaje de compatibilidad (score), producto punto escalado |
| β | inverso de la temperatura del softmax |
| α_j | peso de atención |
| o | vector de contexto |
| β·R(φ) | el producto W_Q·W_Kᵀ |

### Referencias

- D. Bahdanau, K. Cho, Y. Bengio. *Neural Machine Translation by Jointly
  Learning to Align and Translate*. 2014. arXiv:1409.0473.
- M.-T. Luong, H. Pham, C. D. Manning. *Effective Approaches to Attention-based
  Neural Machine Translation*. 2015. arXiv:1508.04025.
- A. Vaswani y otros. *Attention Is All You Need*. 2017. arXiv:1706.03762.
- G. Brauwers, F. Frasincar. *A General Survey on Attention Mechanisms in Deep
  Learning*. IEEE Transactions on Knowledge and Data Engineering.
  arXiv:2203.14263.
- M. Phuong, M. Hutter. *Formal Algorithms for Transformers*. 2022.
  arXiv:2207.09238.
