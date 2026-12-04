# Autoatención: la teoría de la página 17

Este documento acompaña a `17-Autoatencion.html`. Explica lo que en clase se
dice de palabra, para quien no estuvo. Usa los mismos símbolos que la página.
Sigue a `Consultar.md` (la 14), `ConsultaClave.md` (la 15) y `Posicion.md`
(la 16).

Las cifras las mide la página al abrirse; las midieron también Claude y Claude
Code (CC) en Node.js sobre las 128 tiras de 7. Lo que se sigue de las fórmulas
sin medir se marca como demostrado.

## 1. Qué cambia respecto de la página 16

En la 16 había una sola consulta, que el alumno apuntaba a mano a un momento.
Aquí **pregunta cada momento**: cada uno forma su propia consulta, mira toda la
tira (incluido él mismo) y obtiene su propio resultado. La tira se consulta a
sí misma; por eso se llama autoatención.

Con varias consultas, los pesos ya no forman un renglón sino una **matriz de
atención**: una fila por cada momento que pregunta, una columna por cada
momento que responde, y cada fila suma 1.

## 2. La tarea

Para cada momento t, del 2 al 7: ¿su píxel es igual al del momento anterior? El
momento 1 no pregunta, porque no tiene anterior. Son 6 preguntas por tira y 768
en las 128 tiras de 7.

## 3. La red

Con ω = 360°/7 = 51.43° y los momentos t, j = 1, …, 7:

- **la clave** de cada momento es su posición, p_j = e((j − 1)·ω), como en la 16;
- **el valor** es su píxel, v_j = tanh(2·píxel_j − 1) = ±0.762;
- **la consulta** del momento t es su propia posición girada un ángulo φ (el
  giro) y multiplicada por β (la concentración): q_t = β·R(φ)·p_t.

El puntaje, los pesos y lo consultado de cada fila son

  s_tj = q_t·p_j = β·cos((j − t)·ω − φ),
  α_tj = e^(s_tj) / Σ_k e^(s_tk),
  r_t = Σ_j α_tj·v_j.

La salida del momento t compara su propio valor con lo que consultó:

  ŷ_t = σ(4·v_t·r_t),

y dice «igual» cuando v_t·r_t ≥ 0. Si v_t y r_t tienen el mismo signo, el píxel
del momento se parece a lo que encontró.

## 4. Un solo giro para todos

El giro φ es **el mismo para todos los momentos**. No hay siete consultas
independientes: hay una regla, «gira tu posición φ», que cada momento aplica a
la suya.

Con φ = −ω (un paso hacia atrás), la consulta de cada momento es la posición
del anterior: q_t = β·R(−ω)·p_t = β·p_(t−1). Es la propiedad de `Posicion.md`:
moverse un momento es girar la posición ω.

En el transformer pasa lo mismo. La consulta de cada posición sale de su vector
con la misma matriz W_Q, y la clave con la misma W_K. Escribiendo los vectores
como renglones, con P la matriz de 7×2 cuyas filas son las posiciones:

  Q = β·P·R(φ)ᵀ,  K = P,  Q·Kᵀ = β·P·R(φ)ᵀ·Pᵀ.

La matriz de puntajes completa sale de un solo producto. Comparada con la del
transformer, X·W_Q·W_Kᵀ·Xᵀ, la matriz β·R(φ)ᵀ hace el papel del producto
W_Q·W_Kᵀ, como en la 15.

### La matriz tiene diagonales constantes (demostrado)

El puntaje s_tj depende sólo de la diferencia j − t (y de φ y β), no de t y j
por separado. Por eso cada fila de la matriz es la anterior corrida un lugar:
los números se repiten a lo largo de cada diagonal. Se ve en la página: con la
solución, 0.685 en la diagonal corrida, 0.152 en las dos de junto, y así.

## 5. Las cifras

| estado | errores de 768 |
|---|---|
| φ = 0°, β = 4 | 384 |
| φ = −ω, β = 2 | 48 |
| φ = −ω, β = 2.27 | 12 |
| φ = −ω, β = 2.28 o más | 0 |
| sin posición, cualquier φ y β | 264 |

**Con φ = 0 (demostrado).** Cada momento se mira a sí mismo con peso 0.685
(β = 4). Como pasa de 1/2, r_t tiene el signo de v_t, y la red siempre dice
«igual». Se equivoca en todas las parejas distintas: 6 × 64 = 384.

