The problem is hierarchically modeled by the MDPs as the exterior level, and the CCP model as the interior level such that the CCP model represents the criteria of scheduling but only cares for one single route each time, and the MDPs represents a process during which caregivers will be chosen as inputs to the CCP model. Therefore, before it reaches the absorbing state which is either out of caregiver or out of demand, every single episode of the MDPs contains three events:
* observe the current state which is practically some information about the available targets to visit.
* take an action, that is, choose a caregiver.
* observe the reward according to the solution given by the ACO algorithm that solves the CCP model.

Four elements of the MDPs are defined.

1. The state is defined according to the size-relationship between every two levels of the demands and how many times a specific relationship has appeared. Only two relationships are considered: ">=" and "<". For example, 6 sorts of relationships exist among 3 demand levels, and with 2 absorbing states representing the situations of being out of caregiver or demand there will be 20 states in total.
   * S - relationship, appearing times
   * 00 - d1 >= d2 >= d3, once
   * 01 - d1 >= d2 >= d3, twice
   * 02 - d1 >= d2 >= d3, three times and more
   * 03 - d1 >= d3 >= d2, once
   * 04 - d1 >= d3 >= d2, twice
   * 05 - d1 >= d3 >= d2, three times and more
   * 06 - d2 >= d1 >= d3, once
   * 07 - d2 >= d1 >= d3, twice
   * 08 - d2 >= d1 >= d3, three times and more
   * 09 - d2 >= d3 >= d1, once
   * 10 - d2 >= d3 >= d1, twice
   * 11 - d2 >= d3 >= d1, three times and more
   * 12 - d3 >= d1 >= d2, once
   * 13 - d3 >= d1 >= d2, twice
   * 14 - d3 >= d1 >= d2, three times and more
   * 15 - d3 >= d2 >= d1, once
   * 16 - d3 >= d2 >= d1, twice
   * 17 - d3 >= d2 >= d1, three times and more
   * 18 - no more demands
   * 19 - no more nurses

2. The action set depends on the instance that provides caregivers with different numbers at different skill levels. An action to be taken is a specific skill level at which there are caregivers available.

3. The transition probability is not necessary to be defined since we will be applying Q Learning which is model free.

4. The reward function is * ![](https://latex.codecogs.com/gif.latex?R%28s%2Ca_s%29%3D%5Cleft%5C%7B%5Cbegin%7Bmatrix%7D%20%5Cfrac%7B1000%5Ccdot%20d_s%7D%7B20%5Ccdot%28w&plus;10%29&plus;d_s%7D%2C%20s%5Cneq%20s_e%2C%20w%5Cin%20%5B0%2CW%5D%2Cd_s%5Cin%20%5B0%2CD%5D%20%5C%5C%20%5C%5C%20%5Cfrac%7B1500%7D%7Bd_e&plus;2%7D%2C%20s%3Ds_e%2C%20d_e%5Cin%20%5B0%2CD%5D%20%5Cend%7Bmatrix%7D%5Cright.)

   in which,
   * **w** is the waiting time of a sub-solution, which is a route given by the ACO algorithm that solves the CCP;
   * **Se** is the absorbing states where there is no demand or caregiver left;
   * **ds** is the number of fulfilled demands of the sub-solution;
   * **de** is the number of unfulfilled demands given the final solution