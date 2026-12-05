
# BasicRNA

Herramientas interactivas en el navegador para las primeras clases de redes neuronales: clasificación binaria con redes densas, convolucionales y recurrentes, y el camino de la señal de gradiente en el tiempo.

Cada módulo es un archivo HTML autocontenido (Canvas 2D, JavaScript nativo `binary64`, sin dependencias ni compilación). Diecisiete de los veinte no entrenan. En la 1, la 2, la 3, la 8 y la 10 los parámetros se mueven a mano con un deslizador, para ver el efecto directo en la frontera de decisión ($z = 0$, donde $z$ es el logit de la salida) y en la tasa de error. La 5 trae una red ya entrenada y el alumno cambia la entrada. La 7 avanza un momento a la vez con pesos fijos. La 11 elige una matriz de regreso y un empuje. La 12 construye la celda LSTM en cuatro etapas, con un deslizador para el sesgo de olvido o el de salida, la 13 mueve con deslizadores dos parámetros de esa celda, la 14 mueve uno solo, la consulta de la atención, la 15 mueve el giro φ y la concentración β de una consulta que sale de la tira, la 16 mueve el ángulo ψ y la concentración β de una consulta por posición, la 17 mueve el giro φ, común a las consultas de todos los momentos, y su concentración β, la 18 mueve los ángulos de dos cabezas, su concentración y los pesos de salida, la 19 arrastra los renglones de la tabla de palabras, con uno o dos números por palabra, y la 20 elige el bloque de W_Q, la concentración y los pesos de salida. Entrenan la 4, la 6 y la 9: descenso por gradiente estocástico de a un ejemplo, con un solo hiperparámetro expuesto, la tasa de aprendizaje $\eta$.

**Origen de las cifras.** Cada cifra sale de una constante del código, de una verificación que la página hace al montar o de un reporte nombrado, y dice quién la midió: «verificada por la página al montar», «medida por CC con el arnés» (CC es Claude Code), «medida por Claude en el chat», o que la cabecera de la página no registra quién la midió. Las que recalculó CC para este documento dicen cómo.

## Módulos

### 1. `1-Perceptron.html` — Perceptrón ($\mathbb{R}^2 \to [0, 1]$)

* **Arquitectura:** 2 entradas, salida con función sigmoide ($\sigma$).
* **Parámetros (3):** Pesos de entrada $\theta_0, \theta_1$ y sesgo $\theta_2$. Deslizador en $[-6, 6]$ con paso 0.01; la página abre con un sorteo uniforme en ese recorrido, semilla 20260913, y el sorteo $n$ de «Valores al azar» usa la semilla $20260913 + n$.
* **Ecuación de la frontera:** $\theta_0 x_1 + \theta_1 x_2 + \theta_2 = 0$.
* **Conjunto de datos:** 200 puntos linealmente separables (160 entrenamiento, 40 prueba), escritos en el archivo, en dos nubes gaussianas de desviación 0.20 centradas en $(-0.45, -0.38)$ y $(0.45, 0.40)$.
* **Objetivo:** Manipular la pendiente y el desplazamiento ortogonal de la recta en $\mathbb{R}^2$ hasta alcanzar cero errores de clasificación. Incluye pesos precalculados, $\theta = [3.0041, 2.5568, 0.0366]$: según la cabecera, salieron de descenso por gradiente con $\eta = 0.05$ y momento 0.9, parado al llegar a cero errores en las dos particiones con el mayor $|\theta|$ por encima de 3; no registra quién los calculó.
* **Al montar:** se verifica el ancla (ver «Especificaciones técnicas»).

### 2. `2-EditParam.html` — Red 2→4→1 con capa homogénea

* **Arquitectura:** Capa de entrada ($d=2$), una capa oculta (4 neuronas) y una neurona de salida sigmoide.
* **Parámetros (17):**
  * $\theta_{0 \dots 3}$: Pesos $x_1 \to h_j$
  * $\theta_{4 \dots 7}$: Pesos $x_2 \to h_j$
  * $\theta_{8 \dots 11}$: Sesgos de la capa oculta $b_{h_j}$
  * $\theta_{12 \dots 15}$: Pesos capa oculta a salida $v_j$
  * $\theta_{16}$: Sesgo de salida $b_y$

  Deslizador en $[-6, 6]$ con paso 0.01.

* **Activación de capa oculta:** Selector global entre $\text{ReLU}$ y $\tanh$. Con $\tanh$ se muestra además el intervalo de activación que barre cada neurona oculta sobre las 200 muestras.
* **Conjunto de datos:** 200 puntos (160 y 40), escritos en el archivo, no linealmente separables: la clase 0 en un disco central de radio hasta 0.41 y la clase 1 en el anillo que empieza en 0.60 (recalculado por CC con Python sobre los puntos del archivo: 0.4107 y 0.5973).
* **Objetivo:** Analizar la pérdida de intuición paramétrica individual en representaciones no lineales y contrastar la geometría de las fronteras resultantes (poligonal con $\text{ReLU}$ vs. suave con $\tanh$). Incluye configuraciones precalculadas con cero errores para ambas funciones; según la cabecera, salieron de descenso por gradiente con $\eta = 0.05$, momento 0.9 e inicialización Xavier, y no registra quién las calculó. Su mayor $|\theta|$ vale 5.22 (recalculado por CC sobre las constantes: 5.08 la de $\text{ReLU}$ y 5.2175 la de $\tanh$).
* **Al montar:** se verifica el ancla.

### 3. `3-EditActivFun.html` — Red 2→4→1 con activación por neurona

* **Arquitectura:** Red 2→4→1 con salida sigmoide donde cada neurona oculta $h_j$ admite una función de activación independiente. Los 17 parámetros van en el orden de la página 2; aparte, un arreglo de cuatro nombres de activación, uno por neurona.
* **Catálogo de activaciones disponibles:**
  * Identidad (lineal)
  * Escalón unitario (Heaviside)
  * $\text{ReLU}$
  * Tangente hiperbólica ($\tanh$)
  * Gaussiana ($\exp(-z^2)$)
  * Seno ($\sin(z)$)


* **Conjuntos de datos** (200 puntos cada uno, 160 y 40, escritos en el archivo). El mínimo de neuronas de cada casilla es resultado de una búsqueda numérica cuyo autor la cabecera no registra; la fila lineal sí se demuestra (cuatro neuronas lineales dan una sola recta).
  1. *Banda:* Cero errores con 1 gaussiana o 2 $\text{ReLU}$ (mínimos hallados por búsqueda numérica; pesos precalculados obtenidos por ajuste numérico).
  2. *Círculos:* los mismos puntos de la página 2. Cero errores con 2 gaussianas o 3 $\text{ReLU}$ (mínimos hallados por búsqueda numérica; pesos precalculados obtenidos por ajuste numérico).
  3. *Franjas periódicas:* Generado por el signo de $\sin(10 x_1)$, con 7 ceros en $(-1, 1)$ ($x_1 = k\pi/10$ con $|k| \le 3$), es decir 8 regiones en $[-1, 1]^2$; los puntos ocupan las ocho (recalculado por CC con Python sobre los puntos del archivo). Resuelto exactamente con 1 neurona periódica: la solución está escrita a mano, $w_{x_1} = 10$, $b = 0$, $v = 4$ y el resto en cero, y reproduce la regla que generó las etiquetas.
     * *Cota para $\text{ReLU}$ y escalón:* con 4 neuronas $\text{ReLU}$, la salida previa a la sigmoide, restringida a cualquier recta, es lineal a trozos con a lo más 4 quiebres, es decir a lo más 5 tramos rectos. Cada tramo cruza el cero a lo más una vez, así que hay a lo más 5 cruces y 6 regiones, menos que las 8 de la regla. Con escalón la salida previa es constante a trozos con a lo más 4 saltos: el signo sólo cambia en un salto, así que siguen siendo a lo más 4 cruces y 5 regiones. Es una cota demostrada sobre la regla en el cuadrado, no un resultado de búsqueda.
     * *Gaussiana:* el conteo no aplica, porque cada neurona aporta dos cruces y 8 cruces bastarían en principio. Que 4 gaussianas no lleguen a cero errores es resultado de búsqueda numérica, no cota demostrada.


* **Rango del deslizador:** $[-12, 12]$ (paso 0.01) para permitir frecuencias angulares suficientes en la función seno. El sorteo inicial es uniforme en $[-6, 6]$, y la página abre con las cuatro neuronas en $\text{ReLU}$.
* **Al montar:** se verifica el ancla de las aristas y la de los nodos. Que las tres soluciones den cero errores no se verifica al montar: la cabecera dice que se comprobó al hornearlas.

### 4. `4-Backprop.html` — Descenso por gradiente estocástico, un paso a la vez

