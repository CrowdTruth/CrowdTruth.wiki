In this template the goal is to select the primary surface form(s) of the given word phrases highlighted.

## Annotation setting
The crowd is given a text and a set of highlighted phrases. The crowd is asked to click on each highlighted phrase and select all the proposed alternative labels that express adequately the primary entity(s), if any, mentioned within the highlighted phrase. The highlighted phrase always corresponds to the longest alternative label in the cluster of alternative labels proposed for the recognized word phrase. However, if none of the options expresses the primary entity(s), then the worker should choose the option “OTHER”.    

## Result vector
The result of each worker on a text is represented as follows:
* for each highlighted phrase we construct a vector of dimension n + 1 where:
  * n - represents the number of alternative labels in the cluster including the longest span;
  * 1 - represents the option “OTHER”.

The workers are allowed to choose as many alternative labels expressing the primary entity(s) as possible.
Each alternative label that was chosen by a worker gets a value of 1 in the corresponding element of wjchk, and 0 otherwise.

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
    <div class='people'>{{ clusters_b | join: '_###_' }}</div>
  </div>

{% for opt in clusters_b %}
  {% assign altern = {{opt}} | split: '###' %}
  {% assign longestspan = {{altern.first}} | split: '__' %}
  <label class="hidden p{{ longestspan.[1] }}-{{ longestspan.[2] }}_answer">
    <b>Select ALL PHRASES that express adequately the PRIMARY ENTITY within the HIGHLIGHTED PHRASE in the text above: 
      <br />
      <br />
      <span class="term selected" >{{longestspan.first}}</span>
    </b>
  </label>
  <br />
   {% for alt in altern %} 
   {% assign altlabel = {{alt}} | split: '__' %}
  <label class="checkbox hidden p{{ longestspan.[1] }}-{{ longestspan.[2] }}_answer"> 
    <input type="checkbox" name="p{{ longestspan.[1] }}-{{ longestspan.[2] }}" value="{{alt}}" class="{{alt | replace: ' ', ''}}"/> {{altlabel.first}}
  </label>
   {% endfor %}
  <label class="checkbox hidden p{{ longestspan.[1] }}-{{ longestspan.[2] }}_answer" >
    <input type="checkbox" name="p{{ longestspan.[1] }}-{{ longestspan.[2] }}" value="p{{ longestspan.[1] }}-{{ longestspan.[2] }}__Other" class="p{{ longestspan.[1] }}-{{ longestspan.[2] }}" /> Other
  </label>
{% endfor %}
  
  <cml:text name="aggregate_answer" class="aggregation" label="Selected values:" validates="required" />
  <cml:text label="Validated when all the labels are analyzed" name="checkfield" class="checkfield" validates="required"/>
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
.term { position: relative; z-index: 5; margin: 0px; padding: 6px 4px 7px 4px; }

/* nested annotations are smaller than their parents */
.passage .term .term { padding: 4px 4px 5px 4px; }
.passage .term .term .term { padding: 2px 4px 3px 4px; }
.passage .term .term .term .term { padding: 0px 4px 1px 4px; }

.term {      -webkit-box-shadow: inset 0px 1px 1px #fff, 0 1px 0px 0px #000;
     -moz-box-shadow: inset 0px 1px 1px #fff, 0 1px 0px 0px #000;
     box-shadow: inset 0px 1px 1px #fff, 0 1px 0px 0px #000;
     -webkit-border-radius: 5px;
     -moz-border-radius: 5px;
     border-radius: 5px;}
.alignment .term:hover { cursor: pointer; cursor: hand; }

.hidden { display: none; 
position: absolute;
  top: 0;
  bottom: 0;
  left: 0;
  width: 100%;}

