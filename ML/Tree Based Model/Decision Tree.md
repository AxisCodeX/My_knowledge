
Decision Tree is a supervised machine learning model that learns multiple decision boundary from the dataset by asking yes & no questions.

A decision tree learns a hierarchy of decision rules that recursively partitions the feature space into smaller regions.

For classification, each region predicts a class. For regression, each region predicts a numerical value.

A Decision Tree repeatedly asks yes/no question to split the data into two groups and it repeats this process until its nodes are pure(Containing Only One Class) , which are called a leaf.



### Hyperparameters

- ***Max Depth :***   *It controls how deep a tree can  be. *
- Min Gini_Gain/ Information_Gain: It decides the minimum improvement in the split compared to the parent's split to accept it as potential split.
- Min sample split : It sets the minimum value for no of observation in a node required to make a further split.
- Max leaf nodes :  It sets the maximum number of leaf(terminal nodes) in the final tree.
- max_features : Limits how many features are considered  while selecting each split at each node 
- ccp_alpha : Controls [[#Cost Complexity Pruning]] , It acts as a complexity tolerance unit 




## How does a decision tree select best split ?


While creating a decision tree we need a question that can split the no of observation into two groups . The problem is there can be *thousands* or even *millions* of potential split questions that can be asked at each stage . **How do we select the best one?**


> [!tip] Use [[#Gini Impurity ]]or [[Entropy]] to measure how pure a node is in classification and we choose the split that reduces MSE/SSE while doing regression.


### Gini Impurity

>[!info] It measures how pure a node is,
>>-> node with similar class -> pure node(can be made into terminal region) -> lower gini Impurity
>>-> node with multiple class with almost equal proportion -> impure node(needs splitting) -> higher gini impurity




***Mathematically,***

$$
G = 1 - (\sum_{i=1}^{n} p_i^{2})
$$

$\text{where \\ p -> probability of a class}$


After calculating Gini Impurity for individual node we calculate Gini Split also called weighted average Gini Impurity . It tells use overall how good is our split

$$
G_{split} = \sum_{j = 1}^n \frac{N_j}{N}G_j
$$
where,
$$N_j \text{is the no of observation in the } i^{th} \text{ leaf} \\ N \text{ is the no of observation in the Parent node}$$




From here we can select the split , question with the lowest Gini split , but we also calculate Gini Gain given by

$$Gini_{gain} = Gini_{parent} - Gini_{split}$$

We select the split with highest $Gini_{gain}$
And if the Gini gain isn't significant we discard the split immediately 




Similarly,

In regression we calculate,
First, the SSE of a node:

$SSE=\sum_{i=1}^{N}(y_i-\bar y)^2$

Where $\bar y$ is the mean target value of that node.

When we split a node into children:

$SSE_{children}=SSE_{left}+SSE_{right}$

Then the reduction in SSE is:

${ SSE_{reduction}=SSE_{parent}-SSE_{children} }$ 

and choose the split with the highest $SSE_{reduction}$




A Decision Tree repeatedly asks questions to split the data into smaller groups. This process continues until the nodes become pure or one of the stopping conditions is reached. The final nodes are called leaf nodes.




## Advantage OF Decision Tree

- It can be used for both regression and classification problem
- It can learn complex relation between the features and our target
- We don't need to normalize or scale features , and it can handle numeric and categorical data directly
- It can provide feature Importance


## Limitations OF Decision Tree

- A tree can get deep enough where it starts memorizing individual data point which will result in extreme overfitting
- A local best split does not guarantee global best split
- A small change in training data can create a completely new tree
- Biased toward dominant classes 
- For regression a tree cannot predict value outside the range of training data

