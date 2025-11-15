### Introducción
La clase `GeneralTree` implementa un árbol general (sub-árbol con muchos sub-árboles).

```mermaid
flowchart TB
    AG1["María"] --> AG2["Carlos"] & AG3["Lucía"] & AG4["Pedro"] & AG5["Sofía"]
    AG2 --> AG6["Ana"] & AG7["Javier"]

     AG1:::Pine
     AG2:::Aqua
     AG3:::Aqua
     AG4:::Aqua
     AG5:::Aqua
     AG6:::Peach
     AG7:::Peach
    classDef Pine stroke-width:1px, stroke-dasharray:none, stroke:#254336, fill:#27654A, color:#FFFFFF
    classDef Aqua stroke-width:1px, stroke-dasharray:none, stroke:#46EDC8, fill:#DEFFF8, color:#378E7A
    classDef Peach stroke-width:1px, stroke-dasharray:none, stroke:#FBB35A, fill:#FFEFDB, color:#8F632D



```

> [!note]
> Utiliza internamente una representación binaria donde el primer hijo se almacena en el hijo izquierdo y los hermanos en el hijo derecho.

```mermaid
---
config:
  layout: fixed
---
flowchart TB
    n1["Maria"] -- hijo --> n2["Carlos"]
    n1 --> n3[" "]
    n2 -- hijo --> n4["Ana"]
    n2 L_n2_n5_0@-- hermano --> n5["Lucia"]
    n4 -- hijo --> n7[" "]
    n4 -- hermano --> n8["Javier"]
    n5 -- hijo --> n9[" "]
    n5 -- hermano --> n10["Pedro"]
    n10 -- hijo --> n11[" "]
    n10 -- hermano --> n12["Sofia"]
    n12 --> n13[" "] & n14[" "]
    n1@{ shape: rect}
     n1:::Pine
     n2:::Aqua
     n4:::Peach
     n5:::Aqua
     n8:::Peach
     n10:::Aqua
     n12:::Aqua
    classDef Aqua stroke-width:1px, stroke-dasharray:none, stroke:#46EDC8, fill:#DEFFF8, color:#378E7A
    classDef Peach stroke-width:1px, stroke-dasharray:none, stroke:#FBB35A, fill:#FFEFDB, color:#8F632D
    classDef Pine stroke-width:1px, stroke-dasharray:none, stroke:#254336, fill:#27654A, color:#FFFFFF
    L_n2_n5_0@{ curve: linear, animation: none }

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
