
## Página 12 RNN

### Versión 1

La idea es tomar las tres fórmulas del tutorial y ver qué valen en la página 14, una por una.

**Paso 1. Las tres operaciones del tutorial**

El tutorial resume la atención en tres operaciones. Estas son las fórmulas con una sola consulta:

- Compatibilidad: e(j) = qᵀ k(j). Es un número por cada elemento j.
- Normalización: α(j) = e^{e(j)} / Σ e^{e(k)}. Es el softmax: los pesos son positivos y suman 1.
- Recuperación: r = Σ α(j) v(j). Es la suma ponderada de los valores.

La página 14 hace exactamente estas tres operaciones. La diferencia es que todo es de dimensión 1: q, k y v son números, no vectores, y el producto punto qᵀk se vuelve una multiplicación de dos números.

**Paso 2. Qué es cada elemento j en la página**

En la página, los elementos se llaman momentos (t) y van del 1 al 7. Cada momento trae dos datos de la entrada:

- la marca (m), que vale 1 si ese es el píxel por el que se pregunta y 0 si no;
- el píxel (p), que vale 1 si es negro y 0 si es blanco.

**Paso 3. Clave y valor de cada momento**

- La clave (k) es la marca: k(t) = m(t).
- El valor (v) se calcula con el píxel: v(t) = tanh(2·p(t) − 1). Da +0.762 si el píxel es negro y −0.762 si es blanco.

Con la tira de tu captura queda así:

| Momento | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| Marca = clave | 0 | **1** | 0 | 0 | 0 | 0 | 0 |
| Píxel | 1 | 1 | 1 | 0 | 0 | 1 | 0 |
| Valor | +0.762 | +0.762 | +0.762 | −0.762 | −0.762 | +0.762 | −0.762 |

**Paso 4. Compatibilidad**

La compatibilidad es e(t) = q·m(t). Como la marca solo vale 0 o 1, pasa esto:

- en el momento marcado, e = q;
- en los otros 6 momentos, e = 0.

**Paso 5. Normalización**

Al aplicar el exponencial, el momento marcado da e^q y cada uno de los otros da e^0 = 1. La suma es e^q + 6. Por lo tanto:

- el peso del marcado es α = e^q / (e^q + 6);
- el peso de cada uno de los otros es α = 1 / (e^q + 6).

Con q = 0 los siete pesos valen 1/7 = 0.143, que es lo que muestra el renglón de la matriz.

**Paso 6. Recuperación**

r = Σ α(t)·v(t) = 0.143 × (+0.762 + 0.762 + 0.762 − 0.762 − 0.762 + 0.762 − 0.762) = 0.143 × 0.762 = 0.109.

**Paso 7. La salida**

ŷ = σ(4r) ya no es atención. Es una neurona de salida con peso 4 que convierte el número r en una probabilidad de que la respuesta sea "negro". En el tutorial, este lugar lo ocupa el decodificador.

**La diferencia de fondo**

Hay una diferencia que creo que es la que más cuesta, aunque esto lo infiero yo.

En el tutorial, la consulta cambia en cada paso porque sale del estado del decodificador: al producir "black" se busca una cosa, al producir "cat" otra.

En la página hay una sola pregunta, y siempre es la misma: "¿el píxel marcado es negro?". Por eso la consulta es un número fijo que la red aprende. Lo que cambia de una tira a otra es dónde está la marca, y eso va en las claves, no en la consulta. La consulta solo decide cuánto atender a lo marcado:

- con q = 0, la red promedia los siete valores;
- con q grande, la red se queda casi solo con el valor marcado.

### Versión 2

# La celda LSTM: cuatro neuronas en lugar de una

## Objetivo didáctico

Comprender progresivamente la arquitectura de una celda LSTM (*Long Short-Term Memory*), identificando la función de cada uno de sus componentes y la razón por la que necesitamos introducir mecanismos de control de la memoria.

La página interactiva presenta cuatro etapas de construcción. No conviene estudiarlas como una colección de fórmulas, sino como una secuencia de problemas y soluciones: comenzamos con una neurona recurrente, identificamos sus limitaciones y agregamos mecanismos que permiten controlar qué información conservar, incorporar y comunicar.

Las capturas de pantalla de las cuatro etapas constituyen el material visual de referencia para el estudiante.

