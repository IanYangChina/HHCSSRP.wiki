The problem is hierarchically modeled by the MDPs as the exterior level, and the CCP model as the interior level such that the CCP model represents the criteria of scheduling but only cares for one single route each time, and the MDPs represents a process during which a caregiver will be chosen as an input to the CCP model at each state. Therefore, before it reaches the absorbing state which is either out of caregiver or out of demand, every single episode of the MDPs contains three events:
* observe the current state which is practically some information about the available targets to visit.
* take an action, that is, choose a caregiver.
* observe the reward according to the solution given by the algorithm that solves the CCP-MOOP model.

Four elements of the MDPs are defined.

1. The state set is defined according to the size-relationship between every two levels of the demands. Only two relationships are considered: ">=" and "<". For example, 6 sorts of relationships exist among 3 demand levels, and with 2 absorbing states representing the situations of being out of caregiver or demand there will be 8 states in total.
   * 0 d1 >= d2 >= d3
   * 1 d1 >= d3 >= d2
   * 2 d2 >= d1 >= d3
   * 3 d2 >= d3 >= d1
   * 4 d3 >= d1 >= d2
   * 5 d3 >= d2 >= d1
   * 6 no more demands
   * 7 no more nurses

2. The action set depends on the instance that provides caregivers with different numbers at different skill levels.

3. The transition probability is not necessary to be defined since we will be applying Q Learning which is model free.

4. The discount factor was set to 0.9 in this project.

5. The reward function is defined by the scalarisation of the two objectives.
   * ![](https://latex.codecogs.com/gif.latex?R%28s%2C%20a%29%3D%5CDelta%20d_%7Bs%2C%20a%7D-6%5Ccdot%20ln%28w_%7Bs%2C%20a%7D%29&plus;50)
   * in which ![](https://latex.codecogs.com/gif.latex?%5CDelta%20d_%7Bs%2C%20a%7D) is the number of fulfilled demands of the sub-solution, and ![](https://latex.codecogs.com/gif.latex?w_%7Bs%2C%20a%7D) is the total waiting time of the sub-solution.
   * note that, the sub-solution is a route given by the algorithm that solves the CCP.