Welcome to the psec4a_evm wiki!

PSEC4A evaluation board software -- for linux systems

This is linux-based software (Ubuntu tested) for the PSEC4A eval board. It is written in python and tested using Python 2.7

#### 1) Prerequisites and Python packages:
* libusb-dev (need development headers for USB interface)
* PyUSB (version 1.0.2)
* numpy (version 1.14.2)
* h5py (for data logging, version 2.2.1)

#### 2) Powering board
* Run using 5V, either using DC supply or USB phantom power

#### 3) Setting up
* USB interface: Device Vendor and Product ID are defined in usb_device.py. Get the appropriate VID/PID by running:
  ```
  $ lsusb
  Bus 002 Device 005: ID 6672:2920  
  ```
  Add USB device read/write privileges to non-sudo user [optional step]:

  Put the following line in the file [or create this file] /etc/udev/rules.d/uclab.rules:
  ```
  SUBSYSTEM=="usb", ENV{DEVTYPE}=="usb_device",SYSFS{idVendor}=="6672" , SYSFS{idProduct}=="2920", MODE="0666"
  ```

  and then

  ```
  sudo udevadm control --reload-rules
  ```

* PSEC4A settings: Default settings defined in EVM Class (evm.py) in function set_default_config().

  Default functions:

  * ```setReadoutMode(arg)``` where arg=0 for all 1056 samples, arg=1 [default] for ping pong 528 samples

  * ```setXferResetMode(arg)``` where arg = 0 for no reset of storage caps, arg=1 [default] for resetting storage caps before writing from primary sample cells

  * ```setComparatorBias(arg)``` where arg is a 10 bit integer setting PSEC4A DAC controlling ADC comparator bias

  * ```setXferBufBias(arg)``` where arg is a 10 bit integer setting PSEC4A DAC controlling primary->storage array buffer bias

  * ```setRampCurrentBias(arg)``` where arg is a 10 bit integer setting PSEC4A DAC controlling slope of ADC ramp 

  * ```setRampBufBias(arg)``` where arg is a 10 bit integer setting PSEC4A DAC controlling per-sample cell buffer of ramp signal

  * ```setXferResetVoltage(arg)``` where arg is a 16 bit integer setting external DAC which sets voltage on return node of the storage capacitor. Storage capacitor is reset to this value if ```setXferResetMode(1)``` is called. Value also influences leakage of stored charge.

  * ```setPedestalVoltage(arg)``` where arg is a float specifying a voltage between 0.0 and 1.2, sets external DAC to pedestal voltage. Default is 0.7 V.



  Run ```python evm.py``` to display board info and to apply default configurations

#### 3) Make DC pedestal calibration file

* Run ```python take_ped.py``` to generate output file pedestals.dat. The pedestal voltage can also be changed by editing ```take_ped.py``` 

* The file ```ped_scan.py``` runs a DC pedestal scan and can save data to an output file (edit to specify output file name). A PSEC4A output ADC code-to-voltage look-up-table (LUT) can be generated using the function ```makeCountToVoltage(infile, outfile)``` in ```evm.py```

  NOTE: the pedestal scan output and LUT file is not yet included in any data logging code

#### 4) logging data

* A simple data logging script is included: ```log_data.py```.The h5py library is used for saving datasets
  
  run as: ```python log_data.py test 100``` which saves 100 events to ```test.hd5```

  NOTE: only software triggers are implemented at this point

* The file ```plot_data_example.py``` can be used as an example of how to read the .hd5 datafile





