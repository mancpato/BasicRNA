# Del símbolo al vector: la tabla del embedding

Teoría de la página 19 (`TRANSF/19-Embedding.html`). Escrita por Claude web el
4 de diciembre de 2026. Las cifras las midió Claude en Python (binary64) y la
página las vuelve a calcular al abrirse.

## 1. Por qué un vector

Hasta la página 18, cada momento de la tira llevaba un número: el valor del
píxel, +0.762 si es negro y −0.762 si es blanco. Con dos símbolos un número
basta. Un transformer trabaja con palabras, que son muchas, y necesita que la
atención pueda decir qué palabras «van» con cuáles. Para eso cada palabra se
convierte en un vector.

La conversión es una tabla. Cada palabra del vocabulario tiene un número de
orden, y la tabla E tiene un renglón por palabra. Esa tabla es el
**embedding**.

## 2. La tabla de la página

Ocho palabras con dos rasgos (animal o fruta, grande o chica), en cuatro
parejas: vaca y oso, gato y pato, melón y coco, uva y fresa. La tabla E es de
8 × 2:

```
          componente 1   componente 2
vaca    [     0.80           0.90     ]
oso     [     0.95           0.70     ]
gato    [     0.90          −0.75     ]
pato    [     0.70          −0.90     ]
melón   [    −0.85           0.85     ]
coco    [    −0.70           0.95     ]
uva     [    −0.90          −0.80     ]
fresa   [    −0.75          −0.70     ]
```

Cada renglón es un punto del plano. La tabla está colocada a mano, como
quedaría una aprendida: la página no entrena. En un modelo real la tabla se
ajusta durante el entrenamiento, igual que los pesos de las páginas 4, 6 y 9.

## 3. Buscar en la tabla es multiplicar

El **one-hot** de la palabra i es el renglón o_i de 8 componentes, todas 0 salvo
la i-ésima, que vale 1. Para vaca, la primera:

```
o_vaca = [ 1  0  0  0  0  0  0  0 ]
```

Multiplicarlo por E da el renglón de vaca:

```
o_vaca · E = 1·[0.80 0.90] + 0·[0.95 0.70] + … + 0·[−0.75 −0.70] = [ 0.80  0.90 ]
```

En general e_i = o_i · E. Es decir, el embedding es una capa lineal sin sesgo
cuya entrada es el one-hot. Las computadoras no hacen la multiplicación:
leen el renglón directamente. Pero escrita así se ve que la tabla es una
matriz de pesos como cualquier otra, y que al entrenar sólo cambia el renglón
de la palabra que apareció, porque las demás entradas del one-hot son cero.

## 4. El producto punto: la compatibilidad

El producto punto de dos renglones,

```
e_i · e_j = a·c + b·d,   con e_i = [a b] y e_j = [c d],
```

es la misma cantidad que en las páginas 14 a 18 se calculaba entre la consulta
y la clave para decidir a dónde mirar. Aquí se llama **compatibilidad**.

Algunos valores de la tabla:

```
vaca · oso  = 0.80·0.95 + 0.90·0.70   =  1.39    (misma pareja)
vaca · gato = 0.80·0.90 + 0.90·(−0.75) =  0.045  (comparten un rasgo)
vaca · uva  = 0.80·(−0.90) + 0.90·(−0.80) = −1.44  (no comparten ninguno)
```

La matriz de la página junta las 64 compatibilidades. Con la tabla inicial,
cada palabra es más compatible con su pareja que con cualquier palabra de otra
pareja. El menor margen es el de gato: 1.305 con pato contra 0.330 con oso,
una diferencia de 0.975.

### Compatibilidad no es parecido

El producto punto depende del largo de los vectores, no sólo de su dirección.
Por eso una palabra puede ser más compatible con otra que consigo misma:

```
fresa · fresa = 0.75² + 0.70²          = 1.0525
fresa · uva   = 0.75·0.90 + 0.70·0.80  = 1.235
```

La diagonal de la matriz no siempre es lo mayor de su renglón. Si se quiere
medir el parecido, se usa el coseno, que divide entre los dos largos:

```
cos(i, j) = e_i · e_j / ( |e_i| · |e_j| )
```

Con el coseno, fresa consigo misma da 1, el máximo posible, y fresa con uva da
0.9997.

La atención usa el producto punto y no el coseno, y hay una razón que el
alumno ya vio: el largo de la consulta es la concentración. En las páginas 16
a 18 la consulta era q = β·e(ψ), de largo β. Una consulta más larga reparte los
pesos del softmax de manera más concentrada. Con el coseno ese control se
perdería.

## 5. Un número por palabra no basta

Con dos rasgos, un número por palabra no alcanza. Si cada palabra es un número
x, la compatibilidad es x_i·x_j. Que una palabra «encuentre a su pareja»
quiere decir que su compatibilidad con la pareja es mayor que con cualquier
palabra de otra pareja. La afirmación es que, con un número, a lo más 4 de las
8 palabras encuentran a su pareja, sea cual sea la tabla.

- Si dos palabras de parejas distintas, a₁ y b₁, son positivas y sus parejas a₂
  y b₂ también, a₁ necesita x(a₂) > x(b₂), y b₁ necesita x(b₂) > x(a₂). Las dos
  cosas no pueden pasar a la vez.
- Si una pareja queda partida, con a₁ > 0 > a₂, a₁ necesita que todas las
  demás sean menores que x(a₂), y por tanto negativas. Entonces a₂ necesita que
  x(a₁) sea menor que todas ellas, lo cual es imposible porque x(a₁) > 0.
- Una palabra con x = 0 tiene compatibilidad 0 con todas y no encuentra a
  nadie.

Por eso cada signo aloja a lo más una pareja completa: 4 palabras de 8. Una
búsqueda con 200 000 tablas de un número al azar no pasó de 4.

Con un número, la compatibilidad sólo dice si dos palabras caen del mismo lado
del cero: cabe un rasgo. Con dos números caben dos rasgos, uno por eje, y las
8 encuentran a su pareja.

## 6. Lo que se simplificó

- **La dimensión.** Aquí cada palabra tiene 2 componentes. En los modelos
  reales tiene cientos o miles, y caben muchos rasgos a la vez.
- **El vocabulario.** Aquí hay 8 palabras. En los modelos reales hay decenas de
  miles de piezas de palabra.
- **Los ejes.** En la tabla de la página cada rasgo está sobre un eje. En una
  tabla aprendida no hay razón para que los rasgos se alineen con los ejes: se
  ven como direcciones, en general oblicuas, y los ejes no traen nombre. Por
  eso la página rotula «componente 1» y «componente 2».
- **El aprendizaje.** La tabla está puesta a mano.

## 7. Lo que sigue

En el resto del bloque, este plano es el plano «símbolo» del vector de cada
momento. En la página 20 se le junta el plano de la posición de la 16, y del
vector resultante salen la consulta, la clave y el valor con tres matrices.
