Chance Constrained Programming is a Stochastic Programming Model that has some equations restricting that some events will or will not happen with given probabilities. In this problem two chance contraints are employed; one for limiting the waiting time and another for limiting the workload.

With all constraints, two objective functions are to be achieved. That is to maximize the fulfilled demands and minimize the total waiting time for each route:
* ![](https://latex.codecogs.com/gif.latex?Max%20%5Csum_%7Bn%2Cm%2Ci%2Cj%7Dx_%7Bijk%7D%5E%7Bnm%7D%2C%5Cforall%20k%5Cin%20K)
* ![](https://latex.codecogs.com/gif.latex?Min%20%5Csum_%7Bn%2Ci%7Dw_%7Bik%7D%5E%7Bn%7D%2C%5Cforall%20k%5Cin%20K)

The chance constraint of waiting time means that with at least a probability *__α__*, any nurse/caregiver is not allowed to choose a job that may cause a waiting time that is more than the waiting limitation *__C__*.
* ![](https://pic4.zhimg.com/80/v2-bdf21aec19a69fa65b036d878e3c55f6_hd.jpg)

The chance constraint of workload means that with at least a probability *__β__*, any nurse/caregiver is not allowed to work more than the limitation *__W__*.
* ![](https://pic2.zhimg.com/80/v2-e805d4956a18049e688c3c7fb944eab2_hd.jpg)

One popular method to solve the chance constrained programming model is to transform the stochastic constraints into their deterministic equivalents:
* ![](https://pic3.zhimg.com/80/v2-c4e3af2e43ac3bf29c9d45e61206ce37_hd.jpg)
* ![](https://pic3.zhimg.com/80/v2-7670667e8b610aea82f7a9ba129fd24e_hd.jpg)

The transformations are workable only with the assumption that the outcome of the action chosen at current situation is only related to the present and the action, which is the popular _Markovian Property_. Note that the notations used in the chance constraints are different from those used in the objective functions only for clear explanations. 

Notations:
* ![](https://latex.codecogs.com/gif.latex?x_%7Bijk%7D%5E%7Bnm%7D) Decision variable, equals to 1 when caregiver _k_ is planned to move from target _i_ after finishing job _n_, to _j_ for executing job _m_.  And it equals to 0 otherwise.
* ![](https://latex.codecogs.com/gif.latex?w_%7Bik%7D%5E%7Bn%7D) Waiting time caused by a caregive _k_ before executing job _n_ for target _i_.

