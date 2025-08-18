# Proyecto:
## Torre de Hanoi como problema de busqueda

La Torre de Hanoi es un clásico en problemas de búsqueda: sencillo de describir, pero con un crecimiento exponencial en la dificultad que lo hace muy interesante para analizar completitud, optimalidad, tiempo y memoria de los algoritmos.

## Modelado del problema: Torre de Hanoi

**Estados:** distribución de los discos en las tres torres.

Ejemplo con 3 discos: ((3,2,1), (), ()) significa que todos los discos están en la primera torre, de mayor a menor.

**Estado inicial:** todos los discos en una torre.
Ejemplo: ((3,2,1), (), ()).

**Estado meta:** todos los discos en la torre destino.
Ejemplo: ((), (), (3,2,1)).

**Acciones:** mover el disco superior de una torre a otra, siempre que:

La torre de destino esté vacía, o

El disco superior de la torre destino sea mayor que el disco que se mueve.

**Costo:** cada movimiento cuesta 1.

## Algoritmos usados y su justificación:
- Se usó Breadh First Search (BFS) y A* debido a que el problema de la Torre de Hanoi requiere siempre de "pasos" los cuales se pueden catalogar como costo unitario, pero aun se puede hacer uso de una heuristica adecuada que nos puede permitir hacer una busqueda un poco mas informada, permitiendo mermar el tiempo y la memoria al explorar menos nodos.

### 1. Completitud

**BFS:** Es completo, porque explora todos los estados nivel por nivel. Como el espacio de estados de la Torre de Hanoi es finito, siempre encontrará una solución si existe.

<strong>A*:</strong> También es completo, siempre que la heurística sea admisible (subestima el costo real). En este caso, la heurística elegida cumple esa condición, por lo que A* siempre encuentra una solución.

Ambos garantizan encontrar solución.

### 2. Optimalidad

**BFS:** Encuentra siempre la solución óptima, porque explora primero los caminos más cortos (mínimo número de movimientos).

<strong>A*:</strong> Garantiza también una solución óptima mientras la heurística sea admisible. En el caso de la Torre de Hanoi, la heurística usada (número de discos fuera de la torre meta) es admisible.

Ambos devuelven el número mínimo de movimientos (2^n - 1).

### 3. Complejidad en memoria

**BFS:** Consume mucha memoria, porque debe mantener en memoria todos los nodos de un nivel antes de pasar al siguiente.

En Torre de Hanoi, el espacio de búsqueda crece exponencialmente (O(b^d) donde b es el factor de ramificación ≈ 2 y d la profundidad = 2^n - 1).

Esto lo hace impráctico para un número grande de discos (más de 10 ya es muy costoso).

<strong>A*:</strong> También requiere almacenar muchos estados en memoria (frontera con prioridades), pero en la práctica suele expandir menos nodos que BFS gracias a la heurística.

Complejidad en memoria también es exponencial, pero más eficiente que BFS en instancias medianas.

BFS es el peor en memoria, A* mejora un poco pero ambos siguen siendo limitados por el crecimiento exponencial.

### 4. Complejidad temporal

**BFS:** Muy costoso. En el peor caso, explora todos los nodos hasta la profundidad de la solución. Como la profundidad óptima es 2^n - 1, la complejidad temporal es exponencial.

<strong>A*:</strong> También es exponencial en el peor caso (no existe algoritmo en tiempo polinómico para Torre de Hanoi), pero suele expandir menos nodos que BFS gracias a la guía de la heurística.

A* es preferible en tiempo, aunque sigue siendo exponencial.

### Conclusión

Elegimos BFS y A* porque:

Ambos son completos (garantizan encontrar la solución).

Ambos son óptimos (encuentran el mínimo número de movimientos).

BFS nos da una línea base: es simple, garantiza optimalidad, pero es costoso en tiempo y memoria.

A*, con una buena heurística, reduce el número de nodos expandidos, mejorando la eficiencia respecto a BFS, aunque sigue siendo exponencial.