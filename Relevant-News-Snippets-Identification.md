In this template the goal is to find the relevant text snippet for a given text.

## Annotation setting
The crowd is given a short text and a set of maximum 5 text snippets. The crowd needs to read the short text and select all the text snippets that refer to that text. If none of the snippets are relevant, they need to select "none of the above". For each text snippet that was identified as relevant, the crowd needs to highlight the words in it that indicate the relation to the text. The crowd is able to highlight single words or multiple words at once. All highlighted phrases appear in a list below the snippet. To remove highlighted phrases they need to click on the 'REMOVE' button next to each phrase.

## Result vector
The result of each worker on a unit (text + up to 5 snippets) is represented as follows:
* **relevant snippets vector**: for the given unit, we construct a vector having a dimension equal to the number of text snippets + the option “none of the above”; this vector captures which text snippet is relevant to the given text
* **snippet - relevant word vector**: in order to capture the text snippet words that refer to the given text we construct for each snippet a vector having the dimension equal to the number of words in the snippet + the option "none"; 

## Screenshot
<p align="center">
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/RelevantTextSnippets/relevantTextSnippets1.png' />
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/RelevantTextSnippets/relevantTextSnippets2.png' />
</p>