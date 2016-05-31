In this template the goal is to provide vesicle annotations in images.

## Annotation setting
The workers are given an image that has a high chance of depicting vesicles. They are asked to identify all the vesicles that appear by surrounding vesicles with boxes or by clicking vesicles forming dots on each vesicle, and to fill in the total number of vesicles and answer some questions about the quality of the annotation and the quality of the image. 

## Result Vector
The answers as given by the crowd are stored in a vector which captures each annotation of an image as follows: 

location (Location of the vesicles): <BR/>
[clustered, tip, fog, sideNucleus, ringAroundNucleus, black, noneOfThese, noImage, dontKnow]

markingDescription (Quality of the markings): <BR/>
[allVesicles, mixed, noCells, other]

qualityDescription (Quality of the image): <BR/>
[good, medium, poor, blankImage, noImage]

## Screenshot
<p align="center">
<img src='https://github.com/CrowdTruth/BioCrowd/blob/master/public/img/templates/VesicleLocatingTemplateExample.png' />
</p>

## Code
Template in API seeder: 
```php
$this->createTemplate([
	"_id" => "template/drdetective/4",
	"cml" => "{{url}}",
	"format" => "text",
	"css" => "",
	"js" => "",
	"version" => 0,
	"type" => "Vesicle locating Template",
	"game_type" => "VesEx",
	"tag" => "Vesicle Adventure",
	"instructions" => ""
		.'<p>You are given 3 microscopic images of one or more human cells. You will be identifying the vesicles in the images. Don\'t worry, it\'s easier than you think. Take a look at these examples. <button id="openExamplesButton" class="openExamples" style="margin-top: 50px; margin-bottom:50px;">Show detailed instructions</button></p>'
		.'',
	"examples" => ""
		.'<div style="background-color:#6495ed; padding: 0px 20px 10px 20px;">'
		.'<div style="font-size: 20pt; color:#000;">Examples:</div>'
		.'</p>'
		.'<div style="background-color:#FFF; border:1px solid #000; padding:10px;">'
		.'<div style="border:1px solid #000;">Arrows point to the area the example is classifying. A few of the larger nuclei have been marked with a <i>star</i> to help identify them. <br>
				<font color="#0906C5"><b>Example A</b></font>. Vesicles at the <i>tip</i> of the cell. <br>
				<font color="#0906C5"><b>Example B</b></font>. Vesicles fairly <i>evenly</i> diffused throughout the cell (think of a mist or fog)<br>
				<font color="#0906C5"><b>Example C</b></font>. Vesicles on <i>one</i> side of the nucleus. <br>
				<font color="#0906C5"><b>Example D</b></font>. Vesicles in <i>clusters</i>(clumps of small dots stuck together). <br>
				<font color="#0906C5"><b>Example E</b></font>. Vesicles in a <i>ring</i> around the nucleus. <br>
				</div>'
		.'<img width="100%" src="img/Vesicle_Locating_Mixed.png">'
		.'</div>'
		.'</div>'
		.'',
	"steps" => ""
		.'<div style="font-size: 20pt; color:#000;">Vesicle identification steps</div>'
		.'<p>Step 1: First, take a look at the image and click on the icon which best describes the behavior of the vesicles.</p>'
		.'<ul>'
		.'<li>Vesicles can be seen as tiny dots present throughout (a part of) the cell.</li>'
		.'<li>Vesicles can be seen as larger "clumps" of color, varying in size.</li>'
		.'<li>Different vesicles can exhibit different behavior we will call trends.</li>'
		.'<li>Some images will have vesicles with different fluorescent colors.</li>'
		.'<li>Refer to the rest of the image for correct identification of the cells and to be sure of not taking background spots as vesicles.</li>'
		.'</ul>'
		.'<p>Step 2: Choose the option from the given list which best describes your vesicle location classification.</p>'
		.'<p>Step 3: Click the button which best describes the given image quality. </p>'
		.'',
	"extraInfo" => [
		"label" => "Click on the icon below which best describes the VESICLE location",
		"label1" => "Side Nucleus",
		"label2" => "Ring around Nucleus",
		"label3" => "My selection applies to all the vesicles in this image",
		"label4" => "One or more cells in this image contained vesicles which behaved differently than my selection",
		"label5" => "No cell visible",
		"step1" => "Take a look at the image and click on the icon which best describes the behavior of the vesicles",
		"step2" => "Choose the option from the given list which best describes your vesicle location classification.",
		"step3" => "Click the button which best describes the given image quality. "
	],
	"platform" => "DrDetectiveGamingPlatform",
	"user_id" => "carlosm",
	"level" => 1,
	"score" => 10
]);
```
View in BioCrowd /app/views folder:
```php
@extends('baseGameView')

@section('extraheaders')
<link href="css/vesEx.css" rel="stylesheet">
<script type="text/javascript">
function formExtention(){
	if(annotationForm.distributed.checked == true){
		document.getElementById("hiddenQuestions").style.display = "none";
		//set the two checkboxes to unchecked again
		document.getElementById("tip").checked = false;
		document.getElementById("nucleus").checked = false;
	} else {
		document.getElementById("hiddenQuestions").style.display = "block";
	}
}

function setFormItem(value){
	//set the value of the hidden form item "location"
	document.getElementById("location").value = value;
	
	//set the submitbutton to enabled
	document.getElementById("disabledSubmitButtonVesEx").disabled = false;

	//only send the location to the database if it was changed. 
	if(locationWasChanged){
		var input = $('#location').attr('value');
		var attribute = 'location';
		updateDB(attribute, input);
	}

	//set the border color of all children to white
	var childrenArray = document.getElementById("vesicleClassificationButtonsList").children;
	for(var	i=0; i<childrenArray.length; i++){
		childrenArray[i].style.border = "1px solid #17ad4b";
	}

	//set the border of the clicked item to blue
	document.getElementById(value).style.border = "1px solid #369";
}

/**
 * Update annotation count and enable/disable submit button accordingly -- at least
 * one annotation must be made (or the no-annotation check box must be clicked).
 */
function updateDisabledSubmitButtonVesEx() {
	if((annotationForm.noCells.checked == false) && 
		(annotationForm.noImage.checked == false) && 
		(annotationForm.blankImage.checked == false) &&
		(annotationForm.other.checked == false) &&
		(document.getElementById("location").value == "")) {
		//If the "noCells" checkbox, the "noImgae" checkbox, the "blankImage" checkbox and the "other" checkbox are unchecked, disable the submit button
		document.getElementById("disabledSubmitButtonVesEx").disabled = true;
		return false;
	} else {
		document.getElementById("disabledSubmitButtonVesEx").disabled = false;
		return false;
	}
}

/**
* Expand the TextArea for "Other" in the annotationform
*/
function expandOtherTextArea() {
	if(annotationForm.other.checked == false){
		document.getElementById("hiddenOtherExpand").style.display = "none";
		document.getElementById('otherExpand').value = "";
		otherExpandWasChanged = true;
		var input = $("#otherExpand").val();
		var attribute = 'otherExpand';
		updateDB(attribute, input);
	} else {
		document.getElementById("hiddenOtherExpand").style.display = "block";
	}
}

$(document).ready(function(){
	document.getElementById("disabledSubmitButtonVesEx").disabled = true;
});

window.onload = function() {
	//when loading, tell the css what the location value is and calculate the progress percentage. 
	//If the page reloads in Firefox this is needed. 
	setFormItem(document.getElementById("location").value);
	calculateProgressPercentage();
};

</script>

	<script type="text/javascript">
		//On window size < 480, set the ribbon logo div behind the ribbon button div, so it borders on the lower section properly.
		$(window).resize(function() {
			var width = (window.innerWidth > 0) ? window.innerWidth : screen.width;
			if (width <= 480) {
				$("#ribbon").each(function() {
					var detach = $(this).find("#ribimg").detach();
					$(detach).insertAfter($(this).find("#ribbutton"));
				})
			} else if (width > 480) {
				$("#ribbon").each(function() {
					var detach = $(this).find("#ribbutton").detach();
					$(detach).insertAfter($(this).find("#ribimg"));
				})
			}
		});
	
		//Reset logo div in front of button on larger size.
		$(document).ready(function() {
			var width = (window.innerWidth > 0) ? window.innerWidth : screen.width;
			if (width <= 480) {
				$("#ribbon").each(function() {
					var detach = $(this).find("#ribimg").detach();
					$(detach).insertAfter($(this).find("#ribbutton"));
				})
			} else if (width > 480) {
				$("#ribbon").each(function() {
					var detach = $(this).find("#ribbutton").detach();
					$(detach).insertAfter($(this).find("#ribimg"));
				})
			}
		});
	</script>
	
	<script>
	//hides all the question divs, and shows the currently active one 
	//hides the buttons for back to marking and back to previous question
	//hides the completed game screen div
	$(document).ready(function() {
		$('.question').hide();
		$('.question_active').show();
		$('.goPreviousQuestion').css('visibility','hidden');
		$('.goFinish').hide();
		$('#completed_game_container').hide();
		$('#completed_game_popup').hide();
		$('.examplePopup').hide();
		
		$(".markingDescription").change(function() {
		    var input = $('.markingDescription:checked').attr('value');
		    var attribute = 'markingDescription';
		    updateDB(attribute, input);
		});

		$("#otherExpand").keyup(function() {
			otherExpandWasChanged = true;
		    var input = $(this).val();
		    var attribute = 'otherExpand';
		    updateDB(attribute, input);
		});

		$(".qualityDescription").change(function() {
		    var input = $('.qualityDescription:checked').attr('value');
		    var attribute = 'qualityDescription';
		    updateDB(attribute, input);
		});

		$("#comment").keyup(function() {
			commentWasChanged = true;
		    var input = $(this).val();
		    var attribute = 'comment';
		    updateDB(attribute, input);
		});

		var consecutiveGame = "<?php echo Session::get('consecutiveGame');?>";
		var flag = "<?php echo Session::get('flag');?>";
		
		if(consecutiveGame == "consecutiveGame"){
			$('#dropdown_container').hide();
			$('#completed_game_popup').show();
		} else {
			$('#completed_game_popup').hide();
			//Make a new judgement with flag incomplete to start the timer
			otherExpandWasChanged = false;
			commentWasChanged = false;
			updateDB(null, null);
		}

		$( window ).load(function() {
			if(flag == "skipped"){	    	
		    	$('#dropdown_container').slideDown(500);
		    	$('.startgame').hide();
				$('#ribbon').css({
					"height" : "200px",
				});
				$('html, body').animate({
	                scrollTop: $("#ribbon").height()+$("#banner").height()
	            },2000);
				if($window.width() > 508){
					$('#logic_container').height($('#game_container').height());
				}
			}
		});

		//add function to open and close the examples popup
		$('.openExamples').on({
			'click' : function() {
				if ($('.examplePopup').is(":visible")) {
					$('.examplePopup').hide();
					$('.openExamples').text('Show detailed instructions');
				} else {
					$('.examplePopup').show();
					$('.openExamples').text('Hide detailed instructions');
				}
			}
		});

		//add function to next question button to hide current question div and show next question div
		$('.goNextQuestion').on({
			'click' : function() {
				$('.question_active').hide().removeClass(function() {

					if ($(this).is("#question3")) {
						$(this).next().addClass('question_active').show();
						$('.goNextQuestion').css('visibility', 'hidden');
						$('.goFinish').show();
						return 'question_active';
					} else {
						$(this).next().addClass('question_active').show();
						$('.goPreviousQuestion').css('visibility','visible');
						return 'question_active';
					}
				})
			}
		})

		//add function to previous question button to hide current question div and show previous question div
		$('.goPreviousQuestion').on({
			'click' : function() {
				$('.question_active').hide().removeClass(function() {
					if ($(this).is("#question2")) {
						$('#question1').addClass('question_active').show();
						$('.goPreviousQuestion').css('visibility','hidden');
						return 'question_active';
					} else if ($(this).is("#question4")) {
						$('#question3').addClass('question_active').show();
						$('.goNextQuestion').css('visibility', 'visible');
						$('.goFinish').hide();
						return 'question_active';
					} else {
						if ($(this).prev().hasClass('question')) {
							$(this).prev().addClass('question_active').show();
							return 'question_active';
						}
					}
				})
			}
		})
		
		//add function to remove the game recap and start the game again	
		$('.goPlayAgain').on({
			'click' : function() {	
				$('#question1').addClass('question_active').show();
				$('#dropdown_container').show();
				$('#completed_game_container').hide();
				$('#completed_game_popup').hide();	
				//Make a new judgement with flag incomplete to start the timer
				otherExpandWasChanged = false;
				commentWasChanged = false;
				updateDB(null, null);
			}
		});
	})
</script>
	
	<script>
		function calculateProgressPercentage(){
			var totalAmountOfQuestions = 4;
			var calculateAnsweredFormItems = this.calculateAnsweredFormItems();
			document.getElementById("vesExProgressBar").innerHTML = Math.round(((calculateAnsweredFormItems.length/totalAmountOfQuestions)*100))+'\%';
			document.getElementById("vesExProgressBar").style.width = ((calculateAnsweredFormItems.length/totalAmountOfQuestions)*100)+'\%';
		}
		
		function calculateAnsweredFormItems() {
			var calculatedAnswerArray = new Array();
			var test = document.getElementById("location").value;
			if(document.getElementById("location").value != '' || document.getElementById("noCells").checked){
				calculatedAnswerArray.push(1);
			}

			var markingDescriptionCheckBoxes = document.getElementsByClassName('markingDescription');

			for (var i = 0; i < markingDescriptionCheckBoxes.length; i++) {
				if(markingDescriptionCheckBoxes[i].checked){
					calculatedAnswerArray.push(2);
				}        
			}

			var qualityCheckBoxes = document.getElementsByClassName('qualityDescription');

			for (var i = 0; i < qualityCheckBoxes.length; i++) {
				if(qualityCheckBoxes[i].checked){
					calculatedAnswerArray.push(3);
				}        
			}

			if(document.getElementById("comment").value != ""){
				calculatedAnswerArray.push(4);
			}
			
			return calculatedAnswerArray;
		}
	</script>
	
	<script>
		//hide current question div and show first required empty question form div
		function putUnansweredQuestionOnTop() {
			var totalAmountOfQuestions = 5;
			var calculateAnsweredFormItems = this.calculateAnsweredFormItems();
			for(var i = 2; i <= totalAmountOfQuestions; i++) {
				var itsInThere = calculateAnsweredFormItems.indexOf(i);
				if (itsInThere == -1){
					$('.question_active').hide().removeClass("question_active");
					$('#question'+i).addClass('question_active').show();
					if(i != totalAmountOfQuestions) {
						$('.goNextQuestion').css('visibility', 'visible');
						$('.goFinish').hide();
					}
					return;
				}
			}
		}
	</script>
	
	<script>
		function showDrawnList1(){
			$('.ct_object_list').css("cssText", "display: inline-block !important;");
			$('#showDrawnList').css("cssText", "display: none !important;");
			$('#hideDrawnList').css("cssText", "display: inline-block !important;");
		}
	
		function hideDrawnList1(){
			$('.ct_object_list').css("cssText", "display: none !important;");
			$('#showDrawnList').css("cssText", "display: inline-block !important;");
			$('#hideDrawnList').css("cssText", "display: none !important;");
		}
	</script>
	
	<script>
	function makeQuestionsNonRequired(){
		var markingDescriptionElements = document.getElementsByClassName("markingDescription");
		for(var i = 0; i < markingDescriptionElements.length; i++){
			markingDescriptionElements[i].required = false;
		}
		
		var qualityDescriptionElements = document.getElementsByClassName("qualityDescription");
		for(var i = 0; i < qualityDescriptionElements.length; i++){
			qualityDescriptionElements[i].required = false;
		}
	}
	</script>
	
	<script>
	function flagThisTask(){
		document.getElementById("flag").value="skipped";
	}
	</script>
	
	<script>
	function updateDB(attribute, input){
		var gameId = "<?php echo $gameId?>";
		var taskId = "<?php echo $taskId?>";
		var campaignIdArray = "<?php if(isset($campaignIdArray)) { echo implode(",", $campaignIdArray); } ?>";
		$.ajax({   
			type: 'POST', 
			url: 'submitGame', 
			data: 'flag=incomplete&gameId='+gameId+'&taskId='+taskId+'&campaignIdArray='+campaignIdArray+'&'+attribute+'='+input+'&otherExpandWasChanged='+otherExpandWasChanged+'&commentWasChanged='+commentWasChanged
		});
	}
	</script>
	
	<script>
	$(document).ready(function() {
		locationWasChanged = false;
		otherExpandWasChanged = false;
		commentWasChanged = false;
		//set the variables of the radio boxes
		var markingDescription = "<?php echo $markingDescription;?>";
		if(document.getElementById(markingDescription)){
			document.getElementById(markingDescription).checked = true;
		}
		if(annotationForm.other.checked == true){
			document.getElementById("hiddenOtherExpand").style.display = "block";
		}
		var qualityDescription = "<?php echo $qualityDescription;?>";
		if(document.getElementById(qualityDescription)){
			document.getElementById(qualityDescription).checked = true;
		}
	});
	</script>
	
	<script>
	function setLocationWasChangedToTrue(){
		locationWasChanged = true;
	}
	</script>
	
@stop

@section('gameForm')
@if (Session::has('consecutiveGame'))
		<?php Session::get('consecutiveGame') ?>
@endif
<div class="section group" id="dropdown_container">
	<div class="col span_8_of_8">
		<div class="section group" id="progress_container">
			<div class="col span_8_of_8">
				<div id="game_progress">
					<div class="bar" id="vesExProgressBar" style="width: 0%;">0%</div>						
				</div>
			</div>		
		</div>
		<div class="section group" id="game_container">
			<div class="col span_5_of_8" id="question_container">
				<form action="">
					<table>
						<tr>
							<td style="width:1%;"><button type="button" style="width: auto;" id="previousQuestionButton" class="bioCrowdButton goPreviousQuestion"><</button></td>
							<td>
								<div id="question1" class="question question_active" style="display:inline-block;">
									<div class="textblock">
										<H1>Step 1: <img src="img/glyphs/image_questionmark-02.png" width="30px" title="{{$responseLabel[6]}}"><br>
										Classify this picture</H1>
										<span>{{$responseLabel[0]}}</span>
									</div>
									<BR>
									<div class='vesicleClassificationButtons'>
										<ul id='vesicleClassificationButtonsList'> <!-- TO DO: make the images vertical align bottom, so the BRs are no longer necessary -->
											<li width='88px' id='clustered' onmousedown='setLocationWasChangedToTrue(), setFormItem("clustered"), calculateProgressPercentage()'>Clustered<BR/><img id="clustered img" style='bottom: 5px; padding:5px' src='img/VesExButtonIcons/VesClusterIcon.jpg'></li>
											<li width='88px' id='tip' onmousedown='setLocationWasChangedToTrue(), setFormItem("tip"), calculateProgressPercentage()'>Tip<BR/><img id="tip img" style='padding:5px' src='img/VesExButtonIcons/VesTipIcon.jpg'></li>
											<li width='88px' id='fog' onmousedown='setLocationWasChangedToTrue(), setFormItem("fog"), calculateProgressPercentage()'>Fog<BR/><img id="fog img" style='padding:5px' src='img/VesExButtonIcons/VesFogIcon.jpg'></li>
											<li width='88px' id='sideNucleus' onmousedown='setLocationWasChangedToTrue(), setFormItem("sideNucleus"), calculateProgressPercentage()'>{{$responseLabel[1]}}<BR/><img id="sideNucleus img" style='padding:5px' src='img/VesExButtonIcons/VesSideNucleusIcon.jpg'></li>
											<li width='88px' id='ringAroundNucleus' onmousedown='setLocationWasChangedToTrue(), setFormItem("ringAroundNucleus"), calculateProgressPercentage()'>{{$responseLabel[2]}}<BR/><img id="ringAroundNucleus img" style='padding:5px' src='img/VesExButtonIcons/VesRingIcon.jpg'></li>
											<li width='88px' id='black' onmousedown='setLocationWasChangedToTrue(), setFormItem("black"), calculateProgressPercentage()'>Black<BR/><img id="black img" style='padding:5px' src='img/VesExButtonIcons/Black.jpg'></li>
											<li width='88px' id='noneOfThese' onmousedown='setLocationWasChangedToTrue(), setFormItem("noneOfThese"), calculateProgressPercentage()'>None of these<BR/><img id="noneOfThese img" style='padding:5px' src='img/VesExButtonIcons/NoneOfThese.jpg'></li>
											<li width='88px' id='noImage' onmousedown='setLocationWasChangedToTrue(), setFormItem("noImage"), calculateProgressPercentage()'>No image<BR/><img id="noImage img" style='padding:5px' src='img/VesExButtonIcons/NoImage.jpg'></li>
											<li width='88px' id='dontKnow' onmousedown='setLocationWasChangedToTrue(), setFormItem("dontKnow"), calculateProgressPercentage()'>I don't know<BR/><img id="dontKnow img" style='padding:5px' src='img/VesExButtonIcons/DontKnow.jpg'></li>
										</ul>
								    </div>
									<div style="display:none;">
										{{ Form::hidden('gameId', $gameId) }}
										{{ Form::hidden('taskId', $taskId) }}
										{{ Form::hidden('location', $location, ['id' => 'location']) }}
										{{ Form::hidden('flag', '', [ 'id' => 'flag' ] ) }}
									</div>
								</div>
								<div id="question2" class="question" >
									<div class="textblock">
										<H1>Step 2: <img src="img/glyphs/image_questionmark-02.png" width="30px" title="{{$responseLabel[7]}}"></H1>
										<div>Please select all which apply to your selection from STEP 1.</div>
										{{ Form::radio('markingDescription', 'allVesicles', false, ['id' => 'allVesicles', 'class' => 'markingDescription', 'onClick' => 'expandOtherTextArea(), updateDisabledSubmitButtonVesEx(), calculateProgressPercentage();', 'required'=>'required' ]) }}
										{{ Form::label('allVesicles', $responseLabel[3]) }}<BR/>
										{{ Form::radio('markingDescription', 'mixed', false, ['id' => 'mixed', 'class' => 'markingDescription', 'onClick' => 'expandOtherTextArea(), updateDisabledSubmitButtonVesEx(), calculateProgressPercentage();', 'required'=>'required' ]) }}
										{{ Form::label('mixed', $responseLabel[4]) }}<BR/>
										{{ Form::radio('markingDescription', 'noCells', false, ['id' => 'noCells', 'class' => 'markingDescription', 'onClick' => 'expandOtherTextArea(), updateDisabledSubmitButtonVesEx(), calculateProgressPercentage();', 'required'=>'required' ]) }}
										{{ Form::label('noCells', $responseLabel[5]) }}<BR/>
										{{ Form::radio('markingDescription', 'other', false, [ 'id' => 'other', 'class' => 'markingDescription', 'onClick' => 'expandOtherTextArea(), updateDisabledSubmitButtonVesEx(), calculateProgressPercentage();', 'required'=>'required' ]) }}
										{{ Form::label('other', 'Other') }}<BR/>
										<div id="hiddenOtherExpand" style="display: none">
											<BR/>
											{{ Form::label('otherExpand', 'Please expand on your choice of OTHER') }}<BR/>
											{{ Form::textarea('otherExpand', $otherExpand) }}
										</div>
									</div>
								</div>
								<div id="question3" class="question">
									<div class="textblock">
										<H1>Step 3: <img src="img/glyphs/image_questionmark-02.png" width="30px" title="{{$responseLabel[8]}}"><br>
										What best describes the image sharpness quality</H1>
										<div>Image Sharpness</div>
										{{ Form::radio('qualityDescription', 'good', false, ['id' => 'good', 'class' => 'qualityDescription', 'onClick' => 'updateDisabledSubmitButtonVesEx(), calculateProgressPercentage()', 'required'=>'required' ]) }}
										{{ Form::label('good', 'Good') }} <BR/>
										{{ Form::radio('qualityDescription', 'medium', false, ['id' => 'medium', 'class' => 'qualityDescription', 'onClick' => 'updateDisabledSubmitButtonVesEx(), calculateProgressPercentage()', 'required'=>'required' ]) }}
										{{ Form::label('medium', 'Medium') }} <BR/>
										{{ Form::radio('qualityDescription', 'poor', false, ['id' => 'poor', 'class' => 'qualityDescription', 'onClick' => 'updateDisabledSubmitButtonVesEx(), calculateProgressPercentage()', 'required'=>'required' ]) }}
										{{ Form::label('poor', 'Poor') }} <BR/>
										{{ Form::radio('qualityDescription', 'blankImage', false, ['id' => 'blankImage', 'class' => 'qualityDescription', 'onClick' => 'updateDisabledSubmitButtonVesEx(), calculateProgressPercentage()', 'required'=>'required' ]) }}
										{{ Form::label('blankImage', 'Blank (Black) Image') }}<BR/>
										{{ Form::radio('qualityDescription', 'noImage', false, ['id' => 'noImage', 'class' => 'qualityDescription', 'onClick' => 'updateDisabledSubmitButtonVesEx(), calculateProgressPercentage()', 'required'=>'required' ]) }}
										{{ Form::label('noImage', 'No Image') }}
									</div>						
								</div>
								<div id="question4" class="question">
									<div class="textblock">
										<H1>Would you like to make any comments on this image? [Optional]</H1>
										<div id="commentForm">
											{{ Form::label('comment', 'Thank you for providing relevant information. Please make your comments here:') }}<BR/>
											{{ Form::textarea('comment', $comment, ['placeholder' => 'Please enter your comments here.', 'onkeypress' => 'calculateProgressPercentage()']) }}
										</div>
										{{ Form::submit('Finish', ['id' => 'disabledSubmitButtonVesEx', 'class' => 'goFinish', 'onClick' => 'putUnansweredQuestionOnTop()']) }}
									</div>
								</div>
							</td>
							<td style="width:1%;"><button type="button" style="width: auto;" id="MovingNextQuestionButtonSmallScreen" class="bioCrowdButton goNextQuestion">></button></td>
						</tr>
					</table>				
			</div>
			<div class="col span_3_of_8" id="logic_container" align="center">
				<table style="height:100%;">
					<tr>
						<td>
							<img id="annotatableImage" src="{{ $image }}" width="100%" />
						</td>
						<td style="width:1%;"><button type="button" style="width: auto;" id="MovingNextQuestionButtonBigScreen" class="bioCrowdButton goNextQuestion">></button></td>
					</tr>
				</table>
			</div>
			<div class="col span_8_of_8">
				<div style="float:right;" id="skipImageDiv">Want to skip this image?&nbsp;&nbsp;
					{{ Form::submit('Skip image', ['id' => 'skipImageButton','class' => 'goNextImage bioCrowdButton', 'onClick' => 'makeQuestionsNonRequired(), flagThisTask()', 'title' => 'Want to skip this image? Click here for the next one']) }}</div>
				</div>
				</form>
			</div>
		</div>
		<div class="section group" id="completed_game_container">
		</div>

	</div>

</div>

<div id="completed_game_popup" align="center">
	<div>
		<table id="table_completed_game_text" style=" margin: 25px; padding: 10px; border: 1px solid #b5b7bb; border-radius: 12px;">
			<tr>
				<td colspan="3"><span style="color: #89c33f; font-size: 48px; font-family: 'Lubalin for IBM'; font-weight: 600;">Congratulations!</span></td>
			</tr>
			<tr>
				<td colspan="3"><span style="color: #003f69; font-size: 36px; font-family: 'Lubalin for IBM'; font-weight: 600;">You finished the game</span></td>
			</tr>
			<tr  style="color: #003f69; font-size: 28px; font-family: 'Helvetica Neue'; font-weight: bold;">
				<td><span>You received a score of:</span></td>
				<td><span>{{Session::get('score')}}</span></td>
				<!-- td rowspan="2">+5</td>
			</tr>
			<tr  style="color: #003f69; font-size: 28px; font-family: 'Helvetica Neue'; font-weight: bold;">
				<td><span>Crowd:</span></td>
				<td><span>35</span></td -->
			</tr>
			@if(Session::get('campaignScoreTag'))
				<tr>
					<td colspan="3"><span style="color: #003f69; font-size: 36px; font-family: 'Lubalin for IBM'; font-weight: 600;">You finished the campaign {{Session::get('campaignScoreTag')['campaignTag']}}</span></td>
				</tr>
				<tr style="color: #003f69; font-size: 28px; font-family: 'Helvetica Neue'; font-weight: bold;">
					<td><span>You received a score of:</span></td>
					<td><span>{{Session::get('campaignScoreTag')['campaignScore']}}</span></td>
				</tr>
			@endif
			@if(strpos(Auth::user()->get()->email, '@anonymous-user.com'))
				<tr>
					<td><span>Your score will only be saved for the duration of this session. </span></td>
				</tr>
				<tr>
					<td><span>If you want to keep your progress after the session ends, please set your e-mail and password on the <a href="profile">profile</a> page. </span></td>
				</tr>
			@endif
		</table>
		<div align="center"> 
			<a href="#"><img src="img/glyphs/logo_twitter.png" height=45px></img></a>
			<a href="#"><img src="img/glyphs/logo_facebook.png" height=45px></img></a>
			<span  style="color: #003f69; font-size: 18px; font-family: 'Helvetica Neue'; font-weight: bold;">Share my results</span>
		</div>
		<table  id="table_completed_game_buttons">
			<tr>
				<td style="width: 33%; text-align: center;"><button type="button" id="playAgainButton" class="goPlayAgain" onclick="location.href='#'">Play Again</button></td>
				<td style="width: 33%; text-align: center;"><a href="{{ Lang::get('gamelabels.gameUrl') }}"><button type="button" id="selectAnotherGameButton" class="goGameSelect">Select Other Game</button></a></td>
				<td style="width: 33%; text-align: center;"><button type="button" id="crowdResultsButton" class="goCrowdData" onclick="location.href='#.html'">Crowd Results</button></td>
			</tr>
		</table>				 
	</div>
</div>

@stop
```