---

## 1. El problema: recordar información en una secuencia

Antes de estudiar la arquitectura, conviene comprender qué tarea queremos resolver.

La página propone dos tareas de clasificación:

- **Recordar el primer píxel:** la respuesta debe depender exclusivamente del primer elemento de una secuencia. Los píxeles posteriores no deben modificarla.
- **Recordar el píxel marcado:** la respuesta debe depender del píxel señalado por una marca. Los demás elementos deben ser ignorados.

La pregunta fundamental es:

**¿Cómo puede una red neuronal procesar una secuencia sin perder la información que necesita recordar?**

Este problema permite introducir la motivación de las redes recurrentes y, posteriormente, de las LSTM.

## 2. Primera etapa: una neurona recurrente

**Referencia visual: primera captura de la página.**

Comenzamos con una neurona recurrente convencional:

\[
h_t=\tanh(3h_{t-1}+2x_t-1).
\]

Donde:

- \(x_t\) representa el píxel que llega en el momento \(t\).
- \(h_{t-1}\) representa la salida del momento anterior.
- \(h_t\) es la nueva salida, que también se transmite al momento siguiente.

Suponiendo que el píxel negro vale 1 y el blanco vale 0, y comenzando con \(h_0=0\), tenemos:

- Si el primer píxel es negro:

\[
h_1=\tanh(1)\approx 0.76.
\]

- Si el primer píxel es blanco:

\[
h_1=\tanh(-1)\approx -0.76.
\]

La neurona consigue codificar el primer píxel mediante el signo de su salida.

El peso recurrente 3 hace que la información anterior tenga una influencia considerable. En el ejemplo, los píxeles posteriores no consiguen cambiar el signo de la salida.

**Interpretación:** la neurona ha encontrado una manera de recordar el primer píxel mientras sigue recibiendo información nueva.

Sin embargo, esta solución depende de unos pesos particulares. No existe todavía un mecanismo explícito para decidir qué información conservar y cuál ignorar.

Esta es la motivación para introducir las compuertas.

## 3. Segunda etapa: la compuerta de olvido

**Referencia visual: segunda captura de la página.**

Ahora introducimos una variable nueva: la memoria interna \(c_t\).

La actualización de la memoria se expresa como:

\[
c_t=f_t c_{t-1}+g_t.
\]

Donde:

- \(c_{t-1}\) es la memoria anterior.
- \(f_t\) es la compuerta de olvido.
- \(g_t\) es el candidato a incorporarse a la memoria.

En esta etapa todavía no tenemos una compuerta de entrada, por lo que el candidato se incorpora sin un mecanismo que regule su contribución.

La compuerta de olvido se calcula mediante:

\[
f_t=\sigma(b_F).
\]

En el ejemplo, con \(b_F=6\):

\[
f_t=\sigma(6)\approx 0.9975.
\]

Esto significa que conserva aproximadamente el 99.75 % de la memoria anterior en cada actualización.

Pero aparece una dificultad importante.

La compuerta de olvido controla cuánto conservamos, pero no controla cuánto incorporamos.

Cada píxel genera un candidato:

\[
g_t=\tanh(2x_t-1).
\]

Por tanto, cada nuevo píxel puede modificar la memoria, incluso cuando no nos interesa.

La página muestra precisamente este problema: al intentar recordar el primer píxel, las secuencias posteriores pueden modificar la memoria hasta provocar errores de clasificación.

**Idea fundamental:** conservar información no es lo mismo que seleccionar la información que queremos incorporar.

La compuerta de olvido, por sí sola, no resuelve ambos problemas.

## 4. Tercera etapa: la compuerta de entrada

**Referencia visual: tercera captura de la página.**

Ahora introducimos la compuerta que faltaba.

La actualización de la memoria queda:

\[
\boxed{c_t=f_t c_{t-1}+i_tg_t}
\]

La nueva variable \(i_t\) es la compuerta de entrada. Su función es regular cuánto del candidato queremos incorporar a la memoria.

La página introduce una segunda entrada: la marca.

La compuerta se define como:

\[
i_t=\sigma(6m_t-6),
\]

donde \(m_t\) vale 1 cuando el píxel está marcado y 0 en los demás momentos.

Por tanto:

