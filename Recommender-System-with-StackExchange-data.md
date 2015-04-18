##The problem
For any given tag recommend to user questions that he can find amusing to read.

##The ideas for solution
It is possible to recommend question:

1. based on its properties (answer_counts, is_answered, score, last_activity_date...)
2. posted by the person who is by some metrics important node in graph for the given tag)  
3. based on some centrality measure of question for the given tag (some metrics are included to calculate value of question)

Implemented recommender system is hybrid of options 1. and 3.

##Data used for creating graph
###Nodes
####Tag node
####Question node
Question node with data relevant for that question, such as link, score, view_count. Unique property for questions is question_id given by StackExchange API and it is used for getting more data about that specific question.
###Relationships
####models.RelatedTagsEdge
####models.SynonymTagsEdge
####models.BelongsEdge
It is used between tag and question to represent that question belongs to some tag.
####models.FAQEdge
It is used between tag and question to represent frequently asked questions for the given tag.
####models.RelatedQuestionsEdge
It is used between two questions to represent that two questions are related.
####models.SimilarTagsEdge
It is used between two tags, and it represents that two tags are similar. This relationship is unlike others because this is not made with StackExchange API, but with tag similarity metric. If tag similarity between two tags are greater than threshold, a models.SimilarTagsEdge will be created between them. In this example threshold has been set to 60% percents. The value has been decided empirically.
##Used metrics
###Tag similarity
##Procedure for recommending question
Getting data for recommendation is time and memory consuming.
###1. Getting data from StackExchange API
1. Add the specified tag to the graph
2. Get the synonym tags for the specified tag
3. Add the synonym tags to the graph
4. For each tag in the graph
   1. Get FAQ for the tag
   2. Add questions with appropriate relationship to the graph
   3. Get number of questions related to that tag (It is not really random, but without knowing the order of given questions by StackExchange, we can treat them as random). The number of questions can be randomly set at the beginning of process for different results. This recommender system has set number of questions to 100, as it is the maximum number of questions returned by one StackExchange API call.
   4. Add questions and belongs relationship to the graph, add additional tags if needed (question can have more than 1 tag to which it belongs)
   5. For each of those "random" question
      1. Get from graph to which tags it belongs
      2. Calculate the tag similarity between specified tag and tags extracted from the graph
      3. If tag similarity > 60 then add models.SimilarityTagsEdge to the graph
      4. If similar also get FAQ from StackExchange and add it to the graph
      5. If similar also get "random" questions from StackExchange and add it to the graph
5. Get for all questions in graph related questions from StackExchange
6. Add questions to the graph

###2. Calculating questions relevancy
1. Setting weights for question's properties
   Weights are constants that defines values of some question's properties such as: score, answer_count, is_answered... In this recommender system, weights used are:
   * `weightScore = 0.5` (arbitrary chosen)
   * `weightAnswerCount = 0.3` (arbitrary chosen)
   * `weightIsAnswered = 2000` (it is set to be big enough value to get more answered questions)
   * `weightViewCount = 0` (adding bigger coefficient results in getting older questions, sometimes obsolete questions)
   * `weightBelongs = 1000000` (adding additional value for those questions that belongs to specified tag)

   Weight for belonging one question to the specified tag may seem as overhead, but it important to include it in calculation because without it recommender system can recommend questions that are not so related with the specified tag, if the specified tag is not so popular in community (score for its questions is low, or there aren't many questions with that tag). It is not possible to exclude all not "so related" questions because if there aren't many or even any questions with given tag, recommender system won't return enough questions, and from the big picture, recommender system should return interesting questions to user, not only questions related to specified tag.
2. Setting penalties for questions that are distant from the specified tag
This has same function as the weight for the belonging one question to the specified tag. The penalty is named `alpha` and value must in interval [0,1]. 0 means that all questions that do not belong to specified tag will not be included (not recommended, as stated before), and 1 means that will be no penalties for distant questions inside graph (also not recommended). (I have used `0.05` and it gave results that I find interesting.)
3. Getting all questions starting from the given tag to the specified path length (all connections are included in this search)
4. Calculating value of question with formula:

   ```
value = alpha^distance_from_tag * ((answer_count * weightAnswerCount) + (isAnswered * weightIsAnswered) + (view_count * weightViewCount) + (score * weightScore) + (belongs * weightBelongs))
   ```
5. Sorting questions by value
6. Return the the specified number of questions by the greatest values

##Result
Recommended questions for tag artificial-intelligence:
```
http://stackoverflow.com/questions/20027598/why-should-weights-of-neural-networks-be-initialized-to-random-numbers
http://stackoverflow.com/questions/1766461/how-are-neural-networks-used-when-the-number-of-inputs-could-be-variable
http://stackoverflow.com/questions/740389/good-implementations-of-reinforcement-learning
http://stackoverflow.com/questions/336440/prerequisites-needed-to-read-books-on-neural-networks-and-understand-them
http://stackoverflow.com/questions/628297/are-evolutionary-algorithms-and-neural-networks-used-in-the-same-problem-domains
http://stackoverflow.com/questions/15625359/support-vector-machine-for-java
http://stackoverflow.com/questions/10640755/how-to-utilize-hebbian-learning
http://stackoverflow.com/questions/2741040/video-game-bots
http://stackoverflow.com/questions/539859/how-to-create-real-life-robots
http://stackoverflow.com/questions/8107994/artificial-neural-network-tutorial-with-step-by-step-code-implementation
http://stackoverflow.com/questions/683124/neural-networks-obsolete
```

##Further development possibilities:
* improving recommendation by adding user, and other available connections by StackExchange
* improving downloading procedure that will guarantee better data availability
* improving recommendation by adding more sites from StackExchange (in this project, only StackOverflow was used)
* improving recommendation by adding more complex queries:
  * more tags (the easiest way is to get for each tag relevant data, if graph is not connected, then there is no solution, if there is then calculate most popular questions for each, add values calculated by each and return the questions with the biggest values)