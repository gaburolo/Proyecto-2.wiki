# Estructuras de datos

# Listas doblemente enlazadas

Una lista doblemente enlazada, es una estructura de datos que consiste en un conjunto de nodos enlazados secuencialmente. Cada nodo contiene dos campos o enlaces, que son referencias al nodo siguiente y al anterior en la secuencia de nodos y el espacio para almacenar el dato. Un enlace al nodo anterior y un enlace al nodo siguiente. El ultimo nodo apuntan a un tipo de nodo que marca el final de la lista, normalmente un nodo centinela o puntero nulo, para facilitar el recorrido de la lista. El doble enlace de los nodos permite recorrer la lista en cualquier dirección. Mientras que agregar o eliminar un nodo en una lista doblemente enlazada requiere cambiar más enlaces que en estas mismas operaciones en una lista enlazada simple por lo que la vuelve un poco más compleja.

# Algoritmos de búsqueda

# Kruskal

El algoritmo de Kruskal, busca un subconjunto de aristas que, formando un árbol, incluyen todos los vértices y donde el valor de la suma de todas las aristas del árbol es el mínimo. Si el grafo no es conexo, entonces busca un bosque expandido mínimo.
El algoritmo de Kruskal es un ejemplo de algoritmo voraz que funciona de la siguiente manera:
      - Se crea un bosque B (un conjunto de árboles), donde cada vértice del grafo es un árbol separado.
      - Se crea un conjunto C que contenga a todas las aristas del grafo.
      
      Mientras C es no vacío:
          - Elimina una arista de peso mínimo de C.
          - Si esa arista conecta dos árboles diferentes se añade al bosque, combinando los dos árboles en un solo árbol.
          - En caso contrario, se desecha la arista.
          
          Al acabar el algoritmo, el bosque tiene un solo componente, el cual forma un árbol de expansión mínimo del grafo.

# Prim

El algoritmo Prim, encuentra un subconjunto de aristas que forman un árbol con todos los vértices, donde el peso total de todas las aristas en el árbol es el mínimo posible.
Este algoritmo, incrementa continuamente el tamaño de un árbol, comenzando por un vértice inicial al que se le van agregando sucesivamente vértices cuya distancia a los anteriores es mínima. Esto significa que en cada paso, las aristas a considerar son aquellas que inciden en vértices que ya pertenecen al árbol.

# Pathfinding

Primeramente el algoritmo divide el área de búsqueda en una matriz bidimensional o tridimensional, en donde, este anota en cada casilla de las matrices que cuadros pueden ser transitables y que cuadros no lo son; luego de realizar esto, dibuja la trayectoria hasta su objetivo; siguiendo los pasos a continuación:
Primeramente, se agrega el nodo inicial a una lista para poder analizar sus respectivos datos. Seguidamente, se agregan a la lista todos los nodos que sean transitables, evitando los obstáculos.
Finalmente, se extrae el nodo inicial y se agrega a la lista definitiva donde se guardará la trayectoria y se sacará de esa lista el nodo de menor costo y será nombrado como inicial así, este paso se repetirá infinidad de veces hasta llegar al nodo final.

# Dijkstra

El algoritmo Dijkstra funciona de la siguiente forma:
La entrada es una grafo G = (X,Y) y el nodo inicial es el que le pertenece a X. X es el set de nodos y Y es el set de caminos o conexiones entre cada nodo dentro de G. Adicionalmente se tiene una función para pesar los nodos W (U, V) o para todo (U, V) que pertenezca a Y. El algoritmo divide los nodos, X, en dos conjuntos distintos (que no tienen elementos en común), X = R%Q.
En donde R guarda los caminos más cortos tomados o por tomar y el conjunto Q; los nodos a avanzar contemplando todas las posibilidades siguientes la función g(v) es la encargada de guardar los caminos más cortos, sin embargo, es más importante almacenar los nodos tomados así como sus antecesores y sucesores.
Así de la forma de almacenamiento anterior, se reconstruirá el camino más corto retrocediendo y, en caso de existir otro camino óptimo, se utiliza el ultimo recordado. 
Inicio (Rompe Casillas)

Se llama rompe casillas a expandir los nodos más cercanos a objetivos, siempre y cuando no exista ningún tipo de obstáculo de esta forma se escogerán primeramente los nodos que se encuentren más cercanos al objetivo, trazando el método no puede ser explicado, pero de no existir el rendimiento mejora considerablemente.

# Bibliografía 

Kruscal, J. B (1956). «On the shortest spanning subtree and the traveling 	salesman problem». Proceedings 
    of the American Mathematical Society (7): 	48-50.

R. C. Prim: Shortest connection networks and some generalisations. In: Bell 	System Technical Journal, 36 
    (1957), pp. 1389–1401

Cuevas Guzmán, D. (2013). Analisis de Algoritmos Pathfinding. 1St ed. ValParaiso.

Sanz, V. M (2015). Análisis de rendimiento y optimización de algoritmos paralelos 	Best-First Search sobre 
    multicore y cluster de multicore (Doctoral 	dissertation, Facultad de Informática).
