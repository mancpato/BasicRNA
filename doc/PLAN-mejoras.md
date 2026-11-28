# BasicRNA: plan de mejoras tras las revisiones de Claude y OpenAI

Acordado del 25 al 26 de noviembre de 2026, con una segunda opinión de OpenAI sobre las correcciones y la LSTM. Criterio general (de Miguel): ser flexible con lo planeado y tomar las libertades necesarias para que las páginas mejoren. El diseño y los prompts se hacen en Claude web; Claude Code (CC) implementa. BasicRNA lleva `PROGRESO.md` (decisión de Miguel, 26 de noviembre).

## Bloque A. Correcciones de las páginas 1 a 11 (CC). Hito cerrado

| Prompt | Qué | Estado |
|---|---|---|
| A1 | Frontera con cuadrados marchantes sobre el logit z, dibujada como línea (páginas 1 a 4) | hecho, 944abb5 |
| A2 | Coherencia del paso aplicado (4, 6, 9); «trasponer» en la 5; mensaje de red apagada y contador «φ′ ≠ 0» en la 6 | hecho, 2a2c321 |
| A3 | Pérdida desde el logit sin recorte (4, 6, 9); toda clasificación con z ≥ 0 (1 a 11) | hecho, ed2a7f4 |
| A4 | Comentarios (3, 4, 5, 6, 9, 10) y dh → delta en la 9 | hecho, 6f151ef; línea base |
| A5 | Limpieza: arnés de la frontera rehecho con prueba topológica; segmentos de largo cero eliminados; justificación de la sigmoide; «diverge» en la 9; regiones invariantes en la 8; escalón en la 3; `muerta` → `inactiva` en la 4 | hecho, 26ac5c0 |

Decisiones: la semilla 50013 de la 6 es definitiva; la sigmoide no se cambia (su recorte en ±100 sólo se activa en la 9 al diverger la red lineal y sólo afecta al ŷ mostrado); la derivada de tanh (1 − h²) no se cambia en las páginas 1 a 11 (medido: ningún cero y error relativo máximo de 3.5×10⁻¹⁰), y se vuelve a evaluar para la LSTM.

## Bloque B. Notas teóricas para doc/ (las redacta Claude en el chat)

**Redes densas (1 a 4)**
- La neurona de la página 1 es sigmoidal (regresión logística), no el perceptrón de Rosenblatt con escalón.
- Escalamiento θ → c·θ: con c > 0 la frontera no cambia y la confianza sí; con c < 0 la frontera es la misma y las clases se intercambian. En la página 1 se puede hacer con c de hasta 2.
- Sin óptimo finito de máxima verosimilitud para datos separables.
- La partición de prueba no es independiente en toda la serie donde pesos, semillas o soluciones se eligieron mirando las dos particiones.
- ln 2 es la pérdida de quien contesta 0.5 a todo.
- ReLU inactiva en un paso frente a neurona muerta.
- Cada neurona es constante sobre las rectas w·x = k; ReLU da fronteras lineales a trozos, tanh suaves; con escalón el logit es discontinuo y la frontera es un salto de signo.
- Los mínimos de neuronas de la página 3 son de búsqueda, salvo la fila lineal.
- Anchura frente a profundidad: se dice en clase.

**Convolucionales (5 y 6)**
- Correlación cruzada frente a convolución; trasponer frente a girar.
- Equivarianza de la capa frente a invarianza de la red.
- Los trazos de la orilla y la pregunta que motiva el relleno.
- Ahorro de parámetros: 592, 160, 10.
- Inseparabilidad lineal: demostración con imágenes ideales y programación lineal con las 200 reales.
- El gradiente de un parámetro compartido es la suma de sus apariciones: puente a la retropropagación en el tiempo.

