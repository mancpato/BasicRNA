# Atención y posición: la teoría de la página 16

Este documento acompaña a `16-Posicion.html`. Explica lo que en clase se dice
de palabra, para quien no estuvo. Usa los mismos símbolos que la página. Sigue
a `Consultar.md` (la 14) y `ConsultaClave.md` (la 15).

Las cifras las mide la página al abrirse; las midieron también Claude (Python)
y Claude Code (Node.js) sobre las 128 tiras de 7. Lo que se sigue de las
fórmulas sin medir se marca como demostrado.

## 1. El problema: la suma no sabe el orden

En la 14 y la 15 lo consultado es una suma pesada,

  r = Σ_t α_t·v_t.

Si se revuelve la tira, cada momento se lleva su clave y su valor; los pesos se
calculan igual para cada momento y sólo cambian de lugar. La suma tiene los
mismos términos en otro orden, así que r no cambia (demostrado). Esa atención no
puede contestar ninguna pregunta que dependa del orden.

## 2. La tarea

Una tira de 7 píxeles (blanco 0, negro 1) y tres preguntas:

| tarea | pregunta |
|---|---|
| El primero | ¿El primer píxel es negro? |
| El cuarto | ¿El cuarto píxel es negro? |
| El último | ¿El último píxel es negro? |

Los datos son las 128 tiras de 7, todas. «El primero» es la tarea de la página
9, que la recurrente aprende con dificultad.

## 3. Sin posición, lo mejor posible es contar

Una red que no distingue el orden sólo puede usar cuántos píxeles negros tiene
la tira. La mejor regla con esa información es: para cada número de negros (de
0 a 7), contestar lo que más se repite entre las tiras con ese número. Comete
44 errores de 128, en cualquiera de las tres tareas. Es una cota para toda red
insensible al orden, no sólo para ésta.

El promedio de los valores, que es lo que hace la red sin posición, resulta ser
justo esa regla: r es positivo cuando hay 4 o más negros. También comete 44.
Sin posición, la red ya hace lo mejor que se puede hacer; lo que le falta no es
concentrarse más, es información.

## 4. La posición como vector

A cada momento t = 1, …, 7 se le da un punto del círculo de radio 1:

  p_t = e((t − 1)·ω) = (cos((t − 1)·ω), sin((t − 1)·ω)),  con ω = 360°/7 = 51.43°.

Las 7 posiciones quedan repartidas como un reloj, en sentido antihorario: la 1
en 0°, la 2 en 51.43°, la 3 en 102.86°, y así hasta la 7 en 308.57°.

En esta página:

- **la clave** de cada momento es su posición, p_t;
- **el valor** es el de la 14, el píxel: v_t = tanh(2·píxel_t − 1) = ±0.762;
- **la consulta** es q = β·e(ψ): una flecha en el ángulo ψ, de largo β.

Las posiciones pertenecen al lugar, no al píxel. Al barajar la tira, cada píxel
llega a otro lugar y toma la posición de ese lugar.

## 5. Los pesos

El puntaje de cada momento es el producto punto de la consulta con su
posición, que es un coseno, como en la 15:

  s_t = q·p_t = β·cos((t − 1)·ω − ψ).

Los pesos salen del softmax, α_t = e^(s_t) / Σ_j e^(s_j), y la salida es la de la
14: ŷ = σ(4·r), con «Sí» cuando r ≥ 0.

La posición más alineada con la consulta tiene el puntaje mayor. Pero las
vecinas no quedan en cero: a 51.43° el coseno vale 0.62, así que con β chico
también pesan.

### Ejemplo: la consulta exacta con β = 4

Con la consulta en la posición de la tarea (por ejemplo ψ = 0° en «el
primero»), los pesos son (medido por CC):

| distancia a la posición de la tarea | peso de cada una |
|---|---|
| 0 (la de la tarea) | 0.685 |
| 1 posición (las dos vecinas) | 0.152 |
| 2 posiciones | 0.0052 |
| 3 posiciones | 3.4·10⁻⁴ |

La de la tarea se lleva el 68.5 % y sus dos vecinas, el 30.4 % entre las dos.

## 6. Cuándo acierta

### El peor caso (demostrado)

