The goal of this template is to asses the sentiment and the intensity of highlighted word phrases and the overall sentiment and intensity of the given text snippet/sentence/tweet.

## Annotation setting
The crowd receives a text snippet/sentence/tweet and a set of highlighted terms. As part of the input we also provide a list of sentiments: “Positive”, “Negative”, “Neutral/No Sentiment” and a list of intensities: “Low”, “Medium”, “High”. First, the crowd is asked to indicate for each highlighted term the sentiment expressed in the text. Next, for each selected sentiment, the crowd needs to indicate the intensity of the sentiment that is expressed in the tweet. If there is no sentiment related to the term or there is a neutral sentiment, then the crowd workers are required to select the option "NO SENTIMENT or NEUTRAL". The final step of the crowdsourcing task is to provide the overall sentiment and intensity of the text snippet/sentence/tweet.

## Result vector
The result of each worker on a text snippet/sentence/tweet is represented as follows:
* for each highlighted term we construct the following two vectors:
  * a sentiment vector with three components: positive, negative, neutral; the component that was chosen by a worker gets a value of 1, and 0 otherwise
 * an intensity vector with three components: high, medium, low; the component that was chosen by a worker gets a value of 1, and 0 otherwise
* for the text snippet/sentence/tweet itself we construct as well two vectors:
  * a sentiment vector with three components: positive, negative, neutral; the component that was chosen by a worker gets a value of 1, and 0 otherwise
  * an intensity vector with three components: high, medium, low; the component that was chosen by a worker gets a value of 1, and 0 otherwise

## Screenshot
<p align="center">
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/Sentiment Analysis/sentimentAnalysisInstructions.png' />
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/Sentiment Analysis/sentimentAnalysis.png' />
</p>