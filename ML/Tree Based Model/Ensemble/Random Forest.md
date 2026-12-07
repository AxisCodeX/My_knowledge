

Random Forest is an ensemble machine learning algorithm that combines multiple [[Decision Tree]] to produce the final prediction.

Random Forest averages the prediction predicted by the individual tree to reduce variance 
The key idea is that averaging multiple models reduces the effect of individual trees' errors, especially when their predictions are not highly correlated.



### Hyperparameters
- n_estimators : Controls the number of trees in our forest
- Max Depth :   It controls how deep a tree can  be.
- Min Gini_Gain/ Information_Gain: It decides the minimum improvement in the split compared to the parent's split to accept it as potential split.
- Min sample split : It sets the minimum value for no of observation in a node required to make a further split.
- Max leaf nodes :  It sets the maximum number of leaf(terminal nodes) in the final tree.
- max_features : Limits how many features are considered  while selecting each split at each node 
- ccp_alpha : Controls **Cost Complexity Pruning**  for each tree, It acts as a complexity tolerance unit 



## Working OF A  Random Forest


Random Forest builds multiple [[Decision Tree]] and then averages the prediction from every tree to produce the final prediction

n_estimators hyperparameter controls how many trees are built

But if every tree are built normally , they all will be mostly similar  and it can cause the prediction to lean toward the majority classes . In other words the tree becomes highly correlated.

> [!tip] To solve this problem random forest uses  methods like Bootstrapping and Random Feature Selection
### Bootstrapping

Every tree is trained(built) on a random subset of the original training dataset of equal size to the original dataset

The data(observations) are selected randomly and in this process  a single observation can be selected multiple times.

The subsets are made to have size of the original data set , this introduces randomness in tree making process and helps to build trees that are less correlated.

**A bootstrap sample is not necessarily a subset of unique observations.**

It is a sample of size \(N\), drawn with replacement from the original $N$observations.

Therefore:

- Some observations appear multiple times.
    
- Some observations don't appear at all.
    
- Approximately 63.2% of unique observations appear in a bootstrap sample on average.

### Random Feature Selection

Random forest considers a random subset of feature while selecting a split at each node

At each split the tree only gets a random subset of feature to select a good splitting condition.

This encourages diversity  among trees 

*Random feature selection reduces the correlation between trees by preventing every tree from repeatedly selecting the same strongest features at every split*




## Out OF Bag(OOB) Observation



For each tree there are some observation in the tree that are not seen by the model. 

These training data can be used to evaluate our overall mode .

> [!note] This does not replaces out original final validation test but provides a additional way to test our model



> [!important] For each training ovservation only those trees are used to make prediction that were not trained on it . The final prediction is the average of all the prediction made by individual learners.This process is called ***out of the bag validation***.



## Feature Importance

### Mean Decrease in Impurity (MDI) feature importance


Random Forest can provide details about feature importance.

It can estimate feature importance by  measuring how much each feature contributes to reducing impurity across all the trees in the forest.

The algorithm accumulates the impurity reductions contributed by each feature across all splits in all trees.

$$\text{Impurity Reductuction , }Gini_{gain} = G_{parent_split} - G_{children_split}$$



It then normalizes the importance scores so they sum to 1.

$$Importance(f_i) = \frac{\text{ToTal impurity reduction from }feature_i}{\text{Total impurity reductiuon from all feature}}$$

### Permutation Feature importance 

Instead of measuring impurity reductions, we measure how much models performance deteriorates when we randomly shuffle one feature .

> [!info] Shuffling a feature means **randomly rearranging the values within one column without changing any other column.**



## How does Random Forest make prediction

For regression it averages the prediction made by the individual trees

For classification every tree casts a vote to any one of the classes . The class that receives the highest vote gets picked as the final prediction.