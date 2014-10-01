This section will describe several components of the framework that can be extended.

# Add a new platform
So, you want to add a new platform to the crowdsourcing framework. Great! Before you start, it’s useful to familiarize yourself a little bit with the PHP framework called Laravel, which is the basis for our distribution. Adding a plaform, in essence, boils down to creating a Laravel Package and implementing the necessary methods. This makes sure that distributing your code is easy and other people can add platforms without having to change the base code of the framework.

In this document we guide you through the process of creating the package. Basically, there are two ways of starting. One is to copy one of our own packages (Cw/CrowdFlower and Cw/Mturk) and replacing the code with your own. The other is to start from scratch with a clean new package. However, we encourage you to look at our packages for inspiration and to check out things that are not covered in this guide. For this guide, we’ll assume you start from scratch.

## Overview

1. Create a new Laravel Package
2. Create your main class
3. Create the View
4. Translate the QuestionTemplate
5. Retrieve and save annotated data
6. Share

### 1. Create a new package

For this step, please refer to the [Laravel documentation](http://laravel.com/docs/packages). More info can be found on various blogs on the internet. The generated clean package has a class called [packagename]ServiceProvider. In the course of this guide, we’ll fill the `boot()` method of this class with a few lines of code to register the necessary classes.

### 2. Create your main class

This class will handle most calls. In here, Jobs can be created, ordered, paused, resumed and cancelled. You can also provide validation rules for the fields that you may add in step 3, creating the View. The class has to extend `\FrameWork` (the backslash is necessary because of the namespace). Check out `/app/models/FrameWork` to see the required methods and some explanation. Now is also a good time to add your platform to the platform array in `/app/config/config.php`. Use a shorthand notation of just a few characters.

In the `boot()` method of your ServiceProvider, write these lines:
```php
$this->app->bind('cf', function() {
   return new Crowdflower;
 });
```
Where cf is the short name of your platform, the same as in the config. This is how our framework finds and instantiates your main class.

### 3. Create the view

Views are Laravels way of presenting pages. You need to make a View that contains the fields of any extra configuration that you might want to add to a newly created Job. The names and values of the form fields that you include here will be inserted one-on-one into the JobConfiguration.

You need to tell your main class where the View is. In the method `createView()` in your main class, add at least: ```php
return View::make('packagename::viewname');
```
It’s also possible to do things such as display an error when the API key is not found with: 
```php
Session::flash('flashError', 'This is an error.');
```
There’s also flashNotice and flashSuccess for other types of messages. Hand variables to your View by adding: 
```php
->with('variablename', $thedata)` to the return statement.
```

In some cases, you might want to perform some logic on the input fields after they were submitted. For this, we have the method `updateJobConf($jc)` in our main class. It fires when the user goes to another tab after your page, and takes a JobConfiguration and returns a JobConfiguration. In the meantime, the input fields are available under `Input::get(‘inputname’)` and you can manipulate the JobConfiguration in any way you see fit. Keep in mind that the actual configuration options are an array in the ‘content’ field of the JobConfiguration.

### 4. Translate the QuestionTemplate

Besides the JobConfiguration, you’ll probably want to include a question for your workers. This part of the framework is still under construction. Currently, a user can upload templates in different formats. Which extension the user is allowed to upload for use with your platform is set in the `getExtension()` method in your main class. You have access to this file in `public/templates/$template`. In the next version, QuestionTemplates in JSON format are the norm. What this means for you, is that you’ll have to write a class to translate the JSON to the format that is specific to your crowdsourcing platform. If that format is HTML, you’re lucky because we already include that option in the base code of our platform.

### 5. Retrieve and save annotated data

We need to add a CLI command for retrieving the jobs on the platform. For this, we use [Laravel’s Command functionality](http://laravel.com/docs/commands). The name of the command should be `[platform name]:retrievejobs` and the classname RetrieveJobs. In the `fire()` method, you contact your API and save the information in the database. This step is important and has a lot of things that need to be in there, so pay attention. It’s probably best to look at our code and copy/adapt what you need.

#### 5.1 Register the command
After creating the command, open up composer.json (in the root of your package) and add `src/commands` to the autoload classmap.

Add the following lines to the `boot()` method of your ServiceProvider class. Replace ‘cf’ by the shorthand name of your platform.
```php
$this->app['cf.retrievejobs'] = $this->app->share(function(){
   return new RetrieveJobs;
});

$this->commands('cf.retrievejobs');
```

#### 5.2 Add the code to the `fire()` method
The [[Provenance model|datamodel]] requires us to save an Agent and an Activity for every Entity we save. The Job already has an activity, but the annotations need a new one. The agent is the CrowdAgent and the softwareAgentId is the shorthand name of your platform. There are many more ‘rules’ and they are important, so please study the [[data model|datamodel]] carefully.

When you get the data:

Initiate a new Annotation object and give it the necessary properties. After this, do:
```php
Queue::push('Queues\SaveWorkerunit', array('workerunit' => serialize($workerunit)));
```
Create or update the CrowdAgent and do:
```php
Queue::push('Queues\UpdateCrowdAgent', array('crowdagent' => serialize($agent)));
```
Finally, update the Job (this is necessary to update the vectors and completion count)
```php
Queue::push('Queues\UpdateJob', array('job' => serialize($job)));
```

#### 5.3 How does retrieveJobs get called?
You may choose to only manually update the jobs that use your platform by doing `php artisan cf:retrievejobs` form the root directory of the framework in a console. The main reason we made this a CLI job however, is that you now can create a cronjob (linux) or a scheduled task (windows).

Another way of handling this, if your platform supports it, is using a webhook. To do this, create a Route in your ServiceProvider’s `boot()` method somewhat like this:
```php
Route::any('my_webhook_route', function(){
   $judgments = Input::get(‘judgments’);
   \Artisan::call('cf:retrievejobs', array('--judgments' => serialize($judgments)));
});
```
Lastly, our framework supports messaging from services like iron.io and Amazon SQS. These function more or less the same as a webhook. If you decide to use this, please point the [Queue object](http://laravel.com/docs/queues) that listens for message to your CLI command; in this way the user can still click ‘refresh’ on a job to check if all the data made its way to our framework safely.

### 6. Share

There’s a good chance that other researchers can use the platform you created a package for as well. Please make your code publicly available and let is know, so we can add information about your package to our website!

# Add a new template

One part of our framework is that users can create and upload their own templates for questions. There will probably be three stages in the implementation of this:

Upload templates specifically for each platform
Create and edit a JSON template online, which will be transformed to the platformspecific format
An online template builder
Right now, we’re in the first stage. In this document, we’ll describe how to create templates for the two platforms that are included in the standard version of our framework; CrowdFlower and Amazon Mechanical Turk.

Current implementation

CrowdFlower
This platform uses it’s own format, called CML. Please refer to the CrowdFlower documentation or their online questionbuilder to see what this is like. Parameters that have to be replaced by, for instance, terms in a relex-structured-sentence (one of the text formats we use for IBM’s Watson), have to be in this format: {{terms_first_text}}, where the underscore implies a deeper level in the array that’s in the sentence’s ‘content’ field. For other formats, the references work the same. CSS and JavaScript have to be uploaded under the same name and will be automatically included.

Amazon Mechanical Turk
Mechanical Turk uses HTML for it’s questions. Some special rules do apply however. For an HTML template to work correctly with our framework, only the HTML inside the form should be included. So you can leave the <head>, <body> and <form> tags behind and just start with the <input> fields. CSS and JavaScript have to be included in <style> and <script> tags. References to external CSS and JS are allowed, but only if the asset is hosted on a server that supports SSL (https://). The format of the parameters is the same as with CrowdFlower (see above). Every <input> name has to be: {uid}_fieldname. To have multiple questions on a single page is also supported, please check out our RelDir template for this. Since this will be handled by the framework automatically in the future, we won’t go into this here.

Vectors
Right now, creating custom rules for how annotation vectors are generated has to be done in the source code (in the Workerunit class).

Future implementation

Template
To get an idea of how to create JSON templates in the next version of the framework, please refer to the discussion document at (link). When we implement this, detailed instructions will be available. We aim to make this process as straightforward as possible.

Vectors
Vectors will normally be generated based on any multiple choice elements in the template. All the possible options are included in the vector. For a single annotation, the value of the field will be 1 if the worker selected it, and 0 when he didn’t. The aggregated values form the vector of a unit. This may look like this (Relation Direction):

"entity/text/medical/relex-structured-sentence/2425" : {
  "Choice1" : 0,
  "Choice2" : 7,
  "Choice3" : 5
}
For some tasks, you’d want to have special rules that don’t correspond one on one to the QuestionTemplate. An example of this is our Factor Span task, which generates vectors like these:

"term1" : {
  "[WORD_-3]" : 0,
  "[WORD_-2]" : 1, 
  "[WORD_-1]" : 3,
  "[WORD_+1]" : 0, 
  "[WORD_+2]" : 0, 
  "[WORD_+3]" : 0, 
  "[WORD_OTHER]" : 0, 
  "[NIL]" : 3, 
  "[CHECK_FAILED]" : 2 
} 
based on which words the user selected in a sentence (we ask them if a specific term is complete). We are still discussing ways to make it possible for the user to create custom vector rules like this one.

C. Add a new online source

Adding a new online source to the CrowdTruth platform is a piece of cake. Let us guide you through the steps you have to take to add your own customized source. This can be any API you want, on the condition it spits out image, text or video. We take the ImageGetter that takes images from the Rijksmuseum API as an example in this tutorial. We expect you to be able to design and develop a basic webpage and create the service that talks to the API and stores the result to the database. Our platform is build with the Laravel framework and mostly written in PHP. In the end of this tutorial we will point out some examples of using other technologies or languages in combination with the CrowdTruth framework.

Overview

Create a new page containing your new form
Add navigation towards your page
Adding data correctly
1. Create a new page containing your new form

The CrowdTruth framework uses the Laravel architecture concerning where to find your views, models etc. You will find an empty template to make your form that fits in the framework in the following folder: ROOT_FOLDER/app/views/onlinesource/..

The template is called onlinesourcetemplate.blade.php. It extends the main layout of the framework. By adding custom CSS in the head-section you can adjust the styling. You can use this template by renaming it into a more suitable name, but keep it in the same folder!

You can get some inspiration for what a form can look like by checking out the imagegetter.blade.php file. This file contains the form for the Rijksmuseum API, but it heavily relies on JavaScript. More about using other languages in the last section.

2. Add navigation towards your page

After you finish your page, you need to set up the navigation towards it. The fieldwork has already been done for this. Let us show you where you need to make a few changes.

First, go to the following file: ROOT_FOLDER/app/views/media/pages/upload.blade.php

This file contains the view for uploading media or selecting an online source. Scroll down past the first panel that is for uploading media until you find yourself at the online sources panel. In the panel body there is a select box with the id source_name. The selectbox has one option commented out:

 <!-- <option value="source_template" data-toggle="source_name">New online source</option> -->
Undo the commenting by taking away the arrow tags at the beginning and end of the line. Consequently change the source_template in the value attribute to source_*yourtemplate*, and the text between the option tags to the title of your online source. This should result in the following:

 <option value="source_myAPI" data-toggle="source_name">My API</option>
Next we have to catch the post-request of the form in the controller. You find the controller in the place: ROOT_FOLDER/app/controllers/MediaController.php

The postOnlinedata method receives the form’s post-request. You can follow the example of the imagegetter and replicate it with the code block underneath it. You just have to uncomment the lines and change two things.

/* Change template to add online source */
// if (Input::get("source_name") == "source_template"){
// 	return Redirect::to('onlinesource/onlinesourcetemplate')
// } 
First, in the top line you have to compare the input’s source_name field with the name you gave along with your template, and change the redirection adress to the page you created. It will turn into something like this:

if (Input::get("source_name") == "source_myAPI"){
  	 	return Redirect::to('onlinesource/myAPI')
}
The final step you have to do is to make sure that the redirect you made above points towards your new page. For this, you have to go to the OnlineSourceController: ROOT_FOLDER/app/controllers/OnlineSourceController.php

We need to add a method to the OnlineSourceController that makes the view you created earlier. Again, you will find a block of code that is commented out to help you with this:

/* Rename the template below to fit your online source */
// public function getOnlinesourcetemplate() {
// 	return View::make('onlinesource.onlinesourcetemplate');
// }
We simply change the name of the method and the name of the file that the View makes. For our example it will look something like this:

public function getMyAPI() {
   return View::make('onlinesource.myAPI);
}
Right now, you should have added your own online source to the platform, congrats!

3. Adding data correctly

The CrowdTruth framework heavily relies on provenance in its datamodel for research purposes. When you choose to add data to the database, it is a good idea to take the existing datamodel in regard for consistency. Simply said, provenance ensures that you always now who or what changed an entity and by with which activity they did so. Therefore, keep as rules of thumb, that every mutation to an entity is an activity that generates a new entity. Also, mention the agent that performed that activity in the new activity. For more information you should consult the documentation on our datamodel.

D. Add a new pre-processing tool

E. Add a new domain

F. Add a new documentType