# Centrality Engine: Network Analysis from Scratch

Which characters hold a fictional universe together? This project answers that question for **Game of Thrones** and **Marvel**, with graph structures and centrality algorithms written in Python without graph libraries such as `networkx` or `igraph`.

Developed by **José Romeiro**, **Gustavo Gonçalves** and **Miguel Antão** for the *Algorithm Design and Analysis* course at ISCTE-IUL. The notebook is written in Portuguese.

## Contents

- [Networks](#networks)
- [Implementation](#implementation)
- [Algorithms and complexity](#algorithms-and-complexity)
- [Results](#results)
- [Running times](#running-times)
- [Running the notebook](#running-the-notebook)
- [What this project taught](#what-this-project-taught)

## Networks

Each vertex is a character, and each edge connects two characters who appear together. The weight of an edge is the number of times that happens.

| Dataset | Vertices | Edges | Connected components | Diameter |
| :--- | ---: | ---: | ---: | ---: |
| `got_book1.csv` | 187 | 684 | 1 | 7 |
| `got_full.csv` | 796 | 2,823 | 1 | 9 |
| `marvel_small.csv` | 327 | 9,891 | 1 | 3 |
| `marvel_full.csv` | 6,421 | 167,112 | 4 | 5 |

In `marvel_full.csv`, the diameter is measured in the largest component, which has 6,403 characters.

## Implementation

| Class | Role |
| :--- | :--- |
| `Vertex` | A character |
| `Edge` | An undirected connection between two characters, with its weight |
| `Graph` | Stores the network in adjacency dictionaries, so checking whether two characters are connected takes $O(1)$ time on average |
| `CentralityAnalyzer` | Runs the searches and calculates the centrality metrics |

External libraries are only used around the algorithms: `pandas` reads the files, `matplotlib` draws the charts and `scipy` fits a line to the measured times.

## Algorithms and complexity

Here, $n$ is the number of vertices, $m$ is the number of edges and $k$ is the number of iterations.

| Algorithm | What it finds | Time |
| :--- | :--- | :--- |
| Breadth-first search (BFS) | Shortest paths and connected components | $O(n + m)$ |
| Diameter | The longest of all shortest paths | $O(n(n + m))$ |
| Degree centrality | Who has the most direct connections | $O(n)$ |
| Closeness centrality | Who is closest to everyone else, with one BFS per vertex | $O(n(n + m))$ |
| Betweenness centrality | Who is on the most shortest paths, with Brandes' algorithm | $O(n(n + m))$ |
| Eigenvector centrality | Who is connected to other important characters, with power iteration | $O(k(n + m))$ |

Closeness uses the Wasserman-Faust formula, which also works when the network has several components. All paths are measured in number of edges, without using the weights.

## Results

**The most important character depends on the question:**

| Metric | Book 1 | All books |
| :--- | :--- | :--- |
| Degree | Eddard Stark | Tyrion Lannister |
| Closeness | Eddard Stark | Tyrion Lannister |
| Betweenness | Eddard Stark | Jon Snow |

- **A bridge is not always close to everyone.** Daenerys Targaryen is 3rd in betweenness in the full network, but is not in the top 10 for closeness. She connects a distant group of characters to the rest.
- **One character can hold others in the network.** When Eddard Stark is removed from book 1, characters such as Gendry and Howland Reed lose their only connection.
- **Marvel is larger but more compact.** It has 8 times more characters than Game of Thrones, but a smaller diameter, because heroes such as Captain America and Spider-Man connect many groups.
- **A few characters have most of the connections.** In both universes, most characters have few connections and a small number have very many, a pattern that is typical of scale-free networks.

**Example of a shortest path**, in all books: Bran Stark → Cersei Lannister → Daenerys Targaryen.

## Running times

Times in seconds. The smaller datasets show the median of 5 runs, and `marvel_full` was run once.

| Dataset | Degree | Eigenvector | Closeness | Betweenness |
| :--- | ---: | ---: | ---: | ---: |
| `got_book1` | 0.00001 | 0.002 | 0.034 | 0.044 |
| `got_full` | 0.00007 | 0.011 | 0.494 | 0.686 |
| `marvel_small` | 0.00003 | 0.014 | 0.463 | 0.619 |
| `marvel_full` | 0.001 | 0.293 | 155.9 | 240.2 |

The order matches the theory. Closeness and betweenness need one search per vertex, so they become much slower as the network grows. Betweenness is about 1.3 to 1.5 times slower than closeness, because Brandes' algorithm also counts the paths and goes back through them.

## Running the notebook

```bash
git clone https://github.com/Romeiro151/Centrality-Engine.git
cd Centrality-Engine
pip install jupyter pandas matplotlib scipy
jupyter notebook Project.ipynb
```

The full notebook takes several minutes, mostly because of the largest Marvel network.

## What this project taught

- How to design a graph structure and build several algorithms on top of it.
- How to check a theoretical complexity against measured times.
- That "important" has several meanings in a network, and each metric answers a different question.
