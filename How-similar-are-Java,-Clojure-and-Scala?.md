##Used metrics
###Network Closure
A measure of the completeness of relational triads. An individual’s assumption of network closure (i.e. that their friends are also friends) is called transitivity. Transitivity is an outcome of the individual or situational trait of Need for Cognitive Closure.

##The idea
The assumption is that Java related topics describes feature of Java (problems, interests...). With that assumption we can calculate how similar are Java, Clojure and Scala by how many of the Java related topics are also related to Clojure and Scala. 

##Implementation
###Downloading process
- persist Tags: Java, Scala, Clojure
- get synonyms for: Java, Scala, Clojure
- persist synonyms
- get related Tags for all persisted Tags

###"NetworkClosure" metric implementation
In this stage of calculation there are Nodes that represents Tags (topics), and two different relationships (Synonyms and Related). We should find how percent of all related topics from one tag and another are related to both. 
![Graph Tags](https://github.com/QuietOne/StackExchangeAnalysis/blob/master/graph_tags.png)

There are 4 cases to this problem:
```
1. (FirstTag) - related - () - related - (SecondTag)
2. (FirstTag) - synonym - () - related - () - related - (SecondTag)
3. (FirstTag) - related - () - related - () - synonym - (SecondTag)
4. (FirstTag) - synonym - () - related - () - related - () - synonym - (SecondTag)
```

The sum of this paths are similarCount. The sum of all related topics is sum of all related tags to first (including ones related to synonyms) and all related tags to second minus similarCount (as it was included twice).

Network closure = similarCount / sum * 100

##Result
```
Network closures between:
Java & Scala:    31.914893617021278
Clojure & Scala: 39.53488372093023
Java & Clojure:  69.44444444444444
```