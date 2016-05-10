In this template the goal is to find matching terms between a question and a passage.

## Annotation setting
The worker is asked to highlight matching terms from a question and a passage. For each selected pair, the worker has to select whether the terms are identical, synonyms, a generalization, paraphrase, negation or partially overlap. The worker has to explain why it is not possible to match more terms, if less than three pairs have been annotated.

## Result vector
The crowd answers are stored in a vector, which captures each matched pair and its type T of the crowd as following, `[questionId, questionTerm, passageId, passageTerm, T1, T2, T3, T4, T5, T6]`

## Possible adaptations of this template
Identical terms could be matched on forehand.

## Screenshot
<p align="center">
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/dev/public/images/templates/QA//passage-alignment.png' />
</p>

## Screencast
[![Screencast](http://img.youtube.com/vi/gj_TDp_SbdA/0.jpg)](http://www.youtube.com/watch?v=gj_TDp_SbdA)

## Code
CML:
```html
<label class="legend">Match terms in the Question to terms in the Passage</label>
<div class='alignment'>
  <fieldset>
    <legend>QUESTION:</legend>
    <div class='passage' id='passage1'>{{question}}</div>
  </fieldset>
  <hr />
  <fieldset>
    <legend>PASSAGE:</legend>
    <div class='passage' id='passage2'>{{passage}}</div>
  </fieldset>
  
  <br />
  
  <cml:hidden name='rel0a' /><cml:hidden name='rel0b' />
  <cml:hidden name='rel1a' /><cml:hidden name='rel1b' />
  <cml:hidden name='rel2a' /><cml:hidden name='rel2b' />
  <cml:hidden name='rel3a' /><cml:hidden name='rel3b' />
  <cml:hidden name='rel4a' /><cml:hidden name='rel4b' />
  <cml:hidden name='rel5a' /><cml:hidden name='rel5b' />
  <cml:hidden name='rel6a' /><cml:hidden name='rel6b' />
  <cml:hidden name='rel7a' /><cml:hidden name='rel7b' />
  <cml:hidden name='rel8a' /><cml:hidden name='rel8b' />
  <cml:hidden name='rel9a' /><cml:hidden name='rel9b' />
  <cml:hidden name='rel10a' /><cml:hidden name='rel10b' />
  <cml:hidden name='rel11a' /><cml:hidden name='rel11b' />
  <cml:hidden name='rel12a' /><cml:hidden name='rel12b' />
  <cml:hidden name='rel13a' /><cml:hidden name='rel13b' />
  <cml:hidden name='rel14a' /><cml:hidden name='rel14b' />
  <cml:hidden name='rel15a' /><cml:hidden name='rel15b' />
  <cml:hidden name='rel16a' /><cml:hidden name='rel16b' />
  <cml:hidden name='rel17a' /><cml:hidden name='rel17b' />
  <cml:hidden name='rel18a' /><cml:hidden name='rel18b' />
  <cml:hidden name='rel19a' /><cml:hidden name='rel19b' />
  <cml:hidden name='rel20a' /><cml:hidden name='rel20b' />
  <cml:hidden name='rel21a' /><cml:hidden name='rel21b' />
  <cml:hidden name='rel22a' /><cml:hidden name='rel22b' />
  <cml:hidden name='rel23a' /><cml:hidden name='rel23b' />
  <cml:hidden name='rel24a' /><cml:hidden name='rel24b' />
  <cml:hidden name='rel25a' /><cml:hidden name='rel25b' />
  <cml:hidden name='rel26a' /><cml:hidden name='rel26b' />
  <cml:hidden name='rel27a' /><cml:hidden name='rel27b' />
  <cml:hidden name='rel28a' /><cml:hidden name='rel28b' />
  <cml:hidden name='rel29a' /><cml:hidden name='rel29b' />
  
  
  
  <cml:group class='relations' label='What is the type of the matched terms?' instructions='In the question or passage, click on a WORD or drag across a RANGE OF WORDS that you want to select. Click on the current selection to undo your selection. An added match can be removed by clicking the [x]. You can select up to 30 pairs.'>
    
<cml:select name='rel0' class='relation hidden' validates="required"><cml:option value='ide' label="is identical to"/><cml:option value='syn' label="is a synonym of" /><cml:option value='gen' label="generalizes" /><cml:option value='par' label="paraphrases"/><cml:option value='neg' label="negates"/><cml:option value='int' label="overlaps with"/></cml:select>
<cml:select name='rel1' class='relation hidden' validates="required"><cml:option value='ide' label="is identical to"/><cml:option value='syn' label="is a synonym of" /><cml:option value='gen' label="generalizes" /><cml:option value='par' label="paraphrases"/><cml:option value='neg' label="negates"/><cml:option value='int' label="overlaps with"/></cml:select>
<cml:select name='rel2' class='relation hidden' validates="required"><cml:option value='ide' label="is identical to"/><cml:option value='syn' label="is a synonym of" /><cml:option value='gen' label="generalizes" /><cml:option value='par' label="paraphrases"/><cml:option value='neg' label="negates"/><cml:option value='int' label="overlaps with"/></cml:select>
<cml:select name='rel3' class='relation hidden' validates="required"><cml:option value='ide' label="is identical to"/><cml:option value='syn' label="is a synonym of" /><cml:option value='gen' label="generalizes" /><cml:option value='par' label="paraphrases"/><cml:option value='neg' label="negates"/><cml:option value='int' label="overlaps with"/></cml:select>
<cml:select name='rel4' class='relation hidden' validates="required"><cml:option value='ide' label="is identical to"/><cml:option value='syn' label="is a synonym of" /><cml:option value='gen' label="generalizes" /><cml:option value='par' label="paraphrases"/><cml:option value='neg' label="negates"/><cml:option value='int' label="overlaps with"/></cml:select>
<cml:select name='rel5' class='relation hidden' validates="required"><cml:option value='ide' label="is identical to"/><cml:option value='syn' label="is a synonym of" /><cml:option value='gen' label="generalizes" /><cml:option value='par' label="paraphrases"/><cml:option value='neg' label="negates"/><cml:option value='int' label="overlaps with"/></cml:select>
<cml:select name='rel6' class='relation hidden' validates="required"><cml:option value='ide' label="is identical to"/><cml:option value='syn' label="is a synonym of" /><cml:option value='gen' label="generalizes" /><cml:option value='par' label="paraphrases"/><cml:option value='neg' label="negates"/><cml:option value='int' label="overlaps with"/></cml:select>
<cml:select name='rel7' class='relation hidden' validates="required"><cml:option value='ide' label="is identical to"/><cml:option value='syn' label="is a synonym of" /><cml:option value='gen' label="generalizes" /><cml:option value='par' label="paraphrases"/><cml:option value='neg' label="negates"/><cml:option value='int' label="overlaps with"/></cml:select>
<cml:select name='rel8' class='relation hidden' validates="required"><cml:option value='ide' label="is identical to"/><cml:option value='syn' label="is a synonym of" /><cml:option value='gen' label="generalizes" /><cml:option value='par' label="paraphrases"/><cml:option value='neg' label="negates"/><cml:option value='int' label="overlaps with"/></cml:select>
<cml:select name='rel9' class='relation hidden' validates="required"><cml:option value='ide' label="is identical to"/><cml:option value='syn' label="is a synonym of" /><cml:option value='gen' label="generalizes" /><cml:option value='par' label="paraphrases"/><cml:option value='neg' label="negates"/><cml:option value='int' label="overlaps with"/></cml:select>
<cml:select name='rel10' class='relation hidden' validates="required"><cml:option value='ide' label="is identical to"/><cml:option value='syn' label="is a synonym of" /><cml:option value='gen' label="generalizes" /><cml:option value='par' label="paraphrases"/><cml:option value='neg' label="negates"/><cml:option value='int' label="overlaps with"/></cml:select>
<cml:select name='rel11' class='relation hidden' validates="required"><cml:option value='ide' label="is identical to"/><cml:option value='syn' label="is a synonym of" /><cml:option value='gen' label="generalizes" /><cml:option value='par' label="paraphrases"/><cml:option value='neg' label="negates"/><cml:option value='int' label="overlaps with"/></cml:select>
<cml:select name='rel12' class='relation hidden' validates="required"><cml:option value='ide' label="is identical to"/><cml:option value='syn' label="is a synonym of" /><cml:option value='gen' label="generalizes" /><cml:option value='par' label="paraphrases"/><cml:option value='neg' label="negates"/><cml:option value='int' label="overlaps with"/></cml:select>
<cml:select name='rel13' class='relation hidden' validates="required"><cml:option value='ide' label="is identical to"/><cml:option value='syn' label="is a synonym of" /><cml:option value='gen' label="generalizes" /><cml:option value='par' label="paraphrases"/><cml:option value='neg' label="negates"/><cml:option value='int' label="overlaps with"/></cml:select>
<cml:select name='rel14' class='relation hidden' validates="required"><cml:option value='ide' label="is identical to"/><cml:option value='syn' label="is a synonym of" /><cml:option value='gen' label="generalizes" /><cml:option value='par' label="paraphrases"/><cml:option value='neg' label="negates"/><cml:option value='int' label="overlaps with"/></cml:select>
<cml:select name='rel15' class='relation hidden' validates="required"><cml:option value='ide' label="is identical to"/><cml:option value='syn' label="is a synonym of" /><cml:option value='gen' label="generalizes" /><cml:option value='par' label="paraphrases"/><cml:option value='neg' label="negates"/><cml:option value='int' label="overlaps with"/></cml:select>
<cml:select name='rel16' class='relation hidden' validates="required"><cml:option value='ide' label="is identical to"/><cml:option value='syn' label="is a synonym of" /><cml:option value='gen' label="generalizes" /><cml:option value='par' label="paraphrases"/><cml:option value='neg' label="negates"/><cml:option value='int' label="overlaps with"/></cml:select>
<cml:select name='rel17' class='relation hidden' validates="required"><cml:option value='ide' label="is identical to"/><cml:option value='syn' label="is a synonym of" /><cml:option value='gen' label="generalizes" /><cml:option value='par' label="paraphrases"/><cml:option value='neg' label="negates"/><cml:option value='int' label="overlaps with"/></cml:select>
<cml:select name='rel18' class='relation hidden' validates="required"><cml:option value='ide' label="is identical to"/><cml:option value='syn' label="is a synonym of" /><cml:option value='gen' label="generalizes" /><cml:option value='par' label="paraphrases"/><cml:option value='neg' label="negates"/><cml:option value='int' label="overlaps with"/></cml:select>
<cml:select name='rel19' class='relation hidden' validates="required"><cml:option value='ide' label="is identical to"/><cml:option value='syn' label="is a synonym of" /><cml:option value='gen' label="generalizes" /><cml:option value='par' label="paraphrases"/><cml:option value='neg' label="negates"/><cml:option value='int' label="overlaps with"/></cml:select>
<cml:select name='rel20' class='relation hidden' validates="required"><cml:option value='ide' label="is identical to"/><cml:option value='syn' label="is a synonym of" /><cml:option value='gen' label="generalizes" /><cml:option value='par' label="paraphrases"/><cml:option value='neg' label="negates"/><cml:option value='int' label="overlaps with"/></cml:select>
<cml:select name='rel21' class='relation hidden' validates="required"><cml:option value='ide' label="is identical to"/><cml:option value='syn' label="is a synonym of" /><cml:option value='gen' label="generalizes" /><cml:option value='par' label="paraphrases"/><cml:option value='neg' label="negates"/><cml:option value='int' label="overlaps with"/></cml:select>
<cml:select name='rel22' class='relation hidden' validates="required"><cml:option value='ide' label="is identical to"/><cml:option value='syn' label="is a synonym of" /><cml:option value='gen' label="generalizes" /><cml:option value='par' label="paraphrases"/><cml:option value='neg' label="negates"/><cml:option value='int' label="overlaps with"/></cml:select>
<cml:select name='rel23' class='relation hidden' validates="required"><cml:option value='ide' label="is identical to"/><cml:option value='syn' label="is a synonym of" /><cml:option value='gen' label="generalizes" /><cml:option value='par' label="paraphrases"/><cml:option value='neg' label="negates"/><cml:option value='int' label="overlaps with"/></cml:select>
<cml:select name='rel24' class='relation hidden' validates="required"><cml:option value='ide' label="is identical to"/><cml:option value='syn' label="is a synonym of" /><cml:option value='gen' label="generalizes" /><cml:option value='par' label="paraphrases"/><cml:option value='neg' label="negates"/><cml:option value='int' label="overlaps with"/></cml:select>
<cml:select name='rel25' class='relation hidden' validates="required"><cml:option value='ide' label="is identical to"/><cml:option value='syn' label="is a synonym of" /><cml:option value='gen' label="generalizes" /><cml:option value='par' label="paraphrases"/><cml:option value='neg' label="negates"/><cml:option value='int' label="overlaps with"/></cml:select>
<cml:select name='rel26' class='relation hidden' validates="required"><cml:option value='ide' label="is identical to"/><cml:option value='syn' label="is a synonym of" /><cml:option value='gen' label="generalizes" /><cml:option value='par' label="paraphrases"/><cml:option value='neg' label="negates"/><cml:option value='int' label="overlaps with"/></cml:select>
<cml:select name='rel27' class='relation hidden' validates="required"><cml:option value='ide' label="is identical to"/><cml:option value='syn' label="is a synonym of" /><cml:option value='gen' label="generalizes" /><cml:option value='par' label="paraphrases"/><cml:option value='neg' label="negates"/><cml:option value='int' label="overlaps with"/></cml:select>
<cml:select name='rel28' class='relation hidden' validates="required"><cml:option value='ide' label="is identical to"/><cml:option value='syn' label="is a synonym of" /><cml:option value='gen' label="generalizes" /><cml:option value='par' label="paraphrases"/><cml:option value='neg' label="negates"/><cml:option value='int' label="overlaps with"/></cml:select>
<cml:select name='rel29' class='relation hidden' validates="required"><cml:option value='ide' label="is identical to"/><cml:option value='syn' label="is a synonym of" /><cml:option value='gen' label="generalizes" /><cml:option value='par' label="paraphrases"/><cml:option value='neg' label="negates"/><cml:option value='int' label="overlaps with"/></cml:select>
    
  </cml:group>
  <br />
  <cml:textarea class='notPossible' name="notpossible" label="Why is it NOT possible to match more terms?" validates="required minLength:10" instructions="Note that you should IGNORE SPELLING MISTAKES in the question and passage."/>

</div>
```

CSS:
```css
.alignment hr { margin-top: 22px; }
.alignment fieldset, #example fieldset { border: 1px solid #737373; padding: 10px; margin: 0px;  -webkit-border-radius: 5px;
     -moz-border-radius: 5px;
     border-radius: 5px; }
.alignment legend, #example legend { border: 0px; margin: 0px; padding: 0 5px 0 5px; width: auto; font-weight: inherit; font-size: inherit; line-height: inherit; letter-spacing: inherit; }
.passage { text-align:center; }

.alignment { -moz-user-select: none; -khtml-user-select: none; -webkit-user-select: none; user-select: none;}
.alignment .passage .word:hover { cursor: pointer; cursor: hand; background-color: rgba(0,0,0,.2); }

.passage .word { position:relative; display: inline-block; line-height: 24px; z-index: 5; margin: 0px; padding: 4px 6px 5px 6px; -webkit-border-radius: 5px; -moz-border-radius: 5px; border-radius: 5px; }
.passage .term { position: relative; z-index: 5; margin: 0px; padding: 6px 0px 7px 0px; }

/* nested annotations are smaller than their parents */
.passage .term .term { padding: 3px 0px 4px 0px; }
.passage .term .term .term { padding: 0px 0px 1px 0px; }

.term .term:first-of-type { margin-left:1px; }
.term .term:last-of-type { margin-right:1px; }

.term .word:first-of-type { margin-left:-1px; }
.term .word:last-of-type { margin-right:-1px; }
.term span:first-of-type .word:first-of-type {margin-left:-3px;}
.term span:last-of-type .word:last-of-type {margin-right:-3px;}
.term span:first-of-type span:first-of-type .word:first-of-type {margin-left:-5px;}
.term span:last-of-type span:last-of-type .word:last-of-type {margin-right:-5px;}


.passage .term .term .term .term { padding: 0px 0px 1px 0px; margin:-1px;}


.term { -webkit-border-radius: 5px; -moz-border-radius: 5px; border-radius: 5px; -webkit-box-shadow: inset 0px 1px 1px #fff, 0 1px 0px 0px #000;
     -moz-box-shadow: inset 0px 1px 1px #fff, 0 1px 0px 0px #000;
     box-shadow: inset 0px 1px 1px #fff, 0 1px 0px 0px #000; }

#example { position: relative; }
#example .exampleRel { text-align:center; font-size:16px; font-weight:bold; letter-spacing: 1px; line-height:14px; }
#example .term { padding-left:4px; padding-right:4px; }

.relation { margin-bottom: 0px; width: inherit; }
.relation .legend { display: none; }
.relation .cml_row { margin: 4px 0 4px 0; }
.relation .term { margin: 0 2px 0 2px; line-height:30px; padding: 4px 4px 5px 4px; }
.hidden { display: none; }

.instructions { color: #e32636; }

.relations .instructions { padding-left: 16px; background-image: url("/assets/glyphicons_halflings_085_circle_info_grey.png"); background-repeat: no-repeat; background-position: 0 2px; font-size: 10pt; height: 14px; margin: 10px 0 0 0; }

.remove:hover { color: #CC0000; }
.relation .remove { cursor: pointer; cursor: hand; }

.rel0term { background-color: #8dd3c7; border: 1px solid #4d9387; }
.rel1term { background-color: #ffffb3; border: 1px solid #bfbf73; }
.rel2term { background-color: #bebada; border: 1px solid #7e7a9a; }
.rel3term { background-color: #fb8072; border: 1px solid #bb4032; }
.rel4term { background-color: #80b1d3; border: 1px solid #407193; }
.rel5term { background-color: #fdb462; border: 1px solid #bd7422; }
.rel6term { background-color: #b3de69; border: 1px solid #73be29; }
.rel7term { background-color: #fccde5; border: 1px solid #bc8da5; }
.rel8term { background-color: #d9d9d9; border: 1px solid #999999; }
.rel9term { background-color: #bc80bd; border: 1px solid #7c407d; }

.rel10term { background-color: #ccebc5; border: 1px solid #ccebc5; }
.rel11term { background-color: #ffed6f; border: 1px solid #ffed6f; }
.rel12term { background-color: #a6cee3; border: 1px solid #a6cee3; }
.rel13term { background-color: #1f78b4; border: 1px solid #1f78b4; }
.rel14term { background-color: #b2df8a; border: 1px solid #b2df8a; }
.rel15term { background-color: #33a02c; border: 1px solid #33a02c; }
.rel16term { background-color: #fb9a99; border: 1px solid #fb9a99; }
.rel17term { background-color: #e31a1c; border: 1px solid #e31a1c; }
.rel18term { background-color: #fdbf6f; border: 1px solid #fdbf6f; }
.rel19term { background-color: #ff7f00; border: 1px solid #ff7f00; }

.rel20term { background-color: #cab2d6; border: 1px solid #cab2d6; }
.rel21term { background-color: #6a3d9a; border: 1px solid #6a3d9a; }
.rel22term { background-color: #ffff99; border: 1px solid #ffff99; }
.rel23term { background-color: #b15928; border: 1px solid #b15928; }
.rel24term { background-color: #fbb4ae; border: 1px solid #fbb4ae; }
.rel25term { background-color: #fbb4ae; border: 1px solid #fbb4ae; }
.rel26term { background-color: #ccebc5; border: 1px solid #ccebc5; }
.rel27term { background-color: #decbe4; border: 1px solid #decbe4; }
.rel28term { background-color: #fed9a6; border: 1px solid #fed9a6; }
.rel29term { background-color: #ffffcc; border: 1px solid #ffffcc; }
```

Javascript:
```js
require(['jquery-noconflict'], function(jQuery) {
  
  //Ensure MooTools is where it must be
  Window.implement('$', function(el, nc){
    return document.id(el, nc, this.document);
  });
  var $ = window.jQuery;
  
  (function($) {
    
    var helpers = {
      createLine: function(first, second, options){
        
        // use center of first and second term
        x1 = $(first).offset().left + $(first).width() / 2;
        y1 = $(first).offset().top + $(first).height() / 2;
        x2 = $(second).offset().left + $(second).width() / 2;
        y2 = $(second).offset().top + $(second).height() / 2;
        
        // if term spans more than one sentence:
        // use the center of the first word in the term
        if($(first).height() > 40) {
          x1 = $(first).first().find('.word').offset().left + $(first).find('.word').first().width() / 2;
          y1 = $(first).first().find('.word').offset().top + $(first).find('.word').first().height() / 2;
        }
        if($(second).height() > 40) {
          x2 = $(second).find('.word').first().offset().left + $(second).find('.word').first().width() / 2;
          y2 = $(second).find('.word').first().offset().top + $(second).find('.word').first().height() / 2;
        }
        
        // Check if browser is Internet Exploder ;)
        var isIE = navigator.userAgent.indexOf("MSIE") > -1;
        if (x2 < x1){
          var temp = x1;
          x1 = x2;
          x2 = temp;
          temp = y1;
          y1 = y2;
          y2 = temp;
        }
        var line = document.createElement("div");
        
        
        // Formula for the distance between two points
        // http://www.mathopenref.com/coorddist.html
        var length = Math.sqrt((x1-x2)*(x1-x2) + (y1-y2)*(y1-y2));
        
        line.style.width = length + "px";
        line.style.position = "absolute";
        line.className = options.class;
        

          var angle = Math.atan((y2-y1)/(x2-x1));
          line.style.top = y1 + 0.5*length*Math.sin(angle) + "px";
          line.style.left = x1 - 0.5*length*(1 - Math.cos(angle)) + "px";
          line.style.MozTransform = line.style.WebkitTransform = line.style.msTransform = line.style.OTransform= "rotate(" + angle + "rad)";
          
        return line;
      }
    }
        
        
        $.fn.line = function( x1, y1, x2, y2, options, callbacks) {
          return $(this).each(function(){
            if($.isFunction(options)){
              callback = options;
              options = null;
            }else{
              callback = callbacks;
            }
            options = $.extend({}, $.fn.line.defaults, options);
            
            $(this).append(helpers.createLine(x1,y1,x2,y2,options)).promise().done(function(){
              if($.isFunction(callback)){
                callback.call();
              }
            });
            
            
          });
        };
    $.fn.line.defaults = {  zindex : 10000,
                            color : '#000000',
                            stroke: "1",
                           };
  })(jQuery);
  

 
  // Preprocess
    
  
  // Array with available relation slots
  // Because all fields are hardcoded, they must be re-used.
  $('.alignment').each(function() {
    $(this)[0].relations = [];
    $(this)[0].relId = 0; // // next unused slot
    for(i=0;i<30;i++) {
      $(this)[0].relations.push(0);
    }
  });
  var color = ['#8dd3c7','#ffffb3','#bebada','#fb8072','#80b1d3','#fdb462','#b3de69','#fccde5','#d9d9d9','#bc80bd'
               ,'#ccebc5','#ffed6f','#a6cee3','#1f78b4','#b2df8a','#33a02c','#fb9a99','#e31a1c','#fdbf6f','#ff7f00'
               ,'#cab2d6','#6a3d9a','#ffff99','#b15928','#fbb4ae','#b3cde3','#ccebc5','#decbe4','#fed9a6','#ffffcc'];
  
  // remove margin between relations list
  $('div.relation').css('margin','0px');
  // Add remove buttons to relations
  $('select.relation').after(function() {
    return '<span id=\'' + $(this).attr('name').split('[')[1].split(']')[0] + '\' class=\'remove\'>[x]</span>';
  });
  
  // remove relation function
  $('.remove').click(function() {
    $(this).siblings('.term').remove();
    alignment =  $(this).parents('.alignment');

    var id = $(this).attr('id');
    $(alignment).find('.' + id + 'a').val("");
    $(alignment).find('.' + id + 'b').val("");
    $(this).siblings('.' + id).addClass('hidden').parent().parent().addClass('hidden');
    $(this).siblings('.' + id).prop('selectedIndex',0); // reset selection
    $(alignment).find('.' + id + 'term').replaceWith(function() {
      return $(this).contents();
    });
    
    // remove any partial selections to maintain color usage
    $(alignment).find('#selection').replaceWith(function() {
      return $(this).contents();
    });
    
    $(alignment)[0].relations[id.substr(3)] = 0;
    $(alignment)[0].relId = jQuery.inArray(0,$(alignment)[0].relations); // get next unused relation slot
    redrawLines();
    
    // if less then 4 matches show notPossible field
    var relCount = 0;
    for(i in $(alignment)[0].relations) {
      if($(alignment)[0].relations[i] == 1) {
        relCount++;
      }
    }
    if(relCount < 3) {
      $(alignment).find('.notPossible').show();
      $(alignment).find('.relTitle').hide();
    }
  });

  // split passages
  $(".alignment .passage").each(function() {
    var words = $(this).text().split(" ");
    var passage = "";
    $.each(words, function(i, v) {
     passage += "<span class='word'>" + v + "</span>";
    });
    $(this).html(passage);
  });

  
  
  
  
  // Highlighting functions
  
  // highlight term
  function highlightTerm(passage, start) {
    var id = $(passage).parents('.alignment')[0].relId;
    if(!$(start).parents('#selection').length && id != -1) { // if no selection is made and maximum matches is not reached
      $(passage).find('#selection').contents().unwrap();
      start.wrapAll("<span class='term rel" + id + "term' id='selection' />");

      $(passage).find('span:not(#selection)').bind('mouseover', function(e) {
        highlightMultiple(start, $(e.target), passage, id);
      });

    } else { // remove when click on selection
      $(passage).find('#selection').replaceWith(function() {
        return $(this).contents();
      });
    }
  }
  
  // highlight range of terms
  function highlightMultiple(start, end, passage, id) {
    // ignore margins between elements

    $(passage).find('#selection').contents().unwrap();
    if(start.is(end)) { // single element
      $(start).wrapAll("<span class='term rel" + id + "term' id='selection'/>");
    } else { // if range of elements
      if($(passage).find('span').index(start) > $(passage).find('span').index(end)) { // swap if end is before start
        var temp = end;
        end = start;
        start = temp;
      }
      
      
      if(!start.parent().not($('#selection')).is(end.parent().not($('#selection')))) {
        // common parent element
        var common = end.parents().not($('#selection')).has(start).first();
        
        if(start.parent('.term').not(common).length) { // if word has a parent term
          start = $(common).children().has(start);
          // $(start).parent('.term');
        }
        
        if(end.parent('.term').not(common).length) {
          end = $(common).children().has(end);
          //end = $(end).parent('.term');
        }
      }
      // highlight range
      $(start).nextUntil(end.next()).andSelf().wrapAll("<span class='term rel" + id + "term' id='selection' />");
    }
  }
  

  // update relation lines
  function redrawLines() {
    $('.alignment').each(function() {
      for(i in $(this)[0].relations) {
        if($(this)[0].relations[i] == 1) {
          $(this).children('div.rel' + i + 'term').remove();
          $(this).line( $(this).find('#passage1 .rel' + i + 'term'), $(this).find('#passage2 .rel' + i + 'term'), {class: 'rel' + i + 'term link'});
        }
      }
    });
  }
  
  // get word range index
  function selectionIndex(passage) {
    var selection = $(passage).find('#selection .word');
    var startId = $(passage).find('.word').index(selection.first());
    if(selection.length == 1) { // single word
      return startId;
    } else { // range of words
      return startId + "-" + (startId + selection.length - 1);
    } 
  }
  
  // finish selection and link terms
  function endSelection(alignment) {
    var relId = $(alignment)[0].relId;
    
    // add terms in relation selection
    $(alignment).find('.rel' + relId + 'a').val(selectionIndex($(alignment).find('#passage1')));
    $(alignment).find('.rel' + relId + 'b').val(selectionIndex($(alignment).find('#passage2')));
    $(alignment).find('.rel' + relId).before('<span class=\'term rel' + relId + 'term\'>' + $(alignment).find('#passage1 #selection .word').not(":last").append(" ").end().text() + '</span>');
    $(alignment).find('.rel' + relId).after('<span class=\'term rel' + relId + 'term\'>' + $(alignment).find('#passage2 #selection .word').not(":last").append(" ").end().text() + '</span>');
    $(alignment).find('.rel' + relId).removeClass('hidden').parent().parent().removeClass('hidden');
    
    // remove selection ids
    $(alignment).find('#selection').removeAttr('id');

    // set relation slot as occupied; find next slot;
    $(alignment)[0].relations[relId] = 1;
    $(alignment)[0].relId = jQuery.inArray(0,$(alignment)[0].relations);  // next unused slot
    redrawLines();

    // if more then three relation exists, hide explanation field
    var relCount = 0;
    for(i in $(alignment)[0].relations) {
      if($(alignment)[0].relations[i] == 1) {
        relCount++;
      }
      if(relCount > 2) {
        $(alignment).find('.relTitle').show();
        $(alignment).find('#noSelection').hide();
        $(alignment).find('.notPossible').hide();
        break;
      }
    }
  }
    
  // highlighting triggers
  $(".passage .word").mousedown(function(e) {
    highlightTerm($(this).parents('.passage'), $(e.target));
  }).mouseup(function() {
    $('span').unbind('mouseover');
    if($(this).parents('.alignment').find('#passage1 #selection').length && $(this).parents('.alignment').find('#passage2 #selection').length) {
      endSelection($(this).parents('.alignment'));
    }
  });
  
});
```