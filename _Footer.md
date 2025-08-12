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
Materia 0 → Semestre 1

Materia 1 → Semestre 1

Materia 2 → Semestre 2

Materia 3 → Semestre 2

Materia 4 → Semestre 3

Materia 5 → Semestre 4

Materia 6 → Semestre 4

Materia 7 → Semestre 5

Materia 8 → Semestre 6

Materia 9 → Semestre 6

