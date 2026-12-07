# Árboles Binarios de Búsqueda (BST) - Ejercicios de HackerRank

Soluciones en **Python 3** a dos ejercicios clásicos de HackerRank sobre árboles binarios de búsqueda:

| Archivo | Ejercicio | Qué hace |
|---|---|---|
| `BST_solution.py` | Binary Search Tree: Insertion | Inserta valores en un BST y muestra el recorrido **preorden** para verificar el resultado |
| `PostOrdersolution.py` | Tree: Postorder Traversal | Construye un BST con los valores dados e imprime el recorrido **postorden** |

---

## Requisitos

- Python 3.6 o superior
- No se necesitan librerías externas

Verifica tu versión con:

```bash
python --version
```

---

## Cómo ejecutar los programas

Desde la carpeta donde están los archivos:

```bash
python BST_solution.py
python PostOrder_solution_1.py
```

> En Linux/macOS puede que debas usar `python3` en lugar de `python`.

Ambos programas leen la entrada por teclado (`stdin`) con este formato:

```
N
v1 v2 v3 ... vN
```

- **Línea 1:** `N`, la cantidad de valores a insertar.
- **Línea 2:** los `N` valores enteros separados por espacios.

Los valores se insertan **en el orden dado**, empezando por el primero que será la raíz.

### Usando archivos de entrada (opcional)

Si no quieres escribir la entrada cada vez, guárdala en un archivo y redirígela:

```bash
echo "6
1 2 5 3 6 4" > entrada.txt

python solution_1.py < entrada.txt
```

---

## Ejercicio 1: Inserción en un BST (`BST_solution.py`)

### Enunciado

Dado un puntero a la raíz de un árbol binario de búsqueda y un valor, se debe insertar el valor en su posición correcta y devolver la raíz del árbol actualizado.

- Restricción: el árbol tiene como máximo **500 nodos**.

### Cómo funciona

La clase `BinarySearchTree` tiene el método `insert(val)`, que de forma **iterativa**:

1. Si el árbol está vacío, el valor se convierte en la raíz.
2. Si `val` es menor que el nodo actual, baja por la izquierda.
3. Si `val` es mayor, baja por la derecha.
4. Cuando encuentra un hueco (`None`), crea ahí el nuevo nodo.
5. Si el valor ya existe, no se inserta (no hay duplicados).

Para poder comprobar el resultado, el programa imprime el árbol final con la función `preOrder` (raíz, izquierda, derecha).

### Ejemplo (el de HackerRank)

Árbol inicial:

```
        4
       / \
      2   7
     / \
    1   3
```

Valor a insertar: `6`

Resultado esperado:

```
        4
       / \
      2   7
     / \ /
    1  3 6
```

**Entrada** (se ingresan los valores del árbol inicial seguidos del nuevo valor, en orden de inserción):

```
6
4 2 7 1 3 6
```

**Salida** (recorrido preorden):

```
4 2 1 3 7 6
```

---

## Ejercicio 2: Recorrido postorden (`PostOrder_solution_1.py`)

### Enunciado

Completar la función `postOrder`, que recibe la raíz de un árbol binario e imprime los valores de su recorrido en **postorden** en una sola línea, separados por espacios.

- Restricción: `1 ≤ nodos ≤ 500`.

### Cómo funciona

El programa primero construye el árbol con el método `create(val)` (misma lógica de inserción de un BST) y luego llama a `postOrder(root)`, que es recursiva:

1. Recorre el subárbol **izquierdo**.
2. Recorre el subárbol **derecho**.
3. Imprime el valor de la **raíz**.

### Ejemplo (el de HackerRank)

Árbol:

```
  1
   \
    2
     \
      5
     / \
    3   6
     \
      4
```

**Entrada:**

```
6
1 2 5 3 6 4
```

**Salida:**

```
4 3 6 5 2 1
```

---

## Estructura de los programas

Ambos archivos comparten la misma base:

```
Node                  -> nodo con info, left, right y level
BinarySearchTree      -> árbol con la raíz (root) y su método de inserción
preOrder / postOrder  -> funciones de recorrido
```

### Complejidad

| Operación | Promedio | Peor caso (árbol degenerado) |
|---|---|---|
| Inserción de un valor | O(log n) | O(n) |
| Recorrido (pre/postorden) | O(n) | O(n) |

> El caso del ejemplo del ejercicio 2 es el peor caso de inserción, porque los valores `1 2 5 ...` están casi ordenados y el árbol crece hacia la derecha.

---

## Notas

- Los valores duplicados se ignoran.
- En HackerRank solo se completa la función pedida (`insert` o `postOrder`); el código que lee la entrada y arma el árbol ya viene incluido en la plataforma.
- Si quieres probar con tus propios datos, solo cambia la segunda línea de la entrada manteniendo `N` igual a la cantidad de valores.
