# BasicRNA: especificación de la página de la matriz de Fisher

Escrita el 4 de diciembre de 2026 en Claude web. Decisiones aceptadas por
Miguel ese día. Página atómica del bloque de redes densas (las páginas 1 a 4).

- Archivo provisional: `RNA/MatrizFisher.html`. El número queda abierto.
- Teoría: `RNA/doc/MatrizFisher.md`, que escribe Claude web cuando la página
  exista.
- Cifras: ninguna medida todavía. La sección «Por medir» lista lo que mide
  Claude Code (CC) antes de construir. Lo que dice «demostrado» se sigue de
  las fórmulas.

## La idea

En la teoría se habla de los valores propios de la matriz de información de
Fisher y nunca se ve construida. Esta página pone la red junto a su matriz:
cada renglón y cada columna es un parámetro, es decir, una línea del
diagrama. El alumno edita un peso y ve qué entradas cambian y qué pasa con los
valores propios.

Lecciones, en este orden:

1. La matriz es un promedio de matrices de rango 1, una por punto de los datos.
2. En la neurona sola (2→1), F cambia sólo con la seguridad de la neurona y
   sus tres valores propios son positivos: el modelo es regular.
3. Con capa oculta, F tiene un bloque por neurona, y al editar el peso de
   salida de una neurona cambian los renglones de sus líneas de entrada.
4. Con ReLU hay siempre al menos un valor propio cero por neurona oculta. Con
   tanh esa simetría no existe. Los ceros dicen en qué direcciones la red no
   cambia: el modelo es singular.

No entrena. Sin mapa de la frontera.

## Los modelos

Un selector en la barra con cuatro modelos:

| modelo | parámetros | datos | pesos |
|---|---|---|---|
| 2→1 | 3 | los de la página 1 | `THETA_ENTRENADO` de la 1: (3.0041, 2.5568, 0.0366) |
| 2→2→1 ReLU | 9 | los de la página 1 | por medir (ver abajo) |
| 2→4→1 ReLU | 17 | los de la página 2 | `THETA_RELU_HORNEADO` de la 2 |
| 2→4→1 tanh | 17 | los de la página 2 | `THETA_TANH_HORNEADO` de la 2 |

- Los datos y los pesos se copian tal cual de las páginas 1 y 2.
- F se calcula con los puntos de entrenamiento: 160 en las dos páginas.
- Decisión: el 2→2→1 usa ReLU, para que la simetría de escala se vea en una
  matriz de 9 × 9 que cabe con números en las celdas. El contraste con tanh
  se ve en el 2→4→1.
- Los modelos se nombran por su arquitectura, no con los nombres T de
  SuiteRNA, que cambian de un módulo a otro.

## Las fórmulas

La salida es ŷ = σ(z), donde z es la entrada de la neurona de salida.

**La matriz de Fisher del modelo** (no la empírica; no usa las etiquetas):

    F = (1/N) · Σ_x ŷ(1 − ŷ) · g·gᵀ,   g = ∇_θ z

donde N = 160 y x recorre los puntos de entrenamiento.

**El vector g**:

- 2→1: g = (x₁, x₂, 1). No depende de los pesos (demostrado).
- Con capa oculta, para cada neurona j, con preactivación z_j = w₁ⱼx₁ + w₂ⱼx₂ + b_j
  y activación h_j = act(z_j):
  - ∂z/∂w_ij = v_j·act′(z_j)·x_i
  - ∂z/∂b_j = v_j·act′(z_j)
  - ∂z/∂v_j = h_j
  - ∂z/∂b_y = 1
- ReLU: act′(z) = 1 si z > 0 y 0 si no. Decisión: 0 en z = 0 exacto.

**Valores propios.** F es simétrica y no tiene valores propios negativos, así
que sus valores propios y sus valores singulares coinciden (demostrado). La
página dice «valores propios». El método es de CC, con una condición:
F = Q·Λ·Qᵀ con Q ortogonal, verificado al montar.

## Lo demostrado que la página muestra

1. **v_j = 0** anula exactamente los renglones y columnas de w₁ⱼ, w₂ⱼ y b_j:
   al menos 3 valores propios cero.
