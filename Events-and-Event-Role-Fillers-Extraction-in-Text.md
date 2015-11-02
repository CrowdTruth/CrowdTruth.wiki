In this template the goal is to identify events and event role fillers in video metadata description.

## Annotation setting
The workers are given the description of a video. They are asked to highlight each event or event role filler that appears in the video description.

## Result vector
The crowd answers are stored in a vector which captures each selection of the crowd as following: each different annotation with the total number of selections `[EvA1, EvA2, … , EvAn]`

## Possible adaptations of this template
This template could be executed in 3 versions: (1) ask only for event annotations or one event role filler at a time, (2) ask to confirm or reject machine annotations (named or common entities extracted by various NLP tools), (3) cluster the annotations in events, periods, participants and locations.

## Screenshot
<p align="center">
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/Events&RoleFillers/events&rolefillers_instr&template.png' />
</p>

## Code
```html
<div class='eventextraction'>
  <fieldset>
    <legend>TEXT SNIPPET:</legend>
    <div class="passage" id="passage">{{ content_metadata_abstract_nl }}</div>
  </fieldset>
  <hr />
<br />
  
  <cml:hidden name='ev0a' /> <cml:hidden name='ev1a' /> <cml:hidden name='ev2a' /> <cml:hidden name='ev3a' /> <cml:hidden name='ev4a' /> <cml:hidden name='ev5a' /> <cml:hidden name='ev6a' /> <cml:hidden name='ev7a' /> <cml:hidden name='ev8a' /> <cml:hidden name='ev9a' /> <cml:hidden name='ev10a' /> <cml:hidden name='ev11a' /> <cml:hidden name='ev12a' /> <cml:hidden name='ev13a' /> <cml:hidden name='ev14a' /> <cml:hidden name='ev15a' /> <cml:hidden name='ev16a' /> <cml:hidden name='ev17a' /> <cml:hidden name='ev18a' /> <cml:hidden name='ev19a' /> <cml:hidden name='ev20a' /> <cml:hidden name='ev21a' /> <cml:hidden name='ev22a' /> <cml:hidden name='ev23a' /> <cml:hidden name='ev24a' /> <cml:hidden name='ev25a' /> <cml:hidden name='ev26a' /> <cml:hidden name='ev27a' /> <cml:hidden name='ev28a' /> <cml:hidden name='ev29a' />
  
  <cml:group class='events' label='Select TYPE for each highlighted phrase in the TEXT above?' name="type" instructions='In the text click on a WORD or drag across a RANGE OF WORDS that you want to select. Click on the current selection to undo your selection. An added TYPE can be removed by clicking the [x]. You can select up to 30 events or event role fillers.'>
  <cml:select name='event0' class='event hidden' validates="required"><cml:option value='event' label="Event" /><cml:option value='location' label="Location" /><cml:option value='time' label="Time" /><cml:option value='participants' label="Participants" /></cml:select>
  <cml:select name='event1' class='event hidden' validates="required"><cml:option value='event' label="Event" /><cml:option value='location' label="Location" /><cml:option value='time' label="Time" /><cml:option value='participants' label="Participants"/></cml:select>  
  <cml:select name='event2' class='event hidden' validates="required"><cml:option value='event' label="Event" /><cml:option value='location' label="Location" /><cml:option value='time' label="Time" /><cml:option value='participants' label="Participants"/></cml:select>  
  <cml:select name='event3' class='event hidden' validates="required"><cml:option value='event' label="Event"/><cml:option value='location' label="Location" /><cml:option value='time' label="Time" /><cml:option value='participants' label="Participants" /></cml:select>  
  <cml:select name='event4' class='event hidden' validates="required"><cml:option value='event' label="Event" /><cml:option value='location' label="Location" /><cml:option value='time' label="Time" /><cml:option value='participants' label="Participants"/></cml:select>  
  <cml:select name='event5' class='event hidden' validates="required"><cml:option value='event' label="Event" /><cml:option value='location' label="Location" /><cml:option value='time' label="Time" /><cml:option value='participants' label="Participants"/></cml:select>  
  <cml:select name='event6' class='event hidden' validates="required"><cml:option value='event' label="Event" /><cml:option value='location' label="Location" /><cml:option value='time' label="Time" /><cml:option value='participants' label="Participants" /></cml:select>  
  <cml:select name='event7' class='event hidden' validates="required"><cml:option value='event' label="Event" /><cml:option value='location' label="Location" /><cml:option value='time' label="Time" /><cml:option value='participants' label="Participants" /></cml:select>  
  <cml:select name='event8' class='event hidden' validates="required"><cml:option value='event' label="Event" /><cml:option value='location' label="Location" /><cml:option value='time' label="Time" /><cml:option value='participants' label="Participants" /></cml:select>  
  <cml:select name='event9' class='event hidden' validates="required"><cml:option value='event' label="Event" /><cml:option value='location' label="Location"/><cml:option value='time' label="Time" /><cml:option value='participants' label="Participants" /></cml:select>  
  <cml:select name='event10' class='event hidden' validates="required"><cml:option value='event' label="Event" /><cml:option value='location' label="Location" /><cml:option value='time' label="Time" /><cml:option value='participants' label="Participants" /></cml:select>  
  <cml:select name='event11' class='event hidden' validates="required"><cml:option value='event' label="Event" /><cml:option value='location' label="Location" /><cml:option value='time' label="Time" /><cml:option value='participants' label="Participants" /></cml:select>  
  <cml:select name='event12' class='event hidden' validates="required"><cml:option value='event' label="Event" /><cml:option value='location' label="Location" /><cml:option value='time' label="Time" /><cml:option value='participants' label="Participants" /></cml:select>  
  <cml:select name='event13' class='event hidden' validates="required"><cml:option value='event' label="Event" /><cml:option value='location' label="Location" /><cml:option value='time' label="Time" /><cml:option value='participants' label="Participants" /></cml:select>  
  <cml:select name='event14' class='event hidden' validates="required"><cml:option value='event' label="Event" /><cml:option value='location' label="Location" /><cml:option value='time' label="Time" /><cml:option value='participants' label="Participants" /></cml:select>  
  <cml:select name='event15' class='event hidden' validates="required"><cml:option value='event' label="Event" /><cml:option value='location' label="Location" /><cml:option value='time' label="Time" /><cml:option value='participants' label="Participants" /></cml:select>  
  <cml:select name='event16' class='event hidden' validates="required"><cml:option value='event' label="Event" /><cml:option value='location' label="Location" /><cml:option value='time' label="Time" /><cml:option value='participants' label="Participants" /></cml:select>  
  <cml:select name='event17' class='event hidden' validates="required"><cml:option value='event' label="Event" /><cml:option value='location' label="Location" /><cml:option value='time' label="Time" /><cml:option value='participants' label="Participants" /></cml:select>  
  <cml:select name='event18' class='event hidden' validates="required"><cml:option value='event' label="Event" /><cml:option value='location' label="Location" /><cml:option value='time' label="Time" /><cml:option value='participants' label="Participants"/></cml:select>  
  <cml:select name='event19' class='event hidden' validates="required"><cml:option value='event' label="Event" /><cml:option value='location' label="Location" /><cml:option value='time' label="Time" /><cml:option value='participants' label="Participants"/></cml:select>  
  <cml:select name='event20' class='event hidden' validates="required"><cml:option value='event' label="Event" /><cml:option value='location' label="Location" /><cml:option value='time' label="Time" /><cml:option value='participants' label="Participants" /></cml:select> 
  <cml:select name='event21' class='event hidden' validates="required"><cml:option value='event' label="Event" /><cml:option value='location' label="Location" /><cml:option value='time' label="Time" /><cml:option value='participants' label="Participants" /></cml:select>  
  <cml:select name='event22' class='event hidden' validates="required"><cml:option value='event' label="Event" /><cml:option value='location' label="Location" /><cml:option value='time' label="Time" /><cml:option value='participants' label="Participants" /></cml:select>  
  <cml:select name='event23' class='event hidden' validates="required"><cml:option value='event' label="Event" /><cml:option value='location' label="Location" /><cml:option value='time' label="Time" /><cml:option value='participants' label="Participants" /></cml:select>  
  <cml:select name='event24' class='event hidden' validates="required"><cml:option value='event' label="Event" /><cml:option value='location' label="Location" /><cml:option value='time' label="Time" /><cml:option value='participants' label="Participants" /></cml:select>  
  <cml:select name='event25' class='event hidden' validates="required"><cml:option value='event' label="Event" /><cml:option value='location' label="Location" /><cml:option value='time' label="Time" /><cml:option value='participants' label="Participants" /></cml:select>  
  <cml:select name='event26' class='event hidden' validates="required"><cml:option value='event' label="Event" /><cml:option value='location' label="Location" /><cml:option value='time' label="Time" /><cml:option value='participants' label="Participants" /></cml:select>  
  <cml:select name='event27' class='event hidden' validates="required"><cml:option value='event' label="Event" /><cml:option value='location' label="Location" /><cml:option value='time' label="Time" /><cml:option value='participants' label="Participants" /></cml:select>  
  <cml:select name='event28' class='event hidden' validates="required"><cml:option value='event' label="Event" /><cml:option value='location' label="Location" /><cml:option value='time' label="Time" /><cml:option value='participants' label="Participants" /></cml:select>  
  <cml:select name='event29' class='event hidden' validates="required"><cml:option value='event' label="Event" /><cml:option value='location' label="Location" /><cml:option value='time' label="Time" /><cml:option value='participants' label="Participants" /></cml:select>
  </cml:group>
<!--  <br />
  <cml:textarea class='sentence' name='sentence' label='Use the first highlighted concept in a sentence.' validates="required minLength:10" instructions="Note that you should IGNORE SPELLING MISTAKES in the text snippet. Do not copy and paste words from the input sentence. Make sure your sentence contains the highlighted word phrase and has at least 4 words. If the conditions are not satisfied, your sentence will be deleted."/> -->
  <br />
    <cml:text class='verification' name='verification' label='Count the total number of phrases highlighted and confirmed.' validates="required integerRange:{min:1,max:30}" instructions="You answer can only contain an integer between 1 and 30. If the condition is not satisfied, your number will be removed."/>
</div>
```

