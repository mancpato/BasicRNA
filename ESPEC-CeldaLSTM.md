# Especificación: «La neurona desdoblada», la página de la celda LSTM

Estado: **diseño cerrado, lista para construir.** Sin puntos por decidir.

- Página 12 de BasicRNA. Archivo `12-CeldaLSTM.html`.
- Título en pantalla: **La neurona desdoblada: la celda LSTM**.
- Línea para el `CLAUDE.md`: `12-CeldaLSTM.html  la neurona desdoblada en
  cuatro: la celda LSTM, de a una compuerta`.
- Esta especificación se renombra a `ESPEC-12-CeldaLSTM.md` en el cierre, junto
  con el paso de la atención a 13 (§11).

Origen: conversación de diseño de TalleRNN (12 de octubre de 2026) y
conversación de diseño de BasicRNA (13 de octubre de 2026), donde Miguel aprobó
cada decisión. Se dice quién midió cada cifra. Lo que no dice «medido» se sigue
por álgebra, y la página lo verifica al montar (§9).

## 1. Por qué esta página

La serie recurrente, de la 7 a la 11, enseña el problema y no la salida:

- **La 8:** para recordar el primer píxel, la neurona necesita un lazo fuerte:
  u = 2 en lineal, y más de 2.5 con tanh.
- **La 9:** con tanh, ese lazo fuerte satura la neurona y la señal de error que
  llega al primer momento es del orden de 10⁻⁵.
- **La 11:** con varias neuronas, el factor de regreso es una matriz.

`De1aRNN.md` ya dice que las LSTM existen por ese problema. **Decisión de
Miguel, 12 de octubre de 2026:** la celda LSTM tiene página en BasicRNA. Va
después de la 11 y no entrena. Reemplaza la línea de `TODO.md` §7b que la
dejaba fuera.

La segunda razón es TalleRNN, la herramienta hermana de la SuiteRNA (Python,
PyTorch y Dear PyGui), que entrena en paralelo una red recurrente simple y una
LSTM. **TalleRNN no muestra ni va a dibujar redes.** Esta página es donde el
alumno ve, de manera sencilla, varias neuronas conectadas funcionando con la
recurrencia.

## 2. La idea

El alumno llega sabiendo qué es una neurona: el perceptrón de la página 1, que
suma sus entradas por sus pesos, agrega el sesgo y pasa el resultado por una
activación. En la 7 y la 8, esa neurona recibe además su propia salida anterior.

La celda LSTM es ese mismo perceptrón **desdoblado en cuatro**:

- Las cuatro neuronas leen las mismas entradas: la salida anterior h, el píxel,
  la marca (§4) y el 1 del sesgo. Cada una tiene sus propios pesos.
- Tres llevan sigmoide: son las **compuertas**. Su salida, entre 0 y 1, no se
  lee como respuesta: se usa como un factor que multiplica a otra señal. Ése es
  el cambio de perspectiva.
- La cuarta lleva tanh: es **la neurona de la 8 tal cual**, y en la celda hace
  de **candidato**.
- Lo único nuevo es **la línea de la celda**: guarda un número y en cada
  momento lo multiplica por la compuerta de olvido, sin tanh en medio.

Lo que distingue a esta página de la 10: en la 10 las neuronas se conectan
sumando (cada una recibe las salidas de las otras por sus pesos); en la celda,
además, se conectan **multiplicando** (la salida de una compuerta multiplica a
otra señal, sin peso).

**La notación de la serie.** El número del medio cuenta neuronas de estado: la
8 es 1→1→1, la 10 es 1→2→1 y 1→3→1. En esta página el estado sigue siendo uno,
y ese 1 está desdoblado: la red no crece hacia los lados, crece hacia adentro.
Al pie de la celda va un rótulo que cambia con el paso (§5).

## 3. La celda

En cada momento t = 1, 2, …, T:

