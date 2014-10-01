## Creating a media batch
By applying filters to your selection you can select a set of media files that fit well together in one crowdsourcing job. For example, you would like to receive annotation data on the direction of the relation between two terms in medical sentences with 30 to 40 words where the relationship is symptom. You could approach this as follows:

Filter on media type RelEx
In the domain column, type in the field above it ‘medical’
In the relation column, type in the field above it 'symptom'
Click on the downward pointing caret on the 'Open all columns'-button and select #Words
Fill in 30 and 40 in the input fields above the column that just appeared

Now, click on 'Select all', followed by 'Create batch' to create a batch out of the selected sentences
As you can see there are also filters specifically for some of the documentTypes that show when you hover over the ‘Specific filters’-button. Additionally, you can sort the rows based on any of the columns that show, both ascending and descending. This will help you to get insight in your dataset, by for instance being able to easily explore how the longest sentences perform compared to shorter sentences. In a similar fashion, you can create a selection based on any requirements you have for a batch. Of course, you can also analyze a selection of your media with these flexible filtering and sorting options.

## Creating a crowdsourcing job
After creating a batch, you can create a job to send to a crowdsourcing platform. A job consists out of three elements, a batch, a job configuration and a question template. By now you should have the first. In the process of creating a job, we are gonna make the job configuration and we are gonna select a question template for the job.

<p align="center"><img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/duplicatejob.png' />
</p>

When you open the Jobs tab you get an overview of all the jobs that are in the database. In the section ‘Analyze job results and data’ you can read more about what you can do with these. There are two ways of creating a new job, the first one is to start from scratch by clicking on the ‘Create job’-button, the other is by duplicating an existing job. You can duplicate an existing job by selecting a job, followed by clicking ‘Duplicate job’ under the actions available for that job.

After opening the job-creation wizard the first step is to select the batch you want to use for the job. In the second step of the wizard you can select a template. Currently we offer a set of templates that are shown based on the document type of the batch. Essentially, the templates are the shape in which you let the workers perform the task. It is possible to upload your own templates which are a html file with javascript. You can read how to do this in this section.

Next, you have to select the platform that you want to send your job to. The choice for your platform can depend on several factors, for instance, because CrowdFlower connects to many other crowdsourcing platforms it is generally faster, however the level of spammers is generally higher than on AMT. Of course, you can also send it to multiple platforms.

After you have selected the template that fulfills your request for the kind of annotations you want and the platform(s) you want to send it to, you can give the job more shape by giving it a configuration. Most of the configuration gets filled in automatically with the standard information that is provided with the template you selected earlier. Depending on the crowdsourcing platform(s) you selected, you have to configure the specifics for these platforms. Finally, you get an overview of the job details and an example of what the questions will look like for the workers. The only thing that is left to do to create the job, is to submit the form.

## Start your job
Once created, the job is send to the platform and it is waiting there for you to order it. You can simply order the job by selecting it and selecting ‘Order job’ under actions.
