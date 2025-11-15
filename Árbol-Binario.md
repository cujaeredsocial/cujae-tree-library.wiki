### Introducción
La clase `BinaryTree` implementa un árbol binario donde cada nodo puede tener hasta dos hijos (izquierdo y derecho).
> [[Ejemplos-Árbol-Binario]]

### Clase BinaryTree

`public class BinaryTree<E> extends Tree<E>`

#### `public BinaryTree()`
Constructor que crea un árbol binario vacío.

#### `public BinaryTree(TreeNode<E> root)`
Constructor que crea un árbol binario con un nodo raíz.

#### `public BinaryTree(BinaryTreeNode<E> root)`
Constructor que crea un árbol binario con un nodo binario como raíz.

#### `protected int level(BinaryTreeNode<E> cursor)`
Calcula recursivamente el nivel del subárbol comenzando desde un nodo específico.

#### `public int treeLevel()`
Implementación concreta que devuelve el nivel del árbol.

#### `public int nodeLevel(TreeNode<E> node)`
Calcula el nivel de un nodo específico.

#### `public E deleteNode(BinaryTreeNode<E> node)`
Elimina un nodo del árbol binario.

#### `private void deleteNotRoot(BinaryTreeNode<E> node, BinaryTreeNode<E> father)`
Método auxiliar para eliminar nodos que no son la raíz.

#### `public int nodeDegree(TreeNode<E> node)`
Calcula el grado de un nodo en árbol binario (0, 1 o 2).

#### `public BinaryTreeNode<E> getFather(BinaryTreeNode<E> node)`
Encuentra el padre de un nodo específico.

#### `public List<TreeNode<E>> getLeaves()`
Obtiene todos los nodos hoja del árbol binario.

#### `public List<BinaryTreeNode<E>> getSons(BinaryTreeNode<E> node)`
Obtiene los hijos directos de un nodo.

#### `public BinaryTree<E> getSubTree(BinaryTreeNode<E> node)`
Obtiene un subárbol que tiene como raíz el nodo especificado.

#### `public boolean insertNode(BinaryTreeNode<E> node, char type, BinaryTreeNode<E> father)`
Inserta un nodo en el árbol binario.

**Parámetros:**
- `node` - Nodo a insertar
- `type` - 'L' para hijo izquierdo, 'R' para hijo derecho
- `father` - Nodo padre

**Retorna:**
- `true` si la inserción fue exitosa

#### `public PreorderIterator<E> preOrderIterator()`
Crea un iterador para recorrido en pre-order.

#### `public SymmetricIterator<E> symmetricIterator()`
Crea un iterador para recorrido in-order.

#### `public PosOrderIterator<E> posOrderIterator()`
Crea un iterador para recorrido post-order.

### Clase BinaryTreeNode

`public class BinaryTreeNode<E> extends TreeNode<E>`

#### `public BinaryTreeNode()`
Constructor de nodo binario vacío.

#### `public BinaryTreeNode(E info)`
Constructor de nodo binario con información.

#### `public E getInfo()`
Obtiene la información del nodo.

#### `public void setInfo(E info)`
Establece la información del nodo.

#### `public BinaryTreeNode<E> getLeft()`
Obtiene el hijo izquierdo.

#### `public void setLeft(BinaryTreeNode<E> left)`
Establece el hijo izquierdo.

#### `public BinaryTreeNode<E> getRight()`
Obtiene el hijo derecho.

#### `public void setRight(BinaryTreeNode<E> right)`
Establece el hijo derecho.