\[
i_t=
\begin{cases}
0.5 & \text{si el píxel está marcado},\\
0.0025 & \text{en los demás momentos}.
\end{cases}
\]

Observemos lo que sucede:

- Cuando llega un píxel no marcado, la compuerta casi se cierra.
- Cuando llega el píxel marcado, la compuerta permite incorporar su candidato.

La memoria prácticamente ignora los píxeles que no interesan y conserva la información del que sí interesa.

**Idea fundamental:** la compuerta de entrada permite seleccionar qué información nueva se incorpora a la memoria.

Esta etapa permite comprender mejor la diferencia entre una RNN convencional y una LSTM: ahora tenemos un mecanismo explícito para regular la incorporación de información.

## 5. Cuarta etapa: la compuerta de salida

**Referencia visual: cuarta captura de la página.**

Finalmente, incorporamos la compuerta de salida:

\[
h_t=o_t\tanh(c_t).
\]

Aquí aparecen dos cantidades que debemos distinguir:

- \(c_t\): la memoria interna.
- \(h_t\): la información que la celda comunica al exterior.

La compuerta de salida decide qué proporción de la memoria se muestra.

La página permite modificar mediante un deslizador la compuerta de olvido o la de salida. Esto permite realizar dos experimentos.

### Experimento A. Modificar la compuerta de salida

Disminuimos \(o_t\).

¿Qué sucede?

La memoria \(c_t\) permanece igual, pero la salida \(h_t\) disminuye en magnitud.

La información sigue almacenada, aunque la celda comunica una señal más pequeña.

En la clasificación, las predicciones se acercan a 0.5 y disminuye la confianza.

### Experimento B. Modificar la compuerta de olvido

Disminuimos \(f_t\).

Ahora sí modificamos la conservación de la memoria.

Si no se incorpora información nueva durante varios momentos:

\[
c_t=f^k c_{t-k}.
\]

Cuanto menor sea \(f\), más rápidamente se atenúa la información anterior.

Por eso las secuencias de 40 posiciones empiezan a fallar antes que las de 7.

Esta comparación es especialmente valiosa: permite distinguir experimentalmente entre conservar información y comunicar información.

---

## 6. Cómo interpretar los diagramas de la página

Cada etapa presenta tres representaciones que conviene aprender a leer.

### A. Diagrama superior: una celda en un instante

Representa lo que sucede en un único momento \(t\).

Se observan:

- Las entradas: salida anterior, píxel, marca y sesgo.
- Las neuronas que calculan el candidato y las compuertas.
- La memoria y su actualización.
- La salida de la celda.

Las flechas representan conexiones y sus pesos. El grosor indica la magnitud del peso y el color distingue su signo.

Este diagrama permite estudiar la arquitectura y comprender las operaciones que se realizan en cada instante.

### B. Diagrama central: la celda desplegada en el tiempo

Cada columna representa un momento de la secuencia.

Es importante entender que no son siete redes diferentes: es la misma celda aplicada sucesivamente a siete entradas.

Podemos observar cómo la información se transmite de una posición a la siguiente. El recuadro verde señala el momento que estamos examinando.

Las filas representan los píxeles, la marca y las operaciones de las compuertas, según la etapa de construcción.

Este diagrama permite comprender la naturaleza recurrente de la arquitectura.

### C. Diagrama inferior: la respuesta de la red

Representa la predicción \(\hat y\) que produciría la red si la secuencia terminara en ese momento.

El umbral de clasificación es 0.5:

- Por encima de 0.5: predice «Sí».
- Por debajo de 0.5: predice «No».

Cada línea representa una tira. Podemos observar si la respuesta permanece estable mientras llegan nuevos píxeles.

El panel permite comparar el comportamiento de las diferentes secuencias y detectar si la red consigue conservar la información necesaria para resolver la tarea.

### D. Panel derecho: evaluación y experimentación

El contador indica cuántas tiras están mal clasificadas respecto del conjunto de prueba mostrado.

No debe confundirse este contador con el valor de la memoria: mide el desempeño de la clasificación, no la calidad de una compuerta individual.

Los controles permiten avanzar entre momentos, modificar determinados parámetros y comparar secuencias de diferente longitud.

---

## 7. Una interpretación global: la memoria como una libreta

