

KNN stands from K Nearest Neighbor


Unlike linear , regression or logistic regression where we find a linear predictor by optimizing a loss function . KNN uses a different method

KNN is called a **lazy learning algorithm** because it doesn't perform an explicit parameter optimization phase during training.


unlike linear or logistic regression KNN does not learn any parameter. 

**KNN delays most of its computation until prediction time. It doesn't actually learn new parameters during prediction.**

The only hyperparameter we control is the K , which decides how many neighbor should the model consider during prediction

## Working of KNN

KNN still has a training phase in which it stores the dataset and potentially builds a search structure. It simply doesn't learn model parameters through loss optimization.

- It stores the training observations.
    
- When a new observation arrives, it calculates distances to the stored observations.
    
- It uses the nearest observations to make a prediction.
    

when a new observation arrives

Given K = 3

The model first finds the Euclidean Distance from every other data point(observation) 

then it looks at the nearest 3 observation to our current observation and our prediction will be what those observation belongs to , or what majority of those 3 observations belongs to.



For a given observation the model looks at it nearest neighbors , it says the current observation must belong to the class ,which its most similar observation also belong .


For regression it predicts the mean value of its neighbor's target value 



Also, Euclidean distance isn't the only distance metric. KNN can use:

- Euclidean distance
$$
d = \sqrt{(x_1 - x_2)^2 + (y_1 - y_2)^2}
$$
    
- Manhattan distance
$$
\sum_{i = 1}^n |x_i - y_i |
$$
    
- Minkowski distance

$$
D(A,B) = (\sum _{i = 1}^n |a_i - b_i|^p)^{\frac{1}{p}}
$$
    
- Hamming distance (particularly for categorical/binary features)
> [!info] **Hamming distance** is the number of positions where two equal-length strings, numbers, or sequences have different symbols  . For binary strings, it equals the number of `1`s in their bitwise XOR (`a ^ b`).
## Advantage of KNN


- KNN can be a really good predictor if the given data is divide into classes of similar observations
- Since it looks at other similar observation before making prediction it has good chance of generalization if the data isn't full of exceptions or rare cases
- It is really intuitive and easy to understand + easy to implement


## Disadvantage of KNN


- It fails to correctly recognize rare cases 
- Units of features can effect the prediction , so it is preferred to perform feature scaling before training a KNN model.








> [!important] the optimal value for K is selected by performing [[cross validation]]