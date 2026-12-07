
Decision Tree is a supervised machine learning model that learns multiple decision boundary from the dataset by asking yes & no questions.

A decision tree learns a hierarchy of decision rules that recursively partitions the feature space into smaller regions.

For classification, each region predicts a class. For regression, each region predicts a numerical value.

A Decision Tree repeatedly asks yes/no question to split the data into two groups and it repeats this process until its nodes are pure(Containing Only One Class) , which are called a leaf.



### Hyperparameters

- ***Max Depth :***   It controls how deep a tree can  be.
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


---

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

---

## Pruning 

There are two type of pruning in decision tree

- Pre pruning : In this type of pruning ,we control hyperparameters to control tree growth

- Post Pruning :  Post pruning is the process of cutting or removing the subtree that makes the tree complicated with out contributing much in the validation score. It is done after successfully building a deep tree.


Types of ***Post Pruning*** :
- Cost Complexity Pruning
- Reduced Error Pruning



### Cost Complexity Pruning 

Also known as  ***Weakest Link Pruning*** this method balances accuracy against the tree size using a tuning parameter $\alpha$

In this method we evaluate a subtree complexity with all its terminal nodes present and compare it with the evaluation of the subtree after converting it into a leaf

If removing the subtree does not changes the models complexity by much margin we remove the subtree and make it a terminal node(leaf)


$$
J(T) = R(T)  + \alpha |T|\\
\text{where , R(T) -> tree's error before removing the subtree},\\
\alpha\text{ decides how much each leaf adds to the complexity of the tree}\\ |T| \text{ is the number of leaf in the subtree }
$$

Then we compare it with the tree complexity after removing the sub tree

$$
J(t) = R(t) + \alpha
$$
$\text{where, } R(t) \text{is the tree prediction error after removing all the leafs}$


We prune a sub tree only if , 

$$
\begin{aligned}
J(t) &\le J(T)\\
\text{calculate the effective alpha }\alpha_{eff} \\
R(t) + \alpha &\le R(t) + \alpha|T|\\
R(t) - R(T) &\le \alpha |T| - \alpha\\
R(t) - R(T) &\le \alpha(|T| - 1)\\
\frac{R(t) - R(T)}{|T| - 1} &\le \alpha\\
 \boxed {\therefore \alpha_{eff} = \frac{R(t) - R(T)}{|T| - 1}}

\end{aligned} 
$$

$\therefore\alpha_{eff}$ is our increase our training error per removal of a leaf , the subtree having the lowest $\alpha_{eff}$ is removed first

Condition for pruning
$$
\alpha \ge \alpha_{eff}
$$


***Calculation of $R(T)$***

R(T) represents  the risk (impurity based error) of a leaf node 

Suppose a leaf node contains 100 training samples:

- 80 belong to Class A.
    
- 20 belong to Class B.
    

If we classify every sample in this leaf as Class A, the misclassification rate is:

$$ R(t)=\frac{20}{100}=0.2 $$

Alternatively, if we use Gini impurity:

$$Gini(t)=1-(0.8^2+0.2^2)$$
$$Gini(t)=0.32$$

$$ \boxed{ R(T)=\sum_{t\in Leaves(T)} \frac{N_t}{N}I(t) }$$

Where:

- $(N_t)$: Number of training samples in leaf \(t\).
    
- $(N)$: Total number of training samples.
    
- $I(t)$: Impurity of leaf such as Gini or Entropy.



### Reduced Error Pruning

#### **How does it work?**

Suppose we have a trained decision tree.

We split our data into:

- Training set: Used to grow the tree.
    
- Validation set: Used to evaluate pruning decisions.
    

The algorithm proceeds as follows:

**Step 1.** Start with the fully grown tree.

**Step 2.** Select a subtree and temporarily replace it with a leaf.

**Step 3.** Evaluate the tree's performance on the validation dataset.

**Step 4.** Compare its validation error before and after pruning.

- If validation error decreases or stays the same, keep the pruning.
    
- If validation error increases, undo the pruning.
    

**Step 5.** Repeat for other subtrees until no further pruning improves validation performance.
