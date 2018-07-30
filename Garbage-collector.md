Gainlo Link: http://blog.gainlo.co/index.php/2016/07/25/design-a-garbage-collection-system-part-i/

**1) Mark & Sweep **

_Disadvantage:_ We need to lock the whole address space, during garbage collection and will result in Program Freeze.


**2) Tri-Color Making**

Grey Set - reachable from Root-set, not yet scanned to know if it contains references to objects in white set(address space)
Black Set - reachable from Root-set and contains no references to white set.
White Set - unreachable from Root-Set.

This could be implemented similar to detecting cycles in an directed graph using graySet, Black Set and white Set.

1) First all the objects will be in the white set.
2) Once an object is reachable from Address space, it will be moved to Gray set.
3) In DFS when you are done visiting all neighbors of a node in gray set, move it to Black Set.
4) At the end elements in white set, are not directly reachable from Root Set and also no reference to these exist from the elements in the BlackSet.

_Advantage:_
No need to lock the entire address space. As an when objects are added/deleted the gray/Black/White set can be updated. These 3 sets can be monitored to check if GC is needed. For example when whiteSet size increases GC can be done.


**3) Reference counting:**

_Advantages:_ Don't have to freeze the entire memory for this.
_Disadv:_ 1) Additional memory needed to maintain reference count for each object
2) Cycles are possible, could be resolved with careful programming.
A->B, B->A reference count of neither will go to 0.





