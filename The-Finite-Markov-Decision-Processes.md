The problem is hierarchically modeled by the MDPs as the exterior level, and the CCP-MOOP model as the interior level such that the CCP-MOOP model represents the criteria given above but only cares for one single route each time, and the MDPs represents a process during which a caregiver will be chosen as an input to the CCP-MOOP model at each state. Therefore, before it reaches the absorbing state which is either out of caregiver or out of demand, every single episode of the MDPs contains three events:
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
![](http://www.HostMath.com/Show.aspx?Code=%5Cfrac%7B-b%5Cpm%5Csqrt%7Bb%5E2-4ac%7D%7D%7B2a%7D)
2. The action set depends on the instance that provides caregivers with different numbers at different skill levels.
   * 1, 2, 3, ..., n

3. The transition probability is not necessary to be precisely given since we will be applying Q Learning which is model free.

4. The reward function is defined by the scalarisation of the two objectives.
   * r = fd - ln(twt^6) + 50)
   * in which fd is the number of fulfilled demands of the sub-solution, and twt is the total waiting time of the sub-solution.
   * note that, the sub-solution is a route given by the algorithm that solves the CCP-MOOP.