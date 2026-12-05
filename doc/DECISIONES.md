# Decisiones de BasicRNA

Una línea por decisión, con su identificador. No se poda: lo que entra se queda,
para que una sesión futura no vuelva a discutirlo. Lo que el código ya dice por
sí mismo —colores, etiquetas, tamaños— no entra aquí.

- **D1**, el orden de la serie (2026-10-05). La página de la neurona en el
  tiempo entra como séptima y recorre a las que seguían: la recurrente a mano
  pasa a octava, la retropropagación en el tiempo a novena, y la atención, que
  estaba planeada como novena, a décima, con su especificación renombrada en
  consecuencia. (El número de la atención volvió a correrse en D12.)
- **D2**, los nombres de archivo (2026-10-05). El archivo nuevo se llama
  `7-NeuronaEnElTiempo.html`; los demás conservan su nombre con el número nuevo,
  `8-Recurrente.html` y `9-BackpropTiempo.html`, y los cambios se hacen con
  `git mv` para que git conserve la historia de cada archivo.
- **D3**, la forma de la séptima (2026-10-05). La neurona va fija arriba y el
  registro crece abajo, y no la neurona avanzando por la tira y dejando copias
  detrás; el plegado es vertical, con la entrada arriba como cada columna del
  desenrollado, y no de izquierda a derecha como las páginas 1 a 6; el alumno
  pinta los píxeles y elige la longitud, 7 o 9; y la página lleva neurona de
  salida, que con recuerda pregunta por la mayoría y con olvida por el último
  píxel. Las propuso Claude y Miguel las aprobó al revisar la página construida.
- **D4**, los dos dibujos de la octava (2026-10-05). La octava conserva el
  desenrollado, porque es lo que enseña que todas las copias de un peso son el
  mismo número, y la red dibujada una vez va arriba a la izquierda, en el mismo
  renglón que el deslizador, que es donde vive el gesto de mover a mano.
- **D5**, la selección y los rótulos de la octava (2026-10-05). Un peso se
  selecciona desde cualquiera de los dos dibujos y el resaltado cubre su línea
  de arriba y todas sus copias de abajo; junto a cada línea de arriba va escrito
  el valor de su peso, para leer los cinco sin moverlos; y la página dice
  «momento» donde decía «paso», como la séptima.
- **D6**, lo que se encogió para que cupiera (2026-10-05). El deslizador pasó de
  640 a 380 px de largo y el panel de 266 a 198 px de alto, para hacerle sitio a
  la red dibujada una vez sin salirse de 1196 × 940.
- **D7**, dónde cae la suma en la novena (2026-10-05). La red dibujada una vez
  es el lugar donde cae la suma: en el último tiempo de «Un paso» las copias
  piden, lo que piden sube hacia la única línea de su peso, y ahí cae la suma.
  No lleva δ, ni factores, ni gesto, porque la cadena ocurre abajo. Es el camino
  inverso del de la octava (D4): allá un peso mueve sus copias, aquí las copias
  empujan al peso.
- **D8**, el primer renglón de la novena (2026-10-05). La red dibujada una vez
  va arriba a la izquierda de la caja del dibujo, y los contadores y la curva de
  pérdida a su derecha; desaparece la franja de instrumentos a todo lo ancho y
  la curva se angosta a 396 px.
- **D9**, la escala común del pulso (2026-10-05). Lo que pide cada copia y las
  cinco sumas se miden contra una sola escala, el mayor de los dos en ese paso,
  para que lo pedido y lo recibido se puedan comparar a la vista.
- **D10**, momento y paso (2026-10-05). «Momento» nombra un punto de la tira, y
  «Un paso» sigue nombrando un paso de entrenamiento, que es una tira completa.
- **D11**, sin página que entrene la atención (2026-10-05). No habrá una página
  que entrene la red de atención: con cuatro parámetros a mano la décima se
  sostiene sola. Por eso el contraste del camino del error —en la recurrente la
  señal que llega al primer elemento pasa por una cadena de multiplicaciones, y
  en la atención por un solo peso— se dice en clase y no se muestra en ninguna
  página, y el gozne que la novena anuncia pasa a ser el de la memoria: resumir
  en un número contra buscar entre todo lo anterior.
