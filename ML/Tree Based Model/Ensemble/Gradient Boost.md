
Gradient Boost is an ensemble machine learning algorithm that builds tree sequentially where each tree tries to learn the remaining error from the previous prediction.

Gradient Boosting is a ensemble model i.e it build multiple weak learners sequentially and aggregates the prediction from all the weak model to make a reliable  prediction 


**In more technical term, Each successive tree attempts to correct the errors made by the current ensemble by fitting the negative gradient of the loss function.

Unlike Ada Boost where each observation receives a *sample weight* gradient boost optimizes a chosen  loss function.







# Working of Gradient Boost


## Gradient Boost For Regression
### Making initial prediction

Gradient Boost starts with a initial prediction.

The goal of gradient boost is to minimize a loss function

For regression lets suppose our loss function is the **MSE**

$$\therefore L = \frac{1}{2} \sum_{i = 1}^n (y_i - p)^2$$
then , makes initial prediction that reduces reduces this loss function


$$\therefore F_0(x) = \text{argmin } L(y_i,p)$$

*Derivation for initial prediction*

Now we need to find a value for initial prediction that minimizes our loss



$$
\begin{aligned}
&\text{pseudo residual} = \sum_{i = 1}^n -(y_i - p )\\

&\text{since our job is to minimize the function we use the negative gradient}\\

&\therefore \text{pseudo residual} = \sum_{i=1}^n(y_i - p)

\end{aligned}
$$
*It is also called pseudo residual*

Suppose we have three initial observation then, first set the gradient to zero and expand the function

$$
\begin{aligned}
0 &= (y_1 - p) + (y_2 - p)+ (y_3 - p)\\
0 &=  y_1 + y_2 + y_3 - (3p)\\
3p &= y_1 + y_2 + y_3\\
\therefore p &= \frac{(y_1 + y_2 + y_3)}{3} 
\end{aligned}

$$

Or In general our initial prediction when using *MSE* as loss function is

$$\therefore F_0(x) = \frac{1}{n} \sum_{i=1}^n (y_i)$$

> [!info] We don't always use mean of target variable as our initial prediction , in this case the we are using *MSE* and mean naturally minimizes the mean squared error.


### Calculation of residual

After making our initial prediction we calculate the error for each observation called residual more specifically *pseudo residual* and add it as a column to our dataset .

$$residuals = (y_i  - p )$$




### Creating First Tree

After calculating pseudo residual for each observation we start building our first tree

In gradient boost the trees tries to predict the residual rather than the target .

For each split we calculate the total *SSE*  In left and right side then we sum it , 
the split that has the lowest SSE gets picked as the optimal split

In gradient boost trees , the out put value of leafs are

$$\gamma_{jm} =\text{argmin } \sum_{x_i \in R_{ij}} (L(y_i , F_{m-1}(x_i) + \gamma))  $$

this minimization is similar to what we did in our first prediction , a small difference is that now we  are taking the previous prediction in account.

$x_i$ means consider only those observation that are in current leaf where $j$ is the leaf we are finding the output value for 


*Solving the function we get*
$$\therefore \gamma_{jm} = \text{mean of the residual that land on the leaf}$$




### Calculating new prediction

After a tree is successfully built we calculate our new prediction for each observation.
$$F_{new} =  F_0 + \eta F_1(x)  $$
where, $\eta$ is learning rate which scales by how much we update our prediction and helps to prevent overshooting  and very high variance.  


After calculating the new prediction for each observation then we calculate the new residual

$$residual = (y_i - p_i)$$

now the new tree tries to predict the residual left from this tree


### Build more trees

Now we repeat the entire process and keep building  tree until we reach our desired no of trees

### Final prediction

for final prediction we combine the prediction from all the trees

$$\therefore F(x) = F_0 + \eta F_1 + \eta F_2 + ...$$


---
## Gradient Boosting for classification




### Make an initial prediction

For binary classification , we use the log likelihood for our loss function , 

since we are using the log likelihood as our loss function where the better the prediction the larger that log likelihood is,  so we use the negative log likelihood as our loss function so we can minimize it .



$$\therefore L(y_i , F(x)) = -[y_i \log{p} + (1 - y_i)\log{1 -p}]$$

But since our decision tree gives us prediction in log odd scale
Now we need to transform this log likelihood , so that it is a  function of predicted log(odd) instead of predicted probability ,p

For the derivation lets look at only one observation

