# BasicRNA: plan de mejoras tras las revisiones de Claude y OpenAI

Acordado el 25 y 26 de noviembre de 2026. Criterio general (de Miguel): ser flexible con lo planeado y tomar las libertades necesarias para que las páginas mejoren. El diseño y los prompts se hacen en Claude web; Claude Code (CC) implementa.

## Bloque A. Correcciones de las páginas 1 a 11 (CC)

| Prompt | Qué | Estado |
|---|---|---|
| A1 | Frontera con cuadrados marchantes sobre el logit z, dibujada como línea (páginas 1 a 4) | hecho, commit 944abb5 |
| A2 | Coherencia del paso aplicado (4, 6, 9); textos en pantalla: «trasponer» en la 5, mensaje de red apagada y contador «φ′ ≠ 0» en la 6 | hecho, commit 2a2c321 |
| A3 | Pérdida desde el logit sin recorte (4, 6, 9); toda clasificación con z ≥ 0 (1 a 11) | hecho, commit ed2a7f4 |
| A4 | Comentarios: activaciones y mínimos (3), «inactiva» frente a «muerta» y ln 2 (4, 6), quitar PROVISIONAL (6), correlación cruzada (5), referencia a la página 2 (10), «casi nunca la encuentra» y dh → delta (9). Cierra el hito | prompt entregado |

Decisiones tomadas en este bloque: la semilla 50013 de la 6 es definitiva; la sigmoide no se cambia; la derivada de tanh (1 − h²) no se cambia (medido: ningún cero y error relativo máximo de 3.5×10⁻¹⁰).

## Bloque B. Notas teóricas para doc/ (las redacta Claude en el chat)

**Redes densas (1 a 4)**
- La neurona de la página 1 es sigmoidal (regresión logística), no el perceptrón de Rosenblatt con escalón.
- Escalamiento θ → c·θ: con c > 0 la frontera no cambia y la confianza sí; con c < 0 la frontera es la misma y las clases se intercambian. En la página 1 se puede hacer con c de hasta 2.
- Sin óptimo finito de máxima verosimilitud para datos separables; por qué la pérdida sigue bajando sin errores.
- La partición de prueba no es independiente: en la página 1 el entrenamiento se detuvo mirando las dos particiones.
- ln 2 es la pérdida de quien contesta 0.5 a todo; quedar por encima no significa no saber nada.
- ReLU inactiva en un paso frente a neurona muerta.
- Cada neurona es constante sobre las rectas w·x = k; ReLU da fronteras lineales a trozos, tanh suaves.
- Los mínimos de neuronas de la página 3 son de búsqueda, salvo la fila lineal, que se demuestra.
- Anchura frente a profundidad: se dice en clase, sin página nueva.

**Convolucionales (5 y 6)**
- Correlación cruzada frente a convolución; trasponer frente a girar.
- Equivarianza de la capa frente a invarianza de la red (los dieciséis u_p son distintos).
- Los trazos de la orilla y la pregunta que motiva el relleno (padding).
- Ahorro de parámetros: 592 (capa densa), 160 (conexiones locales independientes), 10 (filtro compartido).
- Inseparabilidad lineal: la demostración con imágenes ideales y la comprobación por programación lineal con las 200 imágenes reales (medido por Claude y por OpenAI: infactible).
- El gradiente de un parámetro compartido es la suma de sus apariciones: el puente hacia la retropropagación en el tiempo.

**Recurrentes (7 a 11)**
- En la 7, pintar un píxel ya leído recalcula el registro; la neurona no cambia su memoria hacia atrás.
- Horner en la 8: h_T = Σ (2x_t − 1)·u^(T−t).
- Dos formas de memoria: acumulación lineal frente a puntos fijos estables de tanh (regiones invariantes).
- Generalización a otra longitud, como ejercicio: la mayoría con tanh falla en 2 de 2048 tiras de 11 y en 22 de 8192 de 13.
- «Poder representar no es poder aprender», con la cifra de la 9 (1 de 20 arranques).
- Punto flotante en 1 − h² cerca de la saturación.
- Búsqueda sin hallazgo frente a demostración de imposibilidad (residuo entre 3 con dos neuronas).
- La correspondencia entre autómata y red recurrente (estado, transición, aceptación).
- ρ(U) < 1 no garantiza contracción en cada paso; ‖U‖₂ = σ₁(U) < 1 sí. La nilpotente con tanh deja de anularse.
- Ejercicio: la amplificación máxima ‖(Uᵀ)ᵏ‖₂, entre la amplificación efectiva y la cota σ₁ᵏ.

**Memoria con compuertas y atención**
- ∏ f_t es sólo el camino directo de la memoria, no el gradiente total; la LSTM mitiga el desvanecimiento, no lo elimina.
- La GRU como complemento (su laboratorio es de TalleRNN).
- «La recurrente recuerda resumiendo; la atención recuerda buscando», con el matiz de que la atención también combina, por suma ponderada.
- Sin información de posición, la atención no distingue dos apariciones del mismo bit.

## Bloque C. Páginas nuevas o ampliadas (diseño y construcción en el chat, integración con CC)

- **C1. Página 10, tercera vista: el autómata** de la tarea (paridad, dos estados; residuo entre 3, tres estados), que se ilumina junto con el punto del estado.
- **Memoria controlada: tres páginas en lugar de una sola página LSTM.** Van después de la 11 y la atención se recorre en numeración.
  - **C2. Una memoria con compuertas, movida a mano:** c_t = f_t·c_(t−1) + i_t·g_t, con deslizadores para f, i y g. Cuatro operaciones: conservar, olvidar, escribir y acumular. Enlace con la 7: allá u es fijo para toda la tira; aquí lo que se conserva cambia en cada momento.
  - **C3. La celda LSTM:** la especificación ESPEC-CeldaLSTM.md (la neurona de la 8 que se desdobla en cuatro pasos, la marca, el desenrollado con la opción B), revisada con lo de OpenAI: separar guardar (c_t) de exponer (h_t), dos gráficas temporales de c_t y h_t, solución escrita a mano y una tarea con señal de escritura y distractores. No entrena. Falta releer la especificación y conciliarla.
  - **C4. El camino del gradiente en la memoria:** el producto de u·φ′ de la recurrente frente al de f_t de la LSTM, con un deslizador para f constante (con 0.99: 90.44 % a 10 pasos, 66.90 % a 40, 36.60 % a 100), precisando que es el camino directo. Continuación de la 11. No entrena.
- Sin página de GRU, ni de profundidad, ni de pooling o más filtros.
- No se hacen: la vista de tiras largas en la 8 ni la curva ‖(Uᵀ)ᵏ‖₂ en la 11; las dos van a doc/ como ejercicios.

## Bloque D. Atención

- Revisar su especificación (seis páginas; la primera, la recurrente con atención y el deslizador entre recurrencia y atención), con la precaución sobre la posición.
- El esquema de OpenAI (recuperar por pesos; consultas, claves y valores; autoatención y posición; multicabeza; residuales y normalización; bloque transformer; máscara causal) queda como referencia, sin fijar todavía el número de páginas.

## Bloque E. Homogenización de toda la serie

- Ya acordado antes de estas revisiones: un presupuesto de ancho común, porque varias páginas (5, 6, 8, 9) se envuelven cuando la barra de desplazamiento ocupa espacio. Se hace al terminar las redes nuevas.
