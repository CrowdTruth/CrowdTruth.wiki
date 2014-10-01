## Adding new media
You can upload media to the platform either by uploading your own files or by adressing online resources. Start by pressing the upload media button in the top right corner of the screen. The form consists of two parts. 

<p align="center"><img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/uploadmedia.png' />
</p>

In the upper part you can upload media from your workstation onto the platform. First, you have to select the format of the media you want to upload. This can be either image, video or text. Currently, the domains are limited and coupled to the media format. For instance, when you have selected text, you get the following options for domain: medical, article, other. In your own instance of CrowdTruth you can add domains. Please have a look at the section ‘Adding a domain’. The following step is to select the document type, this is a specific for the type of media you want to upload and can be similar across domains but will differ per media format. For instance, you can upload a document type ‘article’ in the domain medical. This will obviously be a text format. Similarly, you can upload an ‘article’ in the domain art, in case the article is about art. When this combination is not possible yet, please have a look at the sections ‘Adding a documentType’ and ‘Adding a domain’.

In the bottom form you can select one of our online APIs to pull media from. Currently there are two APIs, one for video material and one for images. The APIs are extendable, please have a look at the section ‘Adding an online source’.

## Pre-processing

<p align="center"><img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/preprocess.png' /></p>

In order to receive high-quality annotations from the crowd, you might have to pre-process your media files into a certain format. Currently we offer pre-processing for video and RelEx. The video pre-processor recognizes key-frames and gives the number and length of segments. The RelEx-preprocessor highlights the sentence terms and the relationship. It is possible to add your own pre-processors based on the type of documents you are working with. Read more about it in this section.

## Explore media
When you select the Media tab in the top of the screen you get an overview of all the media that is uploaded to your instance of the CrowdTruth framework. Mouse-over the column heads to explore the several options to filter and sort your selection with the purpose to create a ‘batch’. A batch is a set of media that you can include in a job. How this is done, is explained in this section.

<p align="center"><img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/media.png' /></p>