
Logistic Regression is supervised machine learning model mainly used for **classification** task

Similar to  linear regression , it also uses [[Gradient Descent]] to find the optimal value for its parameter
**For example:**
	***differentiating between cat and dog***
	***predicting whether a student will pass or fail a exam***


![[logistic_regression_example.svg]]



### Types of Logistic Regression

- [[Binary Logistic Regression]]
- [[Multinomial Logistic Regression]]
- [[Ordinal Logistic Regression]]




## Limitations OF Logistic Regression

- ***Linear Decision Boundary :***   *It separates classes with a straight line (or hyperplane) and cannot capture curved or complex feature relations without manual engineering*.
- ***Over fitting in higher dimensions:*** Having too many features relative to your sample size can cause the model to memorize the noise instead of general patterns.
- ***Multicollinearity: ***  strongly correlated feature can cause coefficients to gain unusual estimations.
- ***Sensitive to outliers:*** *Extreme outliers point can pull the coefficients  and heavily imbalanced class can cause the prediction to lean toward the majority class.*
- **Odds vs. risk confusion:** Logistic regression outputs odds ratios rather than probabilities (risk), and when an event happens frequently, the odds ratio exaggerates how much more likely the event actually is.*

	> [!note] When a class frequently occurs its odds of occuring gets higher
	while its probability of occuring can be relatively low
	so imbalanced class can create a large gap between predicted odd
	and actual class


| Advantages                                                                                                                                                                                             | Disadvantages                                                                                                                                                                               |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Logistic regression is easier to implement, interpret, and very efficient to train.                                                                                                                    | If the number of observations is lesser than the number of features, Logistic Regression should not be used, otherwise, it may lead to overfitting.                                         |
| It makes no assumptions about distributions of classes in feature space.                                                                                                                               | It constructs linear boundaries.                                                                                                                                                            |
| It can easily extend to multiple classes(multinomial regression) and a natural probabilistic view of class predictions.                                                                                | The major limitation of Logistic Regression is the assumption of linearity between the dependent variable and the independent variables.                                                    |
| It not only provides a measure of how appropriate a predictor(coefficient size)is, but also its direction of association (positive or negative).                                                       | It can only be used to predict discrete functions. Hence, the dependent variable of Logistic Regression is bound to the discrete number set.                                                |
| It is very fast at classifying unknown records.                                                                                                                                                        | Non-linear problems can't be solved with logistic regression because it has a linear decision surface. Linearly separable data is rarely found in real-world scenarios.                     |
| Good accuracy for many simple data sets and it performs well when the dataset is linearly separable.                                                                                                   | Logistic Regression requires average or no multicollinearity between independent variables.                                                                                                 |
| It can interpret model coefficients as indicators of feature importance.                                                                                                                               | It is tough to obtain complex relationships using logistic regression. More powerful and compact algorithms such as Neural Networks can easily outperform this algorithm.                   |
| Logistic regression is less inclined to over-fitting but it can overfit in high dimensional datasets. One may consider Regularization (L1 and L2) techniques to avoid over-fitting in these scenarios. | In Linear Regression independent and dependent variables are related linearly. But Logistic Regression needs that independent variables are linearly related to the log odds (log(p/(1-p)). |