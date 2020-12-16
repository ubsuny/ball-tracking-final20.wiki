# Welcome to the ball-tracking-final20 wiki!

## Background

This project was created to fulfill the requirements of the _University at Buffalo's Computational Physics_ class final project.

Our goal is simple - to develop an algorithm that can track the trajectory of the ball. However, before we can jump into this, we need to possess a solid understanding of what object tracking is.

### Object Tracking

What does object tracking consist of?

The goal of object tracking is to have the ability to detect the presence of an object, while also being able to track the object across multiple frames. Below are a few examples of object detection algorithms.

Examples of Object Detection algorithms:
1. Edge Detection
2. Scale-Invariant Feature Transform (SIFT)
3. Speeded Up Robust Feature (SURF)
4. Fast R-CNN

With so many algorithms to choose from, we must develop (or choose) one that makes sense for our problem. Our problem is relatively simple, we wish to track the trajectory of the ball. This problem in particular is something that is very easy for us to solve. We can simply represent the ball as a '1', with all other entries being zero. In that case, we'd be dealing with a sparse matrix. We can take advantage of this structure, allowing us to find the element with relative ease.

To further illustrate our problem, let's take a look at the physics, shall we?

## Derive the Physics

This is a simple simulation of a ball being thrown. The ball's x-position (its horizontal distance from origin), and its y-position (vertical distance from origin), represents the ball's position at an instant in time. With time coming into the equation, the data entering our algorithm will be 3-dimensional and will represent a sequence of 'snapshots' of the ball's trajectory over time.

Below, we simulate the trajectory of a ball being thrown with a given set of initial conditions.