2. **Una neurona ReLU apagada** en los 160 puntos (z_j ≤ 0 en todos) anula
   además el renglón de v_j: al menos 4 ceros.
3. **La simetría de escala de ReLU.** En cada punto,

       Σ_i w_ij·∂z/∂w_ij + b_j·∂z/∂b_j − v_j·∂z/∂v_j = 0

   Ese vector es una dirección en la que z no cambia en ningún punto, así que
   F tiene al menos un valor propio cero por neurona oculta: 2 en el 2→2→1 y
   4 en el 2→4→1, con cualquier peso. Con tanh la suma no se anula.
4. **Dos neuronas iguales** (los mismos w y b) dan renglones de v idénticos:
   al menos un cero.
5. **En el 2→1**, mover un peso cambia F sólo por el factor ŷ(1 − ŷ). Con los
   pesos grandes F se encoge. Mientras los puntos no estén sobre una recta,
   F es de rango 3.

## El orden de renglones y columnas

Decisión: agrupado por neurona, con una línea divisoria entre grupos.

- 2→1: w x₁→y, w x₂→y, b y.
- 2→2→1 y 2→4→1: para j = 1, 2, …: w x₁→hⱼ, w x₂→hⱼ, b hⱼ, v hⱼ→y; al final
  b y.

Este orden es distinto del orden de θ de la página 2: el ancla lo traduce y
se verifica.

## El dibujo

**El diagrama.** El de la 1 o la 2 según el modelo, con su geometría, sus
colores (azul y rojo por el signo, grosor contra el tope 6) y su ancla de
descriptores. Para el 2→2→1, la misma regla de la 2 con dos ocultas.

**La matriz.** Una celda por par de parámetros, con los nombres de los
renglones a la izquierda y los de las columnas arriba (girados o abreviados si
no caben; CC decide, con la regla de cajas medidas).

- El tono es gris pizarra según |F_ij| en escala logarítmica, contra el mayor
  |F_ij| del modelo en ese estado. Es una cantidad calculada, así que va sin
  azul ni rojo.
- Las entradas negativas llevan rayado, como en la 6.
- Un cero exacto es una celda blanca con borde.
- En el 2→1 y el 2→2→1 cada celda lleva su número. En el 2→4→1, sólo la
  seleccionada; las demás, el tono.

**Los valores propios.** Una barra por valor propio, ordenados de mayor a
menor, en escala logarítmica, con un piso rotulado «cero numérico». El piso es
un umbral relativo al mayor valor propio, que se mide (ver abajo). Arriba, el
rango: «rango r de P», donde P es el número de parámetros.

**Debe caber en 1196 × 940.** Disposición sugerida: el diagrama a la
izquierda; la matriz a la derecha; los valores propios debajo de la matriz.
CC decide la disposición fina.

## La interacción

- **Clic en una línea del diagrama:** la selecciona; el mando la mueve de −6
  a 6 con paso 0.01, como en la 1 y la 2. Se iluminan en violeta su renglón y
  su columna.
- **Clic en una celda:** la selecciona; se iluminan las dos líneas que la
  forman (una sola en la diagonal), y el panel da su valor y su fórmula como
  promedio.
- **Clic en una barra de valor propio:** el diagrama pasa a mostrar su vector
  propio. El grosor de cada línea es |componente| contra el tope 1, en gris
  pizarra, y las componentes negativas van con trazo discontinuo. La red de
  fondo queda tenue. Con ReLU, un vector propio de un cero ilumina las líneas
  de una neurona.
- **ESC:** suelta la selección y vuelve a los pesos en el diagrama.
- **La barra:** el selector de modelo y «Pesos de la página» (vuelve a los
  pesos de la tabla).
- **El panel:** el rango, el número de ceros numéricos, lo seleccionado y una
  línea con los mal clasificados de los 160 de entrenamiento.
- Una regla heredada de la 2: ante la duda no se selecciona nada.

## Entrada, fórmulas y pie

