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


Cada agente representa todo un cronograma mediante un vector de enteros:
N = número total de materias.
M = número máximo de semestres posibles.
S[i] = k significa que la materia representada por el índice i se cursa en el semestre k.

### Ejemplo:

S = [1, 1, 2, 2, 3, 4, 4, 5, 6, 6]

### Decodificiación:

- Materia 0 → Semestre 1
- Materia 1 → Semestre 1
- Materia 2 → Semestre 2
- Materia 3 → Semestre 2
- Materia 4 → Semestre 3
- Materia 5 → Semestre 4
- Materia 6 → Semestre 4
- Materia 7 → Semestre 5
- Materia 8 → Semestre 6
- Materia 9 → Semestre 6

## Ventajas:

Esta forma de representar un cronograma como un vector de longitud fija con enteros ofrece ventajas clave:

- Simplicidad y uniformidad
- Todos los cromosomas tienen la misma longitud (N materias).
- No hay necesidad de manejar estructuras complejas o de tamaño variable.
- Compatibilidad con operadores genéticos estándar
- Los métodos clásicos de cruce (1 punto, 2 puntos, uniforme) y mutación funcionan directamente sobre el arreglo sin transformaciones previas.
- Codificación directa y sin ambigüedades
- Un índice siempre representa la misma materia.
- Un valor siempre representa un semestre válido.
- Fácil verificación de restricciones
- Es rápido revisar prerrequisitos, cargas académicas y distribución de dificultad recorriendo el vector una sola vez.
- Traducción inmediata a formato legible
- La decodificación a una tabla de semestres es directa: agrupar por el valor del gen.

## Estructuras:

### Materia: 
- id : int / String
- name : String
- credits : int (o float)
- difficulty : float (ej. 1..5)
- prerequisites : List<id>
- corequisites : List<id> (opcional)
- tags : Set<String> (lab, proyecto, teoría)

## Program / Constraints
- maxSemesters (M)
- minCreditsPerSemester, maxCreditsPerSemester
- targetCredits
- targetDifficultyPerSemester
- maxCoursesPerSemester (opcional)
- prerequisiteRules (pueden soportar AND/OR si es necesario)

## Relations / Preferencias
- mustFollowPairs: List<(A,B, min_gap, ideal_gap_weight)>
- antiPairs: List<(A,B)> (no coincidir)
- groupedCourses: List<Group{members, preferTogetherDistance}>

## Hard constraints (reparar/invalidate)
- Prerrequisitos (A antes que B).
- Valor de semestre dentro de 1..M.
- Materia ofrecida sólo en semestres válidos.
- (Opcional) Créditos por semestre estrictos.

## Soft constraints (penalización)
- Balance de créditos por semestre.
- Balance de dificultad por semestre.
- Separación de materias relacionadas.
- Minimizar semestres usados.
- Evitar demasiadas materias difíciles juntas.

## Función de aptitud (fitness / cost)
Definir un cost(solution) como combinación ponderada de componentes, luego convertir a fitness:

### Ejemplo:
fitness = 1 / (1 + cost)

## Parámetros sugeridos (variables)

penalizacionPrerrequisitos:
- Número de prerrequisitos violados, considerando que penalizacionPrerrequisitos = count(semester(B) ≤ semester(A)) para cada (A → B).

penalizacionCreditos:
- Desviación promedio de créditos por semestre respecto al objetivo: penalizacionCreditos = average(|credits_s - targetCredits| / targetCredits).

penalizacionDificultad:
- Varianza o desviación estándar de dificultad entre semestres: penalizacionDificultad = stddev(dificultad_semestre).

penalizacionSeparacionMaterias:
- Penalización por distancia mayor a la ideal entre materias relacionadas: penalizacionSeparacionMaterias = average(min(1, |semester(A) - semester(B)| / idealGap)).

penalizacionDuracionPlan:
- Penaliza si el número de semestres usados excede el ideal: penalizacionDuracionPlan = max(0, (usedSemesters - idealSemesters) / (maxSemesters - idealSemesters)).

penalizacionConflictosCoreqAnti:
- Conteo de conflictos por materias que no deben estar juntas o deben coincidir y no lo hacen.

### Ejemplo de Cost:

- Idea: una suma ponderada, los diferentes parámetros en una suma ponderada, cada parámetro por su respectivo peso según el ajuste

costo = w_pr * penalizacionPrerrequisitos
      + w_cr * penalizacionCreditos
      + w_df * penalizacionDificultad
      + w_sp * penalizacionSeparacionMaterias
      + w_ns * penalizacionDuracionPlan
      + w_cp * penalizacionConflictosCoreqAnti