$$
\begin{aligned}
f_t &= \operatorname{sig}(u_f\,h_{t-1} + w_f\,x_t + w_{mf}\,m_t + b_f) &\text{compuerta de olvido}\\
i_t &= \operatorname{sig}(u_i\,h_{t-1} + w_i\,x_t + w_{mi}\,m_t + b_i) &\text{compuerta de entrada}\\
g_t &= \tanh(u_g\,h_{t-1} + w_g\,x_t + w_{mg}\,m_t + b_g) &\text{candidato}\\
o_t &= \operatorname{sig}(u_o\,h_{t-1} + w_o\,x_t + w_{mo}\,m_t + b_o) &\text{compuerta de salida}\\
c_t &= f_t\,c_{t-1} + i_t\,g_t &\text{celda}\\
h_t &= o_t\,\tanh(c_t) &\text{estado}
\end{aligned}
$$

y al final, $\hat y = \operatorname{sig}(v\,h_T + b_y)$.

Qué es cada símbolo:

* $x_t$: el píxel del momento t, 0 (blanco) o 1 (negro).
* $m_t$: la marca del momento t, 0 o 1. Vale 1 en un solo momento de la tira.
* $h_{t-1}$: lo que la celda mostró en el momento anterior. Empieza en $h_0 = 0$.
* $c_{t-1}$: lo que la celda guardaba en el momento anterior. Empieza en $c_0 = 0$.
* $f_t, i_t, o_t$: las tres compuertas, cada una entre 0 y 1. La de olvido dice
  cuánto de lo guardado pasa al momento siguiente; la de entrada, cuánto del
  candidato se escribe; la de salida, cuánto de lo guardado se muestra.
* $g_t$: el candidato, entre −1 y 1: lo que se escribiría con la compuerta de
  entrada abierta del todo.
* De cada neurona: $u_\ast$ el peso del lazo (el que viene de $h_{t-1}$),
  $w_\ast$ el peso del píxel, $w_{m\ast}$ el peso de la marca y $b_\ast$ el
  sesgo. Es la convención de la 8 y la 11: w entrada, u lazo.
* $v$: el peso de la neurona de salida. $b_y$: su sesgo. En las páginas 8 a 11
  ese sesgo se llama c; aquí c es la celda, el nombre de la literatura y el que
  usa TalleRNN, y el sesgo de salida se llama $b_y$, como en la página 2.
* $\operatorname{sig}$: la sigmoide, escrita así porque σ₁ es el mayor valor
  singular en la 11.

Cuando una compuerta todavía no existe en un paso (§5), vale 1 y no se dibuja.

## 4. La marca

La marca no es nueva en la serie: en la 8 está implícita. En «el primero» el
píxel que importa es el del momento 1 y en «el último» el del último; la
posición hace de marca, y la red no la recibe porque no le hace falta. En «la
mayoría» no hay marca: cuentan todos.

Aquí la marca está en pantalla desde el paso 1:

- **Pasos 1 y 2: atenuada.** En el desenrollado, la fila de la marca va
  punteada y tenue, con la casilla del momento 1 señalada, porque la tarea es
  «el primero». En la celda, la caja «marca» va punteada y sin líneas: está en
  la pregunta, pero la red no la recibe y no tiene pesos para ella. No se puede
  mover.
- **Pasos 3 y 4: sólida.** La caja se dibuja entera, aparecen sus líneas hacia
  las neuronas, la fila deja de ser punteada y la marca se mueve con un clic en
  la casilla de cualquier columna. Al entrar al paso 3 la marca está donde
  estaba punteada, en el momento 1.

Para el alumno: *la marca siempre estuvo en la pregunta; en el paso 3 la red
empieza a recibirla.* La marca abre la compuerta de entrada; el píxel dice qué
se guarda. El nombre «marca» es el mismo que usa TalleRNN en su problema de la
suma.

**Decisión de Miguel, 13 de octubre de 2026:** la marca atenuada va sólo en esta
página; la 8 no se toca.

## 5. Los cuatro pasos

El desdoble ocurre de a una neurona. Cada paso agrega una sola neurona con un
solo trabajo, y llega porque el paso anterior deja algo que no se puede hacer.

**Los controles de paso.** Dos botones, «Paso anterior» y «Paso siguiente», y
junto a ellos el número del paso: «Paso 2 de 4». Al cambiar de paso, la tira
cargada conserva sus píxeles, el momento en turno vuelve a 1 y el sesgo de
olvido vuelve al valor con que abre ese paso.

