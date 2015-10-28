In this template the goal is to find the related/relevant topic (from a known list) for the given tweet.

## Input for the crowdsourcing task: 
The input consists of English tweets and a list of 9 event types that have a high probability to be referred to in the tweets. The list of event types is the following: 
* [Davos_world_economic_forum_2014]
* [2014_anti-China_protests_in_Vietnam]
* [Islands_disputed_between_China_and_Japan]
* [FIFA_worldcup_2014]
* [Korean_MV_Sewol_ferry_sinking]
* [Japan_whaling_and_dolphin_hunting]
* [Disappearance_of_Malaysia_Airlines_Flight_370]
* [Ukraine_crisis_2014]
* [NONE OF THE ABOVE]

## Annotation setting
The crowd receives a tweet and the list of 8 event types aforementioned + the option “NONE”. First, the crowd is asked to select all the events that are referred to in the tweet. Second, the crowd is asked to highlight all the word phrases in the tweet that refer to the selected event(s) and link the highlighted word phrases with the selected event types (in case multiple events are selected). If none of the events are referred to in the tweets, the workers can choose an 9th option, “NONE”. In this case they are not requested to highlight any word phrase in the tweet but type in “N/A”. 

## Result vector
The result of each worker on a tweet is represented as follows:
* **tweet event type vector**: for the given event types, we construct a vector having a dimension of 9 (the event types + option “none”)
* **tweet - event type word vector**: in order to capture the tweet words that refer to the selected event we construct a vector having the dimension equal to the number of words in the tweet, for each event type that was selected

## Possible adaptations of this template
This template could be executed in other versions as well: (1) with a different list of events/topics, (2) without linking the highlighted words with the event/topic, (3) with the option "OTHER TOPIC" and a text field where the workers can provide the topic of the tweet.

## Screenshot
<p align="center">
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/RelevantTweets/relevantTweetsInstructions.png' />
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/RelevantTweets/eventIdentification.png' />
</p>