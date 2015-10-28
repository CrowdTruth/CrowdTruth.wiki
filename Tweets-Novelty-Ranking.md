The goal of this template is to provide a ranked list of tweets based on how much new information they bring in with respect to a given event.

## Input for the crowdsourcing task:
* a summary of the tweets:
  * for the first day of the event - the first tweet that was published
  * for the rest of the days - top scored tweets (based on their novelty score) of the previous day
* a pair of two tweets of the same day and referring to the given event

## Annotation setting
The crowd receives an event, a summary of the event and a pair of tweets. Given the summary of the event, for each pair of tweets the crowd needs to indicate which tweet provides more new information about the topic. If one or both tweets are not relevant for the given event/summary they are requested to choose the option “Irrelevant”. Following you find the six options that are given to the crowd:
* Tweet 1 provides more new information about topic x than Tweet 2
* Tweet 1 provides less new information about topic x than Tweet 2
* Both tweets provide equally new information about topic x
* Tweet 1 is relevant and Tweet 2 is irrelevant for topic x
* Tweet 1 is irrelevant and Tweet 2 is relevant for topic x
* Both tweets are irrelevant for topic x 

Next, the crowd needs to highlight the words in the tweet that point to new or known information.

## Result vector
For each input unit, in our case a combination of two tweets, we have the following annotation vectors.
It is important to notice here that we capture the workers judgments for each tweet independently, and not combined in one large annotation vector. In total, for this task, we have 8 annotation vectors:
* **tweet1/tweet2 - relevance vector**: for the given tweet, we construct a vector having a dimension of 2 - relevant and irrelevant
* **tweet1/tweet2 - novelty vector**: for the given tweet, we construct a vector having a dimension of 4 - more novel, equal novel, less novel and not applicable (if at least one of the tweets is irrelevant and they cannot be compared regarding the novelty)
* **tweet1/tweet2 - novel word vector**: in order to capture the tweet words that refer to new information, we construct a vector having the dimension equal to the number of words in the tweet + the options “none” and “check_failed”
  * none - if the tweet is irrelevant or does not bring more novelty than the other tweet
  * check_failed - if the tweet is more novel or equal novel, but no words were highlighted to show the novelty
* **tweet1/tweet2 - not novel word vector**: in order to capture the tweet words that refer to already known information, event we construct a vector having the dimension equal to the number of words in the tweet + the options “none”
  * none - if the tweet is irrelevant or no words that refer to known information were highlighted 

## Possible adaptations of this template
This template could be executed in 2 versions: (1) with gold questions, (2) without gold question, (3) versions (1)&(2) with event summary based on Wikipedia page of the event.

## Screenshot
<p align="center">
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/TweetsNoveltyRanking/noveltyRankingInstructions.png' />
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/TweetsNoveltyRanking/noveltyRankingSample.png' />
</p>