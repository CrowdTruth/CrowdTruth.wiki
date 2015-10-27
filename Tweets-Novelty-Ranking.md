The goal of this template is to provide a ranked list of tweets based on how much new information they bring in with respect to a given event.

## Annotation setting
The crowd receives an English text snippet. The crowd is asked to carefully read the text snippet and highlight words or word phrases that describe an event or a time expression. The workers are allowed to highlight a maximum of 30 time/event expressions and to remove any selection that they do not consider anymore relevant. 

An EVENT is something that happened, is happening, will happen or may happen.

A TIME EXPRESSION is a word or a phrase which describes time (e.g. yesterday, 2001, at noon, from 15.00 p.m. to 16.00 p.m., every year, weekly, etc.)

## Result vector
The crowd answers are stored in two vectors having the length equal to the number of words in the text snippet + the option "NONE".  
* **text snippet - event word vector**: in order to capture the text snippet words that refer to an event expression, we construct a vector having the dimension equal to the number of words in the text snippet + 1, for the option “NONE”; all the words that were categorized as events get a value of “1” in the worker text snippet - event word vector and “0” otherwise
* **text snippet - time word vector**: in order to capture the text snippet words that refer to a time expression, we construct a vector having the dimension equal to the number of words in the text snippet + 1, for the option “NONE”; all the words that were categorized as time expressions get a value of “1” in the worker text snippet - time word vector and “0” otherwise

## Possible adaptations of this template
This template could be executed in 2 versions: (1) with verification/explanation question, (2) without verification/explanation question

## Screenshot
<p align="center">
<img src='' />
<img src='' />
<img src='' />
</p>

Pre-processing of the tweets per event type:
the tweets were split based on the tweet - event type score
all the (short) links, RT, author mentions were removed in order to compute the similarity between the tweets; 
the tweets were sorted based on their date, in chronological order
each tweet was thus compared with each previous tweet in order to see whether the tweet could potentially bring new information, or is just a duplicate of a previous tweet   
the tweets that were identified as unique were then split based on their date - day splitting
for the pair-wise comparison of the tweet we followed the approach:
all the tweets of a particular day were compared to each other, which means that each tweet was compared with each following tweet, resulting in a number of n!k! * (n - k)!= n * (n - 1)2pairs per day, where n = total number of unique tweets in that day and k = number of tweets compared at a time => k = 2
	Input for the crowdsourcing task:
	The input consists of:
a summary of the tweets:
for the first day of the event - the first tweet that was published
for the rest of the days - top scored tweets (based on their novelty score) of the previous day
a pair of two tweets of the same day and referring to the given event type
a list of qold questions, not more than 12, that is meant to remove spammers while the task is running

	Crowdsourcing template:
	The crowd receives an event, a summary of the event and a pair of two tweets. Given the summary of the event, for each pair of tweets the crowd needs to indicate which tweet provides more new information about the topic. If one or both tweets are not relevant for the given event/summary they are requested to choose the option “Irrelevant”. Following you find the six options that are given to the crowd:
Tweet 1 provides more new information about topic x than Tweet 2
Tweet 1 provides less new information about topic x than Tweet 2
Both tweets provide equally new information about topic x
Tweet 1 is relevant and Tweet 2 is irrelevant for topic x
Tweet 1 is irrelevant and Tweet 2 is relevant for topic x
Both tweets are irrelevant for topic x 
Next, the crowd needs to highlight the words in the tweet that point to new or known information. 
