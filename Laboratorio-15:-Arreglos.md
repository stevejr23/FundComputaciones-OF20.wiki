## 2. Dado una serie de notas de alumnos, almacene las en un vector, calcule la media y determine cuantos alumnos superan la media y cuantos están por debajo de esta.
Entrada: A =[4.4, 2.2, 4.6, 3.1, 5.0, 2.1]. Salida: 3 notas que superan la media; 3 notas están por debajo de esta.
Inicio 
noSuperaMedia, superaMedia, n ,i,i[0-n]

suma, media, d[0-n]

nota[n], d[0-n]

<<”¿Cuántos números quiere ingresar?”

>>n

Para(i<-0 ; i<n ; i++) hacer

	<<”Ingrese la nota”,  +i

	>>nota

	Suma <- suma + nota[i]

Fin_Para

Media <- suma / n

superaMedia

   Para(i<-0 ; i<n ; i++) hacer

          Si(nota[i] > media) entonces

             superaMedia<- nota[i]

                  Sino

	             noSuperaMedia<- nota[i]
 Fin_Si

Fin_Para

<<”No superan la media: “, +noSuperanMedia, “notas. Si superan la media: “, +superanMedia, “notas. ”

Fin

## 6. Dado un array unidimensional y un número, muestre los elementos que son mayores que este numero.
Entrada: A =[4, 2, 6, 3, 7, 2], x =4.
Salida: Los elementos mayores que 4 son 6,7.
Inicio

n, i, num,i[0-n]


vector[n],i[0-n]
<<”¿Cuántos números quiere ingresar?”

>>n

Para(i<-0 ; i<n ; i++) hacer

	<<”Ingrese el numero:  ”,  +i

	>>num

Fin_Para

<<”Ingrese el numero a comprobar:  ”

>>numero

Para(i<-0 ; i<n ; i++) hacer
## 7. Muestre el mínimo elemento de un array dado.
Entrada: A =[4, 2, 6, 3, 7, 2].
Salida: El elemento mínimo es 2.
Inicio

n, i, num,i[0-n]

minimo,i[0-n]

vector[n],i[0-n]
<<”¿Cuántos números quiere ingresar?”

>>n

Para(i<-0 ; i<n ; i++) hacer

	<<”Ingrese el numero: ”,  +i

	>>num

Fin_Para

Para(i<-0 ; i<n ; i++) hacer

	Si(vector[i]< minimo) entonces

	minimo<- vector[i]

Fin_Para

<<”El valor minimo del vector es : “, +minimo  
Fin