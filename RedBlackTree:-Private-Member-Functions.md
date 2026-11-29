# [RedBlackTree](/cocochran/Red-Black-Tree/wiki/RedBlackTree)
## `static Node<T>* copySubtree(const Node<T>* source, Node<T>* parent)`


### _Recursively deep-copies a subtree, preserving colors and wiring parent pointers._

**source**: Root of the subtree.

**parent**: Parent of the root of the subtree.

Worst case time-complexity: **Θ(n)**, where n is the number of nodes in the subtree. 

This is because it will recurse over every node, performing constant time operations.  

***
## `static int countNodes(const Node<T>*)`

Counts the nodes in a subtree.

Worst case time-complexity: **Θ(n)**, where n is the number of nodes in the subtree. 

This is because it will recurse over every node, performing constant time operations.  

***
## `Node<T>* find(Node<T>* root, T data)`

### _Recursively performs a binary search for data in a subtree, returning the node that holds it, or nullptr if there is none._

**root**: Root of the subtree.

**data**: Data to search for.

Worst case time-complexity: **Θ(log n)**, where n is the number of nodes in the subtree.

This is because it follows a single path from the root of the subtree down, and the height of a red-black tree is at most 2log₂(n+1).

***
## `Node<T>* getSuccessor(Node<T>* curr)`

### _Returns the leftmost node of curr's right subtree (its in-order successor), or nullptr if curr has no right child._

**curr**: Node to find the successor of.

Worst case time-complexity: **Θ(log n)**, where n is the number of nodes in the tree.

This is because it follows a single path down the tree, and the height of a red-black tree is at most 2log₂(n+1).

***
## `void inorder(Node<T>* node, std::vector<T>& out) const`

### _Recursively appends the data of each node in a subtree to out, in ascending order._

**node**: Root of the subtree.

**out**: Vector the data is appended to.

Worst case time-complexity: **Θ(n)**, where n is the number of nodes in the subtree.

This is because it will recurse over every node, performing amortized constant time operations.

***
## `int insert(Node<T>* root, Node<T>* node)`

### _Walks down from root to find the insertion spot, links node in, then restores red-black properties. Returns -1 if a node with the same data is already in the tree, otherwise 0._

**root**: Root of the tree.

**node**: Node to insert.

Worst case time-complexity: **Θ(log n)**, where n is the number of nodes in the tree.

This is because the duplicate check (find), the walk down to the insertion spot, and insertFixup each take Θ(log n).

***
## `void insert(Node<T>* node)`

### _Inserts an already created node with a particular address, resetting its children and coloring it RED. The tree takes ownership of the node, so it must be heap-allocated._

**node**: Node to insert.

Worst case time-complexity: **Θ(log n)**, where n is the number of nodes in the tree.

This is because it performs constant time operations, then calls insert(Node<T>*, Node<T>*), which takes Θ(log n).

***
## `void insertFixup(Node<T>* node)`

### _Restores red-black properties after inserting a RED node. A nullptr uncle counts as BLACK._

**node**: Node that was inserted.

Worst case time-complexity: **Θ(log n)**, where n is the number of nodes in the tree.

This is because each recoloring moves node up two levels, and the rotation cases perform at most two rotations before ending the loop.

***
## `void leftRotate(Node<T>*& x)`

### _Rotates the subtree rooted at x to the left, making x's right child the new root of the subtree. Does nothing if x or its right child is nullptr._

**x**: Root of the subtree.

Worst case time-complexity: **Θ(1)**

This is because it performs a constant number of pointer updates.

***
## `int remove(Node<T>*& node)`

### _Removes node from the tree, frees it, and sets node to nullptr. Returns -1 if node is nullptr, otherwise 0._

**node**: Node to remove. Its address must be the address of the node in the tree.

Worst case time-complexity: **Θ(log n)**, where n is the number of nodes in the tree.

This is because getSuccessor and removeFixup each take Θ(log n), and everything else is constant time operations.

***
## `void removeFixup(Node<T>* x, Node<T>* parent)`

### _Restores red-black properties after removing a BLACK node._

**x**: Node that moved into the removed node's spot (may be nullptr).

**parent**: Parent of x.

Worst case time-complexity: **Θ(log n)**, where n is the number of nodes in the tree.

This is because each recursive call either moves up one level or ends after at most two rotations. The one exception, the RED sibling case, recurses at the same level, but the call it makes always ends without recursing further.

***
## `void rightRotate(Node<T>*& x)`

### _Rotates the subtree rooted at x to the right, making x's left child the new root of the subtree. Does nothing if x or its left child is nullptr._

**x**: Root of the subtree.

Worst case time-complexity: **Θ(1)**

This is because it performs a constant number of pointer updates.

***
## `static int subtreeHeight(const Node<T>* node)`

### _Height of a subtree, counted in nodes (empty = 0, single node = 1)._

**node**: Root of the subtree.

Worst case time-complexity: **Θ(n)**, where n is the number of nodes in the subtree.

This is because it will recurse over every node, performing constant time operations.
