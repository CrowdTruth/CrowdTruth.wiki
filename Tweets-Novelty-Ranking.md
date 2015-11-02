The goal of this template is to provide a ranked list of tweets based on how much new information they bring in with respect to a given event.

## Input for the crowdsourcing task:
* a summary of the tweets:
  * for the first day of the event - the first tweet that was published
  * for the rest of the days - top scored tweets (based on their novelty score) of the previous day
* a pair of two tweets of the same day and referring to the given event

## Annotation setting
The crowd receives an event, a summary of the event and a pair of tweets. Given the summary of the event, for each pair of tweets the crowd needs to indicate which tweet provides more new information about the topic. If one or both tweets are not relevant for the given event/summary they are requested to choose the option “Irrelevant”. Following you find the six options that are given to the crowd:
* Tweet 1 provides more new information about topic x than Tweet 2
* Tweet 1 provides less new information about topic x than Tweet 2
* Both tweets provide equally new information about topic x
* Tweet 1 is relevant and Tweet 2 is irrelevant for topic x
* Tweet 1 is irrelevant and Tweet 2 is relevant for topic x
* Both tweets are irrelevant for topic x 

Next, the crowd needs to highlight the words in the tweet that point to new or known information.

## Result vector
For each input unit, in our case a combination of two tweets, we have the following annotation vectors.
It is important to notice here that we capture the workers judgments for each tweet independently, and not combined in one large annotation vector. In total, for this task, we have 8 annotation vectors:
* **tweet1/tweet2 - relevance vector**: for the given tweet, we construct a vector having a dimension of 2 - relevant and irrelevant
* **tweet1/tweet2 - novelty vector**: for the given tweet, we construct a vector having a dimension of 4 - more novel, equal novel, less novel and not applicable (if at least one of the tweets is irrelevant and they cannot be compared regarding the novelty)
* **tweet1/tweet2 - novel word vector**: in order to capture the tweet words that refer to new information, we construct a vector having the dimension equal to the number of words in the tweet + the options “none” and “check_failed”
  * none - if the tweet is irrelevant or does not bring more novelty than the other tweet
  * check_failed - if the tweet is more novel or equal novel, but no words were highlighted to show the novelty
* **tweet1/tweet2 - not novel word vector**: in order to capture the tweet words that refer to already known information, event we construct a vector having the dimension equal to the number of words in the tweet + the options “none”
  * none - if the tweet is irrelevant or no words that refer to known information were highlighted 

## Possible adaptations of this template
This template could be executed in 2 versions: (1) with gold questions, (2) without gold question, (3) versions (1)&(2) with event summary based on Wikipedia page of the event.

## Screenshot
<p align="center">
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/TweetsNoveltyRanking/noveltyRankingInstructions.png' />
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/TweetsNoveltyRanking/noveltyRankingSample.png' />
</p>

