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

## Symptom: The Caddis system shows that a machine is down when it is actually running.
* Is the LED on the device showing solid green, and the device in the web application showing that it is online (not showing the lightning bolt next to the device ID)? Item 3 [here](https://www.lcm2m.com/user-guide-equipment-detail-view/#equipment_detail_view_general_equip_info) shows the location of the device ID in the equipment detail view, and the lightning bolt icon will appear next to this when the device is offline.
  * If the device is offline no input changes from the machine will be recorded. The network problem that is keeping the device from connecting to the LCM2M servers will have to be corrected.
* Is pin 2 on the Caddis 24 VDC input connected the +24 VDC signal?
* Is pin 3 on the Caddis 24 volt input connected to ground?
* If a digital multi-meter (DMM) is placed with the positive lead on pin 2 and the negative/ground lead on pin 3, is the signal high when the machine is running and low when it is idle/down?
* Is the device configured to properly read the signal the machine is sending to it? The _Input Config_ item shown as item 2 [here](https://www.lcm2m.com/user-guide-configuration/#edit_device_dialog) is where this is set. If in doubt about this setting, please contact LCM2M support for guidance.

## Symptom: The LED on the Caddis device periodically turns off, even when it should have power.
* Is the power supply for the Caddis device losing mains power?
  * Consult an electrician to resolve the issue.
* Is the power supply for the Caddis device sized properly?
  * The Caddis device should have around 2 amps of current available from a power supply.
  * If multiple Caddis devices are being run off of one power supply, make sure that the total current draw of the Caddis devices does not exceed the current supplying capacity of the power supply.
* Is the Caddis device grounded properly?
  * It is possible for the Caddis device to be grounded through its DIN rail mount, but this is not recommended. Please be sure that pin 3 on the Caddis device's power connector is also connected to ground.