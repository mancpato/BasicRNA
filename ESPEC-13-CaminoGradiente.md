# Especificación: «El camino del gradiente en la memoria», página 13

Estado: **diseño cerrado, lista para construir.** Sin puntos por decidir.

- Página 13 de BasicRNA. Archivo `13-CaminoGradiente.html`.
- Título en pantalla: **El camino del gradiente en la memoria**.
- Línea para el `CLAUDE.md`: `13-CaminoGradiente.html  la señal de error en la
  memoria: la recurrente de la 8 contra la celda de la 12`.

Origen: conversación de diseño de BasicRNA del 26 de noviembre de 2026, con la
segunda revisión de OpenAI, donde Miguel aprobó cada decisión. Se dice quién
midió cada cifra. Todas las de esta especificación las midió Claude en el chat,
en Node.js, con aritmética binary64.

## 1. Por qué esta página

- **La 9** muestra que, en la recurrente, la señal de error que llega al primer
  momento es casi nula: cada flecha la multiplica por u·φ′.
- **La 11** muestra que, con varias neuronas, ese factor es una matriz.
- **La 12** construye la celda LSTM a partir de la neurona de la 8, pero no
  calcula la señal de error: sólo la menciona en el guion de clase.

Esta página muestra la razón de ser de la celda: la señal de error viaja hacia
atrás por la línea de la celda multiplicada sólo por f, sin tanh que la apague.
Y muestra los límites: esa señal sólo sobrevive si f está cerca de 1, y no es
toda la señal, porque hay otros caminos.

Consenso de Claude y OpenAI (26 de noviembre de 2026), aprobado por Miguel: la
memoria con compuertas ocupa dos páginas, la 12 y ésta; la atención empieza en
la 14; el entrenamiento de la LSTM queda en TalleRNN.

## 2. La idea

Una sola tira, leída por dos redes que ya existen en la serie:

- **la recurrente de la 8**, con su solución de «el primero»;
- **la celda del paso 4 de la 12**, con su solución de «el marcado».

Para cada una se calcula, en cada momento, cuánto cambiaría la pérdida si se
moviera un poco la memoria de ese momento. Esa cantidad es la señal de error
que llega a la memoria. Se compara cómo se atenúa del último momento al primero.

La página enseña tres cosas, en este orden:

1. **En la recurrente, la señal se desvanece;** en la celda, con f cerca de 1,
   llega casi entera al primer momento.
2. **La celda no elimina el desvanecimiento: lo controla con f.** Al bajar el
   sesgo de olvido, la señal de la celda también se desvanece.
3. **El camino por la línea de la celda no es toda la señal.** Si el candidato
   tiene lazo (mira el estado anterior), aparece un camino más, en el momento
   de escribir, y la señal total deja de coincidir con la del camino directo.

## 3. Las dos redes y lo que se calcula

### La recurrente de la 8

En cada momento t = 1, …, T:

$$ z_t = w\,x_t + u\,h_{t-1} + b, \qquad h_t = \tanh(z_t), \qquad h_0 = 0, $$

con w = 2, u = 3, b = −1. La salida es $\hat y = \operatorname{sig}(v\,h_T + c)$
con v = 4 y c = 0. Pregunta: «¿El primer píxel es 1?».

**Lo que se calcula:** $\delta_t = \partial L/\partial z_t$, la derivada de la
pérdida respecto de la preactivación, como en la 9 (variable `delta`):

$$ \delta_T = (\hat y - y)\,v\,\varphi'(z_T), \qquad
   \delta_t = \delta_{t+1}\cdot u\,\varphi'(z_t), $$

con $\varphi'(z_t) = 1 - h_t^2$. El factor de cada flecha, $u\,\varphi'(z_t)$,
lleva la φ′ del estado de la IZQUIERDA, como en la 9.

### La celda del paso 4 de la 12

La de la especificación de la 12 (§3), con todos los pesos fijos salvo dos:

| neurona | lazo (h antes) | píxel | marca | sesgo |
|---|---|---|---|---|
| compuerta de olvido f | 0 | 0 | 0 | **b_f** (deslizador) |
| compuerta de entrada i | 0 | 0 | 6 | −6 |
| candidato g | **u_g** (deslizador) | 2 | 0 | −1 |
| compuerta de salida o | 0 | 0 | 0 | 6 |

$$ c_t = f_t\,c_{t-1} + i_t\,g_t, \qquad h_t = o_t\,\tanh(c_t), \qquad
   c_0 = h_0 = 0, $$

y la salida $\hat y = \operatorname{sig}(v\,h_T + b_y)$ con v = 4 y $b_y$ = 0.
Pregunta: «¿El píxel marcado es 1?».

