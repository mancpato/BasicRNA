# Especificación: «Consultar en lugar de guardar», página 14

Estado: **propuesta, antes de construir.** Las cifras están medidas; quedan
cuatro puntos por decidir (§12), cada uno con una sugerencia.

- Página 14 de BasicRNA. Archivo `14-Consultar.html`.
- Título en pantalla: **Consultar en lugar de guardar**.
- Línea para el `CLAUDE.md`: `14-Consultar.html  la atención con una consulta:
  el marcado sin memoria, contra la celda de la 12`.

Origen: `PLAN-atencion.md` (27 de noviembre de 2026) y la revisión de Claude
Code (CC) a `INICIO-bloque-atencion.md`. Todas las cifras de esta especificación
las midió Claude en el chat, en Node.js, binary64, con el splitmix32 de la serie
copiado de las páginas.

Sustituye como página 14 a la especificación anterior de las cuatro flechas,
que pasa a ser la 15 (`ESPEC-15-ConsultaClave.md`, por renombrar).

## 1. Por qué esta página

- **La 12** resuelve «el marcado» guardando: la compuerta de entrada se abre
  con la marca y la memoria lleva el píxel hasta el final. Guardar obliga a
  decidir al escribir.
- **La 13** muestra que la señal de error de esa memoria llega al momento
  marcado multiplicada por un f en cada momento, y que si la celda olvida (f
  lejos de 1) se desvanece.

Esta página resuelve la misma tarea sin memoria: al final, la red vuelve a
mirar todos los momentos y toma una mezcla pesada de sus valores. Consultar
decide al leer.

Enseña tres cosas, en este orden:

1. **Consultar en lugar de guardar.** Un solo número, q, decide cuánto se mira
   el momento marcado. No hay nada que llevar de un momento al siguiente.
2. **La atención falla por dilución, la celda por distancia.** Con la tira más
   larga hay más momentos que compiten por el peso, y hace falta un q mayor. La
   celda que olvida falla porque el píxel marcado está lejos del final.
3. **La señal de error llega con un solo factor.** La derivada de lo consultado
   respecto del valor de cada momento es su peso α_t, sin producto de factores.

Y lo dice: en esta tarea la recurrente no aporta nada, porque cada valor sale
sólo de su píxel. Por eso la 15 la quita.

## 2. La red

Para cada momento t = 1, …, T de una tira de largo T:

| nombre | fórmula | qué es |
|---|---|---|
| valor | v_t = tanh(2·píxel_t − 1) | +0.762 con píxel negro, −0.762 con blanco |
| puntaje | s_t = q·m_t | m_t es la marca: 1 en un solo momento, 0 en los demás |
| peso | α_t = e^(s_t) / Σ_j e^(s_j) | los pesos suman 1 |
| lo consultado | r = Σ_t α_t·v_t | una mezcla de los valores |
| logit | z = 4·r | |
| salida | ŷ = σ(z) | la clase es «Sí» con z ≥ 0 (D36) |

- El valor es el candidato de la 12 sin lazo: w = 2, b = −1, con tanh.
- El peso 4 de la salida es el v = 4 de la 12 y la 13.
- q es el único parámetro que se mueve. La clave de cada momento es su marca;
  la consulta es q. Los nombres «consulta», «clave» y «valor» se dicen en el
  párrafo de entrada y se definen en la 15.
- La pérdida, si se muestra, es la de la serie desde el logit, sin recorte
  (D35).

## 3. Lo que se demuestra

Sin medir; se sigue de las fórmulas, y la página lo comprueba al montar (§8).

- **El peso del marcado** es α_m = e^q / (e^q + T − 1). Cada uno de los demás
  recibe 1 / (e^q + T − 1). No depende de dónde está la marca.
- **Cuándo acierta.** Sea C el número de píxeles no marcados contrarios al
  marcado y F = T − 1 − C los que coinciden. Como todos los valores miden 0.762,
  el signo de r es el de e^q + F − C. La red acierta si e^q > C − F = 2C − (T −
  1).
