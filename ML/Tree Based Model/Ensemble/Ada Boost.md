

Ada Boost is a ensemble machine learning model that builds [[Decision Tree |trees]](weak learners) sequentially , each tree trying  harder to correctly predict observation which previous tree failed.


Ada boost builds n no of weak learners usually just a stump , and then aggregate the prediction from all the weak learners to make final prediction.

For a classification stump, the prediction of each leaf is the weighted majority class.

Regression uses a **weighted median** of the predictions.
## Working of Ada Boost


### Assigning Sample Weights

Ada Boost initially assigns each observation with a sample weight.

Sample weight define the importance of observation.

Initially all the observation receives a sample weight of $\frac{1}{n}$ ,where n = no of observation in the training set

---
### Creating First Stump

The tree built by Ada Boost are called weak learners , because they simple and mostly contain $1-2$ node .



Usually Stumps are used for Ada Boosting 

> [!info] A stump is a decision tree with only two leaf


While creating the stump Ada Boost selects the split that reduces the total error in prediction
For a candidate split:

$$Error = \sum_{i=1}^{N} w_i I(y_i \neq \hat y_i)$$

Where:

- $w_i$ = weight of observation \(i\).
    
- $I$= 1 if misclassified, otherwise 0.
    
- $y_i$ = actual class.
    
- $\hat{y_i}$ = predicted class.

$$ \boxed{\therefore totalError = \text{sum of sample weights of incorrectly classifies observation}}$$


**For regression we calculate the prediction error**




	$$e_i = |y_i - \hat{y_i}|$$

**Calculate normalized errors**

AdaBoost.R2 doesn't directly use absolute errors as sample weights.

First, it normalizes the errors:

$$ L_i=\frac{|y_i-\hat y_i|}{\max_j |y_j-\hat y_j|}$$

We calculate the weighted average of these normalized errors:

$$ E_t=\sum_{i=1}^{N}w_iL_i$$

 
---
### Assigning Importance to Stump

Each tree receives a importance value usually represented by $\alpha$ which decides how much each tree gets to contribute in the final prediction

$$\boxed{\therefore \alpha = \frac{1}{2} \ln ({\frac{1 - totalError}{totalError}})}$$

For regression
AdaBoost.R2 calculates:

$$ \boxed{\beta_t=\frac{E_t}{1-E_t}}$$
AdaBoost.R2 calculates the learner's importance using:

$$\boxed{\alpha_t=\ln\left(\frac{1}{\beta_t}\right)}$$




![[adaboost_eg.jpeg]]


- Lower error → higher $\alpha$ → greater influence.
    
- Higher error → lower $\alpha$ → less influence.
    
- Error = 0.5 → $\alpha$ = 0 → no contribution.

> [!note] During Training we discard the learners whose $\alpha \le 0$

---
### Updating the weights 


After Successfully creating our first stump we test the stump on the training set 
then update the weights of each observation


>[!important] Observation correctly classified -> Decrease its sample weight  Observation incorrectly classified -> Increase its sample weight


***We are basically saying this observation got correctly classified so it might be relatively easy to predict , so we lower its importance so the next learner can focus on the incorrectly observation more***

***Similarly, our tree failed to classify this observation so it must be hard ,increase it importance so the next tree tries even harder to correctly predict this observation.***



$$\boxed{\therefore \omega_{i}^{new} = \omega_{i}^{old} e^{-\alpha_{i}y_{i}\hat{y}_{i}}} $$



This gives us two cases:

**Case 1: Correctly classified**

$y_i\hat y_i=1$

$w_i^{new}=w_i^{old}e^{-\alpha_t}$

The weight decreases.

**Case 2: Incorrectly classified**

$y_i\hat y_i=-1$

$w_i^{new}=w_i^{old}e^{\alpha_t}$

After updating the weight we normalize it so the total error sums to 1

$$
	\omega_{i} = \frac{w_i^{new}}{\omega_{total_{updated weights}}}  
$$


***For regression***
**Calculate beta and update sample weights**
First, it normalizes the errors:

 $$L_i=\frac{|y_i-\hat y_i|}{\max_j |y_j-\hat y_j|}$$ 
The sample-weight update is:

$$ \boxed{ w_i^{new}=w_i^{old}\beta_t^{(1-L_i)} }$$
---


### Repeat the cycle

Now the new learner is trained on these new sample weights  

---
## Final Prediction 



**For classification**

For classification every tree casts a vote to one of the class and the class with the highest vote wins 

$$H(x) =H_{1}(x) + \eta \sum_{i = 1}^n \alpha h_t(x)$$
where $\eta$ is the learning rate whose optimal  value is found from [[cross validation]]  


**For regression**

AdaBoost.R2 uses a weighted median of predictions
Every tree predicts a value 
The predictions are a arranged in ascending order and the median is picked as the final prediction 



> [!note] the optimal value for all the hyper parameter are found through [[cross validation]]