* **Arquitectura y parámetros:** idénticos a los del módulo 2 (red 2→4→1, salida sigmoide, 17 parámetros en el mismo orden), y sobre el mismo conjunto de datos. Activación oculta conmutable entre $\text{ReLU}$ y $\tanh$; cada una conserva su propio vector de pesos, su contador de iteraciones, su historia de pérdida y su sorteador de puntos, de modo que el selector no reinicia ningún entrenamiento.

* **Función objetivo:** entropía cruzada binaria, es decir la log-verosimilitud negativa por punto,

  $$\mathcal{L}(\theta) = -\frac{1}{N}\sum_{n=1}^{N}\Big[y_n \log \hat{y}_n + (1-y_n)\log(1-\hat{y}_n)\Big],$$

  evaluada sobre las $N = 160$ muestras de entrenamiento tras cada actualización. Se calcula desde el logit $z$ de la salida con la forma $\max(z, 0) - y\,z + \log(1 + e^{-|z|})$, que es la misma función y no pasa por $\log 0$ aunque $\sigma(z)$ redondee a 0 o a 1; no hay recorte (D35).

* **Paso hacia atrás.** Componer la entropía cruzada con la sigmoide de salida cancela las dos derivadas y deja la diferencia sin factores:

  $$\delta_y = \hat{y} - y, \qquad \delta_j = \delta_y\, v_j\, \varphi'(z_j),$$
  $$\frac{\partial \mathcal{L}_n}{\partial w_{ij}} = \delta_j x_i, \qquad
    \frac{\partial \mathcal{L}_n}{\partial b_{h_j}} = \delta_j, \qquad
    \frac{\partial \mathcal{L}_n}{\partial v_j} = \delta_y a_j, \qquad
    \frac{\partial \mathcal{L}_n}{\partial b_y} = \delta_y,$$

  con actualización $\Delta\theta = -\eta\, \partial \mathcal{L}_n / \partial \theta$ sobre una sola muestra, sin momento y sin lote. La muestra se sortea con reposición entre las 160. Derivadas de activación: $\varphi'(z) = [z > 0]$ para $\text{ReLU}$ —mismo convenio con que se evalúa, $\varphi(z) = z\,[z>0]$— y $\varphi'(z) = 1 - a^2$ para $\tanh$.

* **Inicialización:** Xavier uniforme, $w \sim U(-a, a)$ con $a = \sqrt{6/(n_{\text{ent}} + n_{\text{sal}})}$ por capa, es decir $a_1 = 1$ y $a_2 = \sqrt{6/5} \approx 1.0954$; sesgos en cero. Es constante del archivo, no perilla: se sortea con la semilla base, 20260911, es la misma para las dos activaciones y el botón de reinicio devuelve exactamente ese vector. El sorteo de los puntos usa una semilla derivada de la base. No se usa el muestreo uniforme sobre todo el recorrido del deslizador de los otros módulos: con pesos de magnitud 5 la sigmoide arranca saturada, el gradiente es casi nulo y la curva no baja en los primeros mil pasos.

* **Único hiperparámetro expuesto:** tasa de aprendizaje $\eta \in [0.01, 0.30]$, paso 0.01, valor inicial 0.05. Se congela al comenzar cada paso animado, de modo que lo dibujado coincida con lo aplicado.

* **Convergencia medida** (inicialización y semillas del archivo, $\eta = 0.05$): cero mal clasificados en ambas particiones en la iteración 1413 con $\text{ReLU}$ y 2401 con $\tanh$, medida por Claude en Chrome sin ventana y en Node (`PROGRESO.md`). En esas iteraciones $\max_i |\theta_i|$ vale 5.26 y 4.45 respectivamente, y continuando hasta $2\times10^4$ iteraciones el máximo ronda 7.8 con $\text{ReLU}$; estas tres cifras están en el comentario de `ESCALA_GROSOR` y no registran quién las midió.

* **Controles de avance:** un paso animado en siete fases (500, 780, 680, 560, 480, 800 y 900 ms; 4.7 s en total) y tandas de 10 y 100 iteraciones con la animación desactivada, que ejecutan exactamente el mismo paso. Mientras se muestra un paso, el diagrama lee el vector de antes del ajuste, que es el que produjo ese $\hat{y}$ y esas $\delta$; los contadores, la pérdida, la curva y el mapa leen el de después (D32). Al terminar una tanda se apaga el resalte, para no presentar el último punto como representativo del conjunto. Con `prefers-reduced-motion: reduce` el paso se aplica sin animación y se muestra su lectura final.

* **Codificación visual del paso.** Se separan deliberadamente dos cantidades distintas definidas sobre la misma arista: la señal de error $\delta$, que depende del peso, y el ajuste $-\eta\,\delta_j a_i$, que además depende de la activación entrante.
  * $\delta$ se dibuja **en el nodo**, como anillo de grosor proporcional a $\sqrt{|\delta| / \max|\delta|}$ del paso; no se dibuja si $|\delta|$ es menor que $10^{-4}$ veces ese máximo.
  * El ajuste se dibuja **en la arista**, como pulso punteado de grosor proporcional a $\sqrt{|\Delta\theta_i| / \max_k |\Delta\theta_k|}$ del paso, con envolvente $\sin(\pi u)$.
  * El signo del ajuste usa dos tonos propios (violeta para incremento, ocre para decremento), porque azul y rojo ya codifican el signo del peso.
  * La propagación hacia adelante usa un marcador gris que recorre la arista con radio que crece con la raíz de la contribución $|\theta_i x_i|$ o $|\theta_i a_i|$ relativa a la mayor de su grupo.
  * **Advertencia de escala:** el grosor del pulso está normalizado contra el mayor ajuste *del mismo paso*, no contra la magnitud del peso. Es la única escala no absoluta de la página (la 6 y la 9 usan la misma escala relativa para sus ajustes), y responde a que los diecisiete ajustes de un paso con $\eta$ realista son del orden de $10^{-2}$ o menores. Queda declarado en la leyenda de la página.

* **Neuronas inactivas en el paso hacia atrás:** cuando $\varphi'(z_j) = 0$ —lo que con $\text{ReLU}$ ocurre siempre que $z_j \le 0$, y con $\tanh$ sólo por saturación numérica— la neurona no recibe señal y no cambian las tres aristas que le entran (sus dos pesos y su sesgo). La que sale, $v_j$, cambia por $\delta_y\,a_j$: con $\text{ReLU}$ no cambia, porque $a_j = 0$, y con $\tanh$ saturada sí cambia, porque $a_j = \pm 1$. Que no cambie ninguna de las cuatro aristas de la neurona sólo vale con $\text{ReLU}$. La página atenúa una arista sólo si su neurona tiene $\varphi' = 0$ y su ajuste es exactamente cero: con $\text{ReLU}$ las cuatro; con $\tanh$ saturada las tres que entran, y $v_j$ no, con su pulso dibujado. Rotula el nodo con $\varphi'=0$. «Neurona muerta» se reserva para la que queda inactiva con todos los datos y ya no se recupera (D38). Es el enlace con el escalón del módulo 3, cuya derivada es nula en todo punto donde existe.

* **Curva de la pérdida:** $\mathcal{L}$ frente al número de iteraciones, trazada desde la iteración cero y diezmada a un valor por columna de píxel (valores reales, no promedios de tramo). Incluye una marca en $\ln 2 \approx 0.693$, el valor de un clasificador que asigna probabilidad $0.5$ a toda muestra. Existe porque el contador de mal clasificados es entero y, actualizando de a un punto, brinca y ocasionalmente empeora: sin una cantidad continua al lado no hay forma de ver que el descenso progresa.

* **Al montar:** se verifican el ancla y el gradiente (ver «Especificaciones técnicas»).

### 5. `5-Convolucion.html` — CNN 6×6 ya entrenada

* **Arquitectura:** imagen de $6 \times 6$, un filtro de $3 \times 3$ con sesgo y sin relleno, mapa de $4 \times 4$, activación $\text{ReLU}$, 16 nodos y salida sigmoide. Etiqueta $1$ = vertical. En rigor la operación es correlación cruzada: el índice del filtro no se invierte.

* **Parámetros (27):**
  * $\theta_{0 \dots 8}$: pesos del filtro $w_{rs}$, por renglones
  * $\theta_{9}$: sesgo del filtro $b$
  * $\theta_{10 \dots 25}$: pesos $u_p$ de cada nodo a la salida
  * $\theta_{26}$: sesgo de salida $c$

  La celda $p$ del mapa está en la fila $i_p = \lfloor p/4 \rfloor$ (`p>>2`) y la columna $j_p = p \bmod 4$ (`p&3`). Ningún parámetro se mueve a mano: el alumno pinta la imagen (cada clic pone un píxel en 0 o en 1) o la elige de la galería.

* **Ecuaciones:**

  $$z_p = b + \sum_{r=0}^{2}\sum_{s=0}^{2} w_{rs}\, x_{i_p+r,\; j_p+s}, \qquad a_p = \max(z_p, 0), \qquad \hat{y} = \sigma\Big(c + \sum_{p=0}^{15} u_p\, a_p\Big).$$

