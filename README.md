# Experiment 19 – Stack using Array in C++

**Name:** Varnika Maurya  
**PRN:** 24070123160  

---

##  Objective
To study and implement the concept of a **Stack using Array in C++**, and perform the fundamental operations:  
- Push (insert)  
- Pop (remove)  
- Peek (access top element)  
- Display (traverse stack)  

---

##  Theory
A **Stack** is a linear data structure that follows the **LIFO (Last In, First Out)** principle.  
- **Push** → Insert an element at the top of the stack.  
- **Pop** → Remove the top element from the stack.  
- **Peek** → Retrieve (but do not remove) the top element.  
- **Display** → Show all elements of the stack.  

Stacks can be implemented using **arrays** (static stack) or **linked lists** (dynamic stack).  

**Advantages:**
- Easy to implement.  
- Useful in function calls, expression evaluation, undo operations, etc.  

**Disadvantages:**
- Fixed size when implemented with arrays (may cause overflow).  
- Limited memory utilization compared to dynamic implementation.  

---

##  Algorithm

1. **Start Program**.  
2. Define a class `Stack` with:  
   - An integer array `ar[size]`.  
   - An integer `top` initialized to `-1`.  
   - Member functions:  
     - `push(int num)` → Insert element if stack is not full.  
     - `pop()` → Remove and return element if stack is not empty.  
     - `peak()` → Return top element if stack is not empty.  
     - `disp()` → Display all elements from bottom to top.  
3. In `main()`:  
   - Create a `Stack` object.  
   - Perform push operations (insert elements).  
   - Perform pop operation and display removed element.  
   - Perform peek operation and display top element.  
   - Display all elements of stack.  
4. **End Program**.  

---

##  Conclusion
From this experiment, we learned:  
- How to implement a **stack** using arrays.  
- Working of **push, pop, peek, and display** operations.  
- Stacks follow the **LIFO principle**, where the last inserted element is the first one to be removed.  
- Static stacks are simple but suffer from **overflow/underflow** due to fixed size.  

---
