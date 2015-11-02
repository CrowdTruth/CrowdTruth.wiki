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

## Code
```html
<div class='eventextraction'>
  <fieldset>
    <legend>TEXT:</legend>
    <div class="passage" id="passage">{{sentence}}</div>
  </fieldset>
  <hr />
 
  <div id='selection'>
    <div class='highlights'>{{ textforcrowd }}</div>
  </div>

  <cml:hidden name='ev0a' class='ev0a' />
  <cml:hidden name='ev1a' class='ev1a' />
  <cml:hidden name='ev2a' class='ev2a' />
  <cml:hidden name='ev3a' class='ev3a' />
  <cml:hidden name='ev4a' class='ev4a' />
  <cml:hidden name='ev5a' class='ev5a' />
  <cml:hidden name='ev6a' class='ev6a' />
  <cml:hidden name='ev7a' class='ev7a' />
  <cml:hidden name='ev8a' class='ev8a' />
  <cml:hidden name='ev9a' class='ev9a' />
  <cml:hidden name='ev10a' class='ev10a' />
  <cml:hidden name='ev11a' class='ev11a' />
  <cml:hidden name='ev12a' class='ev12a' />
  <cml:hidden name='ev13a' class='ev13a' />
  <cml:hidden name='ev14a' class='ev14a' />
  <cml:hidden name='ev15a' class='ev15a' />
  <cml:hidden name='ev16a' class='ev16a' />
  <cml:hidden name='ev17a' class='ev17a' />
  <cml:hidden name='ev18a' class='ev18a' />
  <cml:hidden name='ev19a' class='ev19a' />
 
  <cml:group class='events' label='For each HIGHLIGHTED TERM select the SENTIMENT that it is expressed IN THIS TEXT; also select the INTENSITY of THE SENTIMENT as expressed in this text.' instructions="If there is no specific sentiment expressed for this term, select NO SENTIMENT or NEUTRAL">
    <div id='opinion0' class='opinion'><span class='term event0term'></span><cml:select name='event0' class='event' validates='required' default='EXPRESSED SENTIMENT'><cml:option value='positive' label='Positive' /><cml:option value='negative' label='Negative' /><cml:option value='neutral' label='Neutral/No Sentiment' /></cml:select><cml:select name='intensity0' class='intensity' validates='required' default='INTENSITY'><cml:option value='low' label='low intensitiy'/> <cml:option value='medium' label='medium intensitiy'/> <cml:option value='high' label='high intensitiy'/></cml:select><div style='clear:both;'></div></div>
  <div id='opinion1' class='opinion'><span class='term event1term'></span><cml:select name='event1' class='event' validates='required' default='EXPRESSED SENTIMENT'><cml:option value='positive' label='Positive' /><cml:option value='negative' label='Negative' /><cml:option value='neutral' label='Neutral/No Sentiment' /></cml:select><cml:select name='intensity1' class='intensity' validates='required' default='INTENSITY'><cml:option value='low' label='low intensitiy'/> <cml:option value='medium' label='medium intensitiy'/> <cml:option value='high' label='high intensitiy'/></cml:select><div style='clear:both;'></div></div>
  <div id='opinion2' class='opinion'><span class='term event2term'></span><cml:select name='event2' class='event' validates='required' default='EXPRESSED SENTIMENT'><cml:option value='positive' label='Positive' /><cml:option value='negative' label='Negative' /><cml:option value='neutral' label='Neutral/No Sentiment' /></cml:select><cml:select name='intensity2' class='intensity' validates='required' default='INTENSITY'><cml:option value='low' label='low intensitiy'/> <cml:option value='medium' label='medium intensitiy'/> <cml:option value='high' label='high intensitiy'/></cml:select><div style='clear:both;'></div></div>
  <div id='opinion3' class='opinion'><span class='term event3term'></span><cml:select name='event3' class='event' validates='required' default='EXPRESSED SENTIMENT'><cml:option value='positive' label='Positive' /><cml:option value='negative' label='Negative' /><cml:option value='neutral' label='Neutral/No Sentiment' /></cml:select><cml:select name='intensity3' class='intensity' validates='required' default='INTENSITY'><cml:option value='low' label='low intensitiy'/> <cml:option value='medium' label='medium intensitiy'/> <cml:option value='high' label='high intensitiy'/></cml:select><div style='clear:both;'></div></div>
  <div id='opinion4' class='opinion'><span class='term event4term'></span><cml:select name='event4' class='event' validates='required' default='EXPRESSED SENTIMENT'><cml:option value='positive' label='Positive' /><cml:option value='negative' label='Negative' /><cml:option value='neutral' label='Neutral/No Sentiment' /></cml:select><cml:select name='intensity4' class='intensity' validates='required' default='INTENSITY'><cml:option value='low' label='low intensitiy'/> <cml:option value='medium' label='medium intensitiy'/> <cml:option value='high' label='high intensitiy'/></cml:select><div style='clear:both;'></div></div>
  <div id='opinion5' class='opinion'><span class='term event5term'></span><cml:select name='event5' class='event' validates='required' default='EXPRESSED SENTIMENT'><cml:option value='positive' label='Positive' /><cml:option value='negative' label='Negative' /><cml:option value='neutral' label='Neutral/No Sentiment' /></cml:select><cml:select name='intensity5' class='intensity' validates='required' default='INTENSITY'><cml:option value='low' label='low intensitiy'/> <cml:option value='medium' label='medium intensitiy'/> <cml:option value='high' label='high intensitiy'/></cml:select><div style='clear:both;'></div></div>
  <div id='opinion6' class='opinion'><span class='term event6term'></span><cml:select name='event6' class='event' validates='required' default='EXPRESSED SENTIMENT'><cml:option value='positive' label='Positive' /><cml:option value='negative' label='Negative' /><cml:option value='neutral' label='Neutral/No Sentiment' /></cml:select><cml:select name='intensity6' class='intensity' validates='required' default='INTENSITY'><cml:option value='low' label='low intensitiy'/> <cml:option value='medium' label='medium intensitiy'/> <cml:option value='high' label='high intensitiy'/></cml:select><div style='clear:both;'></div></div>
  <div id='opinion7' class='opinion'><span class='term event7term'></span><cml:select name='event7' class='event' validates='required' default='EXPRESSED SENTIMENT'><cml:option value='positive' label='Positive' /><cml:option value='negative' label='Negative' /><cml:option value='neutral' label='Neutral/No Sentiment' /></cml:select><cml:select name='intensity7' class='intensity' validates='required' default='INTENSITY'><cml:option value='low' label='low intensitiy'/> <cml:option value='medium' label='medium intensitiy'/> <cml:option value='high' label='high intensitiy'/></cml:select><div style='clear:both;'></div></div>
  <div id='opinion8' class='opinion'><span class='term event8term'></span><cml:select name='event8' class='event' validates='required' default='EXPRESSED SENTIMENT'><cml:option value='positive' label='Positive' /><cml:option value='negative' label='Negative' /><cml:option value='neutral' label='Neutral/No Sentiment' /></cml:select><cml:select name='intensity8' class='intensity' validates='required' default='INTENSITY'><cml:option value='low' label='low intensitiy'/> <cml:option value='medium' label='medium intensitiy'/> <cml:option value='high' label='high intensitiy'/></cml:select><div style='clear:both;'></div></div>
  <div id='opinion9' class='opinion'><span class='term event9term'></span><cml:select name='event9' class='event' validates='required' default='EXPRESSED SENTIMENT'><cml:option value='positive' label='Positive' /><cml:option value='negative' label='Negative' /><cml:option value='neutral' label='Neutral/No Sentiment' /></cml:select><cml:select name='intensity9' class='intensity' validates='required' default='INTENSITY'><cml:option value='low' label='low intensitiy'/> <cml:option value='medium' label='medium intensitiy'/> <cml:option value='high' label='high intensitiy'/></cml:select><div style='clear:both;'></div></div>
  <div id='opinion10' class='opinion'><span class='term event10term'></span><cml:select name='event10' class='event' validates='required' default='EXPRESSED SENTIMENT'><cml:option value='positive' label='Positive' /><cml:option value='negative' label='Negative' /><cml:option value='neutral' label='Neutral/No Sentiment' /></cml:select><cml:select name='intensity10' class='intensity' validates='required' default='INTENSITY'><cml:option value='low' label='low intensitiy'/> <cml:option value='medium' label='medium intensitiy'/> <cml:option value='high' label='high intensitiy'/></cml:select><div style='clear:both;'></div></div>
    <div id='opinion11' class='opinion'><span class='term event11term'></span><cml:select name='event11' class='event' validates='required' default='EXPRESSED SENTIMENT'><cml:option value='positive' label='Positive' /><cml:option value='negative' label='Negative' /><cml:option value='neutral' label='Neutral/No Sentiment' /></cml:select><cml:select name='intensity11' class='intensity' validates='required' default='INTENSITY'><cml:option value='low' label='low intensitiy'/> <cml:option value='medium' label='medium intensitiy'/> <cml:option value='high' label='high intensitiy'/></cml:select><div style='clear:both;'></div></div>
  <div id='opinion12' class='opinion'><span class='term event12term'></span><cml:select name='event12' class='event' validates='required' default='EXPRESSED SENTIMENT'><cml:option value='positive' label='Positive' /><cml:option value='negative' label='Negative' /><cml:option value='neutral' label='Neutral/No Sentiment' /></cml:select><cml:select name='intensity12' class='intensity' validates='required' default='INTENSITY'><cml:option value='low' label='low intensitiy'/> <cml:option value='medium' label='medium intensitiy'/> <cml:option value='high' label='high intensitiy'/></cml:select><div style='clear:both;'></div></div>
  <div id='opinion13' class='opinion'><span class='term event13term'></span><cml:select name='event13' class='event' validates='required' default='EXPRESSED SENTIMENT'><cml:option value='positive' label='Positive' /><cml:option value='negative' label='Negative' /><cml:option value='neutral' label='Neutral/No Sentiment' /></cml:select><cml:select name='intensity13' class='intensity' validates='required' default='INTENSITY'><cml:option value='low' label='low intensitiy'/> <cml:option value='medium' label='medium intensitiy'/> <cml:option value='high' label='high intensitiy'/></cml:select><div style='clear:both;'></div></div>
  <div id='opinion14' class='opinion'><span class='term event14term'></span><cml:select name='event14' class='event' validates='required' default='EXPRESSED SENTIMENT'><cml:option value='positive' label='Positive' /><cml:option value='negative' label='Negative' /><cml:option value='neutral' label='Neutral/No Sentiment' /></cml:select><cml:select name='intensity14' class='intensity' validates='required' default='INTENSITY'><cml:option value='low' label='low intensitiy'/> <cml:option value='medium' label='medium intensitiy'/> <cml:option value='high' label='high intensitiy'/></cml:select><div style='clear:both;'></div></div>
   <div id='opinion15' class='opinion'><span class='term event15term'></span><cml:select name='event15' class='event' validates='required' default='EXPRESSED SENTIMENT'><cml:option value='positive' label='Positive' /><cml:option value='negative' label='Negative' /><cml:option value='neutral' label='Neutral/No Sentiment' /></cml:select><cml:select name='intensity15' class='intensity' validates='required' default='INTENSITY'><cml:option value='low' label='low intensitiy'/> <cml:option value='medium' label='medium intensitiy'/> <cml:option value='high' label='high intensitiy'/></cml:select><div style='clear:both;'></div></div>
  <div id='opinion16' class='opinion'><span class='term event16term'></span><cml:select name='event16' class='event' validates='required' default='EXPRESSED SENTIMENT'><cml:option value='positive' label='Positive' /><cml:option value='negative' label='Negative' /><cml:option value='neutral' label='Neutral/No Sentiment' /></cml:select><cml:select name='intensity16' class='intensity' validates='required' default='INTENSITY'><cml:option value='low' label='low intensitiy'/> <cml:option value='medium' label='medium intensitiy'/> <cml:option value='high' label='high intensitiy'/></cml:select><div style='clear:both;'></div></div>
  <div id='opinion17' class='opinion'><span class='term event17term'></span><cml:select name='event17' class='event' validates='required' default='EXPRESSED SENTIMENT'><cml:option value='positive' label='Positive' /><cml:option value='negative' label='Negative' /><cml:option value='neutral' label='Neutral/No Sentiment' /></cml:select><cml:select name='intensity17' class='intensity' validates='required' default='INTENSITY'><cml:option value='low' label='low intensitiy'/> <cml:option value='medium' label='medium intensitiy'/> <cml:option value='high' label='high intensitiy'/></cml:select><div style='clear:both;'></div></div>
  <div id='opinion18' class='opinion'><span class='term event18term'></span><cml:select name='event18' class='event' validates='required' default='EXPRESSED SENTIMENT'><cml:option value='positive' label='Positive' /><cml:option value='negative' label='Negative' /><cml:option value='neutral' label='Neutral/No Sentiment' /></cml:select><cml:select name='intensity18' class='intensity' validates='required' default='INTENSITY'><cml:option value='low' label='low intensitiy'/> <cml:option value='medium' label='medium intensitiy'/> <cml:option value='high' label='high intensitiy'/></cml:select><div style='clear:both;'></div></div>
  <div id='opinion19' class='opinion'><span class='term event19term'></span><cml:select name='event19' class='event' validates='required' default='EXPRESSED SENTIMENT'><cml:option value='positive' label='Positive' /><cml:option value='negative' label='Negative' /><cml:option value='neutral' label='Neutral/No Sentiment' /></cml:select><cml:select name='intensity19' class='intensity' validates='required' default='INTENSITY'><cml:option value='low' label='low intensitiy'/> <cml:option value='medium' label='medium intensitiy'/> <cml:option value='high' label='high intensitiy'/></cml:select><div style='clear:both;'></div></div>
  </cml:group>
  
  <cml:group class='events' label='What is the overall SENTIMENT expressed in the TEXT?' name="textSentiment" instructions="If there is no specific sentiment expressed for this text, select NO SENTIMENT or NEUTRAL">
    <div id='opinionText' class='opinionText'>
     
   <fieldset class='overallSentiment' style='width:400px;'>
     {{sentence}}
  </fieldset>  
      <cml:select name='eventText' class='eventText' validates='required' default='EXPRESSED SENTIMENT'><cml:option value='positive' label='Positive' /><cml:option value='negative' label='Negative' /><cml:option value='neutral' label='Neutral/No Sentiment' /></cml:select><cml:select name='intensityText' class='intensityText' validates='required' default='INTENSITY'><cml:option value='low' label='low intensitiy'/> <cml:option value='medium' label='medium intensitiy'/> <cml:option value='high' label='high intensitiy'/></cml:select><div style='clear:both;'></div>
    </div>
    </cml:group>
</div>
```

