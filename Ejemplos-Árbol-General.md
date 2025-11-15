### Creación de Árbol General

```java
// Crear estructura familiar
BinaryTreeNode<String> abuelo = new BinaryTreeNode<>("Abuelo");
GeneralTree<String> arbolFamiliar = new GeneralTree<>(abuelo);

// Agregar hijos
BinaryTreeNode<String> padre = new BinaryTreeNode<>("Padre");
BinaryTreeNode<String> tio = new BinaryTreeNode<>("Tío");

arbolFamiliar.insertNode(padre, abuelo);
arbolFamiliar.insertNode(tio, abuelo);

// Agregar nietos
BinaryTreeNode<String> hijo1 = new BinaryTreeNode<>("Hijo 1");
BinaryTreeNode<String> hijo2 = new BinaryTreeNode<>("Hijo 2");
BinaryTreeNode<String> primo = new BinaryTreeNode<>("Primo");

arbolFamiliar.insertNode(hijo1, padre);
arbolFamiliar.insertNode(hijo2, padre);
arbolFamiliar.insertNode(primo, tio);
```

### Operaciones con Nodos

```java
// Obtener hijos de un nodo
List<BinaryTreeNode<String>> hijosDelPadre = arbolFamiliar.getSons(padre);
for (BinaryTreeNode<String> hijo : hijosDelPadre) {
    System.out.println("Hijo: " + hijo.getInfo());
}

// Obtener información de los hijos
List<String> infoHijos = arbolFamiliar.getSonsInfo(padre);

// Verificar si es hoja
boolean esHoja = arbolFamiliar.nodeIsLeaf(hijo1);
System.out.println("Es hoja: " + esHoja);
```

### Recorridos Especializados

```java
// Recorrido en anchura con niveles
System.out.println("Recorrido por niveles:");
InBreadthIteratorWithLevels<String> porNiveles = 
    arbolFamiliar.inBreadthIteratorWithLevels();
while (porNiveles.hasNext()) {
    BreadthNode<String> nodoNivel = porNiveles.nextNodeWithLevel();
    System.out.println("Nivel " + nodoNivel.getLevel() + 
                      ": " + nodoNivel.getInfo());
}

// Recorrido en profundidad
System.out.println("Recorrido en profundidad:");
InDepthIterator<String> profundidad = arbolFamiliar.inDepthIterator();
while (profundidad.hasNext()) {
    System.out.println(profundidad.nextNode().getInfo());
}
```

### Gestión de la Estructura

```java
// Insertar como primer hijo
BinaryTreeNode<String> nuevoPrimerHijo = new BinaryTreeNode<>("Nuevo Primer Hijo");
arbolFamiliar.insertAsFirstSon(nuevoPrimerHijo, padre);

// Eliminar nodo
String infoEliminada = arbolFamiliar.deleteNode(hijo2);
System.out.println("Eliminado: " + infoEliminada);

// Calcular métricas
System.out.println("Grado del abuelo: " + arbolFamiliar.nodeDegree(abuelo));
System.out.println("Nivel del primo: " + arbolFamiliar.nodeLevel(primo));
```