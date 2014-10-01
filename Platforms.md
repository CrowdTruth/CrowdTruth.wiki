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

You need to tell your main class where the View is. In the method `createView()` in your main class, add at least: 
```php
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