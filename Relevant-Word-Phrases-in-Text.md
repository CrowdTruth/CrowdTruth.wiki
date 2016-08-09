In this template the goal is to select the relevant word phrases in a given text.

## Annotation setting
The crowd is given a text and a set of highlighted word phrases. The crowd is asked to judge whether each highlighted phrase is relevant/not relevant and complete/incomplete. The crowd needs to perform the following steps by clicking on each highlighted phrase:
* click on a phrase once to indicate it is a relevant label for the video description
* click on a phrase twice to indicate it is not a relevant label for the video description
* for each phrase indicate whether the highlighting covers the complete phrase expressing the named entity in the video description

## Result vector
The result of each worker on a input text is represented as follows:
* for each given highlighted word phrase, we construct two vectors (one vector for relevance and one vector for completeness) having dimension 2 because for each word phrase and criteria there are two answer options: relevant / not relevant and complete / incomplete; each component corresponding to the answer given by the worker gets a value of 1, and the other component gets the complementary value of 0.

Next, by summing up the worker vectors for a particular text and word phrase we create the text-word phrase disagreement vector. 

## Screenshot
<p align="center">
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/RelevantTextSnippets/relevantTextSnippets1.png' />
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/RelevantTextSnippets/relevantTextSnippets2.png' />
</p>

## Code
```html
<label class="legend">Inspect ALL the HIGHLIGHTED PHRASES below by clicking on each of them:</label>
<div class='alignment'>
  <fieldset>
    <legend>Text:</legend>
    <div class='passage' id='people'>{{description}}</div>
  </fieldset>
  <hr />
  <br />
  
  <div id='selection'>
    <div class='people'>{{ clusters_a3 | join: '_###_' }}</div>
  </div>

  <label class="legend">List of HIGHLIGHTED PHRASES in the text above: </label>
{% for opt in clusters_a3 %}
{% assign label = {{opt}} | split: '__' %}
  <span name="p{{label.[1]}}-{{label.[2]}}" class='answer' label="" validates="required" >
    <span class='pull-left' style='min-width:300px; font-weight: bold;'>
      <b>{{label.first}}</b>
    </span>
    <span class="hidden p{{label.[1]}}-{{label.[2]}}_R" style="font-weight: bold; ">Relevant</span>
    <span class="hidden p{{label.[1]}}-{{label.[2]}}_NR" style="font-weight: bold; ">Not Relevant</span>
    <span class="p{{label.[1]}}-{{label.[2]}}_C" style="font-weight: bold; ">Complete</span>
    <span class="hidden p{{label.[1]}}-{{label.[2]}}_IC" style="font-weight: bold; ">Incomplete</span>
    <div style='clear:both;'></div>
  </span>
{% endfor %}
    
  <cml:text name="answer" class="aggregation" label="Selections:" validates="required"/>
  <cml:text label="Validated when all the labels are analyzed" name="checkfield" class="checkfield" validates="required"/>
  
  <cml:text name="answer_completeness" class="aggregation_completeness" label="Selections:" validates="required"/>
</div>
```

```css
.alignment hr { margin-top: 22px; }
.alignment fieldset { border: 1px solid #737373; padding: 10px; margin: 0px;      -webkit-border-radius: 5px;
     -moz-border-radius: 5px;
     border-radius: 5px; }
.alignment legend { border: 0px; margin: 0px; padding: 0 5px 0 5px; width: auto; font-weight: inherit; font-size: inherit; line-height: inherit; letter-spacing: inherit; }
.passage { text-align:center; line-height:38px; }

.alignment .passage{ -moz-user-select: none; -khtml-user-select: none; -webkit-user-select: none; user-select: none;}

.passage .word { position:relative; display: inline-block; line-height: 24px; z-index: 5; margin: 0px; padding: 4px 4px 5px 4px; -webkit-border-radius: 5px; -moz-border-radius: 5px; border-radius: 5px; }

/* nested annotations are smaller than their parents */
.passage .term .term { padding: 4px 4px 5px 4px; }
.passage .term .term .term { padding: 2px 4px 3px 4px; }
.passage .term .term .term .term { padding: 0px 4px 1px 4px; }

.alignment .term:hover { cursor: pointer; cursor: hand; }

.hidden { display: none; }

.instructions { color: #e32636; }

.people { float: left; width: 300px; margin-left:100px; vertical-align: middle; display: table-cell; text-align:center; }

.answer .cml_row { float:left; min-width: 200px; }

.cml_field.checkboxes label { font-weight: bold; }
.cml_field.checkbox label { font-weight: bold; }
```

