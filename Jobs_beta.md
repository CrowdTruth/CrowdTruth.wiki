## Creating a job 
Each job on an external platform (e.g. CrowdFlower) is mapped to the CrowdTruth database, so you can mange your jobs from CrowdTruth.
To create a job you need to know which batch you would like to use. 
Creating a job consists of choosing a batch and a proper question template. 
The other way of creating a job is to duplicate it - this will copy the job with all the settings, allowing you to choose other batch for it. You can also change the title, description or the template.

Both ways of job creation in the User Interface are similar, the difference is that when you duplicate a job, a title/template/description fields are already filled in (the same as in the original job).

The process of creating a job is as follows:
Firstly, you select a batch:
<p align="center">
<img src="https://github.com/CrowdTruth/CrowdTruth/blob/dev/public/images/jobsbeta_selectbatch.png" />
</p>

Afterwards, you need to give a title which describes the job and you can also describe the job details as a short sentence. The title will be visible on the platform as _\<title\>[[\<template_type\>_. You can edit the part representing the title on a platform.

Moreover, will see available templates. Each template has its format type (_text_, _image_, _video_). You see only templates matching the format of the selected batch. If you do not want to choose a template (you want to do it later or you will prepare your own template on the platform) you can select _NONE_. The picture below presents the form:

<p align="center">
<img src="https://github.com/CrowdTruth/CrowdTruth/blob/dev/public/images/jobsbeta_jobdetails.png" />
</p>

Finally, you click _Create job_. It prepares the job in our database and sends a request to create the job on the platform. When successful, the job is created on the platform and the job is updated automatically on the platform, so it contains all the details of the newly created job.

## Managing the job
At the beginning the job is in _unordered_ state.
Buttons at each job allow you to manage the job. Buttons appear when you hover a particular job, the buttons from the left are as follows:

_duplicate_, _refresh_, _visit job_, _order_, 

_save template_, _load template_, _delete_ (templates are described in the [[Managing templates]] section)

<p align="center">
<img src="https://github.com/CrowdTruth/CrowdTruth/blob/dev/public/images/jobsbeta_buttons.png" />
</p>


You order a job by clicking _order_ button, when it is running, there will be _pause_/_cancel_ options instead.

Moreover, you can update a job manually in case it was changed directly on a platform.
Each job offers a _refresh_ button. Refreshing will also recalculate the cost of job and other important internal properties. Clicking the _refresh_ button will download all the details of this job from the platform. the details that might be change include:

- current status
- template
- job settings (which were set by you)
- job settings (which were set by default by the platform when the job was created)
- the progress of the job 


