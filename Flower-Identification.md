In this template the goal is to provide flower annotations in images.

## Annotation setting
The workers are given an image that has a high chance of depicting flowers. They are asked to identify all the flowers that appear by surrounding each flower with a box, and to fill in their names, the total number of flowers and the number of different flower types depicted.

## Result vector
The crowd answers are stored in a vector which captures each selection of the crowd as following: each different flower name with the number of selections `[FT1, FT2, … , FTn]`

## Possible adaptations of this template
This template could be also executed in a global version: tag flowers by giving only the name and the type and without surrounding the flowers with boxes.

## With bounding box
<p align="center">
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/Images/WithBoundingBox/imageTaggingWithBoundingBox1.png' />
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/Images/WithBoundingBox/imageTaggingWithBoundingBox2.png' />
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/Images/WithBoundingBox/imageTaggingWithBoundingBox3.png' />
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/Images/WithBoundingBox/imageTaggingWithBoundingBox4.png' />
</p>

## Code
```html
  <div class="content customTask">
  <cml:hidden name="totaltime"></cml:hidden>
  <cml:hidden name="tagtiming"></cml:hidden>
  <cml:hidden name="starttime"></cml:hidden>
  <cml:hidden name="endtime"></cml:hidden>
  <cml:hidden name="annotations"></cml:hidden>
  <cml:hidden name="fullsizeimageclicked" value="false"></cml:hidden>
  <cml:hidden name="contributors_browser" validates="user_agent"></cml:hidden>
  
  <div class="row">
    <div class="span7">
      <a href="http://cdn.zmescience.com/wp-content/uploads/2013/01/flowers.jpg" class="fullsizeimage" target="_blank" title="Click to open a full-size version in a new tab">Click for the full-size image</a>
      <img class="annotatable" src="http://cdn.zmescience.com/wp-content/uploads/2013/01/flowers.jpg" />
    </div>
    <div class="span4">
      <cml:text name="nrflowers" validates="required positiveInteger" label="How many FLOWERS are in this image?*" default="Number of flowers" gold="true" instructions="Count every flower and flower bud you see on the image. Click for the full-size image if needed."></cml:text>
      
      <div class="cml_field">
        <span class="legend">Tag each individual FLOWER by drawing a bounding box around it.</span>
        <p class="instructions">For each box fill in the fields of the popup.</p>
        <div class="border">
          Number of bounding boxes: <span class="nrTags">0</span>
        </div>
      </div>
            
      <cml:radios name="nrflowertags" label="For how many of the FLOWERS you identified on this image did you provide a FLOWER NAME?*" validates="required">
        <cml:radio label="0"></cml:radio>
        <cml:radio label="1"></cml:radio>
        <cml:radio label="2"></cml:radio>
        <cml:radio label="3"></cml:radio>
        <cml:radio label="4"></cml:radio>
        <cml:radio label="5"></cml:radio>
        <cml:radio label="6"></cml:radio>
        <cml:radio label="More"></cml:radio>
      </cml:radios>
          
      <cml:text name="nrflowertypes" validates="required positiveInteger" label="How many DISTINCT FLOWER TYPES (see definition in the instructions) did you identify in this image?*" default="Number of flower types" gold="true" instructions="Count all the types, also the ones you could not name."></cml:text>
          
      <cml:textarea name="references" label="Please provide a reference on how you got the answer to these questions*" validates="required minLength:10" default="Describe the search strategy you used, or the website you used to find the flower name, or the reason you already knew the names of the flowers."></cml:textarea>
    </div>
  </div>
</div>
```

```css
div.border
{
  border: 2px solid gray;
  padding: 0px 10px 0px 10px;
  border-radius: 15px;
  margin-bottom:5px;
}

div.border > .text
{
  margin-bottom:15px; 
}

table.ratings
{
  margin:auto; 
  width:75%;
}
table.ratings th, table.ratings tr
{
  text-align:center;
}
table.ratings input
{
  margin-left:10%;
  margin-right:10%;
}

.annotatable
{
 width:100%; 
}

textarea.annotorious-editor-text
{
 width:95%;
 background-color:#4b4b4b;
 margin:auto; 
}

.annotorious-editor
{
 min-width: 340px; 
}

.border .cml_row > input[type=text]
{
  max-width:100%; 
}

.example_images
{
  height: 200px;
}
.example_images div
{
  height: 100%;
  background-repeat: no-repeat;
  background-size: contain;
}
.example_image1
{
  background-image: url("https://www.st.ewi.tudelft.nl/~jasper/images/example_image1.png");
}
.example_image2
{
  background-image: url("https://www.st.ewi.tudelft.nl/~jasper/images/example_image2.png");
}
.example_image3
{
  background-image: url("https://www.st.ewi.tudelft.nl/~jasper/images/example_image3.png");
}
.example_image4
{
  background-image: url("https://www.st.ewi.tudelft.nl/~jasper/images/example_image4.png");
}
.example_image5
{
  background-image: url("https://www.st.ewi.tudelft.nl/~jasper/images/example_image5.png");
}

#assignment-instructions
{
 text-align:justify; 
}

i.icon-delete
{
  cursor: pointer; 
}
.tagtypeselection
{
 margin:5px; 
}

.instruction .badge
{
 position:relative;
 float:left;
}
.instruction div
{
 margin-bottom:10px; 
}
.instruction .instruction
{
 margin-left:10px; 
}
.instruction div
{
 padding-left:35px; 
}
```

