Welcome to the ball-tracking-final20 wiki!

**Introduction**

This project was created to fulfill the requirements of the University at Buffalo's Computational Physics class final project.

The goal was to simulate a thrown ball's trajectory, create a matrix of the ball positions, and feed this matrix into an algorithm that would tell us where the ball was in each time frame.

To begin, let us state what the input to this algorithm is, the ball's trajectory matrix.

![](https://github.com/ubsuny/ball-tracking-final20/blob/main/Images/BallTraj.png)

This is a simple simulation of a ball being thrown, plotting its x (horizontal distance) vs its y (vertical distance) from the origin, each point representing a different timestamp.

The trajectory equations are basic kinematic equations from physics, $x=v_xt+\frac{1}{2}a_xt^2$, $y=v_yt+\frac{1}{2}a_yt^2$ and $t=\sqrt{\frac{2y_{max}}{a_y}}$

A square matrix was created for each time step.  A '1' was placed in the single position where the ball was located in each square frame, the rest of the matrix filled with zeros.

This matrix was the only piece of information to carry over to the tracking algorithm.

**The Tracking Algorithm**



