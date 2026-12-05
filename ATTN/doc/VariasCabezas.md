# Varias cabezas: la teoría de la página 18

Este documento acompaña a `18-VariasCabezas.html`, la última página del bloque
de atención. Explica lo que en clase se dice de palabra, para quien no estuvo.
Usa los mismos símbolos que la página. Sigue a `Consultar.md` (la 14),
`ConsultaClave.md` (la 15), `Posicion.md` (la 16) y `Autoatencion.md` (la 17).
Al final resume el bloque.

Las cifras las mide la página al abrirse; las midió también Claude Code (CC) en
Node.js sobre las 128 tiras de 7. Lo que se sigue de las fórmulas sin medir se
marca como demostrado.

## 1. El límite de una cabeza

Una **cabeza** es una forma de consultar: en esta página, un ángulo y una
concentración. Mira una relación (en la 17, «el anterior») y entrega un solo
número. Si la pregunta necesita dos cosas de lugares distintos, una cabeza las
tiene que mezclar en ese número.

## 2. La tarea

¿El primer píxel es negro **y** el último blanco? En las 128 tiras de 7, la
respuesta es «Sí» en 32: el primero y el último están fijos y los 5 de en medio
son libres (2⁵ = 32).

## 3. La red

La de la 16, con dos cabezas que comparten las claves (las posiciones), los
valores (los píxeles) y la concentración β. Cada cabeza h tiene su ángulo ψ_h:

  α_ht = e^(β·cos((t−1)·ω − ψ_h)) / Σ_j e^(β·cos((j−1)·ω − ψ_h)),
  r_h = Σ_t α_ht·v_t.

La salida combina los resultados de las cabezas con un peso para cada una:

  una cabeza:   ŷ = σ(u₁·r₁ + c),
  dos cabezas:  ŷ = σ(u₁·r₁ + u₂·r₂ + c),

y dice «Sí» cuando el número dentro de σ es mayor o igual que 0.

**La regla del bloque: el valor es el píxel.** Así fue en la 14, la 16, la 17 y
aquí. La demostración de la sección 4 depende de ella.

## 4. Una cabeza no basta (demostrado)

**Paso 1: lo que entrega una cabeza sube con cualquier píxel negro.** Las
claves son posiciones, así que los pesos α_1t no dependen de los píxeles, y
todos son positivos. Si un píxel pasa de blanco a negro, su valor pasa de −0.762
a +0.762 y r₁ = Σ α_1t·v_t sube. Ningún píxel lo hace bajar.

**Paso 2: la salida sigue a r₁.** Si u₁ > 0, la salida crece con r₁; si u₁ < 0,
decrece. En los dos casos, la salida va en el mismo sentido para todos los
píxeles: o crece con todos, o decrece con todos.

**Paso 3: la pregunta pide sentidos distintos.** La respuesta correcta sube
cuando el primer píxel se vuelve negro y baja cuando el último se vuelve negro.

- Si la salida crece con todos: se toman las 64 tiras con el primero negro y se
  forman 32 parejas que sólo difieren en el último. En cada pareja la respuesta
  correcta es «Sí» con el último blanco y «No» con el último negro; la red, al
  poner negro el último, no puede bajar. En cada pareja hay al menos un error:
  32 errores como mínimo.
- Si decrece con todos: lo mismo con las parejas que sólo difieren en el
  primero, con el último blanco: otra vez al menos 32.

**Paso 4: 32 se alcanza.** Contestar siempre «No» comete exactamente 32
errores. Así que la mejor cabeza sola no es mejor que no mirar nada.

CC lo confirmó con una búsqueda sobre el ángulo (cada grado), β (de 0 a 12 cada
0.1), el signo de u₁ y el umbral: ningún estado baja de 32.

**Dos controles medidos (β = 4).** Con dos cabezas que suman (u₁ y u₂ del mismo
signo), 32 errores: las dos crecen con todos los píxeles, y la suma también.
Con dos cabezas en el mismo ángulo, 32: r₁ = r₂ y la red es una sola cabeza
con peso u₁ + u₂ (demostrado).

## 5. Dos cabezas sí

La solución de la página:

