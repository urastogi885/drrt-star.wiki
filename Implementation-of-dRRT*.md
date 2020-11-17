## Overview
This project is an implementation of the 3 algorithms described in the paper: [dRRT*: Scalable and Informed Asymptotically-Optimal Multi-Robot
Motion Planning](https://arxiv.org/pdf/1903.00994.pdf) in a 2D environment. The algorithms are:
- Discrete RRT (dRRT)
- Asymptotically Optimal Discrete RRT (ao-dRRT)
- dRRT*

The implementation of these algorithms can be found [here](https://github.com/urastogi885/multi-robot-mpnet).

ao-dRRT and dRRT* have shown to be scalable with low variance in first solution time for multi-robot planning. Therefore, they form an essential baseline for our research project on Multi-Robot Motion Planning using MPNet, where MPNet stands for [Motion Planning Networks](https://arxiv.org/abs/1806.05767). They will be used to draw a comparison with the multi-robot MPNet algorithm we are working on.

## Project members
- [Umang Rastogi](https://github.com/urastogi885/)
- [Toyas Dhake](https://github.com/ToyasDhake)

## What to mention
1. Challenges

## Results
We have tried to reproduce the first solution time graph and scalability table mentioned in the paper. 
<p align="center">
  <img src="https://github.com/urastogi885/multi-robot-mpnet/blob/main/results/original_first_solution_time_graph.PNG">
  <br><b>Figure 1 - Original 1st solution time results from the paper</b><br>
</p>

## Modifications
We implement in a 2D polygonal environment for 2 robots just as in the paper. However, we have modified the environment to check the performance of the algorithms mentioned in the paper map that has high collision probability in a region. The start points of the robots are at the corners of one side of the environment. The goal points of these robots are at the diagonally opposite corner of the environment with respect to their start positions. (See figure 1) Note that, as shown in figure 1, the robots have to pass a narrow central region where the robots face impending collision. We use the particular setup of the environment because of our plan to use a similar environment for our final project.