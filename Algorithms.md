# Java Algorithms

[[https://github.com/ta0c/knowledge/blob/master/wiki/timecomplexity.png]]


## Searching

  * Depth-First Search (**RECURSIVE**)	Node, Full Left, Full Right
  * Breadth-First Search (**QUEUE**) \\ 
```
BFS (G, s)
      let Q be queue.
      Q.enqueue( s ) //Inserting s in queue until all its neighbour vertices are marked.

      mark s as visited.
      while ( Q is not empty)
           //Removing that vertex from queue,whose neighbour will be visited now
           v  =  Q.dequeue( )

          //processing all the neighbours of v  
          for all neighbours w of v in Graph G
               if w is not visited 
                        Q.enqueue( w )             //Stores w in Q to further visit its neighbour
                        mark w as visited.
```

## Sorting

| Sort | Avg Run | Worst | Worst Mem | Algorithm |
| --- | --- | --- | --- | --- |
| Quick Sort | n log(n) | n² | log(n) | pick pivot (last elem) and sort vs partition; repeat on partitions; in place |
| Merge Sort | n log(n) |  | O(n) | Divide halves, merge; stable |
| Selection Sort | n² |  | O(1) | find smallest in linear scan and move to front; repeat |
| Bubble Sort | n² |  | O(1) | swap pairs x times |

## Trees

__**Binary Search Tree**__
  * all left descendants < = n < all right descendants
  * Search = O(log n)
  * Insert = O(log n)
			
__**MinHeap**__
  * For all nodes, parents are less or equal to children

__**MaxHeap**__
  * For all nodes, parents are greater or equal to children
  * Array; node at k, left child is at 2k+1 and right child is 2k+2

## Gauss' Formula (Sum of Consecutives)
```java
n (n + 1) / 2
```
