In this template the goal is to provide colony annotations in images.

## Annotation setting
The workers are given an image that has a high chance of depicting colonies. They are asked to identify all the colonies that appear by surrounding colonies with boxes or by clicking colonies forming dots on each colony, and to fill in the total number of colonies and answer some questions about the quality of the annotation and the quality of the image. 

## Result Vector
The answers as given by the crowd are stored in a vector which captures each annotation of an image as follows: 


markingDescription (Quality of the markings): <BR/>
[allCells, tooManyCells, noCells, other]

qualityDescription (Quality of the image): <BR/>
[good, medium, poor, blankImage, noImage]

Coordinates (Coordinates of the Tags the worker made): <BR/>
[C1, C2, ..., Cn]

## Screenshot
<p align="center">
<img src='https://github.com/CrowdTruth/BioCrowd/blob/master/public/img/templates/ColonyTaggingTemplateExample.png' />
</p>

## Code
Template in API seeder: 
```php
$this->createTemplate([
	"_id" => "template/drdetective/3",
	"cml" => "{{url}}",
	"format" => "text",
	"css" => "",
	"js" => "",
	"version" => 0,
	"type" => "Colony tagging Template",
	"game_type" => "CellEx",
	"tag" => "Colony Catcher",
	"instructions" => ""
		.'<p>You are given 3 microscopic images of one or more colonies. You will be identifying the colonies in the images. Don\'t worry, it\'s easier than you think. Take a look at these examples. <button id="openExamplesButton" class="openExamples" style="margin-top: 50px; margin-bottom:50px;">Show detailed instructions</button></p>'
		.'',
	"examples" => ""
		.'<div style="background-color:#6495ed; padding: 0px 20px 10px 20px;">'
		.'<div style="font-size: 20pt; color:#000;">Examples:</div>'
		.'</p>'
		.'<div style="background-color:#FFF; border:1px solid #000; padding:10px;">'
		.'<div style="border:1px solid #000;"><font color="#DC18DA"><b>Purple dots</b></font> show correctly counted colonies. <font color="#3C5825"><b>Count & annotate a colony only when at least half of it is visible. </b></font><br>
				<font color="#DC18DA"><b>Mark</b></font> each colony as close to its center as possible. <br>
				(When you cannot see the complete colony, mark where you <i>think</i> the center would be.)<br>
				Do not mark colonies that have merged into one big clump. <br>
				Do mark colonies that are at the edge of of the petri dish of which you can see more then half of the colony present. <br>
				<br>
				<font color="#0906C5"><b>Example A</b></font>. You see <font color="#3C5825"><b>13 complete colonies</b></font>, 2 clumps of merged colonies, and a few line shaped clumps at the bottom => <font color="#DC18DA"><b>13 purple dot</b></font> markings. <br>
				<font color="#0906C5"><b>Example B</b></font>. You see <font color="#3C5825"><b>2 complete colonies</b></font>, more then half of <font color="#3C5825"><b>1 colony</b></font>, a little bit of 2 other colony, and <font color="#3C5825"><b>1 colony at the edge of the petri dish</b></font> => <font color="#DC18DA"><b>4 purple dot</b></font> markings. <br>
				<br>
				The <font color="#0906C5">dotted blue line</font> shows the imaginary outline of the colony beyond the border of the image.</div>'
		.'<img width="100%" src="img/ColonyTagging_Mixed.png">'
		.'</div>'
		.'</div>'
		.'',
	"steps" => ""
		.'<div style="font-size: 20pt; color:#000;">Colony identification steps</div>'
		.'<p>Step 1: Click near the center of al visible colonies or drag the mouse to draw a box around the colonies. Keep a mental count while you are tagging. </p>'
		.'<p>Step 2: Choose the option from the given list which best describes your colony markings. </p>'
		.'<p>Step 3: Report the number of colonies you have counted in the designated field. </p>'
		.'<p>Step 4: Click the button which best describes the given image quality. </p>'
		.'<br>'
		.'Detailed explanation for Step 1: '
		.'<div>'
		.'<div class="col span_2_of_8"><img src="img/annotationMenu.png"></div>'
		.'<div class="col span_6_of_8"><ul style="-webkit-margin-before: 0em;-webkit-margin-after: 0em;">'
		.'<li>This menu is located to the left of (or above) your task images. </li>'
		.'<li>The "Drawn" table keeps track of your markings. (mouse clicks or drags)</li>'
		.'<li>To remove the last colony marking, click the <img src=img/removeLastButton.png> button.</li>'
		.'This removes the markings in the reversed order in which they were made (last mark will be deleted first). '
		.'<li>To undo a <i>specific</i> annotation click the <b>x</b> next to the faulty mark in the "Drawn" table which you want to remove. </li>'
		.'<li>Once you are happy with the result, click the "Next question" button. </li>'
		.'</ul></div>'
		.'</div>'
		.'',
	"extraInfo" => [
		"label" => "Mark each colony by clicking it or drawing a shape around it",
		"label1" => "I have annotated all colonies ",
		"label2" => "There were too many colonies to annotate",
		"label3" => "No colonies visible",
		"label4" => "Other",
		"label5" => "Enter the total number of colonies here:",
		"step1" => "Click near the center of al visible colonies or drag the mouse to draw a box around the colonies. Keep a mental count while you are tagging. ",
		"step2" => "Choose the option from the given list which best describes your colony markings. ",
		"step3" => "Report the number of colonies you have counted in the designated field. ",
		"step4" => "Click the button which best describes the given image quality. "
	],
	"platform" => "DrDetectiveGamingPlatform",
	"user_id" => "carlosm",
	"level" => 3,
	"score" => 30
]);
```
View in BioCrowd /app/views folder:
```php
@extends('baseGameView')

@section('extraheaders')
<link href="css/cellEx.css" rel="stylesheet">
	<script src="js/ct-annotate.js"></script>
	
	<script>
	/**
	 * Update annotation count and enable/disable submit button accordingly -- at least
	 * one annotation must be made (or the no-annotation check box must be clicked).
	 */
	function updateAnnotationCount() {
		var count = ct_annotate.getAnnotations().length;
		$('#nrTags').html(count);
		
		if((annotationForm.noCells.checked == false) && 
			(annotationForm.noImage.checked == false) && 
			(annotationForm.blankImage.checked == false) &&
			(annotationForm.other.checked == false) &&
			(count == 0)) {
			//If the "noCells" checkbox, the "noImgae" checkbox, the "blankImage" checkbox and the "other" checkbox are unchecked and there are no annotations, disable the submit button
			document.getElementById("disabledSubmitButton").disabled = true;
		} else {
			document.getElementById("disabledSubmitButton").disabled = false;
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
	
	/**
	* Update the shape selection to rectangle or Ellipse
	*/
	function updateShapeSelection(shape) {
		if(shape == 'rectangle') {
			ct_annotate.doRectangle(true);
			ct_annotate_draw();
		} else {
			ct_annotate.doRectangle(false);
			ct_annotate_draw();
		}
	}
	
	/**
	 * Prepare response to be submitted.
	 */
	function prepareResponse(updateDB) {
		response = ct_annotate.getAnnotations();
		response = JSON.stringify(response);
		$('#response').val(response);
		calculateProgressPercentage();
		if(updateDB){
			var input = response;
			var attribute = 'response';
	    	this.updateDB(attribute, input);
		}
	}
	
	$(document).ready(function(){
		document.getElementById("disabledSubmitButton").disabled = true;

		// Prepare canvas for annotation using ct_annotate library
		canvas = document.getElementById('annotationCanvas');
		
		// Trigger our function when annotation takes place.
		canvas.addEventListener('annotationChanged', updateAnnotationCount, false);

		// Perhaps doRect, styleDrag, styleFixed should be loaded from DB ?
		doRect=false;		// Draw ellipses
		styleDrag='red';	// Use red lines while drawing
		styleFixed='yellow';// Use yellow lines for established annotations
		
		ct_annotate.loadCanvasImage(canvas, '{{ $image }}', doRect, styleDrag, styleFixed);
	});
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
			if($window.width() > 508){
				$('#logic_container').height($('#game_container').height());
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
		$(document).ready(function() {
			$('#selector_circle').on({
			    'click': function(){
			        if (!$(this).hasClass("active_selector")) {        	 
			            $(this).attr('src','img/game_images/images_question-03.png');
			            $(this).addClass("active_selector")
			            $('#selector_square').attr('src','img/game_images/images_question-02.png') 
			            $('#selector_square').removeClass("active_selector")
			        }
			    }
			});
			
			$('#selector_square').on({
			    'click': function(){
			        if (!$(this).hasClass("active_selector")) {        	 
			            $(this).attr('src','img/game_images/images_question-01.png');
			            $(this).addClass("active_selector")
			            $('#selector_circle').attr('src','img/game_images/images_question-04.png')  
			             $('#selector_circle').removeClass("active_selector")
			        }
			    }
			});
		});
	</script>
	
	<script>
		//hides all the question divs, and shows the currently active one 
		//hides the buttons for back to marking and back to previous question
		//hides the completed game screen div
		$(document).ready(function() {
			$('.question').hide();
			$('.question_active').show();
			$('.goMarking').hide();
			$('.goPreviousQuestion').css('visibility','hidden');
			$('.goFinish').hide();
			$('#completed_game_container').hide();
			$('#completed_game_popup').hide();
			$('.examplePopup').hide();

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

			$("#cell_number").keyup(function() {
				var input = $(this).val();
				var attribute = 'totalCells';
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
			
			//add function to open and close the examples popup
			$('.openExamples').on({
				'click' : function() {
					if ($('.examplePopup').is(":visible")) {
						$('.examplePopup').hide();
						$('.openExamples').text('Show detailed instructions');
						$('.openExamples').attr('id','openExamplesButton');
					} else {
						$('.examplePopup').show();
						$('.openExamples').text('Hide detailed instructions');
						$('.openExamples').attr('id','closeExamplesButton');
					}
				}
			});

			//add function to back to marking button to hide current question div and show first question div	
			$('.goMarking').on({
				'click' : function() {
					$('.question_active').hide().removeClass(function() {
						$('#question1').addClass('question_active').show();
						$('.goMarking').hide();
						$('.goPreviousQuestion').css('visibility','hidden');
						if ($(this).is("#question5")) {
							$('.goNextQuestion').css('visibility', 'visible');
							$('.goFinish').hide();
						}
						return 'question_active';
					})
				}
			});

			//add function to next question button to hide current question div and show next question div
			$('.goNextQuestion').on({
				'click' : function() {
					$('.question_active').hide().removeClass(function() {

						if ($(this).is("#question4")) {
							$(this).next().addClass('question_active').show();
							$('.goNextQuestion').css('visibility', 'hidden');
							$('.goFinish').show();
							return 'question_active';
						} else {
							$(this).next().addClass('question_active').show();
							$('.goMarking').show();
							$('.goPreviousQuestion').css('visibility','visible');;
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
							$('.goMarking').hide();
							$('.goPreviousQuestion').css('visibility','hidden');
							return 'question_active';
						} else if ($(this).is("#question5")) {
							$('#question4').addClass('question_active').show();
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
		$(document).ready( function() {
		  var el = $('#cell_number');
		  function change( amt ) {
		    el.val( parseInt( el.val(), 10 ) + amt );
		  }
		
		  $('#add').click( function() {
			if(el.val() == ""){
				el.val(0);
			}
		    change( 1 );
		    calculateProgressPercentage();
		    var input = el.val();
		    var attribute = 'totalCells';
		    updateDB(attribute, input);
		  } );
		  $('#remove').click( function() {
			if(el.val() == ""){
				el.val(0);
			}
		    change( -1 );
		    calculateProgressPercentage();
		    var input = el.val();
		    var attribute = 'totalCells';
		    updateDB(attribute, input);
		  } );
		  
		  $('#add').mouseup(function () {
			  $('#add').attr('src','img/game_images/images_question-06.png')
			}).mousedown(function () {
				  $('#add').attr('src','img/game_images/images_question-05.png')
			});
		
		  $('#remove').mouseup(function () {
			  $('#remove').attr('src','img/game_images/images_question-08.png')
			}).mousedown(function () {
				  $('#remove').attr('src','img/game_images/images_question-07.png')
			});
		  
		} );
	</script>
	
	<script>
		function calculateProgressPercentage(){
			var totalAmountOfQuestions = 5;
			var calculateAnsweredFormItems = this.calculateAnsweredFormItems();
			document.getElementById("cellExProgressBar").innerHTML = Math.round(((calculateAnsweredFormItems.length/totalAmountOfQuestions)*100))+'\%';
			document.getElementById("cellExProgressBar").style.width = ((calculateAnsweredFormItems.length/totalAmountOfQuestions)*100)+'\%';
		}
		
		function calculateAnsweredFormItems() {
			var calculatedAnswerArray = new Array();
			
			if(document.getElementById("response").value != "[]" || document.getElementById("noCells").checked){
				calculatedAnswerArray.push(1);
			}

			var markingDescriptionCheckBoxes = document.getElementsByClassName('markingDescription');

			for (var i = 0; i < markingDescriptionCheckBoxes.length; i++) {
				if(markingDescriptionCheckBoxes[i].checked){
					calculatedAnswerArray.push(2);
				}        
			}

			if(document.getElementById("cell_number").value != ""){
				calculatedAnswerArray.push(3);
			}

			var qualityCheckBoxes = document.getElementsByClassName('qualityDescription');

			for (var i = 0; i < qualityCheckBoxes.length; i++) {
				if(qualityCheckBoxes[i].checked){
					calculatedAnswerArray.push(4);
				}        
			}
			
			if(document.getElementById("comment").value != ""){
				calculatedAnswerArray.push(5);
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

		document.getElementById("cell_number").required = false;
		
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
			data: 'flag=incomplete&gameId='+gameId+'&taskId='+taskId+'&campaignIdArray='+campaignIdArray+'&'+attribute+'='+input+'&userDrew='+ct_annotate.userDrew+'&otherExpandWasChanged='+otherExpandWasChanged+'&commentWasChanged='+commentWasChanged
		});
	}
	</script>
	
	<script>
	$(document).ready(function() {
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

		$( window ).load(function() {
			//load the coordinates into the canvas
			var Coordinates = <?php echo json_encode($Coordinates);?>;
			ct_annotate.loadAnnotations(Coordinates);
		});
	});
	</script>
	
@stop

@section('gameForm')
@if (Session::has('consecutiveGame'))
		<?php Session::get('consecutiveGame') ?>
@endif
@if (Session::has('flag'))
		<?php Session::get('flag') ?>
@endif
<div class="section group" id="dropdown_container">
	<div class="col span_8_of_8">
		<div class="section group" id="progress_container">
			<div class="col span_8_of_8">
				<div id="game_progress">
					<div class="bar" id="cellExProgressBar" style="width: 0%;">0%</div>						
				</div>
			</div>		
		</div>
		<div class="section group" id="game_container">
			<div class="col span_3_of_8" id="question_container">
				<form action="">
					<table>
						<tr>
						<td style="width:1%;"><button type="button" style="width: auto;" id="previousQuestionButton" class="bioCrowdButton goPreviousQuestion"><</button></td>
						<td colspan="2">
							<div id="question1" class="question question_active">
								<div class="textblock">
									<H1>Step 1: <img src="img/glyphs/image_questionmark-02.png" width="30px" title="{{$responseLabel[6]}}"><br>
									{{$responseLabel[0]}}</H1>
									<span>By clicking on it or drawing a shape around it</span>
								</div>
								<BR>
								<div align="center">
									<ul id="selector" style="-webkit-margin-before: 0em; -webkit-margin-after: 0em;">
									<li><img id="selector_circle"  src="img/game_images/images_question-03.png" alt="circular selection"  width="100px" class="active_selector" onClick='updateShapeSelection("ellipse")'></li>
									<li><img id="selector_square" src="img/game_images/images_question-02.png" alt="square selection" width="100px" onClick='updateShapeSelection("rectangle")'></li>
									</ul>
								</div>
								<div style="display:none;">
									{{ Form::hidden('gameId', $gameId) }}
									{{ Form::hidden('taskId', $taskId) }}
									{{ Form::hidden('response','', [ 'id' => 'response' ] ) }}
									{{ Form::hidden('flag', '', [ 'id' => 'flag' ] ) }}
								</div>
							</div>
							<div id="question2" class="question" >
								<div class="textblock">
									<H1>Step 2: <img src="img/glyphs/image_questionmark-02.png" width="30px" title="{{$responseLabel[7]}}"></H1>
									<div id="markingDescription">
										{{ Form::radio('markingDescription', 'allCells', false, ['id' => 'allCells', 'class' => 'markingDescription', 'onClick' => 'updateAnnotationCount(), expandOtherTextArea(), calculateProgressPercentage();', 'required'=>'required' ] ) }}
										{{ Form::label('allCells', $responseLabel[1]) }} <BR/>
										{{ Form::radio('markingDescription', 'tooManyCells', false, ['id' => 'tooManyCells', 'class' => 'markingDescription', 'onClick' => 'updateAnnotationCount(), expandOtherTextArea(), calculateProgressPercentage();', 'required'=>'required' ]) }}
										{{ Form::label('tooManyCells', $responseLabel[2]) }} <BR/>
										{{ Form::radio('markingDescription', 'noCells', false, [ 'id' => 'noCells', 'class' => 'markingDescription', 'onClick' => 'updateAnnotationCount(), expandOtherTextArea(), calculateProgressPercentage();', 'required'=>'required' ]) }}
										{{ Form::label('noCells', $responseLabel[3]) }} <BR/>
										{{ Form::radio('markingDescription', 'other', false, [ 'id' => 'other', 'class' => 'markingDescription', 'onClick' => 'updateAnnotationCount(), expandOtherTextArea(), calculateProgressPercentage();', 'required'=>'required' ]) }}
										{{ Form::label('other', $responseLabel[4]) }}<BR/>
										<div id="hiddenOtherExpand" style="display: none">
											<BR/>
											{{ Form::label('otherExpand', 'Please expand on your choice of OTHER') }}<BR/>
											{{ Form::textarea('otherExpand', $otherExpand) }}
										</div>
									</div>
								</div>
							</div>
							<div id="question3" class="question">
								<div class="textblock">
									<H1>Step 3: <img src="img/glyphs/image_questionmark-02.png" width="30px" title="{{$responseLabel[8]}}"></H1>
									<span>{{$responseLabel[5]}}</span>
								</div>
								<div align="center">
								<ul id="cell_counter" style="-webkit-margin-before: 0em; -webkit-margin-after: 0em;">
								<li><img id="remove" class="cell_increment" src="img/game_images/images_question-08.png" alt="increment down" width="30px"></li>
								<li>{{Form::number('totalCells',$totalCells,['required', 'id' => 'cell_number'])}}</li>
								<li><img id="add" class="cell_increment"  src="img/game_images/images_question-06.png" alt="increment up"  width="30px"></li>
								</ul>
								</div>							
							</div>
							<div id="question4" class="question">
								<div class="textblock">
									<H1>Step 4: <img src="img/glyphs/image_questionmark-02.png" width="30px" title="{{$responseLabel[9]}}"><br>
									What best describes the image sharpness quality</H1>
									<div>Image Sharpness</div>
									{{ Form::radio('qualityDescription', 'good', false, ['id' => 'good', 'class' => 'qualityDescription', 'onClick' => 'updateAnnotationCount(), calculateProgressPercentage();', 'required'=>'required' ]) }}
									{{ Form::label('good', 'Good') }} <BR/>
									{{ Form::radio('qualityDescription', 'medium', false, ['id' => 'medium', 'class' => 'qualityDescription', 'onClick' => 'updateAnnotationCount(), calculateProgressPercentage();', 'required'=>'required' ]) }}
									{{ Form::label('medium', 'Medium') }} <BR/>
									{{ Form::radio('qualityDescription', 'poor', false, ['id' => 'poor', 'class' => 'qualityDescription', 'onClick' => 'updateAnnotationCount(), calculateProgressPercentage();', 'required'=>'required' ]) }}
									{{ Form::label('poor', 'Poor') }} <BR/>
									{{ Form::radio('qualityDescription', 'blankImage', false, [ 'id' => 'blankImage', 'class' => 'qualityDescription', 'onClick' => 'updateAnnotationCount(), calculateProgressPercentage();', 'required'=>'required' ]) }}
									{{ Form::label('blankImage', 'Blank (Black) Image') }}<BR/>
									{{ Form::radio('qualityDescription', 'noImage', false, [ 'id' => 'noImage', 'class' => 'qualityDescription', 'onClick' => 'updateAnnotationCount(), calculateProgressPercentage();', 'required'=>'required' ]) }}
									{{ Form::label('noImage', 'No Image') }}
								</div>				
							</div>
							<div id="question5" class="question">
								<div class="textblock">
									<H1>Would you like to make any comments on this image? [Optional]</H1>
									<div id="commentForm">
										{{ Form::label('comment', 'Thank you for providing relevant information. Please make your comments here:') }}<BR/>
										{{ Form::textarea('comment', $comment, ['placeholder' => 'Please enter your comments here.', 'onkeypress' => 'calculateProgressPercentage()']) }}
									</div>
									{{ Form::submit('Finish', ['id' => 'disabledSubmitButton', 'class' => 'goFinish', 'onClick' => 'putUnansweredQuestionOnTop(), prepareResponse(false);' ]) }}
								</div>
							</div></td>
							<td style="width:1%;"><button type="button" style="width: auto;" id="MovingNextQuestionButtonSmallScreen" class="bioCrowdButton goNextQuestion">></button></td>
						</tr>
					</table>					
			</div>
			<div class="col span_3_of_8" id="logic_container" align="center">
				<table style="padding-top:20px;">
					<tr>
						<td><canvas id="annotationCanvas" style="margin:auto; display:block;"></canvas></td>
					</tr>
				</table>
			</div>
			<div class="col span_2_of_8" id="question_container">
				<table width=100% style="text-align:center;">
					<tr>
						<td>
							<div style="text-align:-webkit-center;">
								<button class="drawnList" style="display: none;" type="button" id="showDrawnList" onClick="showDrawnList1()">Show drawn list \/</button>
								<button class="drawnList" style="display: none;" type="button" id="hideDrawnList" onClick="hideDrawnList1()">Hide drawn list /\</button>
							</div>
							<div class="ct_object_list" style="display:block">
								<div class="path_list_title_container">
									<div class="path_list_title_text">Drawn</div>
								</div>
								<div class="ct_menuItem_list" id="ct_menuItem_list" style="display:block">
									<div class="ct_empty_menuItem_list">0 Drawn</div>
								</div>
							</div>
							<div style="text-align:-webkit-center;">
							{{ Form::button('Remove last', ['type' => 'button','onClick' => 'ct_annotate.removeLast()', 'id' => 'removeLastMarking']) }}
							<button type='button' id="backTomarkingButton" class="goMarking">Back to Marking</button>
							</div>
						</td>
						<td style="width:1%;">
							<button type="button" style="width: auto;" id="MovingNextQuestionButtonBigScreen" class="bioCrowdButton goNextQuestion">></button>
						</td>
					</tr>
				</table>
			</div>
			<div class="col span_8_of_8">
				<div style="float:right;" id="skipImageDiv">Want to skip this image?&nbsp;&nbsp;
					{{ Form::submit('Skip image', ['id' => 'skipImageButton','class' => 'goNextImage bioCrowdButton', 'onClick' => 'makeQuestionsNonRequired(), flagThisTask(), prepareResponse(false);', 'title' => 'Want to skip this image? Click here for the next one']) }}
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
			<tr style="color: #003f69; font-size: 28px; font-family: 'Helvetica Neue'; font-weight: bold;">
				<td><span>You received a score of:</span></td>
				<td><span>{{Session::get('score')}}</span></td>
				<!-- td rowspan="2">+5</td>
			</tr>
			<tr  style="color: #003f69; font-size: 28px; font-family: 'Helvetica Neue'; font-weight: bold;">
				<td><span>Crowd:</span></td>
				<td><span>35</span></td-->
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
					<td><span>If you want to keep your progress after the session ends, please set your e-mail and password in the <a href="profile">profile</a> page. </span></td>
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
				<td style="width: 33%; text-align: center;"><button type="button" id="playAgainButton" class="goPlayAgain" onclick="location.href='#.html'">Play Again</button></td>
				<td style="width: 33%; text-align: center;"><a href="{{ Lang::get('gamelabels.gameUrl') }}"><button type="button" id="selectAnotherGameButton" class="goGameSelect">Select Other Game</button></a></td>
				<td style="width: 33%; text-align: center;"><button type="button" id="crowdResultsButton" class="goCrowdData"  onclick="location.href='#.html'">Crowd Results</button></td>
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
 * GameTypeHandler for CellEx extraction GameType. 
 */
class CellExGameType extends GameTypeHandler {

	/**
	 * See GameTypeHandler
	 */
	public function getName() {
		return 'CellEx';
	}
	
	/**
	 * See GameTypeHandler
	 */
	public function getDescription() {
		return 'Extracting cells from microscopic images';
	}
	
	/**
	 * See GameTypeHandler
	 */
	public function getExtrasDiv($extraInfo) {
		$extraInfo = unserialize($extraInfo);
		$label = $extraInfo['label'];
		$divHTML = "";
		$divHTML .= "<label for='data' class='col-sm-2 control-label'>Label:</label>";
		$divHTML .= "<input class='form-control' name='cellExLabel' type='text' value='".$label."' id='cellExLabel'>";
		$divHTML .= "";
		return $divHTML;
	}
	
	/**
	 * See GameTypeHandler
	 */
	public function parseExtraInfo($inputs) {
		serialize([ 'label' => $inputs['cellExLabel'] ]);
	}
	
	/**
	 * See GameTypeHandler
	 */
	public function getThumbnail() {
		return 'img/icons/image_games-02.png';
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
		$markingDescription = '';
		$otherExpand = '';
		$totalCells = '';
		$qualityDescription = '';
		$comment = '';
		$Coordinates = [];
		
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
			$markingDescription = $response['markingDescription'];
			$otherExpand = $response['otherExpand'];
			$totalCells = $response['totalCells'];
			$qualityDescription = $response['qualityDescription'];
			$comment = $response['comment'];
			$Coordinates = $response['Coordinates'];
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
		$responseLabel[9] = $extraInfo['step4'];
		
		return View::make('cellex')
			->with('gameId', $game->id)
			->with('taskId', $taskId)
			->with('gameName', $game->tag)
			->with('instructions', $game->instructions)
			->with('examples', $game->examples)
			->with('steps', $game->steps)
			->with('image', $image)
			->with('responseLabel', $responseLabel)
			->with('markingDescription', $markingDescription)
			->with('otherExpand', $otherExpand)
			->with('totalCells', $totalCells)
			->with('qualityDescription', $qualityDescription)
			->with('comment', $comment)
			->with('Coordinates', $Coordinates);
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
		$userDrew = Input::get('userDrew');
		$otherExpandWasChanged = Input::get('otherExpandWasChanged');
		$commentWasChanged = Input::get('commentWasChanged');
		$markingDescription = Input::get('markingDescription');
		$otherExpand = Input::get('otherExpand');
		$totalCells = Input::get('totalCells');
		$qualityDescription = Input::get('qualityDescription');
		$comment = Input::get('comment');
		
		$responseArray["markingDescription"] = $markingDescription;
		$responseArray["otherExpand"] = $otherExpand;
		$responseArray["totalCells"] = $totalCells;
		$responseArray["qualityDescription"] = $qualityDescription;
		$responseArray["comment"] = $comment;
		
		$tempCoords = json_decode(Input::get('response'));
		//If the user Drew in this instance, and removed all drawings (removing counts as drawing too)
		//and if the tempCoords is empty, set the tempCoords to null.
		if(($userDrew != 'false') && ($tempCoords == [])){
			$tempCoords = null;
		}
		$responseArray["Coordinates"] = $tempCoords;
		$response = $this->encodeJudgement($responseArray);
		
		if($flag != 'incomplete') {
			//check if there was already a task with the same userId, taskId, gameId and campaignId that was incomplete
			$existingJudgement = Judgement::where('user_id', $userId)->where('task_id', $taskId)->where('game_id', $gameId)->where('campaign_id', $campaignId)->where('flag', 'incomplete')->orderBy('id', 'DESC')->first();
			//if so, fill the variables with the responses that were in the database already and update the response field
			if($existingJudgement){
				$oldResponseArray = $this->decodeJudgement($existingJudgement->response);
				$newResponseArray = $this->makeNewResponseArray($responseArray, $oldResponseArray);
				if(($userDrew != 'false') && ($tempCoords == null)){
					$newResponseArray["Coordinates"] = $tempCoords;
				}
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
				if(($userDrew != 'false') && ($tempCoords == null)){
					$newResponseArray["Coordinates"] = $tempCoords;
				}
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
.ct_object_list {
  -moz-border-radius: 4px;
  border-radius: 4px;
  overflow-x: hidden;
  display: none;
  margin-top: 1.3em;
  height: 130px;
  background: black;
  width: 90%;
  max-width: 219px;
  margin: auto;
}

.path_list_title_container {
  margin: 2% 1% 2% 1%;
  width: 18%;
  height: 90%;
  float: left;
}

.path_list_title_text {
	color: white;
	position: relative;
	-webkit-transform: rotate(270deg);
	-moz-transform: rotate(270deg);
	-o-transform: rotate(270deg);
	transform: rotate(270deg);
	-webkit-transform-origin: left top;
	-moz-transform-origin: left top;
	-o-transform-origin: left top;
	transform-origin: left top;
	font-size: 1.4em;
  	line-height: 1.5;
	top: 95%;
}

.ct_menuItem_list {
  margin-bottom: 2em;
  overflow: auto;
  overflow-x: hidden;
  margin: 1.5%;
  width: 77%;
  height: 96%;
  display: none;
  background: #ccc;
  float: left;
}

.menu_item {
  width: 43%;
  font-size: .7em;
  margin: 2% 0.5% 2% 0.5%;
  padding: 1%;
  overflow: hidden;
  float: left;
  font-family: Verdana, Geneva, sans-serif;
}

.highlight_menuItem {
  border-radius: 4px 0 0 4px;
  width: 70%;
  float: left;
}

.highlight_menuItem:hover {
	background: #808080;
	cursor: pointer; cursor: hand;
}

.dot_menuItem {
	background: #f0f;
	padding: 2%;
}

.delete_button {
	border-radius: 0 4px 4px 0;
	float: left;
	width: 18%;
	padding: 2%;
	background: black;
	color: white;
	cursor: pointer; cursor: hand;
}

.delete_button:hover {
	background:white;
	color: black;
}

.ct_empty_menuItem_list {
  font-size: 1.5em;
  margin-top: 35%;
  margin-left: 22%;
}


#disabledSubmitButton {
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
```