


## Initial Prediction


XG Boost for classification starts with a initial prediction in log odd scale 
usually it is,

$$P = \frac{\sum y_i}{n}$$

$$\therefore F_0(x) = \log{(\frac{p}{1-p})}$$




## Building [[Decision Tree |Trees]]

Similar to XG Boost For Regression , it starts with a single leaf , all the residual goes there

then we calculate the similarity score,

$$\text{similarity score} = \frac{(\sum Residuals)^2}{\sum [\text{previous probability} * (1 - \text{previous probability})] + \lambda}$$


> [!important] Here $\lambda$ is a regularization parameter , which reduces the sensitivity of models prediction to individual observations

Now we need to find if we can do better job clustering similar residual 
we select every split and calculate their similarity score , and select the split with the highest similarity score.

$$Gain = Left_{similarity} + Right_{similarity} - Root_{similarity}$$

> [!note] We aren't necessarily clustering observations with similar features or similar residuals. We're finding splits that group observations whose gradients can be corrected effectively by a common leaf weight


We continue splitting these node , until we reach maximum depth or it i stopped by some other parameters like minimum no of residual to split

> [!important] **XG Boost  has a threshold for the minimum no of residual in each leaf , the minimum no of residual in each leaf is determined by calculating Cover**


 $$Cover = \sum [\text{previous probability} * (1 - \text{previous probability})]$$

***By default the minimum value for Cover is 1 that means by default we can have as few as 1 residual per leaf***

If the cover for a leaf is less than the default value of cover XG Boost will not allow that leaf






## Pruning The Tree


Just like in regression , We prune by calculating the difference between

Gain associated with the lowest branch and a number we pick for $\gamma$

If the difference is positive we would not prune the branch but if the difference is negative we will prune the branch 


## Output Value for Leaf

For classification the output value for leaf is 


$$Output_{value} = \frac{(\sum Residuals)}{\sum [\text{previous probability} * (1 - \text{previous probability})] + \lambda}$$



## Updating our initial prediction 

we update by adding the prediction from new tree to our initial log odd prediction
then we convert it to probability using the sigmoid function and we update our residual
$$F_{new} = F_0(x) + \eta F_1(x)$$



where $\eta$ is our learning rate

## Build more trees

Now we repeat the process and build more trees and update prediction till we reach maximum number of trees.

the our final prediction becomes 



$$F(x) = F_0(x) + \eta \sum F_i(x)$$
$$ P(y=1|x)=\sigma(F(x)) $$





