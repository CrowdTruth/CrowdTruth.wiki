In this template the goal is to find the relevant text snippet for a given text.

## Annotation setting
The crowd is given a short text and a set of maximum 5 text snippets. The crowd needs to read the short text and select all the text snippets that refer to that text. If none of the snippets are relevant, they need to select "none of the above". For each text snippet that was identified as relevant, the crowd needs to highlight the words in it that indicate the relation to the text. The crowd is able to highlight single words or multiple words at once. All highlighted phrases appear in a list below the snippet. To remove highlighted phrases they need to click on the 'REMOVE' button next to each phrase.

## Result vector
The result of each worker on a unit (text + up to 5 snippets) is represented as follows:
* **relevant snippets vector**: for the given unit, we construct a vector having a dimension equal to the number of text snippets + the option “none of the above”; this vector captures which text snippet is relevant to the given text
* **snippet - relevant word vector**: in order to capture the text snippet words that refer to the given text we construct for each snippet a vector having the dimension equal to the number of words in the snippet + the option "none"; 

## Screenshot
<p align="center">
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/RelevantTextSnippets/relevantTextSnippets1.png' />
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/RelevantTextSnippets/relevantTextSnippets2.png' />
</p>

## Code
```html
<div class='eventextractionTitle'>
  <h2><center> Read the TEXT:</center></h2>
  <br>
  <fieldset>
    <div class="passageTitle" id="passageTitle">{{title}}</div>
  </fieldset>
  <p></p>
  <br /><br />
  
  <cml:checkboxes label="STEP 1: Select all the SNIPPETS that refer to the TEXT." class="" name="event" validates="required" instructions="If no SNIPPETS are relevant, select 'NONE OF THE ABOVE'.">
    <cml:checkbox label='{{sentence1}}' value="s1" /><br>
    {% if {{sentence2}} != "" and {{sentence2}} != "No data available" and {{sentence2}} != empty %}
    <cml:checkbox label='{{sentence2}}' value="s2" /><br>
    {% endif %}
    {% if {{sentence3}} != "" and {{sentence3}} != "No data available" and {{sentence3}} != empty %}
    <cml:checkbox label='{{sentence3}}' value="s3" /><br>
    {% endif %}
    {% if {{sentence4}} != "" and {{sentence4}} != "No data available" and {{sentence4}} != empty %}
    <cml:checkbox label='{{sentence4}}' value="s4" /><br>
    {% endif %}
    {% if {{sentence5}} != "" and {{sentence5}} != "No data available" and {{sentence5}} != empty %}
    <cml:checkbox label='{{sentence5}}' value="s5" /><br>
    {% endif %}
    <cml:checkbox label='[NONE OF THE ABOVE]' value="none" />
  </cml:checkboxes>
  
  <cml:group class='highlightWords' label="STEP 2: HIGHLIGHT the words in each SNIPPET that show relation to the TEXT." only-if="event:[s1]||event:[s2]||event:[s3]||event:[s4]||event:[s5]" instructions="To HIGHLIGHT MULTIPLE WORDS drag your cursor across the words you want to select. To HIGHLIGHT a SINGLE WORD click on it. All highlighted phrases appear in a list below the SNIPPET. To REMOVE highlighted phrases click on the REMOVE button next to each phrase. You can select up to 10 word phrases for each SNIPPET. DO NOT copy the whole sentence.">
  
  <div class='eventextraction1'>
    <cml:group class="needsHighlight" only-if="event:[s1]">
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
            
        <fieldset>
          <div class="passage" id="passage1">{{sentence1}}</div>
        </fieldset>
        
        <div id='opinion0a' class='opinion'><span class='term event0aterm'></span><span id='remove0a' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion1a' class='opinion'><span class='term event1aterm'></span><span id='remove1a' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion2a' class='opinion'><span class='term event2aterm'></span><span id='remove2a' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion3a' class='opinion'><span class='term event3aterm'></span><span id='remove3a' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion4a' class='opinion'><span class='term event4aterm'></span><span id='remove4a' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion5a' class='opinion'><span class='term event5aterm'></span><span id='remove5a' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion6a' class='opinion'><span class='term event6aterm'></span><span id='remove6a' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion7a' class='opinion'><span class='term event7aterm'></span><span id='remove7a' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion8a' class='opinion'><span class='term event8aterm'></span><span id='remove8a' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion9a' class='opinion'><span class='term event9aterm'></span><span id='remove9a' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove </span><div style='clear:both;'></div></div>
      </cml:group>
   
  </div>

  <div class='eventextraction2'>
    <cml:group class="needsHighlight" only-if="event:[s2]">
      <cml:hidden name='ev0b' class='ev0b' /><br>
      <cml:hidden name='ev1b' class='ev1b' />
      <cml:hidden name='ev2b' class='ev2b' />
      <cml:hidden name='ev3b' class='ev3b' />
      <cml:hidden name='ev4b' class='ev4b' />
      <cml:hidden name='ev5b' class='ev5b' />
      <cml:hidden name='ev6b' class='ev6b' />
      <cml:hidden name='ev7b' class='ev7b' />
      <cml:hidden name='ev8b' class='ev8b' />
      <cml:hidden name='ev9b' class='ev9b' />
      
            
        <fieldset>
          <div class="passage" id="passage2">{{sentence2}}</div>
        </fieldset>
        
        <div id='opinion0b' class='opinion'><span class='term event0bterm'></span><span id='remove0b' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion1b' class='opinion'><span class='term event1bterm'></span><span id='remove1b' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion2b' class='opinion'><span class='term event2bterm'></span><span id='remove2b' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion3b' class='opinion'><span class='term event3bterm'></span><span id='remove3b' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion4b' class='opinion'><span class='term event4bterm'></span><span id='remove4b' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion5b' class='opinion'><span class='term event5bterm'></span><span id='remove5b' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion6b' class='opinion'><span class='term event6bterm'></span><span id='remove6b' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion7b' class='opinion'><span class='term event7bterm'></span><span id='remove7b' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion8b' class='opinion'><span class='term event8bterm'></span><span id='remove8b' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion9b' class='opinion'><span class='term event9bterm'></span><span id='remove9b' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove </span><div style='clear:both;'></div></div>
      </cml:group>

  </div>

  <div class='eventextraction3'>
    <cml:group class="needsHighlight" only-if="event:[s3]">
      <cml:hidden name='ev0c' class='ev0c' />
      <cml:hidden name='ev1c' class='ev1c' />
      <cml:hidden name='ev2c' class='ev2c' />
      <cml:hidden name='ev3c' class='ev3c' />
      <cml:hidden name='ev4c' class='ev4c' />
      <cml:hidden name='ev5c' class='ev5c' />
      <cml:hidden name='ev6c' class='ev6c' />
      <cml:hidden name='ev7c' class='ev7c' />
      <cml:hidden name='ev8c' class='ev8c' />
      <cml:hidden name='ev9c' class='ev9c' />
      

        
        <fieldset>
          <div class="passage" id="passage3">{{sentence3}}</div>
        </fieldset>
        
        <div id='opinion0c' class='opinion'><span class='term event0cterm'></span><span id='remove0c' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion1c' class='opinion'><span class='term event1cterm'></span><span id='remove1c' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion2c' class='opinion'><span class='term event2cterm'></span><span id='remove2c' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion3c' class='opinion'><span class='term event3cterm'></span><span id='remove3c' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion4c' class='opinion'><span class='term event4cterm'></span><span id='remove4c' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion5c' class='opinion'><span class='term event5cterm'></span><span id='remove5c' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion6c' class='opinion'><span class='term event6cterm'></span><span id='remove6c' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion7c' class='opinion'><span class='term event7cterm'></span><span id='remove7c' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion8c' class='opinion'><span class='term event8cterm'></span><span id='remove8c' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion9c' class='opinion'><span class='term event9cterm'></span><span id='remove9c' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove </span><div style='clear:both;'></div></div>
      </cml:group>

  </div>

  <div class='eventextraction4'>
    <cml:group class="needsHighlight" only-if="event:[s4]">
      <cml:hidden name='ev0d' class='ev0d' />
      <cml:hidden name='ev1d' class='ev1d' />
      <cml:hidden name='ev2d' class='ev2d' />
      <cml:hidden name='ev3d' class='ev3d' />
      <cml:hidden name='ev4d' class='ev4d' />
      <cml:hidden name='ev5d' class='ev5d' />
      <cml:hidden name='ev6d' class='ev6d' />
      <cml:hidden name='ev7d' class='ev7d' />
      <cml:hidden name='ev8d' class='ev8d' />
      <cml:hidden name='ev9d' class='ev9d' />
      
     
        
        <fieldset>
          <div class="passage" id="passage4">{{sentence4}}</div>
        </fieldset>
        
        <div id='opinion0d' class='opinion'><span class='term event0dterm'></span><span id='remove0d' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion1d' class='opinion'><span class='term event1dterm'></span><span id='remove1d' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion2d' class='opinion'><span class='term event2dterm'></span><span id='remove2d' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion3d' class='opinion'><span class='term event3dterm'></span><span id='remove3d' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion4d' class='opinion'><span class='term event4dterm'></span><span id='remove4d' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion5d' class='opinion'><span class='term event5dterm'></span><span id='remove5d' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion6d' class='opinion'><span class='term event6dterm'></span><span id='remove6d' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion7d' class='opinion'><span class='term event7dterm'></span><span id='remove7d' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion8d' class='opinion'><span class='term event8dterm'></span><span id='remove8d' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion9d' class='opinion'><span class='term event9dterm'></span><span id='remove9d' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove </span><div style='clear:both;'></div></div>
      </cml:group>

  </div>
  
  <div class='eventextraction5'>
    <cml:group class="needsHighlight" only-if="event:[s5]">
      <cml:hidden name='ev0e' class='ev0e' />
      <cml:hidden name='ev1e' class='ev1e' />
      <cml:hidden name='ev2e' class='ev2e' />
      <cml:hidden name='ev3e' class='ev3e' />
      <cml:hidden name='ev4e' class='ev4e' />
      <cml:hidden name='ev5e' class='ev5e' />
      <cml:hidden name='ev6e' class='ev6e' />
      <cml:hidden name='ev7e' class='ev7e' />
      <cml:hidden name='ev8e' class='ev8e' />
      <cml:hidden name='ev9e' class='ev9e' />
    
        <fieldset>
          <div class="passage" id="passage5">{{sentence5}}</div>
        </fieldset>
        
        <div id='opinion0e' class='opinion'><span class='term event0eterm'></span><span id='remove0e' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion1e' class='opinion'><span class='term event1eterm'></span><span id='remove1e' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion2e' class='opinion'><span class='term event2eterm'></span><span id='remove2e' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion3e' class='opinion'><span class='term event3eterm'></span><span id='remove3e' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion4e' class='opinion'><span class='term event4eterm'></span><span id='remove4e' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion5e' class='opinion'><span class='term event5eterm'></span><span id='remove5e' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion6e' class='opinion'><span class='term event6eterm'></span><span id='remove6e' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion7e' class='opinion'><span class='term event7eterm'></span><span id='remove7e' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion8e' class='opinion'><span class='term event8eterm'></span><span id='remove8e' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove</span><div style='clear:both;'></div></div>
        <div id='opinion9e' class='opinion'><span class='term event9eterm'></span><span id='remove9e' class='btn btn-danger btn-small remove'><i class='icon-trash icon-white'></i> Remove </span><div style='clear:both;'></div></div>
      </cml:group>

  </div>
  </cml:group>
  <cml:text label="Validated when all the labels are analyzed" name="checkfield" class="checkfield" validates="required"/>
  
</div>
```