* **Conjunto de datos:** 200 imágenes generadas por la página con splitmix32 y la semilla 20260928, un segmento de longitud 3 vertical u horizontal, con una sola intensidad por imagen en [0.75, 1], sobre fondo con ruido uniforme en [0, 0.25]. El trazo no toca las columnas 0 y 5: los horizontales empiezan en la columna 1 o 2. Sin ese margen esos trazos serían invisibles: medido con los pesos de la página 5 (la cabecera no registra quién lo midió), un vertical de 3 píxeles pintado en la columna 0 o en la 5 da la misma salida que el lienzo vacío, porque ninguna ventana lo tiene bajo su columna central y la ReLU apaga las celdas que lo ven. Estratificados: 80 verticales y 80 horizontales en las 160 de entrenamiento, 20 y 20 en las 40 de prueba, en orden mezclado dentro de cada partición.

* **Pesos incluidos:** La página trae dentro los pesos elegidos así: de los arranques con datos estratificados que llegaron a cero, el vector con mayor confianza mínima entre los que tienen todos sus parámetros con |θ| ≤ 6. La confianza mínima es la menor probabilidad que la red da a la clase correcta entre las 200 imágenes. Es el arranque 50128, con ReLU y η = 0.1, en la época 58: llegó a cero en la 8 y siguió 50 más. Confianza mínima 0.989 y cero errores en las 160 y en las 40; el vector salió del arnés `../BasicRNA-trabajo/entrena-cnn/elegir-pesos.js`, y ni la cabecera ni `TODO.md` registran quién lo corrió. El mayor |θ| vale 5.86 y es el de c (recalculado por CC sobre las constantes: 5.8629, índice 26). Que den cero errores en las dos particiones lo verifica la página al montar.

* **Trasponer el filtro:** Un clic en el cuadrito del filtro lo traspone y otro lo regresa; la página dice «trasponer» y no «girar» (un giro de 90 grados es otra operación; D34). Trasponer es lo que corresponde a trasponer la imagen. Sólo cambian los nueve números del filtro: b, los u_p y c se quedan iguales. La razón: el filtro es lo que la red busca, y cambiando el filtro la misma red busca otra cosa, sin reentrenar. La pregunta pasa a «¿Hay un trazo horizontal?», y los marcos de la galería y el contador se calculan contra ella. Con el filtro traspuesto hay 29 errores en las 160 y 9 en las 40, que son exactamente las 38 horizontales de las filas 0 y 5 (verificada por la página al montar), por la misma razón que un vertical en la columna 0 o 5: los datos no son simétricos, porque los verticales nunca tocan esas columnas y los horizontales sí tocan esas filas. Con trazos limpios en 1, las 16 horizontales de las filas 1 a 4 dicen «Sí», las 8 de las filas 0 y 5, las 24 verticales y el lienzo vacío dicen «No» (la cabecera no registra quién lo midió).

* **Argumento de las tres columnas y las tres filas:** El perceptrón de la primera página no puede con estos datos: las tres columnas de un cuadrado 3×3 suman lo mismo que sus tres filas, así que ninguna función lineal de los píxeles separa las clases. La imposibilidad se atribuye a ese argumento aplicado a la regla que genera los datos (verificado numéricamente, 2.7e-15), no al contador: sobre la muestra, la programación lineal con los 36 píxeles empieza a fallar desde unas 76 imágenes, y eso mide la capacidad lineal, cuántas imágenes alcanza a separar una función lineal con esa cantidad de rasgos, no la estructura del problema. Las dos cifras vienen de `TODO.md` §4, que no registra quién las midió.

* **Al montar:** se verifican el ancla (las posiciones p de celdas, nodos, ventanas y líneas), que los pesos den cero errores en las 160 y en las 40, que trasponer dos veces devuelva el filtro y que con el filtro traspuesto las mal clasificadas sean exactamente esas 38.

### 6. `6-BackpropCNN.html` — Un filtro 3×3 que aprende

* **Arquitectura y parámetros:** los del módulo 5 (la misma red, 27 parámetros en el mismo orden), con activación conmutable entre $\text{ReLU}$ y lineal, y las mismas 200 imágenes, generadas con la misma semilla.

* **Paso hacia atrás:**

  $$\delta = \hat{y} - y, \qquad \delta_p = \delta\, u_p\, \varphi'(z_p),$$
  $$\frac{\partial \mathcal{L}}{\partial u_p} = \delta\, a_p, \qquad
    \frac{\partial \mathcal{L}}{\partial c} = \delta, \qquad
    \frac{\partial \mathcal{L}}{\partial b} = \sum_{p} \delta_p, \qquad
    \frac{\partial \mathcal{L}}{\partial w_{rs}} = \sum_{p} \delta_p\, x_{i_p+r,\; j_p+s},$$

  con actualización $\Delta\theta = -\eta\, \partial \mathcal{L} / \partial \theta$. La pérdida es la de la página 4, calculada desde el logit y sin recorte (D35).

* **Entrenamiento:** SGD de a una imagen. Una época es una pasada por las 160 imágenes de entrenamiento, cada una una vez, en orden barajado de nuevo en cada época. Tasa $\eta \in [0.01, 0.20]$, inicial 0.05. Inicialización Xavier uniforme: $w$ en $\pm\sqrt{6/10}$, $u$ en $\pm\sqrt{6/17}$, $b = c = 0$. Sorteos con `splitmix32`. Activación $\text{ReLU}$ o lineal; cada una conserva su entrenamiento. Mientras se muestra un paso, el diagrama lee el vector de antes del ajuste (D32).

* **Escala del cambio:** una sola para los 27 parámetros, contra el mayor $|\Delta\theta|$ del paso, con raíz.

* **Al montar:** se verifican el ancla; los datos (80 y 80 en entrenamiento, 20 y 20 en prueba, tres píxeles de trazo en cada imagen); y el gradiente contra diferencias centradas ($h = 10^{-6}$, tolerancia $10^{-5}$), en las dos activaciones, con el vector inicial y con vectores al azar en $\pm 1.5$, al menos 500 derivadas, con un control que debe rechazar $b$ con el signo invertido. Con $\text{ReLU}$ se salta el ensayo si alguna $z_p$ está a menos de $10^{-4}$ de cero.

* **Cifras medidas** (las midió Claude Code con el arnés, `reporte.txt`): La fuente es `../BasicRNA-trabajo/entrena-cnn/reporte.txt`, fuera del repositorio. Con ReLU y datos estratificados, 200 arranques por tasa, semilla de datos 20260928 y tope de 100 épocas. Llegar es tener cero errores en las 160 y en las 40 al final de una época. Un arranque apagado termina con todas las z_p ≤ 0 en las 200 imágenes: todos los nodos en cero y la misma salida para todas.

  ```
  tasa    llegan    época de llegada (mediana)    apagados
  0.01    75/200    36                             4
  0.02    83/200    21                             4
  0.05    79/200     8                             8
  0.1     68/200     5                            14
  0.2     44/200     3                            48
  ```

  Con lineal no llega ninguno, en ninguna tasa. Los apagados crecen con la tasa, y ésa es la razón para exponerla; enlaza con las neuronas inactivas de la cuarta página. Entre el 25 % y el 51 % de los que llegan a cero vuelven a tener errores si se sigue entrenando 50 épocas más (con los estratificados, del 25 % al 46 %), y por eso la curva de la pérdida es necesaria. El éxito varía con el conjunto de datos: con ReLU y η = 0.05, en 21 conjuntos, va de 46 a 96 de 200 con sorteo libre, donde la semilla 20260928 da 96, la mejor de las 21 y no la típica (mediana 75); con los estratificados va de 60 a 92, y la 20260928 da 79, cerca de la mediana 76. La prueba casi nunca se separa del entrenamiento: con η = 0.05, 9 de 200 arranques estratificados tienen en alguna época cero errores en entrenamiento y alguno en prueba (8 de 200 con sorteo libre).

* **Arranque por omisión:** semilla 50013, definitiva (D39). Con el barajado de la página llega a cero errores con ReLU y η = 0.05 en la época 9, medida por Claude en el chat (`TODO.md` §4) y otra vez por Claude en Chrome sin ventana (`PROGRESO.md`); el reporte del arnés dice 10, porque el orden de las épocas de la página no se contrastó con el del arnés.

### 7. `7-NeuronaEnElTiempo.html` — Una neurona en el tiempo

* **Arquitectura:** una neurona lineal que lee una tira de píxeles, uno por momento, con un lazo de su salida anterior; y una neurona sigmoide que contesta al final. No entrena y no tiene deslizadores: el único gesto es avanzar un momento; además se pintan los píxeles y se eligen el modo y la longitud.

