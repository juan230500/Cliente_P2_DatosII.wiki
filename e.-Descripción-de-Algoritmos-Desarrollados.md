<p align="center">
<img src="https://www.gladiator.co.uk/images/gla-logo-footer.svg" width="300"/>
</p>

> "Para recorrer la zona de intimidación un gladiador debe utilizar el algoritmo Pathfinding A* y el otro debe
utilizar el algoritmo de Backtracking"
**Especificación Proyecto 2 - Gladiators GBP (CE 2103)**

Para llevar a cabo este requerimiento, fue necesario desarrollar dos algoritmos que encuentran rutas en la zona de intimidación. Es importante aclarar que ambos algoritmos trabajan sobre una matriz de enteros en la que los **0** corresponden a los _espacios disponibles_ y **1, 2 o 3** a espacios con _obstáculos_ .

## Backtracking
Este algoritmo se encarga de encontrar **una solución** (camino) al problema, no se enfoca en la mejor solución sino solo en conseguir una. _¿Cómo lo hace?_ El algoritmo comienza con un estado, si este es válido intentará avanzar hasta que complete la solución o tenga un fallo. De ocurrir una falla el algoritmo hace **Backtracking** (Se devuelve) al estado anterior e intenta con la siguiente opción. 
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
El proceso se repite hasta que **encuentre una ruta** o hasta que indique que _no hay una solución_ al laberinto.

***
## Pathfinding - A*
Este algoritmo _Pathfinding_ busca encontrar una de las rutas más cortas entre dos puntos, está basado en Dijkstra y es utilizado para la resolución de laberintos. Se caracteriza por ser preciso y rápido. A* se implementa sobre una matriz de _celdas_ , **struct** que posee una posición (x,y),padre (x',y'), F, G y H. 

```C++
struct Celda{
    int padre_i,padre_j;
    int F,G,H;
};
```

El algoritmo inicia tomando la primer celda y añadiéndola a la lista abierta. Luego entra en un _loop_ que permanecerá activo mientras la lista abierta posea elementos, en otras palabras, _acabará cuándo esté vacía_ .
Se procede a _**sacar**_ la celda con menor valor de **F** de la lista abierta y se añade a la lista cerrada, ahora evalúa todas las posibilidades que provee una celda:

            N.W   N   N.E
              \   |   /
               \  |  /
            W----Cell----E
                 / | \
               /   |  \
            S.W    S   S.E

        Cell-->Popped Cell (i, j)
        N -->  North       (i-1, j)
        S -->  South       (i+1, j)
        E -->  East        (i, j+1)
        W -->  West           (i, j-1)
        N.E--> North-East  (i-1, j+1)
        N.W--> North-West  (i-1, j-1)
        S.E--> South-East  (i+1, j+1)
        S.W--> South-West  (i+1, j-1)

Primero se revisa si la celda actual es el destino (la salida) si no lo es, para cada **celda adyacente** a la celda _actual_ se verifica si es una **posición válida** (_Es decir que no sea un obstáculo_) y calcula su **G** (Su valor es acumulativo), su **H** con la fórmula _Mahattan_ ``H = abs(xf - xa) + abs(yf - ya)`` y el valor **F = G + H**. Seguido se analiza si debe cambiar de padre, esto se realiza solo si existe alguno que le haga tener un valor de **G** más pequeño, luego se insertan en la lista abierta.
Este proceso se repetirá, sacando siempre de la lista la celda con el **menor valor de F**. Cuando la lista abierta quedé vacía, el algoritmo ha terminado y se procede a _trazar el camino_. El método **trace_path** se encarga de esto, toma la matriz de celdas, comenzando por el final y va añadiendo la celda a una lista con comportamiento de **Stack** y el siguiente en insertar será su padre. De esta forma se consigue la ruta para llegar de una celda al salida del tablero.
Al final se toman los datos contenidos en el "Stack" para **generar un string** con las posiciones de la ruta que se debe seguir.


***
> "Cada generación de Gladiadores selecciona los individuos con las mejores características. Se debe
implementar un algoritmo genético sobre las dos poblaciones. La forma de calcular el mejor gladiador queda a
criterio de cada grupo."
**Especificación Proyecto 2 - Gladiators GBP (CE 2103)**

Para completar este requerimiento, se investigó sobre los _Algoritmos genéticos_ para implementar una solución que aplicara los principales conceptos adaptados a las condiciones del proyecto.

