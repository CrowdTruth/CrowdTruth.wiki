When creating a crowdsourcing template, it should always be as optimal as possible. The code snippets on this page may help to increase the clarity of your tasks, and boost the performance of your workers.

# Highlight terms in text
When allowing words or terms to be selected, it is often hard to visualize overlapping terms. This code helps to next highlighted terms withing each other. Each word that can be selected has an element, which can be a child-element of a term. The styling is from the bottom up to ensure all highlighted terms have the same height. Each highlighted child term is smaller allowing up to three levels of terms. If a fourth or higher child element is added, it will overlap the 3rd element. Further levels can be added by increasing the default white space (padding) between words, or removing the horizontal margin of highlighted terms.
<p align="center">
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/benjamin/public/images/templates/QA/highlighted-text.png' />
</p>
HTML:
```HTML
<span class="word">Do</span>
<span class="term rel0term">
  <span class="word">radio</span>
  <span class="word">waves</span>
</span>
<span class="term rel1term">
  <span class="word">get</span>
  <span class="word">weaker</span>
  <span class="word">over</span>
  <span class="term rel3term">
    <span class="word">distance</span>
  </span>
</span>
<span class="word">in</span>
<span class="term rel2term">
  <span class="word">space?</span>
</span>
```
CSS:
```CSS
.word { position:relative; display: inline-block; line-height: 24px; z-index: 5; margin: 0px; padding: 4px 6px 5px 6px; -webkit-border-radius: 5px; -moz-border-radius: 5px; border-radius: 5px; }
.term { position: relative; z-index: 5; margin: 0px; padding: 6px 0px 7px 0px; -webkit-border-radius: 5px; -moz-border-radius: 5px; border-radius: 5px; -webkit-box-shadow: inset 0px 1px 1px #fff, 0 1px 0px 0px #000;
     -moz-box-shadow: inset 0px 1px 1px #fff, 0 1px 0px 0px #000;
     box-shadow: inset 0px 1px 1px #fff, 0 1px 0px 0px #000; }

/* nested annotations are smaller than their parents */
.term .term { padding: 3px 0px 4px 0px; }
.term .term .term { padding: 0px 0px 1px 0px; }

.term .term:first-of-type { margin-left:1px; }
.term .term:last-of-type { margin-right:1px; }

.term .word:first-of-type { margin-left:-1px; }
.term .word:last-of-type { margin-right:-1px; }
.term span:first-of-type .word:first-of-type {margin-left:-3px;}
.term span:last-of-type .word:last-of-type {margin-right:-3px;}
.term span:first-of-type span:first-of-type .word:first-of-type {margin-left:-5px;}
.term span:last-of-type span:last-of-type .word:last-of-type {margin-right:-5px;}

.term .term .term .term { padding: 0px 0px 1px 0px; margin:-1px;}

.rel0term { background-color: #8dd3c7; border: 1px solid #4D9387; }
.rel1term { background-color: #ffffb3; border: 1px solid #BFBF73; }
.rel2term { background-color: #bebada; border: 1px solid #7E7A9A; }
.rel3term { background-color: #fb8072; border: 1px solid #BB4032; }
.rel4term { background-color: #80b1d3; border: 1px solid #407193; }
.rel5term { background-color: #fdb462; border: 1px solid #BD7422; }
.rel6term { background-color: #b3de69; border: 1px solid #739E29; }
.rel7term { background-color: #fccde5; border: 1px solid #BC8DA5; }
.rel8term { background-color: #d9d9d9; border: 1px solid #999999; }
.rel9term { background-color: #bc80bd; border: 1px solid #7C407D; }

.rel10term { background-color: #ccebc5; border: 1px solid #8CAB85; }
.rel11term { background-color: #ffed6f; border: 1px solid #BFAD2F; }
.rel12term { background-color: #a6cee3; border: 1px solid #668EA3; }
.rel13term { background-color: #7fc8b4; border: 1px solid #3F8874; }
.rel14term { background-color: #b2df8a; border: 1px solid #729F4A; }
.rel15term { background-color: #b3a06c; border: 1px solid #73602C; }
.rel16term { background-color: #fb9a99; border: 1px solid #BB5A59; }
.rel17term { background-color: #e39adc; border: 1px solid #A35A9C; }
.rel18term { background-color: #fdbf6f; border: 1px solid #BD7F2F; }
.rel19term { background-color: #df7f80; border: 1px solid #9F3F40; }

.rel20term { background-color: #cab2d6; border: 1px solid #8A7296; }
.rel21term { background-color: #aa8d9a; border: 1px solid #6A4D5A; }
.rel22term { background-color: #ffff99; border: 1px solid #BFBF59; }
.rel23term { background-color: #b1a9b8; border: 1px solid #716978; }
.rel24term { background-color: #fbb4ae; border: 1px solid #BB746E; }
.rel25term { background-color: #b3cde3; border: 1px solid #738DA3; }
.rel26term { background-color: #ccebc5; border: 1px solid #8CAB85; }
.rel27term { background-color: #decbe4; border: 1px solid #9E8BA4; }
.rel28term { background-color: #fed9a6; border: 1px solid #BE9966; }
.rel29term { background-color: #ffffcc; border: 1px solid #BFBF8C; }
```

