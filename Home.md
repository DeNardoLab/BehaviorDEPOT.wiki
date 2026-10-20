# BehaviorDEPOT

BehaviorDEPOT is an open-source MATLAB toolbox for converting rodent
pose-estimation data into cleaned tracking, behavioral labels, spatial and
temporal filter results, and analysis-ready metrics.

![BehaviorDEPOT v1.7 main app](images/v1.7/behavior-depot-main-app.png)

> **Using v1.7?** Begin with [Installation & Dependencies](Installation-&-Dependencies)
> and [What's New in v1.7](What's-new-in-v1.7).

## First analysis

1. [Install BehaviorDEPOT](Installation-&-Dependencies).
2. [Prepare a video, tracking file, and optional cues](Inputs).
3. Follow the [single-session workflow](Analysis-Module#single-session-workflow).
4. [Understand the output folder](Outputs).

## Batch analysis

Prepare one folder per session, with exactly one supported video and one
matching tracking file in each. Then use the
[batch-session workflow](Analysis-Module#batch-session-workflow). Read the
[batch input rules](Inputs#batch-session-layout) before starting.

## Evaluate or extend a workflow

- [Support Modules](Support-Modules) compare labels, validate classifiers, optimize parameters,
  and explore metrics.
- [Customize BehaviorDEPOT](Customizing-BehaviorDEPOT) explains classifier and
  metric customization.
- [Demo Data](Demo-Data) provides example datasets for learning the workflow.
- [Help & Troubleshooting](Help-&-Troubleshooting) covers common setup and
  input problems.

## Related tools

The [Fear Conditioning Experimental Designer](Fear-Conditioning-Experimental-Designer)
is a separate open-source companion application.
