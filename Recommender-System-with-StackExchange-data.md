##The problem
For any given tag recommend to user questions that he can find amusing to read.

##The ideas for solution
It is possible to recommend question:

1. based on its properties (answer_counts, is_answered, score, last_activity_date...)
2. posted by the person who is by some metrics important node in graph for the given tag)  
3. based on some centrality degree of question for the given tag

Implemented recommender system is hybrid of numbers 2. and 3.

##Data used for creating graph
###Nodes
####Tag object
####Question object
Question object with data relevant for that question, such as link, score, view_count. Unique property for questions is question_id given by StackExchange API and it is used for getting more data about that specific question.
###Relationships
####models.RelatedTagsEdge
####models.SynonymTagsEdge
####models.BelongsEdge
It is used between tag and question to represent that question belongs to some tag.
####models.FAQEdge
It is used between tag and question to represent what questions are frequently asked by some tag.
####models.RelatedQuestionsEdge
It is used between two questions to represent that two questions are related. StackExchange does not defined what does it really mean, but it doesn't really matter.
####models.SimilarTagsEdge
It is used between two tags, and it represents that two tags are similar. This relationship is unlike others because this is not made with StackExchange API, but with tag similarity metric. If tag similarity between two tags are greater than 60, a models.SimilarTagsEdge will be created between them. 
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
   3. Get random bunch of questions related to that tag (It is not really random, but without knowing the order of given questions by StackExchange, we can treat them as random)
   4. Add questions and belongs relationship to the graph, add additional tags if needed (question can have more than 1 tag to which it belongs)
   5. For each of those "random" question
      1. Get from graph to which tags it belongs
      2. Calculate the tag similarity between specified tag and tags extracted from the graph
      3. If tag similarity > 60 then add models.SimilarityTagsEdge to the graph
      4. If similar also get FAQ from StackExchange and add it to the graph
      5. If similar also get "random" questions from StackExchange and add it to the graph
5. Get for all questions in graph related questions from StackExchange
6. Add questions to the graph

###2. Calculate questions
1. Set weights for question's properties, and penalties for questions that are distant from the specified tag
2. Getting all questions starting from the given tag to the specified depth
3. Calculating value of question with formula
4. Sorting questions by value
5. Return the the specified number of questions by the greatest values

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