# Proyecto: Torre de Hanoi como problema de busqueda

La Torre de Hanoi es un clásico en problemas de búsqueda: sencillo de describir, pero con un crecimiento exponencial en la dificultad que lo hace muy interesante para analizar completitud, optimalidad, tiempo y memoria de los algoritmos.


## Algoritmos usados y su justificación:
- Se usó Breadh First Search (BFS) y A* debido a que el problema de la Torre de Hanoi requiere siempre de "pasos" los cuales se pueden catalogar como costo unitario, pero aun se puede hacer uso de una heuristica adecuada que nos puede permitir hacer una busqueda un poco mas informada, permitiendo mermar la memoria al explorar menos nodos.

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

### Conclusión

Elegimos BFS y A* porque:

Ambos son completos (garantizan encontrar la solución).

Ambos son óptimos (encuentran el mínimo número de movimientos).

BFS nos da una línea base: es simple, garantiza optimalidad, pero es costoso en tiempo y memoria.

A*, con una buena heurística, reduce el número de nodos expandidos, mejorando la eficiencia respecto a BFS, aunque sigue siendo exponencial.


## Modelado del problema: Torre de Hanoi

**Estados:** distribución de los discos en las tres torres.

Ejemplo con 3 discos: ((3,2,1), (), ()) significa que todos los discos están en la primera torre, de mayor a menor.

**Estado inicial:** todos los discos en una torre.
Ejemplo: ((3,2,1), (), ()).

**Estado meta:** todos los discos en la torre destino.
Ejemplo: ((), (), (3,2,1)).

**Acciones:** mover el disco superior de una torre a otra, siempre que la torre de destino esté vacía, o el disco superior de la torre destino sea mayor que el disco que se mueve.

**Resultado:** se realiza con la funcion generar_sucesores(estado) el cual recorre cada torre de izquierda a derecha y si no esta vacia, selecciona el disco disponible y lo compara con las demas torres en donde se podria colocar, si la torre está vacia o tiene discos mayores, entonces se porcede a agregar eel disco en la torre destino y eliminarlo de la torre origen, y cada nuevo "estado" es guardado en una lista que es retornada.

**Costo:** cada movimiento cuesta 1 ya que no tiene realmente un esfuerzo distinto mover un disco x o y en una torre u otra.

<img width="1123" height="537" alt="image" src="https://github.com/user-attachments/assets/b182cd53-315b-4440-b3fe-ffd5fe6c5b87" />

## Diseño de la heuristica

La heurística usada fue:

<img width="573" height="33" alt="image" src="https://github.com/user-attachments/assets/711228a5-fb4e-44fc-a2d0-55305190d391" />

donde:

- 𝑠 es un estado (una configuración de discos en las 3 torres).
- La torre meta (destino) se suele elegir como la tercera torre.

Ejemplo:

<img width="192" height="30" alt="image" src="https://github.com/user-attachments/assets/9b3bd482-2fab-4345-a15f-1ca59b7f36b5" />

Aquí hay 2 discos fuera de la torre meta ⇒ ℎ(𝑠)=2

### ¿De dónde surge?

Surge de una aproximación mínima al número de movimientos que faltan:

- Cada disco que no está en la torre final, necesariamente deberá moverse al menos una vez.
- Por lo tanto, contar cuántos discos no están en la torre final nos da una cota inferior del número de movimientos restantes.

### Admisibilidad

Una heurística es admisible si nunca sobreestima el costo real al estado meta.

-En Torre de Hanoi, el costo real mínimo desde un estado dado es al menos igual al número de discos mal colocados.
-Nuestra heurística solo cuenta discos mal colocados, sin considerar restricciones adicionales (como tener que mover discos pequeños antes de mover los grandes).

<img width="133" height="28" alt="image" src="https://github.com/user-attachments/assets/f0730cb3-703d-4cbd-abda-e2bb628bc65c" />

### Consistencia

Una heurística es consistente si para todo estado 𝑠 y sucesor 𝑠′: **h(s)≤c(s,s′)+h(s′)**

- Si movemos un disco hacia la torre meta → el número de discos fuera de la meta disminuye en 1.
Entonces:

<img width="450" height="32" alt="image" src="https://github.com/user-attachments/assets/60479e18-0f17-4fae-a336-40f88c658106" />

- Si movemos un disco fuera de la torre meta → el número de discos fuera de la meta aumenta en 1.
Entonces:

<img width="455" height="34" alt="image" src="https://github.com/user-attachments/assets/671fba09-221f-47fc-8bad-8876d5c9ad86" />

### Prueba el código

se encuentra en la carpeta "Agent" y te vas a encontrar con una salida descriptiva parecida a la siguiente donde se encuentra la comparación del algoritmo BFS(ciega) con A*(informada) donde se detalla tiempo, nodos expandidos y pasos de la solución encontrada por cada uno

<img width="396" height="715" alt="image" src="https://github.com/user-attachments/assets/b494240b-e62c-4d6a-84af-83c78fcf9ec5" />
