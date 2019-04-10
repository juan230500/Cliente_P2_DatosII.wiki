1. Yo como usuario quiero un juego de escritorio, ambientado en la antigua Roma para que pueda disfrutar de una mejor experiencia de jugabilidad
2. Yo como usuario quiero que el juego sea una aplicación cliente-servidor para que pueda conectarme al juego desde cualquier dispositivo a un único servidor.
3. Yo como usuario quiero que el servidor maneje toda la lógica del sistema de juego para que el cliente solo se encargue de mostrar los resultados.
4. Yo como usuario quiero tener gladiadores para que sean los protagonistas del juego
5. Yo como usuario  quiero que los gladiadores tengan atributos para que existan parámetros que permitan evaluar cuál es el mejor.
6. Yo como usuario quiero que el juego posea y gestione dos poblaciones de gladiadores para que puedan competir entre ellas y mostrar cual es mejor
7. Yo como usuario quiero que al inicio del juego, se generen dos poblaciones iniciales de gladiadores (primera generación) para que a partir de ellas puedan ir mejorándose.
8. Yo como usuario quiero que con cada iteración del juego, se escoja al gladiador con mejores características de cada población para que compita en atravezar la zona de intimidación.
9. Yo como usuario quiero que el juego posea un Zona de Intimadación formado por un tablero 10x10 para que sea un laberinto de obstáculos que impida a los gladiadores llegar al Coliseo
10. Yo como usuario quiero que la zona de intimidación genere de manera aleatoria obstáculos para que al gladiador se le dificulte salir del laberinto de obstáculos y se le reduzca la resistencia
11. Yo como usuario quiero que existan tres tipos distintos de obstáculos para que que cada "tipo"  tenga distintos niveles de daño, y alcance
12. Yo como usuario quiero que cada iteración el juego coloque 3 obstáculos nuevos  para que para obligar al gladiador a recalcular su ruta
13. Yo como desarrollador quiero que una población calcule su ruta para salir de la zona de intimidación mediante A* y la otra mediante Backtraking para que comparar ambos algoritmos de búsqueda
14. Yo como desarrollador quiero que la zona tenga una única entrada y una única salida para que para que los algoritmos de pathfinding funciones de una mejor manera
15. Yo como desarrollador quiero que la zona no pueda poner más obstáculos sino existen al menos una ruta para llegar a la salida para que el gladiador no se quede atrapado en el laberinto
16. Yo como desarrollador quiero que después de tres iteraciones, los obstáculos se muevan con cada movimiento del gladiador para que sea más desafiante para el gladiador
17. Yo como usuario quiero que de cada generación se seleccione al gladiador con mejores características para que sea el representante de su grupo
18. Yo como usuario quiero que se aplique un algoritmo genético a ambas poblaciones para que haya una evolución a lo largo del tiempo
19. Yo como usuario quiero que cada algoritmo genético se explique en la documentación para que quede claro su funcionamiento
20. Yo como usuario quiero que el gladiador tenga ciertos atributos (especificación) con la resistencia como función del resto de atributos para que todos los atributos influyan en la supervivencia
21. Yo como usuario quiero que se muestren estadístisticas de ambos gladiadores (atributos, tiempo de recorrido, gráfico de avance de algoritmo genético) para que estar al tanto de esta información
22. Yo como usuario quiero que el juego termine cuando un gladiador cruce la zona de intimidación para que haya una condición de final