```css
.eventextraction hr { margin-top: 22px; }
.eventextraction fieldset, #example fieldset { border: 1px solid #737373; padding: 10px; margin: 0px; }
.eventextraction legend, #example legend { border: 0px; margin: 0px; padding: 0 5px 0 5px; width: auto; font-weight: inherit; font-size: inherit; line-height: inherit; letter-spacing: inherit; }
.passage { text-align:center; }

.eventextraction { -moz-user-select: none; -khtml-user-select: none; -webkit-user-select: none; user-select: none;}
.eventextraction .passage .word:hover { cursor: pointer; cursor: hand; background-color: #C6C6C6; }

.passage .word { position:relative; display: inline-block; line-height: 24px; z-index: 5; margin: 0px; padding: 4px 4px 5px 4px; -webkit-border-radius: 5px; -moz-border-radius: 5px; border-radius: 5px; }
.passage .term { position: relative; z-index: 5; margin: 0px; padding: 6px 0px 7px 0px; }

/* nested annotations are smaller than their parents */
.passage .term .term { padding: 4px 0px 5px 0px; }
.passage .term .term .term { padding: 2px 0px 3px 0px; }
.passage .term .term .term .term { padding: 0px 0px 1px 0px; }

.passage .term, .event .term, #assignment-instructions span { -webkit-border-radius: 5px; -moz-border-radius: 5px; border-radius: 5px; }

#example { position: relative; }
#example .exampleRel { text-align:center; font-size:16px; font-weight:bold; letter-spacing: 1px; line-height:14px; }
#example .term { padding-left:4px; padding-right:4px; }

.event { margin-bottom: 0px; width: inherit; }
.event .legend { display: none; }
.event .term { margin: 0 2px 0 2px; line-height:30px; padding: 4px 4px 5px 4px; }
.hidden { display: none; }

.instructions { color: #e32636; }

.events .instructions { padding-left: 16px; background-image: url("/assets/glyphicons_halflings_085_circle_info_grey.png"); background-repeat: no-repeat; background-position: 0 2px; font-size: 10pt; height: 14px; margin: 10px 0 0 0; }

.remove:hover { color: #CC0000; }
.event .remove { cursor: pointer; cursor: hand; }

.event0term { background-color: #8dd3c7; box-shadow: inset 0px 0px 0px 1px #4d9387; }
.event1term { background-color: #ffffb3; box-shadow: inset 0px 0px 0px 1px #bfbf73; }
.event2term { background-color: #bebada; box-shadow: inset 0px 0px 0px 1px #7e7a9a; }
.event3term { background-color: #fb8072; box-shadow: inset 0px 0px 0px 1px #bb4032; }
.event4term { background-color: #80b1d3; box-shadow: inset 0px 0px 0px 1px #407193; }
.event5term { background-color: #fdb462; box-shadow: inset 0px 0px 0px 1px #bd7422; }
.event6term { background-color: #b3de69; box-shadow: inset 0px 0px 0px 1px #73be29; }
.event7term { background-color: #fccde5; box-shadow: inset 0px 0px 0px 1px #bc8da5; }
.event8term { background-color: #d9d9d9; box-shadow: inset 0px 0px 0px 1px #999999; }
.event9term { background-color: #bc80bd; box-shadow: inset 0px 0px 0px 1px #7c407d; }

.event10term { background-color: #ccebc5; box-shadow: inset 0px 0px 0px 1px #ccebc5; }
.event11term { background-color: #ffed6f; box-shadow: inset 0px 0px 0px 1px #ffed6f; }
.event12term { background-color: #a6cee3; box-shadow: inset 0px 0px 0px 1px #a6cee3; }
.event13term { background-color: #1f78b4; box-shadow: inset 0px 0px 0px 1px #1f78b4; }
.event14term { background-color: #b2df8a; box-shadow: inset 0px 0px 0px 1px #b2df8a; }
.event15term { background-color: #33a02c; box-shadow: inset 0px 0px 0px 1px #33a02c; }
.event16term { background-color: #fb9a99; box-shadow: inset 0px 0px 0px 1px #fb9a99; }
.event17term { background-color: #e31a1c; box-shadow: inset 0px 0px 0px 1px #e31a1c; }
.event18term { background-color: #fdbf6f; box-shadow: inset 0px 0px 0px 1px #fdbf6f; }
.event19term { background-color: #ff7f00; box-shadow: inset 0px 0px 0px 1px #ff7f00; }

.event20term { background-color: #cab2d6; box-shadow: inset 0px 0px 0px 1px #cab2d6; }
.event21term { background-color: #6a3d9a; box-shadow: inset 0px 0px 0px 1px #6a3d9a; }
.event22term { background-color: #ffff99; box-shadow: inset 0px 0px 0px 1px #ffff99; }
.event23term { background-color: #b15928; box-shadow: inset 0px 0px 0px 1px #b15928; }
.event24term { background-color: #fbb4ae; box-shadow: inset 0px 0px 0px 1px #fbb4ae; }
.event25term { background-color: #fbb4ae; box-shadow: inset 0px 0px 0px 1px #b3cde3; }
.event26term { background-color: #ccebc5; box-shadow: inset 0px 0px 0px 1px #ccebc5; }
.event27term { background-color: #decbe4; box-shadow: inset 0px 0px 0px 1px #decbe4; }
.event28term { background-color: #fed9a6; box-shadow: inset 0px 0px 0px 1px #fed9a6; }
.event29term { background-color: #ffffcc; box-shadow: inset 0px 0px 0px 1px #ffffcc; }
```

