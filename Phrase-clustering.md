In this template the goal is to cluster phrases into predefined categories.

## Annotation setting:
The workers are given a phrase and have to select all the categories to which that phrase belongs. 

## Result vector:
For each phrase, all the selected categories are returned.
						            	
## Possible adaptations of this template
For now, multiple selections for each phrase are allowed, this could be limited.  

## Screenshot
<p align="center">
<img src='http://i.imgur.com/GupExji.png' />
</p>

## Code
```html
<table style="width:100%">
  <tr>
    <td style="text-align:center; font-weight:bold; width:33%"><div style="font-size: x-large; border: 3px solid red;" class="labeldiv">{{label}}</div></td>
    
    <td style="width:66%; padding-left: 15px;">
      <cml:checkboxes class="checbox_classes" validates="required" label="To which category does this label belong? (multiple selections possible)"> 
      <cml:checkbox class="checbox_classes" label="Parade"/> 
      <cml:checkbox class="checbox_classes" label="Graduation" /> 
      <cml:checkbox class="checbox_classes" label="Beach" /> 
      <cml:checkbox class="checbox_classes" label="Birthday" /> 
      <cml:checkbox class="checbox_classes" label="Basketball" /> 
      <cml:checkbox class="checbox_classes" label="Guitar" />
      <cml:checkbox class="checbox_classes" label="Soccer" />
      <cml:checkbox class="checbox_classes" label="Sleeping" />
      <cml:checkbox class="checbox_classes" label="Gym class" />
      <cml:checkbox class="checbox_classes" label="Boat" /> 
      <cml:checkbox class="checbox_classes" label="Birthday drinks" /> 
      <cml:checkbox class="checbox_classes" label="Floating lanterns" /> 
      <cml:checkbox class="checbox_classes" label="Cake" /> 
      <cml:checkbox class="checbox_classes" label="Fireworks" /> 
      <cml:checkbox class="checbox_classes" label="Children" /> 
      <cml:checkbox class="checbox_classes" label="Rain" /> 
      <cml:checkbox class="checbox_classes" label="Other category/None of the above" /> 
      </cml:checkboxes>
    </td> 
  </tr>
</table>
```
```css
#NO CSS USED
```
```js
require(['jquery-noconflict'], function(jQuery) {
    
  
  //Ensure MooTools is where it must be
  Window.implement('$', function(el, nc){
    return document.id(el, nc, this.document);
  });
  var $ = window.jQuery;
  
  var checkboxes = $('.to_which_category_does_this_label_belong_multiple_selections_possible');
  
  for(var i = 0; i < checkboxes.length; i++){
   	var checkbox = checkboxes[i];
    var checkbox_text = $(checkbox).val();
    if(checkbox_text == 'Other category/None of the above'){
       $($(checkbox).parent()).css({'position':'relative', 'top':'20px'})
    }
  }
  
});
```