**Los números de la neurona de la 8 no cambian en toda la página:** w = 2,
b = −1, la salida v = 4 y $b_y$ = 0. Del paso 1 al 2 sólo cambia una cosa del
candidato: su lazo u pasa de 3 a 0, porque la memoria se muda a la línea de la
celda. En los pasos 2 a 4, el peso u del lazo de cada neurona vale cero: toda la
memoria va por la línea de la celda.

### Paso 1. La neurona de la 8

- Rótulo del paso: «Paso 1. La neurona de la 8».
- La red: la neurona de la 8 en tanh, con su solución de «el primero»: w = 2,
  u = 3, b = −1, v = 4, $b_y$ = 0. Son 5 parámetros.
- Tarea: «el primero». Pregunta junto a la salida: «¿El primer píxel es 1?».
- La marca, atenuada en el momento 1.
- Sin deslizador: es terreno conocido.
- Rótulo de topología: «1→1→1: la neurona de la 8».

### Paso 2. La compuerta de olvido

- Rótulo del paso: «Paso 2. La compuerta de olvido».
- Aparecen la compuerta de olvido y la línea de la celda. Las compuertas de
  entrada y de salida todavía no existen (valen 1): $c_t = f\,c_{t-1} + g_t$ y
  $h_t = \tanh(c_t)$.
- Candidato: $g_t = \tanh(2x_t - 1)$, con u = 0: +0.76 con el píxel en 1 y
  −0.76 con el píxel en 0.
- Compuerta de olvido sólo con sesgo: $f = \operatorname{sig}(b_f)$, igual en
  todos los momentos.
- **Deslizador del sesgo de olvido** $b_f$, en [−6, 6], con paso 0.01, como los
  deslizadores de la serie. Abre en 6. Junto al deslizador se escribe el valor
  de f que resulta.
- Son 8 parámetros: 3 del candidato, 3 de la compuerta, v y $b_y$.
- Tarea: «el primero». La marca sigue atenuada en el momento 1.
- Rótulo de topología: «1→1→1, con la neurona de estado desdoblada en dos».

Lo que el alumno ve al mover el deslizador: la línea de la celda hace lo que
hacía u en la 8. Con f cerca de 0 sólo sobrevive lo último que se escribió
(como u = 0, «el último»); con f cerca de 1 se acumula todo (como u = 1, «la
mayoría»). **El contador de «el primero» nunca llega a cero.** Es álgebra, la
cuenta de Horner de la 8: $c_T = \sum_t f^{T-t} g_t$, y como f no pasa de 1,
cada píxel pesa a lo más lo que pesa el siguiente; el primero es el que menos
pesa. La marca punteada sigue ahí, señalando lo que la celda no alcanza.

### Paso 3. La compuerta de entrada

- Rótulo del paso: «Paso 3. La compuerta de entrada».
- Aparece la compuerta de entrada: $i_t = \operatorname{sig}(6\,m_t - 6)$, que
  vale 0.0025 fuera de la marca y 0.5 en ella.
- La marca se vuelve sólida. Con ella cada neurona gana una línea, la de la
  marca, que vale cero en el candidato y en la compuerta de olvido.
- Compuerta de olvido fija en $b_f = 6$ (f = 0.998). La de salida todavía no
  existe (vale 1).
- Sin deslizador.
- Son 14 parámetros: tres neuronas de 4, más v y $b_y$.
- Tarea: «el marcado». Pregunta: «¿El píxel marcado es 1?».
- El alumno mueve la marca y cambia los píxeles con un clic. La flecha gruesa
  entra siempre donde está la marca, y el contador da cero en todas las
  posiciones.
- Rótulo de topología: «2→1→1, con la neurona de estado desdoblada en tres».

### Paso 4. La compuerta de salida

- Rótulo del paso: «Paso 4. La compuerta de salida».
- Aparece la compuerta de salida: $o = \operatorname{sig}(6) = 0.998$. La celda
  queda completa.
- **Vuelve el deslizador del sesgo de olvido**, abre en 6. Al bajarlo, las tiras
  de 40 fallan antes que las de 7.