- **Garantía para toda tira:** el peor caso es C = T − 1, así que q > ln(T − 1)
  acierta siempre: q > ln 6 = 1.792 con T = 7, q > ln 39 = 3.664 con T = 40.
  Equivale a α_m > 1/2: el marcado pesa más que todos los demás juntos.
- **La señal de error:** ∂r/∂v_t = α_t, y ∂L/∂v_t = 4·(ŷ − y)·α_t. Un solo
  factor por momento, el mismo para el momento 1 que para el 40.

## 4. Los datos

- **Las 896 tiras de 7:** las 128 tiras, con la marca en cada posición. Son las
  de la 12 y la 13.
- **Las 40 tiras de 40:** sorteadas con splitmix32 y la semilla 20261013, un
  solo generador para toda la muestra. Para cada tira, 40 píxeles (0 si el
  sorteo da menos de 0.5, 1 si no) y después la marca, ⌊40·sorteo⌋ + 1. Se
  descarta una tira repetida (medido: no se descarta ninguna).
  - Primera tira: `0001000000111101001000011110111100010100`, marca en 17.
  - Última: `0011101010111001010101110111111110101010`, marca en 18.
  - 807 píxeles negros en total; en 22 de las 40 el píxel marcado es negro.
- **La tira cargada:** 7 píxeles y una marca, editables con clics como en la
  12 y la 13. Abre en `1010010` con la marca en 1.
- **La tira de 40 que se dibuja:** la 28 de la muestra, la más difícil:
  `0110111110001010111001110111111101110110`, marca en 33, píxel marcado
  blanco, con 27 contrarios (C = 27). Necesita e^q > 15, q > ln 15 = 2.708.

La tira de 40 de la 13 no sirve aquí: con la marca en 1 tiene 20 contrarios,
así que acierta con cualquier q > 0 y no muestra la dilución (medido).

## 5. Los controles

- **Deslizador de q,** en [−6, 6], paso 0.01, como los de la serie. Con la
  marca del cero y dos marcas más, en ln 6 = 1.79 («basta para 7») y en
  ln 39 = 3.66 («basta para 40»). Abre en 0 (§12).
- **Clic en un píxel** lo cambia; **clic en la fila de la marca** la mueve a
  ese momento.
- **Selector:** «tira de 7» (la cargada) o «tira de 40» (la 28 de la muestra).
- **«Reiniciar»:** q = 0, la tira `1010010` con la marca en 1, «tira de 7».

No hay «Mostrar una solución» ni «Valores al azar»: con un solo número, el
alumno lo mueve.

## 6. El dibujo

Cabe en 1196 × 940 sin desplazamiento. Colores de la serie: azul y rojo, el
signo de un peso (aquí sólo el 4 de la salida); gris
pizarra, los pesos de atención, que se calculan y no son parámetros; azul y
naranja, las dos clases; violeta y gris, seleccionado y bajo el ratón.

### Arriba: el desenrollado

Una columna por momento, como en la 12 y la 13.

1. **La fila de la marca y la de los píxeles,** con el dibujo de la 12.
2. **El valor v_t** de cada momento, un nodo por columna, con su número
   (+0.762 o −0.762).
3. **Las líneas de atención:** de cada v_t a un solo nodo, **lo consultado r**,
   centrado debajo de la tira. Grosor α_t contra un tope fijo de 1, con raíz.
   Gris pizarra.
4. **La salida:** de r a la neurona de salida, con la línea del peso 4 (azul,
   grosor contra el tope 6, como siempre). La neurona lleva el color de la
   clase que decide y la pregunta: «¿El píxel marcado es negro? Sí», con ŷ a
   dos decimales.

No hay flechas de un momento al siguiente. La página lo dice en el rótulo de la
fila: «sin lazo: ningún momento recibe nada del anterior».

