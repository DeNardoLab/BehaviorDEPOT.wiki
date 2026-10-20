# Analysis Outputs

BehaviorDEPOT saves an analyzed folder for each session. A single-session run
creates `<video-stem>_analyzed` beside the selected video; a batch run creates
an analyzed folder inside each session folder.

## Primary files

| File | Contents |
| --- | --- |
| `Params.mat` | Analysis settings, video metadata, calibration, smoothing, tracked-part names, filters, and classifier parameters. |
| `Tracking.mat` | Raw and smoothed tracking coordinates for each tracked part. |
| `Metrics.mat` | Frame-wise position, distance, velocity, acceleration, movement, and other derived metrics. |
| `Behavior.mat` | Classifier output and, when enabled, spatial or temporal filter results. |

`Params.mat`, `Tracking.mat`, and `Metrics.mat` are written during data
preparation. `Behavior.mat` is written when one or more behavior classifiers
run.

![Example analyzed-output folder showing MAT files and selected figures](images/v1.7/analyzed_outputs.png)

## Data structures

### `Behavior.mat`

`Behavior` contains one field for each classifier selected in the Analysis
Module. Most classifier outputs contain:

- `Bouts`: start and stop frame of each detected bout;
- `Count`: number of bouts;
- `Length`: duration of each bout; and
- `Vector`: binary frame-wise behavior vector.

When custom ROI filtering is enabled, `Behavior.Spatial` contains results for
the selected behavior(s) in each named ROI. When cue-event filtering is
enabled, `Behavior.Temporal` contains results relative to each user-provided
event. These top-level filter fields are present only when the corresponding
option is used.

#### Task-specific classifiers

Arena-specific classifiers, such as Elevated Plus Maze and Open Field, may
also return a `Results` table with task-relevant measures, such as time spent
or entries in named regions. They can also report bout-wise and frame-wise
information for classifier-defined ROIs.

### `Metrics.mat`

`Metrics` contains frame-wise measures derived from the cleaned tracking data:

- `Diff`: frame-to-frame location change for tracked or derived points;
- `Velocity`: velocity at each frame;
- `Acceleration`: acceleration at each frame;
- `Dist`: distance measurements between tracked-point pairs, where available;
- `Location`: selected central location of the animal;
- `Movement`: movement speed in centimeters per second; and
- `DistanceTraveled`: cumulative distance traveled in centimeters.

Available fields depend on the tracked body parts and derived points available
for the session.

### `Params.mat`

`Params` records settings used for the run, including:

- a field for each selected classifier with its parameter values;
- `Video`: video name, frame count, frame rate, and related metadata;
- tracking likelihood cutoff used to replace low-quality tracking data;
- Hampel correction and smoothing settings;
- `px2cm`: pixel-to-centimeter calibration;
- tracked-part names; and
- other analysis settings, such as batch-session and filter configuration.

### `Tracking.mat`

`Tracking` stores the location of each tracked body part:

- `Raw`: pose-estimation data imported from the input tracking file; and
- `Smooth`: coordinates after likelihood handling, correction, and smoothing.

Coordinates are stored as a two-row matrix for each keypoint, where row 1 is
the x coordinate, row 2 is the y coordinate, and columns correspond to video
frames. For example:

```matlab
Tracking.Smooth.Nose
```

## Visual outputs

When selected, BehaviorDEPOT saves figures in the analyzed folder.

- **Behavior-bout plots** show classifier results over the session.
- **Spatiotemporal trajectory maps** show the subject trajectory from the
  beginning to the end of the session, with color indicating time.
- **Behavior-location maps** overlay detected behavior locations on the
  trajectory.

Use these figures for quality control alongside the MAT files, not as a
substitute for reviewing input tracking and classifier settings.

## Use outputs in later modules

The Validation, Optimization, and Data Exploration modules use an analyzed
folder and associated human-annotation (`hB`) file. The Inter-Rater module
uses one or more `hB` files and can optionally include BehaviorDEPOT labels.
See [Support Modules](Support-Modules).
