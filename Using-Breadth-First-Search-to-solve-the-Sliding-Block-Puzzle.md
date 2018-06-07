I did some experiments using Breadth-First Search (BFS). Here are some insights about this method I obtained through these experiments.

# Experiments

BFS can quickly solve a randomly generated 8-puzzle (3 by 3).

For most times, I could not solve a random generated 15-puzzle (4 by 4) or 24-puzzle (5 by 5) due to this error:

`java.lang.OutOfMemoryError: GC overhead limit exceeded`

Here is one example of 15-puzzle:
```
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

java.lang.OutOfMemoryError: GC overhead limit exceeded
...
```

Another example of a 24-puzzle:
```
   1     6     2     5     4  
  10    16     3     0     8  
  11    13     7    14     9  
  15    17    12    23    24  
  20    21    19    22    18  
Searching depth: 0 (Discovered: 1; Frontier: 1)
Searching depth: 1 (Discovered: 5; Frontier: 3)
Searching depth: 2 (Discovered: 15; Frontier: 9)
Searching depth: 3 (Discovered: 37; Frontier: 21)
Searching depth: 4 (Discovered: 91; Frontier: 53)
Searching depth: 5 (Discovered: 219; Frontier: 127)
Searching depth: 6 (Discovered: 523; Frontier: 303)
Searching depth: 7 (Discovered: 1199; Frontier: 675)
Searching depth: 8 (Discovered: 2819; Frontier: 1619)
Searching depth: 9 (Discovered: 6503; Frontier: 3683)
Searching depth: 10 (Discovered: 15155; Frontier: 8651)
Searching depth: 11 (Discovered: 34265; Frontier: 19109)
Searching depth: 12 (Discovered: 78743; Frontier: 44477)
Searching depth: 13 (Discovered: 176183; Frontier: 97439)
Searching depth: 14 (Discovered: 400460; Frontier: 224276)
Searching depth: 15 (Discovered: 885236; Frontier: 484775)
Searching depth: 16 (Discovered: 1991527; Frontier: 1106290)
Searching depth: 17 (Discovered: 4360117; Frontier: 2368589)
Searching depth: 18 (Discovered: 9717428; Frontier: 5357310)

java.lang.OutOfMemoryError: GC overhead limit exceeded
...
```

# Analysis
## Estimate the branching factor
BFS has space complexity of O(b<sup>d</sup>), where b is the branching factor and d is the depth of the search tree.
The Frontier set keeps all the nodes in one depth, thus one can estimate the (average) branching factor of the puzzles. For the 15-puzzle and 24-puzzle I tested here, their corresponding branching factors are about 2.1 and 2.4, respectively.

## How powerful is BFS in solving 15/24-puzzle?
The 15-puzzle has about 10<sup>13</sup> different configurations (states), and 24-puzzle about 10<sup>17</sup>. However, the BFS program running my mac pro (16GB) can only store ten of millions (10<sup>7</sup>) configurations before memory break-down, which are only a tiny fraction of the whole states space of a 15/24-puzzle. This means a preliminary BFS is no where near the capability of solving a 15/24-puzzle.

## Can one improve BFS by (somehow) dropping the discovered set?
BFS on a graph needs to keep a set of all discovered nodes in order to avoid repetition, while it doesn't need to do so in a tree structure. One might want to eliminate the set of discovered nodes to save space for the BFS. Although this approach sounds reasonable initially, it actually won't be very helpful because the fact that the space complexity of BFS is exponential. The two tests I ran here illustrate this point. For the two cases above, the discovered set is about twice the size of the frontier. If we drop the discovered set to save space for the frontier, with the saved space each, algorithm can only proceed just one depth further. This is because that the frontier grows exponentially and it will be two times larger than the previous depth.

## How large is the puzzles' search space?
A 15-puzzle has about 10<sup>13</sup> different configurations. To find the single goal state in them is roughly equivalent to finding an egg (V=1.0\*10<sup>-4</sup> m<sup>3</sup>)in the oceans of the Earth (V=1.3\*10<sup>9</sup> m<sup>3</sup>). For a 17-puzzle, it's equivalent to finding a 1 cm needle. How amazing!