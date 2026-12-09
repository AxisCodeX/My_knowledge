

KNN stands from K Nearest Neighbor


Unlike linear , regression or logistic regression where we find a linear predictor by optimizing a loss function . KNN uses a different method



unlike linear or logistic regression KNN does not learn any parameter. 

In KNN our model learns during prediction.

The only hyperparameter we control is the K , which decides how many neighbor should the model consider during prediction

## Working of KNN


Given K = 3

The model first finds the Euclidean Distance from every other data point(observation) 

then it looks at the nearest 3 observation to our current observation and our prediction will be what those observation belongs to , or what majority of those 3 observations belongs to.



For a given observation the model looks at it nearest neighbors , it says the current observation must belong to the class ,which its most similar observation also belong .



## Advantage of KNN


- KNN can be a really good predictor if the given data is divide into classes of similar observations
- Since it looks at other similar observation before making prediction it has good chance of generalization if the data isn't full of exceptions or rare cases
- It is really intuitive and easy to understand + easy to implement


## Disadvantage of KNN


- It cannot quite capture the underlying pattern of the given data set
- It fails to correctly recognize rare cases 
- It can potential underfit if the relation between the target and input variable are complex 







> [!important] the optimal value for K is selected by performing [[cross validation]]