```js
require(['jquery-noconflict'], function(jQuery) {
  //Ensure MooTools is where it must be
  Window.implement('$', function(el, nc) {
    return document.id(el, nc, this.document);
  });
  var $ = window.jQuery;
  // Use `$` in here.
  window.setTimeout(function() {
    $('body').scrollTop(1);
  }, 1000);

  //initialize variables
  var timers = new Object();
  var timings = new Object();
  var startTime = new Date().getTime();

  //load the annotorius dark style sheet
  $('<link>').appendTo($('head')).attr({
    type: 'text/css',
    rel: 'stylesheet'
  }).attr('href', 'https://www.st.ewi.tudelft.nl/~jasper/annotorious-0.6.2/css/theme-dark/annotorious-dark.css');

  //load the script
  $.getScript("https://www.st.ewi.tudelft.nl/~jasper/annotorious-0.6.2/annotorious.min.js", function(data, textStatus, jqxhr) {
    //for each annotatable image add the information to the editor on first load
    anno.addHandler('onEditorShown', function(annotation) {
      //change the type and certainty values in the editor when updating
      if (annotation) {
        var certainty = annotation.certainty;
        var type = annotation.type;
        $("img[src='" + annotation.src + "']").parents(".customTask").find(".tagtypeselection input[value='" + type + "']").click();
        $("img[src='" + annotation.src + "']").parents(".customTask").find(".ratings input[value='" + certainty + "']").prop("checked", true);
      }

      //get all the editors (not all editors exist during startup, so execute this each time)
      $(".annotorious-editor").each(function() {
        //check if the editor already was updated
        if ($(this).find(".tagtypeselection").length === 1) {
          //continue to the next editor
          return true;
        }
        //update the editor
        //disable the save buttons
        $(this).find(".annotorious-editor-button-save").hide();
        $(this).find(".annotorious-editor-button-container").prepend("<span style='font-size: x-small;vertical-align: sub;'>Fill the fields to enable save button</span>");

        //add the radio buttons
        $(this).find("form").prepend("<div class='tagtypeselection'><label class='radio inline' title='Select this option if you know the name of the flower'>  <input type='radio' name='tagtype' class='tagtypename' value='name' checked='checked' >I know the name</label><label class='radio inline' title='Select this option if you don\'t know the name of the flower'>  <input type='radio' value='unable' name='tagtype' class='tagtypeunable' > Don\'t know</label><label class='radio inline' title='Select this option if you think the flower is a fantasy flower'> <input type='radio' value='fantasy' name='tagtype' class='tagtypefantasy' > Fantasy</label></div>");
        //add the certainty score
        $(this).find("form textarea").after(getStarRating());

        //set the placeholder to the right text
        $(this).find(".annotorious-editor-text").attr("placeholder", "Please enter the flower name (min. 4 characters)");

        //add event when "i know the name" is selected
        $(this).find("form .tagtypename").change(function(data) {
          var checked = data.srcElement.checked;
          if (checked) {
            $(".annotorious-editor-text").attr("placeholder", "Please enter the flower name (min. 4 characters)");
            $(this).parents(".customTask").find(".annotorious-editor-text").val("");
            $(this).parents(".customTask").find(".annotorious-editor-text").show();
            $(this).parents(".customTask").find(".annotorious-editor-text").focus();
          }
        });
        //add event when "i don't know the name" is selected
        $(this).find("form .tagtypeunable").change(function(data) {
          var checked = data.srcElement.checked;
          if (checked) {
            $(".annotorious-editor-text").attr("placeholder", "Please provide the reason why you cannot name the flower? (min. 4 characters)");
            $(this).parents(".customTask").find(".annotorious-editor-text").val("");
            $(this).parents(".customTask").find(".annotorious-editor-text").show();
            $(this).parents(".customTask").find(".annotorious-editor-text").focus();
          }
        });
        //add event when  "fantasy" is selected
        $(this).find("form .tagtypefantasy").change(function(data) {
          var checked = data.srcElement.checked;
          if (checked) {
            $(this).parents(".customTask").find(".annotorious-editor-text").hide();
            $(this).parents(".customTask").find(".annotorious-editor-text").val("~~fantasy~~");
          }
        });

        //bind to show the save button if validation succeeds
        $(this).find(".annotorious-editor-text").keyup(function() {
          validateEditor($(this));
        });
        $(this).find("input").change(function() {
          validateEditor($(this));
        });
      });
    });

    anno.addHandler('onAnnotationCreated', function(annotation) {
      //flower name or I don't know explanantion are stored in the annotation text
      //also add the choice ("name", "unable", "fantasy" to the annotation)
      //get the image for which the annotation was created
      var img = $("img[src='" + annotation.src + "']");
      //get the value of the selected option
      annotation.type = img.parents(".customTask").find(".tagtypeselection input:checked").val();
      annotation.certainty = img.parents(".customTask").find("table.ratings input:checked").val();
      updateRectangleCount(annotation.src);
      resetEditor(annotation.src);
    });

    anno.addHandler('onAnnotationUpdated', function(annotation) {
      //flower name or I don't know explanantion are stored in the annotation text
      //also add the choice ("name", "unable", "fantasy" to the annotation)
      //get the image for which the annotation was created
      var img = $("img[src='" + annotation.src + "']");
      //get the value of the selected options
      annotation.type = img.parents(".customTask").find(".tagtypeselection input:checked").val();
      annotation.certainty = img.parents(".customTask").find("table.ratings input:checked").val();
      resetEditor(annotation.src);
    });

    anno.addHandler('onAnnotationRemoved', function(annotation) {
      updateRectangleCount(annotation.src);
      resetEditor(annotation.src);
    });
  });

  function validateEditor(elem) {
    //check if a type is selected
    var typeSelected = elem.parents(".customTask").find(".tagtypeselection input:checked").length;
    var certaintySelected = elem.parents(".customTask").find(".ratings input:checked").length;
    var textbox = elem.parents(".customTask").find(".annotorious-editor-text:visible");
    if (typeSelected === 1 && certaintySelected === 1 && (!textbox.length || textbox.val().length >= 4)) {
      elem.parents(".customTask").find(".annotorious-editor-button-save").show();
    } else {
      elem.parents(".customTask").find(".annotorious-editor-button-save").hide();
    }
  }

  function updateRectangleCount(image) {
    //get the right labels objects
    var img = $("img[src='" + image + "']");
    var nrRectangles = img.parents(".customTask").find(".nrTags");
    var count = anno.getAnnotations(image).length;
    nrRectangles.text(count);
  }

  /**
   * Creates the star rating. The starIndex is used to give the each set of ratings a unique name.
   */
  var starIndex = 1;

  function getStarRating(src) {
    var start = "<table class='ratings'><thead><tr><th></th><th class=''>1</th><th class=''>2</th><th class=''>3</th><th class=''>4</th><th class=''>5</th><th></th></tr></thead><tbody><tr><td>Uncertain</td>";
    var radios = "";
    for (var i = 1; i <= 5; i++) {
      radios += "<td class=''><input name='confidence" + starIndex + "' type='radio' value='" + i + "' class=''></td>";
    }
    var end = "<td>Certain</td></tr></tbody></table>";
    starIndex++;
    return start + radios + end;
  }

  //capture when the worker clicked the full-size image
  $(".fullsizeimage").click(function(e) {
    $(this).parents(".customTask").find(".fullsizeimageclicked").val(true);
  });


  //start timer logic for onfocus for the text field
  $("input[type='text'],textarea").focus(function(event) {
    //full unique name: job[field]
    var name = $(event.currentTarget).attr('name');
    timers[name] = new Date().getTime();
  });

  //stop timer logic for blur for the text field
  $("input[type='text'],textarea").blur(function(event) {
    //the unique name of the fiels job[field]
    var name = $(event.currentTarget).attr('name');
    //current value of the field
    var value = $(event.currentTarget).val();
    //calculate the ms 
    var ms = new Date().getTime() - timers[name];
    //split the name into job and field
    var job = name.split("[")[0];
    var field = name.split("[")[1].replace("]", "");
    //check if the timings info contains the job object
    if (!timings.hasOwnProperty(job)) {
      //create the property
      timings[job] = new Object();
    }
    //the job object exists, check if the timing array also exists
    if (timings[job][field] === undefined) {
      //create the array 
      timings[job][field] = new Array();
    }
    //the data to add to the timing array
    var data = {
      "ms": ms,
      "tag": value,
      "startTime": timers[name]
    };
    timings[job][field].push(data);
    //Stringify and set the timing info
    var t = JSON.stringify(timings);
    $(this).parents(".customTask").find(".tagtiming").val(t);
  });

  //logic for submitting a result
  $("input[type='submit']").click(function(e) {
    //if custom  validation fails, do not submit
    if (!validate()) {
      e.preventDefault();
    }

    //Store the timing information
    var endTime = new Date().getTime();
    var totalTime = endTime - startTime;
    $(".starttime").val(startTime);
    $(".endtime").val(endTime);
    $(".totaltime").val(totalTime);

    //store the annotations for each image
    $(".annotatable").each(function() {
      //get the annotations
      var an = anno.getAnnotations(this.src);
      var str_an = JSON.stringify(an);
      //find the right element to store it in
      var elem = $("img[src='" + this.src + "']").parents(".customTask").find(".annotations");
      elem.val(str_an);
    });
    return validate();
  });


  /**
   * Resets the editor for the specified image.
   * @param image is the URL
   */

  function resetEditor(image) {
    //pre-select the "name" selection
    $("img[src='" + image + "']").parents(".customTask").find(".tagtypeselection input[value='name']").click();
    //do not pre-select any certainty score
    $("img[src='" + image + "']").parents(".customTask").find(".ratings input:checked").prop("checked", false);
    //disable the save button
    var save = $("img[src='" + image + "']").parents(".customTask").find(".annotorious-editor-button-save");
    save.hide();
  }

/*
  * Show the validation message for the given field. Optional parameter to remove
  * current validation messages (default = true)
  */
  function showValidationMessage(field, message, removeOtherValidation) {
    //removeOtherValidation defaults to true;
    removeOtherValidation = (typeof removeOtherValidation === "undefined") ? true : removeOtherValidation;

    //find the cml_row the field belongs to
    var row = field.parents(".cml_row").first();

    //remove previous validation
    if (removeOtherValidation) {
      removeValidationMessage(field);
    }

    //create the outer div
    var outerDiv = $(document.createElement("div"));
    outerDiv.css("margin", "0px");
    outerDiv.css("position", "relative");
    outerDiv.css("overflow", "hidden");
    outerDiv.css("height", "41px");
    //create the inner div
    var innerDiv = $(document.createElement("div"));
    innerDiv.addClass("errorMessage");
    innerDiv.css("margin", "0px");
    innerDiv.css("overflow", "hidden");
    //create the text of the message
    var text = $(document.createElement("p")).append(message);
    //add the text to the inner div
    innerDiv.html(text);
    //add the innerdiv to the outer div
    outerDiv.append(innerDiv);
    //hide the div
    outerDiv.hide();
    //add the outer div to the DOM before the cml_row of the field
    outerDiv.insertBefore(row);
    //show the outer div with a smoots animation
    outerDiv.slideDown();
  }

/*
  * Find the cml_row this field belongs to and removes all validation messages present
  */
  function removeValidationMessage(field) {
    //find the cml_row the field belongs to
    var row = field.parents(".cml_row").first();
    //validation is the previous DOM element before the cml_row
    var potentialValidation = row.prev("div");
    //it should contain an element with class "errorMessage"
    var hasError = potentialValidation.find(".errorMessage");
    if (hasError.length > 0) {
      //hide the validation with a nice animation
      potentialValidation.slideUp();
      //remove the validation from the DOM
      potentialValidation.remove();
      //recurse this method to delete other existing validation for the field
      removeValidationMessage(field);
    }
  }

  /**
   * Validates all the tasks in the job
   */

  function validate() {
    var validates = true;
    var duplicateMessage = "Please enter different names in the fields";

    //loop over the tasks
    var tasks = $(".name1").parents(".customTask");
    tasks.each(function(index) {
      //get the values of the name fields
      var name1 = $(this).find(".name1");
      var name2 = $(this).find(".name2");
      var name3 = $(this).find(".name3");
      var n1 = name1.hasClass("has_default") ? "" : name1.val();
      var n2 = name2.hasClass("has_default") ? "" : name2.val();
      var n3 = name3.hasClass("has_default") ? "" : name3.val();

      //if name2 is not empty and equals name1
      if (n1.length > 0 && n2.length > 0 && n1 === n2) {
        //validation fails
        validates = false;
        //display a validation message
        showValidationMessage(name2, duplicateMessage);
      } else {
        removeValidationMessage(name2);
      }
      //if name3 is not empty and equals name1
      if (n1.length > 0 && n3.length > 0 && n1 === n3) {
        //validation fails
        validates = false;
        //display a validation message
        showValidationMessage(name3, duplicateMessage);
      } else {
        removeValidationMessage(name3);
      }

      //if name3 is not empty and equals name2
      if (n2.length > 0 && n3.length > 0 && n2 === n3) {
        //validation fails
        validates = false;
        //display a validation message
        showValidationMessage(name3, duplicateMessage);
      } else {
        removeValidationMessage(name3);
      }
    });

    //if validation fails, scroll upwards to the first failed field
    if (!validates) {
      $(".errorMessage:visible").first().parents(".border")[0].scrollIntoView();
    }

    return validates;
  }

  //adding low and high to the ratings
  $(".confidence tr td:first-child").text("Uncertain");
  $(".confidence tr td:last-child").text("Certain");
});
```

