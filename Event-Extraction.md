In this template the goal is to identify events and event role fillers in video content.

## Annotation setting:
The workers are given a video or a video segment. They are asked to annotate events and event role fillers that are depicted, i.e literally mentioned in the video, or associated, i.e. related to some spoken events/role fillers in the video.

## Result vector:
The crowd answers are stored in a vector which captures each selection of the crowd as following: each different annotation with the number of selections `[EvA1, EvA2, … , EvAn]`
						            	
## Possible adaptations of this template
This template could be executed in 3 versions: (1) ask only for event annotations or one event role filler at a time, (2) extra question for identifying which events/role fillers were depicted and which associated, (3) cluster the annotations in events, periods, participants and locations.

## Screenshot
<p align="center">
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/Videos/VideoContent/videoContent1.png' />
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/Videos/VideoContent/videoContent2.png' />
</p>

## Code
```html
<div class="row-fluid">
  <div class="span6">
    <video width="400" height="280" controls="controls">
      <source src="{{video_url}}" type="video/mp4"/>
      <object data="{{video_url}}" width="400" height="280">
        <embed width="400" height="280" src="{{video_url}}"/>
      </object>
    </video>
    <cml:textarea label="Please add the events here" name="addedevents" regex="{seed}" flags="im" class="addedevents" no_escape="true" validates="required" instructions="You are required to press the key --ENTER-- after each event typed in."></cml:textarea>
    <cml:hidden name="times" value="" />
    <cml:hidden name="confirmed" value="" />
  </div> 
  <div class="span6" id="conf">
    <p><b> Please confirm the annotated events: </b></p>
    <table id="results"> 
      <tbody>
      </tbody>
    </table>
<!--  <cml:text label="Number or confirmed events" name="confirmedevents" class="confirmedevents" validates="required" instructions="Please make sure you confirm/delete the typed in annotations before submitting the result."/>
  <cml:hidden name="confirmations" value=""/> -->
    <cml:text label="Selected events" name="events" class="events" validates="required"/>
  </div> 
</div>
```

```css
.cml .cml_field .instructions {
  color: #e32636;
}

.cml .cml_field .addedevents {
  height: 35px
}
```

```js
require(['jquery-noconflict'], function(jQuery) {
  //Ensure MooTools is where it must be
  Window.implement('$', function(el, nc){
    return document.id(el, nc, this.document);
  });
  var $ = window.jQuery;

  eventsInput = document.getElementsByClassName('events validates-required events validates');
  addedEventsTextarea = document.getElementsByClassName('addedevents validates-required addedevents validates');
  hiddenTimes = document.getElementsByClassName("times"); 
  confirmed = document.getElementsByClassName("confirmed"); 
  var index = 0;
  var newLine = false;
  var otherChar = false;
  var consecutiveEnter = 0;
  var radio = [];
  
  $(document).ready(function(){
    eventsInput[0].readOnly = true;
    //  confirmedevents[0].readOnly = true;
  });
    
  addedEventsTextarea[0].onkeydown=function(e) {
    //alert($('.span6').find('video').get(0).currentTime);
    var keyValue = e.which;
    var written = addedEventsTextarea[0].value;
    arrayOfLines = written.split("\n");
    noEvents = arrayOfLines.length;
    if (keyValue == "13") {
      newLine = true;
      otherChar = false;
      consecutiveEnter ++;
      if (consecutiveEnter >= 2) {
        var written = addedEventsTextarea[0].value;
        addedEventsTextarea[0].value = written.substring(written.indexOf("\n") + 1);
      }
      else {
        $('.times').val($('.times').val() + $('.span6').find('video').get(0).currentTime.toFixed(2) + "---");
      }
      if (arrayOfLines[noEvents - 1] != "") {
        eventsInput[0].value += arrayOfLines[arrayOfLines.length - 1] + ";  ";
        confirmed[0].value += arrayOfLines[arrayOfLines.length - 1] + "---confirm ### ";
        var $input = $("<input type='text' readonly/>").attr("class", "typedvalue").attr("id", "typedvalue"+index).attr("value", arrayOfLines[arrayOfLines.length - 1]).attr("title", arrayOfLines[arrayOfLines.length - 1]);
        $('#results').append('<tr><td id="first' + index + '" width="65%">' + '</td><td id="opt' + index + '"></td></tr>');
        $('#first' + index).append($input);
        var val = 0;
        var radioBtn;
        for(i=0; i<2; i++)
        {
          if (val == 0) {
            radioBtn = $('<input type="radio" class="radioopt" name="rbtnCount' + index + '" value="confirm" checked> Confirm </input>');
        radioBtn.appendTo('#opt' + index);
            val++;
            
          }
          else {
            radioBtn = $('<input type="radio" class="radioopt" name="rbtnCount' + index + '" value="delete"> Delete </input>');
            val = 0;
          }
          radioBtn.appendTo('#opt' + index);
        }
        index ++;
        radio = [];
      elem = document.getElementsByTagName('input');
      for (var i = 0; i < elem.length; ++i) {
        if (elem[i].type == 'radio') {
          radio.push(elem[i]);
        }
      }
      }
    }
    else {
      otherChar = true;
      consecutiveEnter = 0;
    }
    
    if (newLine == true && otherChar == true) {  
      newLine = false;
      var written = addedEventsTextarea[0].value;
      addedEventsTextarea[0].value = written.substring(written.indexOf("\n") + 1);
    }
  }
    
$('body').on('click', 'input.radioopt', function() {
  var allString = confirmed[0].value;
  var values = confirmed[0].value.split(' ### ');
  for (i = 0; i < values.length - 1; i ++) {
    var newSplit = values[i].split('---');
    if (radio[i * 2].checked && newSplit[1] == "confirm") {
      confirmed[0].value = allString.replace(values[i], newSplit[0] + "---confirm");
    }
    else if (radio[i * 2].checked && newSplit[1] == "delete") {
       confirmed[0].value = allString.replace(values[i], newSplit[0] + "---confirm");
    }
    else if (radio[i * 2 + 1].checked && newSplit[1] == "confirm") {
      confirmed[0].value = allString.replace(values[i], newSplit[0] + "---delete");
    }
    else if (radio[i * 2 + 1].checked && newSplit[1] == "delete") {
      confirmed[0].value = allString.replace(values[i], newSplit[0] + "---delete");
    }
  }
});
});
```