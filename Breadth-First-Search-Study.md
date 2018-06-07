I did some experiments using Breadth-First Search (BFS). Here are some insights about this method I obtained through these experiments.

BFS can quickly solve a randomly generated 8-puzzle.

For most times, I could not solve a random generated 15-puzzle or 24-puzzle due to this error:

`java.lang.OutOfMemoryError: GC overhead limit exceeded`

Here is one example of 15-puzzle:
```
Initial Generated Puzzle:

5     2     8     3  
1     0    12     6  
4     9    15     7  
13    14    11    10  

Searching depth: 0 (Discovered: 1; Frontier: 1)
Searching depth: 1 (Discovered: 5; Frontier: 3)
Searching depth: 2 (Discovered: 15; Frontier: 9)
Searching depth: 3 (Discovered: 35; Frontier: 19)
Searching depth: 4 (Discovered: 73; Frontier: 37)
Searching depth: 5 (Discovered: 153; Frontier: 79)
Searching depth: 6 (Discovered: 327; Frontier: 173)
Searching depth: 7 (Discovered: 699; Frontier: 371)
Searching depth: 8 (Discovered: 1461; Frontier: 761)
Searching depth: 9 (Discovered: 3001; Frontier: 1539)
Searching depth: 10 (Discovered: 6073; Frontier: 3071)
Searching depth: 11 (Discovered: 12269; Frontier: 6195)
Searching depth: 12 (Discovered: 24625; Frontier: 12355)
Searching depth: 13 (Discovered: 49141; Frontier: 24515)
Searching depth: 14 (Discovered: 97320; Frontier: 48178)
Searching depth: 15 (Discovered: 191676; Frontier: 94355)
Searching depth: 16 (Discovered: 375108; Frontier: 183431)
Searching depth: 17 (Discovered: 730438; Frontier: 355329)
Searching depth: 18 (Discovered: 1412688; Frontier: 682249)
Searching depth: 19 (Discovered: 2714562; Frontier: 1301873)
Searching depth: 20 (Discovered: 5175153; Frontier: 2460590)
Searching depth: 21 (Discovered: 9792475; Frontier: 4617321)
```

BFS has space complexity of O(b<sup>d</sup>), where b is the branching factor and d is the depth of the search tree.
The Frontier set keeps all the nodes in one depth, thus one can estimate the (average) branching factor of the 15-puzzle, which is about 2.1 (e.g. 4617321<sup>1/21</sup>).

A 15-puzzle could have about 10<sup>13</sup> different configurations (states). However, the BFS program running my mac pro (16GB) can only store ten of millions (10<sup>7</sup>) configurations before the memory break-down, which are only a tiny fraction of the whole states space of a 15-puzzle. This means a preliminary BFS is no where near the capability of solving a 15-puzzle.