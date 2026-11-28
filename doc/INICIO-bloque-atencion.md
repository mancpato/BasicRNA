# BasicRNA: inicio del bloque de atención (páginas 14 a 18)

Contexto para una sesión nueva en Claude web. Escrito el 27 de noviembre de 2026, al cerrar la sesión en la que se terminó el primer bloque.

## Dónde estamos

- El primer bloque de BasicRNA (páginas 1 a 13) quedó cerrado. Últimos commits de Claude Code (CC), sin push: `619b3e3` (cierre del hito), `286f8dc` (portal con columnas automáticas, mínimo 400 px por tarjeta) y `5dd3d8f` (rótulos de pérdida en la 9 y miniaturas de la 8 y la 9).
- Las trece páginas montan sin errores y caben sin desplazamiento a 1196×940 y a 1181×940, según el arnés del portal de CC en Chrome sin ventana.
- Las páginas 12 (`12-CeldaLSTM.html`) y 13 (`13-CaminoGradiente.html`) las construyó Claude en el chat, en su segunda versión, después de las revisiones de Miguel como estudiante y de OpenAI. CC las integró al portal.
- `README.md`, `Explica.md` e `index.html` describen las trece páginas. Explica dice quién midió cada cifra.
- Criterio acordado con Miguel y con OpenAI: no pulir más lo que está bien; sólo corregir errores verdaderos.
- Pendiente fuera del código: el enlace del pie de `index.html` sigue siendo `https://github.com/USUARIO/BasicRNA`. Miguel dará la dirección.
- Se decidió dejar como está la leyenda de la frontera de la 4 («donde la salida vale 0.5»).

## Convenciones del primer bloque que se conservan

- Un archivo HTML por página, sin dependencias. Canvas 2D y binary64. `splitmix32` con semillas fijas.
- Antes de crear ningún lienzo, la página verifica sus cuentas: el ancla (descriptores de líneas contra parámetros), los datos, el gradiente contra diferencias centradas y lo que afirman sus textos. Cada verificación lleva un control negativo que tiene que fallar.
- La clase se decide con el logit z ≥ 0 (D36). La pérdida se calcula desde el logit, sin recorte (D35).
- Grosor de línea = |peso| contra un tope fijo de 6, con raíz. Azul y rojo codifican el signo del peso en las líneas (D51).
- Vocabulario (D46, D50): «paso» = paso de entrenamiento; «momento» = posición en la tira; «etapa» = etapa de construcción de una página; «regreso» = un regreso de la señal en la 11.
- Las compuertas se escriben con tres decimales, y con cuatro cerca de 0 o de 1. σ(6) = 0.9975, no 1.00.
- Las páginas se ven en clase, junto con `Explica.md` y `README.md`. No tienen que cargar toda la teoría. Cada una lleva un párrafo corto de entrada: qué se ve, qué se mueve y la fórmula en una línea.

## Lo que hereda la 14 de la 12 y la 13

- Tarea «el marcado»: una tira de píxeles (blanco 0, negro 1) y una marca, una segunda entrada que vale 1 en un solo momento y señala el píxel por el que se pregunta.
- Datos: las 896 tiras de 7 (las 128 tiras, con la marca en cada posición) y 40 tiras de 40 con una marca. Las de 40 se sortean con splitmix32 y la semilla 20261013: para cada tira, 40 píxeles (0 si el sorteo da menos de 0.5) y después la marca, ⌊40·sorteo⌋; se descarta una tira repetida.
- El candidato de la 12 sin lazo: g = tanh(2·píxel − 1), que vale +0.76 o −0.76. La salida es ŷ = σ(4·r).
- La celda de la 12 (etapa 4, b_f = 6) falla con la tira de 40 cuando olvida: con b_f = 1 da 0 errores en las 896 y 10 en las 40 de 40, medido por Claude en el chat. Falla por distancia.
- La 13 mostró que en la celda la señal de error en la memoria pasa por el factor f + A·B de cada momento. En la recurrente se desvanece: δ₁/δ₇₀ = 3.53·10⁻⁵⁶ en la tira de 40.