```js
require(['jquery-noconflict'], function(jQuery) {
  //Ensure MooTools is where it must be
  Window.implement('$', function(el, nc){
    return document.id(el, nc, this.document);
  });
  var $ = window.jQuery;
  var totalHighlights = 0;
  // Preprocess
  
  // Array with available relation slots
  // Because all fields are hardcoded, they must be re-used.
  $('.eventextraction').each(function() {
    $(this)[0].events = [];
    $(this)[0].typeId = 0; // // next unused slot
    for(i=0;i<30;i++) {
      $(this)[0].events.push(0);
    }
  });
  var color = ['#8dd3c7','#ffffb3','#bebada','#fb8072','#80b1d3','#fdb462','#b3de69','#fccde5','#d9d9d9','#bc80bd'
,'#ccebc5','#ffed6f','#a6cee3','#1f78b4','#b2df8a','#33a02c','#fb9a99','#e31a1c','#fdbf6f','#ff7f00'
,'#cab2d6','#6a3d9a','#ffff99','#b15928','#fbb4ae','#b3cde3','#ccebc5','#decbe4','#fed9a6','#ffffcc'];
  
  // remove margin between relations list
  $('div.event').css('margin','0px');
  // Add remove buttons to relations
  $('select.event').after(function() {
    return '<span id=\'' + $(this).attr('name').split('[')[1].split(']')[0] + '\' class=\'remove\'>[x]</span>';
  });
  
  // remove relation function
  $('.remove').click(function() {
    $(this).siblings('.term').remove();
    eventextraction =  $(this).parents('.eventextraction');

    var id = $(this).attr('id');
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
    
    $(eventextraction)[0].events[id.substr(5)] = 0;
    $(eventextraction)[0].typeId = jQuery.inArray(0,$(eventextraction)[0].events); // get next unused relation slot

    totalHighlights --;
  });
  
  // split passages
  $(".eventextraction .passage").each(function() {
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
    var id = $(passage).parents('.eventextraction')[0].typeId;
    if(!$(start).parents('#selection').length && id != -1) { // if no selection is made and maximum matches is not reached
      
      $(passage).children('#selection').contents().unwrap();
      start.wrapAll("<span class='term event" + id + "term' id='selection' />");

      $(passage).find('span:not(#selection)').bind('mouseover', function(e) {
        highlightMultiple(start, $(e.target), passage, id);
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
  function endSelection(eventextraction) {
    var typeId = $(eventextraction)[0].typeId;
  //  alert(typeId); 
    // add terms in relation selection
    $(eventextraction).find('.ev' + typeId + 'a').val(selectionIndex($(eventextraction).find('#passage')));
    $(eventextraction).find('.event' + typeId).before('<span class=\'term event' + typeId + 'term\'>' + $(eventextraction).find('#passage #selection .word').not(":last").append(" ").end().text() + '</span>');
    $(eventextraction).find('.event' + typeId).removeClass('hidden').parent().parent().removeClass('hidden');
    
    // remove selection ids
    $(eventextraction).find('#selection').removeAttr('id');

    // set relation slot as occupied; find next slot;
    $(eventextraction)[0].events[typeId] = 1;
    $(eventextraction)[0].typeId = jQuery.inArray(0,$(eventextraction)[0].events);  // next unused slot
  
    totalHighlights ++;
  }
    
  // highlighting triggers
  $(".passage span:not(#selection)").mousedown(function(e) {
    highlightTerm($(this).parents('.passage'), $(e.target));
  }).mouseup(function() {
    $('span').unbind('mouseover');
    if($(this).parents('.eventextraction').find('#passage #selection').length) {
      endSelection($(this).parents('.eventextraction'));
    }
  });

  $(".eventextraction .verification").blur(function(e){
   // alert($(this).val() + "--------------");
    if ($(this).val() != totalHighlights) {
      $(this).val("");
    }
    });
});
```