## Without bounding box </h3>       
<p align="center">
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/Images/WithoutBoundingBox/imageTaggingWithoutBoundingBox1.png' />
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/Images/WithoutBoundingBox/imageTaggingWithoutBoundingBox2.png' />
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/Images/WithoutBoundingBox/imageTaggingWithoutBoundingBox3.png' />
</p>

## Code
```html
<div class="content customTask">
  <cml:hidden name="totaltime"></cml:hidden>
  <cml:hidden name="tagtiming"></cml:hidden>
  <cml:hidden name="starttime"></cml:hidden>
  <cml:hidden name="endtime"></cml:hidden>
  <cml:hidden name="imageclicked" value="false"></cml:hidden>
  <cml:hidden name="contributors_browser" validates="user_agent"></cml:hidden>
  
  <div class="row">
    <div class="span5">
      <a id="imageLink" href="http://wolpics.com/wp-content/uploads/2014/03/New-Hand-Brush-Stroke-stretched-Oil-Painting-on-Canvas-Floral-Yulan-Flower.jpg" target="_blank" title="Click for larger version">
        <img src="http://wolpics.com/wp-content/uploads/2014/03/New-Hand-Brush-Stroke-stretched-Oil-Painting-on-Canvas-Floral-Yulan-Flower.jpg" method="resize" />
        <small>Click to enlarge</small>
      </a>
     
    </div>
    <div class="span5">
      <div class="border">
        <cml:text name="nrflowers" validates="required positiveInteger" label="How many flowers in total do you see in the image?*" default="Total number (integer) of flowers" gold="true"></cml:text>
      </div>
      <div class="border">
        <cml:text name="nrflowertypes" validates="required positiveInteger" label="How many different flower types do you see in the image?*" default="Number of different flower types" gold="true"></cml:text>
      </div>
      <cml:group only-if="!other">
      <div class="border">
      <cml:text name="name1" validates="required minLength:3" label="Flower type name 1*" default="Scientific or common name"></cml:text>
      <cml:ratings name="confidenceName1" label="Certainty*" validates="required" class="confidence">
        <cml:instructions>Choose how certain you are of the correctness of Flower name 1.</cml:instructions>
        <cml:rating value="1" label="1"></cml:rating>                                         
        <cml:rating value="2" label="2"></cml:rating>                                         
        <cml:rating value="3" label="3"></cml:rating>                                         
        <cml:rating value="4" label="4"></cml:rating>                                         
        <cml:rating value="5" label="5"></cml:rating>                                         
      </cml:ratings>
      </div>
      <div class="border">
        <cml:text name="name2" label="Flower type name 2" default="Scientific or common name" instructions="Enter another flower name if you can."></cml:text>
        <cml:ratings name="confidenceName2" label="Certainty*" validates="required" class="confidence" only-if="name2">
          <cml:instructions>Choose how certain you are of the correctness of Flower name 2.</cml:instructions>
          <cml:rating value="1" label="1"></cml:rating>                                         
          <cml:rating value="2" label="2"></cml:rating>                                         
          <cml:rating value="3" label="3"></cml:rating>                                         
          <cml:rating value="4" label="4"></cml:rating>                                         
          <cml:rating value="5" label="5"></cml:rating>                                           
        </cml:ratings>
      </div>
      <div class="border">
        <cml:text name="name3" label="Flower type name 3" default="Scientific or common name" instructions="Enter another flower name if you can."></cml:text>
        <cml:ratings name="confidenceName3" label="Certainty*" validates="required" class="confidence" only-if="name3">
          <cml:instructions>Choose how certain you are of the correctness of Flower name 3.</cml:instructions>
          <cml:rating value="1" label="1"></cml:rating>                                         
          <cml:rating value="2" label="2"></cml:rating>                                         
          <cml:rating value="3" label="3"></cml:rating>                                         
          <cml:rating value="4" label="4"></cml:rating>                                         
          <cml:rating value="5" label="5"></cml:rating>                                            
        </cml:ratings>
        </div>
        <div class="border">
          <cml:textarea name="references" label="References*" validates="required minLength:10" default="Specify here your strategy used, URLs, book titles, etc. to arrive at the answer."></cml:textarea>
        </div>
      </cml:group>
      
      <cml:checkboxes label="Or choose one of the following and provide an explanation:" name="other">
        <cml:checkbox label="The flower(s) in the image are not real (fantasy)." value="fantasy"></cml:checkbox>
        <cml:checkbox label="Unable to identify of name any flower in the image" value="unable"></cml:checkbox>
      </cml:checkboxes>

      <cml:group only-if="other:[fantasy]||other:[unable]">
        <div class="border">
          <cml:textarea name="unableComment" label="Explanation for 'unable'*" validates="required minLength:10" only-if="other:[unable]" default="Provide an explanation why you are unable to identify or name the flowers for this image."></cml:textarea>
          <cml:textarea name="fantasyComment" label="Explanation for 'fantasy'*" validates="required minLength:10" only-if="other:[fantasy]" default="Provide an explanation why you think the flowers on this image are not real."></cml:textarea>
        </div>
      </cml:group>
    </div>
  </div>
</div>
<div class="jobComments">
  <hr />
  <p>If you have comments, suggestions or critique regarding the job please add them here:</p>
  <cml:textarea name="jobcomments" label=""></cml:textarea>
</div>
```

