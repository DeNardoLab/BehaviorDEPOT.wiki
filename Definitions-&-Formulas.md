This page contains the various definitions and formulas used in the BehaviorDEPOT pipeline.

# Keypoint Definitions
- The following definitions are for body parts that are derived from tracked keypoints.

### Tracking.BetwEars = mean(Left Ear + Right Ear)

### Tracking.BetwLegs = mean(Left Leg + Right Leg)

### Tracking.Head = mean(Nose + Left Ear + Right Ear)

### Tracking.Head_Implant = mean(Implant + Left Ear + Right Ear)

### Tracking.MidBack
- If legs are tracked: mean(BetwEars + BetwLegs)
- Otherwise: mean(BetwEars + Tailbase)
- If MidBack is tracked directly as a keypoint, then it will remain unchanged

### Tracking.BetwShoulders = mean(Left Ear + Right Ear + MidBack)

### Tracking.RearBack = mean(Left Leg + Right Leg + Tailbase)

# Metric Definitions
- These definitions describe the metrics calculated from the keypoint tracking info (i.e. DLC).
- These metrics are calculated in the function 'calculateMetrics' (used in the Analysis Module).

## Postural Metrics
### Metrics.degBodypartAngle
- Angles relative to the positive X axis (degrees -180 to +180)
- Equal to arctangent(Keypoint1(Y)-Keypoint2(Y), Keypoint1(X)-Keypoint2(X))
- Units: deg

### Metrics.Dist.KeypointPair
- Distance between two body parts
- Equal to sqrt((Keypoint2(X)-Keypoint1(X))<sup>2</sup>+((Keypoint2(Y)-Keypoint1(Y)<sup>2</sup>)
- Units: cm

## Kinematics
### Metrics.Diff.Keypoint
- Distance change by frame, used to calculate linear velocity and acceleration
- Equal to x(i+1) - x(i) * framerate / resolution
- Units: cm/s

### Metrics.Diff.KeypointAngle
- Angle change by frame, used to calculate angular velocity
- Equal to ((angle(i+1)-angle(i) + 180)/360 – 180)
- Units: deg/frame

### Metrics.Velocity.Keypoint
- Linear velocity of a keypoint
- Equal to sqrt((dx/dt)<sup>2</sup>+(dy/dt)<sup>2</sup>) [Pythagorean Theorem]
- Units: cm/s

### Metrics.Velocity.KeypointAngle
- Angular velocity of a keypoint-based angle calculation
- Equal to ((angle(i+1)-angle(i) + 180)/360 – 180)*framerate [transform range from -180->180 to 0->360]
- Units: deg/s

### Metrics.Acceleration.Keypoint
- Linear acceleration of a keypoint per frame
- Equal to the velocity differential divided by framerate
- Units: cm/s<sup>2</sup>

## Distance Metrics
### Metrics.DistanceTraveled
- Cumulative sum of distance per frame times resolution
- Represents total distance traveled per frame based on central point on body
- Units: cm

# Data Processing Formulas
## Hampel Correction
- A hampel correction is applied to the data to detect outliers.

## Pose-Estimation Smoothing
- Raw pose-estimation data is smoothed using the 'smooth' function in Matlab, which offers the choice of multiple algorithms for smoothing.
- The default method of smoothing is 'LOWESS', described below.
- Smoothing methods can be changed from the GUI.
 
### LOWESS Smoothing
### Other Smoothing Methods

## Behavior Label Smoothing
- A convolution algorithm is applied to raw behavior labels to remove mislabeling due to minor tracking errors.


# Performance Measures
- These definitions describe the performance calculations made when using the BehaviorDEPOT support modules.
- Performance calculations are used in the Validation, Optimization, & Inter-Rater Modules. 

### Precision

### Recall

### F1 Score

### Specificity
