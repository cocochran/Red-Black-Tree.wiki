# [Node](/cocochran/Red-Black-Tree/wiki/Node)
## `Node(const T& x, Color c = RED)`

Initializes a new node.  Upon initialization, data is defined as **x**, left and right children are defined as [nullptrs](https://en.cppreference.com/cpp/language/nullptr), the parent is also defined as a nullptr.  New nodes default to RED to maintain Red-Black Tree conditions.

Worst case time-complexity: Θ(1) 

## `Node* uncle() const`
Returns the parent's sibling, or [nullptr](https://en.cppreference.com/cpp/language/nullptr) if there is no grandparent.

Worst case time-complexity: Θ(1) 

## `Node* sibling() const`
Returns the other child of this node's parent, or [nullptr](https://en.cppreference.com/cpp/language/nullptr) if there is none.

Worst case time-complexity: Θ(1) 