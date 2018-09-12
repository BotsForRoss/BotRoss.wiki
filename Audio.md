BotRoss cannot play audio through the 3.5 mm jack. This is because PyCNC uses the PWM hardware peripheral as a clock for the stepper motor pulses, and this same peripheral is used for the 3.5 mm jack. However, BotRoss can still play audio over bluetooth and HDMI.

Here is the short version of this [guide](https://www.sigmdel.ca/michel/ha/rpi/bluetooth_01_en.html) on how to set up bluetooth on a RPi3 with Raspbian Stretch Lite, headless.


### Prepare

The bluetooth support that comes with Raspbian Stretch must first be patched with the following commands.
This step is already done by the [setup script](https://github.com/BotsForRoss/BotRoss/blob/master/setup_pi.sh).
```bash
sudo apt-get update && sudo apt-get upgrade -y
sudo sed -i 's|^ExecStart=/usr/lib/bluetooth/bluetoothd$|ExecStart=/usr/lib/bluetooth/bluetoothd --noplugin=sap|' \
    /lib/systemd/system/bluetooth.service
sudo adduser pi bluetooth
sudo apt install bluealsa -y
```


### Connect

Use `bluetoothctl` to connect to a new device. Replace `AA:BB:CC:DD:EE:FF` with the MAC address of your device, which should be displayed after `scan on`.
```
bluetoothctl
scan on
pair AA:BB:CC:DD:EE:FF
trust AA:BB:CC:DD:EE:FF
connect AA:BB:CC:DD:EE:FF
exit
```

For example:
```
pi@raspberrypi:~ $ bluetoothctl
[NEW] Controller B8:27:EB:FD:C2:6F raspberrypi [default]
[bluetooth]# scan on
Discovery started
[CHG] Controller B8:27:EB:FD:C2:6F Discovering: yes
[NEW] Device E9:08:EF:14:80:D9 MPOW-059
[bluetooth]# pair E9:08:EF:14:80:D9
Attempting to pair with E9:08:EF:14:80:D9
[CHG] Device E9:08:EF:14:80:D9 Connected: yes
[CHG] Device E9:08:EF:14:80:D9 UUIDs: 00001108-0000-1000-8000-00805f9b34fb
[CHG] Device E9:08:EF:14:80:D9 UUIDs: 0000110b-0000-1000-8000-00805f9b34fb
[CHG] Device E9:08:EF:14:80:D9 UUIDs: 0000110c-0000-1000-8000-00805f9b34fb
[CHG] Device E9:08:EF:14:80:D9 UUIDs: 0000110e-0000-1000-8000-00805f9b34fb
[CHG] Device E9:08:EF:14:80:D9 UUIDs: 0000111e-0000-1000-8000-00805f9b34fb
[CHG] Device E9:08:EF:14:80:D9 ServicesResolved: yes
[CHG] Device E9:08:EF:14:80:D9 Paired: yes
Pairing successful
[CHG] Device E9:08:EF:14:80:D9 ServicesResolved: no
[CHG] Device E9:08:EF:14:80:D9 Connected: no
[bluetooth]# trust E9:08:EF:14:80:D9
[CHG] Device E9:08:EF:14:80:D9 Trusted: yes
Changing E9:08:EF:14:80:D9 trust succeeded
[bluetooth]# connect E9:08:EF:14:80:D9
Attempting to connect to E9:08:EF:14:80:D9
[CHG] Device E9:08:EF:14:80:D9 Connected: yes
Connection successful
[CHG] Device E9:08:EF:14:80:D9 ServicesResolved: yes
[MPOW-059]# exit
[DEL] Controller B8:27:EB:FD:C2:6F raspberrypi [default]
```


### Play audio

Configure `aplay` to automatically output to the device.

Create a file in `/root/` called `.asoundrc`:
```
pcm.!default {
  type plug 
  slave.pcm {
    type bluealsa
    device "AA:BB:CC:DD:EE:FF"
    profile "a2dp"
  }
}
```

Play audio with `sudo aplay something.wav`

To use aplay without sudo, copy `.asoundrc` into `~` instead.

### Volume control

`alsamixer -D bluealsa`