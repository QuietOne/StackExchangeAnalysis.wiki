##Data used for creating topics graph
###Nodes
####Tag node
Tag node represents category, topic defined by StackExchange. It is used by StackExchange to make clusters and filter questions. The main attribute that will be used is the `name` parameter. It is unique property for all tag objects.
####User node
User node represents user and his/her preferences, that can be acquired by StackExchange API. The main attribute that will be used is the `user_id` parameter.
###Relationships
####models.TopAskersEdge
It is used between user and tag and it represents that the user is top asker for the specified tag. This relationship is given by StackExchange API.
####models.TopTagsEdge
It is used between user and tag and it represents that the questions with the specified tag is the tag that the user most often asked for.

Note: This relationships are not identical. If user asked most questions for the tag java, that doesn't necessary means that he is the top asker for java, and vice versa.

##Used metrics
###Point mutual information
Point mutual information, is a measure of association used in information theory and statistics. In contrast to mutual information (MI) which builds upon PMI, it refers to single events, whereas MI refers to the average of all possible events. For more information check [wikipedia](http://en.wikipedia.org/wiki/Pointwise_mutual_information).

##Procedure for calculating PMI
1. Finding the top askers for both given tags
2. Finding all top tags in which those top askers were also active
3. Calculating x as the number of different tags associated to top askers for the first tag
4. Calculating y as the number of different tags associated to top askers for the second tag
5. Calculating N as the number of different tags associated to top askers for both tags
6. Calculating PMI with the formula: `pmi(x;y) = log (p(x,y)/(p(x)*p(y)))` 

##Results
```
Java & Scala:     	
 x:      917
 y:      898
 x,y:    387
 N:      1428
 P(x,y): 0.2710084033613445
 p(x):   0.6421568627450981
 P(y):   0.6288515406162465
 PMI:   -0.3054695464614836
```

```
Clojure & Scala:
 x:      954
 y:      898
 x,y:    429
 N:      1423
 P(x,y): 0.30147575544624033
 p(x):   0.6704146170063247
 P(y):   0.6310611384399156
 PMI:   -0.28259855037255405
```
 
```
Java & Clojure:
 x:      917
 y:      954
 x,y:    344
 N:      1527
 P(x,y): 0.22527832351015062
 p(x):   0.6005239030779306
 P(y):   0.6247544204322201
 PMI:   -0.3422321519192951
```