Con b_f = 6 y u_g = 0 es exactamente la solución del paso 4 de la 12. Con u_g =
3 el candidato recupera el lazo de la neurona de la 8, el que la 12 le quita en
el paso 2 cuando «la memoria se muda a la línea de la celda».

**Lo que se calcula:**

- **La señal total** $G_t = \partial L/\partial c_t$, la derivada respecto del
  nodo de memoria c_t del grafo de cálculo: incluye el camino que va de c_t a
  h_t y de ahí a todo lo que h_t afecta. No es la derivada respecto de la
  componente c_t con h_t fija (precisión de OpenAI). Se calcula con
  retropropagación exacta.
- **El camino directo** $D_t = G_T \cdot \prod_{k=t+1}^{T} f_k$: la señal del
  último momento multiplicada sólo por los f de la línea de la celda.

$D_T = G_T$ siempre. Con u_g = 0 las compuertas y el candidato no dependen de h,
el único camino es la línea de la celda, y $G_t = D_t$ exactamente.

### El jacobiano del momento en turno

La celda es un sistema de dos estados, $s_t = (c_t, h_t)$. Su jacobiano
temporal es una matriz 2×2, del tamaño de las de la 11 (lo señaló OpenAI):

$$ J_t = \frac{\partial s_t}{\partial s_{t-1}} =
   \begin{pmatrix} f_t & A_t \\ B_t\,f_t & B_t\,A_t + C_t \end{pmatrix}, $$

con, en esta celda (sólo el candidato tiene lazo),

$$ A_t = i_t\,(1 - g_t^2)\,u_g, \qquad B_t = o_t\,(1 - \tanh^2 c_t),
   \qquad C_t = 0. $$

Con u_g = 0, la segunda columna es cero: el estado anterior h_(t−1) no influye
en nada y sólo queda el camino de c. Con u_g ≠ 0, A_t es grande sólo en la marca,
donde i = 0.5; fuera de ella, i = 0.0025.

### La pérdida

La de toda la serie desde A3: $L(z, y) = \max(z,0) - y\,z +
\log(1 + e^{-|z|})$, calculada desde el logit z, sin recorte. La clase se decide
con z ≥ 0.

## 4. Los datos

- **La tira cargada:** 7 píxeles y una marca, editables con clics como en la
  12. Abre en 1010010 con la marca en el momento 1. Con la marca en 1, las dos
  redes hacen la misma pregunta. Si se mueve la marca, la recurrente sigue
  preguntando por el primer píxel y la celda por el marcado, y la página lo
  dice junto a cada salida.
- **La tira de 40:** los 7 píxeles y la marca de la tira cargada, seguidos de
  33 píxeles fijos, sorteados con splitmix32 y la semilla 20261126 (0 si el
  sorteo da menos de 0.5, 1 si no):
  `010111001110010000010100111111100`.
  Con la tira cargada inicial, la de 40 es
  `1010010010111001110010000010100111111100`. Editar la tira cargada cambia los
  primeros 7 de la de 40.
- No hay galería ni contadores de error: la página verifica al montar que las
  dos redes resuelven su tarea (§8).

## 5. Los controles

- **Deslizador del sesgo de olvido** b_f, en [−6, 6], paso 0.01, abre en 6.
  Junto a él, el valor de f.
- **Deslizador del lazo del candidato** u_g, en [−6, 6], paso 0.01, abre en 0.
  Lleva la marca del cero de la serie y una marca más en 3, rotulada «el lazo
  de la 8».
- **«Un momento»:** avanza el momento en turno; del último vuelve al primero,
  como en la 7 y la 12.
- **Selector de la gráfica:** «tira de 7» o «tira de 40».
- **«Reiniciar»:** b_f = 6, u_g = 0, la tira 1010010 con la marca en 1, el
  momento en turno en 1 y la gráfica en «tira de 7».

## 6. El dibujo

Cabe en 1196 × 940 sin desplazamiento. Colores de la serie: azul y rojo, el
signo de un peso; verde, el momento en turno; gris, lo que no es parámetro;
verde azulado, la señal de error.

### Arriba: los dos desenrollados, alineados por columna

Una columna por momento, de 1 a 7. La columna t de las dos redes está en la
misma vertical.

1. **La fila de la marca y la de los píxeles,** compartidas por las dos redes,
   como en la 12 (marca chica arriba, píxel abajo).
2. **La recurrente de la 8,** con el dibujo de la 9: un estado por columna, las
   flechas u entre estados y, sobre cada flecha, su factor u·φ′(z_t). En cada
   estado, el anillo de δ_t con la escala de la 9 (logarítmica y absoluta, de
   10⁻⁹ a 10; punteado debajo de 10⁻⁹) y, bajo el estado, su potencia de diez
   escrita. Rótulo de la fila: «la recurrente de la 8».
