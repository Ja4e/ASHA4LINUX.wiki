
I would recommend using this:
python connect2.py -d -r -rof

if debug try use
DEBUG=1 python connect2.py -d -r -rof

append DEBUG=1 to set the env  to output

If the audio is choppy, delayed, or sounds like it is shifting from ear to ear, then your adapter may not be able to keep up with the bandwidth requirements.
Try connecting a single device and see if the quality improves or restart this program it usually fixes for me.

using niceness values can improve the slience when high CPU utilizations, intel user may benefit from this thanks to their crazy overclocking capabilities

-c to remove that GATT trigger to FF i may want to let user to choose and override that set under config, you can use it to control the volume rather controlling them through the desktop. Using that volume control on your desktop can cause lower audio quality you not going to like it
it ranges from 80 to FF

Env overrides the -l set 

make sure -l is appended so env is supported

When the device is unable to connect for extended period of time, for my unit Audiostream from MEDEL just use the applications to "attempt" to update the firmware and after the sucessive connections intercept it before the gui in the screen pops up confirming its done. It was really reliable doing it.
The reason unable to connect for exteneded period of time is unknown. No existing documentations are there online or anywhere. Bluez has the worst documentation I ever had. 

PLEASE DO GO https://github.com/thewierdnut/asha_pipewire_sink.git documentations BEFORE USE

### Required by SIG documentations:

/etc/modprobe.d/bluetooth_asha.conf
options bluetooth enable_ecred=1

/etc/bluetooth/main.conf
PLease do make sure you include these into that main.conf
These configuration items will already already be present, but they are commented out, and have the wrong values. Note that these values are set in units of 1.25ms, so 20 / 1.25 = 16
```
[LE]
# LE default connection parameters.  These values are superceeded by any
# specific values provided via the Load Connection Parameters interface
MinConnectionInterval=16
MaxConnectionInterval=16
ConnectionLatency=10
ConnectionSupervisionTimeout=100
```
I find setting from ConnectionSupervisionTimeout=100 to 2000 to be better in connections

My personal config:
```
TemporaryTimeout = 11
# AudioStreamer creates new mac right after failed conn

DiscoverableTimeout = 0
ControllerMode = le
#This might not even be necessary just igore this if you actually wanted to use this

FastConnectable = true

KernelExperimental = true
ReconnectIntervals=1,1,2,3,5,8,13,21,34,55 # under policy section
```
these may not suitable for all so just ignore them

dont turn on if you uses this ASHA
uncomment in that 
``` /etc/bluetooth/main.conf ```
 command to 
``` Experimental = true ``` 
will cause DBus.Error:org.bluez.Error.Failed: Operation failed with ATT error: 0x48

For people who has MEDEL's latest products it inbuilt low energy capabilities but not for audio streaming but rather for controlling and "find-my" app functionalities, and the audio stream adapter is for ble audio streaming capabilities.

If it's connected sucessfully please do not unpair them because you got the security key to get connect them back, only unpair when your devices refused to connect them back multiple times and then try to attempt to repair them back. Usually for MEDEL's audiostream adapter requires the AudioKey 2 app on your mobile phone in the audiostream section to "update" them connect them back will give you higher chances to get it paired sucessfully usually sucess in one shot, one time, it somehow more reliable than having it your devices restarted multiple times to attempt it connect back.

Usually, if connection returns try to restart this device and try to rerun the script. 
Enable 2M PHY (optional):

Check the existing phys
sudo btmgmt phy

Supported phys: BR1M1SLOT BR1M3SLOT BR1M5SLOT EDR2M1SLOT EDR2M3SLOT EDR2M5SLOT EDR3M1SLOT EDR3M3SLOT EDR3M5SLOT LE1MTX LE1MRX LE2MTX LE2MRX LECODEDTX LECODEDRX

Configurable phys: BR1M3SLOT BR1M5SLOT EDR2M1SLOT EDR2M3SLOT EDR2M5SLOT EDR3M1SLOT EDR3M3SLOT EDR3M5SLOT LE2MTX LE2MRX LECODEDTX LECODEDRX

Selected phys: BR1M1SLOT BR1M3SLOT BR1M5SLOT EDR2M1SLOT EDR2M3SLOT EDR2M5SLOT EDR3M1SLOT EDR3M3SLOT EDR3M5SLOT LE1MTX LE1MRX

copy the Selected phys, and add the new LE2MTX LE2MRX values to it

sudo btmgmt phy BR1M1SLOT BR1M3SLOT BR1M5SLOT EDR2M1SLOT EDR2M3SLOT EDR2M5SLOT EDR3M1SLOT EDR3M3SLOT EDR3M5SLOT LE1MTX LE1MRX LE2MTX LE2MRX


THESE program ARE USUALLY NOT REALLY READY MADE PLEASE DO READ THE COMMENTS IN THE CODE USUALLY STARTS FROM TOP SECTIONS AND RARELY BOTTOM PART

Your configuration is now saved at if it starts from the first time
please do configure them:

# ~/.config/asha_manager/config.json


hmmm medel's DFU has a weird uuid
b2152466-d607-11e8-9f8b-f2801f1b9fd1
https://www.onsemi.com/download/reference-manuals/pdf/device%20firmware%20update%20(dfu)%20guide.pdf
indicates it likely uses RSL10 