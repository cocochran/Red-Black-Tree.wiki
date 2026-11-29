# [RedBlackTree](/cocochran/Red-Black-Tree/wiki/RedBlackTree)
## `static Node<T>* copySubtree(const Node<T>* source, Node<T>* parent)`


### _Recursively deep-copies a subtree, preserving colors and wiring parent pointers._



**source**: Root of the subtree.

**parent**: Parent of the root of the subtree.





Worst case time-complexity: **Θ(n)**, where n is the number of nodes in the subtree. 

This is because it will recurse over every node, performing constant time operations.  














## `static int countNodes(const Node<T>*)`

Counts the nodes in a subtree.

Worst case time-complexity: **Θ(n)**, where n is the number of nodes in the subtree. As it will recurse over every node, performing constant time operations.  

## `Node* sibling() const`
Returns the other child of this node's parent, or [nullptr](https://en.cppreference.com/cpp/language/nullptr) if there is none.

Worst case time-complexity: Θ(1) 