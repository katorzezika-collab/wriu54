from typing import List, Tuple

def quicksort_inplace(arr: List[int]) -> List[int]:
    """Quicksort in-place com particionamento de Lomuto."""
    copia = list(arr)
    
    def _partition(lista: List[int], low: int, high: int) -> int:
        pivot = lista[high]
        i = low - 1
        for j in range(low, high):
            if lista[j] <= pivot:
                i += 1
                lista[i], lista[j] = lista[j], lista[i]
        lista[i + 1], lista[high] = lista[high], lista[i + 1]
        return i + 1

    def _quick(lista: List[int], low: int, high: int):
        if low < high:
            pi = _partition(lista, low, high)
            _quick(lista, low, pi - 1)
            _quick(lista, pi + 1, high)

    _quick(copia, 0, len(copia) - 1)
    return copia

def busca_binaria(arr: List[int], alvo: int) -> Tuple[int, int]:
    """Retorna o índice e a quantidade de comparações realizadas."""
    esq, dir = 0, len(arr) - 1
    comparacoes = 0
    while esq <= dir:
        comparacoes += 1
        meio = (esq + dir) // 2
        if arr[meio] == alvo:
            return meio, comparacoes
        elif arr[meio] < alvo:
            esq = meio + 1
        else:
            dir = meio - 1
    return -1, comparacoes

if __name__ == "__main__":
    teste = [64, 34, 25, 12, 22, 11, 90, 42, 8]
    ordenado = quicksort_inplace(teste)
    print(f"Array Original:  {teste}")
    print(f"Array Ordenado:  {ordenado}")
    
    idx, comps = busca_binaria(ordenado, 25)
    print(f"Busca pelo 25:   Índice {idx} encontrado em apenas {comps} comparações.")
