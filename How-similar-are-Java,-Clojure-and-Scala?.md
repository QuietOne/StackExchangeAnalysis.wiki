##Data used for creating topics graph
###Nodes
####Tag node
Tag node represents category, topic defined by StackExchange. It is used by StackExchange to make clusters and filter questions. The main attribute that will be used is the "name" parameter. It is unique property for all tag objects.
###Relationships
All relationships are bidirectional (Images have been taken directly from Neo4j database, which only contains directional relationship, so please, ignore the direction on relationships on these images).
####models.RelatedTagsEdge
It is used between two tags and it represents that one tag is related to other. This relationship is given by StackExchange API.
####models.SynonymTagsEdge
It is used between two tags and it represents that one tag is synonym to other. This relationship is also given by StackExchange API. 

##Used metrics
###Tag similarity
Tag similarity is custom-made metric that calculates for two tags how many first neighbors (FNs) tags of one tag are also first neighbors of second tag, of the sum of both first neighbors tags.
```
tagSimilarity = number_of_SFNs(firstTag, secondTag) / count_union(FNs(firstTag), FNs(secondTag)) * 100
```
Interval for tagSimilarity is [0,100], it is represented in percents and bigger numbers represents greater similarity.

####Example:
![First neighbors tags example](https://raw.githubusercontent.com/QuietOne/StackExchangeAnalysis/master/wiki-img/related_tags.png)

In given image, we can see that artificial-intelligence (it says artificial-..., but I know better :D ) is first neighbor of tag logic and tag lisp. In further text, they will be named as shared first neighbors (SFN), for purpose of easier explanation. 

####The example for tag similarity principle
Given the assumption that Java related tags describes feature of Java (problems, interests...), we can calculate how similar are Java, Clojure and Scala by how many of the Java related tags are also related to Clojure and Scala. In general graph this assumption does not apply, but in this situation, given the data in this format, the metric's name "Tag similarity" describes well what this metric does.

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
5. Add those tags to graph with appropriate relationships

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
where `t1.name = ourTagName`,  and result is the `distinct n`

Because it is possible that two or more synonym tags are related to the same tag, we should count only tags with the different names. There is also possibility for the first and second case to overlap, so we used union of this queries before counting them.

Calculating SFN for cluster made of tag and its synonyms can be separated in 4 different and independent pattern matching inside of graph:
```
1. (t1:Tag)-[:`models.RelatedTagsEdge`]-(n:Tag)-[:`models.RelatedTagsEdge`]-(t2:Tag)
2. (t1:Tag)-[:`models.SynonymTagsEdge`]-(:Tag)-[:`models.RelatedTagsEdge`]-(n:Tag)-[:`models.RelatedTagsEdge`]-(t2:Tag)
3. (t1:Tag)-[:`models.RelatedTagsEdge`]-(n:Tag)-[:`models.RelatedTagsEdge`]-(:Tag)-[:`models.SynonymTagsEdge`]-(t2:Tag)
4. (t1:Tag)-[:`models.SynonymTagsEdge`]-(:Tag)-[:`models.RelatedTagsEdge`]-(n:Tag)-[:`models.RelatedTagsEdge`]-(:Tag)-[:`models.SynonymTagsEdge`]-(t2:Tag)
```
where `t1.name = firstTag`, `t2.name = secondTag` and result is the `distinct n`

##Result
```
Tag similarity between:
Java & Scala:    31.914893617021278
Clojure & Scala: 39.53488372093023
Java & Clojure:  69.44444444444444
```