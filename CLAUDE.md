# CLAUDE.md — BasicRNA

Tope de este archivo: 60 líneas. La forma de trabajar y la lista cerrada de documentos están
en `~/.claude/CLAUDE.md` y valen aquí, con dos excepciones declaradas: `Explica.md` y la teoría de
`doc/`. Todo documento vive en `doc/`, salvo éste y `README.md`.
Este archivo apunta, no explica: lo que dicen los comentarios del código no se repite.

## Qué es

Páginas sueltas para las primeras clases de redes neuronales. El alumno mueve los parámetros a mano
y ve qué le pasa a la frontera, o ve cómo los mueve el algoritmo, un punto a la vez. El orden importa.

## Pila y cómo se ejecuta

- HTML y JS nativo (binary64), canvas 2D; sin bibliotecas, CDN ni build.
- Doble clic en `index.html`. Sin suite: cada página se verifica sola al montar.

## Archivos
```
RNA/1-Perceptron.html     una neurona, tres parámetros a mano
RNA/2-EditParam.html      red 2→4→1, diecisiete a mano, ReLU o tanh global
RNA/3-EditActivFun.html   2→4→1 con activación elegida por neurona (seis)
RNA/4-Backprop.html       SGD de a un punto sobre la red de la 2; expone η
CNN/5-Convolucion.html    CNN 6×6 ya entrenada: se pinta la entrada, el filtro se traspone
CNN/6-BackpropCNN.html    SGD de a una imagen sobre la CNN de la 5; expone η
RNN/7-NeuronaEnElTiempo.html  una neurona en el tiempo: recuerda u olvida
RNN/8-Recurrente.html     red recurrente escalar, cinco a mano; lineal o tanh
RNN/9-BackpropTiempo.html  BPTT de a una tira sobre la red de la 8; expone η
RNN/10-VariasNeuronas.html  2 o 3 neuronas de estado: paridad y residuo entre tres
RNN/11-LazoComoMatriz.html  el lazo como matriz: la señal de regreso con dos neuronas
RNN/12-CeldaLSTM.html     la celda LSTM: cuatro neuronas, de a una, en cuatro etapas; sin entrenar
RNN/13-CaminoGradiente.html  la señal de error en la memoria: la recurrente de la 8 y la celda de la 12
ATTN/14-Consultar.html    la atención con una consulta: el marcado sin memoria, contra la celda de la 12
index.html, img/          el portal; miniaturas 900×600 (1196×797 de arriba, Lanczos); portada; originales/ intactos
doc/                      Explica, DECISIONES, PROGRESO, TODO, ESPEC-* (se borra al construir), PLAN-*; teoría
```

## Fronteras
- No se configura: momento, lote, épocas e inicialización son de TalleRNA.
- Una página que entrena expone sólo lo que su animación vuelve visible.
- Un HTML autocontenido por página; ninguna importa código de otra. Una carpeta por bloque (D57).
- Descriptores verificados antes de crear lienzos; si fallan, no monta.
- Ancla con copias: no permutación; copias exactas por índice y su geometría.
- Ante la duda no se selecciona (6 px; la de OTRO índice al doble; 2.5 px aparte).
- θ se ordena i·N_oculta + j; el orden traspuesto rompe el ancla.
- Grosor contra el tope del deslizador, con raíz; nunca contra el máximo.
- Azul y rojo son el signo del peso en las líneas (D51).
- Todo sorteo sale de splitmix32 con semilla fija; nunca Math.random.
- La 4, la 6, la 9, la 11, la 13 y la 14 comparan su gradiente con diferencias centradas al montar.
- Se proyecta: 1 a 14 caben en 1196×940 sin desplazamiento, y en 1181 de ancho (con barra).

## Conductas verificadas
- A 1181 px de vista caben las catorce; a 1150 la mayoría envuelve el tablero y salta a 1228–1647 px.
- Chrome sin ventana: con --dump-dom la vista es H − 87 (940 pide 1027), con --screenshot es H; el tiempo virtual no anima: --force-prefers-reduced-motion.

## Dónde estamos (tres líneas; se reescribe entera)

- Repositorio en carpetas: RNA/, CNN/, RNN/, ATTN/ y los documentos en `doc/` (D57 a D59); la 14 en el portal con su miniatura; arneses en `../BasicRNA-trabajo/portal/`, con `rutas.py`; sobre b9c6dff.
- Sigue la 15, desde `doc/ESPEC-14-Atencion.md`, que pasa a `ESPEC-15-ConsultaClave.md`.
- Abierto: la leyenda de la 4 y D36; borrar `doc/ESPEC-14-Consultar.md`, ya en git; qué sueltos de `doc/` se borran; el enlace USUARIO del pie del portal.
