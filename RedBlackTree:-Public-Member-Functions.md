# [RedBlackTree](/cocochran/Red-Black-Tree/wiki/RedBlackTree)
## `Node<T>* find(T data)`

### _Returns the node in the tree that holds data, or nullptr if there is none._

**data**: Data to search for.

Worst case time-complexity: **Θ(log n)**, where n is the number of nodes in the tree.

This is because it calls find(Node<T>*, T) on the root, which takes Θ(log n).

***
## `std::vector<T> getVector()`

### _Returns a vector with the data of each node in the tree, in ascending order._

Worst case time-complexity: **Θ(n)**, where n is the number of nodes in the tree.

This is because it calls inorder on the root, which takes Θ(n).

***
## `int height()`

### _Returns the height of the tree, counted in nodes. An empty tree or a tree with a single node returns 0._

Worst case time-complexity: **Θ(n)**, where n is the number of nodes in the tree.

This is because it calls subtreeHeight on the root, which takes Θ(n).

***
## `void insert(T data)`

### _Creates a new node holding data and inserts it into the tree. Does nothing if data is already in the tree._

**data**: Data to insert.

Worst case time-complexity: **Θ(log n)**, where n is the number of nodes in the tree.

This is because it allocates a node in constant time, then calls insert(Node<T>*), which takes Θ(log n).

This is an equivalent performance to an AVL Tree.

***
## `RedBlackTree()`

### _Empty constructor._

Worst case time-complexity: **Θ(1)**

This is because it only initializes the member variables.

***
## `RedBlackTree(const RedBlackTree& copy)`

### _Copy constructor. Performs a deep copy so the two trees share no nodes._

**copy**: Tree to copy.

Worst case time-complexity: **Θ(n)**, where n is the number of nodes in copy.

This is because it calls copySubtree on the root of copy, which takes Θ(n).

***
## `RedBlackTree(Node<T>* r)`

### _Constructor, using an existing node as the root. The root is recolored black, as required by red-black tree rules._

**r**: Node to use as the root.

Worst case time-complexity: **Θ(n)**, where n is the number of nodes in the subtree rooted at r.

This is because it calls countNodes on r, which takes Θ(n).

***
## `RedBlackTree(T data)`

### _Constructor, creating a black root node from the provided data._

**data**: Data of the root node.

Worst case time-complexity: **Θ(1)**

This is because it allocates a single node and initializes the member variables.

***
## `~RedBlackTree()`

### _Destructor. Frees every node in the tree._

Worst case time-complexity: **Θ(n log n)**, where n is the number of nodes in the tree.

This is because it calls remove(Node<T>*&) on a child of the root until only the root is left, and each call takes Θ(log n).

***
## `void remove(T data)`

### _Removes the node holding data from the tree. Does nothing if data is not in the tree._

**data**: Data to remove.

Worst case time-complexity: **Θ(log n)**, where n is the number of nodes in the tree.

This is because find and remove(Node<T>*&) each take Θ(log n).

This is an equivalent performance to an AVL Tree.

***
## `int size()`

### _Returns the number of nodes in the tree._

Worst case time-complexity: **Θ(1)**

This is because it returns numberOfNodes.
