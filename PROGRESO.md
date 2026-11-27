# PROGRESO — BasicRNA

### Cierre del bloque recurrente: la celda LSTM (12) y el camino del gradiente (13) — 2026-11-27
- Qué quedó: la 12 y la 13 en su segunda versión y en el portal, con miniatura; la atención pasa a la 14; las especificaciones de la 12 y la 13 se borran; `Explica.md` y `README.md` siguen las cabeceras nuevas.
- Línea base: las trece montan en Chrome sin ventana sin errores ni desplazamiento a 1196×940 y a 1181×940; los dos controles (un error lanzado en la 12, la 13 a 900×700) fallan. VERIF de la 12: mínimo de la etapa 2, 44; dos tiras, 5.6e-16; control, 256. De la 13: celda 7.9e-8, recurrente 6.4e-10 en 2240, jacobiano 4.9e-8, factor 3.7e-16 (control 0.097).
- Medido por: CC, con `../BasicRNA-trabajo/portal/prueba-navegador.js`, en Chrome sin ventana, en Ubuntu.
- Abierto: la entrada de `index.html` dice «cuatro páginas»; la 4 atenúa v_j con tanh saturada y su cabecera dice «cinco aristas»; rótulos encimados en la 12.
- Decisiones: D45 a D49

### Cierre del primer bloque de BasicRNA: correcciones de las revisiones — 2026-11-27
- Qué quedó: la 4 rotula sus dos pérdidas medias (antes o después del ajuste) y escribe con tres cifras una activación que redondea a 0.00; la 4 atenúa sólo aristas con ajuste cero y la 11 cuenta regresos (D50); textos corregidos en la 1, la 3, la 8, la 9, la 10, la 11, `index.html` y `Explica.md`; leyendas de la 11 sin huecos en σ₁ᵏ y Uᵀ.
- Línea base: las trece montan sin errores ni desplazamiento a 1196×940 y a 1181×940; la 4 con ReLU, después de un paso: contador «después del ajuste» 0.6642, panel «antes del ajuste» 0.6631, a₁ = 0.003 se escribe «a=0.00300», y la versión anterior reprueba los tres criterios; la 12 deja 12 px entre el dibujo y la columna a 1440 de ancho (antes 290).
- Medido por: CC, con `../BasicRNA-trabajo/portal/prueba-navegador.js`, `prueba-atenuar.js` y `prueba-rotulos4.js`, en Chrome sin ventana, en Ubuntu.
- Abierto: la leyenda de la 4 dice «frontera, donde la salida vale 0.5» y la clase se decide con z ≥ 0 (D36); la 9 muestra «media sobre las N» del vector de antes sin decirlo; las miniaturas de la 8 y la 9 son de antes de rehacerlas.
- Decisiones: D50 y D51
