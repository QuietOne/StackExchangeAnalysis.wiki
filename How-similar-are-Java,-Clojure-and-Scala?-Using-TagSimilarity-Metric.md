##Data used for creating topics graph
###Nodes
####Tag node
Tag node represents a category or a topic defined by StackExchange. It is used by StackExchange to make clusters and filter questions. The main property that will be used is the "name" parameter. It is unique property for all tag objects.
###Relationships
All relationships are bidirectional.
Note: Images given below were taken directly from Neo4j database, which only contains directional relationship, so, please, ignore the direction of relationships on these images.
####models.RelatedTagsEdge
It is used between two tags and it represents that one tag is related to the other. This relationship is given by the StackExchange API.
####models.SynonymTagsEdge
It is used between two tags and it represents that one tag is synonym to the other. This relationship is also given by the StackExchange API. 

##Used metrics
###Tag similarity
![First neighbors tags example](https://raw.githubusercontent.com/QuietOne/StackExchangeAnalysis/master/wiki-img/related_tags.png)

In the given image above, we can see the artificial-intelligence is the first neighbor (FN) of the tag logic and the tag lisp. In the text that follows, they will be named as shared first neighbor (SFN), for purpose of easier explanation. 

Tag similarity is custom-made metric that calculates for two given tags the percentage of their shared first neighbors that are also the first neighbors of both tags.
```
tagSimilarity = (number_of_SFNs(firstTag, secondTag) / count_union(FNs(firstTag), FNs(secondTag))) * 100
```
Interval for tagSimilarity is [0,100], it is represented in percentages and bigger numbers represents greater similarity.

####The intuition for the tag similarity metric
Given the assumption that tags related to Java describe features of Java (problems, interests...), we can calculate how similar are Java, Clojure and Scala by how many of the Java related tags are also related to Clojure and Scala.

##Procedure for calculating tag similarity
###1. Changing the metric to suit the needs of data
Tag similarity metrics would be easy to implement if there were only one node type (tag) and only one relationship between nodes (models.RelatedTagsEdge). This is not the case, and so there will be changes in calculating tag similarity. The main idea of tag similarity is the same, we search for FN for models.RelatedTagsEdge, but before can do that we should group tags with models.SynonymTagsEdge between them to form one complex tag. In practice this means that definition of FN will change FN will not be only the first neighbor of that tag, but the first neighbor of any its synonym tags.

####Example
Java synonym tags are: jre, java-libraries, jdk, core-java, j2se... With these tags we have one smaller graph with nodes (Tag) and relationship (models.SynonymTagsEdge) within global graph with two types of relationships. Any tag that is in models.RelatedTagsEdge relationship with java, jre, java-libraries, jdk, core-java, j2se... is FN that will be counted for tag similarity purposes.

###2. Getting data from StackExchange API
The process of obtaining the data and building a graph is explained on the example of three tags: Java, Scala and Clojure.

1. Add Java, Scala and Clojure tags to graph
2. Get synonym tags for Java, Scala and Clojure
3. Add those tags to the graph with appropriate relationships
4. Get related tags for all tags in the graph
5. Add those tags to the graph with appropriate relationships

###3. Calculating the Tag similarity
At this stage, we have all needed data to calculate tag similarity. We just need to go through the graph and count FNs and SFNs. 

Calculating FN can be separated in 2 different pattern-matching tasks within the graph:
* getting the related tag
```
(t1:Tag)-[:`models.RelatedTagsEdge`]-(n:Tag) 
```
* getting the related tag of the synonym tag
```
(t1:Tag)-[:`models.SynonymTagsEdge`]-(:Tag)-[:`models.RelatedTagsEdge`]-(n:Tag)
```
where `t1.name = ourTagName`,  and the result is the `distinct n`, different tags that can be matched in the previously given patterns. Those tags (named n) are the FN, we are looking for.

Because it is possible that two or more synonym tags are related to the same tag, we should count only tags with the different names. There is also possibility for the first and second case to overlap, so we used union of these queries before counting them.

Calculating SFN for cluster made of tag and its synonyms can be separated in 4 different and independent patterns to be matched within the graph:
```
1. (t1:Tag)-[:`models.RelatedTagsEdge`]-(n:Tag)-[:`models.RelatedTagsEdge`]-(t2:Tag)
2. (t1:Tag)-[:`models.SynonymTagsEdge`]-(:Tag)-[:`models.RelatedTagsEdge`]-(n:Tag)-[:`models.RelatedTagsEdge`]-(t2:Tag)
3. (t1:Tag)-[:`models.RelatedTagsEdge`]-(n:Tag)-[:`models.RelatedTagsEdge`]-(:Tag)-[:`models.SynonymTagsEdge`]-(t2:Tag)
4. (t1:Tag)-[:`models.SynonymTagsEdge`]-(:Tag)-[:`models.RelatedTagsEdge`]-(n:Tag)-[:`models.RelatedTagsEdge`]-(:Tag)-[:`models.SynonymTagsEdge`]-(t2:Tag)
```
where `t1.name = firstTag`, `t2.name = secondTag` and result is the `distinct n`, different tags that can be matched in the previously given patterns. Those tags (named n) are the SFN, we are looking for.

##Result
```
Tag similarity between:
Java & Scala:    31.914893617021278
Clojure & Scala: 39.53488372093023
Java & Clojure:  69.44444444444444
```