* **Parámetros (4, fijos):** $w = 2$ (píxel), $u$ (lazo), $b = -1$ (sesgo) y $v = 4$ (salida); el sesgo de la salida vale 0 y no se dibuja. Sólo $u$ cambia con el modo: «Recuerda», $u = 1$, y «Olvida», $u = 0$.

* **Ecuaciones:** $h_0 = 0$, $\;h_t = w\,x_t + u\,h_{t-1} + b$, $\;\hat{y} = \sigma(v\,h_T)$. Con recuerda, $h_t$ es unos menos ceros leídos hasta $t$ y la pregunta es «¿Hay más unos que ceros?»; con olvida, $h_t = 2x_t - 1$ y la pregunta es «¿el último píxel es 1?». Son las soluciones lineales de la mayoría y del último de la página 8.

* **Datos:** la tira cargada, de 7 o de 9 píxeles; abre en 1110100 (los dos píxeles más de la de 9 son 1 y 0). Las dos longitudes son impares: con recuerda el estado final nunca vale 0. Todos los valores son enteros exactos.

* **Al montar:** el ancla de la red dibujada una vez (cada peso con una línea, los dos extremos del lazo sobre la neurona); el ancla del registro, para 7 y 9 (una copia del píxel y del sesgo por columna, una del lazo por columna, contando la que sale del 0 inicial); la cuenta, en las 128 tiras de 7 y las 512 de 9, momento por momento, contra unos menos ceros o $2x_t - 1$, con la respuesta igual a la de la tarea; y el control: la neurona de olvida comparada contra la cuenta de recuerda tiene que fallar.

* **Cifras medidas:** el contenido mide 1158 px de ancho y 836 de alto, también con una ventana de 1181 px de ancho, medido por Claude en Chromium sin ventana. Cabe en 1196 × 940 sin desplazamiento: 836 es menos que 940.

### 8. `8-Recurrente.html` — Una neurona recurrente, a mano

* **Arquitectura:** una neurona de estado que lee la tira de izquierda a derecha y una salida sigmoide que lee el último estado. Interruptor de activación del estado: lineal o $\tanh$; cambiarlo no toca $\theta$.

* **Parámetros (5):** $\theta = [w, u, b, v, c]$: entrada → estado, estado anterior → estado, sesgo del estado, estado → salida y sesgo de la salida. Deslizador en $[-6, 6]$ con paso 0.01. La página abre con un sorteo uniforme en $[-2, 2]$, semilla 20260913, y el sorteo $n$ de «Valores al azar» usa $20260913 + n$.

* **Ecuaciones:** $h_0 = 0$, $\;h_t = \varphi(w\,x_t + u\,h_{t-1} + b)$, $\;\hat{y} = \sigma(v\,h_T + c)$. Con $w = 2$, $b = -1$ y $\varphi$ lineal, $h_T = \sum_t s_t\, u^{T-t}$ con $s_t = \pm 1$: la recurrencia es el método de Horner sobre el polinomio de coeficientes $s_1 \dots s_T$.

* **Tareas:** «El último», «La mayoría» y «El primero» (¿el último píxel es 1?, ¿hay más unos que ceros?, ¿el primer píxel es 1?). Las soluciones están escritas, no entrenadas, en el orden $[w, u, b, v, c]$:

  ```
                 el último         la mayoría              el primero
  lineal    [2, 0, −1, 4, 0]   [2, 1, −1, 4, 0]        [2, 2, −1, 4, 0]
  tanh      [2, 0, −1, 4, 0]   [0.28, 1.06, −0.14, 6, 0]   [2, 3, −1, 4, 0]
  ```

* **Datos:** entrenamiento son las 128 tiras de 7 píxeles, todas, en orden binario; prueba son 40 tiras distintas de 9, sorteadas con splitmix32 y la semilla 20260929. La página abre con la tira 1010100.

* **Al montar:** el ancla con copias, para 7 y 9 píxeles (cada índice con su número exacto de copias y cada copia uniendo lo que tiene que unir); el ancla de la red dibujada una vez; que las seis soluciones den cero errores en las dos particiones de su tarea; y que la recurrencia lineal coincida con el polinomio evaluado término a término (diferencia relativa de a lo más $10^{-12}$), con el vector inicial y las seis soluciones.

* **Cifras medidas:**
  * Con $\tanh$, $w = 2$, $u = 3$ y $b = -1$, los intervalos $[0.9524, 1)$ y $(-1, -0.9524]$ son invariantes bajo las dos entradas; el punto fijo estable de $\tanh(3h - 1)$ es 0.952427 y el inestable 0.530090, calculados por Claude con bisección en binary64.
  * Sin registro de quién las midió, en la cabecera: en la lineal con $v > 0$ y $c = 0$, los $u$ sin errores en las 128 tiras son $|u| \le 0.5$, $[0.925, 1.085]$ y $|u| \ge 1.985$; en la mayoría la ventana es $[0.955, 1.050]$ con las 40 de prueba. Con $\tanh$ y la solución de la mayoría, cero errores en las 512 tiras de 9, 2 de 2048 en las de 11 y 22 de 8192 en las de 13. La menor confianza en la clase correcta es 0.98 en las lineales y en el primero con $\tanh$, 0.95 en el último con $\tanh$ y 0.62 en la mayoría con $\tanh$. Con el sorteo en $\pm 6$, el 96 % de las tiras sale con $\hat{y}$ pegada a 0 o a 1, y con $\pm 2$ el 48 % (200 sorteos, en la lineal).
  * El contenido mide 919 px de alto, también con 1181 px de ancho, medido por Claude en Chromium sin ventana.

### 9. `9-BackpropTiempo.html` — Retropropagación en el tiempo

* **Arquitectura y parámetros:** la red de la página 8 sin cambios, $\theta = [w, u, b, v, c]$, lineal o $\tanh$, con sus tres tareas. Las seis combinaciones de tarea y activación arrancan del mismo vector y cada una conserva su entrenamiento.

* **Paso hacia atrás:** $\delta = \hat{y} - y$ en la salida; $\delta_T = \delta\, v\, \varphi'(z_T)$; $\delta_t = \delta_{t+1}\, u\, \varphi'(z_t)$, con la $\varphi'$ del estado de la izquierda, que es el factor escrito sobre cada flecha. Cada copia pide su parte y cada parámetro cambia por la suma: la copia $t$ de $w$ pide $\delta_t x_t$, la de $b$ pide $\delta_t$ y la de $u$ que une el estado $t$ con el $t+1$ pide $\delta_{t+1} h_t$. La pérdida se calcula desde el logit $s$, $\max(s, 0) - y\,s + \log(1 + e^{-|s|})$, sin recorte (D35); la clase se decide con $s \ge 0$.

* **Entrenamiento:** SGD de a una tira. Una época es una pasada por las 128 tiras, en orden barajado de nuevo cada época (Fisher–Yates); «Un paso» animado en ocho tiempos, «+1 época» y «+10 épocas». Tasa $\eta \in [0.01, 0.30]$, inicial 0.10. Arranque: cinco números uniformes en $\pm 0.5$ con splitmix32 y la semilla 1001, $\theta = [-0.4850, 0.2080, 0.3083, 0.3056, 0.4079]$; del mismo sorteador salen los barajados. La página abre en «el último» con $\tanh$. Mientras se muestra un paso, el diagrama y el panel leen el vector de antes del ajuste (D32), salvo la red dibujada una vez, que muestra los valores nuevos al aplicarse el paso (D33).

* **Datos:** los de la página 8 (las 128 tiras de 7 y las 40 de 9, semilla 20260929). Las 40 de prueba no entrenan.

* **Escalas:** el anillo de $\delta$ va en escala logarítmica y absoluta, de $10^{-9}$ a 10, y bajo cada estado se escribe la potencia de diez de $|\delta|$; el pulso de lo que pide cada copia va contra el mayor de ese paso, con raíz, en una sola escala con las cinco sumas.

* **Divergencia:** un paso se aplica sólo si el vector nuevo es finito y da un logit finito en las 168 tiras; si no, no se aplica, la red queda en su último estado finito y el pie lo dice.

* **Al montar:** el ancla con copias, para 7 y 9; el ancla de la red dibujada una vez; los datos (las 128 tiras son 0..127 en binario, las 40 de prueba son distintas); el gradiente contra diferencias centradas en los cinco parámetros, las dos activaciones y las tres tareas, con el vector inicial y con vectores al azar en $\pm 1.5$ (600 derivadas, $H = 10^{-5}$, tolerancia $10^{-5}$), con el control de $b$ invertido; y la cadena: en las 128 tiras y las dos activaciones, $\delta_t$ es exactamente $\delta_{t+1}$ por el factor escrito, y $\delta_1/\delta_T$ coincide con el producto de los factores salvo $10^{-12}$.