Con «tira de 40» el desenrollado tiene 40 columnas angostas (unos 27 px cada
una), con el mismo dibujo y sin los números de v_t.

### En medio: la matriz de atención, aquí un renglón

Una celda por momento, alineada bajo su columna, con α_t escrito con tres
decimales (cuatro cerca de 0 o de 1), y sombreada en gris pizarra según α_t.
A la derecha, «suma = 1».

**Selección:** un clic en una celda ilumina, en violeta, la marca y el píxel de
ese momento, su valor, su línea de atención y, en el panel, sus tres números:
s_t, α_t y lo que aporta, α_t·v_t. Seleccionar no mueve nada.

### A la derecha: el panel de lectura

- **Lo consultado:** r = Σ α_t·v_t, con el aporte del marcado y la suma de los
  demás por separado. Ahí se ve la dilución: con q = 0 y la tira de 40, el
  marcado aporta 0.019 y los demás todo lo demás.
- **El peso del marcado:** α_m = e^q / (e^q + T − 1), con su número, y si pasa
  de 1/2.
- **Los contadores:** mal clasificadas de 896 y de 40, para el q actual.
- **La celda de la 12, como referencia escrita** (no se dibuja):
  «guardando: con b_f = 6, 0 de 896 y 0 de 40; con b_f = 1, que olvida, 0 de
  896 y 10 de 40».
- **La señal de error:** «∂r/∂v_t = α_t: un solo factor por momento», con el
  α del momento seleccionado.
- **El pie,** que nombra lo que se ve con cifras medidas en ese momento.

## 7. Lo que la página no hace

- No entrena.
- No tiene recurrente: no se dibuja ni se calcula el lazo.
- No dibuja la celda de la 12: sólo cita sus cifras.
- No usa los nombres de matrices de consulta, clave y valor: eso es la 15.

## 8. Verificaciones al montar

Si una falla, la página no monta y dice por qué.

1. **El ancla:** cada columna tiene su marca, su píxel, su valor y su línea de
   atención hacia r; cada celda del renglón lee el mismo α_t que usa r, del
   mismo arreglo, sin copias.
2. **Los datos:** la muestra de 40 coincide con la primera y la última tira de
   §4 y con los 807 píxeles negros. **Control:** con la semilla 20261014 no
   coincide.
3. **Los pesos:** en las 896 tiras y en las 40, con q en {−6, 0, 1.79, 3, 6},
   los α_t suman 1 y el del marcado vale e^q / (e^q + T − 1), con tolerancia
   1e−12. Con q = 0, r es el promedio de los valores, con tolerancia 1e−12.
4. **Lo que afirman los textos** (§9): con q = 1.79 hay 14 errores de 896 y 7
   de 40; con q = 1.80, 0 de 896; con q = 2.70, 1 de 40; con q = 2.71, 0 de 40;
   con q = 3.67, 0 y 0. **Control:** la cota de §3 dice que q = 1.79 no basta
   para 7, y la página tiene que encontrar los 14 errores.
5. **La celda de la 12:** la página la calcula sólo hacia adelante, con los
   pesos de la especificación 13 (§3) y u_g = 0. Con b_f = 6: 0 de 896 y 0 de
   40; con b_f = 1: 0 de 896 y 10 de 40. **Control:** con b_f = −2, 256 de 896.
6. **La señal de error:** ∂r/∂v_t contra diferencias centradas en v_t
   (H = 1e−5, tolerancia relativa 1e−8), en la tira cargada y en la 28, con q
   en {0, 3}. **Control:** con el α del momento vecino, la comprobación tiene
   que rechazar.

## 9. Lo medido

Medido por Claude en el chat. Errores para cada q:

| q | 896 tiras de 7 | 40 tiras de 40 |
|---|---|---|
| 0 | 308 | 16 |
| 1 | 98 | 14 |
| 1.5 | 14 | 12 |
| 1.79 | 14 | 7 |
| 1.80 | 0 | 7 |
| 2 | 0 | 4 |
| 2.5 | 0 | 1 |
| 2.70 | 0 | 1 |
| 2.71 | 0 | 0 |
| 3.67 | 0 | 0 |