El peor caso es el píxel de la tarea contrario a los otros seis. Con la
consulta exacta, el momento de la tarea tiene puntaje β y el que está a d
posiciones tiene β·cos(d·ω). El signo de r es el del píxel de la tarea cuando
su peso pasa de la suma de los demás:

  e^β > Σ_(d=1..6) e^(β·cos(d·ω)).

Resuelto numéricamente, eso pide β > 2.2743. En las 128 tiras: con β = 2.27 hay
2 errores, y de 2.28 en adelante, 0 (medido por CC).

### Las cifras

| | el primero | el cuarto | el último |
|---|---|---|---|
| sin posición (el promedio) | 44 | 44 | 44 |
| β = 2, consulta exacta | 8 | 8 | 8 |
| β = 4, consulta exacta | 0 | 0 | 0 |
| β = 4, a medio camino hacia el momento siguiente | 32 | 32 | 32 |

### Apuntar al momento equivocado

Si la consulta apunta a otra posición, la red contesta la pregunta de otro
momento. Con la consulta en la posición 2 y la tarea «el cuarto», acierta
justo cuando el segundo y el cuarto píxel coinciden: la mitad de las tiras, 64
de 128. En esos casos acierta, pero por casualidad: está mirando otro píxel.

Concentrar (subir β) y apuntar (elegir ψ) son dos cosas distintas, y hacen
falta las dos.

## 7. Lo que dice de las páginas anteriores

- **La 14.** La marca era una posición dada como entrada: un 1 en el momento que
  importa. Aquí la posición es un vector, y la consulta elige el momento.
- **La 15.** El producto punto es otra vez un coseno, ahora entre la consulta y
  una posición en lugar de entre dos flechas.
- **La recurrente (páginas 7 a 13).** Es la otra forma de dar orden: el orden
  está en el lazo, porque cada momento llega después del anterior.

## 8. Lo que se simplifica

1. **La clave es sólo la posición y el valor sólo el píxel.** En el transformer
   la posición se suma al contenido en un solo vector, y de ese vector salen la
   consulta, la clave y el valor.
2. **Una sola frecuencia.** La codificación de posición del transformer usa
   muchas (sección 9); aquí hay una, ω.
3. **Sólo tiras de 7.** Con ω = 360°/7 la posición da la vuelta completa en 7
   momentos; en una tira de 40 las posiciones se repetirían.
4. **La consulta no sale de la entrada:** el alumno la apunta a mano.

## 9. Puente con la literatura

### La codificación de posición del transformer

En Vaswani y otros (2017), la posición t se codifica con senos y cosenos de
muchas frecuencias. Para cada par de componentes i:

  PE(t, 2i) = sin(t / 10000^(2i/d)),  PE(t, 2i+1) = cos(t / 10000^(2i/d)),

donde d es la dimensión del modelo. Cada par es un punto del círculo que gira
con t, cada uno a su propia velocidad. El vector p_t de esta página es un solo
par, el que gira 51.43° por momento.

### Una propiedad útil: moverse es girar

Pasar del momento t al momento t + m es girar la posición m·ω:

  p_(t+m) = R(m·ω)·p_t,

donde R es la matriz de rotación de la 15. Por eso el puntaje s_t depende sólo
de la diferencia entre el ángulo de la posición y el de la consulta. La página
17 lo usa: cada momento pregunta por el anterior con su propia posición girada
un paso hacia atrás, que es el giro φ de la 15 con φ = −ω.

La codificación rotatoria (RoPE), que usan muchos modelos actuales, aprovecha
la misma propiedad: gira la consulta y la clave según su posición antes del
producto punto, así que el puntaje depende de la distancia entre los dos
momentos.

### Referencias

- A. Vaswani y otros. *Attention Is All You Need*. 2017. arXiv:1706.03762.
- J. Su y otros. *RoFormer: Enhanced Transformer with Rotary Position
  Embedding*. 2021. arXiv:2104.09864.
- G. Brauwers, F. Frasincar. *A General Survey on Attention Mechanisms in Deep
  Learning*. IEEE Transactions on Knowledge and Data Engineering.
  arXiv:2203.14263.
- M. Phuong, M. Hutter. *Formal Algorithms for Transformers*. 2022.
  arXiv:2207.09238.