* **Cifras medidas:**
  * El peor error relativo del gradiente es $1.4 \times 10^{-7}$, medido por Claude; la diferencia en la cadena, $3.4 \times 10^{-16}$, la cabecera no registra quién la midió.
  * Con lineal en la mayoría y $\eta = 0.1$, la red se detiene con 426 pasos aplicados y su pérdida media vale $5.3 \times 10^{48}$; con $\tanh$ en «el primero» el arranque termina las 400 épocas con $u = 0.130$ y falla 64 tiras. Medidas por Claude en Chrome sin ventana y Node (`PROGRESO.md`). Que se detiene en la época 4, tira 43, lo dice la cabecera sin registrar quién lo midió.
  * Sin registro de quién las midió, en la cabecera («medido con el código de esta página», 20 arranques, semillas 1001 a 1020, $\eta = 0.1$, 400 épocas; llegar es cero errores en las 128 y en las 40):

    ```
                    el último         la mayoría              el primero
    tanh            20/20, época 1    0/20                    1/20 (época 9)
    lineal          20/20, época 1    0/20, las 20            0/20, 1
                                      divergen (épocas 2–22)  diverge
    ```

    Con lineal en la mayoría, $\eta = 0.01$ da 20 de 20 (mediana en la época 25) y $\eta = 0.03$ da 20 de 20 que después divergen. Con el arranque de la página y $\tanh$, el factor de cada flecha vale 0.196 en la mediana de las 128 tiras × 6 flechas y $\delta_1/\delta_7$ vale $5.6 \times 10^{-5}$ en la mediana.
  * El contenido mide 904 px de alto, medido por Claude en Chromium sin ventana.

### 10. `10-VariasNeuronas.html` — Varias neuronas de estado

* **Arquitectura:** $n$ neuronas de estado $\tanh$, cada una con lo que todas dieron en el momento anterior (forma de Elman: una columna «de antes» con una copia de cada neurona), y una salida sigmoide. $n = 2$ para la paridad y $n = 3$ para el residuo entre tres.

* **Parámetros (11 con dos neuronas, 19 con tres):** en este orden, $W$ ($n$ pesos del píxel), $U$ ($n^2$, por renglones: el índice $n + i\,n + j$ es $u_{ij}$, la línea de $h_j$ de antes a $h_i$), $b$ ($n$ sesgos), $v$ ($n$ pesos a la salida) y $c$. Deslizador en $[-6, 6]$; sorteo inicial en $\pm 2$, con la semilla $20260913 + 1000\,k$ para la tarea $k$. Cada tarea guarda sus propios valores.

* **Ecuaciones:** $h_0 = 0$, $\;h_t = \tanh(W x_t + U h_{t-1} + b)$, $\;\hat{y} = \sigma(v \cdot h_T + c)$.

* **Tareas y soluciones:**
  * Paridad, «¿Número impar de unos?», escrita: $W = [4, 4]$, $U = [[2, -2], [2, -2]]$, $b = [-2, -6]$, $v = [3, -3]$, $c = -3$.
  * Residuo entre tres, «¿Múltiplo de 3 unos?», hallada por búsqueda y redondeada a múltiplos de 0.5: $W = [2, 4, -5.5]$, $U = [[1.5, -2, -1], [3.5, -3, 0.5], [-0.5, 3, 2.5]]$, $b = [-3, -6, 2.5]$, $v = [0, 6, 6]$, $c = 6$ (D15).

* **Datos:** los de la página 8 (128 tiras de 7 y 40 de 9, semilla 20260929); además, para verificar, todas las tiras de 12 y de 16 píxeles. La página abre con la tira 1011010.

* **Al montar:** el ancla de la red de arriba, para 2 y 3 neuronas; el ancla del desenrollado, para 2 y 3 neuronas y tiras de 7 y 9 (del píxel $n\,T$ copias, de regreso $n^2 (T-1)$, a la salida $n$, el sesgo de salida 1); las dos soluciones dan cero errores en las dos particiones y en todas las tiras de 12 y de 16; y los controles: la paridad con $u_{12} = 0$ y el residuo con el sesgo de $h_2$ en $-1.5$ tienen que fallar.

* **Cifras medidas:**
  * Con neuronas de umbral, búsqueda exhaustiva de Claude sobre las 164 funciones posibles con dos neuronas: la paridad sí, con 16 combinaciones; el residuo, con ninguna.
  * Con $\tanh$, búsqueda de CC por gradiente: paridad con 2 neuronas, 26 de 500 arranques sin errores en las tiras de 7 y de 9; residuo con 2, 0 de 2500; residuo con 3, 42 de 3500.
  * Medidas por Claude: la paridad da 0 errores en todas las tiras de 7, 9, 12 y 16, con peor confianza 0.9413; el residuo, 0 errores en las mismas, con peor confianza 0.9885. La máquina de umbral que realiza la red del residuo la midió CC exacta en las 131070 tiras de 1 a 16.
  * El contenido mide 934 px de alto, medido por Claude en Chromium sin ventana.

### 11. `11-LazoComoMatriz.html` — El lazo como matriz

La teoría de esta página —de un número a una matriz, el radio espectral $\rho$ y el mayor valor singular $\sigma_1$, la desigualdad fundamental y las cinco matrices preparadas— está en `doc/LazoComoMatriz.md`. Aquí va lo que hace la página.

* **Arquitectura:** dos neuronas de memoria, una entrada de un bit por momento, $T = 40$ momentos. No entrena: $v$, $c$ e $y$ no intervienen y no se dibujan.

* **Parámetros:** la matriz $U$ ($2 \times 2$), elegida entre cinco; la activación, lineal o $\tanh$; y el empuje $a \in [0, 2]$, paso 0.05, inicial 0.2, que fija $W = a\,(1, 0.5)$ y $b = a\,(0.3, -0.2)$. $u_{ij}$ es el peso de la línea que va de la neurona $j$ a la neurona $i$.

* **Ecuaciones:** $z_t = W x_t + U h_{t-1} + b$, $\;h_t = \varphi(z_t)$, $\;h_0 = (0, 0)$; la señal $\delta_t = \partial L / \partial z_t$ regresa con $\delta_t = D_t\, U^{\mathsf T} \delta_{t+1}$, $D_t = \operatorname{diag}(\varphi'(z_{t,1}), \varphi'(z_{t,2}))$. Con 40 momentos hay 39 regresos; el botón «Regresar un momento» da uno y el contador dice «regreso $k$ de 39». $\delta_T$ lo pone la matriz elegida, mide 1 y el alumno lo puede girar.

* **Las cinco matrices** (constantes del código; $\rho$, $\sigma_1$ y si son normales, verificados por la página al montar):

  ```
  1 diagonal     [0.9 0; 0 0.5]        ρ 0.9   σ₁ 0.9     normal
  2 simétrica    [0.8 0.4; 0.4 0.8]    ρ 1.2   σ₁ 1.2     normal
  3 giro         0.9·(giro de 30°)     ρ 0.9   σ₁ 0.9     normal
  4 joroba       [0.9 1; 0 0.9]        ρ 0.9   σ₁ 1.530   no normal
  5 nilpotente   [2 −2; 2 −2]          ρ 0     σ₁ 4       no normal
  ```

* **Datos:** 40 bits sorteados una vez con splitmix32 y la semilla 20261007.

* **Al montar:** el ancla del dibujo (cuatro líneas de regreso, una por par $(i, j)$, cada una de la copia $j$ a la neurona $i$, con grosor y color de $U_{ij}$, y el mismo número en la ecuación de regreso); el gradiente: para las cinco matrices, lineal y $\tanh$, $a = 0.2$ y $a = 1$, en ocho momentos, la señal contra diferencias centradas de $L = g \cdot h_8$, tolerancia $10^{-6}$; el control: con $U$ en lugar de $U^{\mathsf T}$ tiene que fallar en las tres matrices no simétricas; y las cifras que afirma: $\rho$, $\sigma_1$ y $\sigma_2$ de cada matriz, cuáles son normales, $U^{\mathsf T}U^{\mathsf T} = 0$ exacto en la 5, $U^{\mathsf T}(1, 0) = (0.779, -0.450)$ en la 3, y en la 4, en lineal, largo 3.893 en el regreso 9 y primera vez bajo 1 en el regreso 35.

* **Cifras medidas:** peor error relativo del gradiente $4.2 \times 10^{-10}$, medido por Claude; los errores del control, 0.55, 2.08 y 2.30, la cabecera no registra quién los midió. En $\tanh$ con $a = 0.2$, medido por Claude con un arnés en Node: la simétrica, que en lineal crece hasta 866 en el regreso 39, cae a 0.34 en el primer regreso y a $7 \times 10^{-7}$ en el 20; la joroba sube sólo hasta 1.26; la nilpotente pasa de 3.53 a 0.91 en el segundo regreso. El contenido más alto mide 924 px a 1196 × 940, medido por Claude en Chromium sin ventana.

### 12. `12-CeldaLSTM.html` — La celda LSTM: cuatro neuronas en lugar de una

