![ejerc](https://github.com/stevejr23/FundComputaciones-OF20/blob/master/Lab14/ejercio1.png?raw=true)
![ejer](https://github.com/stevejr23/FundComputaciones-OF20/blob/master/Lab14/ejercio2.png?raw=true)
## 23
### a
![ejercicio 23](https://github.com/stevejr23/FundComputaciones-OF20/blob/master/Lab14/Ejercicio23%20(1).png?raw=true)
### b
![ejercicio232](https://github.com/stevejr23/FundComputaciones-OF20/blob/master/Lab14/Ejercicio23%20(3).png?raw=true)
### c
![ejercicio233](https://github.com/stevejr23/FundComputaciones-OF20/blob/master/Lab14/Ejercicio23%20(4).png?raw=true)
### d
![ejercicio234](https://github.com/stevejr23/FundComputaciones-OF20/blob/master/Lab14/Ejercicio23%20(5).png?raw=true)
### e
![ejercicio224](https://github.com/stevejr23/FundComputaciones-OF20/blob/master/Lab14/Ejercicio23%20(6).png?raw=true)
![ejercio24](https://github.com/stevejr23/FundComputaciones-OF20/blob/master/Lab14/Ejercicio23%20(6.5).png?raw=true)
## 25
### a  
![nose](https://github.com/stevejr23/FundComputaciones-OF20/blob/master/Lab14/Ejercicio25%20(1).png?raw=true)
### b 
![nose](https://github.com/stevejr23/FundComputaciones-OF20/blob/master/Lab14/Ejercicio25%20(2).png?raw=true)
### c  
![nose](https://github.com/stevejr23/FundComputaciones-OF20/blob/master/Lab14/Ejercicio25%20(3).png?raw=true)
### d  
![nose](https://github.com/stevejr23/FundComputaciones-OF20/blob/master/Lab14/Ejercicio25%20(4).png?raw=true)
### e  
![nose](https://github.com/stevejr23/FundComputaciones-OF20/blob/master/Lab14/Ejercicio25%20(5).png?raw=true)
### f 
![nose](https://github.com/stevejr23/FundComputaciones-OF20/blob/master/Lab14/Ejercicio25%20(6).png?raw=true)
## 27. Escriba un algoritmo que calcule y visualice el más grande, el más pequeño y la media de N números. El valor de N se solicitara al principio del algoritmo y los números serán introducidos por el usuario.
Entrada: 123235

Salida: Media: 2.66, Mayor: 5, Menor: 1

//Declaración de variables

n, may,men,med num,i[0-n]

//Inicialización de variables

n<- 0; may<- 0, num <-0, med<-0, may,<-0, men<-0, med<-0

//Ingreso de Datos

<<”Ingrese el límite de los números: ”

n

Para(i<-0; i<n; i++)hacer

<<”Ingrese el número: “

>>num

Suma = suma + num

Si(i == 0) entonces

	may<-num

	men<-num

	Sino

		Si(num>may)entonces

			may<-num

			Sino

				Si(men<-num) entonces

					men<-num

				Fin_Si

		Fin_Si

Fin_Si
Fin_Para

med<- sum / n

<<”El número mayor es: “, +may

<<”El numero menor es: “, +men

<<”La media es: “, +med

## 29. Calcule el factorial de un número leído utilizando las sentencias Mientras que y Para.
Entrada: 5

Salida: 120

//Declaración de variables

fact, num, cont,i[0-n]

//Inicialización de variables

fact<-1, cont<-1, num<-1

//Entrada de datos

<<”Ingrese el número a sacar el factorial: ”

num

Mientras(cont<=num)hacer

fact<-fact*cont

cont<- cont+1
Fin_Mientras

//Declaracion de variables

fact, num,i[0-n]

//Inicializacion de variables

fact<-1, num<-1

//Entrada de datos

<<”El factorial del numero es: “, +fact

//Proceso

Para(i<-1 ; i<=num ; i++)

fact<-fact*i
Fin_Para

<<”El factorial del número es: “, +fact

## 36. Construya un algoritmo que reciba como datos de entrada n números enteros y regrese como dato de salida el mayor de estos números.
Entrada: 46273

Salida: El número mayor es: 7

//Declaración de variables

n, may, num,i[0-n]

//Inicialización de variables

n<- 0; may<- 0, num <-0

//Ingreso de Datos

<<”Ingrese el límite de los números: ”

n

Para(i<-0; i<n; i++)hacer

<<”Ingrese el número: “

>>num

Si(i == 0) entonces

	may<-num

	Sino

		Si(num>may)entonces

			may<-num

		Fin_Si

Fin_Si
Fin_Para

<<”El número mayor es: “, +may