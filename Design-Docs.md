A working draft the the design for Moppy 2.0

## Overview
The general goals of Moppy 2.0 are:
* To modularize the code a bit (i.e. breaking core functionality into a separate library)
* Improve user experience (i.e. better GUI, easier setup)
* Support more musical devices (e.g. stepper motors, relays, HDDs) on more platforms (e.g. Raspberry Pi, Python)

To that end, the plan is to create slightly more robust message protocol that offloads a tiny bit more logic onto the device-side of things, to free up the controller library to be a little more generic.  The GUI will be rewritten separate from the core logic code, and also allow remote configuration of the receiving devices.  And generally the project is going to be restructured a little to allow contributions for other platforms and instruments.