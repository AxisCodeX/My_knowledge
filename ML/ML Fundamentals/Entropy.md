

**Entropy measure uncertainty in our prediction,**


$$H = \sum_{i = 1}^{n} -p_i \log(p_i)$$
>p-> proportion of a class in the node

***Weighted Average Entropy***

$$H_{split} = \sum_{j=1}^{n} \frac{N_j}{N} H$$

***Information Gain ***
$$Information_{gain} =H_{parent} - H{split}$$

**We choose the split with Highest Information Gain or Lowest Average Entropy**