## Code
```html
<div style="min-width:1100px">
  <div>
    <label>
      <b>STEP 1: Read carefully the description of the topic 
        <i>"Missing Malaysia Flight MH370"</i>
      </b>
    </label>
    <p>{{summary1}} </p>
    {% if summary2 != "No data available" %}
    <p> {{summary2}} </p>
		{% endif %}
    {% if summary3 != "No data available" %}
    <p> {{summary3}} </p>
		{% endif %}
    {% if summary4 != "No data available" %}
    <p> {{summary4}} </p>
		{% endif %}
    {% if summary5 != "No data available" %}
    <p> {{summary5}} </p>
		{% endif %}
    {% if summary6 != "No data available" %}
    <p> {{summary6}} </p>
		{% endif %}
    {% if summary7 != "No data available" %}
    <p> {{summary7}} </p>
		{% endif %}
    <label>
      <b>STEP 2: Compare the two tweets and indicate, which of them provides MORE NEW information on the topic of <i>"Missing Malaysia Flight MH370"</i>. If you think one or both tweets are not discussing the topic of "Missing Malaysia Flight MH370", keep clicking the button for IRRELEVANT (4 clicks or higher).
      </b>
    </label>
    <div class="media well novelanswer">
      <div class="novelanswer">
        <b>Click here</b>
      </div>
    </div>
    <div class="media well novelanswer2">
      <div class="novelanswer2">
        <b>Click here</b>
      </div>
    </div>
  </div>
  <div class="eventextraction tweetbody1">
    <fieldset>
      <legend>TWEET 1:</legend>
      <div class="passage1" id="passage1">
        <p>
          <i>{{text1}}</i>
        </p>
      </div>
    </fieldset>
    <cml:hidden name="ev0a"></cml:hidden>
    <cml:hidden name="ev1a"></cml:hidden>
    <cml:hidden name="ev2a"></cml:hidden>
    <cml:hidden name="ev3a"></cml:hidden>
    <cml:hidden name="ev4a"></cml:hidden>
    <cml:hidden name="ev5a"></cml:hidden>
    <cml:hidden name="ev6a"></cml:hidden>
    <cml:hidden name="ev7a"></cml:hidden>
    <cml:hidden name="ev8a"></cml:hidden>
    <cml:hidden name="tweet1novel"></cml:hidden>
    <cml:hidden name="tweet2novel"></cml:hidden>
    <cml:hidden name="tweetsequal"></cml:hidden>
    <cml:hidden name="tweet1irrelevant" gold="true"></cml:hidden>
    <cml:hidden name="tweet2irrelevant" gold="true"></cml:hidden>
    <cml:hidden name="tweet1isgreyed" value="false"></cml:hidden>
    <cml:hidden name="tweet2isgreyed" value="false"></cml:hidden>
    <cml:hidden name="clickedForVal" value="false"></cml:hidden>
    <cml:hidden name="selectedForVal" value="false"></cml:hidden>
    <div class="divValLocator">
      <cml:text label="forvalidation" validates="required" aggregation="all"></cml:text>
    </div>
    <cml:group class="events">
      <cml:select name="event0" class="event hidden" validates="required" aggregation="agg">
        <cml:option value="event" label="New" selected="selected"></cml:option>
      </cml:select>
      <cml:select name="event1" class="event hidden" validates="required" aggregation="agg">
        <cml:option value="event" label="Event" selected="selected"></cml:option>
      </cml:select>
      <cml:select name="event2" class="event hidden" validates="required" aggregation="agg">
        <cml:option value="event" label="Event" selected="selected"></cml:option>
      </cml:select>
      <cml:select name="event3" class="event hidden" validates="required" aggregation="agg">
        <cml:option value="event" label="Event" selected="selected"></cml:option>
      </cml:select>
      <cml:select name="event4" class="event hidden" validates="required" aggregation="agg">
        <cml:option value="event" label="Event" selected="selected"></cml:option>
      </cml:select>
      <cml:select name="event5" class="event hidden" validates="required" aggregation="agg">
        <cml:option value="event" label="Event" selected="selected"></cml:option>
      </cml:select>
      <cml:select name="event6" class="event hidden" validates="required" aggregation="agg">
        <cml:option value="event" label="Event" selected="selected"></cml:option>
      </cml:select>
      <cml:select name="event7" class="event hidden" validates="required" aggregation="agg">
        <cml:option value="event" label="Event" selected="selected"></cml:option>
      </cml:select>
      <cml:select name="event8" class="event hidden" validates="required" aggregation="agg">
        <cml:option value="event" label="Event" selected="selected"></cml:option>
      </cml:select>
    </cml:group>
  </div>
  <div class="eventextraction2 tweetbody2">
    <fieldset>
      <legend>TWEET 2:</legend>
      <div class="passage2" id="passage2">
        <p>
          <i>{{text2}}</i>
        </p>
      </div>
    </fieldset>
    <cml:hidden name="ev0b"></cml:hidden>
    <cml:hidden name="ev1b"></cml:hidden>
    <cml:hidden name="ev2b"></cml:hidden>
    <cml:hidden name="ev3b"></cml:hidden>
    <cml:hidden name="ev4b"></cml:hidden>
    <cml:hidden name="ev5b"></cml:hidden>
    <cml:hidden name="ev6b"></cml:hidden>
    <cml:hidden name="ev7b"></cml:hidden>
    <cml:hidden name="ev8b"></cml:hidden>
    <cml:group class="events">
      <cml:select name="eventb0" class="eventb hidden" validates="required" aggregation="agg">
        <cml:option value="event" label="Event" selected="selected"></cml:option>
      </cml:select>
      <cml:select name="eventb1" class="eventb hidden" validates="required" aggregation="agg">
        <cml:option value="event" label="Event" selected="selected"></cml:option>
      </cml:select>
      <cml:select name="eventb2" class="eventb hidden" validates="required" aggregation="agg">
        <cml:option value="event" label="Event" selected="selected"></cml:option>
      </cml:select>
      <cml:select name="eventb3" class="eventb hidden" validates="required" aggregation="agg">
        <cml:option value="event" label="Event" selected="selected"></cml:option>
      </cml:select>
      <cml:select name="eventb4" class="eventb hidden" validates="required" aggregation="agg">
        <cml:option value="event" label="Event" selected="selected"></cml:option>
      </cml:select>
      <cml:select name="eventb5" class="eventb hidden" validates="required" aggregation="agg">
        <cml:option value="event" label="Event" selected="selected"></cml:option>
      </cml:select>
      <cml:select name="eventb6" class="eventb hidden" validates="required" aggregation="agg">
        <cml:option value="event" label="Event" selected="selected"></cml:option>
      </cml:select>
      <cml:select name="eventb7" class="eventb hidden" validates="required" aggregation="agg">
        <cml:option value="event" label="Event" selected="selected"></cml:option>
      </cml:select>
      <cml:select name="eventb8" class="eventb hidden" validates="required" aggregation="agg">
        <cml:option value="event" label="Event" selected="selected"></cml:option>
      </cml:select>
    </cml:group>
  </div>
  <label>
    <br />
    <b>STEP 3: Highlight words in the tweet that point to new information.</b>
  </label>
</div>
```

