# Data Structures

## Behavior
- Behavior.mat - struct containing all behaviors analyzed. Within each behavior struct:
    - Bouts: start and stop frames of each behavior bout
    - Count: number of behavior bouts
    - Length: duration of each behavior bout
    - Vector:  behavior vector across all frames
    - Results: results table for spatial classifiers (e.g. EPM)
    - Spatial: information about each behavior in custom ROIs, if selected
    - Temporal: information about each behavior with respect to user-provided cue file

## Metrics
- Metrics.mat - a struct containing information about speed, movement, and velocity of the tracked parts
    - Diff: contains the location differential across frames for various points
    - Velocity: the velocity at each frame
    - Acceleration: the acceleration at each frame
    - Dist: contains distance measurements between various sets of tracked points (e.g. head and tailbase)
    - Location:  location of animal
    - Movement:  movement speed in cm/sec
    - DistanceTraveled: total distance traveled in cm

## Params

## Tracking
- Tracking.mat - a struct containing the location of each tracked part
    - The first layer of Tracking contains the original information from the tracking spreadsheet
    - Smooth: contains the location of each tracked part after smoothing

# Plots & Figures
## Spatiotemporal Maps
- Spatiotemporal maps plot the trajectory of the subject from the beginning to end of the analyzed session. Color data shows the progression of time.
[Image example]

## Spatiotemporal Maps with Behavior
- These maps include spatiotemporal trajectory with additional symbols representing locations of tracked behaviors.
[Image example]

## Behavior Plots
- These plots show the results of applied behavior classifiers throughout the session.
[Image example]