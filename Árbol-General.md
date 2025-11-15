### Introducción
La clase `GeneralTree` implementa un árbol general utilizando una representación binaria donde el primer hijo se almacena en el hijo izquierdo y los hermanos en el hijo derecho.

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