$$
\begin{aligned}
L(y,F(x)) &= -y\log{p} - (1 - y)\log{(1 - p)}\\
&= -y\log{p}  - \log{(1 - p)} + y\log{(1-p)}\\
& =  -y(\log{(p)} -\log{(1- p)} ) - \log{(1-p)}\\
&= -y(\log{(\frac{p}{1-p})} - \log{(1-p)}\\
&= -y \log{(odds)} - \log{(1 - \frac{e^{log(odds)}}{1 + e^{log(odds)}})}\\
&= -y\log{(odds)} - log{(\frac{1}{1+ e^{log(odds)}})}\\
&= -y\log{(odds)} - (\log{1} - \log{(1 + e^{log(odds)})})\\
&= -y\log{(odds)} + \log(1 + e^{log(odds)})\\
\end{aligned}

$$

So our loss function can be written as the function of predicted $\log(odds)$

Now lets differentiate the loss function w.r.t to the predicted $\log{odds}$


$$
\begin{aligned}
\nabla L &= \frac{\partial }{\partial \gamma}(-y\log{(\gamma)}) + \frac{\partial}{\partial \gamma}(\log{(1 + e^{\gamma})})\\
&= -y + \frac{\partial}{\partial  ( 1+ e^\gamma)}(\log{(1 + e^\gamma)}). \frac{\partial}{\partial \gamma}(1 + e^\gamma)\\
&=-y + \frac{1}{1 + e^\gamma}.e^\gamma\\
&= -y + p\\
&= (p -y)




\end{aligned}
$$


Now our initial prediction is 

$$F_0(X) = \text{argmin } \sum L(y_i , \gamma)$$

The $\sum$ means we add one loss function for each observation and *argmin* mins we need to find a log(odds) that minimizes this sum.

By solving from optimal probability we get



$$p = \frac{\sum_i^n y_i}{n}$$
then,
$$F_0(X) = \log{(\frac{p}{1-p})}$$


### Calculate pseudo residuals

Pseudo residual is our negative gradient , we calculate error for each observation and add a we column in our dataset to store the residuals

$$\nabla L = (y_i - p)$$

Build the first tree,
Now we build our first tree , similar to gradient boost for regression we select the split that reduces *SSE*



### Calculate output value leaves 


for classification the output value for leaf is 

$$
\gamma_{jm} =\text{argmin } \sum_{x_i \in R_{ij}} (L(y_i , F_{m-1}(x_i) + \gamma))  
$$


since the loss function we used it complicated we cant directly solve for optimal value so we use $2^{nd}$ order [[Taylor Approximation]]


The second order [[Taylor Approximation]] of our loss function is

$$F = L(y_i , F_{m-1}(x) + \gamma) + \frac{\partial L}{\partial \log{(odds)}} \gamma +\frac{1}{2} \frac{\partial^2 L}{\partial \log(odds)^2} \gamma^2$$

or putting in the gradient and hessian we get
$$
\boxed{\therefore F =\sum_i^n L(y_i , F_{m-1}(x)+\gamma) + (p_i-y_i)\gamma + \frac{1}{2}p(1-p)\gamma^2}
$$

so to find the out put value we need to find the minimum value of $\gamma$ that minimizes this approximation

> [!note] here $\gamma$ is our optimal value for the leaf 



Differentiate the approximation w.r.t to gamma
$$
\begin{aligned}
\frac{\partial F}{\partial \gamma} &= \sum0 + \sum(p - y) +\sum p(1 - p)\gamma\\
&\text{set the derivative to zero}\\
0 &= \sum (p - y) + \sum p(1 - p)\gamma\\
-\sum(p -y) &= \sum p(1-p)\gamma\\
-\frac{\sum(p-y)}{\sum p(1-p)}&= \gamma\\
\boxed{\therefore \gamma = \frac{\sum_{i=1}^n (y_i-p_i)}{\sum_{i=1}^np_i(1-p_i)} } 
\end{aligned}
$$

the numerator is just the residual 

$$
\boxed{ \therefore \gamma = \frac{\text{Sum of residual}}{\sum_{i=1}^np_i(1-p_i)} } 
$$



### Update our prediction

After creating our first tree we run our observation through the tree and  we update our prediction for each observation

$$F_{new}(x) = f_0(x) + \eta f_1(x)$$

where, $\eta$ is learning rate


> [!info] this prediction will be in log odd scale so we first convert it into probability using the sigmoid function, which will be our new prediction

then we calculate new residual

$$redidual_i = y_i - p_i(\text{our new prediction for i observation)}$$



### Build more trees 


Now we repeat the process of building new trees , which will try to predict our new residual until we reach our desired no of trees 








## Difference in gradient boosting for regression and classification

|Property|Regression|Classification|
|---|---|---|
|Loss|MSE (example)|Binary Cross Entropy|
|Initial prediction|Mean of targets|Log-odds of positive-class proportion|
|Negative gradient|\(y_i-p_i\)|\(y_i-p_i\)|
|Tree predicts|Pseudo-residuals|Pseudo-residuals|
|Leaf output|Mean residual|Newton-based approximation|
|Prediction scale|Target scale|Log-odds|