```css
.eventextraction hr { margin-top: 22px; }
.eventextraction fieldset, #example fieldset { border: 1px solid #737373; padding: 10px; margin: 0px; -webkit-border-radius: 5px;
     -moz-border-radius: 5px;
     border-radius: 5px; }
.eventextraction legend, #example legend { border: 0px; margin: 0px; padding: 0 5px 0 5px; width: auto; font-weight: inherit; font-size: inherit; line-height: inherit; letter-spacing: inherit; }
.passage { text-align:center; line-height:36px; }
.eventextraction { -moz-user-select: none; -khtml-user-select: none; -webkit-user-select: none; user-select: none;}
.instructions { color: #e32636; }

.text fieldset, #example fieldset { border: 1px solid #737373; padding: 10px; margin: 0px; -webkit-border-radius: 5px;
     -moz-border-radius: 5px;
     border-radius: 5px; }

.passage .term { position: relative; z-index: 5; margin: 0px; padding: 6px 0px 7px 0px; }

/* nested annotations are smaller than their parents */
.passage .term .term { padding: 3px 0px 4px 0px; }
.passage .term .term .term { padding: 0px 0px 1px 0px; }

.term { -webkit-border-radius: 5px; -moz-border-radius: 5px; border-radius: 5px; -webkit-box-shadow: inset 0px 1px 1px #fff, 0 1px 0px 0px #000;
     -moz-box-shadow: inset 0px 1px 1px #fff, 0 1px 0px 0px #000;
     box-shadow: inset 0px 1px 1px #fff, 0 1px 0px 0px #000; }
.event { margin-bottom: 0px; width: inherit; }
.eventText { margin-bottom: 0px; width: inherit; }
.event .legend { display: none; }
.eventText .legend {display: none; }
.event .term { margin: 0 2px 0 2px; line-height:30px; padding: 4px; }
.eventText .term { margin: 0 2px 0 2px; line-height:30px; padding: 4px; }

.intensity { margin-bottom: 0px; width: inherit; }
.intensityText { margin-bottom: 0px; width: inherit; }
.intensity .legend { display: none; }
.intensityText .legend { display: none; }
.opinion .term { padding: 4px; }
.opinionText .term { padding: 4px; }
.opinion { margin: 2px 0 2px 0; display:none; }
.opinionText { margin: 2px 0 2px 0; }

.opinion .term, .cml_field.event, .cml_field.intensity, .cml_field.eventText, .opinionText .term, .cml_field.intensityText, .overallSentiment {
  float: left;
  margin: 0 2px 0 2px;
}

.term .event20term {
  width: 50px;
}

.event0term { background-color: #8dd3c7; border: 1px solid #4D9387; }
.event1term { background-color: #ffffb3; border: 1px solid #BFBF73; }
.event2term { background-color: #bebada; border: 1px solid #7E7A9A; }
.event3term { background-color: #fb8072; border: 1px solid #BB4032; }
.event4term { background-color: #80b1d3; border: 1px solid #407193; }
.event5term { background-color: #fdb462; border: 1px solid #BD7422; }
.event6term { background-color: #b3de69; border: 1px solid #739E29; }
.event7term { background-color: #fccde5; border: 1px solid #BC8DA5; }
.event8term { background-color: #d9d9d9; border: 1px solid #999999; }
.event9term { background-color: #bc80bd; border: 1px solid #7C407D; }

.event10term { background-color: #ccebc5; border: 1px solid #8CAB85; }
.event11term { background-color: #ffed6f; border: 1px solid #BFAD2F; }
.event12term { background-color: #a6cee3; border: 1px solid #668EA3; }
.event13term { background-color: #7fc8b4; border: 1px solid #3F8874; }
.event14term { background-color: #b2df8a; border: 1px solid #729F4A; }
.event15term { background-color: #b3a06c; border: 1px solid #73602C; }
.event16term { background-color: #fb9a99; border: 1px solid #BB5A59; }
.event17term { background-color: #e39adc; border: 1px solid #A35A9C; }
.event18term { background-color: #fdbf6f; border: 1px solid #BD7F2F; }
.event19term { background-color: #df7f80; border: 1px solid #9F3F40; }

.event20term { background-color: #cab2d6; border: 1px solid #8A7296; }
.event21term { background-color: #aa8d9a; border: 1px solid #6A4D5A; }
.event22term { background-color: #ffff99; border: 1px solid #BFBF59; }
.event23term { background-color: #b1a9b8; border: 1px solid #716978; }
.event24term { background-color: #fbb4ae; border: 1px solid #BB746E; }
.event25term { background-color: #b3cde3; border: 1px solid #738DA3; }
.event26term { background-color: #ccebc5; border: 1px solid #8CAB85; }
.event27term { background-color: #decbe4; border: 1px solid #9E8BA4; }
.event28term { background-color: #fed9a6; border: 1px solid #BE9966; }
.event29term { background-color: #ffffcc; border: 1px solid #BFBF8C; }
```