3. **La celda,** con el dibujo del desenrollado de la 12: la línea de la celda
   cruzando la tira, con un nodo c por columna, ×f escrito bajo cada tramo, y el
   nodo h debajo. En cada nodo c, el anillo de G_t con la misma escala y su
   potencia de diez escrita. Rótulo de la fila: «la celda de la 12».
4. **El camino extra:** en cada columna t, una línea gris punteada del nodo
   h_(t−1) al nodo c_t, que es el camino por el candidato. Su grosor es |A_t|
   contra un tope fijo de 3 (el mayor posible: 0.5 · 1 · 6), con raíz, como los
   grosores de la serie; con A_t = 0 no se dibuja. Así sólo se ve donde existe:
   en la marca.

El momento en turno va en verde en las dos filas.

### Abajo: la gráfica

El logaritmo base 10 del valor absoluto de la señal contra el momento, con tres
curvas:

- la recurrente, |δ_t|, en gris pizarra;
- la celda, total |G_t|, en verde azulado continuo;
- la celda, camino directo |D_t|, en verde azulado punteado.

Ejes fijos, para que dos posiciones de los deslizadores se comparen:

- «tira de 7»: de 10⁻⁹ a 10, con la columna t bajo la columna t de arriba;
- «tira de 40»: de 10⁻⁶⁰ a 10, con su propia escala horizontal, y un rótulo que
  dice que no se alinea con el desenrollado.

Lo que cae debajo del eje se corta y se marca, como el corte de la curva de la
9. Una raya horizontal tenue marca el 1 (10⁰).

### A la derecha: el panel de lectura

- **Las dos salidas:** la pregunta de cada red, su «Sí» o «No» y su ŷ.
- **Las tres señales en el primer momento, divididas entre la del último:**
  δ_1/δ_T, G_1/G_T y D_1/D_T, con dos cifras y potencia de diez.
- **El jacobiano J_t del momento en turno,** escrito como matriz 2×2 con sus
  números a tres decimales, como escribe la 11 sus matrices, y debajo, en una
  línea, qué es cada entrada (f_t, A_t, B_t·f_t, B_t·A_t). Con u_g = 0 la página
  dice: «la segunda columna es cero: sólo queda el camino de c».
- **El pie,** que nombra lo que se ve con cifras medidas en ese momento, no
  escritas de antemano: por ejemplo, cuántos órdenes de magnitud pierde cada
  red de punta a punta, o en cuánto difieren el total y el directo.

## 7. Lo que la página no hace

- No entrena.
- No mueve otros pesos que b_f y u_g.
- No tiene galería ni contadores.
- No dibuja la celda de la 12 por dentro: sólo su desenrollado.

## 8. Verificaciones al montar

Si una falla, la página no monta y dice por qué.

1. **El ancla:** cada columna tiene su píxel, su marca, su estado de la
   recurrente, su nodo c y su nodo h; cada flecha u une la columna t con la
   t+1; cada camino extra une h_(t−1) con c_t.
2. **Los datos:** los 33 píxeles sorteados coinciden con la cadena de §4.
3. **Las dos redes resuelven su tarea:** la recurrente da 0 errores en las 128
   tiras de 7 con «el primero»; la celda da 0 errores en las 896 tiras de 7
   (las 128, con la marca en cada posición) con b_f = 6 y u_g = 0 y con b_f = 6
   y u_g = 3. **Control:** con b_f = −2 la celda tiene que fallar (medido: 256 de
   896).
4. **La señal de la celda contra diferencias centradas:** se suma ±ε al nodo
   c_t después de calcularlo y se propaga hacia adelante. Con b_f en {6, 3, 1, 0}
   y u_g en {0, 3, −2.5, 6}, en las 896 tiras, error relativo menor que 1e−6
   donde |G_t| ≥ 1e−9. **Control:** con el signo de A_t invertido en la
   retropropagación, la comprobación tiene que rechazar.
5. **La señal de la recurrente:** como en la 9, la cadena es exacta
   (δ_t === δ_(t+1)·u·φ′(z_t)), y el gradiente se compara contra diferencias
   centradas con vectores al azar en ±1.5 (H = 1e−5, tolerancia 1e−5). Con la
   solución de la 8 no se compara contra diferencias centradas: δ_1 es del
   orden de 10⁻⁸ y la diferencia centrada ya no lo resuelve (medido por Claude:
   en 272 de las 896 derivadas |δ| < 10⁻⁹).
6. **Con u_g = 0, G_t === D_t exactamente** en las 896 tiras y en los 7
   momentos (medido: se cumple).
7. **El jacobiano:** sus cuatro entradas, contra diferencias centradas del paso
   s_(t−1) → s_t, con error relativo menor que 1e−6, en la tira cargada, con
   b_f en {6, 0} y u_g en {0, 3}.

## 9. Lo medido

