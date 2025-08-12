# Proyecto: Generación de cronogramas universtiarios con algoritmos genéticos

## Objetivo:
Diseñar un sistema que genere cronogramas óptimos de materias distribuidas en semestres, utilizando un algoritmo genético (AG).
El sistema buscará un balance entre carga académica, dificultad, requisitos previos y secuencia lógica de las asignaturas.

---

## Representacion de una solución: Agente

Cada agente o cromosoma representa todo un cronograma mediante un vector de enteros:
N = número total de materias.
M = número máximo de semestres posibles.
S[i] = k significa que la materia i se cursa en el semestre k.

