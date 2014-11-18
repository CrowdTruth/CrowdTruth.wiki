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

.rel0term { background-color: #8dd3c7; border: 1px solid #4d9387; }
.rel1term { background-color: #ffffb3; border: 1px solid #bfbf73; }
.rel2term { background-color: #bebada; border: 1px solid #7e7a9a; }
.rel3term { background-color: #fb8072; border: 1px solid #bb4032; }
.rel4term { background-color: #80b1d3; border: 1px solid #407193; }
.rel5term { background-color: #fdb462; border: 1px solid #bd7422; }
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

# Give units a number
When having multiple units in a task, the order the worker sees these units in a task is not guaranteed. Because of this, an order number should be added after creation of the elements. This can be achieved with the following Javascript code. It will improve the overview of the units in the task for the worker.

```JS
$('.element_name').each(function( index ) {
  $(this).parents('.cml_field').find('.legend').text(function(i, v) {
    return parseInt(index + 1) + '. ' + v;
  });
});
```