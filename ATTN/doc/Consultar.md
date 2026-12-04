# Consultar en lugar de guardar: la teoría de la página 14

Este documento acompaña a `14-Consultar.html`. Explica lo que en clase se dice
de palabra, para quien no estuvo. Usa los mismos símbolos que la página, así
que se puede leer con la página abierta.

Las cifras que aparecen aquí las mide la página misma al abrirse (si alguna no
coincide, la página no arranca). Lo que se sigue de las fórmulas sin medir se
marca como demostrado.

## 1. La tarea

Es la misma de las páginas 12 y 13, «el marcado».

- **La tira.** Una sucesión de T píxeles, cada uno blanco (0) o negro (1). El
  largo T es 7 o 40.
- **La marca.** Una segunda entrada en cada momento, m_t, que vale 1 en un solo
  momento y 0 en los demás. Señala el píxel por el que se pregunta.
- **La pregunta.** ¿El píxel marcado es negro?

Los datos son las 896 tiras de 7 (las 128 tiras posibles, con la marca en cada
una de las 7 posiciones) y una muestra de 40 tiras de 40.

## 2. Guardar o consultar

La celda LSTM de la página 12 resuelve la tarea **guardando**. Lee la tira
momento por momento. Cuando llega la marca, la compuerta de entrada se abre y
el píxel entra a la memoria; después, la memoria lo lleva hasta el final, y la
salida se calcula desde el último momento. Guardar obliga a decidir al
escribir: en el momento marcado hay que saber que ese píxel importa.

El problema es la distancia. Si la compuerta de olvido deja escapar un poco en
cada paso, lo guardado se borra antes de llegar al final. Con el sesgo de olvido
b_f = 6 la celda casi no olvida y acierta en todas las tiras. Con b_f = 1 olvida:
acierta en las 896 tiras de 7, pero falla en 10 de las 40 tiras de 40, donde el
píxel marcado puede estar muy lejos del final.

La página 14 resuelve la misma tarea **consultando**. No hay memoria: ningún
momento recibe nada del anterior. Al final, la red vuelve a mirar todos los
momentos a la vez y toma una mezcla de sus valores, con más peso en el que le
interesa. Consultar decide al leer.

## 3. Consulta, clave y valor

### En general

Un mecanismo de atención trabaja con tres cosas:

- **El valor** (v_t) de cada momento t: lo que ese momento tiene para dar.
- **La clave** (k_t) de cada momento: lo que se compara para decidir si ese
  momento interesa.
- **La consulta** (q): lo que se busca.

Se compara la consulta con cada clave usando el producto punto qᵀk_t. A ese
número se le llama puntaje (s_t): mientras más se parecen la consulta y la
clave, mayor es el puntaje. Los puntajes se convierten en pesos que suman 1, y
el resultado es la suma de los valores pesados.

En la teoría, la consulta, las claves y los valores son vectores. La dimensión
de las consultas y las claves se llama d_k, y la de los valores, d_v. No hay que
confundirlas con el número de momentos, que aquí es T.

### En la página 14

Aquí d_k = 1 y d_v = 1: **la consulta, las claves y los valores son números**.

- **La clave** de cada momento es su marca: k_t = m_t, que vale 0 o 1.
- **El valor** sale del píxel: v_t = tanh(2·píxel_t − 1). Vale +0.762 si el píxel
  es negro y −0.762 si es blanco. Es el candidato de la página 12 sin su lazo.
- **La consulta** es un número q, el único que mueve el alumno.

### Cómo se lee la notación general con dimensión 1

| En general | En la página 14 |
|---|---|
| consulta, clave y valor son vectores q, k_t, v_t | son números q, m_t, v_t |
| puntaje s_t = qᵀk_t (producto punto) | s_t = q·m_t (multiplicación de dos números) |
| norma de la consulta ‖q‖ | valor absoluto \|q\| |
| el ángulo entre q y k_t puede ser cualquiera | sólo hay dos casos: mismo signo o signo contrario |
| en el transformer, los puntajes se dividen entre √d_k | √1 = 1: no cambia nada |
| pesos α_t = softmax(s)_t | igual |
| resultado r = Σ α_t·v_t, un vector | igual, un número |
| r queda dentro de la figura que forman los v_t | r queda entre el menor y el mayor v_t: entre −0.762 y +0.762 |

