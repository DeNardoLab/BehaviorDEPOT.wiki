# Prepare Inputs

Each analysis session needs one video and one pose-estimation file. Cue files
and human annotations are optional.

## Video and tracking files

| Input | Supported format | Notes |
| --- | --- | --- |
| Video | `.mp4`, `.avi` | Use the recording that corresponds to the tracking output. |
| DeepLabCut tracking | `.csv`, `.h5` | Select the matching tracking type in the app. |
| SLEAP tracking | Converted through the included import workflow | See the tracking-type options in the app. |
| Cue events | `.csv`, `.xlsx` | Column 1 is the start frame; column 2 is the stop frame. |

## Single-session layout

Video and tracking files may be stored anywhere. During analysis, select the
matching tracking file and video. The result folder is created next to the
video as `<video-stem>_analyzed`.

![Example session files: video, tracking, optional cue, annotations, and the analyzed output folder](images/v1.7/pipeline_inputs.png)

## Batch-session layout

Select one batch root folder. Each immediate session folder must contain:

![Valid batch root with two session folders](images/v1.7/batch-folder-layout.svg)

BehaviorDEPOT expects exactly one `.mp4` or `.avi` video and one tracking file
of the selected type per session folder. A cue CSV must contain `cue` in its
filename. Remove unrelated candidate videos or tracking files before running;
v1.7 stops and reports an ambiguity rather than choosing silently.

## Human annotations (`hB`)

Support Modules use frame-wise human annotations converted to an `hB` file.
Prepare a CSV or MAT table with start frame in column 1, stop frame in column
2, and behavior label in column 3. In the app, select **Convert Human
Annotations**, choose the table, and enter the video frame count. The converted
`hB` file is saved beside the source table.

Next: [Run an analysis](Analysis-Module) or [use Support Modules](Support-Modules).
