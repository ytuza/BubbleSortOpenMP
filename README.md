# BubbleSortOpenMP

Comparación de dos implementaciones en C del ordenamiento par-impar con OpenMP. En fases alternas se comparan e intercambian pares de posiciones vecinas. Las dos versiones usan las mismas fases y se diferencian en cuándo abren la región paralela.

| Implementación | Región paralela |
| --- | --- |
| [omp_odd_even1.c](omp_odd_even1.c) | Abre una región paralela en cada fase. |
| [omp_odd_even2.c](omp_odd_even2.c) | Mantiene una región paralela durante todas las fases. |

## Compilar y comparar

Con GCC y OpenMP, ejecuta desde la raíz del repositorio:

```bash
gcc -O2 -fopenmp omp_odd_even1.c -o omp_odd_even1
gcc -O2 -fopenmp omp_odd_even2.c -o omp_odd_even2
./omp_odd_even1 4 10000 g
./omp_odd_even2 4 10000 g
```

Los argumentos indican el número de hilos, el tamaño de la lista y el modo de entrada. Usa `g` para generar enteros o `i` para leerlos de la entrada estándar. Cada ejecución imprime el tiempo de ordenamiento en milisegundos. [omp.sh](omp.sh) recorre varios números de hilos con 10 000 elementos.

Para comparar las dos versiones con la misma entrada, guarda una lista en un archivo y pásala a ambos ejecutables en modo `i`. El [informe original](OpenMP_1.pdf) acompaña la práctica.