## Algoritmo Genético

El algoritmo genético que se implemento sigue los siguientes pasos:

* **Generar Poblaciones:** Para representar una población se programó la clase **Poblacion** que permite realizar operaciones como crear, ordenar, obtener los mejores, obtener **él** mejor gladiador. El objeto almacena un _array_ de Gladiadores, pues la población posee un tamaño fijo.
Como primer paso del algoritmo, se instancian dos Poblaciones P1 y P2.
```C++
   Poblacion *P1 = new Poblacion(tamaño_pob);
   Poblacion *P2 = new Poblacion(tamaño_pob);
``` 

* **Cruce:** Para realizar el cruce se desarrolló la función ``gen_Engine::Crossover(Poblacion *P, Lista<Gladiador*> next_Gen)`` , esta primero toma los mejores cuatro Gladiadores para cruzarlos entre sí, de manera que se crucen todos sin repetición.
```C++ 
   Gladiador* operator+(const Gladiador &P);
```
Para realizar la _manipulación de los genes_ se sobrecargó el operador + del objeto Gladiador. Este retornará un nuevo Gladiador con la mezcla de la información de ambos Padres, cada Gladiador posee distintos atributos como edad, inteligencia emocional, condición física, fuerza de tronco que son tomados y pasados a binario, se realiza el cruce de bits con un **punto de cruce** y se compone un nuevo valor. 
<p align="center">
<img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS-5jRp_yTnfOBbgf7MHMlqASBEyFPcKlm62OTOoPLq8lQaPHHxeg" width="300"/>
</p>

```C++ 
int manipular_ADN(int p1_ADN,int p2_ADN){

    // #1. Pasar los enteros a binario, para tratarlos como material genético básico.
    string p1_BIN = bitset<8>(p1_ADN).to_string();
    string p2_BIN = bitset<8>(p2_ADN).to_string();

    // #2. Tomar el punto de cruce como el 4 (3).
    p1_BIN = p1_BIN.substr(0,4);
    p2_BIN = p2_BIN.substr(4,4);

    // #3. Cruzar los genes de los padres.
    string h_BIN = p1_BIN+p2_BIN;
    int h_ADN = boost::numeric_cast<int>(bitset<8>(h_BIN).to_ulong());

    return h_ADN;
}
```

* **Mutación:** El método ``gen_Engine::Mutation(Lista<Gladiador*> next_Gen)`` se encarga de la mutación, que ocurre con una probabilidad relativamente baja. Sí el individuo será mutado, se escoge aleatoria mente un atributo para mutar y dentro de este, se selecciona un gen random para mutar (cambiar su valor, 1 -> 0 o 0 -> 1) 
<p align="center">
<img src="https://www.codingame.com/servlet/fileservlet?id=13465947842160" height="100" width="150"/>
</p>

```C++ 
int mutate(int value, int gen){
    string val_BIN = bitset<8>(value).to_string();
    string gen_val = val_BIN.substr(gen,1);
    val_BIN = (gen_val.compare("0") == 0) ? val_BIN.replace(gen,1,"1"):val_BIN.replace(gen,1,"0");
    value = boost::numeric_cast<int>(bitset<8>(val_BIN).to_ulong());
    return value;
}
```
Como parte de la mutación, se encuentra la **inversión** que consiste en tomar dos o más genes y aplicarles su **Complemento binario**

* **Inserción:** Cuando ya se tiene la nueva generación, se procede a insertarlos en las últimas posiciones del array de manera que los _menos aptos sean eliminados_. Luego se **ordena** de nuevo la población para que esté lista para una nueva aplicación del algoritmo genético.

```C++
void Gen_Engine::seleccion_Natural(Poblacion *_Poblacion, Lista<Gladiador*> *Next_Gen){

    int largo_poblacion = _Poblacion->get_PobSize(); // Este valor debe ser dinámico
    int largo_nextG = Next_Gen->size();

    for(int i = largo_poblacion-1;i >= largo_poblacion-largo_nextG;i--){
        _Poblacion->get_poblacion()[i] = Next_Gen->pop_back();
    }
}
```

### ¿Cuándo se detiene el Algoritmo?
El algoritmo genético implementado se detendrá cuando un Gladiador logre salir de la Zona de Intimidación