* **Arquitectura:** donde la 8 tenía una neurona, la celda tiene cuatro, y las cuatro leen lo mismo: la salida anterior $h$, el píxel, la marca y el 1 del sesgo. Una es la neurona de la 8, que aquí se llama el candidato $g$. Las otras tres son compuertas sigmoides (olvido $f$, entrada $i$, salida $o$): su salida, entre 0 y 1, no es una respuesta sino un factor que multiplica otra señal. Lo nuevo es la línea de la celda, que guarda la memoria $c$ y en cada momento la multiplica por $f$. La página agrega las neuronas de una en una, en cuatro etapas con botón propio; el tiempo avanza con «Siguiente momento», con el rótulo «momento $n$ de 7». «Paso» no se usa: queda para el paso de entrenamiento (D46). No entrena.

* **Las cuatro etapas y sus parámetros** (5, 8, 14 y 18; los números de la neurona de la 8 no cambian: $w = 2$, $b = -1$, $v = 4$, $b_y = 0$):
  1. La neurona de la 8 con $\tanh$, $w = 2$, $u = 3$, $b = -1$: «el primero».
  2. La compuerta de olvido, $f = \sigma(b_f)$, y la memoria $c$; el candidato pierde su lazo: $g_t = \tanh(2x_t - 1)$, $c_t = f\,c_{t-1} + g_t$, $h_t = \tanh(c_t)$. Deslizador de $b_f$ en $[-6, 6]$, paso 0.01, abre en 6.
  3. La compuerta de entrada, $i_t = \sigma(6 m_t - 6)$, abierta por la marca $m_t$; $c_t = f\,c_{t-1} + i_t g_t$; $b_f = 6$ fijo. Tarea «el marcado»: ¿el píxel marcado es 1? La marca no aparece en las etapas 1 y 2; la etapa 3 dice qué es.
  4. La compuerta de salida, $o = \sigma(b_o)$, $h_t = o \tanh(c_t)$. El deslizador mueve $b_f$ o $b_o$, a elegir; los dos en $[-6, 6]$ y abren en 6 (D43).

  En todas, $\hat{y} = \sigma(4h)$ y la clase se decide con el logit $4h \ge 0$. La salida de arriba, junto a la celda, responde como si la tira terminara en el momento en turno, igual que el panel; la de abajo responde al final de la tira (D47).

* **Por qué «el primero» no llega a cero en la etapa 2:** $c_T = \sum_t f^{T-t} g_t$ con $g_t = \pm\tanh(1)$. Las tiras 1010100 (clase 1) y 0010101 (clase 0) sólo intercambian el primer y el último píxel, y $c_T(1010100) - c_T(0010101) = 2\tanh(1)\,(f^6 - 1) < 0$ para todo $f < 1$. La que debe decir «Sí» termina con menos memoria y la salida crece con la memoria, así que una de las dos sale mal con cualquier $b_f$. La demostración es de OpenAI (revisión del 27 de noviembre de 2026); la etapa 2 la da en su texto y la página la verifica al montar.

* **Datos:** etapas 1 y 2, los de la 8 (128 tiras de 7 y 40 tiras distintas de 9, semilla 20260929). Etapas 3 y 4, las 896 tiras de 7 (las 128 con la marca en cada posición) y 40 tiras de 40 con una marca, sorteadas con splitmix32 y la semilla 20261013: para cada una, 40 píxeles (0 si el sorteo da menos de 0.5) y después la marca, $\lfloor 40 \cdot \text{sorteo} \rfloor$; se descarta una tira repetida. Este procedimiento lo fijó Claude al construir. La tira cargada abre en 1010010 con la marca en el momento 1.

* **Dibujo:** arriba la celda, dibujada una vez, con una línea por parámetro y grosor contra el tope 6, con raíz. Abajo el desenrollado, sin pesos y en gris; su nodo $h$ crece con $|h|$, lleno si $h \ge 0$ y hueco si $h < 0$. Las compuertas se escriben con tres decimales, y con cuatro cerca de 0 o de 1 ($\sigma(6) = 0.9975$, no 1.00). Los controles van en una columna a la derecha, con un texto por etapa que dice qué cambió, qué probar y qué se ve.

* **Al montar:** el ancla: en cada etapa, una línea por parámetro (5, 8, 14 y 18), cada una uniendo su fuente con su neurona, sin repetir el par. Los datos: las 40 tiras de 9 y las 40 de 40 son distintas, y cada tira de 40 tiene una sola marca. Etapa 1: cero errores en las 128 tiras de 7 y las 40 de 9; y lo que dice su texto: desde el primer momento $h$ no cambia de signo y se queda arriba de 0.53 o abajo de −0.53 en las 128 tiras (0.5301 es el punto fijo inestable de $\tanh(3h - 1)$). Etapa 2: ningún $b_f$ de la rejilla del deslizador da cero en «el primero»; y en toda la rejilla la diferencia de memorias de 1010100 y 0010101 es negativa y vale $2\tanh(1)(f^6 - 1)$ salvo $10^{-14}$. Etapas 3 y 4 con $b_f = 6$: cero errores en las 896 y en las 40 de 40. Etapa 4: con $b_f = 6$ y cualquier $b_o$ de la rejilla, cero errores en las dos particiones; el control: con $b_f = -2$ la celda tiene que fallar. Los números escritos en los textos (0.76, 0.0025, 0.9975 y 0.500) coinciden con los que calcula la página.

* **Cifras medidas:**
  * Medidas por Claude en el chat, etapa 4 con $b_o = 6$ (errores en las 896 tiras de 7 / en las 40 de 40). Las tiras largas fallan antes:

    ```
    b_f    6      3      2      1       0       −2
           0/0    0/0    0/1    0/10    0/12    256/12
    ```

  * En la etapa 2 el mínimo en la rejilla es de 44 errores en las 128 tiras de «el primero», medido por Claude en el chat. La página lo recalcula al montar, y CC leyó 44 en su `VERIF` con el arnés en Chrome sin ventana, junto con el peor apartamiento de la diferencia de memorias, $5.6 \times 10^{-16}$, y los 256 errores del control.
  * Medidas por OpenAI en Chromium y reproducidas por Claude: con la tira 1010010, la marca en 1 y $b_f = 6$, la memoria final vale 0.371439 con cualquier $b_o$, y $h_7$ vale 0.000878, 0.177625 y 0.354372 con $b_o = -6$, 0 y 6.

### 13. `13-CaminoGradiente.html` — El camino del gradiente en la memoria

* **Arquitectura:** una tira de píxeles y una marca, leídas por dos redes que ya existen en la serie; en cada momento se calcula la señal de error que llega a la memoria de cada una, y se compara cuánto de ella llega al momento 1. No entrena. Tres lecciones, en este orden: en la recurrente la señal se desvanece y en la celda, con $f$ cerca de 1, llega casi entera; la celda no elimina el desvanecimiento, lo controla con $f$; y el camino por la línea de la celda no es toda la señal, porque si el candidato tiene lazo aparece otro camino.
  * La recurrente de la 8 con su solución de «el primero»: $z_t = 2x_t + 3h_{t-1} - 1$, $h_t = \tanh(z_t)$, $\hat{y} = \sigma(4 h_T)$.
  * La celda de la etapa 4 de la 12 con su solución de «el marcado»: $f = \sigma(b_f)$, $i_t = \sigma(6 m_t - 6)$, $g_t = \tanh(2x_t - 1 + u_g h_{t-1})$, $o = \sigma(6)$; $c_t = f\,c_{t-1} + i_t g_t$, $h_t = o \tanh(c_t)$, $\hat{y} = \sigma(4 h_T)$.

* **Parámetros:** sólo se mueven dos, con deslizador: el sesgo de olvido $b_f$, en $[-6, 6]$, paso 0.01, abre en 6; y el lazo del candidato $u_g$, en el mismo recorrido, abre en 0. Con $u_g = 3$, marcado en el deslizador, el candidato recupera el lazo de la neurona de la 8, el que la 12 le quita en su etapa 2.

* **Ecuaciones:** en la recurrente, $\delta_t = \partial L / \partial z_t$, la de la página 9, con el factor $u\,\varphi'(z_t)$ del estado de la izquierda. En la celda, $G_t = \partial L / \partial c_t$ en el nodo de memoria del grafo: incluye el camino de $c_t$ a $h_t$ y de ahí a todo lo que $h_t$ afecta; no es la derivada respecto de $c_t$ con $h_t$ fija. El camino directo es $D_t = G_T\, f_{t+1} \cdots f_T$. El factor de regreso de un tramo es
  $$G_{t-1} = (f + A_t B_{t-1})\, G_t, \qquad A_t = i_t (1 - g_t^2)\, u_g, \quad B_t = o\,(1 - \tanh^2 c_t),$$
  y vale porque $f$, $i$ y $o$ no leen $h$ (la simplificación es de OpenAI). Se escribe bajo cada tramo y en el panel. Con $u_g = 0$, $A_t = 0$, el único camino es la línea de la celda y $G_t = D_t$ bit a bit. Con $u_g \ne 0$, $A_t \ne 0$ en todos los momentos, también sin marca, porque ahí $i = \sigma(-6) = 0.0025$ y no 0. El jacobiano temporal del estado $s_t = (c_t, h_t)$ es $\begin{bmatrix} f & A_t \\ B_t f & B_t A_t \end{bmatrix}$; es del tamaño de las matrices de la 11, cambia con cada momento como allá $D_t U^\top$, y con $u_g = 0$ su segunda columna es cero. La pérdida es la de la serie, desde el logit y sin recorte; la clase se decide con $z \ge 0$.

