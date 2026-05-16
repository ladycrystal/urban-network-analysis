# Day 1

## Prerequisites

- Studied the basic terminologies in graph theory:
  - nodes
  - edges
  - degree
  - Walk
  - Path
  - shortest path
  - Cycle
  - centrality
  - connectedness

## What I Did

- Created virtual environment
- Installed OSMnx
- Created first notebook
- Downloaded Wrzeszcz road network

## What I Learned

### Graph Theory Basics

A city road network can be represented mathematically as a graph.

In this representation:

- nodes represent intersections
- edges represent roads

This allows transportation systems to be analyzed mathematically using graph theory.

#### Node

A point in the graph.
Example:

- road intersections
- train stations

#### Edge

A connection between nodes.
Example:

- roads between intersections

#### Degree

The number of connections attached to a node.

#### Path

A sequence of connected nodes.

#### Shortest Path

The minimum-cost route between two nodes.

#### Weighted Graph

A graph where edges have values such as:

- distance
- travel time
- traffic cost

## What OSMnx Does

OSMnx downloads real-world geographic data from OpenStreetMap.

The workflow:

1. Query location data
2. Download road information
3. Convert roads into graph structures
4. Store intersections as nodes
5. Store roads as edges
6. Visualize the graph

This converts real infrastructure into computational objects.

## Problems I Faced

- I tried downloading the Warsaw road network, but it was too large and slow to load. I switched to Wrzeszcz, a smaller dataset.

### Debugging Lessons

When the Warsaw graph took too long to load, I learned:

- large datasets increase computation time
- plotting may fail separately from downloading
- testing smaller subsets is useful
- debugging requires isolating which step is slow

Example:

- downloading the graph
- plotting the graph

should sometimes be tested independently.

## Questions

- How are graph structures stored internally in memory?
- How does shortest path computation work mathematically?
- What algorithms does NetworkX use?
- How does OSMnx simplify intersections?
- How are map coordinates represented computationally?
- How efficient are these algorithms for large cities?
