In this template the goal is to find matching terms between a question and a passage.

## Annotation setting
The worker is asked to highlight matching terms from a question and a passage. For each selected pair, the worker has to select whether the terms are identical, synonyms, a generalization, paraphrase, negation or partially overlap. The worker has to explain why it is not possible to match more terms, if less than three pairs have been annotated.

## Result vector
The crowd answers are stored in a vector, which captures each matched pair and its type T of the crowd as following, `[questionId, questionTerm, passageId, passageTerm, T1, T2, T3, T4, T5, T6]`

## Possible adaptations of this template
Identical terms could be matched on forehand.

## Screenshot
<p align="center">
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/QA/image01.png' />
</p>

## Screencast
[![Screencast](http://img.youtube.com/vi/gj_TDp_SbdA/0.jpg)](http://www.youtube.com/watch?v=gj_TDp_SbdA)