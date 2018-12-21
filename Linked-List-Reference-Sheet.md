**Linked Lists Reference Sheet**

A linked list is a data structure containing nodes that point ("link") to the next node.

Node:  are items (or links) that make up a linked list.

Singly:  refers the number of references a node has.  If a list is singly linked, it will have 1 reference which will point to the next node in the list.

Doubly:  refers to a list with 2 references within a node.  If a list is doubly linked, it will have 2 references on the node.  One will point to the previous node, the other to the next node.

Next:  refers to the next node.  Every node contains this property.

Head:  refers to the first node of a linked list.  It's a reference type of type Node.

Current:  refers to the node which is currently being looked at.  This is useful for traversing the node as it is a reference type of type Node; so you can reset the "current" to "head" to start traversing the linked list from the beginning.  