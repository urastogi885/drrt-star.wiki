# Welcome to the [dRRT*: Scalable and Informed Asymptotically-Optimal Multi-Robot Motion Planning](https://arxiv.org/pdf/1903.00994.pdf) wiki!

Project members - Umang Rastogi, Toyas Dhake

## What to mention
1. Modifications made to the original implementation in the paper: changes in map and algorithm
2. Results

## Modifications
We implement in a 2D polygonal environment for 2 robots just as in the paper. However, we have modified the environment to check the performance of the algorithms mentioned in the paper map that has high collision probability in a region. The start points of the robots are at the corners of one side of the environment. The goal points of these robots are at the diagonally opposite corner of the environment with respect to their start positions. (See figure 1) Note that, as shown in figure 1, the robots have to pass a narrow central region where the robots face impending collision. We use the particular setup of the environment because of our plan to use a similar environment for our final project.