- **D12**, la serie recurrente se cierra con varias neuronas (2026-10-06). La
  página de varias neuronas recurrentes es la décima, con las dos tareas —la
  paridad y el residuo entre tres— en una sola página y un selector; la atención
  pasa a ser la undécima, con `ESPEC-11-Atencion.md` y `11-Atencion.html`. Con
  ella la memoria deja de ser un número y pasa a ser un vector, que es el mismo
  paso que de la primera página a la segunda.
- **D13**, el dibujo por capas (2026-10-06). Con varias neuronas la red se
  dibuja a la manera de Elman: una columna «de antes» con una copia de cada
  neurona, de la que salen las líneas de regreso. Rompe con el lazo de la
  séptima a la novena a propósito, porque con tres neuronas las n² flechas de
  regreso dibujadas como lazos son una maraña.
- **D14**, el interruptor del panel (2026-10-06). Un interruptor muestra en el
  mismo lugar el desenrollado o el estado como un punto, un cuadrado con dos
  neuronas y un cubo con tres. En el desenrollado no se dibujan los sesgos de
  estado; en el estado, los nombres de los sitios sólo aparecen con la solución
  cargada.
- **D15**, qué solución carga cada tarea (2026-10-06). La del residuo entre tres
  es la red hallada por búsqueda y redondeada a múltiplos de 0.5, porque cabe en
  el tope 6 de la serie mientras que la versión tanh exacta de la máquina de
  umbral pide un peso de 7; en clase se explica con esa máquina de umbral, que
  la red realiza. La de la paridad sí es la escrita.
- **D16**, la copia va de capa a capa (2026-10-06). En la décima, la copia de un
  momento al siguiente une las dos columnas enteras: un marco punteado rodea la
  columna de estado, otro la columna «de antes», y una sola flecha los une.
  Antes salía de h1 sola y parecía que sólo h1 se copiaba. Al pie del dibujo, un
  rótulo dice que con una sola neurona la casilla «de antes» y su línea son el
  lazo de la octava, con lo que las dos gramáticas de dibujo de la serie
  recurrente quedan unidas en pantalla y no sólo en clase.
- **D17**, el lazo como matriz es la undécima (2026-10-09). La página del lazo
  como matriz es la 11, `11-LazoComoMatriz.html`, y va después de la de varias
  neuronas. Es la primera página que nace de una especificación escrita antes de
  construirla, porque Miguel quiso estudiar la teoría primero; Claude la
  construyó en el chat y Miguel la aprobó.
- **D18**, la atención se queda sin número (2026-10-09). La atención ya no es la
  undécima: antes puede venir otra página de recurrencia. `ESPEC-11-Atencion.md`
  conserva su nombre y su contenido, y el número se le fija cuando le toque.
  Deja sin efecto la parte de D12 que la hacía la undécima.
- **D19**, la serie recurrente son cinco páginas (2026-10-09). De la 7 a la 11:
  la neurona en el tiempo, la recurrente a mano, la retropropagación en el
  tiempo, varias neuronas de estado y el lazo como matriz. Con eso queda cerrada;
  D12 la cerraba en cuatro.
- **D20**, la teoría de la undécima vive en `Explica.md` (2026-10-09). La
  especificación previa, `BasicRNNspec.md`, pasa a una sección de la 11 en
  `Explica.md`, con la notación matricial tal como estaba —vectores y matrices
  escritos como arreglos—, y con tres correcciones que la página ya traía: k
  llega a 39 y no a 40, el empuje va de 0 a 2 y empieza en 0.2, y donde la
  especificación decía «verificar al construir» van las cifras medidas. El
  original se mueve a `../BasicRNA-trabajo/` y no entra al repositorio.
- **D21**, el `README.md` es para colegas (2026-10-09). Dice la idea del
  proyecto, cómo abrir las páginas y qué enseña cada una, y nada del proceso de
  trabajo: ni decisiones, ni pendientes, ni cifras, ni planes. `CLAUDE.md`,
  `DECISIONES.md`, `TODO.md` y los `ESPEC-*.md` quedan nombrados en una línea
  como lo que son, documentos del proceso.
