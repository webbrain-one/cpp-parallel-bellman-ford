

## Paralelización del algoritmo de Bellman-Ford con múltiples modelos de programación

El [algoritmo de Bellman-Ford](https://en.wikipedia.org/wiki/Bellman%E2%80%93Ford_algorithm) es útil para identificar oportunidades de arbitraje en los mercados de divisas. Con el objetivo de ganar velocidad, paralelicé el algoritmo de camino más corto utilizando programación de memoria distribuida (MPI), programación de memoria compartida (OpenMP) y programación para GPU (CUDA).

- [`bf-mpi.cpp`](bf-mpi.cpp) Bellman-Ford en MPI
- [`bf-omp.cpp`](bf-omp.cpp) Bellman-Ford en OpenMP
- [`bf-cuda.cu`](bf-cuda.cu) Bellman-Ford en CUDA
- [`genmat.cpp`](genmat.cpp) Un programa auxiliar para generar casos de prueba
