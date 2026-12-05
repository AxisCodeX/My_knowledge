
When there are only two classes to predict from,  it is called **binary classification problem**.

When logistic regression is used for binary classification it is known as **Binary Logistic Regression**.

---

## Working of a Binary Logistic Regression


Similar to Linear Regression,

Binary Logistic Regression also uses a ***linear predictor*** usually denoted by $z$ called a ***logit***.

$$
z = \omega x + b
$$

Logistic regression works on a important assumption , it assumes that the **score** given by our linear predictor(**logit**) is in[[#What is a Log Odd Scale | log odd scale]]


We use probability to predict which class a observation belongs but probability can only be between $0 - 1$

but our **logit** can provide a value that cannot be used as probability.

### What is a Log Odd Scale

Odds are defined as the ration of probability that a event might occur to probability that a even might on occur
$$
odds = (\frac{p}{1-p})
$$

Odd scale goes from $0$ to $+\infty$


$$0<= odds < +\infty$$


***Raw odds can never be negative***


Normally probability lies between $0-1$ i.e
$$0<=p>=1 $$

probability cannot go beyond this scale


so we cant use either of them with our linear predictor , we need a scale that can take positive and negative values .

For this use use the **log of odds**

$$z = log(\frac{p}{1-p})$$

The reason we assume out linear score lies in the log odd scale is that it maps
number greater than 0 and their reciprocals to equal distance on opposite side of zero.


The reason we don't use plain odds is because raw odds are trapped between 0 and $+\infty$ and are asymmetrical ,whereas taking the log stretches them symmetrically from $-\infty$  to $+\infty$ so a linear equation can model them. 





## Sigmoid Function

As we know , that logistic regression assumes that the logit score belongs in log odd scale, mathematically

$$log(\frac{p}{1-p}) = \omega x + b$$
we convert the linear prediction given by our linear model into a probability

$$
\begin{aligned}
log(\frac{p}{1-p}) &= \omega x + b\\
e^{(x\omega + b)} &= \frac{p}{1-p}\\
e^{z} &= \frac{p}{1-p}\\
p &= e^{z}(1 - p) \\
p &= e^{z} - e^{z}p\\
e^{z} &= p + pe^{z}\\
e^{z} &= p(1 + e^{z})\\
p &= \frac{e^{z}}{1 + e^{z}}\\
\text{multiplying numerator and denominator by } e^{-z}\\
p &= \frac{1}{1 + e^{-z}}

 

\end{aligned}
$$

$\therefore \sigma(z) = \frac{1}{1 + e^{-z}}$


we plug our prediction from linear predictor into the sigmoid function which ==maps the linear score into probability scale==


==Note : Normally , 0.5 is used as threshold for the probability==



## Our Problem in Logistic Regression

Similar to linear regression , In logistic regression we need to figure out the optimal value for $\omega$ and $b$.

But unfortunately the loss function used in logistic regression is complex and does not have a closed form solution.


So we use **iterative** approach to find the optimal value for $\omega$ and $b$.
the value which maximizes the likelihood  is chosen as the optimal value


### Loss Function

The loss function used  in binary logistic regression is given by,

$$L = -\sum_{i=1}^{n}[y_ilog(p_i) + (1-y_i)(log(1-p_i))]$$

It is called ***Binary Cross Entropy***, and our goal is to minimize  this function

*Simplifying the expression*

$$
-y_i\log(p) - (1-y_i)\log(1-p)\\
-y_i\log(p) -\log(1-p) + y_i\log(1-p)\\
-y_i\log(p) + y_i\log(1-p) - \log(1-p)\\
-y_i(\log(p) - \log(1-p)) - \log(1-p)\\
-y_i\log(\frac{p}{1-p}) - \log(1-p)\\
-y_i(\omega x +b)-\log(1 - (\frac{e^{z}}{1 + e^{z}}))\\
-y_i(z) - \log(\frac{1}{1 + e^{z}})\\
-y_i(z) - (\log(1) - \log(1 + e^z))\\
-y_i(z) + \log(1 + e^z)\\

\therefore L_i
 = -y_i(z) + \log(1 + e^z)

$$
*Also, this expression is called the **logistic loss in logit form**, and is equivalent to binary cross entropy.*
### Derivation OF Gradient

$$
\begin{aligned}
\frac{\partial L}{\partial \omega} &= \frac{\partial }{\partial \omega} (-y_i(\omega x_i + b) + \log(1 + e^{\omega x_i + b}))\\
&= -y_i x_i + \frac{1}{1 + e^{\omega x_i + b}} \frac{\partial}{\partial \omega}(1 + e^{\omega x_i + b})\\
&= -y_i x_i + \frac{e^{\omega x_i + b}}{1 + e^{\omega x_i + b}} x_i\\
&= -y_ix_i + px_i\\
&= x_i(p - y_i)\\
\text{Hence,}\\
\therefore \frac{\partial L}{\partial \omega} &= x_i (p - y_i)

\end{aligned}
$$

***Similarly,***

$$\therefore \frac{\partial L}{\partial b} = (p - y_i)$$

***then we update,***

$$
\omega = w - \alpha \frac{\partial L}{\partial \omega}\\
b = b - \alpha \frac{\partial L}{\partial b}\\
$$



***The difference between linear and logistic regression ,the difference is how we calculate the prediction:***
- *Linear Regression directly predicts a continuous value.*
- *Logistic Regression first calculates a linear score and then applies sigmoid to obtain a probability.*