In this template the goal is to find passages that give the answer to a question.

## Annotation setting
The worker is asked to choose whether a given question makes sense, or if the answer to the question is subjective, yes or no, or a different answer. For up to six passages, the worker then has to select those that give the answer to that question. Last, the worker has to give the answer to the question based on what was read in the passages. The answer can be yes, no or other. The worker can also choose that none of the given passages contains the answer, or that the question makes no sense.

## Result vector
The crowd answers are stored in a vector, which captures each selection as the question type T, answer A and justifying passage P of the crowd as following, `[T1A1,T1A2,T1A3,T1A4,T1A5, T2A1,T2A2,T2A3,T2A4,T2A5, T3A1,T3A2,T3A3,T3A4,T3A5,T4A1,T4A2,T4A3,T4A4,T4A5, P1, P2, P3, P4, P5, P6, BadCombination, AnswerNoJustification, JustificationNoAnswer]`

## Possible adaptations of this template
The worker could be made aware that their annotation does not make sense e.g. if the answer to the question is other than yes or no, but the given answer is yes.

## Screenshot
<p align="center">
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/QA/image00.png' />
</p>