- Los 14 errores con q entre 1.39 y 1.79 son los casos de 6 contrarios: 7
  posiciones de la marca por 2 colores del píxel marcado.
- En la muestra de 40, el mayor número de contrarios es 27 (la tira 28), así
  que basta q > ln 15 = 2.708 para la muestra. Para cualquier tira de 40 hace
  falta q > ln 39 = 3.664.
- **La celda de la 12,** con la muestra reproducida aquí: con b_f = 6, 0 de
  40; con b_f = 1, 10 de 40. Coincide con la medición anterior, lo que
  confirma que el sorteo es el mismo.
- **La tira cargada** (`1010010`, marca en 1): ŷ = 0.393 con q = 0 (dice «No»,
  error); 0.734 con q = 1.79; 0.934 con q = 4.
- **La peor tira de 7** (`1000000`, marca en 1): r = −6.70×10⁻⁴ con q = 1.79 y
  +3.14×10⁻³ con q = 1.80.

## 10. Guion de clase, en corto

1. Volver a la 12: la celda guarda el píxel marcado al escribirlo. Con b_f = 1
   olvida, y falla en 10 de las 40 tiras de 40.
2. Aquí no se guarda nada. Con q = 0 la red promedia todos los valores: 308
   errores de 896. La tira cargada sale mal.
3. Subir q: el marcado se lleva más peso. Con q = 1.80 hay 0 errores en las
   896.
4. Cambiar a la tira de 40 con q = 1.80: falla. El marcado pesa 0.134 y los
   otros 39, juntos, el resto. Es la dilución: no importa dónde está la marca,
   importa cuántos compiten.
5. Subir q hasta 2.71: la muestra sale sin errores. La garantía para cualquier
   tira de 40 es q > 3.66, cuando el marcado pesa más que todos los demás
   juntos.
6. La señal de error: aquí llega a cada momento multiplicada sólo por su α_t.
   En la 13 llegaba multiplicada por un f en cada momento.
7. Cierre: la recurrente no hizo falta. Cada valor salió de su píxel. En la 15
   la quitamos, y la consulta sale de la tira misma.

## 11. Lo que cambia fuera de la página

- `ESPEC-14-Atencion.md` pasa a `ESPEC-15-ConsultaClave.md`, con los cambios
  de la sección de la 15 en `PLAN-atencion.md`.
- `README.md`, `Explica.md` e `index.html` agregan la 14 cuando esté hecha.
- En `DECISIONES.md` entra lo decidido aquí: el título, la red, el único
  parámetro q, la comparación con la celda que olvida, la tira 28 como tira de
  40 dibujada y la regla de que lo calculado no se selecciona como parámetro.

## 12. Por decidir

1. **Con qué q abre.**
   - (a) q = 0: abre con el promedio, la tira cargada sale mal y el alumno
     sube q. Sugerencia.
   - (b) q = 4: abre resuelta, como la 13.
2. **El recorrido de q.**
   - (a) [−6, 6], como todos los deslizadores de la serie. Con q negativo el
     marcado pesa menos que los demás, y eso también se puede mostrar.
     Sugerencia.
   - (b) [0, 6], porque los valores negativos no enseñan nada de la tarea.
3. **Cómo se muestra la celda de la 12.**
   - (a) Sólo sus cifras en el panel, y la página las verifica al montar.
     Sugerencia: un solo dibujo por página.
   - (b) Un segundo desenrollado con la celda, como en la 13.
4. **La tira de 40 dibujada.**
   - (a) La 28 de la muestra, la más difícil. Sugerencia: con ella el umbral
     de la muestra (2.71) se ve en pantalla.
   - (b) La de la 13, por continuidad. No muestra la dilución (§4).
