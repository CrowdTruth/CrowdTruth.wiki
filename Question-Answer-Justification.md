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

## Code:
CML:
```html
<cml:radios name="Question" label='What kind of question is "{{question}}"?' validates="required">
  <cml:radio value="Subjective" label="It is a question that requires an answer that is a &lt;b&gt;subjective fact&lt;/b&gt; or &lt;b&gt;an opinion&lt;/b&gt;. (e.g. &quot;Who is the best ...?&quot;) "/>
  <cml:radio value="YesNo" label="It is a question that requires a &lt;b&gt;Yes/No answer&lt;/b&gt;. (e.g. &quot;Is the sky blue?&quot;)"/>
  <cml:radio value="NotYesNo" label="It is a question that requires a &lt;b&gt;different answer&lt;/b&gt; than Yes/No. (e.g. &quot;What is the capital of ...?&quot;)" id=""/>
  <cml:radio value="Unanswerable" label="It is a question that &lt;b&gt;makes no sense&lt;/b&gt;. (e.g. &quot;The king?&quot;)" id=""/>
</cml:radios>

<h1>For the question "<span class="question">{{question}}</span>", complete the parts below:</h1>
<cml:checkboxes name="Justifying" label="Part 1. Read the following passages and select ALL that give THE ANSWER to the question above:">
  <cml:checkbox value="{{id1}}" label="{{passage1}}"/>
  <cml:checkbox value="{{id2}}" label="{{passage2}}"/>
  <cml:checkbox value="{{id3}}" label="{{passage3}}"/>
  <cml:checkbox value="{{id4}}" label="{{passage4}}"/>
  <cml:checkbox value="{{id5}}" label="{{passage5}}"/>
  <cml:checkbox value="{{id6}}" label="{{passage6}}"/>
</cml:checkboxes>

<cml:radios name="Answer" label="Part 2. Based on the passages you read in Part 1, choose one of the following:" validates="required">
  <cml:radio value="Noanswer" label="None of the passages contains the answer to the question"/>
  <cml:radio value="Yes" label='The answer to "{{question}}" is YES' />
  <cml:radio value="No" label='The answer to "{{question}}" is NO' />
  <cml:radio value="Other" label='The answer to "{{question}}" is different than YES or NO:' />
  <cml:radio value="Unanswerable" label="The question makes no sense (e.g. &quot;The King?&quot;)" />
</cml:radios>

<cml:text name="What is the specific answer to this question?" only-if="answer:[Other]" />
```

CSS:
```css
.question {
 color:blue;
  margin: 10px 0 10px 0;
}
.checkboxes .cml_row {
  margin: 10px 0 10px 0; 
}
```

JS:
```js
require(['jquery-noconflict'], function(jQuery) {
  
  //Ensure MooTools is where it must be
  Window.implement('$', function(el, nc){
    return document.id(el, nc, this.document);
  });
  var $ = window.jQuery;
    
    $('.checkboxes').html(function() {
    var elems = $(this).children('.cml_row');
    var i = elems.length, j, temp;
    while ( --i )
    {
      j = Math.floor( Math.random() * (i - 1) );
      temp = elems[i];
      elems[i] = elems[j];
      elems[j] = temp;
    }
    
    $(this).children('.cml_row').remove();  
    for(var i=0; i < elems.length; i++) {
      if($(elems[i]).find('input').attr('value') != "No data available") {
        $(this).append(elems[i]);
      }
    }
  });

  
  
  $('.checkboxes input').on('change', function() {
    var that = this;
    $(this).closest('.cml_row').css("background-color", function() {
        return that.checked ? "#99FF99" : "";
    });    
  });
});
```