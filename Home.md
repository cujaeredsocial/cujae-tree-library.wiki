# Cujae Tree Library

### Introducción
El paquete `cu.edu.cujae.ceis.tree` proporciona implementaciones de estructuras de datos de árboles en Java. Esta documentación cubre las clases base y conceptos fundamentales.

### Clase Tree (Abstracta)

`public abstract class Tree<E>`

Clase abstracta que define la estructura base para todos los tipos de árboles en el paquete.

#### `public Tree()`
Constructor que inicializa un árbol vacío.

#### `public Tree(TreeNode<E> root)`
Constructor que inicializa un árbol con un nodo raíz específico.

**Parámetros:**
- `root` - Nodo que se establecerá como raíz del árbol

#### `public TreeNode<E> getRoot()`
Devuelve el nodo raíz del árbol.

**Retorna:**
- Nodo raíz o `null` si el árbol está vacío

#### `public void setRoot(TreeNode<E> root)`
Establece el nodo raíz del árbol.

**Parámetros:**
- `root` - Nuevo nodo raíz

#### `public boolean isEmpty()`
Verifica si el árbol no contiene nodos.

**Retorna:**
- `true` si el árbol está vacío, `false` en caso contrario

#### `public abstract int totalNodes()`
Calcula el número total de nodos en el árbol.

**Retorna:**
- Cantidad total de nodos

#### `public abstract List<TreeNode<E>> getLeaves()`
Obtiene todos los nodos hoja del árbol.

**Retorna:**
- Lista de nodos hoja

#### `public abstract int nodeLevel(TreeNode<E> node)`
Calcula el nivel de un nodo específico en el árbol.

**Parámetros:**
- `node` - Nodo cuyo nivel se desea calcular

**Retorna:**
- Nivel del nodo o -1 si no se encuentra

#### `public abstract int treeLevel()`
Calcula el nivel máximo del árbol.

**Retorna:**
- Nivel máximo del árbol

#### `public abstract int treeHeight()`
Calcula la altura del árbol.

**Retorna:**
- Altura del árbol

#### `public abstract boolean nodeIsLeaf(TreeNode<E> node)`
Verifica si un nodo es hoja.

**Parámetros:**
- `node` - Nodo a verificar

**Retorna:**
- `true` si el nodo es hoja, `false` en caso contrario

#### `public abstract int nodeDegree(TreeNode<E> node)`
Calcula el grado (número de hijos) de un nodo.

**Parámetros:**
- `node` - Nodo cuyo grado se desea calcular

**Retorna:**
- Grado del nodo

#### `public abstract E deleteNode(BinaryTreeNode<E> node)`
Elimina un nodo del árbol.

**Parámetros:**
- `node` - Nodo a eliminar

**Retorna:**
- Información contenida en el nodo eliminado

### Clase TreeNode (Abstracta)

`public abstract class TreeNode<E>`

Clase abstracta que representa un nodo en el árbol.

#### `public TreeNode()`
Constructor que crea un nodo sin información.

#### `public TreeNode(E info)`
Constructor que crea un nodo con información específica.

**Parámetros:**
- `info` - Información a almacenar en el nodo