## 4. Los pesos

### El softmax, paso a paso

Para convertir los puntajes en pesos:

1. Se calcula e^(s_t) para cada momento. Así todos quedan positivos, y un puntaje
   mayor da un número mucho mayor.
2. Se suman todos: Z = Σ_j e^(s_j).
3. Cada peso es su parte de la suma: α_t = e^(s_t) / Z.

Los pesos son positivos y suman 1. El resultado de la consulta es

  r = Σ_t α_t·v_t,

y la salida es ŷ = σ(4·r), donde σ es la sigmoide. La red contesta «Sí» cuando
r ≥ 0.

### El peso del momento marcado (demostrado)

El momento marcado tiene puntaje q·1 = q, y los demás tienen q·0 = 0. Entonces
e^(s_t) vale e^q en el marcado y e^0 = 1 en cada uno de los otros T − 1. La suma
es Z = e^q + T − 1, y los pesos son:

- el marcado: α_m = e^q / (e^q + T − 1);
- cada uno de los otros: 1 / (e^q + T − 1).

No depende de dónde está la marca: sólo de q y del largo T.

Tres casos:

- **q = 0.** Todos los puntajes valen 0 y todos los pesos valen 1/T. La red
  promedia los valores.
- **q > 0.** El marcado pesa más que cada uno de los otros. Mientras más grande
  es q, más se concentra el peso en él.
- **q < 0.** El marcado pesa menos que cada uno de los otros.

### Ejemplo: la tira con la que abre la página

La tira es 1010010 (T = 7) y la marca está en el momento 1, cuyo píxel es negro.
La respuesta correcta es «Sí».

| q | Z | α del marcado | α de cada otro | r | ŷ | contesta |
|---|---|---|---|---|---|---|
| 0 | 7 | 0.143 | 0.143 | −0.109 | 0.393 | No |
| 1 | 8.718 | 0.312 | 0.115 | +0.063 | 0.562 | Sí |
| 1.79 | 11.99 | 0.500 | 0.083 | +0.253 | 0.734 | Sí |
| 4 | 60.60 | 0.901 | 0.017 | +0.661 | 0.934 | Sí |

Con q = 0 se equivoca porque la tira tiene más blancos (4) que negros (3), y el
promedio sale negativo.

## 5. Cuándo acierta

### La regla (demostrado)

Sea C el número de píxeles no marcados que son contrarios al marcado, y F el
número de los que coinciden con él. Entonces C + F = T − 1.

En r, el marcado aporta e^q·v_m / Z. Los F que coinciden suman su valor con el
mismo signo y los C contrarios lo restan, cada uno con peso 1/Z. Todos los
valores miden lo mismo (0.762), así que el signo de r es el del píxel marcado
cuando

  e^q + F > C,  es decir,  e^q > C − F.

Si C − F ≤ 0, la red acierta con cualquier q, incluso negativo, porque e^q
siempre es positivo. Si C − F ≥ 1, acierta cuando
q > ln(C − F). En el ejemplo de arriba, C = 4 y F = 2, así que basta q > ln 2 =
0.69: por eso con q = 1 ya contesta bien.

### El peor caso

El peor caso es que todos los demás píxeles sean contrarios: C = T − 1, F = 0.
Entonces hace falta e^q > T − 1, es decir, q > ln(T − 1). Es lo mismo que pedir
que el marcado pese más que todos los demás juntos: α_m > 1/2.

- Con T = 7: q > ln 6 = 1.7918. En la página, el deslizador avanza de 0.01 en
  0.01: con q = 1.79 todavía hay 14 errores en las 896 tiras, y con q = 1.80 hay 0.
- Con T = 40: q > ln 39 = 3.6636, para cualquier tira de 40, no sólo las de la
  muestra.

### Dilución y distancia

En la muestra de 40, la tira más difícil es la 28 (la que dibuja la página):
tiene C = 27 y F = 12, así que necesita q > ln 15 = 2.71. Errores en las 40 tiras
de 40 según q:

