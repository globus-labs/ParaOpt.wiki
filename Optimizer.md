Optimizer provides the set of configuration for next trial. To satisfy different requirements, we have four searching methods:
* GridSearch
* RandomSearch
* CoordinateSearch
* BayesianSearch

There is no stopping criteria for GridSearch. The stopping criteria for the other three search includes:
* meet certain searching step
* use up certain searching time
* cannot find better value for a certain step

#### GridSearch
[Grid search](https://github.com/globus-labs/ParaOpt/blob/Chaofeng_modification/paropt/optimizer/grid_search.py) will visit all points in the search space.

#### RandomSearch
[Random search](https://github.com/globus-labs/ParaOpt/blob/Chaofeng_modification/paropt/optimizer/random_search.py) will randomly select points in the search space as the configuration for next trial.

#### CoordinateSearch
[Coordinate search](https://github.com/globus-labs/ParaOpt/blob/Chaofeng_modification/paropt/optimizer/coordinate_search.py) uses coordinate descent as the optimizing method. It start from on random point, and search in an arbitrary dimension(only change the value in this dimension without changing others). Then it start from the point with best performance in that dimension, and search in another dimension for next iteration. It repeats this process until some criteria is met.

#### BayesianSearch
[Bayesian search](https://github.com/globus-labs/ParaOpt/blob/Chaofeng_modification/paropt/optimizer/bayesian_optimizer.py) uses Bayesian Optimization(BO) as the optimizing method. This method builds a Bayesian model that tries to simulate the objective function in search space based on historical results. Each time a new trial is finished, BO will update the model to get closer to the objective function. The selection for next step is based on the predicting model and the uncertainty about the prediction. Methods that are widely used includes Upper Confidential Bound(UCB) and (EI).