Welcome to the psec4a_evm wiki!

PSEC4A evaluation board software -- for linux systems

This is linux-based software (Ubuntu tested) for the PSEC4A eval board. It is written in python and tested using Python 2.7

#### 1) Prerequisites and Python packages:
* libusb-dev (need 'development headers' for USB interface)
* PyUSB (version 1.0.2)
* numpy (version 1.14.2)
* h5py (for data logging, version 2.2.1)

#### 2) Powering board
* Run using 5V, either using DC supply or USB phantom power

#### 3) Setting up
* USB Device Vendor and Product ID are defined in usb_device.py. Get by running:
```
$ lsusb
Bus 002 Device 005: ID 6672:2920  
'''
Add USB device read/write privileges to non-sudo user [optional step]:

Put the following line in the file [or create this file] /etc/udev/rules.d/uclab.rules:
```
SUBSYSTEM=="usb", ENV{DEVTYPE}=="usb_device",SYSFS{idVendor}=="6672" , SYSFS{idProduct}=="2920", MODE="0666"
```

and then

```
sudo udevadm control --reload-rules
```



