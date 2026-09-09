# Structural and Algorithmic Analysis of Functional Co-occurrence Networks

This documentation presents a custom implementation and topological analysis of functional networks based on character interactions from the **Game of Thrones** and **Marvel** fictional universes. The analysis focuses on algorithmic efficiency, time complexity evaluation, and the structural characterization of complex networks.

---

## 1. Solution Architecture and Data Structures

The solution was built entirely without relying on specialized graph theory libraries (such as `networkx` or `igraph`). Data manipulation and low-level operations rely exclusively on Python standard libraries and primitives:

* **`csv`**: Efficient reading and parsing of interaction datasets.
* **`collections.deque`**: Double-ended queue for optimizing Breadth-First Search (BFS) traversals and shortest path algorithms.
* **`math`**: Supporting mathematical operations and vector normalization.
* **`time`**: Empirical runtime measurement and profiling.
* **`matplotlib.pyplot`**: Network visualization and statistical plotting.

### Object-Oriented Modeling

1. **`Vertex`**: Represents network nodes (characters), storing unique identifiers and associated attributes.
2. **`Edge`**: Represents undirected connections between two vertices, including interaction weights (co-occurrence frequency).
3. **`Graph`**: Core adjacency dictionary structure, providing $\mathcal{O}(1)$ average-time lookup for neighborhood checks.
4. **`CentralityAnalyzer`**: Encapsulated module executing connectivity algorithms and calculating centrality metrics.

---

## 2. Algorithms and Time Complexity

### 2.1. Traversal and Connectivity (BFS)

The **Breadth-First Search (BFS)** algorithm explores the global graph structure, computes shortest distances in unweighted graphs, and identifies connected components.

* **Time Complexity**: $\mathcal{O}(n + m)$, where $n$ is the number of vertices and $m$ is the number of edges.
* **Application**: Identifying connected components and extracting the **Giant Component** (the largest connected sub-network).

### 2.2. Centrality Metrics

1. **Degree Centrality**:
   * Measures direct connections per node.
   * **Complexity**: $\mathcal{O}(n)$.

2. **Closeness Centrality**:
   * Evaluates how close a node is to all other nodes based on shortest path distances.
   * **Complexity**: $\mathcal{O}(n \cdot (n + m))$ using multi-source BFS runs.

3. **Betweenness Centrality**:
   * Implements **Brandes' Algorithm**, computing how frequently a node lies on the shortest path between node pairs.
   * **Complexity**: $\mathcal{O}(n \cdot m)$ for unweighted graphs.

4. **Eigenvector Centrality**:
   * Measures node influence by considering the centrality of direct neighbors via the power iteration method.

---

## 3. Empirical Results and Topological Analysis

Analysis of the *Game of Thrones* network yielded key global connectivity metrics and shortest path trajectories across major characters.

### 3.1. Dataset Characterization (*Game of Thrones*)

| Metric / Property | `got_book1.csv` | `got_full.csv` |
| :--- | :---: | :---: |
| **Connected Components** | 1 | 1 |
| **Giant Component Size** | 187 vertices | 796 vertices |
| **Global Connectivity** | 100% connected | 100% connected |

### 3.2. Sample Shortest Paths

* **Dataset `got_book1.csv`**:
  $$\text{Bran-Stark} \longrightarrow \text{Eddard-Stark} \longrightarrow \text{Daenerys-Targaryen}$$
  *(Only 2 hops connect two major narrative storylines in Book 1)*

* **Dataset `got_full.csv`**:
  $$\text{Bran-Stark} \longrightarrow \text{Cersei-Lannister} \longrightarrow \text{Daenerys-Targaryen}$$
  *(Direct connection mediated through the King's Landing core across the entire saga)*

---

## 4. Degree Distribution and Scale-Free Network Properties

Topological analysis indicates that the networks (*Game of Thrones* and *Marvel*) exhibit characteristic properties of **Scale-Free Networks**:

1. **Power-Law Distribution**:
   Most vertices have relatively few direct connections, while a small fraction act as highly connected **hubs**.

2. **Resilience vs. Vulnerability**:
   * Highly resilient against random node removal.
   * Highly vulnerable to targeted attacks on major hubs (Top-10 centrality nodes), where removal fragments the giant component into multiple isolated clusters.

3. **Bridges and Intermediaries**:
   Characters with high **Betweenness Centrality** act as critical structural bridges linking distinct geographic or narrative arcs.
