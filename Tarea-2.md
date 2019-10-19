# Sistemas de numeración
Se conoce como un sistema de numeración un conjunto finito de símbolos que se emplea
con algún método para asignar numerales, o símbolos numéricos, a los números. Hay diversos sistemas que han sido, o son actualmente empleados.

Un sistema de numeración es un conjunto de símbolos y reglas de generación que permiten construir todos los números válidos. Un sistema de numeración puede representarse como: o
N = (S, R)
Donde:
* N es el sistema de numeración considerado (p.ej. decimal, binario, hexadecimal, etc.).
* S es el conjunto de símbolos permitidos en el sistema. En el caso del sistema decimal son {0,1,...9}; en el binario son {0,1}; en el octal son {0,1,...7}; en el hexadecimal son {0,1,...9, A, B, C, D, E, F}.
* R son las reglas que nos indican qué números y qué operaciones son válidos en el sistema, y cuáles no. En un sistema de numeración posicional las reglas son bastante simples, que la numeración romana requiere reglas algo más elaboradas.

Estas reglas son diferentes, para cada sistema de numeración considerado, pero una regla común a todos es que para construir números válidos en un sistema de numeración determinado sólo se pueden utilizar los símbolos permitidos en ese sistema.

Estos son los más antiguos, se usaban por ejemplo los dedos de la mano para representar la cantidad cinco y después se hablaba de cuántas manos se tenía. También se sabe que se usaba cuerdas con nudos para representar cantidad. Tiene mucho que ver con la coordinabilidad entre conjuntos. Entre ellos están los sistemas del antiguo Egipto, el sistema de numeración romana, y los usados en Mesoamérica por mayas, aztecas y otros pueblos.

Al igual que otras civilizaciones mesoamericanas, los mayas utilizaban un sistema de numeración de raíz mixta de base 20 (vigesimal). También los mayas preclásicos desarrollaron independientemente el concepto de cero (existen inscripciones datadas hacia el año 36 a. C. que así lo atestiguan).
## 1.-CONVERSIÓN DE DECIMAL A BINARIO
Para hacer la conversión de decimal a binario, hay que ir dividiendo el número decimal entre dos y anotar en una columna a la derecha el resto (un 0 si el resultado de la división es par y un 1 si es impar).
Ejemplo:

<img src="https://raw.githubusercontent.com/stevejr23/FundComputaciones-OF20/master/Capturas/Decimal%20a%20Binario.png" width="225">
 
## 2. CONVERSIÓN DE BINARIO A DECIMAL
En sistema decimal, las cifras que componen un número son las cantidades que están multiplicando a las distintas potencias de diez (10, 100, 1000, 10000, etc.)

Por ejemplo, 745 = 7 · 100 + 4 · 10 + 5 · 1
O lo que es lo mismo: 745 = 7 · 102 + 4 · 101 + 5 · 100
En el sistema binario, las cifras que componen el número multiplican a las potencias de dos (1, 2, 4, 8, 16,….)

<img src="https://raw.githubusercontent.com/stevejr23/FundComputaciones-OF20/master/Capturas/Binario%20decimal.png" width="225">

Por ejemplo, para pasar a binario un número decimal, empezamos por la derecha y vamos multiplicando cada cifra por las sucesivas potencias de 2, avanzando hacia la izquierda:

<img src="https://raw.githubusercontent.com/stevejr23/FundComputaciones-OF20/master/Capturas/Binario%20decimal1.png" width="355">

## 3. OPERACIONES CON NÚMEROS BINARIOS
### Suma de números Binarios
Las posibles combinaciones al sumar dos bits son

0 + 0 = 0


0 + 1 = 1

1 + 0 = 1

1 + 1 = 10

      100110101

    +  11010101

    ———————————

     1000001010
Operamos como en el sistema decimal: comenzamos a sumar desde la derecha, en nuestro ejemplo, 1 + 1 = 10, entonces escribimos 0 en la fila del resultado y llevamos 1 (este "1" se llama  arrastre). A continuación se suma el acarreo a la siguiente columna: 1 + 0 + 0 = 1, y seguimos hasta terminar todas la columnas (exactamente como en decimal).

<img src="https://raw.githubusercontent.com/stevejr23/FundComputaciones-OF20/master/Capturas/Suma.png" width="200"> 

### Producto de números binarios
El algoritmo del producto en binario es igual que en números decimales; aunque se lleva cabo con más sencillez, ya que el 0 multiplicado por cualquier número da 0, y el 1 es el elemento neutro del producto.
Por ejemplo, multipliquemos 10110 por 1001:

<img src="https://raw.githubusercontent.com/stevejr23/FundComputaciones-OF20/master/Capturas/Producto.png" width="150">
<img src="https://raw.githubusercontent.com/stevejr23/FundComputaciones-OF20/master/Capturas/Producto1.png" width="150">

### División de números binarios
La división en binario es similar a la decimal, la única diferencia es que a la hora de hacer las restas, dentro de la división, estas deben ser realizadas en binario. Por ejemplo, vamos a dividir 100010010 (274) entre 1101 (13):

<img src="https://raw.githubusercontent.com/stevejr23/FundComputaciones-OF20/master/Capturas/Division.png" width="150">

<img src="https://raw.githubusercontent.com/stevejr23/FundComputaciones-OF20/master/Capturas/division-numeros-binarios-300x165.png" width="200">
 
### Resta de números binarios
El algoritmo de la resta en binario es el mismo que en el sistema decimal. Pero conviene repasar la operación de restar en decimal para comprender la operación binaria, que es más sencilla. Los términos que intervienen en la resta se llaman minuendo, sustraendo y diferencia.

Las restas básicas 0-0, 1-0 y 1-1 son evidentes:

0 - 0 = 0

1 - 0 = 1

1 - 1 = 0

0 - 1 = no cabe o se pide prestado al próximo.
 
<img src="https://raw.githubusercontent.com/stevejr23/FundComputaciones-OF20/master/Capturas/Resta.png" width="150">
 
