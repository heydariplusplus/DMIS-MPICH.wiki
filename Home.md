![homeheader](https://user-images.githubusercontent.com/39858314/40883435-017ad316-6712-11e8-9c9f-eec6631365b5.jpg)
This program is an implementation of [Luby's algorithm](https://epubs.siam.org/doi/abs/10.1137/0215074), which finds a maximal independent set distributedly. The program is written by _Hasan Heydari_ with `c++` language and [MPICH library](https://www.mpich.org/). In what follows, the definition of the problem of maximal independent set and Luby's algorithm are presented. For more information about the program, see the following pages:
* [How to Determine the Structure of the Input Network](https://github.com/heydariplusplus/DMIS-MPICH/wiki/How-to-Determine-the-Structure-of-the-Input-Network)
* [How the Program Works](https://github.com/heydariplusplus/DMIS-MPICH/wiki/How-the-Program-Works)
* [How Run the Program](https://github.com/heydariplusplus/DMIS-MPICH/wiki/How-Run-the-Program) 
***
### Maximal Independent Set
Given an undirected graph `G= (V, E)`, an independent set in `G` is a subset of vertices `U` &#8838; `V`, such that no two vertices in `U` are adjacent. An independent set `U` is called MIS if no further vertex can be added to `U` without violating independence condition.

**An Example**

Consider the following graph. This graph has some independent set and some maximal independent set. In what follows, three of its independent sets and three of its maximal independent sets are shown.

![g1](https://user-images.githubusercontent.com/39858314/40887900-dfafc02c-6764-11e8-9d72-94eb8c91bb40.jpg)

In each of the following graphs, the orange vertices are members of an independent set.

![g2](https://user-images.githubusercontent.com/39858314/40887924-345a425a-6765-11e8-86ba-01805b69f26e.jpg)

In each of the following graphs, the orange vertices are members of a maximal independent set.

![g3](https://user-images.githubusercontent.com/39858314/40887925-3495a692-6765-11e8-9cd7-6e7621581e22.jpg)
***
### Luby's Algorithm

The following algorithm is [Luby's algorithm](https://epubs.siam.org/doi/abs/10.1137/0215074). It is a randomized distributed algorithm, which finds a maximal independent set in `O(log n) rounds with high probability` (`n` is the number of nodes). Indeed, in each node, the while loop of the following algorithm terminates in `O(log n) rounds with high probability`. 
 
![lubysalgorithm](https://user-images.githubusercontent.com/39858314/40889396-1def80f0-677b-11e8-8161-3cffa89753cb.png)
