Chance Constrained Programming is a Stochastic Programming Model that has some equations restricting that some events will or will not happen with given probabilities. In this problem two chance contraints are employed; one for limiting the waiting time and another for limiting the workload.

With all constraints, two objective functions are to be achieved. That is to maximize the fulfilled demands and minimize the total waiting time for each route:
* ![](https://latex.codecogs.com/gif.latex?Max%20%5Csum_%7Bn%2Cm%2Ci%2Cj%7Dx_%7Bijk%7D%5E%7Bnm%7D%2C%5Cforall%20k%5Cin%20K)
* ![](https://latex.codecogs.com/gif.latex?Min%5Csum_%7Bm%2C%20j%7D%20x_%7Bijk%7D%5E%7Bnm%7D%5Ccdot%20w_%7Bjk%7D%5E%7Bm%7D%2C%5Cforall%20n%20%5Cin%20N_%7Bi%7D%2Ci%20%5Cin%20I%2C%20k%20%5Cin%20K)

The chance constraint of waiting time indicates that with at least a probability *__α__*, any nurse/caregiver is not allowed to choose a job that may cause a waiting time that is more than the waiting limitation *__C__*.
* ![](https://latex.codecogs.com/gif.latex?Pr%5Cleft%20%5C%7B%20w_%7Br_%7Bn&plus;1%7D%7D%20%5Cleq%20C%20%5Cright%20%5C%7D%5Cgeq%20%5Calpha%20%2C%20%5Cforall%20r_%7Bn&plus;1%7D%20%5Cin%20R_%7Bk%7D%2C%20k%20%5Cin%20K)

The chance constraint of workload indicates that with at least a probability *__β__*, any nurse/caregiver is not allowed to work longer than the limitation *__W__*.
* ![](https://latex.codecogs.com/gif.latex?Pr%5Cleft%20%5C%7B%20T_%7Bk%7D%20%5Cleq%20W%20%5Cright%20%5C%7D%5Cgeq%20%5Cbeta%20%2C%20%5Cforall%20k%20%5Cin%20K)

One popular method to solve the chance constrained programming model is to transform the stochastic constraints into their deterministic equivalents:
* ![](https://pic3.zhimg.com/80/v2-c4e3af2e43ac3bf29c9d45e61206ce37_hd.jpg)
* ![](https://pic3.zhimg.com/80/v2-7670667e8b610aea82f7a9ba129fd24e_hd.jpg)

The transformations are workable only with the assumption that the outcome of the action chosen at current situation is only related to the present and the action, which is the popular _Markovian Property_. Note that the notations used in the chance constraints are different from those used in the objective functions only for clear explanations. 

Notations:
* ![](https://latex.codecogs.com/gif.latex?x_%7Bijk%7D%5E%7Bnm%7D) Decision variable, equals to 1 when caregiver _k_ is planned to move from target _i_ after finishing job _n_, to _j_ for executing job _m_.  And it equals to 0 otherwise.
* ![](https://latex.codecogs.com/gif.latex?w_%7Bik%7D%5E%7Bn%7D) Waiting time caused by a caregive _k_ before executing job _n_ for target _i_.
* ![](https://latex.codecogs.com/gif.latex?R_%7Bk%7D) A route followed by caregiver _k_, ![](https://latex.codecogs.com/gif.latex?R_%7Bk%7D%3D%5Cleft%20%5C%7B%20r_%7Bn%7D%7Cn%3D0%2C%201%2C%202%2C%20...%2C%200%20%5Cright%20%5C%7D)
* ![](https://latex.codecogs.com/gif.latex?r_%7Bn%7D) A node of route ![](https://latex.codecogs.com/gif.latex?R_%7Bk%7D). ![](https://latex.codecogs.com/gif.latex?r_%7B0%7D) is the depot as defined, which is the start and end of any route.
* ![](https://latex.codecogs.com/gif.latex?w_%7Br_%7Bn&plus;1%7D%7D) Waiting time of caregiver _k_ at node ![](https://latex.codecogs.com/gif.latex?r_%7Bn&plus;1%7D) within route ![](https://latex.codecogs.com/gif.latex?R_%7Bk%7D), ![](https://latex.codecogs.com/gif.latex?w_%7Br_%7B0%7D%7D%3D0)
* ![](https://latex.codecogs.com/gif.latex?T_%7Bk%7D) Workload of caregive _k_
* ![](https://latex.codecogs.com/gif.latex?t_%7Br_%7Bn%7D%7D) Arriving time at node ![](https://latex.codecogs.com/gif.latex?r_%7Bn%7D)
* ![](https://latex.codecogs.com/gif.latex?tc_%7Br_%7Bn%7D%20r_%7Bn&plus;1%7D%7D) Travelling time from node ![](https://latex.codecogs.com/gif.latex?r_%7Bn%7D) to node ![](https://latex.codecogs.com/gif.latex?r_%7Bn&plus;1%7D) in route ![](https://latex.codecogs.com/gif.latex?R_%7Bk%7D)
* ![](https://latex.codecogs.com/gif.latex?dc_%7Br_%7Bn%7D%7D) Expected service time at node ![](https://latex.codecogs.com/gif.latex?r_%7Bn%7D) when the service delivered by caregiver _k_
