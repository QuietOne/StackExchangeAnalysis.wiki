##Data used for creating social graph
###Nodes
####Tag object
Tag object is considered self-explanatory, so there will not be further discussion for its usage. The main attribute that will be used is the "name" parameter. It is unique property for all tag objects.
###Relationship
####models.RelatedTagsEdge
It is used between two tags and it represents that one tag is related to other. This relationship is given by StackExchange API. For question how did they do that, is unknown and it is irrelevant for this example.
####models.SynonymTagsEdge
It is used between two tags and it represents that one tag is synonym to other. This relationship is also given by StackExchange API. 

##Used metrics
###Tag similarity
Tag similarity is custom-made metric that calculates for two tags how many first neighbors (FN) tags of one tag are also first neighbors of second tag, of the sum of both first neighbors tags.

![First neighbors tags example](https://raw.githubusercontent.com/QuietOne/StackExchangeAnalysis/master/wiki-img/related_tags.png)

In given image, we can see that artificial-intelligence (it says artificial-..., but I know better :D ) is first neighbor of tag logic and tag lisp. In further text, they will be named as shared first neighbors (SFN), for purpose of easier explanation. 

```
tagSimilarity = number_of_SFNs(firstTag, secondTag) / number_of_FNs(firstTag + secondTag) * 100  
```
Interval for tagSimilarity is [0,100], it is represented in percents and bigger numbers represents greater similarity.

####The practicality of tag similarity
Given the assumption that Java related tags describes feature of Java (problems, interests...), we can calculate how similar are Java, Clojure and Scala by how many of the Java related tags are also related to Clojure and Scala. In general social network this does not apply, but in this situation, given the data in this format, Tag similarity metric really intuitively explains what it does.

##Procedure for calculating tag similarity
###1. Changing the metric to suit the needs of data
Tag similarity metrics would be easy to implement if there were only one node type (tag) and only one relationship between them (models.RelatedTagsEdge). This is not the case, and so there will be changes in calculating tag similarity. The main idea of tag similarity is the same, we search for FN for models.RelatedTagsEdge, but before can do that we should group tags with models.SynonymTagsEdge between them as one complex tag. In practice this means that definition of FN will change FN will not be only the first neighbor of that tag, but the first neighbor of any its synonym tags.

####Example
Java synonym tags are: jre, java-libraries, jdk, core-java, j2se... With these tags we have one smaller graph with nodes (Tag) and relationship (models.SynonymTagsEdge) within global graph with two types of relationships. Any tag that is in models.RelatedTagsEdge relationship with java, jre, java-libraries, jdk, core-java, j2se... is FN that will be counted for tag similarity purposes.

###2. Getting data from StackExchange API
1. Add Java, Scala and Clojure tags to graph
2. Get synonym tags for Java, Scala and Clojure
3. Add those tags to graph with appropriate relationships
4. Get related Tags for all tags in graph
5. add those tags to graph with appropriate relationships

###3. Calculating the Tag similarity
At this stage, we have all needed data to calculate tag similarity. We just need to go through graph and count FNs and SFNs. 

Calculating FN can be separed in 2 different pattern matching inside of graph:
*  getting the related tag
```
(t1:Tag)-[:`models.RelatedTagsEdge`]-(n:Tag) 
```
* getting the related tag of the synonym tag
```
(t1:Tag)-[:`models.SynonymTagsEdge`]-(:Tag)-[:`models.RelatedTagsEdge`]-(n:Tag)
```

Because it is possible that two or more synonym tags are related to the same tag, we should count only tags with the different names. There is also possibility for the first and second case to overlap, so we used union of this queries before counting them.

Calculating SFN can be separated in 4 different and independent pattern matching inside of graph:
```Cypher
1. (t1:Tag)-[:`models.RelatedTagsEdge`]-(n:Tag)-[:`models.RelatedTagsEdge`]-(t2:Tag)
2. (t1:Tag)-[:`models.SynonymTagsEdge`]-(:Tag)-[:`models.RelatedTagsEdge`]-(n:Tag)-[:`models.RelatedTagsEdge`]-(t2:Tag)
3. (t1:Tag)-[:`models.RelatedTagsEdge`]-(n:Tag)-[:`models.RelatedTagsEdge`]-(:Tag)-[:`models.SynonymTagsEdge`]-(t2:Tag)
4. (t1:Tag)-[:`models.SynonymTagsEdge`]-(:Tag)-[:`models.RelatedTagsEdge`]-(n:Tag)-[:`models.RelatedTagsEdge`]-(:Tag)-[:`models.SynonymTagsEdge`]-(t2:Tag)
```
With these calculation there is one more thing that should be noticed. We don't have the value
`number_of_FNs(firstTag + secondTag)`, but it can be expressed with previous calculated data as
`number_of_FNs(firstTag + secondTag) = number_of_FNs(firstTag) + number_of_FNs(secondTag) - number_of_SFNs(firstTag, secondTag)` as those are calculated twice when separately counting FNs of firstTag and secondTag.

##Result
```
Tag similarity between:
Java & Scala:    31.914893617021278
Clojure & Scala: 39.53488372093023
Java & Clojure:  69.44444444444444
```