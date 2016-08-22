Welcome to the ATSC_ROUTE wiki!

* Trying to create a ROUTE implementation from the FLUTE implementation.
* We have a basic ROUTE implementation for now. But this feature is mainly for the LEGACY based receivers. We got to somehow make this work with segment-template based signalling. 
* Known issues
* In MSE receiver, using .init segment size to determine the precise boundary. This is ugly and hard-coded. Need to change this.
* In MSE receiver, after playing 14 minutes. Does not loopback. Need to find a way to loopback. So that it plays the video continously non-stop.
* Do not set the ad time to be less than or equal to 5 seconds. For some reason, it does not seem to work. Even after extensive analysis, unable to figure out why.