GameType Model in BioCrowd /app/models/gametypes/handlers folder: 
```php
<?php
/**
 * GameTypeHandler for the VesEx GameType. 
 */
class VesExGameType extends GameTypeHandler {
	
	/**
	 * See GameTypeHandler
	 */
	public function getName() {
		return 'VesEx';
	}
	
	/**
	 * See GameTypeHandler
	 */
	public function getDescription() {
		return 'Extracting vesicles from microscopic images';
	}
	
	/**
	 * See GameTypeHandler
	 */
	public function getExtrasDiv($extraInfo) {
		$extraInfo = unserialize($extraInfo);
		
		$label = $extraInfo['label'];
		$label1 = $extraInfo['label1'];
		$label2 = $extraInfo['label2'];
		$label3 = $extraInfo['label3'];
		
		$divHTML = "";
		$divHTML .= "<label for='data' class='col-sm-4 control-label'>Label:</label>";
		$divHTML .= "<input class='form-control' name='cellExLabel' type='text' value='".$label."' id='cellExLabel'>";

		$divHTML .= "<label for='data' class='col-sm-4 control-label'>Label 1:</label>";
		$divHTML .= "<input class='form-control' name='cellExLabel1' type='text' value='".$label1."' id='cellExLabel1'>";
		
		$divHTML .= "<label for='data' class='col-sm-4 control-label'>Label 2:</label>";
		$divHTML .= "<input class='form-control' name='cellExLabel2' type='text' value='".$label2."' id='cellExLabel2'>";
		
		$divHTML .= "<label for='data' class='col-sm-4 control-label'>Label 3:</label>";
		$divHTML .= "<input class='form-control' name='cellExLabel3' type='text' value='".$label3."' id='cellExLabel3'>";
		return $divHTML;
	}
	
	/**
	 * See GameTypeHandler
	 */
	public function parseExtraInfo($inputs) {
		return '';
	}
	
	/**
	 * See GameTypeHandler
	 */
	public function getThumbnail() {
		return 'img/icons/image_games-04.png';
	}
	
	/**
	 * See GameTypeHandler
	 */
	public function getView($game) {
		$tasks = $game->tasks;
		$userId = Auth::user()->get()->id;
		$gameId = $game->id;
		// Which image to use ?
		// Select image with minimum number of judgements from current user
		$image = null;
		$taskId = null;
		$minJudgementCounts = -1;
		
		//Make all variables for giving the response to the cellex view
		$location = '';
		$markingDescription = '';
		$otherExpand = '';
		$qualityDescription = '';
		$comment = '';
		
		//First, try to pick a task out of the judgements with flag attribute "incomplete"
		$judgements = Judgement::where('user_id','=',$userId)->where('flag', '=', 'incomplete')->get();
		foreach($judgements as $judgement){
			foreach ($tasks as $task) {
				if($judgement->task_id == $task->id){
					$nJudgements = Judgement::where('task_id','=',$task->id)
											->where('user_id','=',$userId)
											->where('flag', '=', 'incomplete')
											->count();
					if($nJudgements<$minJudgementCounts || $image==null) {
						$minJudgementCounts = $nJudgements;
						$image = $task->data;
						$taskId = $task->id;
					}
				}
			}
		}
		//if the image is not null, the task that will be given to the cellEx is incomplete
		//and we need to pass the existing information in the DB to the cellEx view. 
		if($image != null){
			$judgement = Judgement::where('user_id', $userId)->where('task_id', $taskId)->where('flag', 'incomplete')->orderBy('id', 'DESC')->first();
			$response = unserialize($judgement->response);
			$location = $response['location'];
			$markingDescription = $response['markingDescription'];
			$otherExpand = $response['otherExpand'];
			$qualityDescription = $response['qualityDescription'];
			$comment = $response['comment'];
		} else {
		//if the image is null, try to pick a task out of the tasks regardless of the flag attribute. 
			foreach ($tasks as $task) {
				$nJudgements = Judgement::where('task_id','=',$task->id)
										->where('user_id','=',$userId)->count();
				if($nJudgements<$minJudgementCounts || $image==null) {
					$minJudgementCounts = $nJudgements;
					$image = $task->data;
					$taskId = $task->id;
				}
			}
		}
		
		$extraInfo = unserialize($game['extraInfo']);
		$responseLabel[0] = $extraInfo['label'];
		$responseLabel[1] = $extraInfo['label1'];
		$responseLabel[2] = $extraInfo['label2'];
		$responseLabel[3] = $extraInfo['label3'];
		$responseLabel[4] = $extraInfo['label4'];
		$responseLabel[5] = $extraInfo['label5'];
		$responseLabel[6] = $extraInfo['step1'];
		$responseLabel[7] = $extraInfo['step2'];
		$responseLabel[8] = $extraInfo['step3'];
		
		return View::make('vesex')
			->with('gameId', $game->id)
			->with('taskId', $taskId)
			->with('gameName', $game->tag)
			->with('instructions', $game->instructions)
			->with('examples', $game->examples)
			->with('steps', $game->steps)
			->with('image', $image)
			->with('responseLabel', $responseLabel)
			->with('location', $location)
			->with('markingDescription', $markingDescription)
			->with('otherExpand', $otherExpand)
			->with('qualityDescription', $qualityDescription)
			->with('comment', $comment);
	}
	
	/**
	 * See GameTypeHandler
	 */
	public function processResponse($game,$campaignId) {	
		//Put the post data into php variables
		$userId = Auth::user()->get()->id;
		$taskId = Input::get('taskId');
		$gameId = $game->id;
		$flag = Input::get('flag');
		$otherExpandWasChanged = Input::get('otherExpandWasChanged');
		$commentWasChanged = Input::get('commentWasChanged');
		$location = Input::get('location');
		$markingDescription = Input::get('markingDescription');
		$otherExpand = Input::get('otherExpand');
		$qualityDescription = Input::get('qualityDescription');
		$comment = Input::get('comment');
		
		$responseArray["location"] = $location;
		$responseArray["markingDescription"] = $markingDescription;
		$responseArray["otherExpand"] = $otherExpand;
		$responseArray["qualityDescription"] = $qualityDescription;
		$responseArray["comment"] = $comment;
		
		$response = $this->encodeJudgement($responseArray);
		
		if($flag != 'incomplete') {
			//check if there was already a task with the same userId, taskId, gameId and campaignId that was incomplete
			$existingJudgement = Judgement::where('user_id', $userId)->where('task_id', $taskId)->where('game_id', $gameId)->where('campaign_id', $campaignId)->where('flag', 'incomplete')->orderBy('id', 'DESC')->first();
			//if so, fill the variables with the responses that were in the database already and update the response field
			if($existingJudgement){
				$oldResponseArray = $this->decodeJudgement($existingJudgement->response);
				$newResponseArray = $this->makeNewResponseArray($responseArray, $oldResponseArray);
				if(($otherExpandWasChanged != 'false') && ($otherExpand == "")){
					$newResponseArray["otherExpand"] = $otherExpand;
				}
				if(($commentWasChanged != 'false') && ($comment == "")){
					$newResponseArray["comment"] = $comment;
				}
				$newResponse = $this->encodeJudgement($newResponseArray);
				$existingJudgement->response = $newResponse;
				$existingJudgement->flag = $flag;
				$existingJudgement->save();
			} else {
				//if not, make a new judgement and overwrite the flag. This should not happen since you cannot finish
				//without answering questions and therefore creating an incomplete judgement.
				$judgement = new Judgement();
				$judgement->user_id = $userId;
				$judgement->task_id = $taskId;
				$judgement->game_id = $gameId;
				$judgement->campaign_id = $campaignId;
				$judgement->response = $response;
				$judgement->flag = $flag;
				$judgement->save();
			}
		} else {
			//check if there was already a task with the same userId, taskId, gameId and campaignId that was incomplete
			$existingJudgement = Judgement::where('user_id', $userId)->where('task_id', $taskId)->where('game_id', $gameId)->where('campaign_id', $campaignId)->where('flag', 'incomplete')->orderBy('id', 'DESC')->first();
			//if so, fill the variables with the responses that were in the database already and update the response field
			if($existingJudgement){
				$oldResponseArray = $this->decodeJudgement($existingJudgement->response);
				$newResponseArray = $this->makeNewResponseArray($responseArray, $oldResponseArray);
				if(($otherExpandWasChanged != 'false') && ($otherExpand == "")){
					$newResponseArray["otherExpand"] = $otherExpand;
				}
				if(($commentWasChanged != 'false') && ($comment == "")){
					$newResponseArray["comment"] = $comment;
				}
				$newResponse = $this->encodeJudgement($newResponseArray);
				$existingJudgement->response = $newResponse;
				$existingJudgement->save();
			} else {
				//If not, make a new judgement with flag incomplete.
				$judgement = new Judgement();
				$judgement->user_id = $userId;
				$judgement->task_id = $taskId;
				$judgement->game_id = $gameId;
				$judgement->campaign_id = $campaignId;
				$judgement->response = $response;
				$judgement->flag = 'incomplete';
				$judgement->save();
			}
		}
	}
	
	/**
	 * See GameTypeHandler
	 */
	public function encodeJudgement($judgement) {
		return serialize($judgement);
	}
	
	/**
	 * See GameTypeHandler
	 */
	public function decodeJudgement($judgementStr) {
		return unserialize($judgementStr);
	}
	
	/**
	 * See GameTypeHandler
	 */
	public function renderGame($game) {
		return $game->data;
	}
	
	/**
	 * See GameTypeHandler
	 */
	public function validateData($data) {
		return true;
	}
	
	/**
	 * Make a new response array based on a given old response array and the current
	 * response array, by looping through all attributes of the old response array
	 * and checking if the current response array has a value for that attribute.
	 * If it does, overwrite that attribute for the new response array.
	 * This only works if the old response array and the current response array
	 * have the same attributes!
	 *
	 * @param $response Current response which will be used for overwriting some attributes of the old response
	 * @param $oldResponse Old that will be the base for the new response array
	 */
	function makeNewResponseArray($response, $oldResponse){
		$newResponse = $oldResponse;
		foreach($response as $responseAttribute => $value){
			if($value != null){
				$newResponse[$responseAttribute] = $value;
			}
		}
		return $newResponse;
	}
}
```

CSS: 
```css
.vesicleClassificationButtons ul {
	margin: 0;
	padding: 0;
	list-style-type: none;
	text-align: center;
}

.vesicleClassificationButtons ul li {
	display:inline-block;
	float:left;
	border:1px solid #17ad4b;
}

.vesicleClassificationButtons ul li:hover {
	color: #fff;
	background-color: #369;
	cursor: pointer; 
	cursor: hand;
}

#disabledSubmitButtonVesEx {
	background-color: #00afec;
	display: inline-block;
	vertical-align: middle;
	margin: 5px;
	border-radius: 30px;
	border: none;
	color: white;
	width: 100px;
	height: 40px;
	font-size: 16px;
	-webkit-box-shadow: 0px 0px 3px 0px rgba(255, 255, 255, 0.2);
	-moz-box-shadow: 0px 0px 3px 0px rgba(255, 255, 255, 0.2);
	box-shadow: 0px 0px 3px 0px rgba(255, 255, 255, 0.2);
}

#annotatableImage {
	padding-top: 20px;
}
```