![](https://github.com/ubsuny/ball-tracking-final20/blob/main/Images/BallTraj.png)

The trajectory equations are basic kinematic equations from physics,![](https://github.com/ubsuny/ball-tracking-final20/blob/main/Images/kinematic1.png "width=1mm")

The above equation is used to calculate both x and y separately. x = initial velocity of x * time + 0.5 * the acceleration in the x direction * time squared.  Of course, we know from physics that a ball throw will have no acceleration in the x direction, so the equation simplifies to x = initial velocity of x * time for as long as the ball hasn't hit the ground. For the y coordinate, y = initial velocity of y * time + 0.5 * the acceleration in the y direction * time squared.

![](https://github.com/ubsuny/ball-tracking-final20/blob/main/Images/time.png)

Where h is the maximum height obtained, and g is the acceleration due to gravity in the y direction.  This equation for t max, the time it takes for the ball to hit the ground, is actually multiplied by two as the path of the ball is symmetric and starts from ground, flies up to y max, and then falls down again.

A square matrix is created for each time step.  The ball's position is put into integer grid boxes, rounding its actual position out to the lower integer.  Essentially, we're discretizing the data.  A '1' was placed in the single position where the ball was located in each square frame, the rest of the matrix filled with zeros.

This matrix was the only piece of information to carry over to the tracking algorithm.

## What computational solutions / algorithms are available?
**1. Scipy.sparse.find(A)**

References: [see here](https://docs.scipy.org/doc/scipy/reference/generated/scipy.sparse.find.html)

This algorithm sits within the scipy.sparse package. As a result, it only operates on sparse matrices - returning the indices of the nonzero element 'A'. By being a method within the sparse matrix class, it can take advantage of the way in which the sparse matrices are stored. This is very important since sparse matrices have the potential to reduce the complexity of 'finding' an element. Instead of iterating through each column and each row, we can take advantage of the structure of the matrix.

In our problem, we're tasked with finding the nonzero element of matrix - the indices of the element being the ball's trajectory at an instance in time. In regard to finding the nonzero element and retrieving the ball's position, this method is perfect. More specifically, since we are looking for a single nonzero element, we don't have to worry about running into an error (e.g. having multiple nonzero elements with the same value).

### Pros and Cons:
_Pros:_
* The method is easy to implement
* Since it's implemented in scipy, it utilizes an accelerated library, translating into computational efficiency

_Cons:_
* Has very limited use
* Deals with sparse matrices, applications of interest to us (e.g. object tracking) aren't sparse typically

**2. Particle Filtering Algorithm**

References: [see here](https://towardsdatascience.com/particle-filter-a-hero-in-the-world-of-non-linearity-and-non-gaussian-6d8947f4a3dc)
     
This algorithm is more complex than the one listed above. It differs in that it has a broader range of applications, as well as possessing the ability to operate on a video sequence (e.g. if we're dealing with a video sequence in color, this algorithm is better equipped to help us with tracking the movement of an object).
     
In the Particle Filtering Algorithm, the set of 'particles' represent the posterior distribution of some stochastic process. In our case, this stochastic process is the trajectory of the ball. Each particle has an associated weight, which tells us about the likelihood of that particle being sampled by the probability density function. In our problem, each state represents the position of the ball at a given time instance.

Below is a graphic which explains the thought process behind the Particle Filtering Algorithm:

![](https://github.com/ubsuny/ball-tracking-final20/blob/main/Images/ParticleFilterGraphic.png)

In the image above, each of these distributions occur at a specific time step.

For a nonlinear and non-Gaussian models, we need to approximate the posterior distribution. Below, the posterior distribution is approximated as 

![](https://github.com/ubsuny/ball-tracking-final20/blob/main/Images/posterior.png)

Where xk is the indicative of the state at time instance t, wk is the weight matrix for state xk at time instance t, deltak is the Dirac-delta function for xk, and Nk is the total # of particles at state k.

### Pros and Cons:
_Pros:_
* Can operate on video sequences
* Works for high-dimensional systems

_Cons:_
* Computationally expensive
* Difficult to measure performance of Particle Filter

**3. Simple Online and Real-Time Tracking (SORT) algorithm**

References: [see here](https://arxiv.org/abs/1602.00763)

This algorithm can track multiple objects efficiently, allowing for online and realtime applications. Additionally, it combines the basic principles of the Kalman Filter and Hungarian algorithm.

The methodology is as follows:
* Detection - utilizes the Faster Region Convolutional Neural Network framework
* Propagate Objects into Future Frames - once detected, bounding boxes are used to update the target state via a Kalman Filter
* Associate Current Detections and w/ Existing Objects - Assignment is solved via the Hungarian algorithm 
* Manage the Lifespan of Tracked Objects 

### Pros and Cons
_Pros:_
* Can track multiple objects
* High-accuracy

_Cons:_
* Computationally expensive

## Are there any analytical solutions?
   
For our particular problem, yes. An analytical solution can be derived from the kinematic equations, this is simply due to the nature of our problem. When it comes to finding an analytical solution to tracking a ball being kicked around in a video, I highly doubt that one would exist. 

## What do we use?
**The Tracking Algorithm**

The tracking algorithm was designed to take the matrix from the above simulation and feed out the coordinate in the trajectory matrix of where the ball was located in each time frame.  For each time frame of the square matrix, the ball's single location had a '1' and all other places a zero.  

The algorithm consists of the dot product, carried out in both orders, and summed.  To calculate where the ball's position is located, M being the matrix and z a matrix the size of the length of a side of the square matrix M, then the sum of the dot product of z and M in that order is the row coordinate of the ball, and the sum of the elements of the dot product of M and z in that order is the column coordinate of the ball.

Below is an example of the algorithm:

![](https://github.com/ubsuny/ball-tracking-final20/blob/main/Images/MatrixRow.png)

Above, b represents our square matrix M, and A represents z, a vector with elements numbered 0 to the size of the side of the square matrix M. The result of the dot product of z and M is a column vector containing the number of the row of where the ball is located. Summing this column vectors elements results in the exact single number of the ball's row position.  

![](https://github.com/ubsuny/ball-tracking-final20/blob/main/Images/MatrixColumn.png)

Finding the column of the ball's coordinate is the exact same procedure as finding the row with the one difference of switching the order of the dot product.

Below are the results of an example run, comparing the simulation data to the tracking algorithm:

![](https://github.com/ubsuny/ball-tracking-final20/blob/main/Images/ballComplete.png)

As can be seen from the above plot, it was successful.

Some error is evident in this system.  This is due to the fact that to make a continuous number line fit into a discrete matrix, we rounded the x and y coordinates down in order to have them fit in a matrix box.  Each matrix box is an integer value, so the decimal of the coordinates was erased.  This however gives us a well defined maximum average error of 0.5, half the size of a matrix box, across the board. However, the maximum error possible for a single box is .99999 repeating, as we rounded down to the nearest integer in constructing the matrix.

## Why do we use this?

This algorithm was chosen (and developed) for a very specific application - tracking the trajectory of a ball. One advantage to formulating the problem this way (i.e. the ball being represented as a '1' within a matrix) is that we don't have to worry about this such as edge detection, inclusions, blurs, etc. Additionally, due to the nature of our problem, we're able to approximate the position of the ball by tying its coordinates with the indices of the matrices.

## Comparison of our algorithm to numpy/scipy implementations:

Our algorithm does the exact same thing as numpy.nonzero, which returns the indices of the nonzero elements of a matrix.  Both are very fast algorithms.  As we were unable to find a source on how exactly numpy.nonzero works, we are unable to offer further comparison.

# References

1. Documentation on scipy.sparse.find() : https://docs.scipy.org/doc/scipy/reference/generated/scipy.sparse.find.html

2. Article with useful information on Particle Filters: https://towardsdatascience.com/particle-filter-a-hero-in-the-world-of-non-linearity-and-non-gaussian-6d8947f4a3dc

3. Simple Online and Real-Time tracking (SORT) algorithm: https://arxiv.org/abs/1602.00763

4. A brief overview of the dot product: https://tutorial.math.lamar.edu/classes/calcii/dotproduct.aspx

5. An overview of Numpy's nonzero function: https://numpy.org/doc/stable/reference/generated/numpy.nonzero.html