## Evaluacion del desempeño de un agente:

### Inicializar acumuladores
- Qué se hace: crear variables para acumular penalizaciones y/o beneficios (por ejemplo: penalización_total, beneficios_total) y cualquier métrica por semestre (créditos, dificultad).
- Por qué: centralizar las métricas permite combinar después todos los criterios en una única puntuación coherente.

### Decodificar el agente y agrupar por semestre
- Qué se hace: convertir el vector de asignaciones en un cronograma legible: para cada semestre reunir la lista de materias asignadas, y calcular totales por semestre (créditos sumados, suma de dificultades, número de materias).
- Por qué: las penalizaciones y comprobaciones (balance de créditos, dificultad, huecos, etc.) se aplican por semestre o comparando semestres, por lo que es necesario trabajar sobre la estructura agrupada.

### Evaluar cargas por semestre (créditos y dificultad)
- Qué se hace: para cada semestre comparar los créditos totales con el objetivo/min-max; comparar la dificultad acumulada con un objetivo o entre semestres. Si hay exceso o déficit, añadir una penalización proporcional.
- Por qué: evitar semestres sobrecargados (riesgo de abandono) o demasiado livianos (ineficiencia). Penalizar proporcionalmente facilita que el algoritmo busque soluciones balanceadas en vez de imponer reglas absolutas que podrían bloquear buenas soluciones.

### Verificar prerrequisitos obligatorios
- Qué se hace: para cada relación de prerrequisito (A → B) comprobar que la materia A esté en un semestre anterior al de B. Si no se cumple, sumar una penalización fuerte (o marcar el individuo como inválido si se desea tratar como hard constraint).
- Por qué: los prereqs son reglas estructurales del plan de estudios; su incumplimiento produce cronogramas no viables. Aplicar una penalización alta (o reparación) asegura que las soluciones finalistas respeten la secuencia académica necesaria.

### Evaluar componentes sugeridos (pares preferentes)
- Qué se hace: para cada par de materias que idealmente deben estar cercanas (p. ej. A seguido de B), medir la distancia en semestres entre A y B. Si la distancia supera un umbral recomendado, aplicar una penalización creciente según cuánto supere ese umbral.
- Por qué: estas relaciones no son obligatorias pero sí pedagógicamente deseables. Penalizarlas suavemente guía al AG hacia cronogramas más coherentes sin forzar restricciones rígidas.

### Penalizar huecos y dispersión innecesaria
- Qué se hace: detectar semestres vacíos entre semestres con materias y sumar una penalización por “huecos intermedios”. Detectar secuencias que han sido fragmentadas excesivamente (por ejemplo, materias estrechamente relacionadas separadas por muchos semestres) y añadir una penalización adicional.
- Por qué: los huecos intermedios y las dispersiónes grandes suelen producir planes dispersos y poco prácticos; penalizarlos mejora la usabilidad del cronograma final.

### Otras penalizaciones y chequeos (conflictos, ofertas)
- Qué se hace: aplicar penalizaciones por conflictos de corequisitos o por materias colocadas en semestres donde no se ofrecen. Sumar penalizaciones por reglas adicionales (p. ej. límite de materias por semestre si existe).
- Por qué: garantizar que el cronograma respete tanto reglas formales (oferta) como restricciones operativas (máximo de materias) mejora su viabilidad operativa.

### Normalizar, ponderar y combinar en la puntuación final
- Qué se hace: normalizar cada componente (por ejemplo, convertir cada tipo de penalización a un rango comparable), aplicar los pesos definidos para cada criterio y sumar para obtener un coste total. A partir de ese coste se obtiene el fitness (por ejemplo, fitness = 1 / (1 + coste) o fitness = beneficios  penalizaciones).
- Por qué: normalización y ponderación permiten combinar criterios heterogéneos (créditos, distancia, número de violaciones) en una sola medida de calidad; la forma final (inversión o resta) depende de si el AG trabaja con maximización o minimización.

### Resultado de la evaluación
Qué se devuelve: para el individuo evaluado conviene retornar al menos:
- El fitness (valor escalar).
- El cronograma decodificado (lista de materias por semestre) para uso posterior o visualización.
- Un detalle de métricas (penalizaciones por tipo, créditos por semestre, número de violaciones) para diagnóstico.
Por qué: disponer de métricas desagregadas ayuda a ajustar pesos, depurar la función de costo y explicar por qué una solución fue buena o mala.
