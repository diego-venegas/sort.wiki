## ¿Qué hace esta librería?
La presente librería creada en Python contiene 4 algoritmos de ordenamiento de listas unidimensionales, de los tipos: quicksort, mergesort, bubblesort e insertionsort. 

### Quicksort
El método Quick Sort es actualmente el más eficiente y veloz de los método de ordenación interna. Quicksort es un algoritmo basado en la técnica de divide y vencerás, que permite, en promedio, ordenar n elementos en un tiempo proporcional a **O(n*logn)**. 

El algoritmo funciona eligiendo un elemento del conjunto de elementos a ordenar, al que llamaremos pivote. Los demás elementos de la lista se resitúan a cada lado del pivote, de manera que a un lado queden todos los menores que él, y al otro los mayores; los elementos iguales al pivote pueden ser colocados tanto a su derecha como a su izquierda, dependiendo de la implementación deseada. En este momento, el pivote ocupa exactamente el lugar que le corresponderá en la lista ordenada; la lista queda separada en dos sublistas, una formada por los elementos a la izquierda del pivote, y otra por los elementos a su derecha. Este proceso se repite de forma recursiva para cada sublista mientras éstas contengan más de un elemento; una vez terminado este proceso todos los elementos estarán ordenados.

### Mergesort
El Merge Sort o ordenamiento por mezcla, es un ordenamiento con una complejidad computacional logarítmica **O(n*logn)**, que permite ordenar un listado de elementos de manera muy rápida. Una de las características con las que cuenta el Merge Sort, es que es un ordenamiento estable, siendo estos ordenamientos aquellos que una vez que se ha terminado de ordenar el listado, todos los elementos iguales quedan en el mismo orden en que originalmente estaban en la lista no ordenada. Funciona de la siguiente forma:
* Si la longitud de la lista es 0 o 1, entonces ya está ordenada. 

En otro caso:
* Dividir la lista desordenada en dos sublistas de aproximadamente la mitad del tamaño.
* Ordenar cada sublista recursivamente aplicando el ordenamiento por mezcla.
* Mezclar las dos sublistas en una sola lista ordenada.

### Bubblesort
Algoritmo de ordenamiento que funciona revisando cada elemento de la lista que va a ser ordenada con el siguiente, intercambiándolos de posición si están en el orden equivocado. Es necesario revisar varias veces toda la lista hasta que no se necesiten más intercambios, lo cual significa que la lista está ordenada. Obtiene su nombre de la forma con la que suben por la lista los elementos durante los intercambios, como si fueran pequeñas "burbujas". Tiene una complejidad computacional de **O(n^2)**, siendo uno de los algoritmos de ordenamiento más ineficientes, pero muchas veces preferido debido a su simplicidad.

### Insertionsort
El algoritmo Insertion sort puede usarse fácilmente para ordenar listas desordenadas en forma arbitraria. Requiere **n^2** operaciones para ordenar una lista de **n** elementos, por lo que tiene una complejidad computacional de **O(n^2)**, lo cual lo hace muy ineficiente. Inicialmente se tiene un solo elemento, que obviamente es un conjunto ordenado; después, cuando hay **k** elementos ordenados de menor a mayor, se toma el elemento **k+1** y se compara con todos los elementos ya ordenados, deteniéndose cuando se encuentra un elemento menor (todos los elementos mayores han sido desplazados una posición a la derecha) o cuando ya no se encuentran elementos (todos los elementos fueron desplazados y este es el más pequeño); en este punto se inserta el elemento **k+1** debiendo desplazarse los demás elementos.