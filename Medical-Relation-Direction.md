In this template the goal is to provide the direction of the selected relation provided by the RelEx task.

## Annotation setting
The workers are given a medical sentence with two highlighted terms (factors) and a relation between the factors. They are asked to select one of three options (1) the relation direction is term1 → term2, (2) the relation direction is term2 → term1, or (3) there is no relation between the two terms. For this task only one answer is allowed. Additionally, gold sentences are used to easily identify low quality or spam.

## Result vector
The crowd answers are stored in a vector, which captures each selection of the crowd as following: `[DirT1T2, DirT2T1, NoDir]`

## Possible adaptations of this template
This template could be executed in two versions, (1) without gold sentences, (2) without gold sentences.

## Screenshot
<p align="center">
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/RelDir/RelDir.png' />
</p>

## Code
```html
<p id="sentence"><i>
{{sentence_text}}</i></p>
<cml:radios validates="required" label="Which of the following statements is EXPRESSED in the SENTENCE above?" class="" name="direction" gold="true">
  <cml:radio label="{{terms_first_text}} {{relation_noprefix}} {{terms_second_text}}" value="term1_term2"/>
  <cml:radio label="{{terms_second_text}} {{relation_noprefix}} {{terms_first_text}}" value="term2_term1"/>
  <cml:radio label="-{{relation_noprefix}}- is NOT EXPRESSED between the two PHRASES" value="no_relation"/>
</cml:radios>
```