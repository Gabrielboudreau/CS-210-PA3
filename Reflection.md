# Reflection Questions

### 1. The [] trap. indexOf uses count and at. Say someone changed it to return index [name];. What would your program do when a user types a name that is not in the network? Be specific about what happens to index .

#### index [name] would add the missing name to index with the value and return being 0. The unknown name would be treated like a vertex and print it as vertex 0, and would print the prior first value instead of an error. Index would end up growing past the limit to the number of people.  

### 2. Two shortest paths. Kai and Nia have two different shortest paths in the sample network. Which one does your program print? Explain why, using what you know about addEdge and BFS.

#### I print Kai --> Luz --> Milo --> Nia because addEdge adds at the front. This results in Kais chain to Luz and then Jade. BFS visits Luz first and ends up setting parent[milo]. When Jade ends up being processed Milo has already been visited.

### 3. BFS or DFS. Why does degrees of separation use BFS and not DFS? Describe a network where DFS would print a longer path.

#### BFS is used for degrees of seperation because it most efficiently can reach someone with the fewest friendships. DFS isn't perfectly efficient so the path can be longer. Sample BFS vs DFS: (BFS): Aang --> Katara vs (DFS) Aang --> Toph --> Katara

### 4. Big O. With V people and E friendships, what is the Big O of one call to degreesOfSeparation Your load looks up two names in index for every FRIENDS line. With P people and F friend- ships, what is the Big O of load on average? What would it be if every name landed in the same bucket?

#### degreesOfSeperation is O(V+E): BFS visits each person once and each chain once. Load ends up being O(P+F) because the lookup each time with index_ is O(1). In worst case if every name landed in one bucket the lookup would be O(P) and load would be O(P^2 +FP)

### 5. Double pointers. adj is a Node<int>**. In PA2, choices was a Scene<T>**. What is the same about them, and what is different? Why is adj sized to capacity and not to the number of friendships?

#### Both are new T*[n] arrays with pointers that start with a nullptr. Each time they must be deleted incrementally before delete[]. In PA2 each of the slots of choices_ would end up pointing to a scene. In this project each slot of adj) points to a new chain of nodes. Adj is adjusted to capactity because it is indexed by vertex number.  

### 6. Your network. Describe your network in two or three sentences. Run all three questions on it. What did the program tell you that you did not expect?

#### My network uses a variety of fictional characters from different show I like such as Star Wars, Avatar, Cyberpunk, and Hunter x Hunter. It has 15 people and 15 friendships with 3 primary friend groups. I didn't expect the Insertion issues leading inefficient pathing in the early iterations of my code. This was primarily due to my front insertion.  