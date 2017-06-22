The solver

    *scaffolds the optimization bookkeeping and creates the training network for learning and test network(s) for evaluation.
   *iteratively optimizes by calling forward / backward and updating parameters
   *(periodically) evaluates the test networks
   *snapshots the model and solver state throughout the optimization

where each iteration:
1. calls network forward to compute the output and loss
2. calls network backward to compute the gradients
3. incorporates the gradients into parameter updates according to the solver method
4. updates the solver state according to learning rate, history, and method

caffe solver paramter for SGD:
    * base_lr: learning rate
    * lr_policy: policy of dropping the learning rate (drop the learning rate in "steps" by a factor of gamma every stepsize iterations)
    * gamma:  drop the learning rate by a factor of its value
    * stepsize: drop the learning rate every 100K iterations
    * momentum: the weight of the previous update
    * weight_decay: the regularization term

During training a regularization term is added to the network's loss to compute the backprop gradient. The weight_decay value determines how dominant this regularization term will be in the gradient computation.

As a rule of thumb, the more training examples you have, the weaker this term should be. The more parameters you have (i.e., deeper net, larger filters, larger InnerProduct layers etc.) the higher this term should be.

Caffe also allows you to choose between L2 regularization (default) and L1 regularization, by setting

regularization_type: "L1"

However, since in most cases weights are small numbers (i.e., -1<w<1), the L2 norm of the weights is significantly smaller than their L1 norm. Thus, if you choose to use regularization_type: "L1" you might need to tune weight_decay to a significantly smaller value.

While learning rate may (and usually does) change during training, the regularization weight is fixed throughout.
