When creating a crowdsourcing template, it should always be as optimal as possible. The code snippets on this page may help to increase the clarity of your tasks, and boost the performance of your workers.

# Highlight selection
In order to decrease the chance of workers accidentally selecting an answer, it can be colored when selected. 
```JS
require(['jquery-noconflict'], function(jQuery) {
  
  Window.implement(', function(el, nc){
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

# Clear instructions
In order to make the instructions for each question on templates for CrowdFlower stand out more, they can be colored red. 
```html
<cml:text label="Question" name="question" instructions="This question must be answered"/>
```

```css
.instructions { color: #e32636; }
```