```js
require(['jquery-noconflict'], function(jQuery) {
  
  //Ensure MooTools is where it must be
  Window.implement('$', function(el, nc){
    return document.id(el, nc, this.document);
  });
  var $ = window.jQuery;

  var highlightedSpans = $('.highlights').html();
  console.log(highlightedSpans);
  var highlightedSpansList = [];
  $('.highlights').html("");

  var highlightedSpansArray = highlightedSpans.split('__##__');  
  console.log(highlightedSpansArray);
  for(i = 0; i < highlightedSpansArray.length; i++) {
    highlightedSpansArray[i] = highlightedSpansArray[i].replace(/_###_/g,'|');
    console.log(highlightedSpansArray[i]);
    var tmp = highlightedSpansArray[i].split('|');
    var tempVal = "p" + tmp[1] + "-" + tmp[2];
    highlightedSpansList.push([parseInt(tmp[1].replace(/ /g,'')),'<span class="term event' + i + 'term" id="' + tempVal + '" range="' + tmp[1] + '-' + tmp[2] + '">']);
    highlightedSpansList.push([parseInt(tmp[2].replace(/ /g,'')),'</span>']);
    
    $('.ev' + i + 'a').val(tmp[0]);
    $('#opinion' + i + ' .term').text(tmp[0]);
    $('#opinion' + i).slideDown();
  }

  function sort_by_column(a,b) {
    return ((a[0] > b[0]) ? -1 : ((a[0] < b[0]) ? 1 : 0));
  }
  highlightedSpansList.sort(sort_by_column);
  $(".eventextraction #passage").html(function(i, val) {
    var output = val;
    for(i = 0; i < highlightedSpansList.length; i++) {
      output = [output.slice(0, highlightedSpansList[i][0]), highlightedSpansList[i][1], output.slice(highlightedSpansList[i][0])].join('');
    }
    return output;
  });
});
```