# PROGRESO — BasicRNA

### Correcciones de las páginas 1 a 11 — 2026-11-26
- Qué quedó: frontera por cuadrados marchantes sobre el logit (1 a 4); el paso mostrado se dibuja con el estado de antes del ajuste (4, 6, 9); pérdida estable desde el logit y toda clase con z ≥ 0 (1 a 11); textos y comentarios precisados según las dos revisiones.
- Línea base: 6f151ef. Las once páginas montan con sus verificaciones y sin errores en la consola; coherencia 20/20 combinaciones, con control negativo 0/5 en las 20; pérdida con error relativo 1.6e-16 contra la fórmula de 60 dígitos; historias de la pérdida iguales a las de antes con error relativo ≤ 6.6e-15; 4 llega a cero en 1413 y 2401; 6 en la época 9 (ReLU), 43 y 15 con lineal en la 60; 9 «el primero» 64 y 21 con u = 0.130, «la mayoría» lineal diverge y se detiene con 426 pasos aplicados; su pérdida, 5.3·10⁴⁸, es representable.
- Medido por: Claude, en Chrome sin ventana (puppeteer-core) y Node, en Ubuntu.
- Abierto: el arnés de la frontera original se perdió y se rehízo en `../BasicRNA-trabajo/frontera/` (1405 segmentos en la página 1, no 1341: los vectores al azar salen ahora de splitmix32); el orden de las épocas de la 6 no se contrastó con el arnés.
- Decisiones: D28 a D44

### Cierre del bloque recurrente: la celda LSTM (12) y el camino del gradiente (13) — 2026-11-27
- Qué quedó: la 12 y la 13 en su segunda versión y en el portal, con miniatura; la atención pasa a la 14; las especificaciones de la 12 y la 13 se borran; `Explica.md` y `README.md` siguen las cabeceras nuevas.
- Línea base: las trece montan en Chrome sin ventana sin errores ni desplazamiento a 1196×940 y a 1181×940; los dos controles (un error lanzado en la 12, la 13 a 900×700) fallan. VERIF de la 12: mínimo de la etapa 2, 44; dos tiras, 5.6e-16; control, 256. De la 13: celda 7.9e-8, recurrente 6.4e-10 en 2240, jacobiano 4.9e-8, factor 3.7e-16 (control 0.097).
- Medido por: CC, con `../BasicRNA-trabajo/portal/prueba-navegador.js`, en Chrome sin ventana, en Ubuntu.
- Abierto: la entrada de `index.html` dice «cuatro páginas»; la 4 atenúa v_j con tanh saturada y su cabecera dice «cinco aristas»; rótulos encimados en la 12.
- Decisiones: D45 a D49