* **Datos:** la tira cargada, 7 píxeles y una marca, editables con clics; abre en 1010010 con la marca en 1. La tira de 40 son esos 7 y la marca, seguidos de 33 píxeles fijos sorteados con splitmix32 y la semilla 20261126.

* **Dibujo:** arriba los dos desenrollados con la columna de cada momento en la misma vertical, con la fila de la marca y la de los píxeles compartidas. La recurrente con el dibujo de la 9 (anillo de $\delta$ en escala logarítmica y absoluta de $10^{-9}$ a 10, factor sobre cada flecha, potencia de diez escrita). La celda con el desenrollado de la 12, el anillo de $G$ en cada nodo $c$, $\times f$ bajo cada tramo, y el camino extra como línea gris punteada de $h_{t-1}$ a $c_t$, de grosor $|A_t|$ contra el tope 3 ($0.5 \cdot 1 \cdot 6$, el mayor posible), con raíz. Abajo la gráfica de $\log_{10}|\text{señal}|$ con ejes fijos ($10^{-9}$ a 10 para la tira de 7, $10^{-60}$ a 10 para la de 40); un círculo hueco marca el signo contrario al del último momento, y el camino directo va ancho y claro, debajo del total, para que se vean los dos cuando coinciden. El pie, bajo la gráfica, distingue atenuación, conservación, amplificación, cambio de signo y anulación, y da el factor. Las compuertas se escriben con cuatro decimales cerca de 1.

* **Al montar:**
  1. El ancla: siete columnas, cada una con su marca, su píxel, su estado de la recurrente, su nodo $c$ y su nodo $h$ en la misma vertical; seis flechas $u$, cada una de su columna a la siguiente; y el camino extra de cada momento, de $h_{t-1}$ (en el momento 1, de la caja de $h_0$) a $c_t$.
  2. Los 33 píxeles coinciden con la cadena escrita en el código.
  3. La recurrente da cero errores en las 128 tiras de 7 y la celda en las 896, con $u_g = 0$ y con $u_g = 3$; el control con $b_f = -2$ tiene que fallar.
  4. $G_t$ contra diferencias centradas en el nodo $c_t$ ($b_f \in \{6, 3, 1, 0\}$, $u_g \in \{0, 3, -2.5, 6\}$, las 896 tiras, tolerancia $10^{-6}$ donde $|G_t| \ge 10^{-9}$), con el control del signo de $A_t$ invertido.
  5. La cadena exacta de la recurrente, y su gradiente contra diferencias centradas con 40 vectores al azar en $\pm 1.5$ ($H = 10^{-5}$, tolerancia $10^{-5}$, al menos 500 derivadas), con el control de la $\varphi'$ del estado de la derecha.
  6. Con $u_g = 0$, $G_t = D_t$ exacto en las 896 tiras y $b_f \in \{6, 3, 1, 0, -2\}$.
  7. Las cuatro entradas del jacobiano contra diferencias centradas en la tira cargada, $b_f \in \{6, 0\}$ y $u_g \in \{0, 3\}$, tolerancia $10^{-6}$.
  8. El factor de regreso $f + A_t B_{t-1}$ da $G_{t-1}$ desde $G_t$ salvo $10^{-13}$, con $b_f \in \{6, 3, 1, 0\}$, $u_g \in \{0, 3, -2.5, 6, -6\}$ y las 896 tiras; el control, con $B_t$ en lugar de $B_{t-1}$, tiene que apartarse más de $10^{-6}$.

* **Cifras medidas:**
  * Medidas por OpenAI en Chromium y reproducidas por Claude en Chrome sin ventana con las funciones de la página (tira 1010010, $b_f = 6$). Con $u_g = 0$ y la marca en 1, la señal del momento 1 entre la del último vale, en la recurrente, $2.77 \times 10^{-6}$ (tira de 7) y $3.53 \times 10^{-56}$ (tira de 40); en la celda, 0.9853 y 0.9080. En la tira de 40 con la marca en el momento 4, el camino directo vale 0.9080 con cualquier $u_g$, y el total vale −0.1898, 0.9080, 1.6857 y 2.2334 con $u_g = -6$, 0, 3 y 6.
  * Las verificaciones al montar, medidas por Claude: $G$ contra diferencias centradas, peor $7.9 \times 10^{-8}$; la recurrente, $6.4 \times 10^{-10}$ en 2240 derivadas; el jacobiano, $4.9 \times 10^{-8}$; el factor de regreso, $3.7 \times 10^{-16}$. CC leyó las mismas cuatro en el `VERIF` de la página con el arnés en Chrome sin ventana, y además los controles: 0.0023 el de la celda, 0.097 el del factor y 256 errores el de $b_f = -2$.

### 14. `14-Consultar.html` — Consultar en lugar de guardar

* **Arquitectura:** la tarea «el marcado» de la 12 y la 13, sin memoria. No hay lazo: ningún momento recibe nada del anterior. Al final, la red mira todos los momentos y toma una mezcla pesada de sus valores. Para cada momento $t$, con la marca $m_t$:
  $$v_t = \tanh(2x_t - 1), \quad s_t = q\,m_t, \quad \alpha_t = \frac{e^{s_t}}{\sum_j e^{s_j}}, \quad r = \sum_t \alpha_t v_t, \quad \hat{y} = \sigma(4r).$$
  El valor es el candidato de la 12 sin lazo ($\pm 0.762$); la clave de cada momento es su marca y la consulta es $q$. La clase se decide con $z = 4r \ge 0$. No entrena.

* **Parámetros:** sólo $q$, con deslizador en $[-6, 6]$, paso 0.01, marcas en 0, $\ln 6$ y $\ln 39$; abre en 0 (D52, D53).

* **Ecuaciones:** el marcado pesa $\alpha_m = e^q / (e^q + T - 1)$ y cada uno de los demás $1/(e^q + T - 1)$, dondequiera que esté la marca. Con $C$ píxeles no marcados contrarios al marcado y $F = T - 1 - C$ que coinciden, acierta si $e^q > C - F$; el peor caso, $C = T - 1$, da la garantía $q > \ln(T - 1)$, es decir $\alpha_m > 1/2$: $q > \ln 6 = 1.79$ con $T = 7$ y $q > \ln 39 = 3.66$ con $T = 40$. La señal de error llega con un solo factor: $\partial r / \partial v_t = \alpha_t$. La celda falla por distancia; la consulta, por dilución.

* **Datos:** las 896 tiras de 7 y las 40 tiras de 40 de la 12 (semilla 20261013). La tira cargada abre en 1010010 con la marca en 1 y se edita con clics. La tira de 40 que se dibuja es la 28 de la muestra, la de más contrarios (27, píxel marcado blanco, marca en 33), que acierta con $q > \ln 15 = 2.71$ (D55); no se edita.

* **Dibujo:** el desenrollado, una columna por momento con marca, píxel y valor; de cada valor, una línea de atención a lo consultado $r$, gris pizarra, de grosor $\alpha_t$ contra el tope 1, con raíz; de $r$ a la salida, la línea del peso 4. Debajo, la matriz de atención, que con una sola consulta es un renglón. Un clic en una celda ilumina su momento en violeta y el panel da $s_t$, $\alpha_t$ y $\alpha_t v_t$; no mueve nada. La celda de la 12 no se dibuja: sus errores van en el panel (D54).

* **Al montar:**
  1. El ancla en las dos tiras: cada columna con su marca, su píxel, su valor, su línea hacia $r$ y su celda, que leen el $\alpha$ de su índice; control con las celdas corridas un lugar. Lo consultado, recalculado desde las celdas, es $r$ bit a bit.
  2. La muestra: la primera y la última tira, sus marcas, 807 píxeles negros y la tira 28; control con la semilla 20261014.
  3. Los pesos suman 1 y tienen la forma cerrada, salvo $10^{-12}$, en las 936 tiras con $q \in \{-6, 0, 1.79, 3, 6\}$; con $q = 0$, $r$ es el promedio. Control: con $T$ en lugar de $T - 1$.
  4. La tabla de abajo, con el control de los 14 errores en $q = 1.79 < \ln 6$; los números escritos; y la regla del pie contra la red, con el control de la regla sin $F$.
  5. La celda de la 12, sólo hacia adelante: 0 y 0 con $b_f = 6$, 0 y 10 con $b_f = 1$; control: 256 de 896 con $b_f = -2$.
  6. $\partial r/\partial v_t$ contra diferencias centradas ($H = 10^{-5}$, tolerancia relativa $10^{-8}$) en la tira cargada y la 28, con $q \in \{0, 3\}$; control con el $\alpha$ del momento vecino.