```js
require(['jquery-noconflict'], function(jQuery) {
  
  //Ensure MooTools is where it must be
  Window.implement('$', function(el, nc){
    return document.id(el, nc, this.document);
  });
  var $ = window.jQuery;
    
function occurrences(string, subString, len){
    string+=""; subString+="";
    if(subString.length<=0) return string.length+1;

    var n=0, pos=0;

    while(true){
        pos=string.indexOf(subString,pos);
        if (pos > len) break;
        if(pos>=0){ n++; pos++; } else break;
    }
    return(n);
}
  
  $('.answer').parents('.cml_field').css({'position':'absolute','z-index':'-999'});
  $('.checkfield').parents('.cml_field').css({'position':'absolute','z-index':'-999'});
  $('.answer_completeness').parents('.cml_field').css({'position':'absolute','z-index':'-999'});
  var text = $('#people').text();
  
  // Preprocess
  // load and parse the clusters
  var people = $('.people').html();
  var peopleList = [];
  $('.people').html("");

  console.log(text);
  var people = people.split('_###_');  
  var currentValComp;
  for(i = 0; i < people.length; i++) {
    people[i] = people[i].replace(/__/g,'|');
    var tmp = people[i].split('|');
    var tempVal = "p" + tmp[1] + "-" + tmp[2];
    
    currentValComp = $('.aggregation_completeness').val();
    currentValComp += tempVal + "__C__";
    $('.aggregation_completeness').val(currentValComp);
    var countAnd = 0;
    countAnd = occurrences(text, "&", parseInt(tmp[2]) - 1);
    if (countAnd != 0) {
        countAnd = countAnd * 4;
    }
    var count = occurrences(text, "\n", parseInt(tmp[2]) - 1);
    var countAll = count+countAnd;
    if(tmp[0].indexOf("&") == -1) {
      peopleList.push([parseInt(tmp[1]) + countAll,'<div class="btn-group"><button type="button" class="btn btn-default term person" id="' + tempVal + '" range="' + tmp[1] + '-' + tmp[2] + '">']);
      peopleList.push([parseInt(tmp[2]) + countAll,'</button><button type="button" class="btn btn-default incomplete" data="' + tempVal + '">!</button></div>']);
    }
    else {
      peopleList.push([parseInt(tmp[1]) + countAll - 4,'<div class="btn-group"><button type="button" class="btn btn-default term person" id="' + tempVal + '" range="' + tmp[1] + '-' + tmp[2] + '">']);
      peopleList.push([parseInt(tmp[2]) + countAll,'</button><button type="button" class="btn btn-default incomplete" data="' + tempVal + '">!</button></div>']);
    }
  }
  
  // sort the inserts reversed, otherwise adding text will screw up the index positions.
  function sort_by_column(a,b) {
    return ((a[0] > b[0]) ? -1 : ((a[0] < b[0]) ? 1 : 0));
  }
  peopleList.sort(sort_by_column);
 
  $(".alignment #people").html(function(i, val) {
    var output = val;
    for(i = 0; i < peopleList.length; i++) {
      output = [output.slice(0, peopleList[i][0]), peopleList[i][1], output.slice(peopleList[i][0])].join('');
    }
    return output;
  }); 
 
 $('#people .term').click(function(event){
   idSpan = event.target.id;
   if ($('#' + idSpan).css("background-color") == "rgb(168, 168, 168)"){
     $('#' + idSpan).css("background-color", "#04B431");
     $('.' + idSpan + "_R").removeClass('hidden');
     $('.' + idSpan + "_R").css('color', '#04B431');
     var currentValue = $('.aggregation').val();
     // it means we need to add it and the label is relevant
     currentValue = currentValue + idSpan + "__R__" + "_###_";
     $('.aggregation').val(currentValue);
   }
   else if ($('#' + idSpan).hasClass('btn-success')){ // green color, becomes red
     $('#' + idSpan).removeClass('btn-success');
     $('#' + idSpan).addClass('btn-danger');
     $('.' + idSpan + "_NR").removeClass('hidden');
     $('.' + idSpan + "_R").addClass('hidden');
     $('.' + idSpan + "_NR").css('color', '#FA5858');
     var currentValue = $('.aggregation').val();
     // the value becomes not relevant
     if(currentValue.indexOf(idSpan + "__R__") == -1) {
       currentValue = currentValue + idSpan + "__NR__"  + "_###_";
     }
     else {
       newValue = currentValue.replace(idSpan + "__R__", idSpan + "__NR__");
       currentValue = newValue;
     }   
     $('.aggregation').val(currentValue);
   }
   else {
     $('#' + idSpan).addClass('btn-success');
     $('.' + idSpan + "_R").removeClass('hidden');
     $('.' + idSpan + "_NR").addClass('hidden');
     $('.' + idSpan + "_R").css('color', '#04B431');
     var currentValue = $('.aggregation').val();
      if(currentValue.indexOf(idSpan + "__NR__") == -1) {
      // it means we need to add it
       currentValue = currentValue + idSpan + "__R__" + "_###_";
     }
     else {
      // we need to replace the value 
       newValue = currentValue.replace(idSpan + "__NR__", idSpan + "__R__");
       currentValue = newValue;
     }
     $('.aggregation').val(currentValue);
   }
});

  $('body').click(function(event) {
    var answer = $('.aggregation').val();
    var labelschecked = answer.split('_###_');  
    if ((labelschecked.length - 1) == people.length) {
      $('.checkfield').val("checked");
    }
    else {
      $('.checkfield').val("");
    }
  });
  
  // toggle incomplete button
  $('.incomplete').click(function(event) {
    var idSpan = $(this).attr('data');
    if($(this).hasClass('btn-warning')) {
      $(this).removeClass('btn-warning');
      $('.' + idSpan + "_IC").addClass('hidden');
      $('.' + idSpan + "_C").removeClass('hidden');
      var currentValueC = $('.aggregation_completeness').val();
      // the value becomes not relevant
      if(currentValueC.indexOf(idSpan + "__IC__") == -1) {
        currentValueC = currentValueC + idSpan + "__C__"  + "_###_";
      }
      else {
        newValue = currentValueC.replace(idSpan + "__IC__", idSpan + "__C__");
        currentValueC = newValue;
      }   
      $('.aggregation_completeness').val(currentValueC);
    } else {
      $(this).addClass('btn-warning');
      $('.' + idSpan + "_IC").removeClass('hidden');
      $('.' + idSpan + "_C").addClass('hidden');
      var currentValueC = $('.aggregation_completeness').val();
      // the value becomes not relevant
      if(currentValueC.indexOf(idSpan + "__C__") == -1) {
        currentValueC = currentValueC + idSpan + "__IC__"  + "_###_";
      }
      else {
        newValue = currentValueC.replace(idSpan + "__C__", idSpan + "__IC__");
        currentValueC = newValue;
      }   
      $('.aggregation_completeness').val(currentValueC);
    }
  });
});
```