Después de recorrer las cuatro etapas, podemos resumir el funcionamiento de una LSTM mediante una analogía.

Imaginemos que la celda tiene una libreta en la que guarda información.

Cada vez que llega un nuevo dato, debe tomar tres decisiones:

1. **Olvido:** ¿cuánto de lo que tenía escrito debo conservar?
2. **Entrada:** ¿cuánto de la información nueva debo escribir?
3. **Salida:** ¿cuánto de lo que tengo escrito debo comunicar?

El candidato \(g_t\) propone la información que podría escribirse.

Las tres compuertas controlan las operaciones:

| Componente | Pregunta que responde |
|---|---|
| Candidato \(g_t\) | ¿Qué información nueva propongo? |
| Olvido \(f_t\) | ¿Cuánto de mi memoria anterior conservo? |
| Entrada \(i_t\) | ¿Cuánto de la información nueva incorporo? |
| Salida \(o_t\) | ¿Cuánto de mi memoria comunico? |

Las dos ecuaciones fundamentales son:

**Actualización de la memoria:**

\[
\boxed{c_t=f_tc_{t-1}+i_tg_t}
\]

**Generación de la salida:**

\[
\boxed{h_t=o_t\tanh(c_t)}
\]

Estas dos ecuaciones constituyen el núcleo de la celda LSTM.

---

## 8. Preguntas para comprobar la comprensión

No pediría inicialmente que el estudiante memorice las ecuaciones. Primero comprobaría que entiende el comportamiento de los componentes.

1. Si queremos conservar la memoria anterior, ¿qué debe suceder con la compuerta de olvido?
2. Si llega un píxel que no nos interesa, ¿qué debe hacer la compuerta de entrada?
3. ¿Qué ocurre con \(c_t\) si disminuimos únicamente la compuerta de salida?
4. ¿Por qué la etapa 2 puede fallar al intentar recordar el primer píxel?
5. ¿Qué diferencia fundamental existe entre \(c_t\) y \(h_t\)?
6. ¿Por qué no basta con tener una compuerta de olvido?
7. ¿Qué sucedería si todas las compuertas permanecieran abiertas durante toda la secuencia?

También propondría que el estudiante explique con sus propias palabras qué problema resuelve cada compuerta, sin recurrir a las ecuaciones.

---

## 9. Observaciones didácticas y conceptuales

La secuencia de construcción tiene una virtud importante: cada componente aparece como respuesta a una limitación anterior.

Tres aspectos merecen especial atención:

**Primero: la etapa 2 es pedagógicamente necesaria.**

No conviene saltar directamente de una RNN a una LSTM completa. El alumno debe descubrir que conservar la memoria no basta: también necesita seleccionar qué información incorporar.

**Segundo: la etapa 3 permite comprender la utilidad de las compuertas.**

El alumno puede observar que la red no simplemente acumula datos, sino que aprende a regular su incorporación.

**Tercero: la etapa 4 introduce una distinción conceptual fundamental.**

Tener información almacenada no significa necesariamente comunicarla toda. La memoria interna y la salida son cantidades diferentes y cumplen funciones distintas.

Hay una precisión terminológica que conviene señalar: las cuatro neuronas de esta página constituyen una representación escalar simplificada. En una LSTM real, estas operaciones trabajan con vectores y sus parámetros incluyen matrices. No son cuatro neuronas colocadas en serie, sino cuatro transformaciones que operan en paralelo.

### Recomendación para trabajar con la página

No explicaría primero toda la arquitectura para después presentar el problema. Haría lo contrario:

1. Presentaría la tarea de recordar el primer píxel.
2. Dejaría que el alumno observe el comportamiento de la neurona recurrente.
3. Le preguntaría qué limitaciones encuentra.
4. Introduciría la compuerta de olvido como una primera solución.
5. Mostraría por qué todavía necesitamos controlar la incorporación de información.
6. Introduciría la compuerta de entrada.
7. Finalmente, distinguiría entre memoria y salida mediante la última compuerta.

De esta manera, el alumno no aprende cuatro nombres nuevos —olvido, entrada, candidato y salida— para memorizarlos. Entiende por qué necesitamos cada uno.

**El objetivo no es solamente mostrar una LSTM, sino que el estudiante comprenda el problema computacional que su arquitectura intenta resolver.**