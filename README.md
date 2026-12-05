# BasicRNA

Veinte páginas HTML para las primeras clases de redes neuronales: una idea por página.

![La portada: una neurona con su recta separadora, la red 2→4→1 con diecisiete deslizadores, la misma red con una activación distinta por neurona, y la animación de un paso de retropropagación](img/portada.png)

*La portada retrata las cuatro primeras páginas.*

Cada página es un solo archivo HTML: se abre con doble clic, sin instalar nada y sin
conexión. No hay bibliotecas, CDN ni compilación; el dibujo es canvas 2D y la aritmética
es la nativa de JavaScript. Las veinte comprueban sus cuentas antes de dibujar: si una
comprobación falla, la página no crea ningún lienzo y dice por qué.

Para recorrerlas, abre `index.html`, el portal con una miniatura por página. El orden
importa: cada una deja una pregunta que contesta la siguiente.

## Las veinte páginas, en orden

1. **`RNA/1-Perceptron.html` — Una neurona: los tres parámetros del perceptrón.** Cada parámetro hace algo que se puede decir en una frase: los dos pesos giran la recta, el sesgo la desplaza.
2. **`RNA/2-EditParam.html` — Explorador de parámetros, red 2→4→1.** Diecisiete parámetros sobre dos clases que ninguna recta separa, y mover un peso cambia el mapa de un modo que nadie puede anticipar.
3. **`RNA/3-EditActivFun.html` — Explorador de activaciones, una función por neurona.** Las cuatro neuronas ocultas pueden llevar funciones distintas: lo que se elige ya no es un número sino una forma.
4. **`RNA/4-Backprop.html` — Retropropagación paso a paso, red 2→4→1.** La primera que entrena: aquí no se mueve ningún parámetro a mano, se ve cómo los mueve el algoritmo, de un punto a la vez.
5. **`CNN/5-Convolucion.html` — Convolución: un filtro 3×3 que recorre la imagen.** El mismo filtro en todas partes y cada celda del mapa mirando una zona; la red ya viene entrenada y lo que el alumno cambia es la entrada, o traspone el filtro para que la misma red busque trazos horizontales.
6. **`CNN/6-BackpropCNN.html` — Retropropagación en una CNN: un filtro 3×3 que aprende.** La quinta usa la red ya entrenada y ésta la entrena: el filtro es uno solo, así que su cambio es la suma de lo que pide cada posición.

La serie recurrente, de la 7 a la 11:

7. **`RNN/7-NeuronaEnElTiempo.html` — Una neurona en el tiempo: recuerda u olvida.** Arriba la red dibujada una vez y abajo el registro de lo que hizo: los círculos de una fila son la misma neurona en momentos distintos.
8. **`RNN/8-Recurrente.html` — Recurrencia: una neurona que lee la tira píxel por píxel.** La red recurrente más chica tiene cinco parámetros, así que vuelven a moverse a mano, y el mismo parámetro se usa en cada momento.
9. **`RNN/9-BackpropTiempo.html` — Retropropagación en el tiempo: la neurona recurrente aprende, o no.** La solución existe y el descenso por gradiente casi nunca la encuentra: poder representar no es poder aprender.
10. **`RNN/10-VariasNeuronas.html` — Varias neuronas recurrentes: la paridad y el residuo entre tres.** La memoria deja de ser un número y pasa a ser un vector: dos o tres neuronas de estado.
11. **`RNN/11-LazoComoMatriz.html` — El lazo como matriz: la señal de gradiente con dos neuronas.** Con dos neuronas el factor de regreso ya no es un número sino una matriz: la red avanza con U, y la señal regresa con U traspuesta y las derivadas de las activaciones.

La memoria con compuertas, la 12 y la 13:

12. **`RNN/12-CeldaLSTM.html` — La celda LSTM: cuatro neuronas en lugar de una.** Donde la 8 tenía una neurona, la celda tiene cuatro: el candidato, que es la neurona de la 8, y tres compuertas, olvido, entrada y salida, que se agregan de una en una, en cuatro etapas.
13. **`RNN/13-CaminoGradiente.html` — El camino del gradiente en la memoria.** La misma tira leída por la recurrente de la 8 y por la celda de la 12: en la recurrente la señal de error se desvanece, y en la celda la compuerta de olvido decide cuánto llega.

La atención, desde la 14:

14. **`ATTN/14-Consultar.html` — Consultar en lugar de guardar.** La tarea de la 12 sin memoria: al final la red vuelve a mirar todos los momentos y mezcla sus valores con pesos que suman 1. Un solo número, la consulta, decide cuánto pesa el momento marcado; con la tira más larga compiten más momentos y hace falta una consulta mayor.
15. **`ATTN/15-ConsultaClave.html` — Consulta, clave y valor en el plano.** La consulta sale de la tira: la última flecha pregunta si antes apareció la misma, la girada o la opuesta. Las flechas son vectores del plano; con la mirada repartida la buscada se cancela con su opuesta, y el giro φ elige la tarea.
16. **`ATTN/16-Posicion.html` — Atención y posición.** La suma no sabe el orden: sin posición la red promedia y barajar no cambia nada. Con un vector de posición por momento, un punto del círculo, la consulta elige el momento girando.
17. **`ATTN/17-Autoatencion.html` — Autoatención.** Pregunta cada momento, con su propia posición girada el mismo ángulo, y la matriz de atención aparece completa. Un paso atrás corre la diagonal: cada momento compara su píxel con el anterior.
18. **`ATTN/18-VariasCabezas.html` — Varias cabezas.** ¿El primero negro y el último blanco? Una cabeza entrega un número que sube con cualquier píxel negro y no baja de 32 errores; con dos, una mira el primero y suma, la otra el último y resta.

El transformer, desde la 19:

19. **`TRANSF/19-Embedding.html` — Del símbolo al vector.** Cada palabra es un renglón de una tabla, un punto del plano; buscarla es multiplicar por un one-hot, y el producto punto de dos renglones es su compatibilidad. Con dos números por palabra las 8 encuentran a su pareja; con uno, a lo más 4.
20. **`TRANSF/20-TresMatrices.html` — Tres matrices desde el mismo vector.** La consulta, la clave y el valor salen del mismo vector con W_Q, W_K y W_V. Con la palabra tal cual el último momento se encuentra a sí mismo; reflejando una componente, W_Q busca lo que se pregunta. Leyendo la posición, es la atención de la 16 y la 17.

Las páginas van en una carpeta por bloque: `RNA/` (1 a 4), `CNN/` (5 y 6), `RNN/` (7 a 13), `ATTN/` (14 a 18) y `TRANSF/` (desde la 19).
Todos los documentos van en `doc/`, salvo este `README.md` y `CLAUDE.md`. `doc/Explica.md` documenta el desarrollo de las páginas: las arquitecturas, los datos y las cifras medidas.
`doc/LazoComoMatriz.md` es apoyo didáctico: la teoría de la página 11, con los vectores y las matrices escritos como arreglos.
`CLAUDE.md` y, en `doc/`, `DECISIONES.md`, `PROGRESO.md`, `TODO.md`, los `PLAN-*.md` y los `ESPEC-*.md` son del proceso de trabajo.

## Autoría y licencia

Miguel Ángel Norzagaray Cosío, UABCS. MIT — ver `LICENSE`.
