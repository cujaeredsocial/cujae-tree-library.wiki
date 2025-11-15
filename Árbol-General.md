### Introducción
La clase `GeneralTree` implementa un árbol general (sub-árbol con muchos sub-árboles).

```mermaid
graph
        AG1[María] --> AG2[Carlos]
        AG1[María] --> AG3[Lucía]
        AG1[María] --> AG4[Pedro]
        AG1[María] --> AG5[Sofía]
        AG2[Carlos] --> AG6[Ana]
        AG2[Carlos] --> AG7[Javier]
```

> [!note]
> Utiliza internamente una representación binaria donde el primer hijo se almacena en el hijo izquierdo y los hermanos en el hijo derecho.

```mermaid
graph
        AB1[María] --> AB2[Carlos]
        AB1 -->  AB_null99[ ]
        AB2[Carlos] --> AB3[Lucía]
        
        AB3[Lucía] --> AB_null1[ ]
        AB3[Lucía] --> AB4[Pedro]
        AB4[Pedro] --> AB_null2[ ]
        AB4[Pedro] --> AB5[Sofía]
        AB5[Sofía] --> AB_null3[ ]
        AB5[Sofía] --> AB_null4[ ]
        AB6[Ana] --> AB_null5[ ]
        AB6[Ana] --> AB7[Javier]
        AB7[Javier] --> AB_null6[ ]
        AB7[Javier] --> AB_null7[ ]
```

### Clase GeneralTree

`public class GeneralTree<E> extends Tree<E>`

#### `public GeneralTree()`
Constructor de árbol general vacío.

#### `public GeneralTree(BinaryTreeNode<E> root)`
Constructor con nodo raíz específico.

#### `public int totalNodes()`
Calcula el número total de nodos.

#### `public E deleteNode(BinaryTreeNode<E> node)`
Elimina un nodo del árbol general.

#### `public BinaryTreeNode<E> getFather(BinaryTreeNode<E> node)`
Encuentra el padre de un nodo.

#### `public List<TreeNode<E>> getLeaves()`
Obtiene nodos hoja del árbol general.

#### `public List<BinaryTreeNode<E>> getSons(BinaryTreeNode<E> node)`
Obtiene todos los hijos de un nodo.

#### `public List<E> getSonsInfo(BinaryTreeNode<E> node)`
Obtiene la información de todos los hijos de un nodo.

#### `public boolean insertNode(BinaryTreeNode<E> node, BinaryTreeNode<E> father)`
Inserta un nodo como hijo de un padre específico.

#### `public boolean insertAsFirstSon(BinaryTreeNode<E> node, BinaryTreeNode<E> father)`
Inserta un nodo como primer hijo de un padre.

#### `public int nodeLevel(TreeNode<E> node)`
Calcula el nivel de un nodo.

#### `public int treeLevel()`
Calcula el nivel del árbol.

#### `public boolean nodeIsLeaf(TreeNode<E> node)`
Verifica si un nodo es hoja.

#### `public int nodeDegree(TreeNode<E> node)`
Calcula el grado de un nodo.

#### `public InDepthIterator<E> inDepthIterator()`
Iterador para recorrido en profundidad.

#### `public InBreadthIterator<E> inBreadthIterator()`
Iterador para recorrido en anchura.

#### `public InBreadthIteratorWithLevels<E> inBreadthIteratorWithLevels()`
Iterador para recorrido en anchura con información de niveles.