- Son 18 parámetros: cuatro neuronas de 4, más v y $b_y$.
- Tarea: «el marcado».
- Rótulo de topología: «2→1→1, con la neurona de estado desdoblada en cuatro».

Es el mismo deslizador en los pasos 2 y 4, con dos lecciones: en el 2, ningún
valor basta para «el primero»; en el 4, ese valor decide cuánto dura la
memoria.

### Lo medido sobre la solución del paso 4

Lo midió Claude en la conversación de TalleRNN, con un arnés en Python, en
binary64, con candidato $\tanh(6x-3)$ y salida $\operatorname{sig}(6h_T)$:

| sesgo de olvido $b_f$ | f | tiras de 9 | tiras de 40 |
|---|---|---|---|
| 6 | 0.998 | 0 de 4 608 | 0 de 12 000 |
| 3 | 0.953 | 0 | 0 |
| 1 | 0.731 | 0 | 3 218 |
| 0 | 0.500 | 208 | 4 742 |
| −2 | 0.119 | 1 536 | 5 655 |

Los contadores son los mismos con el candidato de esta página, $\tanh(2x-1)$, y
con v = 4. Con $b_y$ = 0 y la compuerta de salida positiva, la respuesta depende
sólo del signo de $c_T$, y un candidato simétrico (±a) cambia el tamaño de $c_T$
pero no su signo. Es álgebra; la página verifica lo que necesita (§9).

## 6. Los datos

La página no entrena, así que las particiones no se llaman «entrenamiento» y
«prueba»: se nombran por su largo.

- **Pasos 1 y 2:** los datos de la 8. Las 128 tiras de 7, todas, y las 40 tiras
  distintas de 9 sorteadas por la 8 (splitmix32, semilla 20260929).
- **Pasos 3 y 4:**
  - **Tiras de 7:** las 896, todas: las 128 tiras de 7 con la marca en cada una
    de sus 7 posiciones. Como todas están, el contador es el error verdadero.
  - **Tiras de 40:** 40 tiras distintas de 40 píxeles, cada una con su marca en
    una posición, sorteadas con splitmix32 y semilla 20261013.
- **La tira cargada** al abrir la página es 1010010. Es la del boceto: su primer
  píxel es 1, y en el paso 2 la celda contesta mal con cualquier f.

No hay galería: la tira cargada se edita con clics. Un clic en un píxel lo
cambia de 0 a 1 o de 1 a 0, como en la 8. En los pasos 3 y 4, un clic en la
casilla de la marca de una columna mueve la marca ahí.

## 7. El dibujo

### La celda, dibujada una vez

Arriba a la izquierda, como en la 8 a la 11, junto al deslizador. Aprobada por
Miguel con el boceto del 13 de octubre.

- **Arriba, las fuentes:** «h antes», el píxel, la marca y el triángulo del
  sesgo, uno para toda la capa, como en la 2 y la 10. En la 8 el triángulo va
  debajo de la neurona; aquí va arriba porque debajo de cada neurona sale lo
  que produce.
- **En medio, las neuronas en fila,** en el orden olvido, entrada, candidato,
  salida, para que la salida de cada una caiga justo donde actúa sobre la línea
  de la celda. Cada una lleva su glifo: sigmoide en las compuertas, tanh en el
  candidato. Al desdoblar, el candidato queda donde estaba la neurona de la 8, y
  las compuertas aparecen a su lado de a una, según el paso.
- **Una línea de cada fuente a cada neurona,** de color, con la regla de la
  serie: azul o rojo según el signo, grosor contra el tope 6 con raíz, y los
  pesos en cero delgados y tenues. Más v y $b_y$ hacia la salida. Hay una línea
  por parámetro: 5, 8, 14 y 18 según el paso.
- **Junto a cada línea con peso distinto de cero va escrito su valor,** como en
  la 8. Las de peso cero no llevan número: su trazo tenue ya lo dice.
- **Abajo, en gris porque no son parámetros:** la línea de la celda, de «c
  antes» a c, con sólo el × de la compuerta de olvido y la suma de lo que se
  escribe (el × de la compuerta de entrada por el candidato). Después, tanh y el
  × de la compuerta de salida dan h, que va a la neurona de salida, a la
  derecha.