Medido por Claude en el chat. La tira de 7 es 1010010 con la marca en 1; la de
40, la de §4.

**La recurrente de la 8:**

| tira | δ_T | δ_1 | δ_1/δ_T |
|---|---|---|---|
| 7 | −5.89×10⁻³ | −1.63×10⁻⁸ | 2.77×10⁻⁶ |
| 40 | −7.45×10⁻³ | −2.63×10⁻⁵⁸ | 3.53×10⁻⁵⁶ |

**La celda:** G_1/G_T (y D_1/D_T donde difiere). En todas las filas con
b_f ≥ 0 la celda da 0 errores en las 896 tiras.

| b_f | f | u_g | tira de 7 | tira de 40, total | tira de 40, directo |
|---|---|---|---|---|---|
| 6 | 0.998 | 0 | 0.985 | 0.908 | 0.908 |
| 6 | 0.998 | 3 | 1.01 | 1.04 | 0.908 |
| 3 | 0.953 | 0 | 0.747 | 0.150 | 0.150 |
| 3 | 0.953 | 3 | 0.769 | 0.174 | 0.150 |
| 1 | 0.731 | 0 | 0.153 | 4.94×10⁻⁶ | 4.94×10⁻⁶ |
| 0 | 0.500 | 0 | 1.56×10⁻² | 1.82×10⁻¹² | 1.82×10⁻¹² |
| −2 | 0.119 | 0 | 2.87×10⁻⁶ | 9.44×10⁻³⁷ | 9.44×10⁻³⁷ |

Con b_f = −2 la celda falla en 256 de las 896 tiras.

**Dónde está el camino extra (u_g = 3, b_f = 6, tira 1010010):** con la marca en
el momento 4, G_t vale 1.078 en los momentos 1 a 3 contra un directo de 0.650, y
desde la marca los dos casi coinciden (0.660 contra 0.655 en el momento 4). Con
la marca en 7, G_t ≈ 1.07 en los momentos 1 a 6 contra 0.65 directo. En las 896
tiras, con u_g = 3, el total del primer momento es mayor que el directo. El
camino extra entra en el momento de escribir: ahí i = 0.5 y el candidato mira el
estado anterior.

**Un solo lazo a la vez** (b_f = 6; diferencia relativa entre total y directo
en el primer momento, mediana de las 896 tiras, con el peso del lazo en 3): el
lazo de la compuerta de olvido, 0.005; el de la compuerta de salida, 0.003; el
de la compuerta de entrada, 0.569; el del candidato, 0.656. Todos dan 0 errores
en las 896. Se eligió el del candidato porque es el lazo de la 8.

**Las dos salidas en la tira cargada:** ŷ = 0.9793 la recurrente y 0.8049 la
celda.

**La derivada de tanh:** con estos valores |c_t| < 1 y la celda no satura; la
decisión de no cambiar 1 − h² no se reabre aquí (lo pidió OpenAI: revisarla con
la LSTM).

## 10. Guion de clase, en corto

1. Volver a la 9: la señal que llega al primer píxel es de 10⁻⁵ o menos.
2. Aquí, con la tira de 7: la recurrente pierde seis órdenes de magnitud; la
   celda llega con 0.985 de su señal. Sobre la línea de la celda sólo hay ×f.
3. Cambiar a la tira de 40: la recurrente cae a 10⁻⁵⁶; la celda conserva 0.91.
4. Bajar el sesgo de olvido: con f = 0.5 la celda también se desvanece
   (10⁻¹² en la tira de 40). La LSTM no elimina el problema: lo controla con f.
   Por eso TalleRNN arranca su LSTM con el sesgo de olvido en 1.
5. Subir el lazo del candidato a 3, el de la 8: aparece la línea punteada en la
   marca, y el total se separa del directo antes de ella. La señal tiene otro
   camino, por el candidato, en el momento de escribir.
6. El jacobiano: con u_g = 0 su segunda columna es cero; con u_g = 3 aparece A_t
   en la marca. Es una matriz 2×2 que cambia con cada momento, como las D_t·Uᵀ
   de la 11.

## 11. Lo que cambia fuera de la página

- La atención pasa a la 14: D24, el «Dónde estamos» del `CLAUDE.md`, los puntos
  6 y 7b del `TODO.md`, la cabecera de la 9 (que habla de la atención por su
  número) y el nombre de su especificación.
- La especificación de la 12 cita la atención como 13 (su §11): pasa a 14. En su
  paso 4 entra el deslizador del sesgo de la compuerta de salida (D43).
- En `DECISIONES.md` entra lo decidido para esta página: el lugar, que no
  entrena, las dos redes y sus valores, el lazo del candidato como segunda
  configuración, la señal total en el nodo de memoria, el camino directo, el
  jacobiano 2×2, la tira de 40 y su semilla, y los ejes fijos.