**Recurrentes (7 a 11)**
- En la 7, pintar un píxel ya leído recalcula el registro.
- Horner en la 8.
- Dos formas de memoria: acumulación lineal frente a regiones invariantes bajo las dos entradas. En la 8 (w = 2, u = 3, b = −1): [0.9524, 1) y (−1, −0.9524], con puntos fijos inestables en ±0.5301.
- Generalización a otra longitud (la mayoría con tanh: 2 de 2048 en 11, 22 de 8192 en 13).
- «Poder representar no es poder aprender» (1 de 20 arranques).
- Punto flotante en 1 − h²; divergencia del entrenamiento frente a desbordamiento de binary64.
- Búsqueda sin hallazgo frente a demostración de imposibilidad.
- Autómata y red recurrente.
- ρ(U) < 1 frente a ‖U‖₂ < 1; la nilpotente con tanh.
- Ejercicio: ‖(Uᵀ)ᵏ‖₂.

**Memoria con compuertas y atención**
- La LSTM escalar es un sistema de dos estados s_t = (c_t, h_t) con jacobiano temporal 2×2, J_t = [[f_t, A_t], [B_t·f_t, B_t·A_t + C_t]]: continuación de la 11. La derivación completa va aquí.
- ∏ f_t es sólo el camino directo; la LSTM mitiga el desvanecimiento, no lo elimina.
- ŷ = 0.5 no es abstención: con la regla z ≥ 0 la red sigue asignando una clase.
- GRU como complemento (TalleRNN).
- «Resumir frente a buscar», con el matiz de la suma ponderada; la posición en la atención.

## Bloque C. Páginas nuevas o ampliadas

Consenso de Claude y OpenAI: dos páginas para la memoria con compuertas, no tres; la atención empieza en la 14. El entrenamiento de la LSTM queda en TalleRNN.

- **C1. Página 10, tercera vista: el autómata** de la tarea, iluminado junto con el punto del estado.
- **C2. Página 12, la celda LSTM:** la especificación ESPEC-CeldaLSTM.md, con un agregado en el paso 4 (decisión de Miguel, opción a): el deslizador elige entre el sesgo de olvido y el de la compuerta de salida, sin marca de lectura, con un renglón en pantalla que explica por qué los contadores no se mueven. Medido por Claude con las 896 tiras de 7: con b_o de 6 a −6 los errores siguen en 0 y |ŷ − 0.5| baja de 0.316 a 0.0009, porque o nunca vale cero y no cambia el signo del logit. Como los pesos del lazo valen cero, cerrar la salida no altera c_t.
- **C3. Página 13, el camino del gradiente en la memoria:** el gradiente total ∂L/∂c_t en el nodo de memoria, para todos los t, frente al camino directo (∂L/∂c_T)·∏ f, y frente al ∂L/∂h_t de la recurrente de la 8. Dos configuraciones escritas a mano. No entrena. Medido por Claude (BPTT contra diferencias centradas: error relativo de a lo más 6.2×10⁻¹⁰):
  - Configuración 1, la solución de la 12 (pesos del lazo en cero): 0 errores en las 896 tiras; total y directo coinciden exactamente.
  - Configuración 2, con pesos del lazo (u_f, u_i, u_g, u_o) = (2, 2, −2, 2), hallados por búsqueda: 0 errores en las 896 tiras; en el primer momento el total difiere del directo en 7 % en la mediana de las tiras, y en el 10 % de las tiras con más diferencia el total es del orden de una quinta parte del directo (por ejemplo, 0000000 con la marca en 7: total 0.120, directo 0.643). Nunca cambia de signo.
  - En la tira 1010010 con la marca en 1, del último momento al primero el gradiente de la LSTM pasa de −0.680 a −0.670 (configuración 1); el de la recurrente de la 8 (tanh, w = 2, u = 3, b = −1) pasa de −8.3×10⁻² a −3.9×10⁻⁸.
- Sin página de GRU, ni de profundidad, ni de pooling o más filtros. Las tiras largas de la 8 y la curva ‖(Uᵀ)ᵏ‖₂ de la 11 van a doc/.

## Bloque D. Atención (desde la página 14)

- Revisar su especificación, con la precaución sobre la posición.
- El esquema de OpenAI (recuperar por pesos; consultas, claves y valores; autoatención y posición; multicabeza; residuales y normalización; bloque transformer; máscara causal) queda como referencia.

## Bloque E. Homogenización de toda la serie

- Un presupuesto de ancho común (las páginas 5, 6, 8 y 9 se envuelven con la barra de desplazamiento). Al terminar las redes nuevas.
