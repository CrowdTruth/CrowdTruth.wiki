In this template the goal is to highlight in the given text snippet (sentence) all the events and time mentions.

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
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/Events&TimeMentionsInNews/event&timeAnnotation.png' />
</p>