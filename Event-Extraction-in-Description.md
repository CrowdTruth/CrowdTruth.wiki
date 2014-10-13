In this template the goal is to identify events and event role fillers in video metadata description.

## Annotation setting
The workers are given the description of a video. They are asked to highlight each event or event role filler that appears in the video description.

## Result vector
The crowd answers are stored in a vector which captures each selection of the crowd as following: each different annotation with the total number of selections `[EvA1, EvA2, … , EvAn]`

## Possible adaptations of this template:</strong>This template could be executed in 3 versions: (1) ask only for event annotations or one event role filler at a time, (2) ask to confirm or reject machine annotations (named or common entities extracted by various NLP tools), (3) cluster the annotations in events, periods, participants and locations.