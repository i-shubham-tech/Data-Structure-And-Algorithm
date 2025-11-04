# Data-Structure-And-Algorithm

## 📑 Table of Contents

1. [The Big O Notation](#1-the-big-o-notation)  
2. [Recursion](#2-recursion)  
3. [Array](#3-array)   
4. [Single Linked List](#4-single-linked-list)  
5. [Double Linked List](#5-double-linked-list)  
6. [Stack](#6-stack)  
7. [Queue](#7-queue)  
8. [Binary Search Tree](#8-binary-search-tree)  
10. [Tree Traversal](#10-tree-traversal)  
11. [Heap](#11-heap)  
12. [Graph](#12-graph)  
13. [Sorting Algorithm](#13-sorting-algorithm)

## 1. The Big O Notation

### 🧩 Definition
**Big O Notation** is used to **describe the time and space complexity** of an algorithm — how its performance scales with input size `n`.  
It helps compare algorithms based on **efficiency**, not execution time.

### 🔑 Key Terms
| Term | Meaning |
|------|----------|
| **Time Complexity** | How runtime grows with input size |
| **Space Complexity** | How memory usage grows with input size |
| **n** | Size of input |
| **Asymptotic Analysis** | Analyzing algorithm efficiency as `n → ∞` |
| **Best / Average / Worst Case** | Performance in different scenarios |

### ⚙️ Common Big O Complexities

| Big O | Name | Example Code | Description |
|--------|------|--------------|--------------|
| **O(1)** | Constant Time | `arr[0]` | Executes in same time regardless of input size |
| **O(log n)** | Logarithmic Time | Binary Search | Problem size halves each step |
| **O(n)** | Linear Time | Traversing a list | Work grows directly with input size |
| **O(n log n)** | Linearithmic | Merge Sort, Quick Sort | Efficient sorting algorithms |
| **O(n²)** | Quadratic | Nested loops | Work grows as square of input size |
| **O(2ⁿ)** | Exponential | Recursive Fibonacci | Doubles work per extra input |
| **O(n!)** | Factorial | Travelling Salesman | Tries all permutations |


### 💡 Example (Python)
```python
# O(1) - Constant Time
def get_first(arr):
    return arr[0]

# O(n) - Linear Time
def print_all(arr):
    for item in arr:
        print(item)

# O(n²) - Quadratic Time
def print_pairs(arr):
    for i in arr:
        for j in arr:
            print(i, j)

```
---

## 2. Recursion

**Definition:**  
A function calling itself to solve smaller subproblems.

**Example:**
```js
function factorial(n) {
  if (n === 1) return 1;
  return n * factorial(n - 1);
}
```
---

## 3. Array 

### 🧩 Definition
An **Array** is a **collection of elements** stored in **contiguous memory locations**, allowing **random access** using an **index**.  
In Python, arrays are implemented as **lists** or via the `array` module.


### 🔑 Key Terms
| Term | Meaning |
|------|----------|
| **Index** | Position of an element (starts from 0) |
| **Length** | Number of elements |
| **Contiguous Memory** | Continuous memory block for fast access |
| **Homogeneous** | Same-type elements (in `array` module) |
| **Dynamic** | Lists can grow/shrink in Python |


### ⚙️ Operations
| Operation | Description | Time Complexity |
|------------|--------------|----------------|
| **Access** | Get element by index → `arr[i]` | O(1) |
| **Insert at end** | Add element (append ) | O(1) |
| **Insert at posi** | Add element (insert ) | O(n) |
| **Delete** | Remove element `remove()` | O(n) |
| **Search** | Find element | O(n) |
| **Traverse** | Visit each element | O(n) |

### 💡 Example (Python)
```python
# Using list
arr = [10, 20, 30, 40]

# Access
print(arr[1])   # 20

# Insert
arr.append(50)

# Delete
arr.remove(30)

# Search
if 40 in arr:
    print("Found")

# Traverse
for num in arr:
    print(num)
```
---

## 4. Single Linked List 

### 🧩 Definition
A **Singly Linked List** is a **linear data structure** where each element (**node**) contains **data** and a **reference (link)** to the **next node** in the sequence.  
It’s **dynamic** in size and efficient for **insertions/deletions** compared to arrays.


### 🔑 Key Terms
| Term | Meaning |
|------|----------|
| **Node** | Basic unit containing data + next pointer |
| **Head** | Pointer to the first node |
| **Tail** | Last node with `next = None` |
| **Pointer/Link** | Reference to the next node |
| **Traversal** | Visiting all nodes from head to end |

### ⚙️ Operations
| Operation | Description | Time Complexity |
|------------|--------------|----------------|
| **prepend** | Add node at start | O(1) |
| **append** | Add node at end | O(1) |
| **popLeft** | remove node from start | O(1) |
| **popRight** | remove node from end | O(n) |
| **remove** | Remove specific node | O(n) |
| **Traverse** | visit all element | O(n) |



### 💡 Example (Python)
```python
# Node class represents a single node in the linked list
class Node:
 def __init__(self,data):
  self.data=data  # Data stored in the node
  self.next=None  # Reference to the next node

# SingleLinkList class implements a singly linked list data structure
class SingleLinkList:
 def __init__(self):
  self.head=None  # Reference to the first node
  self.tail=None  # Reference to the last node
 
 # Append a new node at the end of the list
 def append(self,data):
  new_node=Node(data)
  if not self.head:
   self.head=self.tail=new_node
  else:
   self.tail.next=new_node
   self.tail=new_node
  self._length+=1
  
 # Traverse and print all elements in the list
 def traverse(self):
  if self.head==None:
   raise Exception("List is Empty")
  str=""
  currentElement=self.head
  while currentElement is not None:
   str+=f"{currentElement.data} "
   currentElement=currentElement.next
  print(str)
  
 # Add a new node at the beginning of the list
 def prepend(self,data):
  newNode=Node(data)
  if not self._length:
   self.head=self.tail=newNode
  else:
   # Store current head and make new node the head
   storeHead=self.head
   self.head=newNode
   self.head.next=storeHead
  
  self._length+=1

 # Remove and return the first element from the list
 def popLeft(self):
  if self.head is None:
   raise Exception("List is empty")
  else:
   storeHead=self.head
   self.head=storeHead.next
   self._length-=1
   return storeHead.data
  
 # Remove and return the last element from the list
 def popRight(self):
  if self.head is None:
   raise Exception("List is empty")
  lastElement=self.tail.data
  if self._length == 1:
   self.head=self.tail=None  
  else:
   # Traverse to find the second-to-last node
   currentNode=self.head
   while(not currentNode.next==self.tail):
    currentNode=currentNode.next
   self.tail=currentNode
   self._length-=1
  return lastElement

 # Remove a specific element from the list by value
 def remove(self,data):
  if(self.head.data==data):
   return self.popLeft()
  else:
   previousElement=self.head
   currentElement=self.head.next
   # Search for the element to remove
   while currentElement.data!=data:
     previousElement=currentElement
     currentElement=currentElement.next
     if currentElement==None:
      raise Exception("Element does not exist")
   # Remove the element by updating the previous node's next pointer
   previousElement.next=currentElement.next
   return currentElement.data

 # Reverse the linked list in place
 def reverse(self):
  if self._length == 1:
   print (self.head.data)
  else:
   leftElement=None
   currentElement=self.head
  
   # Reverse the pointers of each node
   while currentElement is not None:
    rightElement=currentElement.next
    currentElement.next=leftElement
    leftElement=currentElement
    currentElement=rightElement
  
  # Swap head and tail
  self.head,self.tail=self.tail,self.head
   

# Test the SingleLinkList implementation
linklist=SingleLinkList()
linklist.append(12)
linklist.append(14)
linklist.append(29)
linklist.append(12)
linklist.prepend(4)
linklist.traverse()
linklist.reverse()
linklist.traverse()

```
---

## 5. Double Linked List

### 🧩 Definition
A **Doubly Linked List (DLL)** is a **linear data structure** where each **node** contains three parts:  
- **Data**
- **Pointer to the next node**
- **Pointer to the previous node**

It allows **bi-directional traversal** — both forward and backward.

### 🔑 Key Terms
| Term | Meaning |
|------|----------|
| **Node** | Stores data, next pointer, and prev pointer |
| **Head** | First node in the list |
| **Tail** | Last node (next = None) |
| **Prev Pointer** | Link to previous node |
| **Next Pointer** | Link to next node |

### ⚙️ Operations
| Operation | Description | Time Complexity |
|------------|--------------|----------------|
| **prepend** | Add node at start | O(1) |
| **append** | Add node at end | O(1) |
| **popLeft** | remove node from start | O(1) |
| **popRight** | remove node from end | O(1) |
| **remove** | Remove specific node | O(n) |
| **Traverse Forward** | From head to tail | O(n) |
| **Traverse Backward** | From tail to head | O(n) |


###💡 Example (Python)

```python

# Node class represents a single node in the doubly linked list
class Node:
    
    def __init__(self,value):
        self.value=value  # Data stored in the node
        self.previous=None  # Reference to the previous node
        self.next=None  # Reference to the next node
    
# DoubleLinkList class implements a doubly linked list data structure
class DoubleLinkList:

    def __init__(self):
        self.head=None  # Reference to the first node
        self.tail=None  # Reference to the last node
        self.length=0  # Number of nodes in the list
    
    # Add a new node at the end of the list
    def append(self,val):
        new_node=Node(val)
        if self.length == 0:
            self.head=self.tail=new_node
        else:
            self.tail.next=new_node
            new_node.previous=self.tail
            self.tail=new_node     
        self.length+=1

    # Print all elements in the list from head to tail
    def traverse(self):
        if self.head==None:
            raise Exception("List is Empty")
        str=""
        currentElement=self.head
        while currentElement is not None:
            str+=f"{currentElement.value} "
            currentElement=currentElement.next
        print(str)
    
    # Add a new node at the beginning of the list
    def prepend(self,val):
        newNode=Node(val)
        if not self.length:
            self.head=self.tail=newNode
        else:
            self.head.previous=newNode
            newNode.next=self.head
            self.head=newNode
        self.length+=1

    # Remove and return the first element from the list
    def popLeft(self):
        if self.head is None:
            raise Exception("List is empty")
        
        popElement=self.head

        if self.length==1:
            self.head=self.tail=None
        else:
            self.head=self.head.next
            self.head.previous=None

        self.length-=1

        return popElement.value
    
    # Remove and return the last element from the list
    def popRight(self):
        if self.head is None:
            raise Exception("List is empty")
        popElement=self.tail
        if self.length == 1:
            self.head=self.tail=None  
        else:   
            self.tail=self.tail.previous
            self.tail.next=None
        self.length-=1
        return popElement.value
    
    # Remove a specific value from the list
    def remove(self,val):
        # If the value is at the head, use popLeft
        if(self.head.value==val):
            return self.popLeft()
        else:
            # Search for the value in the list
            currentElement=self.head.next
            while currentElement.value!=val:
                currentElement=currentElement.next
                if currentElement==None:
                    raise Exception("Element does not exist")

            # If the value is at the tail, use popRight
            if currentElement.next is None:
                return self.popRight()    
            # Remove the node from the middle of the list
            currentElement.previous.next=currentElement.next
            currentElement.next.previous=currentElement.previous
            currentElement.next=None
            currentElement.previous=None
            self.length-=1
            return currentElement.value
            
        
# Create a doubly linked list and test its methods
doblinkList=DoubleLinkList()
doblinkList.append(12)
doblinkList.append(13)
doblinkList.append(14)
doblinkList.prepend(4)
doblinkList.traverse()
doblinkList.remove(13)
doblinkList.traverse()
```
---

## 6. Stack 

### 🧩 Definition
A **Stack** is a **linear data structure** that follows the **LIFO (Last In, First Out)** principle.  
The **last element added** is the **first one removed** — like a stack of plates.

### 🔑 Key Terms
| Term | Meaning |
|------|----------|
| **Push** | Add element to the top |
| **Pop** | Remove element from the top |
| **Peek/Top** | View the top element without removing |
| **Underflow** | Removing from an empty stack |
| **Overflow** | Adding beyond stack capacity (in fixed-size stacks) |



### ⚙️ Operations
| Operation | Description | Time Complexity |
|------------|--------------|----------------|
| **Push** | Insert element at top | O(1) |
| **Pop** | Remove top element | O(1) |
| **Peek** | Access top element | O(1) |
| **isEmpty** | Check if stack is empty | O(1) |
| **Traversal** | View all elements | O(n) |

### Example

```python
class Node:
    def __init__(self,value):
        self.value=value
        self.next=None

class Stack:
    def __init__(self):
        self.top=None
        self._length=0
        self._maxLength=10

    def push(self,value):
        if self._length==self._maxLength:
            raise Exception("Stack overflow cannot add new element")
        newNode=Node(value)
        newNode.next=self.top
        self.top=newNode
        self._length+=1
        return self
    
    def pop(self):
        if self._length == 0:
            raise Exception("Stack Empty ! No element to remove")
        popElement=self.top
        self.top=self.top.next
        self._length-=1
        return popElement.value
    
    def peek(self):
       if self.top==None:
           return None
       else:
           return self.top.value
    
    def __length__(self):
        return self._length
    

stack=Stack()
stack.push(4)
stack.push(9)
# stack.peek()
print(stack.peek())
print(stack.pop())
print(stack.peek())

```

---
## 7. Queue 

### 🧩 Definition
A **Queue** is a **linear data structure** that follows the **FIFO (First In, First Out)** principle.  
The **first element inserted** is the **first one removed** — like a line of people waiting.

### 🔑 Key Terms
| Term | Meaning |
|------|----------|
| **Enqueue** | Add element at the rear (end) |
| **Dequeue** | Remove element from the front |
| **Front** | First element of the queue |
| **Rear** | Last element of the queue |
| **Underflow** | Removing from an empty queue |
| **Overflow** | Adding beyond capacity (in fixed-size queues) |

### ⚙️ Operations
| Operation | Description | Time Complexity |
|------------|--------------|----------------|
| **Enqueue** | Insert at rear | O(1) |
| **Dequeue** | Remove from front | O(1) |
| **Peek/Front** | View front element | O(1) |
| **isEmpty** | Check if queue is empty | O(1) |
| **Traverse** | View all elements | O(n) |


### 💡 Example (Python)
```python
class Node:
    def __init__(self,value):
        self.value=value
        self.next=None

class Queues:
    def __init__(self):
        self.head=None
        self.tail=None
        self._length=0
    
    def queue(self,value):
        newNode=Node(value)
        if self._length==0:
            self.head=self.tail=newNode
        newNode.next=self.head
        self.head=newNode
        self._length+=1

    def dequeue(self):
        if self._length==0:
            raise Exception('Queue is empty! No element to remove')
        dequeElement=self.tail
        if self._length==1:
            self.head=self.tail=None
            self._length-=1
            return dequeElement.value 
        else:
            currentElement=self.head
            while currentElement.next!=self.tail:
                currentElement=currentElement.next
            self.tail=currentElement
            self._length-=1
            return dequeElement.value
    
    def peek(self):
        if self._length==0:
            return None
        else:
            return self.tail.value
        
    def __length__(self):
        return self._length
       
    

queueDataStructure=Queues()
queueDataStructure.queue(4)
queueDataStructure.queue(5)
queueDataStructure.queue(9)
print(queueDataStructure.dequeue())
print(queueDataStructure.peek())
print(queueDataStructure.__length__())
```
---

## 8. Binary Search Tree

### 🧩 Definition
A **Binary Tree** is a **hierarchical data structure** in which each node has at most **two children** — referred to as the **left child** and **right child**.  
It’s the foundation for structures like **Binary Search Trees**, **Heaps**, and **Expression Trees**.

### 🔑 Key Terms
| Term | Meaning |
|------|----------|
| **Node** | Contains data and links to left & right children |
| **Root** | Topmost node of the tree |
| **Parent** | Node having child nodes |
| **Child** | Nodes descending from a parent |
| **Leaf** | Node with no children |
| **Subtree** | Tree formed by any node and its descendants |
| **Height** | Longest path from root to leaf |

### ⚙️ Operations
| Operation | Description | Time Complexity |
|------------|--------------|----------------|
| **Insertion** | Add node | O(n) |
| **Deletion** | Remove node | O(n) |
| **Traversal** | Visit all nodes | O(n) |
| **Search** | Find a value | O(n) |

### Example

```python
class Node:
    def __init__(self,value):
        self.value=value
        self.leftChild=None
        self.rightChild=None
    
class BinaryTree:
    def __init__(self):
        self.root=None

    def _getPrecedentElement(self,currentElement):
        precedElement=currentElement.leftChild
        while precedElement.rightChild != None:
            precedElement=precedElement.rightChild
        return precedElement



    def addElement(self,value):
        newNode=Node(value)
        if self.root == None:
            self.root=newNode
            return self
        currentNode=self.root
        while currentNode.value != value:
            if value<currentNode.value:
                if currentNode.leftChild == None:
                    currentNode.leftChild=newNode
                    return self
                else:
                    currentNode=currentNode.leftChild
                    break  
            else:
                if currentNode.rightChild == None:
                    currentNode.rightChild=newNode
                    return self
                else:
                    currentNode=currentNode.rightChild

    def nodeWithNoChildren(self,removeElement,parent):
        if removeElement==self.root:
            self.root==None
            return removeElement.value
        if removeElement.value<parent.value:
            parent.leftChild=None
        else:
           parent.rightChild=None
        return removeElement.value 
    
    def nodeWithOneChildren(self,removeElement,parent):
        if removeElement.value<parent.value:
            parent.leftChild=removeElement.leftChild or removeElement.rightChild 
           
        else:
           parent.rightChild=removeElement.leftChild or removeElement.rightChild 
           print(parent.rightChild.value)

        return removeElement.value
        
    def nodeWithTwoChildren(self,removeElement,parent):
        precedentElement=self._getPrecedentElement(removeElement) 
        storeRemoveElement=removeElement
        removeElement.value=precedentElement.value
        if removeElement.value<parent.value:
            parent.leftChild=removeElement
        else:
            parent.rightChild=removeElement
        self.removeElement(precedentElement.value)
        return storeRemoveElement.value



    def removeElement(self,value):
        if self.root==None:
            raise Exception("List is empty cannot")
        currentElement=self.root
        parent=None
        while currentElement.value!=value:
            parent=currentElement
            if value<currentElement.value:
                currentElement=currentElement.leftChild
            else:
                currentElement=currentElement.rightChild
            
            if currentElement == None:
                raise Exception("Element not present in list")

        if currentElement.leftChild == None and currentElement.rightChild==None:
           return self.nodeWithNoChildren(currentElement,parent)
        elif currentElement.leftChild == None and currentElement.rightChild!=None or currentElement.leftChild != None and currentElement.rightChild==None:
            return self.nodeWithOneChildren(currentElement,parent)
        else:
            return self.nodeWithTwoChildren(currentElement,parent)
    


binaryTree=BinaryTree()
binaryTree.addElement(4)
binaryTree.addElement(6)
binaryTree.addElement(5)
binaryTree.addElement(3)
binaryTree.addElement(9)
c=binaryTree.removeElement(6)

```
---