```css
div.border
{
  border: 2px solid gray;
  padding: 0px 10px 0px 10px;
  border-radius: 15px;
  margin-bottom:5px;
}

div.border > .text
{
  margin-bottom:15px; 
}
div.border > .ratings
{
  margin-bottom:10px; 
}

.border .cml_row > input[type=text]
{
  max-width:100%; 
}

.jobComments
{
  text-align:left;
}
.jobComments
{
 width: 60%;
}

.example_images
{
  height: 200px;
}
.example_images div
{
  height: 100%;
  background-repeat: no-repeat;
  background-size: contain;
}
.example_image1
{
  background-image: url("http://wisserver.st.ewi.tudelft.nl/wude/images/example_image1.jpg");
}
.example_image2
{
  background-image: url("http://wisserver.st.ewi.tudelft.nl/wude/images/example_image2.jpg");
}
.example_image3
{
  background-image: url("http://wisserver.st.ewi.tudelft.nl/wude/images/example_image3.jpg");
}
.example_image4
{
  background-image: url("http://wisserver.st.ewi.tudelft.nl/wude/images/example_image4.jpg");
}
.example_image5
{
  background-image: url("http://wisserver.st.ewi.tudelft.nl/wude/images/example_image5.jpg");
}

#assignment-instructions
{
 text-align:justify; 
}
```

