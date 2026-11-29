# [Node](/cocochran/Red-Black-Tree/wiki/Node)
## `Node(const T& x, Color c = RED)`

### _Initializes a new node.  Upon initialization, data is defined as **x**, left and right children are defined as nullptrs, the parent is also defined as a nullptr.  New nodes default to RED to maintain Red-Black Tree conditions._

Worst case time-complexity: Θ(1) 

***
## `Node* uncle() const`
### _Returns the parent's sibling, or nullptr if there is no grandparent._

Worst case time-complexity: Θ(1) 

***
## `Node* sibling() const`
### _Returns the other child of this node's parent, or nullptr if there is none._

Worst case time-complexity: Θ(1) 