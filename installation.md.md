Each item below has a symptom followed by a list of things to check when troubleshooting the problem.

## Symptom: LED on Caddis device does not flash blue when machine cycles.
* Is LED on at all (red or green)?
  * If no, make sure device has power.
* When a digital multi-meter (DMM) is placed between the +24 VDC signal line and ground, does it show a change from +24 VDC to 0 VDC during the machine cycle?
  * If not, consult with an electrician and/or controls engineer to find out why the signal from the machine is not changing.
  * If signal changes but does not reach at least +18 VDC, the device will likely not detect the machine signal.
  * A change from -24 VDC to 0 VDC will not be detected by a device and a relay must be used to provide +24 VDC.
* Is the device power, device signal, and machine signal all sharing the same ground?

## Symptom: Machine signal triggers cycles on the Caddis device rapidly and/or randomly.
* Is pin 2 on the Caddis 24 VDC input connected the +24 VDC signal?
* Is pin 3 on the Caddis 24 volt input connected to ground?
* Is the device grounded properly?
  * Use a digital multi-meter (DMM) to check between the Caddis signal ground and earth ground. If the reading is anything other than 0.0 VDC, there is a grounding problem.