* **Cifras medidas:**
  * Por Claude en el chat (Node.js) y reproducidas por CC en Node.js y, en los contadores de la página, en Chrome sin ventana. Errores en las 896 tiras de 7 / en las 40 de 40:
    ```
    q       0       1      1.5     1.79    1.80    2      2.5    2.70   2.71   3.67
            308/16  98/14  14/12   14/7    0/7     0/4    0/1    0/1    0/0    0/0
    ```
  * La tira cargada da $\hat{y} = 0.393$ con $q = 0$, 0.734 con 1.79 y 0.934 con 4 (Claude en el chat; CC lo reprodujo en Node.js).
  * Las verificaciones al montar, leídas por CC en el `VERIF` con el arnés en Chrome sin ventana: pesos, peor $3.1 \times 10^{-15}$ (control $0.038$); la señal, peor $1.4 \times 10^{-10}$ en 94 derivadas (el control rechaza 4); la regla del pie sin discrepancias (el control discrepa en 47388 casos). Tardan unos 0.3 s.

## Especificaciones técnicas

* **Ancla estructural entre diagrama y vector de parámetros:**
  * El diagrama no se dibuja recorriendo la red sobre la marcha, sino a partir de un arreglo de descriptores, uno por línea, con su índice en $\theta$ y sus dos extremos en pantalla. El arreglo se verifica antes de crear ningún lienzo; si falla, la página no monta y muestra el error. En las páginas 1 a 4 la condición es que los índices sean una permutación completa de $0 \dots N-1$.
  * La selección con el ratón sigue la regla de que ante la duda no se selecciona nada. Hay candidata sólo si se cumplen tres condiciones: la arista más cercana cae dentro de la tolerancia (6 px), la segunda está al menos al doble de distancia, y además está a una separación mínima absoluta de la primera (2.5 px). Cerca de un nodo convergen hasta cinco aristas, y señalar la equivocada haría que el alumno creyera mover un parámetro mientras mueve otro. En la 8 y la 10, donde un parámetro tiene varias copias, la segunda distancia es la de la línea más cercana de otro índice.
  * El orden del vector es $\theta_{i \cdot N_{\text{oculta}} + j}$ (entrada $i$, neurona oculta $j$). Con el orden traspuesto, $j \cdot N_{\text{ent}} + i$, sólo coincidirían dos de las ocho aristas de entrada.
  * En `3-EditActivFun.html` el ancla tiene una segunda mitad: el nodo que se señala es la activación que cambia. Los cuatro nodos ocultos son círculos iguales, así que una permutación entre ellos no daría error visible. Por eso los nodos también tienen descriptores verificados, con índice de neurona y centro en pantalla, y el glifo lee el mismo arreglo de activaciones que usa la evaluación, sin copias.
  * En `4-Backprop.html` no hay selección con el ratón, y el enunciado se invierte: la arista que se ilumina es el peso que cambia. El pulso del ajuste lee $\Delta\theta$ en el mismo índice que da el grosor, sin cálculo intermedio. Cada descriptor declara además de qué neurona oculta depende y si entra a ella (dos pesos de entrada y el sesgo) o sale de ella (el peso de salida), y la verificación comprueba las dos declaraciones contra el índice, con un control: una arista de salida declarada de entrada tiene que ser rechazada. Así, qué aristas de una neurona con $\varphi'=0$ se atenúan no depende de un conteo hecho a mano.
  * En la 5 y la 6 el ancla es por posición: celdas, nodos, ventanas y líneas son cuatro arreglos cuyos índices son una permutación de $0 \dots 15$, y lo que se ilumina junto es la misma posición $p$.
  * De la 7 a la 11 un parámetro tiene una copia por momento: el ancla exige que cada índice tenga su número exacto de copias y que cada copia una lo que tiene que unir (ancla con copias).
  * En la 12 no hay copias: la celda se dibuja una vez, con una línea por parámetro en cada etapa, y el desenrollado de abajo es gris y no lleva pesos. En la 13 el ancla es por columna: cada momento tiene su columna, la misma vertical para las dos redes; las flechas $u$ de la recurrente unen cada columna con la siguiente y el camino extra une $h_{t-1}$ con $c_t$. Las copias de $w$ y de $u$ de la recurrente se dibujan desde esas columnas y flechas; la celda va en gris.

* **Verificación del gradiente:** las páginas que retropropagan comparan, antes de montar, su gradiente analítico con diferencias centradas de la pérdida, y si falla no crean ningún lienzo.
  * `4-Backprop.html`: los 17 gradientes de $\mathcal{L}_n$ ($h = 10^{-6}$, tolerancia relativa $10^{-6}$) sobre una muestra fija, en las dos activaciones. Con $\text{ReLU}$ se omite la comparación si alguna preactivación cae a menos de $10^{-4}$ del quiebre, donde la derivada no existe y la diferencia centrada promedia las pendientes laterales.
  * La 6, la 9, la 11, la 13 y la 14: como se dice en su sección, cada una con un control que tiene que rechazar.

  Una animación de retropropagación que no retropropague la derivada de la función objetivo sería peor que su ausencia.

* **Mapeo visual del vector de parámetros:**
  * El grosor de cada conexión se calcula en función de $\vert{}\theta_i\vert{}$ normalizado contra un tope fijo —el valor absoluto máximo del deslizador, 6, o 12 en la página 3— aplicando una transformación de raíz cuadrada para conservar resolución en magnitudes pequeñas cercanas a cero. En `2-EditParam.html` y `3-EditActivFun.html` la opacidad sigue la misma escala; en `1-Perceptron.html` el color es sólido y sólo varía el grosor.
  * Las páginas sin deslizador de parámetros (4, 5, 6, 7, 9 y 11) usan el mismo tope, 6, para que un grosor dado signifique lo mismo que en las páginas 1, 2, 8, 10, 12 y 13, cuyos deslizadores van de −6 a 6. En la 13 el camino extra usa su propio tope, 3. Los valores que lo excedan se dibujan al grosor máximo.
  * Conexiones positivas en azul; negativas en rojo: azul y rojo codifican el signo del peso en las líneas (D51).

* **Frontera de decisión:** La retícula regular de $50 \times 50$ en $[-1, 1]^2$ guarda en cada nodo el logit $z$ de la salida, la preactivación antes de la sigmoide; el mapa se colorea con $\sigma(z)$. La frontera es la curva $z = 0$, trazada con cuadrados marchantes en las páginas 1 a 4: un nodo es de clase 1 si $z \ge 0$, cada celda aporta sus segmentos según los 16 casos de sus esquinas, el cruce sobre una arista se interpola linealmente, $t = z_a / (z_a - z_b)$, y en la silla (casos 5 y 10) decide el promedio de las cuatro esquinas. Cada segmento se dibuja por separado, de modo que una frontera abierta o de varias piezas no se cierra en un polígono; un segmento de largo cero no se dibuja (D44). En binary64, $\sigma(z)$ vale exactamente $0.5$ para $-3.3 \times 10^{-16} < z < 0$; por eso el contador y los colores también deciden con $z \ge 0$ y no con $\hat{y} \ge 0.5$. D36 lo fijó para las páginas 1 a 11, y la 12 y la 13 deciden igual. Con el escalón de la 3 la salida previa no es continua: la clase puede cambiar sin que el logit pase por cero, porque salta de un lado al otro; ahí la curva que trazan los cuadrados marchantes marca dónde salta, interpolada entre dos nodos, y no un cero de $z$.

* **Muestreo pseudoaleatorio:** Generador determinista `splitmix32` con aritmética entera de 32 bits (`Math.imul`) sobre semillas fijas para reproducibilidad entre ejecuciones; ninguna página usa `Math.random`. Cada sección dice sus semillas. En `4-Backprop.html` se usan dos flujos independientes: la semilla base para la inicialización de pesos y una semilla derivada para el sorteo de la muestra de cada iteración, de modo que la secuencia de puntos de una sesión de clase sea repetible.

* **Disposición:** las veinte páginas caben sin desplazamiento en una vista de 1196 × 940 y también en una de 1181 × 940, el ancho que deja una barra de desplazamiento; medido por CC con el arnés en Chrome sin ventana. Para la 12 y la 13 lo midió antes Claude, con el mismo resultado. Con 1150 de ancho la mayoría envuelve el tablero y deja de caber. Que nada se diga dos veces viene de esa restricción: en `4-Backprop.html` las coordenadas de la muestra se leen junto a los nodos de entrada y $\hat{y}$ junto al de salida, de modo que los paneles de texto sólo contienen lo que el diagrama no dice.
