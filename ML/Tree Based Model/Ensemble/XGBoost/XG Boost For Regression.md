


## Initial prediction

Initial prediction can be anything but in original XGBoost, XGBoost generally uses an initial prediction based on the objective function.

If we are using MSE as our loss function then our initial prediction is the mean of the target values.

SO , 
$$\therefore F_0(x) = 0.5$$
Then we calculate Residuals and add it to our dataset. The residual we calculate depends on the gradient and hessian of our objective function.
## Build Trees

Just like regular Gradient Boost Xg boost also builds Regression [[Decision Tree|Trees]] , but its method of building *Regression Trees* are different from that of unextreme gradient boosting.


**The most common way to build a regression tree in XG Boost**

Each tree starts as just a leaf  and all of the residual go that leaf


Now we calculate a Quality/Similarity score for the residual 

$$\text{Similarity Score} =\frac{\text{Sum of the residual, Squared }}{\text{Number of residual } + \lambda} $$

> [!info] $\lambda$ is a regularization parameter, which means that is is intended to reduce the predictions's sensitivity to individual observations.



Now our job is the find whether we can do a better job clustering the similar residual if we split them into two groups 


Now we select a split and  divide the residuals into two new nodes 
then we calculate the similarity score for each node

> [!important] When the residual in a node is very different they cancel each other out and the similarity score is relatively small . In contrast , when the residuals are similar or there is just one of them , they do not cancel out and the similarity score is relatively large.

$\lambda$ will prevent the model from overfitting the data easily


Now we quantify how much better the leaves cluster similar residual than the root 
by calculating  Gain of splitting the residual into two groups 

$$Gain = Left_{similarity} + Right_{similarity} - Root{similarity}$$

then we do the same for all the other split , and select the one which has the highest Gain as our optimal split question

The we split these newly created node into further nodes if possible until we reach our desired depth  or our min split condition stops it or our node gets only one residual 

> [!note] XG Boost uses a term called Cover to determine minimum no of residuals in each leaf , it is called cover

$$Cover = \text{No of residuals}$$

If the cover for a leaf is less than the default value of cover XG Boost will not allow that leaf
Hence we create our first [[Decision Tree]] in Xg Boost with this process


## Pruning the tree


After building a Tree in XG Boost we can prune it 

We prune a tree in XG Boost based on its gain values

for this we have a pruning parameter called $\gamma$ . I*t represents the minimum loss reduction required to justify adding another leaf.*

we start by selecting a value for $\gamma$


we then calculate the difference between the Gain associated with the lowest *branch* in tree and the value for $\gamma$

$$Gain - \gamma$$

> [!important] If the difference between the Gain and $\gamma$ is negative we remove that branch and if the difference is positive we will keep that branch



Pruning in XG Boost can be extreme. Xg boost can prune the entire tree and leave us with just the initial prediction 

One cause for extreme pruning can be a high value associated with $\lambda$

> [!note] if we enabled pruning in XG Boost , it can still prune branches off even when $\gamma$ is set to 0 because our Gain it self can be negative






## Output value

For Xg Boost Trees the output value of a leaf is 

$$\text{output value} = \frac{\text{Sum of residuals}}{\text{Number of Residuals} + \lambda}$$


## Making Predictions


Just like Normal Gradient Boost Xg Boost makes new predictions starting from initial prediction 

$$F_{new} = F_0(x) + \eta F_1(x)$$

In XGBoost the default value for learning rate $\eta$ is $0.3$


Now we keep building more trees , till our residuals are really small or we have reached our maximum number. 




# Mathematical Details 





