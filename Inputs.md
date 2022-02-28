# Data Requirements
BehaviorDEPOT requires a video file and associated pose-estimation file for each session to be run.

When performing batch analysis, BehaviorDEPOT accepts a single directory as input. Within the input directory, there should be folders for each session you want to analyze, each containing a video and a pose-estimation file.

## Video Format
- Formats currently supported: MP4 and AVI.  
*Other formats can be added; please contact authors if you have a particular format you would like to have integrated.

## Pose-estimation File
- The default pose-estimation software for BehaviorDEPOT is DeepLabCut (https://github.com/DeepLabCut/DeepLabCut).
- Accepted pose-estimation file formats include CSV and H5.

## Cue File (Optional)
- Input for cue files is required to be a spreadsheet file (.csv, .xlsx), with each event as a row, the start frame in the first column, and the end frame in the second column.