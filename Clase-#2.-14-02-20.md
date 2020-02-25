# Jerarquía de memoria
* Entre el CPU y el caché: Transferencia de palabras
* Entre el Caché y la memoria principal: Transferencia de bloques
* ¿Cómo un ¿programa de 2Gb puede correr en una computadora de 512 mb de memoria?
* **Memoria Virtual**: Cada programa tiene su espacio en memoria, la cuál está separada en páginas
La búsqueda de datos en páginas se realiza mediante mapeo MMU, el cual revisa las páginas en búsca de información, de haberla, escribirá la dirección usando el número de página y otra información. Ésto crea la dirección física para pasar a la memoria principal

# A nivel de programación

## Stack

* Sección de arreglo de memoria, comportamiento LIFO (Last In First Out) como en cualquier pila
* Se compone de una serie de frames de pila. Cada frame es una llamada a función
* Cuando una función es llamada, un nuevo frame de pila es insertado en la pila
* Cuando una función retorna, un frame de pila es removido
* Cada stack de pila contiene al menos los siguientes elementos
  + Espacio de almacenamiento para todas las variables automáticas para la nueva función llamada
  + El número de línea de la función que llama (Donde retornar)
  + Argumentos o parámetros de la función llamada
* La pila es su amigo, maneja la memoria por ud. Es transparente al programador}
* Cuando un frame de pila sale de la pila (pop) todo el almacenamiento se libera automáticamente
* Hay un límite de tamaño de variable bien conocido
* El scoping de variables puede ayudar a ver cómo funcionan las pilas

## Heap

* Sección de un arreglo de procesamiento de memoria
* No es administrada automáticamente, se debe se cuidadoso cuando se trata
* Tiene que interactuar directamente con él:
  + Colocar memoria
  + Descolocar memoria/Liberar memoria
  + Cambiar el tamaño de la memoria
* ¿Como "habla" el programador con el heap?
  + El lenguaje de programación provee una API para esto. En C tenemos
    * Malloc: Asigna a un solo bloque
    * Calloc: Asigna varios
    * Realloc: Relocalizar
    * Free: Liberar
* ¿Se puede evitar usar heap?
  + Si se puede
  + Algunos lenguajes no permiten interactuar con el heap
  + Para considerar:
    * No estructuras de datos interesantes
    * Sera restringido lo que se hace
