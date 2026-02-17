# Uninformed_Searches_Grid_Visualization
Course: AI 2002 – Artificial Intelligence 

Roll Numbers: 24F-3007, 24F-0509 

Project Overview 

AI-Pathfinder-Visualizer is a Python-based GUI application that visually demonstrates how different Artificial Intelligence search algorithms work on a 10×10 grid. 

Users can: 

Select a start node 

Select a target node 

Choose a search algorithm via keyboard shortcuts 

Watch the algorithm explore the grid in real time 

See the final path highlighted in purple 

This project helps in understanding core AI search techniques through real-time animation and state tracking. 

Features 

10×10 Interactive Grid: A clean interface built with Pygame for easy interaction. 

Strict Clockwise 6-Directional Movement: Custom neighbor logic that prioritizes moves in the following order: 

Up  

Right  

Bottom  

Bottom-Right (Main Diagonal)  

Left  

Top-Left (Main Diagonal)  

Real-time Animated Visualization: See the frontier (yellow) and explored set (light gray) expand dynamically. 

Color-Coded Grid States: Clear visual feedback for start (Green), target (Blue), and the final path (Purple). 

 

Algorithms Implemented 

Breadth-First Search (BFS): Explores level by level. It guarantees the shortest path in this unweighted environment. 

Depth-First Search (DFS): Explores as deeply as possible before backtracking. Uses a LIFO stack behavior. 

Uniform Cost Search (UCS): Expands the lowest-cost node first. In this grid, each step has a uniform cost of 1. 

Depth-Limited Search (DLS): A variation of DFS that stops at a pre-defined depth (Limit: 12) to avoid infinite paths. 

Iterative Deepening DFS (IDDFS): Repeatedly runs DLS with increasing depth limits, combining the benefits of BFS and DFS. 

Bidirectional Search: Starts searching from both the Start and Target nodes simultaneously, meeting in the middle to optimize search time. 

 

How to Use the Application: 

Run the Program: Ensure you have Pygame installed (pip install pygame). 

Set Start Node: Click any gray grid cell to place the Green (S) node. 

Set Target Node: Click another cell to place the Blue (T) node. 

Choose an Algorithm: Use the number keys on your keyboard: 

1: BFS | 2: DFS | 3: UCS 

4: DLS | 5: IDDFS | 6: Bidirectional 

Watch the Magic: The "Running..." status will show, and the path will appear automatically. 

Reset: Press R to clear the grid and start a new search. 

 
