Iteradores

### Introducción
Los iteradores proporcionan diferentes estrategias para recorrer los árboles, implementando la interfaz `ITreeIterator`.

### Interfaz ITreeIterator

`public interface ITreeIterator<E> extends Iterator<E>`

#### `BinaryTreeNode<E> nextNode()`
Devuelve el siguiente nodo en la iteración.

### Iteradores para Árbol Binario

#### PreorderIterator
Recorrido pre-order (raíz, izquierdo, derecho)

```java
BinaryTree<String> tree = new BinaryTree<>();
// Configuración del árbol...
PreorderIterator<String> iterator = tree.preOrderIterator();
while (iterator.hasNext()) {
    BinaryTreeNode<String> node = iterator.nextNode();
    System.out.println("Nodo: " + node.getInfo());
    // Procesar nodo actual
}
```

#### SymmetricIterator
Recorrido in-order (izquierdo, raíz, derecho)

```java
BinaryTree<Integer> tree = new BinaryTree<>();
// Configuración del árbol...
SymmetricIterator<Integer> iterator = tree.symmetricIterator();
while (iterator.hasNext()) {
    Integer value = iterator.next();
    System.out.println("Valor: " + value);
    // Procesar valor en orden simétrico
}
```

#### PosOrderIterator
Recorrido post-order (izquierdo, derecho, raíz)

```java
BinaryTree<Double> tree = new BinaryTree<>();
// Configuración del árbol...
PosOrderIterator<Double> iterator = tree.posOrderIterator();
while (iterator.hasNext()) {
    BinaryTreeNode<Double> node = iterator.nextNode();
    System.out.println("Procesando: " + node.getInfo());
    // Útil para operaciones que requieren procesar hijos primero
}
```

### Iteradores para Árbol General

#### InDepthIterator
Recorrido en profundidad (equivalente a pre-order)

```java
GeneralTree<String> tree = new GeneralTree<>();
// Configuración del árbol...
InDepthIterator<String> iterator = tree.inDepthIterator();
while (iterator.hasNext()) {
    BinaryTreeNode<String> node = iterator.nextNode();
    System.out.println("Nodo en profundidad: " + node.getInfo());
}
```

#### InBreadthIterator
Recorrido en anchura (por niveles)

```java
GeneralTree<Integer> tree = new GeneralTree<>();
// Configuración del árbol...
InBreadthIterator<Integer> iterator = tree.inBreadthIterator();
while (iterator.hasNext()) {
    Integer value = iterator.next();
    System.out.println("Nivel actual - Valor: " + value);
}
```

#### InBreadthIteratorWithLevels
Recorrido en anchura con información de niveles

```java
GeneralTree<String> tree = new GeneralTree<>();
// Configuración del árbol...
InBreadthIteratorWithLevels<String> iterator = tree.inBreadthIteratorWithLevels();
while (iterator.hasNext()) {
    BreadthNode<String> nodeWithLevel = iterator.nextNodeWithLevel();
    System.out.println("Nivel " + nodeWithLevel.getLevel() + 
                      ": " + nodeWithLevel.getInfo());
}
```

### Clases de Soporte

#### StackNode
Ayuda en el recorrido iterativo manteniendo estado de los nodos.

#### BreadthNode
Encapsula un nodo con información de nivel para recorridos en anchura.