- **Las copias al momento siguiente,** punteadas, como la copia de capa a capa
  de la 10 (D16): h sube y vuelve a entrar como «h antes»; c regresa a la
  izquierda como «c antes».
- **Los valores del momento en turno:** bajo el nombre de cada neurona va el
  valor de su salida en ese momento (por ejemplo «entrada i = 0.50»), y en «c
  antes», c y h, su valor.
- **La salida** lleva el color de lo que decide, como en la 8, y junto a ella la
  pregunta del paso y su «Sí» o «No».
- **Al pie, el rótulo de topología** del paso (§5).
- En los libros la celda suele dibujarse al revés, con la línea de la celda
  arriba y las entradas abajo. Aquí la entrada va arriba, como desde la 7 (D3).

### El desenrollado

Debajo de la celda, una columna por momento.

- **En el paso 1 es el desenrollado de la 8,** con las copias de sus pesos.
- **Desde el paso 2, las neuronas no se repiten abajo.** Cada columna muestra lo
  que hizo la celda en ese momento, y abajo no hay pesos: todo es gris. Al
  desdoblar, los pesos dejan de repetirse abajo y quedan sólo en la celda.

Cada columna, desde el paso 2, de arriba abajo:

- La casilla de la marca, chica, y la del píxel.
- Una barrita por compuerta existente, en el orden olvido, entrada, salida, con
  su valor entre 0 y 1 en ese momento. Las letras f, i, o van una sola vez, a la
  izquierda de la fila de barritas.
- Una flecha gris hacia la línea de la celda: lo que se escribe, $i_t\,g_t$. Su
  grosor es el tamaño de lo escrito. En el paso 2, sin compuerta de entrada, es
  gruesa en todas las columnas: la celda escribe todo. Desde el paso 3 es gruesa
  sólo en la marca.
- La línea de la celda, que cruza la tira con grosor según el tamaño de $c_t$.
  Bajo cada tramo va escrito el ×f de ese momento, como la 9 escribe su factor
  sobre cada flecha.
- El nodo de h, que se lee de su c. Una línea gris tenue va de cada h a las
  barritas del momento siguiente: el regreso de h a las neuronas.

A la izquierda, $h_0 = 0$ y $c_0 = 0$. A la derecha, la neurona de salida lee
el último h. El desenrollado muestra siempre la tira cargada, de 7 momentos.

### El momento en turno

Un botón para avanzar un momento, con el rótulo y el comportamiento del de la
7. Del último momento vuelve al primero. El momento en turno va en verde en el
desenrollado, y la celda de arriba muestra sus valores: las neuronas arriba y su
efecto abajo, unidos por el momento verde, como la neurona y el registro de la
7.

### El panel

Debajo del desenrollado, el panel de la 8: cada línea es una tira, y su altura
en el momento t es $\operatorname{sig}(v\,h_t + b_y)$, lo que diría la red si
la tira terminara ahí. Las líneas llevan el color de la respuesta correcta; de
qué lado de 0.5 terminan es lo que contestó la red. La tira cargada va en negro.

**El panel también da el signo de lo guardado.** El grosor de la línea de la
celda dice cuánto se guarda; el panel dice qué contestaría la red con eso.

- **Pasos 1 y 2:** las tiras de 7 terminan en el momento 7 con un círculo y las
  de 9 en el 9 con una cruz, como en la 8. La columna t del panel queda debajo
  de la columna t del desenrollado.
- **Pasos 3 y 4:** un selector en el panel, «tiras de 7» o «tiras de 40».
  - Con «tiras de 7», las 896 líneas terminan en el momento 7 con un círculo, y
    la columna t queda debajo de la columna t del desenrollado.
  - Con «tiras de 40», el panel tiene su propia escala horizontal: 40 momentos a
    todo lo ancho, sin alinearse con el desenrollado, y así lo dice un rótulo.
    Las 40 líneas terminan con una cruz. No hay tira cargada en negro. Cada
    línea sale de 0.5 en su marca; al bajar el sesgo de olvido, regresa hacia
    0.5 antes del final, y las que cruzan al lado equivocado son los errores.

