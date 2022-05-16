# Welcome to the DaisyRec-v2.0 wiki!
Here is the tutorial example to instruct you on how to use daisyRec.
## Basic Parameters Description
The description of all possible parameter settings used by code in certain algorithms are listed below:

| Commands      | Description on Commands| Choices   | Description on Choices  |
| ------------- | -----------------------|-----------| ------------------------|
| problem_type  | Define a point-wise or pair-wise algorithm | point;<br>pair;<br> | point-wise algorithm;<br>pair-wise algorithm; |
| score_metric | metric to define hyperopt score | ndcg;<br>precision;<br>recall;<br>hr;<br>map;<br>mrr;<br> |  |
| tune_epochs | Epoch number to tune an algorithm |  |  |
| tune_pack | The parameter that Hyperopt need tp pass, this will automatically generate by GUI |  |  |
| algo_name | Name of algorithm that need to implement | mostpop;<br>itemknn;<br>puresvd;<br>slim;<br>bprmf;<br>bprfm;<br>neumf;<br>nfm;<br>ngcf;<br>vae;<br> | | |
| dataset       | the selected datasets                                        | ml-100k;<br>ml-1m;<br>ml-10m;<br>ml-20m;<br>lastfm;<br>bx;<br>amazon-cloth;<br>amazon-electronic;<br>amazon-book;<br>amazon-music;<br>epinions;<br>yelp;<br>citeulike;<br>netflix; | all choices are the names of datasets                          |
| prepro        | the data pre-processing method                              | origin;<br>`N`core;<br>`N`filter;                                      | 'origin' means using the raw data; <br>'Ncore' means only preserving users and items that  have interactions more than **N**.  Notice **N** could be any integer value; <br> 'Nfilter' only filter users or items that have interactions more than **N** |
|val_method<br>test_method | train-validation splitting;<br>train-test splitting | tsbr;<br>rsbr;<br>tloo;<br>rloo;   | time-aware split-by-ratio<br>random-aware split-by-ratio<br>time-aware leave-one-out<br>random-aware split-by-ratio |
| topk          | the length of recommendation list                            |                                                              |                                                              |
| test_size;<br>val_size     | ratio of test(validation) set size                                       |                                                              |                                                              |
| fold_num      | the number of fold used for validation. |                                                              |                                                              |
| cand_num      | the number of candidate items used for ranking             |                                                              |                                                              |
| sample_method | negative sampling method                                     | uniform;<br>item-ascd;<br>item-desc;                      | uniformly sampling;<br>sampling popular items with low rank;<br>sampling popular item with high rank |
| sample_ratio | mix sample method ratio, 0 for all uniform |  |  |
| num_ng        | the number of negative samples                               |                                                              |                                                              |
| loss_type | type of loss function | CL;<br>SL;<br>BPR;<br>HL;<br>TL; | Cross-entropy loss for point-wise problem;<br> Square loss for point-wise problem;<br>BPR loss for pair-wise problem;<br>Hinge loss for pair-wise problem;<br>Top-1 Loss for pair-wise problem; |
| gpu | the GPU card ID| | |

## Algorithm-relative Parameter Desciption
| Commands      | Description on Commands | 
| ------- | ----------------------------------- |
| init_method| parameter initializers in the model|
| optimizer| optimization algorithms in the model| 
| early_stop | whether to activate early stop mechanism |
| tune_testset | whether to directly tune on testset |
| factors | latent factors numbers in the model |
| reg_1 | L1 regularization |
| reg_2 | L2 regularization |
| dropout | dropout rate |
| lr | learning rate |
| epochs | training epochs |
| batch_size | batch size for training |
| num_layers | number of layers in MLP model |
| alpha | constant that multiplies the penalty terms in SLiM|
| elastic | the ElasticNet mixing parameter in SLiM|
| pop-n | initial selected number of Most-popular in MostPop|
| maxk | the (max) number of neighbors to take into account in ItemKNN|
| node_dropout | node dropout ratio in NGCF |
| mess_dropout | mess dropout ratio in NGCF |
| kl_reg | VAE KL regularization |