```js
require(['jquery-noconflict'], function(jQuery) {    
  //Ensure MooTools is where it must be
  Window.implement('$', function(el, nc){
    return document.id(el, nc, this.document);
  });
  var $ = window.jQuery;
  // Use `$` in here.
  
  //initialize variables
  var timers  = new Object();  
  var timings = new Object();
  var startTime = new Date().getTime();
  
  //logic to store when the image is clicked
  $("#imageLink").click(function(){
    $(this).parents(".content").find(".imageclicked").val("true");
  });  
  
  //start timer logic for onfocus for the text field
  $("input[type='text'],textarea").focus(function(event){
    //full unique name: job[field]
    var name = $(event.currentTarget).attr('name');   
    timers[name] = new Date().getTime();
  });
  
  //stop timer logic for blur for the text field
  $("input[type='text'],textarea").blur(function(event){
    //the unique name of the fiels job[field]
    var name = $(event.currentTarget).attr('name');
    //current value of the field
    var value =  $(event.currentTarget).val();    
    //calculate the ms 
    var ms = new Date().getTime() - timers[name];
    //split the name into job and field
    var job = name.split("[")[0];
    var field = name.split("[")[1].replace("]","");
    //check if the timings info contains the job object
    if(!timings.hasOwnProperty(job)){
      //create the property
      timings[job] = new Object();
    }
    //the job object exists, check if the timing array also exists
    if(timings[job][field] ===undefined){
      //create the array 
      timings[job][field] = new Array();
    }
    //the data to add to the timing array
    var data = {"ms":ms,"tag":value,"startTime":timers[name]};
    timings[job][field].push(data);
    //Stringify and set the timing info
    var t = JSON.stringify(timings);
    $(this).parents(".content").find(".tagtiming").val(t);
   });
  
  //logic for submitting a result
  $("input[type='submit']").click(function(e){
    //if custom  validation fails, do not submit
    if(!validate()){
      e.preventDefault(); 
    }
    
    var endTime = new Date().getTime();
    var totalTime = endTime - startTime;
    $(".starttime").val(startTime);
    $(".endtime").val(endTime);
    $(".totaltime").val(totalTime);
    
    return validate();
  });
  
  //logic for selecting an other checkbox to deselect the other
  $("input[type='checkbox'].other").click(function(){
    //get the two checkboxed and their checked status
    var unable = $(this).parents(".checkboxes").find("input[type='checkbox'][value='unable']");
    var unable_checked = unable.prop("checked");
    var fantasy= $(this).parents(".checkboxes").find("input[type='checkbox'][value='fantasy']");
    var fantasy_checked = fantasy.prop("checked");
    //get the current checked value of the clicked (label or checkbox) 
    var value = $(this).val();
   
    // if both values are checked
    if(unable_checked && fantasy_checked){
      console.log("unable_checked:"+unable_checked+", fantasy_checked:"+fantasy_checked+ ", selected:"+value);
      if(value === "fantasy"){
        //deselect both checkboxes
        $(this).parents(".checkboxes").find("input[type='checkbox']").prop("checked",false);
        unable.click();
        unable.click();
        fantasy.click();
      }
      if(value === "unable"){
        //deselect both checkboxes
        $(this).parents(".checkboxes").find("input[type='checkbox']").prop("checked",false);
        fantasy.click();
        fantasy.click();
        unable.click();
      }
    }
    //if one of the boxes is selected, scroll to top to view the fields again
    if(unable.prop("checked") || fantasy.prop("checked")){
      $(this).parents(".content")[0].scrollIntoView();
    } 
  });
  
  
  /*
  * Show the validation message for the given field. Optional parameter to remove
  * current validation messages (default = true)
  */
  function showValidationMessage(field, message, removeOtherValidation){
    //removeOtherValidation defaults to true;
    removeOtherValidation= (typeof removeOtherValidation=== "undefined") ? true : removeOtherValidation;

     //find the cml_row the field belongs to
    var row = field.parents(".cml_row").first();
    
    //remove previous validation
    if(removeOtherValidation){
      removeValidationMessage(field);
    } 

    //create the outer div
    var outerDiv = $(document.createElement("div"));
    outerDiv.css("margin","0px");
    outerDiv.css("position","relative");
    outerDiv.css("overflow","hidden");
    outerDiv.css("height","41px");
    //create the inner div
    var innerDiv = $(document.createElement("div"));
    innerDiv.addClass("errorMessage");
    innerDiv.css("margin","0px");
    innerDiv.css("overflow","hidden");
    //create the text of the message
    var text = $(document.createElement("p")).append(message);
    //add the text to the inner div
    innerDiv.html(text);
    //add the innerdiv to the outer div
    outerDiv.append(innerDiv);
    //hide the div
    outerDiv.hide();
    //add the outer div to the DOM before the cml_row of the field
    outerDiv.insertBefore(row);
    //show the outer div with a smoots animation
    outerDiv.slideDown();
  }
  
  /*
  * Find the cml_row this field belongs to and removes all validation messages present
  */
  function removeValidationMessage(field){
    //find the cml_row the field belongs to
    var row = field.parents(".cml_row").first();
    //validation is the previous DOM element before the cml_row
    var potentialValidation = row.prev("div");
    //it should contain an element with class "errorMessage"
    var hasError = potentialValidation.find(".errorMessage");
    if(hasError.length>0){
      //hide the validation with a nice animation
      potentialValidation.slideUp();
      //remove the validation from the DOM
      potentialValidation.remove();
      //recurse this method to delete other existing validation for the field
      removeValidationMessage(field);
    } 
  }
  
  /**
  * Validates all the tasks in the job
  */
  function validate(){
    var validates = true;
    var duplicateMessage = "Please enter different names in the fields";
    
    //loop over the tasks
    var tasks =  $(".name1").parents(".customTask");
    tasks.each(function(index){
      //get the values of the name fields
      var name1 = $(this).find(".name1");
      var name2 = $(this).find(".name2");
      var name3 = $(this).find(".name3");
      var n1 = name1.hasClass("has_default") ? "" : name1.val();
      var n2 = name2.hasClass("has_default") ? "" : name2.val();
      var n3 = name3.hasClass("has_default") ? "" : name3.val();
      
      //if name2 is not empty and equals name1
      if(n1.length >0 && n2.length >0 && n1===n2){    
        //validation fails
        validates = false;
        //display a validation message
        showValidationMessage(name2, duplicateMessage );
      }
      else{
        removeValidationMessage(name2);
      }
      //if name3 is not empty and equals name1
      if(n1.length >0 && n3.length >0 && n1===n3){    
        //validation fails
        validates = false;
        //display a validation message
        showValidationMessage(name3, duplicateMessage );
      }
      else{
        removeValidationMessage(name3);
      }
      
      //if name3 is not empty and equals name2
      if(n2.length >0 && n3.length >0 && n2===n3){    
        //validation fails
        validates = false;
        //display a validation message
        showValidationMessage(name3, duplicateMessage );
      }
      else{
        removeValidationMessage(name3); 
      }
    });     
    
    //if validation fails, scroll upwards to the first failed field
    if(!validates){
      $(".errorMessage:visible").first().parents(".border")[0].scrollIntoView();
    }
    
    return validates;
  }
  
  //adding low and high to the ratings
  $(".confidence tr td:first-child").text("Uncertain");
  $(".confidence tr td:last-child").text("Certain");
  
  //only show the comments of the last unit
  $(".jobComments").hide();
  $(".jobComments").last().show();
});
```