| q | 0 | 1 | 2 | 2.5 | 2.71 |
|---|---|---|---|---|---|
| errores | 16 | 14 | 4 | 1 | 0 |

Con la tira más larga hace falta un q mayor, porque más momentos compiten por
el peso. A eso se le llama **dilución**: aunque cada momento no marcado pese
poco, juntos pueden pesar más que el marcado.

Las dos formas fallan por razones distintas:

- **La celda falla por distancia.** Lo guardado se borra en el camino hasta el
  final. Lo que importa es qué tan lejos está el píxel marcado.
- **La atención falla por dilución.** El camino no existe, porque se mira todo a
  la vez. Lo que importa es cuántos momentos compiten por el peso.

## 6. La señal de error (demostrado)

Para entrenar, hace falta saber cuánto cambia la salida si cambia el valor de
un momento. Aquí

  ∂r/∂v_t = α_t.

Es un solo factor por momento, sea cual sea su lugar en la tira. En las páginas
9 y 13 la señal tenía que viajar hacia atrás momento por momento, y en cada uno
se multiplicaba por un factor (en la 13, por la compuerta de olvido f). Con
muchos factores menores que 1, la señal se desvanece. Aquí no hay camino que
recorrer, así que no hay producto.

## 7. Lo que no puede hacer una consulta de un solo número

Con un solo número, el puntaje q·m_t crece o decrece con la clave, según el
signo de q. Por eso la consulta sólo puede preferir la clave mayor (q > 0) o la
menor (q < 0). No puede preferir una clave intermedia. Aquí no hace falta,
porque las claves sólo valen 0 o 1, pero es un límite real.

Hay otro límite: la clave es la marca, y la marca viene dada en la entrada. La
red no decide qué buscar; se lo dicen. En la página 15 las claves son vectores
del plano, la consulta puede apuntar a cualquier dirección y sale de la tira
misma.

Y una observación sobre esta tarea: aquí la recurrente no aporta nada, porque
cada valor sale sólo de su píxel. Por eso la página 15 la quita.

## 8. Puente con la literatura

### La página 14 como caso vectorial

Cada momento se puede escribir como un vector de dos componentes:

  x_t = (píxel_t, marca_t).

Con eso:

- **la clave** es la segunda componente: k_t = (0 1)·x_t = m_t. Es una matriz de
  proyección de una sola fila;
- **el valor** sale de la primera componente: v_t = tanh(2·píxel_t − 1). Aquí no
  es una matriz, porque lleva un tanh, pero toma sólo la primera componente.

Es decir: una parte de lo que entra sirve para localizar (la marca) y otra para
recuperar (el píxel). En un transformer pasa lo mismo, con vectores de cientos
de componentes, y las matrices de proyección se aprenden.

### La forma matricial

En Vaswani y otros (2017) la atención se escribe con matrices:

  Atención(Q, K, V) = softmax(Q·Kᵀ / √d_k)·V.

Cada renglón de Q es una consulta, cada renglón de K una clave y cada renglón de
V un valor. El softmax se aplica a cada renglón de Q·Kᵀ, que es la matriz de
atención: un renglón por consulta, una columna por momento, y cada renglón suma
1.

En la página 14, Q es 1×1 (el número q), K es T×1 (la columna de marcas) y V es
T×1 (la columna de valores). Entonces Q·Kᵀ es 1×T: la matriz de atención es un
renglón, que es el que dibuja la página abajo.

### Correspondencia de nombres

| Página 14 | En la literatura |
|---|---|
| q | consulta (query) |
| m_t | clave (key) |
| v_t | valor (value) |
| s_t = q·m_t | puntaje de compatibilidad (score); en Luong (2015), la forma «producto punto» |
| α_t | peso de atención (attention weight, alignment) |
| r | vector de contexto (context vector) |

En Bahdanau y otros (2014) el puntaje no es un producto punto: lo calcula una
red pequeña (atención aditiva). Luong y otros (2015) proponen el producto punto,
que es el que usa esta página y el transformer.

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
