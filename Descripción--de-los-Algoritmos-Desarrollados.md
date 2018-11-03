
**Algoritmos de busqueda  de rutas más cortas**

Para buscar una eficacia en el desplazamiento de los soldados usados por el jugador son implementados varios algoritmos de busqueda de ruta los cuales se describen a continuacion:

PRIM


El algoritmo PRIM trabaja sobre un grafo conexo, es usado para obtener el arbol de minima expresion(MST), es el algoritmo mas simple de trabajar para obtener el MST de un grafo, para crear el MST se escoge un vertice de inicio, luego se mueve hacia el siguiente vertice que tenga el menor peso y asi hasta que todos los vertice esten visitados. En el proyecto es utilizado para calcular el menor recorrido desde el punto de inicio hasta el destino,en el grafo de entrada cada vertice representa puntos intermedios y cada punto esta conectado con otros puntos, el peso de cada arista es la distancia que existe entre punto y punto en el mapa.

KRUSKAL
Este algoritmo realiza la misma funcion que el PRIM pero el proceso para obtener el resultado es diferente, primero se debe ordenar las aristas de menor a mayor por medio de los pesos, luego se va creando el MST tomando los vertices que conectan cada arista hasta que todos los vertices esten conectados. El grafo de entrada se crea de la misma forma que para el algoritmo PRIM.

DIJKSTRA


Este algoritmo busca la ruta mas corta desde un vertice de inicio hacia un vertice de destino de un grafo, el mecanismo utilizado comienza con calcular el un peso total a todos los vertices adyacentes al vertice de inicio y moverse al que tenga un peso menor, luego se vuelve a calcular el peso de los vertices adyacentes tomando como referencia el peso del vertice al que se movio y de la misma manera se mueve hacia el vertice con menor peso y se vuelve a realizar el proceso hasta que se este en el vertice destino. Este algoritmo buscara garantizar la ruta mas cercana para moverse de un punto a otro en el mapa.

A*
El algoritmo A* permite calcular la ruta mas corta de un punto a otro corrigiendo un factor que otros algoritmos no toman en cuenta y es que a veces realizar movientos intermedios requieren de un coste elevado, por esta razon al algoritmo A* usa dos factores para tomar la decision a la hora de moverse, el vertice seleccionado para moverse sera que el que tenga un menor valor f, donde f se compone de una suma entre g y h, que a su vez

g indica la distancia del camino desde el punto origen hasta punto a moverse.

h expresa la distancia estimada desde el punto origen hasta el nodo destino

De esta forma A* podria moverse a un punto con mayor peso pero que sumado al peso total resultara mas beneficioso.





Linea-Vista
Esta forma de buscar una ruta de un punto a otro consiste en seguir en linea recta desde el punto de partida hasta el destino y si en el camino se encuentra un obstaculo que empida seguir la linea recta entonces se intenta bordiarlo hasta lograr pasar y seguir en linea hasta el destino. Esta forma de buscar una ruta es la menos eficiente pues debido a la poca planificacion del camino es posible que se termine recorriendo la distancia mas larga, sin embargo este algoritmo es el menos complejo de desarrollar.

**Algoritmos Genéticos **

Los algoritmos genéticos (AG) son algoritmos de búsqueda heurística adaptativa que pertenecen a la mayor parte de los algoritmos evolutivos. Los algoritmos genéticos se basan en las ideas de la selección natural y la genética. Se trata de una explotación inteligente de la búsqueda aleatoria provista de datos históricos para dirigir la búsqueda hacia la región de mejor desempeño en el espacio de la solución. Se utilizan comúnmente para generar soluciones de alta calidad para problemas de optimización y problemas de búsqueda.

Los algoritmos genéticos simulan el proceso de selección natural, lo que significa que aquellas especies que pueden adaptarse a los cambios en su entorno son capaces de sobrevivir y reproducirse y pasar a la siguiente generación. En palabras simples, simulan la "supervivencia del más apto" entre individuos de generaciones consecutivas para resolver un problema. Cada generación consta de una población de individuos y cada individuo representa un punto en el espacio de búsqueda y una posible solución. Cada individuo se representa como una cadena de caracteres / entero / flotante / bits.

Fitness:

Se otorga un puntaje de aptitud física a cada individuo que muestra la capacidad de un individuo para "competir". Se busca el individuo que tiene una puntuación de aptitud física óptima (o casi óptima).

Los AG mantienen la población de n individuos (cromosoma / soluciones) junto con sus puntuaciones de aptitud física. Las personas con mejores puntuaciones de aptitud física tienen más posibilidades de reproducirse que otras. Se seleccionan los individuos con mejores calificaciones de aptitud física que se aparean y producen mejores descendientes al combinar los cromosomas de los padres. El tamaño de la población es estático, por lo que la sala debe crearse para los recién llegados. Entonces, algunas personas mueren y son reemplazadas por recién llegados que eventualmente crean una nueva generación cuando todas las oportunidades de apareamiento de la vieja población se agotan. Se espera que a lo largo de generaciones sucesivas lleguen mejores soluciones, mientras que las que menos se adaptan mueren.

Cada nueva generación tiene en promedio de "mejores genes" que el individuo (solución) de las generaciones anteriores. Así, cada nueva generación tiene mejores "soluciones parciales" que las generaciones anteriores. Una vez que las crías produjeron no tener una diferencia significativa con las crías producidas por poblaciones anteriores, la población es convergente. Se dice que el algoritmo converge a un conjunto de soluciones para el problema.

Selection:

La idea es dar preferencia a los individuos con buenos puntajes de condición física y permitirles transmitir los genes a las generaciones sucesivas.

CrossOver:

Esto representa el apareamiento entre individuos. Se seleccionan dos individuos usando el operador de selección y los sitios de cruce se eligen al azar. Luego, los genes en estos sitios de cruce se intercambian, creando así un individuo completamente nuevo (descendencia).

Mutation:

La idea clave es insertar genes aleatorios en la descendencia para mantener la diversidad en la población para evitar la convergencia prematura.