# Wiki del Proyecto: Generación de Cronogramas Universitarios con Algoritmos Genéticos  

## Descripción del problema  
El objetivo es construir un cronograma académico que distribuya todas las materias de un plan de estudios en un número limitado de semestres.  
El cronograma debe respetar prerrequisitos, balancear la carga de créditos y dificultad, y evitar tanto la sobrecarga como la dispersión innecesaria de asignaturas.  
En términos simples: decidir qué materias se cursan en cada semestre de forma coherente y balanceada.  

## Tipo de problema  
Este es un problema de **planificación**, ya que se busca determinar **qué materias se deben cursar y en qué semestre**, respetando restricciones como prerrequisitos, cargas máximas y mínimas, y secuencia lógica.  

## Justificación del uso de Algoritmos Genéticos  
Un algoritmo genético (AG) es adecuado porque:  
- El espacio de búsqueda es muy grande (todas las combinaciones posibles de materias en semestres).  
- Hay múltiples restricciones y objetivos que deben equilibrarse.  
- No existe una solución única “perfecta”, sino un conjunto de soluciones aceptables con diferentes compromisos.  
- Los AG permiten explorar este espacio de forma eficiente, encontrar buenas soluciones aproximadas y adaptarse a distintos criterios de calidad.  

## Representación de soluciones (cromosoma) y fitness  
- **Cromosoma:** un diccionario donde cada materia está asignada a un semestre.  
  - Ejemplo:  
    ```python
    {"Matemáticas I": 1, "Programación I": 1, "Álgebra Lineal": 2, ...}
    ```
- **Fitness:** mide qué tan bueno es el cronograma considerando:  
  - Penalización fuerte por violar prerrequisitos.  
  - Penalización por desbalance de créditos y dificultad entre semestres.  
  - Penalización por usar más semestres de lo ideal.  

## Elementos del Algoritmo Genético  
- **Selección:** torneo entre dos individuos, el de mayor fitness pasa.  
- **Cruce (crossover):** mezcla las materias de dos padres de manera aleatoria.  
- **Mutación:** reasigna una materia a otro semestre aleatorio para explorar nuevas combinaciones.  
- **Criterio de parada:** número máximo de generaciones.  

## Conclusiones  

- La generación automática de cronogramas académicos es un problema complejo de planificación con múltiples restricciones.  
- Los algoritmos genéticos son adecuados porque permiten explorar soluciones aproximadas en un espacio de búsqueda muy amplio.  
- Representar cada cromosoma como un diccionario facilita la aplicación de operadores genéticos (cruce y mutación).  
- El diseño de la función de fitness es clave, ya que debe balancear créditos, dificultad y prerrequisitos para guiar la evolución.  
- Aunque no garantiza la solución óptima, el método produce cronogramas viables y balanceados en tiempos razonables.  
- El algoritmo posee una gran capacidad de expansión, aumentando el número de materias, manteniendo una relativa baja complejidad.
