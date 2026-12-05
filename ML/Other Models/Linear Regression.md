

Linear Regression is a supervised learning model which works by finding a line that best fits our data .


![[linear_regression_example.svg]]


---

## How does Linear Regression find the best fit line ?

Linear Regression regression finds the best fit line by minimizing its loss function.

For linear regression the loss function is called  **Mean Squared Error**

$$
MSE = \frac{1}{n}\sum_{i=1}^{n}(y_i - \hat{y}_i)^2
$$
Where, 

$y_i$ -> is the actual value of the target 
$\hat{y}$  -> is out predicted value from the model



***Note : MSE becomes variance when our prediction is mean***


In Linear Regression our linear predictor is a straight line given by,

$$\hat{y} = \omega x + b$$

We select the value our for $\omega$ and *b* which minimizes our **Loss Function**

---



## Selecting the  best value for $\omega$ and *b*


We want to select  a value for $\omega$ and *b* which minimizes our loss function .


There are two ways to solve for $\omega$ and *b* :
- **[[Gradient Descent]]**
- **[[#Closed Form Solution]]**



### Gradient Descent

In gradient Descent we start with a random value for $\omega$ and *bias* then **iteratively** update it in the right direction until we reach the ***Global minimum***


$$
\begin{aligned}
\frac{\partial L}{\partial \omega} &= \frac{\partial}{\partial \omega} {(\frac{1}{n} \sum_{i=1}^{n}({y_i - \hat{y})^2)}} \\
&= \frac{2}{n} \sum_{i=1}^{n} (y_i - \hat{y}) . \frac{\partial}{\partial \omega} (y_i - (\omega x + b)) \\
&= \frac{2}{n}\sum_{i=1}^{n}((y_i - \hat{y})*-x ) \\
&= \frac{2}{n}\sum_{i=1}^{n} x(\hat{y} - y_i)

\end{aligned}
$$

Hence our Gradient For $\omega$ is given by 

$\therefore \frac{\partial L }{\partial \omega}=\frac{2}{n}\sum_{i=1}^{n}x(\hat{y} - y_i)$


Similarly,

$$
\begin{aligned}
\frac{\partial L}{\partial \omega} &= \frac{\partial }{\partial b} {(\frac{1}{n} \sum_{i=1}^{n}({y_i - \hat{y})^2)}} \\
&= \frac{2}{n}\sum_{i=1}^{n}(\hat{y} - y) 
\end{aligned}
$$


Our gradient For *bias* is 

$\therefore \frac{\partial L }{\partial \omega}=\frac{2}{n}(\hat{y} - y_i)$




***Updating the values***

$$
\begin{aligned}
\omega &= \omega - \alpha \frac{\partial L}{\partial \omega} \\
b &= b - \alpha \frac{\partial L}{\partial b} 
\end{aligned}
$$

here  **$\alpha$**  is learning rate , which controls how update should happen at each iteration

$\alpha$ is usually selected $between$ $0-1$  which controls the update at each iteration and prevent it from overshooting the minimum



The Hessian contains second-order derivatives and describes the curvature of our loss function. It can be used in Newton's method to determine an optimization step.

$\theta_{\text{new}}=\theta-H^{-1}\nabla L$

Here, $H$ is the Hessian matrix.


---

### Closed Form Solution


Since linear regression uses a straight line for prediction we can directly solve for $\omega$ and $b$ 

$$
\begin{aligned}
\therefore \omega &= \frac { \sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y})}{\sum_{i =1 }^{n} (x_i - \bar{x})^2} \\
\\
\\

\therefore b &= \bar{y} - \omega \bar{x}
\end{aligned}
$$

---

 
### After Feature Scaling


After standardization our feature becomes 

$x^{'}$-> $\frac{x - \bar{x}}{\sigma}$
$y^{'}$ -> $\frac{y - \bar{y}}{\sigma}$ 


and our $eq^n$ becomes


$\hat{y}= \omega^{'} x^{'} + b^{'}$

and  we want $\hat{y} = \omega x + b$

first convert our prediction into the original scale 

$\hat{y} = \sigma \hat{y}^{'} + \bar{y}$


substitute the value of $y^{'}$ 

$$
\begin{aligned}
\hat{y} &= \sigma_y(\omega^{'}(\frac{x - \bar{x}}{\sigma_x}) + b^{'}) + \bar{y}\\
&= \omega^{'}\frac{\sigma_y x}{\sigma_x} - \omega^{'} \frac{\bar{x} \sigma_y}{\sigma_x} + \sigma b^{'} + \bar{y}
\end{aligned}
$$

compare the two $eq^{n}$ , we get

$\therefore \omega = \frac{\omega^{'} \sigma_y}{\sigma_x}$

$b = \sigma_y b^{'} - \omega^{'}\frac{\bar{x}}{\sigma} + \bar{y}$

$b= \sigma_y b^{'} - \sigma \omega \frac{\bar{x}}{\sigma} + \bar{y}$
$\therefore b= \sigma b^{'} - \omega \bar{x} + \bar{y}$



## Limitation of Linear Regression

- **Assumes Linearity** : It assumes a straight line relationship between input and output variable which makes it simple and interpretable but limits accuracy when when the data curves or does not follow a linear relationship .
- **Sensitive To Outliers** : *Extreme outliers data points can pull the regression line and distorts  predictions or slope estimates.*
- **Struggles with multicollinearity** : *When predictor variables are strongly correlated with each other , coefficients estimates becomes unstable and hard to interpret.*
- **Relies on strict assumption** : *Standard Ordinary linear regression works best when errors have constant variance(homoskedasticity), are independent across observations and are roughly normally distributed.*
- **Focuses on the average**: *It estimates the mean of the target variable rather than extreme tails or shifting distributions, which can miss important behavior in skewed data.*
- **Risky outside your data range:** *It blindly assumes that the straight line patter inside our training data continues forever*
- **Prone to underfitting or overfitting:** *Too few features or overly simplistic terms underfit complex data, while adding too many noisy or irrelevant features can overfit. *
- **Correlation isn't causation**: *A strong fit doesn't prove one variable causes another *

