```css
.highlightterm { background-color: #b3de69; border: 1px solid #73be29; }

.passageTitle {
  color: blue;
  font-size: large;
  font-weight: bold;
  text-align:center;
}

.passage {
  font-size: large;
  font-weight: bold;
}

.cml .cml_field .instructions {
  color: #e32636;
}

.eventextractionTitle hr { margin-top: 22px; }
.eventextractionTitle fieldset, #example fieldset { border: 1px solid #737373; padding: 10px; margin: 0px; -webkit-border-radius: 5px;
     -moz-border-radius: 5px;
     border-radius: 5px; }

.eventextraction1 hr { margin-top: 22px; }
.eventextraction1 fieldset, #example fieldset { border: 1px solid #737373; padding: 10px; margin: 0px; -webkit-border-radius: 5px;
     -moz-border-radius: 5px;
     border-radius: 5px; }
.eventextraction1 legend, #example legend { border: 0px; margin: 0px; padding: 0 5px 0 5px; width: auto; font-weight: inherit; font-size: inherit; line-height: inherit; letter-spacing: inherit; }
.passage { text-align:center; }
.eventextraction1 { -moz-user-select: none; -khtml-user-select: none; -webkit-user-select: none; user-select: none;}
.eventextraction1 .passage .word:hover { cursor: pointer; cursor: hand; background-color: rgba(0,0,0,.2); }

.eventextraction2 hr { margin-top: 22px; }
.eventextraction2 fieldset, #example fieldset { border: 1px solid #737373; padding: 10px; margin: 0px; -webkit-border-radius: 5px;
     -moz-border-radius: 5px;
     border-radius: 5px; }
.eventextraction2 legend, #example legend { border: 0px; margin: 0px; padding: 0 5px 0 5px; width: auto; font-weight: inherit; font-size: inherit; line-height: inherit; letter-spacing: inherit; }
.passage { text-align:center; }
.eventextraction2 { -moz-user-select: none; -khtml-user-select: none; -webkit-user-select: none; user-select: none;}
.eventextraction2 .passage .word:hover { cursor: pointer; cursor: hand; background-color: rgba(0,0,0,.2); }

.eventextraction3 hr { margin-top: 22px; }
.eventextraction3 fieldset, #example fieldset { border: 1px solid #737373; padding: 10px; margin: 0px; -webkit-border-radius: 5px;
     -moz-border-radius: 5px;
     border-radius: 5px; }
.eventextraction3 legend, #example legend { border: 0px; margin: 0px; padding: 0 5px 0 5px; width: auto; font-weight: inherit; font-size: inherit; line-height: inherit; letter-spacing: inherit; }
.passage { text-align:center; }
.eventextraction3 { -moz-user-select: none; -khtml-user-select: none; -webkit-user-select: none; user-select: none;}
.eventextraction3 .passage .word:hover { cursor: pointer; cursor: hand; background-color: rgba(0,0,0,.2); }

.eventextraction4 hr { margin-top: 22px; }
.eventextraction4 fieldset, #example fieldset { border: 1px solid #737373; padding: 10px; margin: 0px; -webkit-border-radius: 5px;
     -moz-border-radius: 5px;
     border-radius: 5px; }
.eventextraction4 legend, #example legend { border: 0px; margin: 0px; padding: 0 5px 0 5px; width: auto; font-weight: inherit; font-size: inherit; line-height: inherit; letter-spacing: inherit; }
.passage { text-align:center; }
.eventextraction4 { -moz-user-select: none; -khtml-user-select: none; -webkit-user-select: none; user-select: none;}
.eventextraction4 .passage .word:hover { cursor: pointer; cursor: hand; background-color: rgba(0,0,0,.2); }

.eventextraction5 hr { margin-top: 22px; }
.eventextraction5 fieldset, #example fieldset { border: 1px solid #737373; padding: 10px; margin: 0px; -webkit-border-radius: 5px;
     -moz-border-radius: 5px;
     border-radius: 5px; }
.eventextraction5 legend, #example legend { border: 0px; margin: 0px; padding: 0 5px 0 5px; width: auto; font-weight: inherit; font-size: inherit; line-height: inherit; letter-spacing: inherit; }
.passage { text-align:center; }

.eventextraction5 { -moz-user-select: none; -khtml-user-select: none; -webkit-user-select: none; user-select: none;}
.eventextraction5 .passage .word:hover { cursor: pointer; cursor: hand; background-color: rgba(0,0,0,.2); }


.passage .word { position:relative; display: inline-block; line-height: 32px; z-index: 5; margin: 0px; padding: 4px 6px 5px 6px; -webkit-border-radius: 5px; -moz-border-radius: 5px; border-radius: 5px; }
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

.event { margin-bottom: 0px; width: inherit; }
.event .legend { display: none; }
.event .term { margin: 0 2px 0 2px; line-height:30px; padding: 4px; }

.intensity { margin-bottom: 0px; width: inherit; }
.intensity .legend { display: none; }
.opinion .term { padding: 4px; }
.opinion { margin: 2px 0 2px 0; display:none; }

.posneg { margin-bottom: 0px; width: inherit; }
.posneg .legend { display: none; }

.opinion .term, .cml_field.event, .cml_field.intensity, .cml_field.posneg, .cml_field.remove {
  float: left;
  margin: 0 2px 0 2px;
}

.hidden { display: none; }

// .opinion {display: none; }

.instructions { color: #e32636; }
.remove { margin-left: 10px; }

.highlightWords .instructions { padding-left: 16px; background-image: url("/assets/glyphicons_halflings_085_circle_info_grey.png"); background-repeat: no-repeat; background-position: 0 2px; font-size: 10pt; height: 14px; margin: 10px 0 0 0; }

.event0aterm { background-color: #8dd3c7; border: 1px solid #4D9387; }
.event1aterm { background-color: #ffffb3; border: 1px solid #BFBF73; }
.event2aterm { background-color: #bebada; border: 1px solid #7E7A9A; }
.event3aterm { background-color: #fb8072; border: 1px solid #BB4032; }
.event4aterm { background-color: #80b1d3; border: 1px solid #407193; }
.event5aterm { background-color: #fdb462; border: 1px solid #BD7422; }
.event6aterm { background-color: #b3de69; border: 1px solid #739E29; }
.event7aterm { background-color: #fccde5; border: 1px solid #BC8DA5; }
.event8aterm { background-color: #d9d9d9; border: 1px solid #999999; }
.event9aterm { background-color: #bc80bd; border: 1px solid #7C407D; }

.event0bterm { background-color: #8dd3c7; border: 1px solid #4D9387; }
.event1bterm { background-color: #ffffb3; border: 1px solid #BFBF73; }
.event2bterm { background-color: #bebada; border: 1px solid #7E7A9A; }
.event3bterm { background-color: #fb8072; border: 1px solid #BB4032; }
.event4bterm { background-color: #80b1d3; border: 1px solid #407193; }
.event5bterm { background-color: #fdb462; border: 1px solid #BD7422; }
.event6bterm { background-color: #b3de69; border: 1px solid #739E29; }
.event7bterm { background-color: #fccde5; border: 1px solid #BC8DA5; }
.event8bterm { background-color: #d9d9d9; border: 1px solid #999999; }
.event9bterm { background-color: #bc80bd; border: 1px solid #7C407D; }

.event0cterm { background-color: #8dd3c7; border: 1px solid #4D9387; }
.event1cterm { background-color: #ffffb3; border: 1px solid #BFBF73; }
.event2cterm { background-color: #bebada; border: 1px solid #7E7A9A; }
.event3cterm { background-color: #fb8072; border: 1px solid #BB4032; }
.event4cterm { background-color: #80b1d3; border: 1px solid #407193; }
.event5cterm { background-color: #fdb462; border: 1px solid #BD7422; }
.event6cterm { background-color: #b3de69; border: 1px solid #739E29; }
.event7cterm { background-color: #fccde5; border: 1px solid #BC8DA5; }
.event8cterm { background-color: #d9d9d9; border: 1px solid #999999; }
.event9cterm { background-color: #bc80bd; border: 1px solid #7C407D; }

.event0dterm { background-color: #8dd3c7; border: 1px solid #4D9387; }
.event1dterm { background-color: #ffffb3; border: 1px solid #BFBF73; }
.event2dterm { background-color: #bebada; border: 1px solid #7E7A9A; }
.event3dterm { background-color: #fb8072; border: 1px solid #BB4032; }
.event4dterm { background-color: #80b1d3; border: 1px solid #407193; }
.event5dterm { background-color: #fdb462; border: 1px solid #BD7422; }
.event6dterm { background-color: #b3de69; border: 1px solid #739E29; }
.event7dterm { background-color: #fccde5; border: 1px solid #BC8DA5; }
.event8dterm { background-color: #d9d9d9; border: 1px solid #999999; }
.event9dterm { background-color: #bc80bd; border: 1px solid #7C407D; }

.event0eterm { background-color: #8dd3c7; border: 1px solid #4D9387; }
.event1eterm { background-color: #ffffb3; border: 1px solid #BFBF73; }
.event2eterm { background-color: #bebada; border: 1px solid #7E7A9A; }
.event3eterm { background-color: #fb8072; border: 1px solid #BB4032; }
.event4eterm { background-color: #80b1d3; border: 1px solid #407193; }
.event5eterm { background-color: #fdb462; border: 1px solid #BD7422; }
.event6eterm { background-color: #b3de69; border: 1px solid #739E29; }
.event7eterm { background-color: #fccde5; border: 1px solid #BC8DA5; }
.event8eterm { background-color: #d9d9d9; border: 1px solid #999999; }
.event9eterm { background-color: #bc80bd; border: 1px solid #7C407D; }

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
  var totalHighlightsS1 = 0;
  var totalHighlightsS2 = 0;
  var totalHighlightsS3 = 0;
  var totalHighlightsS4 = 0;
  var totalHighlightsS5 = 0;
  var selected = [];
  
 $('.checkfield').parents('.cml_field').css({'position':'absolute','z-index':'-999'});

  // Preprocess
  
  // Array with available relation slots
  // Because all fields are hardcoded, they must be re-used.
  $('.eventextraction1').each(function() {
    $(this)[0].highlightWords = [];
    $(this)[0].typeId = 0; // // next unused slot
    for(i=0;i<10;i++) {
      $(this)[0].highlightWords.push(0);
    }
  });
  $('.eventextraction2').each(function() {
    $(this)[0].highlightWords2 = [];
    $(this)[0].typeId2 = 0; // // next unused slot
    for(i=0;i<10;i++) {
      $(this)[0].highlightWords2.push(0);
    }
  });
  $('.eventextraction3').each(function() {
    $(this)[0].highlightWords3 = [];
    $(this)[0].typeId3 = 0; // // next unused slot
    for(i=0;i<10;i++) {
      $(this)[0].highlightWords3.push(0);
    }
  });
  $('.eventextraction4').each(function() {
    $(this)[0].highlightWords4 = [];
    $(this)[0].typeId4 = 0; // // next unused slot
    for(i=0;i<10;i++) {
      $(this)[0].highlightWords4.push(0);
    }
  });
  $('.eventextraction5').each(function() {
    $(this)[0].highlightWords5 = [];
    $(this)[0].typeId5 = 0; // // next unused slot
    for(i=0;i<10;i++) {
      $(this)[0].highlightWords5.push(0);
    }
  });
  var color = ['#8dd3c7','#ffffb3','#bebada','#fb8072','#80b1d3','#fdb462','#b3de69','#fccde5','#d9d9d9','#bc80bd'
               ,'#ccebc5','#ffed6f','#a6cee3','#1f78b4','#b2df8a'];

  
  // remove relation function
  $('.remove').click(function() {
    var id = $(this).attr('id');
    id = id.replace('remove','');
    
    $('#opinion' + id).hide(''); // hide relation
    $('#opinion' + id).children('.term').text(''); // remove text from term
    $('#opinion' + id + ' select').prop('selectedIndex',0); // reset selections
    
    $('.ev' + id).val(""); // reset hidden term range
    
    $('.passage').find('.event' + id + 'term').replaceWith(function() { // remove terms from passages
      return $(this).contents();
    });
    
    // remove any partial selections to maintain color usage
    $('.passage').find('#selection').replaceWith(function() {
      return $(this).contents();
    });
    
    if (id.indexOf("a") > -1) {
      $('.eventextraction1')[0].highlightWords[id] = 0;
      $('.eventextraction1')[0].typeId = jQuery.inArray(0,$('.eventextraction1')[0].highlightWords); // get next unused relation slot
      totalHighlightsS1 --;
    }
    if (id.indexOf("b") > -1) {
      $('.eventextraction2')[0].highlightWords2[id] = 0;
      $('.eventextraction2')[0].typeId2 = jQuery.inArray(0,$('.eventextraction2')[0].highlightWords2); // get next unused relation slot
      totalHighlightsS2 --;
    }
    if (id.indexOf("c") > -1) {
      $('.eventextraction3')[0].highlightWords3[id] = 0;
      $('.eventextraction3')[0].typeId3 = jQuery.inArray(0,$('.eventextraction3')[0].highlightWords3); // get next unused relation slot
      totalHighlightsS3 --;
    }
    if (id.indexOf("d") > -1) {
      $('.eventextraction4')[0].highlightWords4[id] = 0;
      $('.eventextraction4')[0].typeId4 = jQuery.inArray(0,$('.eventextraction4')[0].highlightWords4); // get next unused relation slot
      totalHighlightsS4 --;
    }
    if (id.indexOf("e") > -1) {
      $('.eventextraction5')[0].highlightWords5[id] = 0;
      $('.eventextraction5')[0].typeId5 = jQuery.inArray(0,$('.eventextraction5')[0].highlightWords5); // get next unused relation slot
      totalHighlightsS5 --;
    } 
   
   var trueHigh = 0;
    if (selected.indexOf("s1") > -1) {
      if (totalHighlightsS1 > 0) {
        trueHigh ++;
      }
    }
    if (selected.indexOf("s2") > -1) {
      if (totalHighlightsS2 > 0) {
        trueHigh ++;
      }
    }
    if (selected.indexOf("s3") > -1) {
      if (totalHighlightsS3 > 0) {
        trueHigh ++;
      }
    }
    if (selected.indexOf("s4") > -1) {
      if (totalHighlightsS4 > 0) {
        trueHigh ++;
      }
    }
    if (selected.indexOf("s5") > -1) {
      if (totalHighlightsS5 > 0) {
        trueHigh ++;
      }
    }
    
    if (selected.indexOf("none") > -1 && selected.length == 1) {
      $('.checkfield').val("done");
    }
    else {
      $('.checkfield').val("");
    }
    
    if (selected.indexOf("none") > -1) {
        if (selected.length - 1 == trueHigh) {
          $('.checkfield').val("done");
        }
        else {
          $('.checkfield').val("");
        } 
    }
    else {
        if (selected.length == trueHigh) {
          $('.checkfield').val("done");
        }
        else {
          $('.checkfield').val("");
        }
    }
    
    
 //   alert(selected.join());
 //   alert($('.checkfield').val());

  });
  
  // split passages
  $(".eventextraction1 .passage").each(function() {
    var words = $(this).text().split(" ");
    var passage = "";
    $.each(words, function(i, v) {
     passage += "<span class='word'>" + v + "</span>";
    });
    $(this).html(passage);
  });
  $(".eventextraction2 .passage").each(function() {
    var words = $(this).text().split(" ");
    var passage = "";
    $.each(words, function(i, v) {
     passage += "<span class='word'>" + v + "</span>";
    });
    $(this).html(passage);
  });
  $(".eventextraction3 .passage").each(function() {
    var words = $(this).text().split(" ");
    var passage = "";
    $.each(words, function(i, v) {
     passage += "<span class='word'>" + v + "</span>";
    });
    $(this).html(passage);
  });
  $(".eventextraction4 .passage").each(function() {
    var words = $(this).text().split(" ");
    var passage = "";
    $.each(words, function(i, v) {
     passage += "<span class='word'>" + v + "</span>";
    });
    $(this).html(passage);
  });
  $(".eventextraction5 .passage").each(function() {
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
    var id = $(passage).parents('.eventextraction1')[0].typeId;
    if(!$(start).parents('#selection').length && id != -1) { // if no selection is made and maximum matches is not reached
      
      $(passage).children('#selection').contents().unwrap();
      start.wrapAll("<span class='term event" + id + "aterm' id='selection' />");

      $(passage).find('span:not(#selection)').bind('mouseover', function(e) {
        highlightMultiple(start, $(e.target), passage, id);
      });

    } else { // remove when click on selection
      $(passage).children('#selection').replaceWith(function() {
        return $(this).contents();
      });
    }
  }
  
  function highlightTerm2(passage, start) {
    var id = $(passage).parents('.eventextraction2')[0].typeId2;
    if(!$(start).parents('#selection').length && id != -1) { // if no selection is made and maximum matches is not reached
      
      $(passage).children('#selection').contents().unwrap();
      start.wrapAll("<span class='term event" + id + "bterm' id='selection' />");

      $(passage).find('span:not(#selection)').bind('mouseover', function(e) {
        highlightMultiple2(start, $(e.target), passage, id);
      });

    } else { // remove when click on selection
      $(passage).children('#selection').replaceWith(function() {
        return $(this).contents();
      });
    }
  }
  
  function highlightTerm3(passage, start) {
    var id = $(passage).parents('.eventextraction3')[0].typeId3;
    if(!$(start).parents('#selection').length && id != -1) { // if no selection is made and maximum matches is not reached
      
      $(passage).children('#selection').contents().unwrap();
      start.wrapAll("<span class='term event" + id + "cterm' id='selection' />");

      $(passage).find('span:not(#selection)').bind('mouseover', function(e) {
        highlightMultiple3(start, $(e.target), passage, id);
      });

    } else { // remove when click on selection
      $(passage).children('#selection').replaceWith(function() {
        return $(this).contents();
      });
    }
  }
  
  function highlightTerm4(passage, start) {
    var id = $(passage).parents('.eventextraction4')[0].typeId4;
    if(!$(start).parents('#selection').length && id != -1) { // if no selection is made and maximum matches is not reached
      
      $(passage).children('#selection').contents().unwrap();
      start.wrapAll("<span class='term event" + id + "dterm' id='selection' />");

      $(passage).find('span:not(#selection)').bind('mouseover', function(e) {
        highlightMultiple4(start, $(e.target), passage, id);
      });

    } else { // remove when click on selection
      $(passage).children('#selection').replaceWith(function() {
        return $(this).contents();
      });
    }
  }
  
  function highlightTerm5(passage, start) {
    var id = $(passage).parents('.eventextraction5')[0].typeId5;
    if(!$(start).parents('#selection').length && id != -1) { // if no selection is made and maximum matches is not reached
      
      $(passage).children('#selection').contents().unwrap();
      start.wrapAll("<span class='term event" + id + "eterm' id='selection' />");

      $(passage).find('span:not(#selection)').bind('mouseover', function(e) {
        highlightMultiple5(start, $(e.target), passage, id);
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
      $(start).wrapAll("<span class='term event" + id + "aterm' id='selection'/>");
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
      $(start).nextUntil(end.next()).andSelf().wrapAll("<span class='term event" + id + "aterm' id='selection' />");
    }
  }
  
  function highlightMultiple2(start, end, passage, id) {
    // ignore margins between elements
    $(passage).find('#selection').contents().unwrap();
    if(start.is(end)) { // single element
      $(start).wrapAll("<span class='term event" + id + "bterm' id='selection'/>");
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
      $(start).nextUntil(end.next()).andSelf().wrapAll("<span class='term event" + id + "bterm' id='selection' />");
    }
  }
  
  function highlightMultiple3(start, end, passage, id) {
    // ignore margins between elements
    $(passage).find('#selection').contents().unwrap();
    if(start.is(end)) { // single element
      $(start).wrapAll("<span class='term event" + id + "cterm' id='selection'/>");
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
      $(start).nextUntil(end.next()).andSelf().wrapAll("<span class='term event" + id + "cterm' id='selection' />");
    }
  }
  
    function highlightMultiple4(start, end, passage, id) {
    // ignore margins between elements
    $(passage).find('#selection').contents().unwrap();
    if(start.is(end)) { // single element
      $(start).wrapAll("<span class='term event" + id + "dterm' id='selection'/>");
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
      $(start).nextUntil(end.next()).andSelf().wrapAll("<span class='term event" + id + "dterm' id='selection' />");
    }
  }
  
  
    function highlightMultiple5(start, end, passage, id) {
    // ignore margins between elements
    $(passage).find('#selection').contents().unwrap();
    if(start.is(end)) { // single element
      $(start).wrapAll("<span class='term event" + id + "eterm' id='selection'/>");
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
      $(start).nextUntil(end.next()).andSelf().wrapAll("<span class='term event" + id + "eterm' id='selection' />");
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
  function endSelection() {
    var typeId = $('.eventextraction1')[0].typeId;
    //console.log(typeId);
    // add terms in relation selection
    $('.ev' + typeId + 'a').val(selectionIndex($('.eventextraction1').find('#passage1')));
    $('#opinion' + typeId + 'a .term').text($('#passage1 #selection .word').not(":last").append(" ").end().text());
    $('#opinion' + typeId + 'a').slideDown();
    
    // remove selection ids
    $('#selection').removeAttr('id');

    // set relation slot as occupied; find next slot;
    $('.eventextraction1')[0].highlightWords[typeId] = 1;
    $('.eventextraction1')[0].typeId = jQuery.inArray(0,$('.eventextraction1')[0].highlightWords);  // next unused slot
  
    totalHighlightsS1 ++;   
    
    var trueHigh = 0;
    if (selected.indexOf("s1") > -1) {
      if (totalHighlightsS1 > 0) {
        trueHigh ++;
      }
    }
    if (selected.indexOf("s2") > -1) {
      if (totalHighlightsS2 > 0) {
        trueHigh ++;
      }
    }
    if (selected.indexOf("s3") > -1) {
      if (totalHighlightsS3 > 0) {
        trueHigh ++;
      }
    }
    if (selected.indexOf("s4") > -1) {
      if (totalHighlightsS4 > 0) {
        trueHigh ++;
      }
    }
    if (selected.indexOf("s5") > -1) {
      if (totalHighlightsS5 > 0) {
        trueHigh ++;
      }
    }
    
     if (selected.indexOf("none") > -1 && selected.length == 1) {
      $('.checkfield').val("done");
    }
    else {
      $('.checkfield').val("");
    }
    
    if (selected.indexOf("none") > -1) {
        if (selected.length - 1 == trueHigh) {
          $('.checkfield').val("done");
        }
        else {
          $('.checkfield').val("");
        } 
    }
    else {
        if (selected.length == trueHigh) {
          $('.checkfield').val("done");
        }
        else {
          $('.checkfield').val("");
        }
    }
    
    
  }
  
  function endSelection2() {
    var typeId = $('.eventextraction2')[0].typeId2;
    //console.log(typeId);
    // add terms in relation selection
    $('.ev' + typeId + 'b').val(selectionIndex($('.eventextraction2').find('#passage2')));
    $('#opinion' + typeId + 'b .term').text($('#passage2 #selection .word').not(":last").append(" ").end().text());
    $('#opinion' + typeId + 'b').slideDown();
    
    // remove selection ids
    $('#selection').removeAttr('id');

    // set relation slot as occupied; find next slot;
    $('.eventextraction2')[0].highlightWords2[typeId] = 1;
    $('.eventextraction2')[0].typeId2 = jQuery.inArray(0,$('.eventextraction2')[0].highlightWords2);  // next unused slot
  
    totalHighlightsS2 ++;   
    
    var trueHigh = 0;
    if (selected.indexOf("s1") > -1) {
      if (totalHighlightsS1 > 0) {
        trueHigh ++;
      }
    }
    if (selected.indexOf("s2") > -1) {
      if (totalHighlightsS2 > 0) {
        trueHigh ++;
      }
    }
    if (selected.indexOf("s3") > -1) {
      if (totalHighlightsS3 > 0) {
        trueHigh ++;
      }
    }
    if (selected.indexOf("s4") > -1) {
      if (totalHighlightsS4 > 0) {
        trueHigh ++;
      }
    }
    if (selected.indexOf("s5") > -1) {
      if (totalHighlightsS5 > 0) {
        trueHigh ++;
      }
    }
    
     if (selected.indexOf("none") > -1 && selected.length == 1) {
      $('.checkfield').val("done");
    }
    else {
      $('.checkfield').val("");
    }
    
    if (selected.indexOf("none") > -1) {
        if (selected.length - 1 == trueHigh) {
          $('.checkfield').val("done");
        }
        else {
          $('.checkfield').val("");
        } 
    }
    else {
        if (selected.length == trueHigh) {
          $('.checkfield').val("done");
        }
        else {
          $('.checkfield').val("");
        }
    }
    
    
  }
  
  function endSelection3() {
    var typeId = $('.eventextraction3')[0].typeId3;
    //console.log(typeId);
    // add terms in relation selection
    $('.ev' + typeId + 'c').val(selectionIndex($('.eventextraction3').find('#passage3')));
    $('#opinion' + typeId + 'c .term').text($('#passage3 #selection .word').not(":last").append(" ").end().text());
    $('#opinion' + typeId + 'c').slideDown();
    
    // remove selection ids
    $('#selection').removeAttr('id');

    // set relation slot as occupied; find next slot;
    $('.eventextraction3')[0].highlightWords3[typeId] = 1;
    $('.eventextraction3')[0].typeId3 = jQuery.inArray(0,$('.eventextraction3')[0].highlightWords3);  // next unused slot
  
    totalHighlightsS3 ++;   
    
    var trueHigh = 0;
    if (selected.indexOf("s1") > -1) {
      if (totalHighlightsS1 > 0) {
        trueHigh ++;
      }
    }
    if (selected.indexOf("s2") > -1) {
      if (totalHighlightsS2 > 0) {
        trueHigh ++;
      }
    }
    if (selected.indexOf("s3") > -1) {
      if (totalHighlightsS3 > 0) {
        trueHigh ++;
      }
    }
    if (selected.indexOf("s4") > -1) {
      if (totalHighlightsS4 > 0) {
        trueHigh ++;
      }
    }
    if (selected.indexOf("s5") > -1) {
      if (totalHighlightsS5 > 0) {
        trueHigh ++;
      }
    }
    
    if (selected.indexOf("none") > -1 && selected.length == 1) {
      $('.checkfield').val("done");
    }
    else {
      $('.checkfield').val("");
    }
    
    if (selected.indexOf("none") > -1) {
        if (selected.length - 1 == trueHigh) {
          $('.checkfield').val("done");
        }
        else {
          $('.checkfield').val("");
        } 
    }
    else {
        if (selected.length == trueHigh) {
          $('.checkfield').val("done");
        }
        else {
          $('.checkfield').val("");
        }
    }
    
    
  }

   function endSelection4() {
    var typeId = $('.eventextraction4')[0].typeId4;
    //console.log(typeId);
    // add terms in relation selection
    $('.ev' + typeId + 'd').val(selectionIndex($('.eventextraction4').find('#passage4')));
    $('#opinion' + typeId + 'd .term').text($('#passage4 #selection .word').not(":last").append(" ").end().text());
    $('#opinion' + typeId + 'd').slideDown();
    
    // remove selection ids
    $('#selection').removeAttr('id');

    // set relation slot as occupied; find next slot;
    $('.eventextraction4')[0].highlightWords4[typeId] = 1;
    $('.eventextraction4')[0].typeId4 = jQuery.inArray(0,$('.eventextraction4')[0].highlightWords4);  // next unused slot
  
    totalHighlightsS4 ++;   
     
     var trueHigh = 0;
    if (selected.indexOf("s1") > -1) {
      if (totalHighlightsS1 > 0) {
        trueHigh ++;
      }
    }
    if (selected.indexOf("s2") > -1) {
      if (totalHighlightsS2 > 0) {
        trueHigh ++;
      }
    }
    if (selected.indexOf("s3") > -1) {
      if (totalHighlightsS3 > 0) {
        trueHigh ++;
      }
    }
    if (selected.indexOf("s4") > -1) {
      if (totalHighlightsS4 > 0) {
        trueHigh ++;
      }
    }
    if (selected.indexOf("s5") > -1) {
      if (totalHighlightsS5 > 0) {
        trueHigh ++;
      }
    }
    
     if (selected.indexOf("none") > -1 && selected.length == 1) {
      $('.checkfield').val("done");
    }
    else {
      $('.checkfield').val("");
    }
    
    if (selected.indexOf("none") > -1) {
        if (selected.length - 1 == trueHigh) {
          $('.checkfield').val("done");
        }
        else {
          $('.checkfield').val("");
        } 
    }
    else {
        if (selected.length == trueHigh) {
          $('.checkfield').val("done");
        }
        else {
          $('.checkfield').val("");
        }
    }
    
    
  }
  
  function endSelection5() {
    var typeId = $('.eventextraction5')[0].typeId5;
    //console.log(typeId);
    // add terms in relation selection
    $('.ev' + typeId + 'e').val(selectionIndex($('.eventextraction5').find('#passage5')));
    $('#opinion' + typeId + 'e .term').text($('#passage5 #selection .word').not(":last").append(" ").end().text());
    $('#opinion' + typeId + 'e').slideDown();
    
    // remove selection ids
    $('#selection').removeAttr('id');

    // set relation slot as occupied; find next slot;
    $('.eventextraction5')[0].highlightWords5[typeId] = 1;
    $('.eventextraction5')[0].typeId5 = jQuery.inArray(0,$('.eventextraction5')[0].highlightWords5);  // next unused slot
  
    totalHighlightsS5 ++;   
    
    
    var trueHigh = 0;
    if (selected.indexOf("s1") > -1) {
      if (totalHighlightsS1 > 0) {
        trueHigh ++;
      }
    }
    if (selected.indexOf("s2") > -1) {
      if (totalHighlightsS2 > 0) {
        trueHigh ++;
      }
    }
    if (selected.indexOf("s3") > -1) {
      if (totalHighlightsS3 > 0) {
        trueHigh ++;
      }
    }
    if (selected.indexOf("s4") > -1) {
      if (totalHighlightsS4 > 0) {
        trueHigh ++;
      }
    }
    if (selected.indexOf("s5") > -1) {
      if (totalHighlightsS5 > 0) {
        trueHigh ++;
      }
    }
    
     if (selected.indexOf("none") > -1 && selected.length == 1) {
      $('.checkfield').val("done");
    }
    else {
      $('.checkfield').val("");
    }
    
    if (selected.indexOf("none") > -1) {
        if (selected.length - 1 == trueHigh) {
          $('.checkfield').val("done");
        }
        else {
          $('.checkfield').val("");
        } 
    }
    else {
        if (selected.length == trueHigh) {
          $('.checkfield').val("done");
        }
        else {
          $('.checkfield').val("");
        }
    }
    
    
  }
  
  
  $('body').on('click', 'input.event', function() {
    selected = [];
    $("input.event:checked").each(function() {
      if (selected.indexOf($(this).val()) == -1)
        selected.push($(this).val());
    });
    
    var trueHigh = 0;
    if (selected.indexOf("s1") > -1) {
      if (totalHighlightsS1 > 0) {
        trueHigh ++;
      }
    }
    if (selected.indexOf("s2") > -1) {
      if (totalHighlightsS2 > 0) {
        trueHigh ++;
      }
    }
    if (selected.indexOf("s3") > -1) {
      if (totalHighlightsS3 > 0) {
        trueHigh ++;
      }
    }
    if (selected.indexOf("s4") > -1) {
      if (totalHighlightsS4 > 0) {
        trueHigh ++;
      }
    }
    if (selected.indexOf("s5") > -1) {
      if (totalHighlightsS5 > 0) {
        trueHigh ++;
      }
    }
    
     if (selected.indexOf("none") > -1 && selected.length == 1) {
      $('.checkfield').val("done");
    }
    else {
      $('.checkfield').val("");
    }
    
    if (selected.indexOf("none") > -1) {
        if (selected.length - 1 == trueHigh) {
          $('.checkfield').val("done");
        }
        else {
          $('.checkfield').val("");
        } 
    }
    else {
        if (selected.length == trueHigh) {
          $('.checkfield').val("done");
        }
        else {
          $('.checkfield').val("");
        }
    }
    
    
    
  });
           
  $("#passage1 span:not(#selection)").mousedown(function(e) {
  
  highlightTerm($(this).parents('.passage'), $(e.target));
   
  }).mouseup(function() {
    $('span').unbind('mouseover');
    if($(this).parents('.eventextraction1').find('#passage1 #selection').length) {
      endSelection();
    }
  });

  $("#passage2 span:not(#selection)").mousedown(function(e) {
  highlightTerm2($(this).parents('.passage'), $(e.target));
    
  }).mouseup(function() {
    $('span').unbind('mouseover');
    if($(this).parents('.eventextraction2').find('#passage2 #selection').length) {
      endSelection2();
    }
  });
  
  $("#passage3 span:not(#selection)").mousedown(function(e) {
  highlightTerm3($(this).parents('.passage'), $(e.target));
    
  }).mouseup(function() {
    $('span').unbind('mouseover');
    if($(this).parents('.eventextraction3').find('#passage3 #selection').length) {
      endSelection3();
    }
  });
  
 $("#passage4 span:not(#selection)").mousedown(function(e) {
  highlightTerm4($(this).parents('.passage'), $(e.target));
    
  }).mouseup(function() {
    $('span').unbind('mouseover');
    if($(this).parents('.eventextraction4').find('#passage4 #selection').length) {
      endSelection4();
    }
  });
  
  $("#passage5 span:not(#selection)").mousedown(function(e) {
  highlightTerm5($(this).parents('.passage'), $(e.target));
    
  }).mouseup(function() {
    $('span').unbind('mouseover');
    if($(this).parents('.eventextraction5').find('#passage5 #selection').length) {
      endSelection5();
    }
  });
  

});

```