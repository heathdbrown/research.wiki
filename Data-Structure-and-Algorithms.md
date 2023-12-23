# Data Structures
## Linear
### Arrays

### Hash Tables

### Linked Lists

### Stacks

### Queues

## non-linear

### Trees
- Trees are collection of Nodes 
- Nodes are connected via Edges
- Nodes contain data or a value
- Nodes may or may not have children

FreeCodeCamp terminology summary

- Root is the topmost node of the tree
- Edge is the link between two nodes
- Child is a node that has a parent node
- Parent is a node that has an edge to a child node
- Leaf is a node that does not have a child node in the tree
- Height is the length of the longest path to a leaf
- Depth is the length of the path to its root

#### Binary Trees
- Each node has at most two children
- left_child
- right_child
- and contains a value

Code example:

```python
class BinaryTree:
    def __init__(self, value):
        self.value = value
        self.left_child = None
        self.right_child = None

    def insert_left(self, value):
        if self.left_child == None:
            self.left_child = BinaryTree(value)
        else:
            new_node = BinaryTree(value)
            new_node.left_child = self.left_child
            self.left_child = new_node

    def insert_right(self, value):
        if self.right_child == None:
            self.right_child = BinaryTree(value)
        else:
            new_node = BinaryTree(value)
            new_node.right_child = self.right_child
            self.right_child = new_node
```

Tree Traversal
- Depth-First Search (DFS)
- Breadth-First Search (BFS)

### Graphs

# Algorithms

# Resources
- [Google - DSA](https://techdevguide.withgoogle.com/paths/data-structures-and-algorithms/)
- [Illinois - DSA](http://jeffe.cs.illinois.edu/teaching/algorithms/)
- [CrazyProgrammer - Trees](https://www.thecrazyprogrammer.com/2019/09/types-of-trees-in-data-structure.html)
- [Trees - FreeCodeCamp](https://www.freecodecamp.org/news/all-you-need-to-know-about-tree-data-structures-bceacb85490c/)
- [binary tree - WikiPedia](https://en.wikipedia.org/wiki/Binary_tree)

