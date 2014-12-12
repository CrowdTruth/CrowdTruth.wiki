In order to get started with CrowdTruth, you can follow the next steps.

# Registration
1. In your webbrowser, go to your CrowdTruth installation folder
2. Register as a new user

# Upload Media
After you have installed CrowdTruth, it will not contain any data. You can upload your own data in `csv` format or download data from an online API.

### File Input
1. Click on the `Upload Media` button to go to the uploading page
2. Choose the type of your `csv` file, i.e. if it contains text, links to images or links to videos
3. Choose the domain of the data. If it does not have a specific domain, choose `Open Domain`.
4. Choose the type of the document you are uploading. This feature describes the purpose or content of the file, and allows similar content to be grouped together. E.g. if it is 'sentiment analysis', 'relation extraction'.
5. Choose the `csv` file you want to upload.

### Online Sources
1. Select an online source from the existing sources to download data from.
  1. For the [Netherlands Institute of Sound and Vision](http://www.openbeelden.nl/api/), select the number of videos you want to download data for.
  2. For the [Rijksmuseum ImageGetter](https://www.rijksmuseum.nl/en/api), on the following page choose the domain of the images, the type of the images, the number of images to be downloaded and a keyphrase to search for.
2. Please visit the [[Online-Sources]] documentation if you want to add more online sources.

# Pre-process Media
After you have uploaded your data, you will first need to preprocess it to add granularity. This allows you to use your data in CrowdTruth and give it a meaningful structure.

1. On the media page, select `Pre-process Media` under the `Actions` menu.
2. Choose the file you want to configure from the list of uploaded files.
  1. Choose if your uploaded file contains headers
  2. Choose the text delimiter used in the file
  3. Choose what separator is used in the file
  4. Click `Read file` to process the file
3. For your data, you will need to create a content structure. This is unique for each type of document you create. This means that if you later process data of the same type, you will see the same content structure. This allows you to transform different documents into the same content structure.
  1. For each property you want to save, type a name and click `Data Property` to create it.
  2. For the property you created, choose what you want to use as input. This can be text, a number or use a function. A function such as regular expression, word count or term difference allows you to transform your input data.
  3. Choose what column you want to use as input for your data property. If you have selected a function, you will likely need to choose additional settings.
  4. Add additional data properties for all data you want to save. You can group data properties together by adding a property group. In this group you can create new data properties or even property groups. This for instance allows you to create a content structure where you have a group named `terms` with properties `term1`, `term2` and `distance`.
  4. Click `Preview` to see what your content structure will look like with your input data.
4. Click `Save Content` to save your data. This will also save the configuration of your content structure.