- Entrada de dos frases: la matriz junta, para cada par de parámetros, cuánto
  cambia la salida al mover los dos a la vez; sus valores propios dicen en
  qué direcciones la red no cambia.
- Renglón de fórmulas: F = (1/N)·Σ ŷ(1 − ŷ)·g·gᵀ, g = ∇z.

**El pie:** una o dos frases según el estado (D75), con reglas verificadas al
montar en todos los estados de una rejilla, no sólo en los del guion. Las
reglas, en este orden:

1. Algún v_j = 0: «La neurona j no llega a la salida: sus líneas de entrada
   dejan renglones en cero.»
2. Una neurona ReLU apagada en los 160 puntos: «La neurona j no se enciende en
   ningún punto: sus cuatro renglones son cero.»
3. ReLU: «Con ReLU, escalar lo que entra a una neurona y dividir lo que sale
   no cambia la red: un valor propio cero por neurona.»
4. 2→1: «La neurona sola: F sólo cambia con la seguridad ŷ(1 − ŷ), y sus tres
   valores propios son positivos.»
5. tanh: «Con tanh no hay simetría de escala; aquí F tiene k valores propios
   cero.» (k calculado)

Si una regla resulta falsa en algún estado de la rejilla, se reescribe; no se
recorta la rejilla.

## Lo que se verifica antes de montar

Si algo falla, no se crea ningún lienzo. Cada verificación lleva un control
que tiene que fallar.

1. **El ancla.** Por modelo, los descriptores son una permutación de los
   parámetros, y el renglón k de la matriz lleva el nombre y el índice de la
   línea k. Control: con los renglones corridos un lugar, rechaza.
2. **El gradiente.** g analítico contra diferencias centradas, en los cuatro
   modelos, con los pesos de la tabla y con dos sorteos, en todos los puntos
   donde ninguna preactivación ReLU esté a menos de 1e−4 de cero. Control: sin
   el factor act′, se aparta.
3. **La matriz.** F es simétrica; Q·Λ·Qᵀ reproduce F y QᵀQ es la identidad,
   dentro de una tolerancia que fija CC. Control: con un valor propio
   alterado, no reproduce.
4. **La simetría de escala.** La suma de la sección «Lo demostrado» (punto 3)
   es cero, salvo redondeo, en cada punto y en cada neurona de los modelos
   ReLU. Control: con tanh no lo es.
5. **v_j = 0.** Los renglones de w₁ⱼ, w₂ⱼ y b_j son exactamente 0. Control:
   con v_j = 0.01 no lo son.
6. **Las cifras.** La tabla de «Por medir», recalculada.
7. **El pie.** Cada regla, en todos los estados de una rejilla que fija CC.

## Por medir (CC, en `../BasicRNA-trabajo/medida-fisher/`)

1. **Los pesos del 2→2→1 ReLU** con los datos de la 1. Deben cumplir:
   - 0 errores en entrenamiento y en prueba;
   - todos los |θ| ≤ 6;
   - las dos neuronas encendidas en algún punto y apagadas en otro;
   - las dos neuronas no proporcionales;
   - v₁ y v₂ distintos de cero.

   Se buscan con semilla fija; la semilla y el método quedan escritos.
2. **El umbral del cero numérico.** En los cuatro modelos, y en estados con
   v_j = 0 y con neuronas iguales, el hueco entre los valores propios que son
   cero por demostración y el menor de los demás. El umbral relativo se fija
   dentro del hueco. Decisión que queda escrita.
3. **Por modelo, con sus pesos:** los valores propios, el rango, y el número
   de ceros. Se espera, por demostración:
   - 2→1: rango 3;
   - 2→2→1 ReLU: a lo más 7;
   - 2→4→1 ReLU: a lo más 13.

   Para el 2→4→1 tanh no hay previsión: se mide. Si el 2→4→1 ReLU de la 2 tiene
   alguna neurona apagada en los 160 puntos, se dice.
4. **Control de la medición:** la matriz del 2→1 contra una construcción
   independiente (por ejemplo, con la hessiana de la entropía cruzada por
   diferencias finitas, que en el 2→1 coincide con F).

## Abierto

- El número de la página dentro de la serie.
