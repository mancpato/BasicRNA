# PROGRESO — BasicRNA

### Correcciones de las páginas 1 a 11 — 2026-11-26
- Qué quedó: frontera por cuadrados marchantes sobre el logit (1 a 4); el paso mostrado se dibuja con el estado de antes del ajuste (4, 6, 9); pérdida estable desde el logit y toda clase con z ≥ 0 (1 a 11); textos y comentarios precisados según las dos revisiones.
- Línea base: 6f151ef. Las once páginas montan con sus verificaciones y sin errores en la consola; coherencia 20/20 combinaciones, con control negativo 0/5 en las 20; pérdida con error relativo 1.6e-16 contra la fórmula de 60 dígitos; historias de la pérdida iguales a las de antes con error relativo ≤ 6.6e-15; 4 llega a cero en 1413 y 2401; 6 en la época 9 (ReLU), 43 y 15 con lineal en la 60; 9 «el primero» 64 y 21 con u = 0.130, «la mayoría» lineal diverge y se detiene con 426 pasos aplicados; su pérdida, 5.3·10⁴⁸, es representable.
- Medido por: Claude, en Chrome sin ventana (puppeteer-core) y Node, en Ubuntu.
- Abierto: el arnés de la frontera original se perdió y se rehízo en `../BasicRNA-trabajo/frontera/` (1405 segmentos en la página 1, no 1341: los vectores al azar salen ahora de splitmix32); el orden de las épocas de la 6 no se contrastó con el arnés.
- Decisiones: D28 a D44