**Con φ = −ω (demostrado).** Cada fila es el problema de la 16 con la consulta
en la posición del anterior. Si el peso del anterior pasa de 1/2, el signo de r_t
es el del píxel anterior, sean cuales sean los demás, y la salida acierta. El β
mínimo es el de la 16, 2.2743. Por la simetría de giro, cada fila comete los
errores que la 16 comete en una tarea, así que el total es 6 veces el de la 16:
con β = 2, 6 × 8 = 48; con β = 2.27, 6 × 2 = 12.

**Sin posición.** Todas las claves son iguales, todas las filas valen 1/7 y
todos los momentos consultan el mismo promedio. La red dice «igual» cuando el
píxel del momento coincide con el color de la mayoría de la tira, lo cual no
tiene que ver con el anterior: 264 errores (medido).

## 6. La vuelta del círculo

Las posiciones están en un círculo, así que la 7 queda junto a la 1. Con la
solución, la consulta del momento 2 apunta a la posición 1, y sus vecinas son la
2 y la 7: el momento 2 le da 0.152 de peso al momento 7. Es un efecto de usar una
sola frecuencia (ver `Posicion.md`, sección 8). No cambia ninguna respuesta,
porque el anterior se lleva más de la mitad del peso.

## 7. La equivariancia

Sin posición, la salida de cada momento depende sólo de su propio píxel y del
promedio de la tira, que no depende del orden. Entonces, si se barajan los
píxeles, las salidas se barajan de la misma manera (demostrado). A esta
propiedad se le llama **equivariancia ante permutaciones**.

En general: si X es la matriz con una fila por momento y M es una matriz de
permutación, la autoatención sin información de posición cumple

  Atención(M·X) = M·Atención(X).

Reordenar la entrada reordena la salida, y nada más. Por eso, sin posición,
ninguna autoatención puede contestar preguntas sobre el orden.

En la página, «Barajar» mueve los píxeles y deja las posiciones en su lugar.
Con la posición encendida eso no es una permutación de toda la entrada (las
posiciones no se mueven), y no se le llama equivariancia. Si se permutaran
juntos los píxeles y las posiciones, las salidas se permutarían igual, pero eso
ya no es una pregunta interesante.

## 8. La matriz de atención no es una matriz de adyacencia

La diagonal corrida no dice que cada momento esté «conectado» sólo con el
anterior. Todas las celdas tienen peso positivo: el softmax nunca da cero. La
diagonal es el lugar donde se concentra el peso. Al leer matrices de atención de
modelos reales conviene recordarlo: un peso pequeño no es una ausencia.

## 9. Lo que se simplifica

1. **La consulta, la clave y el valor no salen de un mismo vector.** En el
   transformer, cada momento tiene un vector (contenido más posición) y de él
   salen los tres con matrices aprendidas. Aquí la consulta y la clave salen
   sólo de la posición y el valor sólo del píxel.
2. **No hay máscara causal.** Cada momento puede mirar también los momentos
   siguientes, como en el codificador del transformer. En un modelo que genera
   texto un momento a la vez, se prohíbe mirar adelante: antes del softmax se
   pone s_tj = −∞ para j > t, y entonces α_tj = 0. Eso es del bloque de
   transformers.
3. **Una sola cabeza.** Una cabeza consulta una sola relación a la vez («el
   anterior»). Varias cabezas, cada una con su giro, es la página 18.
4. **Las posiciones con una sola frecuencia** (sección 6).

## 10. Puente con la literatura

| Página 17 | En la literatura |
|---|---|
| q_t, una por momento | las filas de Q |
| p_j como clave | las filas de K |
| v_j | las filas de V |
| la matriz de α | la matriz de atención, softmax(Q·Kᵀ / √d_k) |
| r_t, uno por momento | las filas de la salida de la atención |
| β·R(φ)ᵀ, la misma para todos | W_Q·W_Kᵀ, la misma para todas las posiciones |

### Referencias

- A. Vaswani y otros. *Attention Is All You Need*. 2017. arXiv:1706.03762.
- M. Phuong, M. Hutter. *Formal Algorithms for Transformers*. 2022.
  arXiv:2207.09238.
- G. Brauwers, F. Frasincar. *A General Survey on Attention Mechanisms in Deep
  Learning*. IEEE Transactions on Knowledge and Data Engineering.
  arXiv:2203.14263.