## El bloque de atención: secuencia acordada en principio

Es una síntesis de la propuesta de Claude y la de OpenAI. Una idea por página, y cada página existe por una limitación de la anterior.

| Página | Idea | Lo que ve el alumno |
|---|---|---|
| 14 | Recurrente con atención: consultar en lugar de guardar | El desenrollado conocido. ŷ sale de todos los estados, con pesos softmax, y no sólo del último. Se compara con la celda de la 12. |
| 15 | Atención sin recurrente: consulta, clave y valor | Vectores de 2 dibujados en el plano, como en la 11. Producto punto, softmax y lo consultado. |
| 16 | Autoatención | Cada elemento consulta a todos. La matriz de atención completa. |
| 17 | Atención y posición | Permutar la tira con y sin posición. La recurrente aparece como la otra forma de dar orden. |
| 18 | Varias cabezas | Dos marcas. Se demuestra que una cabeza no basta. |

- Lo que queda para un bloque siguiente, de transformers: la red por posición, las conexiones residuales, la normalización, la máscara causal y la predicción autorregresiva.
- El dibujo propio del bloque es la matriz de atención: una fila por consulta, una columna por elemento, y cada fila suma 1. Al seleccionar una celda se iluminan la consulta, la clave, el producto punto y lo que aporta el valor, igual que al seleccionar una línea en las primeras páginas. En la 14 y la 15 hay una sola consulta, así que la matriz es un renglón.

## Lo que ya se sabe de la 14 (calculado por Claude, sin medir en datos)

- Para cada momento t: valor v_t = tanh(2·píxel_t − 1); puntaje s_t = q·m_t, con m_t la marca y q lo que mueve el alumno; pesos α_t = e^(s_t) / Σ e^(s_j); lo consultado es r = Σ α_t·v_t, y ŷ = σ(4r).
- El momento marcado recibe el peso e^q / (e^q + T − 1), donde T es el largo de la tira. Ese peso no depende de dónde está la marca.
- El píxel marcado gana sobre todos los demás juntos cuando e^q > T − 1, es decir, cuando q > ln(T − 1). Con eso hay cero errores garantizados: q > ln 6 = 1.79 en la tira de 7 y q > ln 39 = 3.66 en la de 40.
- Lecciones: la celda falla por distancia y la atención falla por dilución. La derivada de r respecto de v_t es α_t, directa, sin el producto de factores de la 9 y la 13.
- Hay que decirlo en la página: en esta tarea la recurrente no aporta nada, porque basta con el candidato sin lazo. Eso justifica quitarla en la 15.

## Lo que falta medir o decidir

- Las tareas de la 15, la 16 y la 17. No están medidas, y hay que comprobar que tengan una solución chica y limpia.
- La 18: dos marcas distintas, A y B, y la pregunta «¿el marcado con A es 1 y el marcado con B es 0?». Con una cabeza, lo consultado es α·v_A + β·v_B, con α y β positivos, así que el píxel A y el B siempre empujan la respuesta hacia el mismo lado y la pregunta no se puede contestar. Con dos cabezas, los pesos de salida pueden tener signos distintos. Esta demostración la escribió Claude en el chat y no está medida.
- El entrenamiento queda abierto. El candidato es que la atención aprenda «el primero» o «el marcado» donde la recurrente de la 9 casi nunca lo logra, con la misma tasa y los mismos datos. Se mediría al especificar la 15.
- Las páginas las construye Claude en el chat, como la 12 y la 13, o CC. Se decide en cada página.

## Primer trabajo de la sesión nueva

1. Escribir `PLAN-atencion.md`: por cada página, qué hereda de la anterior, qué limitación resuelve, la tarea, lo que se puede demostrar, lo que hay que medir y las decisiones abiertas.
2. Escribir `ESPEC-14-Atencion.md` con sus cifras medidas antes de construir. El `ESPEC-14-Atencion.md` actual del repositorio era la especificación de atención anterior, cuando ésta iba a ser la página 12. Hay que leerlo y decidir qué se conserva.
