# Graphical model of SLAM

Based on two common used assumptions, namely **the static world** and **the Markov assumption** , the structure of SLAM problem can be described as a dynamic Bayesian network(DBN).
![DBN of SLAM](https://github.com/HeSunPU/HeSunPU.github.io/blob/master/DBN_SLAM.png)
**Reference:** _[Grisetti, Giorgio, et al. "A tutorial on graph-based SLAM." Intelligent Transportation Systems Magazine, IEEE 2.4 (2010): 31-43.](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=5681215&tag=1)_

So the SLAM joint distribution of map and states is:

![joint SLAM state](http://mathurl.com/orgu84s.png)

This representation is called the **Rao-Blackwellization** , which inspires us that the SLAM problem can be computed as two separate parts, constructing the map from known states and observations(**map reconstruction**) and find the most likely states given observations and control inputs(**states alignment**).

# Map reconstruction

## Data structure - grid map
We use grid maps to model the environment of our dataset. Grid maps discretize the environment into grid cells. Each cell stores the probability that this cell is occupied.
![Grid Map Example](https://github.com/HeSunPU/HeSunPU.github.io/blob/master/grid_map.png)

## Algorithm
**Reference:**[High resolution maps from wide angle sonar](http://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=1087316)

**Basic assumption:**

1) Robot locations at each step ![](http://mathurl.com/qzupz8c.png) is known; 

2) Different cells are independent;

**Probabilistic modeling**

p(c) is the probability that the cell c is occupied by an obstacle. To generate the map, we need to calculate the probability of each cell based on background knowledge ![](http://mathurl.com/2fwxvrs.png) and ![](http://mathurl.com/qzupz8c.png). By Bayes' rule, we obtain

![](http://mathurl.com/p5kashx.png)

We assume that ![](http://mathurl.com/2fwxvrs.png) is independent from ![](http://mathurl.com/o6oc4cn.png) and ![](http://mathurl.com/p5u93u3.png)and use Bayes' rule again, we obtain

![](http://mathurl.com/phdftv7.png)

Furthermore assume that ![](http://mathurl.com/qzupz8c.png) does not carry any information about c if no observation ![](http://mathurl.com/2fwxvrs.png), which leads to

![](http://mathurl.com/pd347ab.png)

Through some mathematical work, we finally obtain the iteration algorithm,

![](http://mathurl.com/pjexzl8.png)

# States alignment
**Reference:**[Montemerlo, Michael, et al. "FastSLAM: A factored solution to the simultaneous localization and mapping problem." AAAI/IAAI. 2002.](http://www.aaai.org/Papers/AAAI/2002/AAAI02-089.pdf)

## Data structure
The basic idea of Rao-Blackwellized particle filter is to represent the joint distribution as a set of several particles. 
![](http://mathurl.com/nr7tyvj.png)
Each particle represents an assumption for the robot path. The more the number of particles, the better the set can represent the distribution.

## Algorithm
Assume we have N particles in total, at time k-1, the joint state is ![](http://mathurl.com/p9ew5wk.png):

**1. Draw a sample ![](http://mathurl.com/otzzrg5.png) for new time step and add it to the particle history;**

(1) Gaussian motion model![](http://mathurl.com/onet64l.png) ;

(2) Scan matching for the point cloud (ICP);

(3) Kalman filter or parameter-adaptive filter to correct the systematic error(left-directional bias here);

(4) Dynamic programming to find most possible pose - Viterbi algorithm;

(5) Dirichlet process or Gaussian mixture model(GMM) to estimate ![](http://mathurl.com/novwqf2.png)

**2. Renew sampled weight ![](http://mathurl.com/px6efdg.png);**

**3. Perform resampling;**

**4. For each particle, update the grid using the algorithm above.**


## Resampling
During resampling procedure, the particles with a low important weight ![](http://mathurl.com/ov5ugal.png) are replaced by particles with a high weight. To do automatically resampling, we consider an _efficient number of particles_ which was first introduced by Liu (["Metropolized independent sampling with comparisons to rejection sampling and importance sampling."](http://link.springer.com/article/10.1007/BF00162521)):

![](http://mathurl.com/qe2d684.png)

Calculate the _efficient number of particles_, when it is smaller than ![](http://mathurl.com/qzuaq3o.png), do **stochastic universal resampling**;


## Scan matching
**Iterative closest point(ICP)**

[http://www.princeton.edu/~hesun/icp_real.gif](http://www.princeton.edu/~hesun/icp_real.gif)

[ https://youtu.be/_234wNp0ssU]( https://youtu.be/_234wNp0ssU)

**Sum of gaussian optimization**

![](http://mathurl.com/pqwbh8z.png)



## Experiment
Here we set the proposal distribution as ![](http://mathurl.com/nf95oef.png), as FastSLAM 1.0 does in reference.

[results before icp](https://youtu.be/ZO83858FyaE)

[result after icp](https://youtu.be/XDe5OkRfGEA)

Problems without resampling: 

**As we only use current observation to do weight update, some bad particles can be over-qualified if they perform well in close states.**. 