- la cabeza 1 mira la posición 1 (ψ₁ = 0°);
- la cabeza 2 mira la posición 7 (ψ₂ = 308.57°);
- β = 4, u₁ = 6, u₂ = −6, c = −2.4.

La cabeza 1 trae casi el valor del primer píxel, y entra **sumando**; la cabeza
2 trae casi el del último, y entra **restando**. La salida mira la diferencia
r₁ − r₂: es grande sólo cuando el primero es negro y el último blanco.

Con β = 4, r₁ − r₂ vale al menos 0.581 en las 32 tiras «Sí» y a lo más 0.231 en
las 96 «No» (medido por CC). La solución pone el umbral en −c/6 = 0.4, dentro de
ese hueco: 0 errores, con confianza mínima 0.734 en la clase correcta.

**El β mínimo sube a 2.90** (con 2.89, 2 errores; medido por CC), contra 2.2743
en la 16 y la 17. La razón, que infiero de las fórmulas sin haberla medido
aparte: la posición 1 y la 7 son vecinas en el círculo, así que cada cabeza le
da también algo de peso a lo que mira la otra (0.152 con β = 4). En r₁ − r₂ esa
mezcla resta: el primero y el último entran con 0.685 − 0.152 = 0.533 cada uno, en
lugar de 0.685. Hace falta concentrarse más.

## 6. Lo que pasa en el transformer

En Vaswani y otros (2017), cada cabeza i tiene sus propias matrices de consulta,
clave y valor, y entrega un vector:

  cabeza_i = Atención(Q·W_i^Q, K·W_i^K, V·W_i^V).

Las salidas de las cabezas se ponen una junto a otra y una matriz W_O las mezcla:

  MultiHead(Q, K, V) = Concat(cabeza_1, …, cabeza_h)·W_O.

En la página, cada cabeza entrega un número, «ponerlas una junto a otra» da el
vector (r₁, r₂), y W_O es la columna (u₁, u₂). Que u₁ y u₂ puedan tener signos
distintos es lo que permite que una cabeza sume y otra reste.

### Lo que se simplifica

1. Cada cabeza tiene sólo su ángulo; comparte claves, valores y β con la otra.
   En el transformer cada cabeza tiene sus tres matrices.
2. Cada cabeza entrega un número, no un vector.
3. Las claves son sólo la posición y los valores sólo el píxel.

### Por qué importa la regla «el valor es el píxel»

La demostración usa dos hechos: los pesos no dependen de los píxeles (porque la
clave es la posición) y el valor sube con el píxel. Si la clave dependiera del
contenido, o el valor pudiera mezclar el píxel con la posición con productos,
una sola cabeza podría bastar. En la versión con marcas que estudió el plan del
bloque, una cabeza con el píxel en el puntaje dio 0 errores (medido por CC y
recomprobado por Claude, registrado en `PLAN-atencion.md`). En un transformer
real las claves sí dependen del contenido; la razón para tener varias cabezas
no es que una sea incapaz en todos los casos, sino que cada una puede
especializarse en una relación distinta.

## 7. El bloque de atención, en resumen

| página | idea | lo que deja pendiente |
|---|---|---|
| 14 | Consultar en lugar de guardar: al final se mira todo y se mezcla con pesos que suman 1 | la consulta es fija y la clave viene dada |
| 15 | Consulta, clave y valor como vectores del plano; la consulta sale de la tira | no sabe el orden |
| 16 | La posición como vector; la consulta elige el momento | pregunta un solo momento |
| 17 | Autoatención: pregunta cada momento; la matriz de atención completa | una cabeza mira una relación |
| 18 | Varias cabezas: cada una consulta otra cosa y la salida las combina | (fin del bloque) |

**Lo que sigue: el bloque de transformers.** La red por posición (la de la
página 2, aplicada a cada momento), las conexiones residuales, la
normalización, la máscara causal y la predicción de un momento a partir de los
anteriores.

## Referencias

- A. Vaswani y otros. *Attention Is All You Need*. 2017. arXiv:1706.03762.
- M. Phuong, M. Hutter. *Formal Algorithms for Transformers*. 2022.
  arXiv:2207.09238.
- G. Brauwers, F. Frasincar. *A General Survey on Attention Mechanisms in Deep
  Learning*. IEEE Transactions on Knowledge and Data Engineering.
  arXiv:2203.14263.
