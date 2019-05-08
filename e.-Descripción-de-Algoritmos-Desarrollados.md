<p align="center">
<img src="https://www.gladiator.co.uk/images/gla-logo-footer.svg" width="300"/>
</p>

> "Para recorrer la zona de intimidación un gladiador debe utilizar el algoritmo Pathfinding A* y el otro debe
utilizar el algoritmo de Backtracking"
**Especificación Proyecto 2 - Gladiators GBP (CE 2103)**

Para llevar a cabo este requerimiento, fue necesario desarrollar dos algoritmos que encuentran rutas en la zona de intimidación. Es importante aclarar que ambos algoritmos trabajan sobre una matriz de enteros en la que los **0** corresponden a los _espacios disponibles_ y **1,2 o 3** a espacios con _obstáculos_ .

## Backtracking
Este algoritmo se encarga de encontrar **una solución** (camino) al problema, no se enfoca en la mejor solución sino solo en conseguir una. ¿Cómo lo hace? El algoritmo comienza con un estado, si este es válido intentará avanzar hasta que complete la solución o tenga un fallo. De ocurrir una falla el algoritmo hace **Backtracking** (Se devuelve) al estado anterior e intenta con la siguiente opción. 
El Algoritmo comienza con el método **Search** que se encarga de indicar sobre cuál tablero se realizará la búsqueda y cuál será la posición de inicio, para llamar al método **Solver**.
```C++
string Backtracking::Backtracking_Search(int (*maze)[COL],int x, int y){

    Lista<string> *path = new Lista<string>();
    this->_path = "";
    if(!Backtracking_Solver(maze,x,y,path)){
        return this->_path;
    }
    return this->_path;
}
```
El **Solver** es un método recursivo cuyo caso base es que la posición x,y sea igual a la posición final del laberinto:
```C++
// CASO BASE
if(x == ROW-1 && y == COL-1)
    {
        // Stuff
    }
```
Si este no se cumple, se valida entonces que la posición x,y **no sea** un obstáculo mediante el método ``is_safe(maze,x,y)`` que revisa:
~~~
1. Que la posición se encuentre dentro de las dimensiones del tablero.
2. Que el valor que guarda esa posición sea igual a cero (Espacio permitido). 
~~~
Si la posición es **permitida**, la agrega a la **lista** de posiciones de la ruta y procede a analizar los espacios contiguos para ver si son una opción ( _Recursividad_ de la función Solver). Si alguna es una opción se continúa con el proceso hasta que llegue a la meta o encuentre que esa ruta no permite solucionar el laberinto. De ser lo último, se realiza **Backtracking** eliminando la última posición agregada a la lista e intentando con la siguiente celda.

```C++
if(is_safe_Bt(maze,x,y)){
        
        // Marcar x,y como parte del path
        path->push_back(to_string(x)+to_string(y)+"-" );

        // Moverse hacia adelante
       
        /* Moverse hacia abajo  */
        
        /* Si moverse hacia arriba  */
        
        /* Moverse en hacia atras */

        /* Moverse en diagonal hacia abajo */
  
        /* Moverse en diagonal hacia arriba */

        /* Si ninguno de estos movimientos, lleva a una solucion, realizar BACKTRACK:
                desmarcar x,y como parte de la solucion */
        path->pop_back();
        return false;
    }
```
El proceso se repite hasta que encuentre una ruta o hasta que indique que no hay una solución al laberinto.
***
## A*
***
## Algoritmo Genético
***