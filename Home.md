# What is the Ex2 project?
***
The Ex2 project essentially makes a Pokémon game that is based on directed weighted graphs.

How?

The user sends the server the number of the level they want constructed. (there are 24 options ranging from 0 to 23.)
The server in return sends a Json file that contains all the information about the construction of the graph. (ie. how many nodes it has, what edges exist, what nodes are connected to one another and what the weight of each edge is.)

The algorithm in the background takes the Json file and creates the actual graph with the given information from the server.
Then it assigns the starting positions for each agent before actually starting the game.

The goal is to have agents try and catch the most Pokémons within a given amount of time. (predetermined by the server at the start of the level.)

## What problem does Ex2 come to solve?
***
The project tries to solve the a simplified version of the Traveling Salesman Problem, by finding the shortest path between any starting node and an end node using Dijkstra's algorithm. (without the restriction of traversing every city only once.)

## Links that may provide context for the project:
***
[Travelling Salesman Problem](https://en.wikipedia.org/wiki/Travelling_salesman_problem)

[Dijkstra's Algorithm](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm)

[Breadth-First Search](https://en.wikipedia.org/wiki/Breadth-first_search)

[Directed Weighted Graphs](https://en.wikipedia.org/wiki/Directed_graph)