# Proyecto:
## Generacion de Cronogramas Universitarios usando Algoritmos Genéticos

---

## Objetivo:
Diseñar un sistema que genere cronogramas óptimos de materias distribuidas en semestres, utilizando un algoritmo genético (AG).
El sistema buscará un balance entre carga académica, dificultad, requisitos previos y secuencia lógica de las asignaturas.

---

## Representacion de una solución: Agente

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

## Parámetros sugeridos
- Pr_score — Prerrequisitos violados (usar gaps).
- Cr_score — Desviación de créditos por semestre.
- Df_score — Varianza / desviación de dificultad entre semestres.
- Sp_score — Separación de materias relacionadas respecto a ideal_gap.
- Ns_score — Número de semestres usados vs ideal.
- Cp_score — Conflictos de coreq / antiPairs.

### Ejemplo de Cost:

- Idea: una suma ponderada, los diferentes parámetros en una suma ponderada, cada parámetro por su respectivo peso según el ajuste

cost = w_prereq * Pr_score
     + w_credits * Cr_score
     + w_difficulty * Df_score
     + w_sep * Sp_score
     + w_semesters * Ns_score
     + w_conflicts * Cp_score
