# Degrees — Actor Connection Search (CS50 AI)

This project was completed as part of **CS50’s Introduction to Artificial Intelligence with Python**
(Harvard University).

It demonstrates the use of **graph search algorithms**, specifically **Breadth-First Search (BFS)**,
to solve the *Six Degrees of Kevin Bacon* problem.

## Overview
The goal of this project is to find the **shortest connection between two actors**
based on shared movie appearances.

Actors are modeled as nodes in a graph, and movies act as edges connecting them.
Using BFS ensures that the discovered path represents the minimum number of
degrees of separation.

## Key Concepts & Skills
- Graph modeling (actors as nodes, movies as edges)
- Breadth-First Search (BFS)
- Path reconstruction using parent pointers
- Efficient state exploration with visited tracking
- Working with real-world datasets (CSV files)

## How It Works
1. Load actor and movie data from CSV files
2. Build relationships between actors via shared movies
3. Apply BFS to explore connections level by level
4. Return the shortest movie–actor path between two people

## Usage
Run the program from the command line:

```bash
python degrees.py small