- **D22**, `doc/` guarda el apoyo didáctico (2026-10-09). La carpeta `doc/` es
  para los documentos con que Miguel estudia: teoría explícita, notas y PDF.
  Es, junto con `Explica.md`, una excepción declarada a la lista cerrada de
  documentos del `~/.claude/CLAUDE.md`, y así queda dicho en el `CLAUDE.md` del
  proyecto. Lo de desarrollo —`README.md`, `CLAUDE.md`, `DECISIONES.md`,
  `TODO.md`, `Explica.md` y los `ESPEC-*.md`— se queda en la raíz.
- **D23**, la teoría de la undécima vive en `doc/LazoComoMatriz.md` (2026-10-09).
  Reemplaza la parte de D20 que la mandaba a `Explica.md`: ahí queda una línea
  que apunta a `doc/`. El documento es la especificación previa sin su sección
  «Lo que muestra la página», que es desarrollo y vive en la cabecera de la
  página, y con las correcciones que ya traía la sección de `Explica.md`.
- **D24**, la atención es la 12 (2026-10-09). `ESPEC-12-Atencion.md` y, cuando
  exista, `12-Atencion.html`. Reemplaza a D18, que la dejaba sin número. Será
  una red recurrente pequeña a la que se agrega un mecanismo de atención
  básico, y va después del lazo como matriz.
- **D25**, el tope del `README.md` son 40 líneas (2026-10-09). No es una
  decisión nueva: venía de antes y vivía en los pendientes de mantenimiento de
  `TODO.md`, que se borraron al reescribirlo, así que quedó sin registro en el
  disco. El `~/.claude/CLAUDE.md` no fija tope al README; éste es el del
  proyecto.
