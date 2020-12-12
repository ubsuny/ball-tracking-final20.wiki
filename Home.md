# Welcome to the ball-tracking-final20 wiki!

## Background

This project was created to fulfill the requirements of the University at Buffalo's Computational Physics class final project.

Our goal is simple - to track the trajectory of the ball by feeding this matrix into an algorithm that will tell us the ball's location at each instance in time.

Let's begin with the physics, shall we?

This is a simple simulation of a ball being thrown. The ball's x-position (its horizontal distance from origin), and its y-position (vertical distance from origin), represents a point at '1' step in time. With time coming into the equation, the data entering our algorithm will be 3-dimensional and will represent a sequence of 'snapshots' of the ball's trajectory over time.

Below, we simulate the trajectory of a ball being thrown with a given set of initial conditions.

![](https://github.com/ubsuny/ball-tracking-final20/blob/main/Images/BallTraj.png)

The trajectory equations are basic kinematic equations from physics, ![](https://github.com/ubsuny/ball-tracking-final20/blob/main/Images/Kinematics.png)

The above equation is used to calculate both x and y separately. x = initial velocity of x * time + 0.5 * the acceleration in the x direction * time squared.  Of course, we know from physics that a ball throw will have no acceleration in the x direction, so the equation simplifies to x = initial velocity of x * time for as long as the ball hasn't hit the ground. For the y coordinate, y = initial velocity of y * time + 0.5 * the acceleration in the y direction * time squared.

 ![](https://github.com/ubsuny/ball-tracking-final20/blob/main/Images/tmax.png)

Where h is the maximum height obtained, and g is the acceleration due to gravity in the y direction.  This equation for t max, the time it takes for the ball to hit the ground, is actually multiplied by two as the path of the ball is symmetric and starts from ground, flies up to y max, and then falls down again.

A square matrix was created for each time step.  The ball's position was put into integer grid boxes, rounding its actual position out to the lower integer.  This was how the continuous data was made into a matrix of grid coordinates. A '1' was placed in the single position where the ball was located in each square frame, the rest of the matrix filled with zeros.

This matrix was the only piece of information to carry over to the tracking algorithm.

**The Tracking Algorithm**

The tracking algorithm was designed to take the matrix from the above simulation and feed out the coordinate in the trajectory matrix of where the ball was located in each time frame.  For each time frame of the square matrix, the ball's single location had a '1' and all other places a zero.  

The algorithm consists of the dot product, carried out in both orders, and summed.  To calculate where the ball's position is located, M being the matrix and z a matrix the size of the length of a side of the square matrix M, then the sum of the dot product of z and M in that order is the row coordinate of the ball, and the sum of the elements of the dot product of M and z in that order is the column coordinate of the ball.

Below is an example of the algorithm.

![](https://github.com/ubsuny/ball-tracking-final20/blob/main/Images/MatrixRow.png)

Above, b represents our square matrix M, and A represents z, a vector with elements numbered 0 to the size of the side of the square matrix M.
The result of the dot product of z and M is a column vector containing the number of the row of where the ball is located.  Summing this column vectors elements results in the exact single number of the ball's row position.  

![](https://github.com/ubsuny/ball-tracking-final20/blob/main/Images/MatrixColumn.png)

Finding the column of the ball's coordinate is the exact same procedure as finding the row with the one difference of switching the order of the dot product.

Below are the results of an example run, comparing the simulation data to the tracking algorithm:

![](https://github.com/ubsuny/ball-tracking-final20/blob/main/Images/ballComplete.png)

As can be seen from the above plot, it was successful.

## What computational solutions / algorithms are available?
**1. Scipy.sparse.find**
     TODO: Describe the algorithm.

**2. Particle Filtering Algorithm**
     TODO: Describe the algorithm.

**3. Convolutional Neural Networks**
     TODO: Describe the algorithm.

