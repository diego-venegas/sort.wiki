## ¿Qué hace esta librería?
La presente librería creada en Python contiene 4 algoritmos de ordenamiento de listas unidimensionales, de los tipos: quicksort, mergesort, bubblesort e insertionsort. 

### Quicksort
El método Quick Sort es actualmente el más eficiente y veloz de los método de ordenación interna.
Quicksort es un algoritmo basado en la técnica de divide y vencerás, que permite, en promedio, ordenar n elementos en un tiempo proporcional a n log n.

### Mergesort
El Merge Sort o ordenamiento por mezcla, es un ordenamiento con una complejidad computacional logarítmica O(nlogn)O(nlog{n})O(nlogn), que permite ordenar un listado de elementos de manera muy rápida. Una de las características con las que cuenta el Merge Sort, es que es un ordenamiento estable. Los ordenamientos estables, son aquellos que una vez que se ha terminado de ordenar el listado, todos los elementos iguales, quedan en el mismo orden en que originalmente estaban en la lista no ordenada. A continuación se muestra un ejemplo:

### Bubblesort
Algoritmo de ordenamiento que funciona revisando cada elemento de la lista que va a ser ordenada con el siguiente, intercambiándolos de posición si están en el orden equivocado. Es necesario revisar varias veces toda la lista hasta que no se necesiten más intercambios, lo cual significa que la lista está ordenada. Obtiene su nombre de la forma con la que suben por la lista los elementos durante los intercambios, como si fueran pequeñas "burbujas". Tiene una complejidad de n^2, siendo uno de los algoritmos de ordenamiento más ineficientes, pero muchas veces preferido debido a su simplicidad.

### Insertionsort
Inicialmente se tiene un solo elemento, que obviamente es un conjunto ordenado. Después, cuando hay {\displaystyle k}k elementos ordenados de menor a mayor, se toma el elemento {\displaystyle k+1}{\displaystyle k+1} y se compara con todos los elementos ya ordenados, deteniéndose cuando se encuentra un elemento menor (todos los elementos mayores han sido desplazados una posición a la derecha) o cuando ya no se encuentran elementos (todos los elementos fueron desplazados y este es el más pequeño). En este punto se inserta el elemento {\displaystyle k+1}{\displaystyle k+1} debiendo desplazarse los demás elementos.