### Los contadores

Junto a la salida, como en la 8: los mal clasificados de cada partición.

- Pasos 1 y 2: «tiras de 7: n de 128» y «tiras de 9: n de 40».
- Pasos 3 y 4: «tiras de 7: n de 896» y «tiras de 40: n de 40».

### Colores y tamaño

Azul y rojo, el signo del peso y nada más; verde, el momento en turno;
triángulos amarillos, los sesgos; gris, todo lo que no es parámetro. Cabe en
1196 × 940 sin desplazamiento.

## 8. Lo que la página no hace

- No entrena y no calcula la señal de error.
- No mueve pesos a mano: el único deslizador es el sesgo de olvido, en los pasos
  2 y 4.
- No tiene galería de tiras.
- No compara con la neurona sola en la tarea de la marca.

## 9. Verificaciones al montar

Como en las otras páginas; si una falla, la página no monta y dice por qué:

- Los descriptores del ancla, antes de crear lienzos: en la celda, una línea de
  color por parámetro en cada paso (5, 8, 14 y 18), y cada una une su fuente con
  su neurona.
- La solución del paso 1 da cero en las 128 tiras de 7 y las 40 de 9.
- En el paso 2, ningún valor de $b_f$ de la rejilla del deslizador da cero en
  «el primero», en las tiras de 7. Es lo que la pantalla afirma, comprobado.
- Las soluciones de los pasos 3 y 4, con $b_f = 6$, dan cero en las 896 tiras de
  7 y en las 40 de 40.

## 10. Guion de clase, en corto

1. Volver a la 8: la neurona recuerda el primer píxel con un lazo fuerte. Volver
   a la 9: ese lazo satura la tanh y la señal hacia atrás casi no llega.
2. Paso 1: la neurona de la 8, con la marca punteada en el primer momento.
3. Paso 2: la memoria se muda a una línea aparte, y lo que la multiplica es f,
   la salida de una neurona. f hace lo que hacía u, pero nunca pasa de 1: el
   primero no se puede.
4. Paso 3: una neurona decide cuándo se escribe. La marca abre la compuerta; el
   píxel dice qué se guarda.
5. Paso 4: la celda completa. Mover el sesgo de olvido hacia abajo: las tiras
   largas fallan primero. Sobre la línea de la celda sólo hay ×f, y ese mismo
   factor es el que lleva la señal hacia atrás por esa línea, sin tanh que la
   apague.
6. Cerrar con TalleRNN:
   - Una LSTM entrenada encuentra sola lo que aquí se puso a mano. En una
     captura de TalleRNN (suma, 100 momentos, semilla 42, época 60), una unidad
     tiene la compuerta de entrada cerca de 0.02 fuera de las marcas y cerca de
     0.77 en ellas, y la de olvido en 0.99 todo el tiempo. La captura era de
     Miguel; la lectura, aproximada, de Claude.
   - TalleRNN arranca su LSTM con el sesgo de olvido en 1 (su D48). Lo midió
     Claude Code en TalleRNN: en la suma con 100 momentos, con ese sesgo en 1
     aprenden antes de la época 40 las diez semillas, contra cuatro de diez con
     la inicialización por omisión de PyTorch, que lo deja cerca de 0. Es el
     mismo número del deslizador.
   - La notación: la LSTM de TalleRNN es 2→32→1, con cada una de las 32
     unidades de estado desdoblada en cuatro.

## 11. Lo que cambia fuera de la página, en el cierre

- La atención pasa a 13. Hay que tocar D24, el «Dónde estamos» del `CLAUDE.md`,
  los puntos 6 y 7b del `TODO.md`, la cabecera de la 9 (que llama a la atención
  «la duodécima») y el nombre de `ESPEC-12-Atencion.md`.
- Esta especificación pasa a `ESPEC-12-CeldaLSTM.md`.
- En `DECISIONES.md` entra lo decidido para esta página: el lugar, que no
  entrena, que TalleRNN no dibuja redes, el nombre, los cuatro pasos, los dos
  dibujos, la marca atenuada sólo en esta página, el nombre $b_y$, el signo en
  el panel, los datos y el botón del momento en turno.
