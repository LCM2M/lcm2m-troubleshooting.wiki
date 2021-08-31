## Symptom: Device is continuously offline in Caddis web app
* Does the device have an IP address? This can be checked on the [Network Status tab](https://www.lcm2m.com/user-guide-configuration/#network_status_tab) under the _IP Address_ value.
  * If the device does not have an IP address, click to switch to the [Network Setup tab](https://www.lcm2m.com/user-guide-configuration/#network_setup_tab) and check whether the device is configured for _DHCP_ or a _STATIC_ ip address.
    * If _DHCP_ is selected, check with your IT service provider to ensure that your network is configured properly for the device to be given an IP address.
    * If _STATIC_ is selected, check with your IT service provider to ensure that the IP address information is correct.
* Is the device on wifi?
  * Is the wifi signal for the device at 70% or above? You will need to refer to the [Network Status tab](https://www.lcm2m.com/user-guide-configuration/#network_status_tab) _Signal Strength_ value to view this metric.
* Does your network include a firewall?
  * If yes, please review the [preinstall checklist](https://www.lcm2m.com/portfolio-item/pre-install-guide/#network) to make sure that the appropriate addresses are whitelisted and the appropriate ports are open.
* Is it an Ethernet device?
  * Check your Ethernet network infrastructure.

## Symptom: LED on device is green, but flashes green constantly or periodically
* See the previous entry.

## Symptom: Device Network Connection Is Stable But Device Is Still Offline.
* Is the device LED flashing green?
  * This confirms that the device is trying to connect, but cannot. Follow the steps below to help resolve the issue.
* Does the device have an IP address? This can be checked on the [Network Status tab](https://www.lcm2m.com/user-guide-configuration/#network_status_tab) under the _IP Address_ value.
  * If the device does not have an IP address, click to switch to the [Network Setup tab](https://www.lcm2m.com/user-guide-configuration/#network_setup_tab) and check whether the device is configured for _DHCP_ or a _STATIC_ ip address.
    * If _DHCP_ is selected, check with your IT service provider to ensure that your network is configured properly for the device to be given an IP address.
    * If _STATIC_ is selected, check with your IT service provider to ensure that the IP address information is correct.
* Is the device on wifi?
  * Is the wifi signal for the device at 70% or above? You will need to refer to the [Network Status tab](https://www.lcm2m.com/user-guide-configuration/#network_status_tab) _Signal Strength_ value to view this metric.
* Does your network include a firewall?
  * If yes, please review the [preinstall checklist](https://www.lcm2m.com/portfolio-item/pre-install-guide/#network) to make sure that the appropriate addresses are whitelisted and the appropriate ports are open.

## Symptom: Device LED blinks red for a time, then reverts back to solid red.
* Does the device have an IP address? This can be checked on the [Network Status tab](https://www.lcm2m.com/user-guide-configuration/#network_status_tab) under the _IP Address_ value.
  * If the device does not have an IP address, click to switch to the [Network Setup tab](https://www.lcm2m.com/user-guide-configuration/#network_setup_tab) and check whether the device is configured for _DHCP_ or a _STATIC_ ip address.
    * If _DHCP_ is selected, check with your IT service provider to ensure that your network is configured properly for the device to be given an IP address.
    * If _STATIC_ is selected, check with your IT service provider to ensure that the IP address information is correct.
* Is the device on wifi?
  * Is the wifi signal for the device at 70% or above? You will need to refer to the [Network Status tab](https://www.lcm2m.com/user-guide-configuration/#network_status_tab) _Signal Strength_ value to view this metric.
* Does your network include a firewall?
  * If yes, please review the [preinstall checklist](https://www.lcm2m.com/portfolio-item/pre-install-guide/#network) to make sure that the appropriate addresses are whitelisted and the appropriate ports are open.

## Symptom: The Wifi network the Caddis device was on was removed or had its SSID (name) changed, now the Caddis device will not connect.
* Use a non-conductive object to press the [bottom recessed button](https://www.lcm2m.com/wp-content/uploads/2019/07/button_on_caddis_device.png) on the Caddis device for 5 seconds and then release.
  * The LED should turn red within 10 seconds and the access point for the Caddis device should appear on in the list of available wireless networks on your laptop or phone within 2 minutes.
* Follow the [Getting a New Device Online](https://www.lcm2m.com/portfolio-item/getting-a-new-device-online/) documentation to connect to the new wireless network.

## Symptom: Once the Caddis device is added to the network, it causes problems with another device or set of devices.
* The most likely cause of this is an IP address conflict.
  * Is the IP address of the Caddis device correct for your network? You can view the [Network Status tab](https://www.lcm2m.com/user-guide-configuration/#network_status_tab) to see what the _IP Address_ is.
    * Confirm with your IT service provider that this is the correct IP address and is not being used.
    * Disconnect the Caddis device from power so that it cannot connect to the network, and then confirm with your IT service provider that any device with the same IP address is off the network.

## Symptom: The Caddis device never shows above a 50-60% Wifi signal strength.
* Manufacturing environments can be very challenging for wifi based devices. Below is a (non-exhaustive) list of things that can cause problems with wifi signals. If the problem persists and dropping an Ethernet cable to the device is an option, please contact a Caddis sales representative to ask about swapping out your wifi based device for an Ethernet based one.
  * Moisture absorbs radio signals at the frequencies that wifi operates in. Excessive moisture or wet materials in an environment can decrease wifi signal range.
  * Concrete between the device and a wireless access point. Concrete holds moisture, which absorbs the radio signal's power in some cases.
  * Metal between the device and a wireless access point, and excessive metal in the environment (i.e. the building is a metal building with metal walls).
  * Electrical interference from other radio equipment, or equipment such as EDMs, hydraulic pumps, high voltage contactors, etc.