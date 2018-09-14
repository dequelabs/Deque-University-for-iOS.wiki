## Accessibility Inspector
When testing on the simulator, if you don't attach the Accessibility Inspector to the simulated device, the AT layer may not initialize. Our rules are designed in such a way, where this won't cause false positives, but it will cause fewer reports than expected. 

XCode -> Open Developer Tool -> Accessibility Inspector

Attach it to your simulator.

This can cause:
* False Negatives
* Extra "Needs Review" Items 
* Extra incomplete/not applicable
* Fewer Passing Nodes in Audits

Note: Our automated test run is configured to turn on the Accessibility Inspector automatically!

## Embed Swift Libraries

If you're having trouble linking to the framework, check the following build setting

> Always Embed Swift Standard Libraries = YES