```css
.t1 {
  font-weight: bold;
  color: #6666CD;
}

.t2 {
  font-weight: bold;
  color: #CD6666;
}

.cml_row {
  margin: 5px 0 5px 0; 
  -webkit-border-radius: 5px;
  -moz-border-radius: 5px;
  border-radius: 5px;
  width: 50%;
}

.image-top-left {
   vertical-align: top;
}

.tweetbody1 {
   border: 1px solid #DEDEDE;
}

.tweetbody2 {
   border: 1px solid #DEDEDE;
}

.novelanswer {
  display: inline-block;
  color: black;
  width: 482px;
  font-size: 125%;
  font-weight: bold;
  margin:0px;outline:none;
}

.novelanswer:hover{
  border-color: #666 #aaa #bbb #888;
  border-width:1px 1px 1px 1px;
}

.novelanswer2 {
  display: inline-block;
  color: black;
  width: 482px;
  font-size: 125%;
  font-weight: bold;
  margin:0px;outline:none;
}

.novelanswer2:hover{
  border-color: #666 #aaa #bbb #888;
  border-width:1px 1px 1px 1px;
}

.ans .cml_row:nth-child(4), .ans .cml_row:nth-child(6), .ans .cml_row:nth-child(8) {
  margin-bottom:25px;
}

.cml_row label {
  padding:4px;
}

.examples p {
  padding:5px;
  margin-bottom:0px;
  font-style: italic;
}

.examples {
  margin: 10px 0 22px;
}

.divValLocator {position: absolute; z-index: -1;}

/*eventextraction class */
.eventextraction hr { margin-top: 22px; }
.eventextraction fieldset { padding: 10px; margin: 0px; width: 500px; }
.eventextraction legend, #example legend { border: 0px; margin: 0px; padding: 0 5px 0 5px; width: auto; font-weight: inherit; font-size: inherit; color:black; line-height: inherit; letter-spacing: inherit; }
.passage1 { text-align:center; }

.eventextraction { display: inline-block; vertical-align:top; -moz-user-select: none; -khtml-user-select: none; -webkit-user-select: none; user-select: none;}
.eventextraction .passage1 .word:hover { cursor: pointer; cursor: hand; background-color: #C6C6C6; }

.passage1 .word { position:relative; display: inline-block; line-height: 24px; z-index: 5; margin: 0px; padding: 4px 4px 5px 4px; -webkit-border-radius: 5px; -moz-border-radius: 5px; border-radius: 5px; }
.passage1 .term { position: relative; z-index: 5; margin: 0px; }

.eventextraction2 hr { margin-top: 22px; }
.eventextraction2 fieldset { padding: 10px; margin: 0px; width: 500px; }
.eventextraction2 legend, #example legend { border: 0px; margin: 0px; padding: 0 5px 0 5px; width: auto; font-weight: inherit; font-size: inherit; color:black; line-height: inherit; letter-spacing: inherit; }
.passage2 { text-align:center; }

.eventextraction2 { display: inline-block; vertical-align:top; -moz-user-select: none; -khtml-user-select: none; -webkit-user-select: none; user-select: none;}
.eventextraction2 .passage2 .word:hover { cursor: pointer; cursor: hand; background-color: #C6C6C6; }

.passage2 .word { position:relative; display: inline-block; line-height: 24px; z-index: 5; margin: 0px; padding: 4px 4px 5px 4px; -webkit-border-radius: 5px; -moz-border-radius: 5px; border-radius: 5px; }
.passage2 .term { position: relative; z-index: 5; margin: 0px; }

#example { position: relative; }
#example .exampleRel { text-align:center; font-size:16px; font-weight:bold; letter-spacing: 1px; line-height:14px; }
#example .term { padding-left:4px; padding-right:4px; }


.term { -webkit-border-radius: 5px; -moz-border-radius: 5px; border-radius: 5px; -webkit-box-shadow: inset 0px 1px 1px #fff, 0 1px 0px 0px #000;
     -moz-box-shadow: inset 0px 1px 1px #fff, 0 1px 0px 0px #000;
     box-shadow: inset 0px 1px 1px #fff, 0 1px 0px 0px #000; 
  padding: 4px 0px 4px 0px; background-color: #8dd3c7; border: 1px solid #4d9387;}
.term .word:first-of-type { margin-left:-1px; }
.term .word:last-of-type { margin-right:-1px; }

.event { margin-bottom: 0px; }
.event .legend { display: none; }
.event .term { margin: 0 2px 0 2px; line-height:30px; padding: 4px 4px 5px 4px; }
.hidden { display: none; }

.eventb { margin-bottom: 0px; }
.eventb .legend { display: none; }
.eventb .term { margin: 0 2px 0 2px; line-height:30px; }
.hidden { display: none; }

.instructions { color: #e32636; }

.events .instructions { padding-left: 16px; background-image: url("/assets/glyphicons_halflings_085_circle_info_grey.png"); background-repeat: no-repeat; background-position: 0 2px; font-size: 10pt; height: 14px; margin: 10px 0 0 0; }

.remove:hover { color: #CC0000; }
.remove2:hover { color: #CC0000; }
.event .remove { cursor: pointer; cursor: hand; }
.eventb .remove2 { cursor: pointer; cursor: hand; }
```

