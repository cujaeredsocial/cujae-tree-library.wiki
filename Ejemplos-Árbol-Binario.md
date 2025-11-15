### Creación Básica de Árbol Binario

```java
// Crear nodos
BinaryTreeNode<String> raiz = new BinaryTreeNode<>("Raíz");
BinaryTreeNode<String> izquierdo = new BinaryTreeNode<>("Hijo Izquierdo");
BinaryTreeNode<String> derecho = new BinaryTreeNode<>("Hijo Derecho");

// Crear árbol
BinaryTree<String> arbol = new BinaryTree<>(raiz);

// Insertar hijos
arbol.insertNode(izquierdo, 'L', raiz);
arbol.insertNode(derecho, 'R', raiz);
```

### Recorridos Completos

```java
// Recorrido Pre-order
System.out.println("Pre-order:");
PreorderIterator<String> preOrder = arbol.preOrderIterator();
while (preOrder.hasNext()) {
    System.out.println(preOrder.nextNode().getInfo());
}

// Recorrido In-order  
System.out.println("In-order:");
SymmetricIterator<String> inOrder = arbol.symmetricIterator();
while (inOrder.hasNext()) {
    System.out.println(inOrder.next());
}

// Recorrido Post-order
System.out.println("Post-order:");
PosOrderIterator<String> postOrder = arbol.posOrderIterator();
while (postOrder.hasNext()) {
    System.out.println(postOrder.nextNode().getInfo());
}
```

### Operaciones Avanzadas

```java
// Obtener todas las hojas
List<TreeNode<String>> hojas = arbol.getLeaves();
for (TreeNode<String> hoja : hojas) {
    System.out.println("Hoja: " + hoja.getInfo());
}

// Obtener subárbol
BinaryTree<String> subArbol = arbol.getSubTree(izquierdo);

// Calcular características del árbol
System.out.println("Total nodos: " + arbol.totalNodes());
System.out.println("Altura: " + arbol.treeHeight());
System.out.println("Nivel del árbol: " + arbol.treeLevel());
```

### Representación Visual

```java
// Usar el método toString para representación visual
System.out.println(arbol.toString());
// Salida:
// Raíz
// ├── Hijo Izquierdo
// └── Hijo Derecho
```