# Stacks and Queues

## Stacks

A stack is a data structure comprised of nodes.  Every node contains a reference to the next node, but not its previous.

### Stack Terminology

* Push:  Inserted nodes or items into a stack is referred to as being "pushed".
* Pop:   Removed nodes or items from a stack are referred to as being "popped".
* Top:   The top of the stack is the "top".
* Peek:  "Peeking" views the top node of the stack.  **Note**: If you attempt to pop on an empty stack and you don't peek, you will receive a `NullReferenceException`.

### Concepts

* FILO:  First In Last Out; meaning, the first item in the stack will also be the last item out.
* LIFO:  Last In First Out; meaning, the last item in the stack will also be the first item out.

A stack will follow both of these concepts.

### Push

When pushing a node onto a stack is an operation of 0(1), because it will take the same amount of time no matter regardless of the amount of nodes in the stack.

Using push, you can add a new node to the top of the stack by assigning its next value to the node at the top.  Next, change the reference value of top to the node added.

### Pop

Also, a 0(1) operation.

Removing a node from the top using pop, requires a the following steps:  First, create a reference variable that refers to the node at which top is currently pointing.  So, if the top node, let's call it node 5, refers to node 4 as the next value, store its next value (node 4) as the temp.

Now, we can reassign top to the next value that the node we're removing is referencing.  So, the top will now be node 4.

Next, remove the next property of the temp reference so that there are no other references to node 4 (garbage collection should pick this up).  Now, Node 5 (our previous top node) can now be removed and return the temp node.

### Peek

When peeking, you are viewing the top node of the stack.  **Note**:  it's a good idea to peek before popping.

## Queues

### Terminology

* Enqueue:  Nodes or items added to the queue.
* Dequeue:  Nodes or items removed from the queue.
* Front:    First node of the queue.
* Rear:     Last node of the queue.
* Peek:     Views the top node of the stack.  **Note**: If you attempt to peek on an empty stack, you will receive a `NullReferenceException`.

### Concepts

* FILO:  First In Last Out; meaning, the first item in the stack will also be the last item out.
* LIFO:  Last In First Out; meaning, the last item in the stack will also be the first item out.

Queues will follow both of these concepts.

### Enqueue

Is used to add an item to the queue and is an operation of 0(1).  

### Dequeue

Is used to remove an item from the queue and is an operation of 0(1).

### Peek
You view the front of the node stack when peeking.  It's a good idea to peek before doing a dequeue so that a `NullExceptionError` is not received.





