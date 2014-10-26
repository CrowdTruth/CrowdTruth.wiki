## Creating a job 
Each job on an external platform (e.g. CrowdFlower)is mapped to the CrowdTruth database, so you can mange your jobs from CrowdTruth.
To create a job you need to know which batch you would like to use. 
Creating a job consists of choosing a batch and a proper question template. You need to give a title which describes the job and you can also describe the job details as a short sentence.

The other way of creating a job is to duplicate it - this will copy the job with all the settings, allowing you to choose other batch for it. You can also change the title, description or the template.

firstly you select a batch:
<p align="center">
<img src="" />
</p>

Afterwards, you will see available templates. Each template has its format type (text, image, video). You see only templates matching the format of the selected batch.
If you do not want to choose a template (you want to do it later or you will prepare your own template on the platform) you can select NONE.

Finally, you click submit. It prepares the job in our database and sends a request to create the job on the platform. When successful, the job is created on the platform and the job is updated automatically on the platform, so it contains all the details of the newly created job.

## Managing the job
At the beginning the job is in _unordered_ state.
Buttons at each job allow you to manage the job. You order a job by clicking _order_ button. 
You can _pause_/_cancel_ the job.

Moreover, you can update a job manually in case it was changed directly on a platform.
Each job offers a _refresh_ button. Refreshing will also recalculate the cost of job and other important internal properties. Clicking the _refresh_ button will download all the details of this job from the platform. the details that might be change inlcude:

- current status
- template
- job settings (which were set by you)
- job settings (which were set by default by the platform when the job was created)
- the progress of the job 


