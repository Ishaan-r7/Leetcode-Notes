# Interview Questions — Python Revision Notes

Interview-style questions that combine multiple DSA patterns or present familiar algorithms through real-world scenarios and custom input structures.

---

# 1. Top K Similar Movies

**Patterns:** Undirected Graph + DFS + Min Heap

## Problem Statement

A movie streaming platform recommends movies based on similarity relationships and individual movie ratings.

Each movie has:
- A title.
- A rating.
- A list of similar movies.

Similarity is bidirectional and transitive:
- If A is similar to B, B is similar to A.
- If A is similar to B and B is similar to C, C is indirectly similar to A.

Given a movie and an integer N, return the top N highest-rated movies that are directly or indirectly similar to the given movie.

- Exclude the starting movie.
- Return recommendations in descending order of rating.
- If fewer than N similar movies exist, return all of them.

## Example

```
Movies and ratings:
A = 6
B = 7
C = 8
D = 9
E = 5

Graph:
A --- B --- C --- D
|
E

Input: movie = A, N = 2
Output: ["D", "C"]
```

## Pattern Recognition

- Bidirectional relationship -> undirected graph.
- Directly or indirectly similar -> graph traversal (DFS/BFS).
- Top N highest-rated movies -> min heap of size N.
- Only movies reachable from the starting movie matter.
- Custom Movie objects already contain their neighbors, so no separate adjacency list is needed.

## Solution — DFS + Min Heap

```python
import heapq

class Movie:
    def __init__(self, title, rating):
        self.title = title
        self.rating = rating
        self.similarMovies = []

    def addSimilarMovie(self, movie):
        self.similarMovies.append(movie)
        movie.similarMovies.append(self)  # undirected


def getTopSimilarMovies(movie, N):
    visited = set()
    heap = []

    def dfs(node):
        if node in visited:
            return

        visited.add(node)

        if node != movie:
            heapq.heappush(heap, (node.rating, node.title))

            if len(heap) > N:
                heapq.heappop(heap)

        for nei in node.similarMovies:
            dfs(nei)

    dfs(movie)

    return [title for rating, title in sorted(heap, reverse=True)]


# Creating movies
A = Movie("A", 6)
B = Movie("B", 7)
C = Movie("C", 8)
D = Movie("D", 9)
E = Movie("E", 5)

# Similarity relationships
A.addSimilarMovie(B)
B.addSimilarMovie(C)
C.addSimilarMovie(D)
A.addSimilarMovie(E)

# Get top 2 recommendations
result = getTopSimilarMovies(A, 2)
print(result)  # ["D", "C"]
```

## Understanding the Input Structure

The Movie class itself stores the adjacency list.

```python
A.similarMovies = [B, E]
B.similarMovies = [A, C]
C.similarMovies = [B, D]
D.similarMovies = [C]
E.similarMovies = [A]
```

These neighbors are actual Movie objects, not strings.

| Standard graph representation | Object-based representation |
|---|---|
| hash_map[node] | node.similarMovies |
| ratings[node] | node.rating |
| node (movie name) | node.title |
| hash_map[a].append(b) | a.similarMovies.append(b) |
| hash_map[b].append(a) | b.similarMovies.append(a) |

`addSimilarMovie()` adds both directions of the edge.

## Dry Run

Starting from A with N = 2:

| Node | Heap after processing | Action |
|---|---|---|
| A | [] | Exclude starting movie |
| B | [(7,B)] | Push |
| C | [(7,B),(8,C)] | Push |
| D | [(8,C),(9,D)] | Push D, pop B |
| E | [(8,C),(9,D)] | Push E, pop E |

Final heap:

```python
[(8, "C"), (9, "D")]

# Sort in descending order and extract titles
["D", "C"]
```

## Recall

- The visited set prevents revisiting movies through bidirectional edges.
- Mark a node visited BEFORE exploring its neighbors.
- Exclude the starting movie from the heap, NOT from the traversal.
- No outer loop over all movies is needed because we only want the connected component of the starting movie.
- No True/False recursive return is needed because DFS is used for traversal, not cycle detection or path verification.
- Python's heapq is a min heap. Push every candidate and pop the smallest whenever the heap exceeds size N.
- A heap is not a fully sorted list. Sort the final heap in descending order before returning the titles.
- Tuples are compared by their first element (rating), then their second element (title) if ratings are equal.
- For equal ratings, this implementation uses descending title order as the tie-breaker unless the interviewer specifies otherwise.
- For very large graphs, use iterative DFS or BFS to avoid Python's recursion depth limit.

## Complexity

```
V = number of reachable movies
E = number of edges among reachable movies
N = number of recommendations

DFS traversal:    O(V + E)
Heap operations:  O(V log(N+1))
Final sorting:    O(K log K), where K = min(N, V-1)

Time:  O(V + E + V log(N+1))
Space: O(V + K) auxiliary space

Visited set:      O(V)
Recursion stack:  O(V) worst case
Min heap:         O(K)

Existing graph storage: O(V + E)
```

## Alternative Approach

DFS/BFS + collect all reachable movies + sort by rating.

```
Time:  O(V + E + V log V)
Space: O(V)
```

The min heap approach is preferable when N is much smaller than V, since we only maintain the top N candidates instead of sorting every reachable movie.

## Related LeetCode Patterns

- Clone Graph — object-based graph representation.
- Number of Connected Components — undirected graph traversal.
- Kth Largest Element in a Stream — fixed-size min heap.
- Top K Frequent Elements — top K selection.

---
