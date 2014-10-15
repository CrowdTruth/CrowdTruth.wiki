In this template the goal is to provide flower annotations in images.

## Annotation setting
The workers are given an image that has a high chance of depicting flowers. They are asked to identify all the flowers that appear by surrounding each flower with a box, and to fill in their names, the total number of flowers and the number of different flower types depicted.

## Result vector
The crowd answers are stored in a vector which captures each selection of the crowd as following: each different flower name with the number of selections `[FT1, FT2, … , FTn]`

## Possible adaptations of this template
This template could be also executed in a global version: tag flowers by giving only the name and the type and without surrounding the flowers with boxes.

## With bounding box
<p align="center">
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/Images/WithBoundingBox/imageTaggingWithBoundingBox1.png' />
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/Images/WithBoundingBox/imageTaggingWithBoundingBox2.png' />
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/Images/WithBoundingBox/imageTaggingWithBoundingBox3.png' />
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/Images/WithBoundingBox/imageTaggingWithBoundingBox4.png' />
</p>

## Without bounding box </h3>       
<p align="center">
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/Images/WithoutBoundingBox/imageTaggingWithoutBoundingBox1.png' />
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/Images/WithoutBoundingBox/imageTaggingWithoutBoundingBox2.png' />
<img src='https://github.com/CrowdTruth/CrowdTruth/blob/master/public/images/templates/Images/WithoutBoundingBox/imageTaggingWithoutBoundingBox3.png' />
</p>