```js
require(['jquery-noconflict'], function(jQuery) {
    
  
  //Ensure MooTools is where it must be
  Window.implement('$', function(el, nc){
    return document.id(el, nc, this.document);
  });
  var $ = window.jQuery;
  var index = 0;
  var newLine = false;
  var otherChar = false;
  var consecutiveEnter = 0;
  var radio = [];
  var videoFragmentLenght = 30;//seconds
  var curVideoFragment = $("#videoFragment").attr('src');
  var timeVideoStart = -1;
  var eventcounter = 0; 
  var video_url = $("#videoSource").attr('src').split('/watch?v=')[1];
  var cur_video_time_left = videoFragmentLenght;
  var focusVideoTime = -1;
  var focusValue = '';
  
  $('input.eventlabel').attr("placeholder", "What are the keywords?");
  $('input.noevents_textfield').attr("placeholder", "Why is there nothing happening?");
  $('input.eventlabel').on( "blur", function(){
    var id = parseInt($(this).closest('tr').attr('id').replace('event',''));
    var videoTime = -1;
    if( timeVideoStart > -1 ){
      var videoFragmentDuration = Date.now()-timeVideoStart;
      if( videoFragmentDuration  > videoFragmentLenght*1000 ){//milliseconds
        videoFragmentDuration = videoFragmentLenght*1000;
      }
      videoTime = curVideoFragment*videoFragmentLenght*1000+videoFragmentDuration ; 
      
    } 
    $('.ev'+ id +'a').val(videoTime);
  });
  //Set focus to next textfield on enter press for the EVENT
  eventTypeTextFields = $('input.eventlabel');
  for(var i = 0; i<eventTypeTextFields.length; i++){    
    eventTypeTextFields[i].onkeydown=function(e){
        var keyValue = e.which;
        if (keyValue == "13") {
          e.preventDefault();
          $( "#add0" ).trigger( "click" );
          //$($($(this).closest('tr')).children()[1]).find('input').focus();      
        }
      };
  }
  //Remove focus to textfield on enter press for the EVENT TYPE
  eventTypeTextFields = $('.eventtype');
  for(var i = 1; i<eventTypeTextFields.length; i+=2){
      eventTypeTextFields[i].onkeydown=function(e){
        var keyValue = e.which;
        //On ENTER and TAB, go to next TYPE field
        if (keyValue == "13" || keyValue == "9") {
          e.preventDefault();
          var nextRowId = '#event'+(parseInt($(this).closest('tr').attr('id').replace('event',''))+1);
                      
          $($(nextRowId).children()[1]).find('input').focus();
          
          this.blur();
        }
      };
  }
  
  $('input.noevents_checkbox').change(function() {
    if($(this).is(":checked")) {
      if($('.noevents_textfield').hasClass('hidden')){//Hidenoevents textfield
        $('.noevents_textfield').removeClass('hidden');
      }            
    }
    else{
      if(!$('.noevents_textfield').hasClass('hidden')){//Hidenoevents textfield
        $('.noevents_textfield').addClass('hidden');
      }   
    }  
  });
  
  
  hiddenTimes = document.getElementsByClassName("times"); 
  confirmed = document.getElementsByClassName("confirmed"); 
  //confirmedevents = document.getElementsByClassName("confirmedevents validates-required confirmedevents validates");
  
  
  $(".input.videoplayed.validates-required.videoplayed.validates.validation-passed").attr('readonly',true);
  
  
    
$('body').on('click', 'input.radioopt', function() {
//  alert(radio[0].checked);
//  alert(radio.length);
  var allString = confirmed[0].value;
  var values = confirmed[0].value.split(' ### ');
  //alert(confirmed[0].value.split(' ### '));
  for (i = 0; i < values.length - 1; i ++) {
    var newSplit = values[i].split('---');
//    alert(newSplit[1]);
    if (radio[i * 2].checked && newSplit[1] == "confirm") {
    //   alert("1");
      confirmed[0].value = allString.replace(values[i], newSplit[0] + "---confirm");
    }
    else if (radio[i * 2].checked && newSplit[1] == "delete") {
    //  alert("2");
       confirmed[0].value = allString.replace(values[i], newSplit[0] + "---confirm");
    }
    else if (radio[i * 2 + 1].checked && newSplit[1] == "confirm") {
    //  alert("3");
      confirmed[0].value = allString.replace(values[i], newSplit[0] + "---delete");
    }
    else if (radio[i * 2 + 1].checked && newSplit[1] == "delete") {
    //    alert("4");
      confirmed[0].value = allString.replace(values[i], newSplit[0] + "---delete");
    }
  }
});
  //hide table row and remove text
  $('.remove').click(function() {
    var id = $(this).attr('id');
    id = id.replace('remove','');
    if(!$('#event'+id).hasClass('hidden')){
      $('#event'+id).addClass('hidden');
    }
  
    var children = $('#event' + id).find('.eventtext');
    $(children[1]).val('');
    $(children[3]).val('');   
    $('.ev' + id  + 'a').val("");
    eventcounter--;
    check_eventCounter();
  });
  
  // Show next event row
  $('#add0').click(function() {    
        
    var rows = $('#results tr');
    for(var i = rows.length-1; i >= 0; i--){
      var valid = false;
      var row = rows[i];
      var rowID = parseInt(row.id.replace('event',''))-1;
      var usable_row = false;
      //If first row reached 
      if(i == 0){
        //If it is unused
        if( $(row).hasClass('hidden')){
          valid = true;
        }
        else{
          alert('Only 30 events can be annotated per video.');
        }
      }
      else{   
        //if row is unused and next row is used
        if( $(row).hasClass('hidden') && !$(rows[i-1]).hasClass('hidden')){
          valid = true;
        }
      }
      if(valid){
        $(row).removeClass('hidden');
        $($(row).children()[0]).find('input').focus();
        eventcounter++;
        check_eventCounter();
        break;
      }
    }
  });
  
  //plays next fragment of the video
  $(".playNext").click(function(){
    hidePlayDivs();
    var start = 10*curVideoFragment;
    var end = start+videoFragmentLenght;
    
    // Set correct video settings
    $("#videoFrame").attr('src', "https://www.youtube.com/embed/"+video_url+"?autoplay=1&disablekb=1&controls=0&iv_load_policy=3&rel=0&showinfo=0&start="+start+"&end="+end);
    timeVideoStart = Date.now();
  // Show add event button
  if($('#add0').hasClass('hidden')){
        $('#add0').removeClass('hidden');
      }
      
    // Show buttons after "videoFragmentLenght" seconds      
    setTimeout(function() {
      showPlayDiv();
      //Show noevents textfield
    $('.videoplayed').val("done");
    $('.feedback').removeClass('hidden');
    }, videoFragmentLenght*1000+500);
  //Show noevents after half the video seconds if still no events entered
  setTimeout(function() {
     if(eventcounter == 0 && $('.noevents')[0].hasClass('hidden')){
        $('.noevents')[0].removeClass('hidden');
      }
    }, videoFragmentLenght*1000/2); 
      //Update video duration counter 
    videoCounterInterval = setInterval(function () {
      cur_video_time_left--; 
      var timetoshow = secondsToMinutes(cur_video_time_left);
      $('.videoCounter').html(timetoshow )
        }, 1000); 
     // Stop interval
    setTimeout(function() {
      cur_video_time_left = videoFragmentLenght; 
      window.clearInterval(videoCounterInterval )
        },videoFragmentLenght*1000+500);     
  });
  
  //replays previous fragment of the video
  $(".playPrev").click(function(){
    hidePlayDivs();     
    var start = 10*curVideoFragment;
    var end = start+videoFragmentLenght;  
    
    // Set correct video settings 
    $("#videoFrame").attr('src', "https://www.youtube.com/embed/"+video_url+"?autoplay=1&disablekb=1&controls=0&iv_load_policy=3&rel=0&showinfo=0&start="+start+"&end="+end);
    timeVideoStart = Date.now();
    // Show buttons after "videoFragmentLenght" seconds
    setTimeout(function() {
      showPlayDiv();
    }, videoFragmentLenght*1000+500)
      
    //Update video duration counter 
    videoCounterInterval = setInterval(function () {
      cur_video_time_left--;
      var timetoshow = secondsToMinutes(cur_video_time_left);
      $('.videoCounter').html(timetoshow )
        }, 1000); 
    //Stop interval
    setTimeout(function() {
      cur_video_time_left = videoFragmentLenght; 
      window.clearInterval(videoCounterInterval )
        },videoFragmentLenght*1000+500);
  });
  
  function hidePlayDivs(){//hides play buttons and text, shows video
    if(!$("#followupPlay").hasClass('hidden')){
      $("#followupPlay").addClass('hidden');
    }
    if(!$("#initialPlay").hasClass('hidden')){
      $("#initialPlay").addClass('hidden');
    }     
    if($("#videoFrame").hasClass('hidden')){
      $("#videoFrame").removeClass('hidden')
    } 
  }
  
  function showPlayDiv(){//shows play buttons and text, hides video
    if(!$("#videoFrame").hasClass('hidden')){
      $("#videoFrame").addClass('hidden')
    } 
    if($("#followupPlay").hasClass('hidden')){
      $("#followupPlay").removeClass('hidden');
    }    
  }
  
  function secondsToMinutes(seconds){
    minutes = String(Math.floor(seconds/60));
    seconds = String(seconds%60);
    if(minutes.length == 1){
      minutes = '0'+minutes;
    }
    if(seconds.length == 1){
      seconds = '0'+seconds; 
    }
    return minutes+':'+seconds;
  }
  
  function fillnewrow(event, videoTime){
    var table = $('#results');
    var rows = $('#results tr');
    for(var i = rows.length-1; i >= 0; i--){
      var rowtofill = false;
      var rowEventText = $(rows[i]).find('.eventtext')[0].value;
      if( i == 0 ){//reached first row and its unused
        if( rowEventText.length == 0 ){//its unused
          rowtofill = true;
        }
      }
      else{        
        var nextrowEventText = $(rows[i-1]).find('.eventtext')[0].value;
        if(rowEventText.length == 0 && nextrowEventText.length > 0){//if row is unused and next row is used
          rowtofill = true;
        }
      }
      if(rowtofill){
        row = rows[i];
        if($(row).hasClass('hidden')){//show row if its hidden
          $(row).removeClass('hidden');          
        }
        $(row).find('.eventtext')[0].value = event;//fill event text   
        $('.ev'+ i +'label').val(event);
        $('.ev'+ i +'a').val(videoTime);
        if(eventcounter > 0){//if some events annotated
          if(!$('.noevents')[0].hasClass('hidden')){//Hidenoevents textfield
            $('.noevents')[0].addClass('hidden');
           }
          if($('.yesevents').hasClass('hidden')){//Show eventcounter textfield
            $('.yesevents').removeClass('hidden');
          }
        }
        break;
      }
    }
    
  }
  function check_eventCounter(){
    console.log('gothere eventcounter '+ eventcounter );
    if(eventcounter > 0){//if no events annotated
          if(!$('.noevents')[0].hasClass('hidden')){//Hidenoevents textfield
            $('.noevents')[0].addClass('hidden');
          }
          if($('.yesevents').hasClass('hidden')){//Show eventcounter textfield
            $('.yesevents').removeClass('hidden');
          }
          $('#add0').html("<i class='icon-plus icon-white plusIcon'></i> Add more keywords");
        }
    else if(eventcounter == 0){
      //Show noevents textfield
      if($('.noevents')[0].hasClass('hidden')){
      $('.noevents')[0].removeClass('hidden');
      }
      //Hide eventcounter textfield
      if(!$('.yesevents').hasClass('hidden')){
        $('.yesevents').addClass('hidden');
        $('.yesevents').val("")
      }
      $('#add0').html("<i class='icon-plus icon-white plusIcon'></i> Add keywords");
    }
  }
  
  
});
```