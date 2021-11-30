scientisst-sense-api-python
=================
The ScientISST SENSE Python API.

Sub-modules
-----------
* scientisst.exceptions
* scientisst.frame
* scientisst.scientisst
* scientisst.state

sense.py
---------
Script that facilitates the use of the Python API.
Using this tool you can easily change the device's address, sampling rate, and channels.

The script also implements methods for:
- saving the data into a `.csv` file using a secondary thread
- stream the device data using Lab Streaming Layer (LSL)

Below is the `help` output of `sense.py`, which should get you started.
```
$ python sense.py -h

usage: sense.py [args] address

description: The program connects to the ScientISST Sense device and starts an acquisition, providing the option to store the received data in a .csv file.

positional arguments:  address               Linux: bluetooth MAC address, Mac: serial port address, Windows: bluetooth serial COM port

optional arguments:
  -h, --help            show this help message and exit
  -f FS, --frequency FS
                        sampling frequency, default: 1000
  -c CHANNELS, --channels CHANNELS
                        analog channels, default: 1,2,3,4,5,6
  -d DURATION, --duration DURATION
                        duration in seconds, default: unlimited
  -o OUTPUT, --output OUTPUT
                        write report to output file, default: None
  -s, --lsl             stream data using Lab Streaming Layer protocol
  -q, --quiet           don't print ScientISST frames
  -v, --verbose         log sent/received bytes
```