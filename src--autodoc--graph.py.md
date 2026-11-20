# `src/autodoc/graph.py`

## Overview
This file provides a lightweight directed graph implementation (`FallbackDiGraph`) and fallback functions for graph operations when the `networkx` library is not available. The module includes methods for adding and removing nodes and edges, finding cycles, performing topological sorting, and identifying ancestors.

## Classes & Types

### Class `FallbackDiGraph`
A lightweight directed graph providing a subset of `networkx.DiGraph` methods required by AutoDoc.

#### Constructor
- **`__init__(self)`**
  - Initializes an empty directed graph with no nodes or edges.

#### Properties
- **`_succ`**: A dictionary mapping nodes to their successor nodes.
- **`_pred`**: A dictionary mapping nodes to their predecessor nodes.
- **`_nodes`**: A set of all nodes in the graph.

#### Methods
- **`add_node(self, node: str)`**
  - Adds a node to the graph.
  - Parameters:
    - `node`: The node to add.
  - Returns: `None`

- **`add_edge(self, u: str, v: str)`**
  - Adds an edge from node `u` to node `v`.
  - Parameters:
    - `u`: The source node.
    - `v`: The target node.
  - Returns: `None`

- **`remove_edge(self, u: str, v: str)`**
  - Removes an edge from node `u` to node `v`.
  - Parameters:
    - `u`: The source node.
    - `v`: The target node.
  - Returns: `None`

- **`nodes(self) -> set[str]`**
  - Returns a set of all nodes in the graph.
  - Returns: A set of node names.

- **`edges(self) -> list[tuple[str, str]]`**
  - Returns a list of all edges in the graph.
  - Returns: A list of tuples representing edges.

- **`number_of_nodes(self) -> int`**
  - Returns the number of nodes in the graph.
  - Returns: The number of nodes.

- **`number_of_edges(self) -> int`**
  - Returns the number of edges in the graph.
  - Returns: The number of edges.

- **`successors(self, node: str) -> Iterator[str]`**
  - Returns an iterator over the successors of a given node.
  - Parameters:
    - `node`: The node to query.
  - Returns: An iterator over successor nodes.

- **`predecessors(self, node: str) -> Iterator[str]`**
  - Returns an iterator over the predecessors of a given node.
  - Parameters:
    - `node`: The node to query.
  - Returns: An iterator over predecessor nodes.

- **`__contains__(self, node: str) -> bool`**
  - Checks if a node is in the graph.
  - Parameters:
    - `node`: The node to check.
  - Returns: `True` if the node is in the graph, `False` otherwise.

- **`copy(self) -> "FallbackDiGraph"`**
  - Returns a copy of the graph.
  - Returns: A new `FallbackDiGraph` instance with the same nodes and edges.

### Class `NetworkXNoCycle`
A custom exception raised when no cycle is found in a graph.

## Functions

### Function `fallback_find_cycle(g: Any, orientation: str = "original") -> list[tuple[str, str, str]]`
Finds a cycle in a directed graph using DFS.

#### Parameters
- `g`: The graph to search for a cycle.
- `orientation`: The orientation of the cycle (default is "original").

#### Returns
- A list of tuples representing the cycle.

#### Exceptions
- `NetworkXNoCycle`: Raised if no cycle is found.

### Function `dfs(node: str, depth: int) -> list[tuple[str, str, str]] | None`
A helper function for `fallback_find_cycle` to perform DFS.

#### Parameters
- `node`: The current node being visited.
- `depth`: The current depth of the DFS traversal.

#### Returns
- A list of tuples representing the cycle if found, `None` otherwise.

### Function `fallback_topological_sort(g: Any) -> list[str]`
Performs a topological sort on a directed graph using Kahn's algorithm.

#### Parameters
- `g`: The graph to sort.

#### Returns
- A list of nodes in topological order.

### Function `fallback_ancestors(g: Any, source: str) -> set[str]`
Finds all ancestors of a given node in a directed graph.

#### Parameters
- `g`: The graph to search.
- `source`: The source node.

#### Returns
- A set of ancestor nodes.

## Dependencies & Integration
The module provides fallback implementations for graph operations when `networkx` is not available. If `networkx` is installed, it uses `networkx`'s graph classes and functions. Otherwise, it uses the `FallbackDiGraph` class and fallback functions.

## Examples & Notes
### Usage Example
```python
from src.autodoc.graph import FallbackDiGraph

g = FallbackDiGraph()
g.add_node("A")
g.add_node("B")
g.add_edge("A", "B")
g.add_edge("B", "A")

try:
    cycle = fallback_find_cycle(g)
    print("Cycle found:", cycle)
except NetworkXNoCycle as e:
    print(e)
```

### Key Architectural Patterns
- **Fallback Implementation**: The module provides a lightweight alternative to `networkx` when the latter is not available.
- **Dependency Injection**: The module uses a try-except block to conditionally import `networkx` and use it if available, otherwise falling back to the custom implementations.

### Side Effects
- No side effects are produced by the module. All operations are performed internally and do not modify external state.