Adding a new online source to the CrowdTruth platform is a piece of cake. Let us guide you through the steps you have to take to add your own customized source. This can be any API you want, on the condition it spits out image, text or video. We take the ImageGetter that takes images from the Rijksmuseum API as an example in this tutorial. We expect you to be able to design and develop a basic webpage and create the service that talks to the API and stores the result to the database. Our platform is build with the Laravel framework and mostly written in PHP. In the end of this tutorial we will point out some examples of using other technologies or languages in combination with the CrowdTruth framework.

## Overview
1. Create a new page containing your new form
1. Add navigation towards your page
1. Adding data correctly

### 1. Create a new page containing your new form

The CrowdTruth framework uses the Laravel architecture concerning where to find your views, models etc. You will find an empty template to make your form that fits in the framework in the following folder: `ROOT_FOLDER/app/views/onlinesource/..`

The template is called `onlinesourcetemplate.blade.php`. It extends the main layout of the framework. By adding custom CSS in the head-section you can adjust the styling. You can use this template by renaming it into a more suitable name, but keep it in the same folder!

You can get some inspiration for what a form can look like by checking out the `imagegetter.blade.php` file. This file contains the form for the Rijksmuseum API, but it heavily relies on JavaScript. More about using other languages in the last section.

### 2. Add navigation towards your page

After you finish your page, you need to set up the navigation towards it. The fieldwork has already been done for this. Let us show you where you need to make a few changes.

First, go to the following file: `ROOT_FOLDER/app/views/media/pages/upload.blade.php`

This file contains the view for uploading media or selecting an online source. Scroll down past the first panel that is for uploading media until you find yourself at the online sources panel. In the panel body there is a select box with the id source_name. The selectbox has one option commented out:
```html
<!-- <option value="source_template" data-toggle="source_name">New online source</option> -->
```
Undo the commenting by taking away the arrow tags at the beginning and end of the line. Consequently change the source_template in the value attribute to source_*yourtemplate*, and the text between the option tags to the title of your online source. This should result in the following:
```html
<option value="source_myAPI" data-toggle="source_name">My API</option>
```
Next we have to catch the post-request of the form in the controller. You find the controller in the place: `ROOT_FOLDER/app/controllers/MediaController.php`

The postOnlinedata method receives the form’s post-request. You can follow the example of the imagegetter and replicate it with the code block underneath it. You just have to uncomment the lines and change two things.
```php
/* Change template to add online source */
// if (Input::get("source_name") == "source_template"){
// 	return Redirect::to('onlinesource/onlinesourcetemplate')
// } 
```
First, in the top line you have to compare the input’s source_name field with the name you gave along with your template, and change the redirection adress to the page you created. It will turn into something like this:
```php
if (Input::get("source_name") == "source_myAPI"){
  	 	return Redirect::to('onlinesource/myAPI')
}
```
The final step you have to do is to make sure that the redirect you made above points towards your new page. For this, you have to go to the OnlineSourceController: `ROOT_FOLDER/app/controllers/OnlineSourceController.php`

We need to add a method to the OnlineSourceController that makes the view you created earlier. Again, you will find a block of code that is commented out to help you with this:
```php
/* Rename the template below to fit your online source */
// public function getOnlinesourcetemplate() {
// 	return View::make('onlinesource.onlinesourcetemplate');
// }
```
We simply change the name of the method and the name of the file that the View makes. For our example it will look something like this:
```php
public function getMyAPI() {
   return View::make('onlinesource.myAPI);
}
```
Right now, you should have added your own online source to the platform, congrats!

### 3. Adding data correctly
The CrowdTruth framework heavily relies on provenance in its datamodel for research purposes. When you choose to add data to the database, it is a good idea to take the existing datamodel in regard for consistency. Simply said, provenance ensures that you always now who or what changed an entity and by with which activity they did so. Therefore, keep as rules of thumb, that every mutation to an entity is an activity that generates a new entity. Also, mention the agent that performed that activity in the new activity. For more information you should consult the documentation on our [[datamodel]].