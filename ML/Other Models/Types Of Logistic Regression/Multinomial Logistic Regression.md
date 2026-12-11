

Multinomial logistic regression is used when there are more than 2 classes to predict  from.





## Working of Logistic Regression



Unlike Binary Logistic Regression where we use a single linear predictor

In Multinomial Logistic Regression we use a different line predictor (logits) for each class.


If we are working with three distinct class we have:
$$\therefore Z =[z_1 , z_2 , z_3] $$

where ,
$$z_i = x_1\omega_i + x_2\omega_i +... +\beta$$






so now we calculate different logits value for each class

> [!important] Before starting multiclass logistic regerssion we *one hot encode* our target variable .
## Softmax


In Binary Logistic Regression we used sigmoid function, which is used to convert a log odd value into probability.

But here we have many log odd values which we want to convert into independent probability

so we use softmax function 


$$\therefore P_k = \frac{e^{z_k}}{\sum_j e^{z_j}}$$

**Numerical stable softmax**

suppose we have
$$z = [1000,999,998]$$

calculating, $e^{1000} , e^{999}, e^{998}$ is a problem because these number are enormous , we will encounter overflow


Softmax is invariant to adding /subtracting  a constant because

$$ S = \frac{e^{z_i - z}}{\sum_je^{z_j - z}}$$
this contains the same $e^{-z}$ in numerator and denominator

we can subtract the largest logit values from each individual logit

$$z = [1000-1000,999-1000 , 998-1000 ]$$

now we only have to calculate ,

$$softmax([0,-1,-2])$$


> [!note] Softmax converts each logit score into probability and the class receiving the highest probability is our prediction for that observation, which we use in gradient descent .

## Loss Function


For Multinomial Logistic Regression we use *Categorical Cross Entropy* as our loss function

$$\therefore L = -\sum_{k =1}^k y_k \log{(p_k)} $$

**where y is represented as one hot vector**



**Categorical Cross Entropy Gradient**

for categorical cross entropy, 
the gradient is 

$$\frac{\partial L}{\partial Z_k}= (p_k - y_k)$$

$$\frac{\partial L }{\partial \beta} = \frac{1}{n} \sum(p- y)$$

so gradient descent naturally does the right thing 
- Increase the score of the true class
- Decrease the score of the incorrect class

> [!info] for binary classification $p- y$ is a scalar but for multiclass classification it becomes a vector 


**Derivation of Gradient**
We differentiate our prediction w.r.t each logit to see how changing each changes our loss function
$$
\begin{aligned}
\frac{\partial L}{\partial Z} &= \frac{\partial L}{\partial P}*\frac{\partial P}{\partial Z}\\
then,\\
\frac{\partial L}{\partial p} &= \frac{\partial }{\partial P}(-\sum_i^n(y_i \log{(p_i)})) = -\frac{y_i}{p_i}\\
Now,\\
\frac{\partial L}{\partial Z_k} \\ \end{aligned}$$

**case 1, i = k, we are differentiating the probability w.r.t  the same logit**
$$\begin{aligned}
\frac{\partial P_i}{\partial Z_I} &= \frac{\partial}{\partial Z_i}(\frac{e^{z_i}}{\sum_j(e^{z_j})})\\

&\text{suppose we have three class then,}\\
&= \frac{\partial}{\partial z_0}(\frac{e^{z_0}}{e^{z_0}+ e^{z_1} +e^{ z_2}})\\
&= \frac{\partial}{\partial z_0}(e^{z_0})(e^{z_0} + e^{z_1}+ e^{z_2})^{-1}\\
&=  \frac{\partial}{\partial z_0}((e^{z_0})*(e^{z_0} + e^{z_1}+ e^{z_2})^{-1}) +  \frac{\partial}{\partial z_0} (e^{z_0} + e^{z_1}+ e^{z_2})^{-1} *e^{z_0}\\
&=  \frac{e^{z_0}}{e^{z_0} + e^{z_1} + e^{z_2}} - e^{z_0}\frac{e^{z_0}}{(e^{z_0} + e^{z_1} + e^{z_2} )^2}\\
&= p - p^2\\
&= p(1 - p)






\end{aligned}
$$

**Case 2 , we are differentiating with different logit**