# Highlight selected option
In order to decrease the chance of workers accidentally selecting an answer, it can be colored when selected. 
JavaScript:
```JS
require(['jquery-noconflict'], function(jQuery) {
  
  Window.implement('$', function(el, nc){
    return document.id(el, nc, this.document);
  });
  var $ = window.jQuery;

  $('.checkboxes input').on('change', function() {
    var that = this;
    $(this).closest('.cml_row').css("background-color", function() {
        return that.checked ? "#99FF99" : "";
    });    
  });
});
```

# Worker's useragent
In order to gather data on the browser of the worker, the following code must be used:
```html
<input id="browser" name="browser" type="hidden" value="" />
```

```js
$('#browser').val(navigator.userAgent);
```


# Clear instructions
In order to make the instructions for each question on templates for CrowdFlower stand out more, they can be colored red. 

HTML:
```html
<cml:text label="Question" name="question" instructions="This question must be answered"/>
```

CSS:
```css
.instructions { color: #e32636; }
```

# Randomize order
When using multiple units in one task, it is a good practice to randomize the order of these units for each worker.
```JS
  // randomize unit order  
  (function($) {
    
    $.fn.randomize = function(childElem) {
      return this.each(function() {
        var $this = $(this);
        var elems = $this.children(childElem);
        
        elems.sort(function() { return (Math.round(Math.random())-0.5); });  
        
        $this.remove(childElem);  
        
        for(var i=0; i < elems.length; i++)
          $this.children('div:first-child').after(elems[i]);      
        
      });    
    }
      })(jQuery);
  
  $("#job_units").randomize(".jsawesome");
```

# Give units a number
When having multiple units in a task, the order the worker sees these units in a task is not guaranteed. Because of this, an order number should be added after creation of the elements. This can be achieved with the following Javascript code. It will improve the overview of the units in the task for the worker. It can be used also after randomizing the order of units.

```JS
$('.element_name').each(function( index ) {
  $(this).parents('.cml_field').find('.legend').text(function(i, v) {
    return parseInt(index + 1) + '. ' + v;
  });
});
```

# Dynamic field creation
In CrowdFlower, all input fields must be created in advance. In order to simplify this, these elements can be created with a for loop. This example will create 30 hidden input fields with names `field0` to `field29`. Note that this does not work with `<cml:hidden>` elements. Because of this, the names are not made unit specific by the CML parser and will conflict when having more than one unit per task.

```HTML
{% for i in (0..29) %}
  <input type='hidden' name='field{{ i }}' id='field{{ i }}' />
{% endfor %}
```