- **D26**, el `README.md` no lleva tope de líneas (2026-10-09). Basta con que sea breve. Reemplaza a D25.
- **D27**, `Explica.md` documenta el desarrollo de las páginas (2026-10-09). Las arquitecturas, los datos y las cifras medidas, no la teoría; la teoría va en `doc/`.
- **D28**, la frontera de las páginas 1 a 4 se traza con cuadrados marchantes sobre el logit z de la salida, nivel z = 0 (2026-11-26). Sustituye al orden angular alrededor del centroide con polígono cerrado, que unía puntos lejanos cuando la frontera estaba abierta o tenía varias piezas.
- **D29**, un nodo de la retícula es de clase 1 si z ≥ 0 (2026-11-26). Es la regla de `malClasificados` (ŷ ≥ 0.5) salvo por redondeo: en binary64 la sigmoide vale 0.5 exacto para −3.3e-16 < z < 0, y ahí las dos reglas difieren. Se aceptó así para no tocar el contador; unificarlas en el signo del logit queda en `TODO.md`.
- **D30**, en la silla de los cuadrados marchantes (casos 5 y 10) decide el promedio de las cuatro esquinas (2026-11-26). Si es ≥ 0, el centro cuenta como de clase 1 y se unen las esquinas de clase 1; si no, las de clase 0.
- **D31**, la frontera se dibuja como línea en las cuatro páginas (2026-11-26), con el trazo de la 2. La 1 y la 3 dibujaban puntos sueltos.
- **D32**, mientras se muestra un paso, lo que describe el paso usa el estado de antes del ajuste (2026-11-26). En la 4, la 6 y la 9, el diagrama de la red, el desenrollado, el panel de tiras de la 9 y la fila «media sobre las N» leen la copia guardada al empezar el paso; contadores, cifra de pérdida media, curva y mapa de la 4 leen el estado de después. Con el paso apagado, todo lee el estado actual.
- **D33**, en la 9 la red dibujada una vez muestra los valores nuevos al aplicarse el paso (2026-11-26), porque es donde cae la suma. Es la excepción a D32.
- **D34**, en la página 5 se dice trasponer, no girar (2026-11-26). El código traspone el filtro; un giro de 90 grados es otra operación.
- **D35**, la pérdida se calcula desde el logit con la forma estable, sin recorte (2026-11-26): max(z, 0) − y·z + log1p(e^−|z|) en la 4, la 6 y la 9. La recortada a [10⁻¹², 1 − 10⁻¹²] no era la función cuya derivada se usa, y en la 9 la red que diverge mostraba 13.82 en vez de 5.3·10⁴⁸.
- **D36**, toda clasificación se decide con z ≥ 0, donde z es el logit de la salida; ŷ sólo se muestra (2026-11-26). Vale para contadores, «Sí/No», colores de clase, anillos y marcos de las páginas 1 a 11. Reemplaza a D29.
- **D37**, la sigmoide no se cambia (2026-11-26). En JavaScript exp desbordado da Infinity y 1/(1+Infinity) da 0, así que el recorte en ±100 no hace falta. Sí se activa en la 9 cuando la red lineal diverge, y sólo afecta al ŷ que se muestra: la clase y la pérdida se calculan desde z (D42).
- **D38**, «neurona muerta» se reserva para la que queda inactiva con todos los datos y ya no se recupera; en un solo paso se dice «inactiva» (2026-11-26).
- **D39**, la semilla 50013 de la 6 es definitiva (2026-11-26). Sigue sin contrastarse el orden de sus épocas con el arnés.
- **D40**, en la 9 la variable dh se llama delta (2026-11-26): es δ_t, la derivada respecto de la preactivación z_t, no respecto del estado h_t.
- **D41**, BasicRNA lleva `PROGRESO.md` (2026-11-26).
- **D42**, el recorte de la sigmoide en ±100 se conserva (2026-11-26). Se activa en la 9 al diverger la red lineal y sólo afecta al ŷ mostrado; la clase y la pérdida salen de z. Precisa la justificación de D37.
- **D43**, en la 12, paso 4, el deslizador elige entre el sesgo de olvido y el de la compuerta de salida, sin marca de lectura (2026-11-26). Es para `ESPEC-CeldaLSTM.md`, que todavía no se toca.
- **D44**, un segmento de largo cero no se dibuja; el cruce en un nodo con z = 0 usa las coordenadas exactas del nodo (2026-11-26). En `frontera()` de las páginas 1 a 4, t = 0 o t = 1 da el nodo mismo, y un segmento cuyos dos extremos son iguales no se agrega. Antes, un nodo con z = 0 producía segmentos de un punto, que se pintaban como un punto por el remate redondo.
- **D45**, `README.md` y `Explica.md` describen las trece páginas que están en el disco, estén o no enlazadas desde `index.html` (2026-11-27).
- **D46**, «paso» queda para el paso de entrenamiento (2026-11-27). La 12 avanza por cuatro «etapas» con botón propio, y el tiempo avanza por «momentos» («Siguiente momento», «momento n de 7»).
- **D47**, en la 12 la salida de arriba responde en el momento en turno, como si la tira terminara ahí, igual que el panel; la de abajo responde al final de la tira (2026-11-27).
- **D48**, la atención es la página 14 (2026-11-27): `ESPEC-14-Atencion.md` y, cuando exista, `14-Atencion.html`. Reemplaza a D24; la memoria con compuertas ocupa la 12 y la 13.
- **D49**, `ESPEC-CeldaLSTM.md` y `ESPEC-13-CaminoGradiente.md` se borran al quedar construidas sus páginas, como dice la regla del proyecto; git las conserva y las sustituyen las cabeceras de la 12 y la 13 (2026-11-27).
- **D50**, en la 11 el botón «Un paso atrás» pasa a «Regresar un momento» y el contador «Paso n de 39» a «regreso n de 39»; todo «paso» en pantalla que cuente el regreso de la señal pasa a «regreso» (2026-11-27). Aplica D46.
- **D51**, azul y rojo codifican el signo del peso en las líneas (2026-11-27). La frase de la especificación dice «en las líneas» y ya no dice que esos colores no se usen para nada más.
- **D52**, la 14 abre con q = 0 (2026-11-27): abre con el promedio, la tira cargada sale mal y el alumno sube q.
- **D53**, el deslizador de q de la 14 va de −6 a 6, paso 0.01, con marcas en 0, ln 6 y ln 39 (2026-11-27). Con q negativo el marcado pesa menos que cualquier otro momento.
- **D54**, la 14 no dibuja la celda de la 12 (2026-11-27): sus errores van en el panel y la página los calcula y verifica al montar.
- **D55**, la tira de 40 que dibuja la 14 es la 28 de la muestra de la semilla 20261013, la de más contrarios (27), con la que se ve el umbral de la muestra, q > ln 15 = 2.71 (2026-11-27). La de la 13 acierta con cualquier q > 0.
- **D56**, la 14 es `14-Consultar.html`, «Consultar en lugar de guardar», desde `ESPEC-14-Consultar.md`; la especificación de las cuatro flechas pasa a la 15 (2026-11-27). Reemplaza a D48 en el número y el archivo.
- **D57**, las páginas van en una carpeta por bloque, con su número y su nombre intactos: `RNA/` (1 a 4), `CNN/` (5 y 6), `RNN/` (7 a 13) y `ATTN/` (desde la 14); `TRANSF/` se crea con su primera página (2026-11-27).
- **D58**, todo documento va en `doc/`, salvo `CLAUDE.md`, que Claude Code carga desde la raíz, y `README.md`, que GitHub muestra desde la raíz; `LICENSE`, `index.html` e `img/` se quedan en la raíz. Los archivos sueltos (`De1aRNN.md`, `del_perceptron_a_la_red_recurrente.png` y `.svg`, `muestra_conjunto_de_imagenes_cnn.html`) van a `doc/` hasta que Miguel decida cuáles se borran (2026-11-27).
- **D59**, los documentos que no estaban en git entran a git en `doc/`: `ESPEC-14-Consultar.md`, `PLAN-atencion.md` e `INICIO-bloque-atencion.md` (2026-11-27).
- **D60**, en la 15 los vectores de las flechas, y la consulta cuando φ es múltiplo de 90°, se construyen con 0 y ±1 exactos, no con Math.cos y Math.sin (2026-12-03): con β = 0 muchas tiras dan el mismo r, y el redondeo de cos 90° separaría empates que en la red no existen (con Math.cos, en «La misma», el mejor umbral da 36 y 589 en lugar de 44 y 628).
- **D61**, la 15 guarda dos tiras cargadas aparte (2026-12-03): la de 4 abre en → ← ↑ → y la de 6 en la primera de la muestra; cada una conserva sus clics y un clic en la galería reemplaza la de 6.
- **D62**, «Reiniciar» de la 15 devuelve φ = 0°, β = 0, a = 6, c = −3 y las dos tiras de apertura, y deja la tarea, como en la 8 (2026-12-03).
- **D63**, el deslizador de β de la 15 lleva marcas en 0.896 = ½ ln 6 y 1.386 = ln 4 y una nota debajo, como el de q en la 14 (2026-12-03); las marcas no llevan número porque quedan a 11 px.
- **D64**, la teoría de la 15 va en `ATTN/doc/ConsultaClave.md`, que escribe Claude web y coloca Miguel; la página no lleva el párrafo «Lo que se simplifica» (2026-12-03).
- **D65**, la entrada de la 15 son dos frases y el renglón de fórmulas (2026-12-03): proyectada, el texto competía con el dibujo; la teoría está en `ATTN/doc/ConsultaClave.md`.
- **D66**, el pie de la 15 son una o dos frases que no repiten cifras del dibujo ni anuncian el límite del orden (2026-12-03): con β = 0, el promedio (y «se cancelan» si hay tantas buscadas como opuestas); con φ fuera de los múltiplos de 90°, que no busca ninguna flecha; si no, cuánto peso se lleva lo buscado o que no está.
- **D67**, la 15 no dibuja la galería de las 40 tiras de prueba (2026-12-03): el contador de las 40 se queda y la muestra se sigue verificando; la tira de 6 abre en la primera de la muestra y se edita con clics. Reemplaza lo de la galería en D61.
- **D68**, en la 16 las líneas de atención son rayos del centro del círculo a cada una de las 7 posiciones, con grosor α_t, y la consulta va encima (2026-12-03): la consulta es una flecha del círculo, no un momento de la tira.
- **D69**, en el pie de la 16, ψ cuenta como «en la posición k» a menos de medio grado de ella (2026-12-03): cada posición tiene justo un grado entero del deslizador que la alcanza, y también el ψ exacto de «Mostrar una solución».
- **D70**, en la 16 «Mostrar una solución» enciende la posición (sin ella no hay solución), y «Reiniciar» la apaga, devuelve ψ = 0°, β = 4, la tira 1000100 y el sorteo de «Barajar» a su semilla, y deja la tarea, como en la 15 (2026-12-03).
- **D71**, el deslizador de ψ de la 16 va de 0° a 359°, paso 1°, y ψ se guarda siempre en [0°, 360°): el arrastre de q, los botones y cualquier otro camino lo normalizan (2026-12-04). Así las marcas quedan de la 1 a la 7 y «El último» cae en 308.57°.
- **D72**, el pie de la 17 dice las frases de la especificación para φ = 0 y φ = −ω sólo cuando el peso mirado pasa de 1/2; si no, «…, pero con menos de la mitad del peso: los demás también cuentan» (2026-12-04). Con β = 0, «ninguna consulta elige»; con φ a medio grado de otro número de pasos, «mira al que está d lugares adelante (atrás), contando en círculo»; si no, «entre d y d + 1». Se verifica al montar.
- **D73**, en la 17 el círculo de posiciones va en la columna derecha, en su propio lienzo, con los rayos de la fila mostrada; bajo las marcas de φ dice «atrás», «0°» y «adelante», y la nota da los nombres completos, que no caben bajo las marcas (2026-12-04).
- **D74**, todo lo que se agregue al repositorio va a git, documentos de teoría incluidos; la limpieza se hace al final del proyecto (2026-12-04). Los cuatro de `ATTN/doc/` (de la 14 a la 17) entran así.
- **D75**, el pie de la 18 dice las frases de la especificación sólo cuando son ciertas (2026-12-04): con una cabeza, «sube» con u₁ > 0, «baja … no puede pedir que el primero sea negro» con u₁ < 0 y «la salida no mira la cabeza» con u₁ = 0; con β = 0, «ninguna cabeza elige»; «el mismo ángulo» es ψ₁ = ψ₂ exactos; con 0 errores la frase nombra la cabeza que suma y la que resta, y a qué momento mira cada una (a medio grado, como D69). Se verifica al montar.
- **D76**, en la 18 el círculo no lleva rayos ni arcos de ψ (los α están en la matriz y los ángulos en los deslizadores), y con una cabeza la consulta 2 no se dibuja; la confianza mínima de la solución la escribe el panel cuando el estado es la solución (2026-12-04).
- **D77**, la suma del vector de la palabra con la posición pasa de la 19 a la 20; se aparta del plan original del bloque de transformers (2026-12-04).
- **D78**, las 8 palabras de la 19 (vaca, oso, gato, pato, melón, coco, uva, fresa, en cuatro parejas) son el vocabulario de todo el bloque de transformers (2026-12-04).
- **D79**, el vector de cada momento del bloque de transformers tiene dimensión fija, partido en planos de R² con nombre; la 19 es el plano «símbolo» y la dimensión total se fija en la 20 (2026-12-04).
- **D80**, la normalización del bloque de transformers es Pre-LN con RMSNorm, sin restar la media, porque restarla mezclaría los planos (2026-12-04).
- **D81**, el pie de la 19 con k = 1 dice «sólo 1 de las 8 encuentra» y con k = 0 «ninguna de las 8 encuentra», por concordancia; con k de 2 a 7 es la frase de la especificación (2026-12-04).
- **D82**, la 19 abre en el modo de dos números con la tabla inicial; la especificación no fijaba con qué modo abre (2026-12-04).
- **D83**, el vector de cada momento del bloque de transformers tiene 8 componentes en cuatro planos: símbolo, posición, lo consultado y la respuesta (2026-12-04). Fija la dimensión que D79 dejó para la 20.
- **D84**, en la 20 W_Q se elige con un selector de tres bloques (la palabra misma, otro tamaño, otro tipo) y no con un deslizador de ángulo: un giro no realiza «mismo tipo, otro tamaño» en los cuatro cuadrantes (2026-12-04).
- **D85**, el pie de la 20 con «la palabra misma» dice la frase de la especificación sólo cuando la salida dice «Sí» en todas las tiras «No»; si no, «busca su misma palabra, y con estos β, a y c la salida se equivoca en n tiras» (2026-12-04). La especificación pide reescribir la regla que resulte falsa.
- **D86**, en la 20 las tiras son de 5 palabras (las 32 768) y la posición usa ω = 72° (2026-12-04).