.instructions { color: #e32636; }
.people { float: left; width: 300px; margin-left:100px; vertical-align: middle; display: table-cell; text-align:center; }
.person { background-color: #A8A8A8 ; border: 1px solid #0B0B61; }
.selected { background-color: #FA5858; border: 1px solid #0B0B61; }
.cml label { font-weight: bold; }
.checkbox { margin: 5px 0 5px 0;
  padding: 3px 0 5px 30px;
  -webkit-border-radius: 5px;
  -moz-border-radius: 5px;
  border-radius: 5px;
}
```

```js
require(['jquery-noconflict'], function(jQuery) {
  //Ensure MooTools is where it must be
  Window.implement('$', function(el, nc){
    return document.id(el, nc, this.document);
  });
  
  var $ = window.jQuery;
  $('.checkfield').parents('.cml_field').css({'position':'absolute','z-index':'-999'});
  $('.aggregate_answer').parents('.cml_field').css({'position':'absolute','z-index':'-999'});
  var text = $('#people').text();
  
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
  
  function checkedTest() {
    var nameArr = new Array();
    var finalResult = true;
    var allCheckboxes = $('input[type=checkbox]');

    // Put all the unique name attributes in an array.
    allCheckboxes.each(function(){
       var name = $(this).attr("name");
       if($.inArray(name, nameArr) == -1)
         nameArr.push(name);
    });

    // Go through each name attribue and make sure at least one is checked.
    $.each(nameArr, function(index, value){
       if(allCheckboxes.filter("[name=" + value + "]:checked").length == 0)
          finalResult = false;
    });

    return finalResult;
  }
  
  var validator_options = CMLFormValidator.getValidator('required').options;
  validator_options.errorMessage = function(){ 
    return ('Please select the relevant alternatives for each highlighted labels'); 
  }
  CMLFormValidator.addAllThese([ ['required', validator_options] ]);
  // Preprocess
  // load and parse the clusters
  var people = $('.people').html();
  var peopleList = [];
  $('.people').html("");

  people = people.split('_###_');  
  var clusters = people.length;
  
  for(i = 0; i < people.length; i++) {
    longestSpan = people[i].split('###'); 

    longestSpan[0] = longestSpan[0].replace(/__/g,'|');
    var tmp = longestSpan[0].split('|');
    var tempVal = 'p' + tmp[1] + '-' + tmp[2];
    
    var count = occurrences(text, "\n", parseInt(tmp[2]) - 1);
    var countAnd = occurrences(text, "&", parseInt(tmp[2]) - 1);
    if (countAnd != 0) {
      countAnd = countAnd * 4;
    }
    var countAll = count+countAnd;
   
    peopleList.push([parseInt(tmp[1]) + countAll,'<span id="' + tempVal + '" class="term person" range="' + tmp[1] + '-' + tmp[2] + '" visited="false" >']);
    peopleList.push([parseInt(tmp[2]) + countAll,'</span>']);
  }
   
  // sort the inserts reversed, otherwise adding text will screw up the index positions.
  function sort_by_column(a,b) {
    return ((a[0] > b[0]) ? -1 : ((a[0] < b[0]) ? 1 : 0));
  }
  peopleList.sort(sort_by_column);
 
  $(".alignment #people").html(function(i, val) {
    var output = val;
    for(i = 0; i < peopleList.length; i++) {
      output = [output.slice(0, peopleList[i][0]), peopleList[i][1], output.slice(peopleList[i][0])].join("");
    }
    return output;
  }); 
   
  previousSpanId = "";
  clicked = 0;
 $('#people .term').click(function(event){
   idSpan = event.target.id;
   noCheckedEntities = $(".checkfield").val();
   if (previousSpanId != "") {
     if (previousSpanId == idSpan) {
     }
     else {
       var allCheckboxes = $("input[type=checkbox]");
       var total = allCheckboxes.filter("[name=" + previousSpanId + "]:checked").length;
       if (total != 0) {
         $("#" + previousSpanId).css("background-color", "#04B431");
       }
       else {
         $("#" + previousSpanId).css("background-color", "#A8A8A8");
       }
       $("." + previousSpanId + "_answer").addClass("hidden");
       $("#" + idSpan).css("background-color", "#FA5858");
       $("." + idSpan + "_answer").removeClass("hidden");
     }
   }
   else {
    $("#" + idSpan).css("background-color", "#FA5858");
    $("." + idSpan + "_answer").removeClass("hidden");
   }
   previousSpanId = idSpan;
});
  
$('body').click(function(event) {
  if (event.target.type == "checkbox") {
    var selections = $('.aggregation').val();
    var currentSelection = event.target.value;
    if (event.target.checked == true) {
     selections = selections + currentSelection + "_###_";
     $('.aggregation').val(selections);
    }
    else {
      newVal = selections.replace(currentSelection + "_###_", "");
      selections = newVal;
      $('.aggregation').val(selections);
    }
    if(checkedTest() == true) {
      $('.checkfield').val("checked");
    }
    else {
      $('.checkfield').val("");
    }
  }
});
  
  $('.checkbox input').on('change', function() {
    var that = this;
    // highlight option if selected
    $(this).closest('.checkbox').css("background-color", function() {
      return that.checked ? "#99FF99" : "";
    });    
  });
});
```