```js
require(['jquery-noconflict'], function(jQuery) {
  //Ensure MooTools is where it must be
  Window.implement('$', function(el, nc){
    return document.id(el, nc, this.document);
  });
  
  var tweet1isgreyed = false;
  var tweet2isgreyed = false;
  var clickedForVal = false;
  var selectedForVal = false;
  var globalID = '';
  var globalID2 = '';
  divValLocJS = document.getElementsByClassName("divValLocator");
  divValLocJS = document.getElementsByClassName("divValLocator2");
  
  //rgb(30, 144, 255) = blue
  //rgb(255, 0, 0) = red
  //rgb(0, 128, 0) = green  
  var $ = window.jQuery;
  $('.novelanswer').on('click', function() {
    novelbanner =  $(this).parents('.jsawesome');
    greyed1validator = $(novelbanner).find('.tweet1isgreyed');
    greyed2validator = $(novelbanner).find('.tweet2isgreyed');
    tweet1isgreyed = $(greyed1validator).attr("value");
    tweet2isgreyed = $(greyed2validator).attr("value");
    if ($(this).css("background-color") == "rgb(0, 128, 0)") {
      //Tweet 1 is less novel than tweet 2
      novelbanner =  $(this).parents('.jsawesome');
      novelvalidator = $(novelbanner).find('.clickedforval');
      selectedvalidator = $(novelbanner).find('.selectedforval');
      //greyed1validator = $(novelbanner).find('.tweet1isgreyed');
      //tweet1isgreyed = $(greyed1validator).attr("value");
      
      $(novelbanner).find(".forvalidation").val('');
      $(this).css("background-color", "red");
      $(novelbanner).find('.tweetbody1').css("background-color", "");
      $(novelbanner).find('.tweetbody2').css("background-color", "");
      $(novelbanner).find('.novelanswer2').css("background-color", "green");
      $(novelbanner).find('.novelanswer').html("Tweet 1 has LESS new information than Tweet 2");
      $(novelbanner).find('.novelanswer2').html("Tweet 2 has MORE new information than Tweet 1");
      
      $(novelbanner).find('.tweet1isgreyed').val('false');
      $(novelbanner).find('.tweet2isgreyed').val('false');
      $(novelbanner).find('.clickedforval').val('true');
      
      $(novelbanner).find('.tweet1novel').val('false');
      $(novelbanner).find('.tweet2novel').val('true');
      $(novelbanner).find('.tweetsequal').val('false');
      $(novelbanner).find('.tweet1irrelevant').val('false');
      $(novelbanner).find('.tweet2irrelevant').val('false');   
      
      clickedForVal = $(novelvalidator).attr("value");
      selectedForVal = $(selectedvalidator).attr("value");
      if (clickedForVal === 'true' && selectedForVal === 'true') 
      {$(novelbanner).find(".forvalidation").val('validated');}
    }
    else if ($(this).css("background-color") == "rgb(255, 0, 0)") {
      //Equal novelty
      novelbanner =  $(this).parents('.jsawesome');
      novelvalidator = $(novelbanner).find('.clickedforval');
      selectedvalidator = $(novelbanner).find('.selectedforval');
      
      $(novelbanner).find(".forvalidation").val('');
      $(this).css("background-color", "rgb(30, 144, 255)");
      $(novelbanner).find('.tweetbody1').css("background-color", "");
      $(novelbanner).find('.tweetbody2').css("background-color", "");
      $(novelbanner).find('.novelanswer2').css("background-color", "rgb(30, 144, 255)");
      $(novelbanner).find('.novelanswer').html("Tweets have an EQUAL amount of new information");
      $(novelbanner).find('.novelanswer2').html("Tweets have an EQUAL amount of new information");
      
      $(novelbanner).find('.tweet1isgreyed').val('false');
      $(novelbanner).find('.tweet2isgreyed').val('false');
      $(novelbanner).find('.clickedforval').val('true');
      
      $(novelbanner).find('.tweet1novel').val('false');
      $(novelbanner).find('.tweet2novel').val('false');
      $(novelbanner).find('.tweetsequal').val('true');
      $(novelbanner).find('.tweet1irrelevant').val('false');
      $(novelbanner).find('.tweet2irrelevant').val('false');
      
      clickedForVal = $(novelvalidator).attr("value");
      selectedForVal = $(selectedvalidator).attr("value");
      
      if (clickedForVal === 'true' && selectedForVal === 'true') {$(novelbanner).find(".forvalidation").val('validated');}
    }
    else if ($(this).css("background-color") == "rgb(30, 144, 255)") {
      novelbanner =  $(this).parents('.jsawesome');
      $(novelbanner).find(".forvalidation").val('');
      $(this).css("background-color", "");
      $(novelbanner).find('.tweetbody2').css("background-color", "rgb(128,128,128)");
      $(novelbanner).find('.novelanswer2').css("background-color", "rgb(128,128,128)");
      $(novelbanner).find(".novelanswer").html("Tweet 1 is RELEVANT to the event");
      $(novelbanner).find(".novelanswer2").html("Tweet 2 is IRRELEVANT to the event");
      
      $(novelbanner).find('.tweet1isgreyed').val('false');
      $(novelbanner).find('.tweet2isgreyed').val('true');
      $(novelbanner).find('.clickedforval').val('false');
      
      $(novelbanner).find(".forvalidation").val('validated');
      
      $(novelbanner).find('.tweet1novel').val('false');
      $(novelbanner).find('.tweet2novel').val('false');
      $(novelbanner).find('.tweetsequal').val('false');
      $(novelbanner).find('.tweet1irrelevant').val('false');
      $(novelbanner).find('.tweet2irrelevant').val('true');
    }
    else if (tweet2isgreyed === 'true' && tweet1isgreyed === 'false') {
      novelbanner =  $(this).parents('.jsawesome');
      $(novelbanner).find(".forvalidation").val('');
      $(this).css("background-color", "rgb(128,128,128)");
      $(novelbanner).find('.tweetbody1').css("background-color", "rgb(128,128,128)");
      $(novelbanner).find('.tweetbody2').css("background-color", "");
      $(novelbanner).find('.novelanswer2').css("background-color", "");
      $(novelbanner).find(".novelanswer").html("Tweet 1 is IRRELEVANT to the event");
      $(novelbanner).find(".novelanswer2").html("Tweet 2 is RELEVANT to the event");
      
      $(novelbanner).find('.tweet1isgreyed').val('true');
      $(novelbanner).find('.tweet2isgreyed').val('false');
      $(novelbanner).find('.clickedforval').val('false');
      
      $(novelbanner).find(".forvalidation").val('validated');
      
      $(novelbanner).find('.tweet1novel').val('false');
      $(novelbanner).find('.tweet2novel').val('false');
      $(novelbanner).find('.tweetsequal').val('false');
      $(novelbanner).find('.tweet1irrelevant').val('true');
      $(novelbanner).find('.tweet2irrelevant').val('false');
    }
    else if (tweet1isgreyed === 'true' && tweet2isgreyed === 'false') {
      //Both tweets are IRRELEVANT
      novelbanner =  $(this).parents('.jsawesome');
      novelvalidator = $(novelbanner).find('.clickedforval');
      selectedvalidator = $(novelbanner).find('.selectedforval');
      
      $(novelbanner).find('.tweetbody2').css("background-color", "rgb(128,128,128)");
      $(novelbanner).find('.novelanswer2').css("background-color", "rgb(128,128,128)");
      $(novelbanner).find(".novelanswer").html("Tweet 1 is IRRELEVANT to the event");
      $(novelbanner).find(".novelanswer2").html("Tweet 2 is IRRELEVANT to the event");
      
      $(novelbanner).find('.tweet1isgreyed').val('true');
      $(novelbanner).find('.tweet2isgreyed').val('true');
      $(novelbanner).find('.clickedforval').val('true');
      
      $(novelbanner).find(".forvalidation").val('validated');
      
      $(novelbanner).find('.tweet1novel').val('false');
      $(novelbanner).find('.tweet2novel').val('false');
      $(novelbanner).find('.tweetsequal').val('false');
      $(novelbanner).find('.tweet1irrelevant').val('true');
      $(novelbanner).find('.tweet2irrelevant').val('true');
      
      clickedForVal = $(novelvalidator).attr("value");
      selectedForVal = $(selectedvalidator).attr("value");
      
      if (clickedForVal === 'true' && selectedForVal === 'true') {$(novelbanner).find(".forvalidation").val('validated');}
    }
    else {
      //Change tweet 1 to green and tweet 2 to red
      novelbanner =  $(this).parents('.jsawesome');
      novelvalidator = $(novelbanner).find('.clickedforval');
      selectedvalidator = $(novelbanner).find('.selectedforval');
      
      $(novelbanner).find(".forvalidation").val('');
      $(this).css("background-color", "rgb(0, 128, 0)");
      $(novelbanner).find('.tweetbody1').css("background-color", "");
      $(novelbanner).find('.tweetbody2').css("background-color", "");
      $(novelbanner).find(".novelanswer2").css("background-color", "red");
      $(novelbanner).find(".novelanswer").html("Tweet 1 has MORE new information than Tweet 2");
      $(novelbanner).find(".novelanswer2").html("Tweet 2 is has LESS new information than Tweet 1");
      
      $(novelbanner).find('.tweet1isgreyed').val('false');
      $(novelbanner).find('.tweet2isgreyed').val('false');
      $(novelbanner).find('.clickedforval').val('true');
      
      $(novelbanner).find('.tweet1novel').val('true');
      $(novelbanner).find('.tweet2novel').val('false');
      $(novelbanner).find('.tweetsequal').val('false');
      $(novelbanner).find('.tweet1irrelevant').val('false');
      $(novelbanner).find('.tweet2irrelevant').val('false');
      
      clickedForVal = $(novelvalidator).attr("value");
      selectedForVal = $(selectedvalidator).attr("value");
      
      if (clickedForVal === 'true' && selectedForVal === 'true') {$(novelbanner).find(".forvalidation").val('validated');} 
    }
  });
  
  //rgb(30, 144, 255) = blue
  //rgb(255, 0, 0) = red
  //rgb(0, 128, 0) = green
  //Second Header Button
  $('.novelanswer2').on('click', function() {   
    novelbanner =  $(this).parents('.jsawesome');
    greyed1validator = $(novelbanner).find('.tweet1isgreyed');
    greyed2validator = $(novelbanner).find('.tweet2isgreyed');
    tweet1isgreyed = $(greyed1validator).attr("value");
    tweet2isgreyed = $(greyed2validator).attr("value");
    novelvalidator = $(novelbanner).find('.clickedforval');
    selectedvalidator = $(novelbanner).find('.selectedforval');
    clickedForVal = $(novelvalidator).attr("value");
    selectedForVal = $(selectedvalidator).attr("value");
    if ($(this).css("background-color") == "rgb(0, 128, 0)") {
      //Tweet 1 is more novel than tweet 2
      novelbanner =  $(this).parents('.jsawesome');
      $(novelbanner).find(".forvalidation").val('');
      $(this).css("background-color", "rgb(255, 0, 0)");
      $(novelbanner).find('.novelanswer').css("background-color", "rgb(0, 128, 0)");
      $(novelbanner).find('.tweetbody1').css("background-color", "");
      $(novelbanner).find(".novelanswer").html("Tweet 1 has MORE new information than Tweet 2");
      $(novelbanner).find(".novelanswer2").html("Tweet 2 has LESS new information than Tweet 1");
      
      $(novelbanner).find('.tweet1isgreyed').val('false');
      $(novelbanner).find('.tweet2isgreyed').val('false');
      $(novelbanner).find('.clickedforval').val('true');
      
      $(novelbanner).find('.tweet1novel').val('true');
      $(novelbanner).find('.tweet2novel').val('false');
      $(novelbanner).find('.tweetsequal').val('false');
      $(novelbanner).find('.tweet1irrelevant').val('false');
      $(novelbanner).find('.tweet2irrelevant').val('false');   
      if (clickedForVal === 'true' && selectedForVal === 'true') {$(novelbanner).find(".forvalidation").val('validated');}    
    }
    else if ($(this).css("background-color") == "rgb(255, 0, 0)") {
      //Change tweets to EQUALLY novel, both blue
      novelbanner =  $(this).parents('.jsawesome');
      $(novelbanner).find(".forvalidation").val('');
      $(this).css("background-color", "rgb(30, 144, 255)");
      $(novelbanner).find('.tweetbody1').css("background-color", "");
      $(novelbanner).find('.tweetbody2').css("background-color", "");
      $(novelbanner).find('.novelanswer').css("background-color", "rgb(30, 144, 255)");
      $(novelbanner).find(".novelanswer").html("Tweets have an EQUAL amount of new information");
      $(novelbanner).find(".novelanswer2").html("Tweets have an EQUAL amount of new information");
      
      $(novelbanner).find('.tweet1isgreyed').val('false');
      $(novelbanner).find('.tweet2isgreyed').val('false');
      $(novelbanner).find('.clickedforval').val('true');
      
      $(novelbanner).find('.tweet1novel').val('false');
      $(novelbanner).find('.tweet2novel').val('false');
      $(novelbanner).find('.tweetsequal').val('true');
      $(novelbanner).find('.tweet1irrelevant').val('false');
      $(novelbanner).find('.tweet2irrelevant').val('false'); 
      if (clickedForVal === 'true' && selectedForVal === 'true') {$(novelbanner).find(".forvalidation").val('validated');}
    }
    else if ($(this).css("background-color") == "rgb(30, 144, 255)") {
      //Change tweet 1 to IRRELEVANT and tweet to RELEVANT
      novelbanner =  $(this).parents('.jsawesome');
      $(novelbanner).find(".forvalidation").val('');
      $(this).css("background-color", "");
      $(novelbanner).find('.tweetbody1').css("background-color", "rgb(128,128,128)");
      $(novelbanner).find('.novelanswer').css("background-color", "rgb(128,128,128)");
      $(novelbanner).find(".novelanswer").html("Tweet 1 is IRRELEVANT to the event");
      $(novelbanner).find(".novelanswer2").html("Tweet 2 is RELEVANT to the event");
      
      $(novelbanner).find('.tweet1isgreyed').val('true');
      $(novelbanner).find('.tweet2isgreyed').val('false');
      $(novelbanner).find('.clickedforval').val('false');
      
      $(novelbanner).find(".forvalidation").val('validated');
      
      $(novelbanner).find('.tweet1novel').val('false');
      $(novelbanner).find('.tweet2novel').val('false');
      $(novelbanner).find('.tweetsequal').val('false');
      $(novelbanner).find('.tweet1irrelevant').val('true');
      $(novelbanner).find('.tweet2irrelevant').val('false');   
    }
    else if (tweet1isgreyed === 'true' && tweet2isgreyed === 'false') {
      novelbanner =  $(this).parents('.jsawesome');
      $(novelbanner).find(".forvalidation").val('');
      $(this).css("background-color", "rgb(128,128,128)");
      $(novelbanner).find('.tweetbody1').css("background-color", "");
      $(novelbanner).find('.tweetbody2').css("background-color", "rgb(128,128,128)");
      $(novelbanner).find('.novelanswer').css("background-color", "");
      $(novelbanner).find(".novelanswer").html("Tweet 1 is RELEVANT to the event");
      $(novelbanner).find(".novelanswer2").html("Tweet 2 is IRRELEVANT to the event");
      
      $(novelbanner).find('.tweet1isgreyed').val('false');
      $(novelbanner).find('.tweet2isgreyed').val('true');
      $(novelbanner).find('.clickedforval').val('false');
      
      $(novelbanner).find(".forvalidation").val('validated');
      
      $(novelbanner).find('.tweet1novel').val('false');
      $(novelbanner).find('.tweet2novel').val('false');
      $(novelbanner).find('.tweetsequal').val('false');
      $(novelbanner).find('.tweet1irrelevant').val('false');
      $(novelbanner).find('.tweet2irrelevant').val('true');
    }
    else if (tweet1isgreyed === 'false' && tweet2isgreyed === 'true') {
      //Both tweets are IRRELEVANT
      novelbanner =  $(this).parents('.jsawesome');
      $(novelbanner).find('.tweetbody1').css("background-color", "rgb(128,128,128)");
      $(novelbanner).find('.novelanswer').css("background-color", "rgb(128,128,128)");
      $(novelbanner).find('.novelanswer2').css("background-color", "rgb(128,128,128)");
      $(novelbanner).find(".novelanswer").html("Tweet 1 is IRRELEVANT to the event");
      $(novelbanner).find(".novelanswer2").html("Tweet 2 is IRRELEVANT to the event");
      
      $(novelbanner).find('.tweet1isgreyed').val('true');
      $(novelbanner).find('.tweet2isgreyed').val('true');
      $(novelbanner).find('.clickedforval').val('true');
      
      $(novelbanner).find(".forvalidation").val('validated');
      
      $(novelbanner).find('.tweet1novel').val('false');
      $(novelbanner).find('.tweet2novel').val('false');
      $(novelbanner).find('.tweetsequal').val('false');
      $(novelbanner).find('.tweet1irrelevant').val('true');
      $(novelbanner).find('.tweet2irrelevant').val('true');  
    }
    else {
      //Tweet 1 is less novel than tweet 2.
      novelbanner =  $(this).parents('.jsawesome');
      $(novelbanner).find(".forvalidation").val('');
      $(this).css("background-color", "rgb(0, 128, 0)");
      $(novelbanner).find('.tweetbody1').css("background-color", "");
      $(novelbanner).find('.tweetbody2').css("background-color", "");
      $(novelbanner).find(".novelanswer").css("background-color", "rgb(255, 0, 0)");
      $(novelbanner).find(".novelanswer").html("Tweet 1 has LESS new information than Tweet 2");
      $(novelbanner).find(".novelanswer2").html("Tweet 2 has MORE new information than Tweet 1");
      
      $(novelbanner).find('.tweet1isgreyed').val('false');
      $(novelbanner).find('.tweet2isgreyed').val('false');
      $(novelbanner).find('.clickedforval').val('true');
      
      $(novelbanner).find('.tweet1novel').val('false');
      $(novelbanner).find('.tweet2novel').val('true');
      $(novelbanner).find('.tweetsequal').val('false');
      $(novelbanner).find('.tweet1irrelevant').val('false');
      $(novelbanner).find('.tweet2irrelevant').val('false');  
      if (clickedForVal === 'true' && selectedForVal === 'true') {$(novelbanner).find(".forvalidation").val('validated');}
    }
  });
  
  var totalHighlights = 0;
  // Preprocess
  
  // Array with available relation slots
  // Because all fields are hardcoded, they must be re-used.
  $('.eventextraction').each(function() {
    $(this)[0].events = [];
    $(this)[0].typeId = 0; // // next unused slot
    for(i=0;i<9;i++) {
      $(this)[0].events.push(0);
    }
  });
  
  $('.eventextraction2').each(function() {
    $(this)[0].events2 = [];
    $(this)[0].typeId2 = 0; // // next unused slot
    for(i=0;i<9;i++) {
      $(this)[0].events2.push(0);
    }
  });
  var color = ['#8dd3c7','#ffffb3','#bebada','#fb8072','#80b1d3','#fdb462','#b3de69','#fccde5','#d9d9d9','#bc80bd'           ,'#ccebc5','#ffed6f','#a6cee3','#1f78b4','#b2df8a','#33a02c','#fb9a99','#e31a1c','#fdbf6f','#ff7f00'    ,'#cab2d6','#6a3d9a','#ffff99','#b15928','#fbb4ae','#b3cde3','#ccebc5','#decbe4','#fed9a6','#ffffcc'];
  
  // remove margin between relations list
  $('div.event').css('margin','0px');
  
  // Add remove buttons to relations
  $('select.event').after(function() {
    return '<span id=\'' + $(this).attr('name').split('[')[1].split(']')[0] + '\' class=\'remove\'>[x]</span>';
  });
  
  $('select').attr("disabled", "disabled"); 
  
  // remove margin between relations list
  $('div.eventb').css('margin','0px');
  // Add remove buttons to relations
  $('select.eventb').after(function() {
    return '<span id=\'' + $(this).attr('name').split('[')[1].split(']')[0] + '\' class=\'remove2\'>[x]</span>';
  });
  
  $('select').attr("disabled", "disabled"); 
  // remove relation function
  $('.remove').click(function() {
    $(this).siblings('.term').remove();
    eventextraction =  $(this).parents('.eventextraction');
    
    var id = globalID;
    //var id = $(this).attr('id');
    var thenum = id.replace( /^\D+/g, '');
    $(eventextraction).find('.' + id + 'a').val("");
    $(this).siblings('.' + id).addClass('hidden').parent().parent().addClass('hidden');
    $(this).siblings('.' + id).prop('selectedIndex',0); // reset selection
    $(eventextraction).find('.' + id + 'term').replaceWith(function() { 
      return $(this).contents();
    });
    
    // remove any partial selections to maintain color usage
    $(eventextraction).find('#selection').replaceWith(function() {
      return $(this).contents();
    });
    
    $("select").val("event");
    
    $(eventextraction)[0].events[id.substr(5)] = 0;
    $(eventextraction)[0].typeId = jQuery.inArray(0,$(eventextraction)[0].events); // get next unused relation slot
    
    $(eventextraction).find('.ev' + thenum + 'a').val('NA');
    
    totalHighlights --;
  });
  
  $('.remove2').click(function() {
    $(this).siblings('.term').remove();
    eventextraction =  $(this).parents('.eventextraction2');
    
    var id = globalID2;
    //var id = $(this).attr('id');
    var thenum = id.replace( /^\D+/g, '');
    $(eventextraction).find('.' + id + 'b').val("");
    $(this).siblings('.' + id).addClass('hidden').parent().parent().addClass('hidden');
    $(this).siblings('.' + id).prop('selectedIndex',0); // reset selection
    $(eventextraction).find('.' + id + 'term').replaceWith(function() { 
      return $(this).contents();
    });
    
    // remove any partial selections to maintain color usage
    $(eventextraction).find('#selection').replaceWith(function() {
      return $(this).contents();
    });
    
    $("select").val("eventb");
    
    $(eventextraction)[0].events2[id.substr(6)] = 0;
    $(eventextraction)[0].typeId2 = jQuery.inArray(0,$(eventextraction)[0].events2); // get next unused relation slot
    $(eventextraction).find('.ev' + thenum + 'b').val('NA');
    
    totalHighlights --;
  });
  // split passages
  $(".eventextraction .passage1").each(function() {
    var words = $(this).text().split(" ");
    var passage = "";
    $.each(words, function(i, v) {
      passage += "<span class='word'>" + v + "</span>";
    });
    $(this).html(passage);
  });
  
  $(".eventextraction2 .passage2").each(function() {
    var words = $(this).text().split(" ");
    var passage = "";
    $.each(words, function(i, v) {
      passage += "<span class='word'>" + v + "</span>";
    });
    $(this).html(passage);
  });

  // Highlighting functions  
  // highlight term
  function highlightTerm( passage, start) {
    var id = $(passage).parents('.eventextraction')[0].typeId;
    if(!$(start).parents('#selection').length && id != -1) { // if no selection is made and maximum matches is not reached
      
      $(passage).children('#selection').contents().unwrap();
      start.wrapAll("<span class='term event" + id + "term' id='selection' />");
      
      $(passage).find('span:not(#selection)').bind('mouseover', function(e) {
        //highlightMultiple(start, $(e.target), passage, id);
      });
      
    } else { // remove when click on selection
      $(passage).children('#selection').replaceWith(function() {
        return $(this).contents();
      });
    }
  }
  
  function highlightTerm2( passage, start) {
    var id = $(passage).parents('.eventextraction2')[0].typeId2;
    if(!$(start).parents('#selection').length && id != -1) { // if no selection is made and maximum matches is not reached
      
      $(passage).children('#selection').contents().unwrap();
      start.wrapAll("<span class='term eventb" + id + "term' id='selection' />");
      
      $(passage).find('span:not(#selection)').bind('mouseover', function(e) {
        //highlightMultiple(start, $(e.target), passage, id);
      });
      
    } else { // remove when click on selection
      $(passage).children('#selection').replaceWith(function() {
        return $(this).contents();
      });
    }
  }
  
  // highlight range of terms
  function highlightMultiple(start, end, passage, id) {
    // ignore margins between elements
    $(passage).find('#selection').contents().unwrap();
    if(start.is(end)) { // single element
      $(start).wrapAll("<span class='term event" + id + "term' id='selection'/>");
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
      $(start).nextUntil(end.next()).andSelf().wrapAll("<span class='term event" + id + "term' id='selection' />");
    }
  }
  
  function highlightMultiple2(start, end, passage, id) {
    // ignore margins between elements
    $(passage).find('#selection').contents().unwrap();
    if(start.is(end)) { // single element
      $(start).wrapAll("<span class='term eventb" + id + "term' id='selection'/>");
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
      $(start).nextUntil(end.next()).andSelf().wrapAll("<span class='term eventb" + id + "term' id='selection' />");
    }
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
  
  function selectionIndex2(passage) {
    var selection = $(passage).find('#selection .word');
    var startId = $(passage).find('.word').index(selection.first());
    if(selection.length == 1) { // single word
      return startId;
    } else { // range of words
      return startId + "-" + (startId + selection.length - 1);
    } 
  }
  
  // finish selection and link terms
  function endSelection(eventextraction) {
    var typeId = $(eventextraction)[0].typeId;
    // add terms in relation selection
    $(eventextraction).find('.ev' + typeId + 'a').val(selectionIndex($(eventextraction).find('#passage1')));
    //$(eventextraction).find('.event' + typeId).before('<span class=\'term event' + typeId + 'term\'>' + $(eventextraction).find('#passage1 #selection .word').not(":last").append(" ").end().text() + '</span>');
    //$(eventextraction).find('.event' + typeId).removeClass('hidden').parent().parent().removeClass('hidden');
    
    // remove selection ids
    $(eventextraction).find('#selection').removeAttr('id');
    
    // set relation slot as occupied; find next slot;
    $(eventextraction)[0].events[typeId] = 1;
    $(eventextraction)[0].typeId = jQuery.inArray(0,$(eventextraction)[0].events);  // next unused slot
    
    totalHighlights ++;
  }
  
  function endSelection2(eventextraction) {
    var typeId = $(eventextraction)[0].typeId2;
    // add terms in relation selection
    $(eventextraction).find('.ev' + typeId + 'b').val(selectionIndex2($(eventextraction).find('#passage2')));
    //$(eventextraction).find('.eventb' + typeId).before('<span class=\'term eventb' + typeId + 'term\'>' + $(eventextraction).find('#passage2 #selection .word').not(":last").append(" ").end().text() + '</span>');
    //$(eventextraction).find('.eventb' + typeId).removeClass('hidden').parent().parent().removeClass('hidden');
    
    // remove selection ids
    $(eventextraction).find('#selection').removeAttr('id');
    
    // set relation slot as occupied; find next slot;
    $(eventextraction)[0].events2[typeId] = 1;
    $(eventextraction)[0].typeId2 = jQuery.inArray(0,$(eventextraction)[0].events2);  // next unused slot
    
    totalHighlights ++;
  }
  
  // highlighting triggers
  $(".passage1 span:not(#selection)").mousedown(function(e) {
    var checkEventSelection = $(e.target).parents().parents().attr('class');
    novelbanner =  $(this).parents('.jsawesome');
    greyed1validator = $(novelbanner).find('.tweet1isgreyed');
    novelvalidator = $(novelbanner).find('.clickedforval');
    selectedvalidator = $(novelbanner).find('.selectedforval');
    
    tweet1isgreyed = $(greyed1validator).attr("value");
    selectedForVal = $(selectedvalidator).attr("value");
    clickedForVal = $(novelvalidator).attr("value");
    
    var getSelectedEvent = $(e.target).parents().attr('class');    
    var extractedEventInt = getSelectedEvent.match(/\d+/);
    if (tweet1isgreyed === 'false' && checkEventSelection !== "passage1") {
      highlightTerm( $(this).parents('.passage1'), $(e.target));
      $(novelbanner).find('.selectedforval').val('true');
    }
    else {
      globalID = "event"+extractedEventInt;
      $(novelbanner).find('.remove').click();
    }
  }).mouseup(function() {
    selectedForVal = $(novelvalidator).attr("value");
    if (tweet1isgreyed === 'false') {
      $('span').unbind('mouseover');
      if($(this).parents('.eventextraction').find('#passage1 #selection').length) {
        endSelection($(this).parents('.eventextraction'));
      }
    }
    if (selectedForVal === 'true' && clickedForVal === 'true') {
      $(novelbanner).find(".forvalidation").val('validated');
    };
  });
  
  $(".passage2 span:not(#selection)").mousedown(function(e) {
    var checkEventSelection2 = $(e.target).parents().parents().attr('class');
    novelbanner =  $(this).parents('.jsawesome');
    greyed1validator = $(novelbanner).find('.tweet1isgreyed');
    novelvalidator = $(novelbanner).find('.clickedforval');
    selectedvalidator = $(novelbanner).find('.selectedforval');
    
    tweet2isgreyed = $(greyed1validator).attr("value");
    selectedForVal = $(selectedvalidator).attr("value");
    clickedForVal = $(novelvalidator).attr("value");
    
    var getSelectedEvent2 = $(e.target).parents().attr('class');
    var extractedEventInt2 = getSelectedEvent2.match(/\d+/);
    if (tweet2isgreyed === 'false' && checkEventSelection2 !== "passage2") {
      highlightTerm2( $(this).parents('.passage2'), $(e.target));
      $(novelbanner).find('.selectedforval').val('true');
    }
    else {
      globalID2 = "eventb"+extractedEventInt2;
      $(novelbanner).find('.remove2').click();
    }
  }).mouseup(function() {
    selectedForVal = $(novelvalidator).attr("value");
    if (tweet2isgreyed === 'false') {
      $('span').unbind('mouseover');
      if($(this).parents('.eventextraction2').find('#passage2 #selection').length) {
        endSelection2($(this).parents('.eventextraction2'));
      }
    }
    if (selectedForVal === 'true' && clickedForVal === 'true') {
      $(novelbanner).find(".forvalidation").val('validated');
    };
  });
  $(".eventextraction .verification").blur(function(e){
    if ($(this).val() != totalHighlights) {
      $(this).val("");
    }
  });
```