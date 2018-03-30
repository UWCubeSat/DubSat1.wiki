# detect_boards script

## usage
`detect_boards.py` is a python 3 script that creates and assigns environment variables that store COM port assignments for usage with the COSMOS telemetry server.  for best results, run after connecting all boards, then <i>completely</i> restart COSMOS (including launcher).

NOTE: it is only necessary to run the script if you are attempting to connect directly to hardware.

## requirements
- windows
- [python 3](https://www.python.org/downloads/)
  - pyserial (`pip install pyserial`)
  - pywin32 (`pip install pywin32`)
- connected subsystem boards must output meta packets

how help, see [how to install python packages](https://packaging.python.org/tutorials/installing-packages/#id16)

## adding targets
1. edit the `detect_boards.py` script (`DS1Ops\scripts`).  after the import statements you should see some code that looks something like this:
```C
ports_list = [
        None,  #0
        None,  #1
        None,  #2
        None,  #3
        None,  #4
        "PPT",
        "EPSDIST",
        "EPSGEN",
        "EPSBATT",
        "ADCS_ESTIM",
        None,  #10
        "ADCS_SENSORPROC",
        None,  #12
        None,  #13
        None,  #14
        None   #15
    ]
```
2. replace the "None" at the corresponding index of your board with a string to represent its name (e.g. "PPT").  that is all for this file.
3. next, edit the `cmd_tlm_server.txt` file for your subsystem (`DS1Ops\COSMOS\flatsat\config\targets\SUBSYSTEM_NAME`).
4. replace the two instances of `COMXX` with `<%= ENV["FLATSAT_COMPORT_SUBSYSTEM_NAME"] %>`, where `SUBSYSTEM_NAME` is the same string you added to `detect_boards.py`.
5. make sure you run the script again to set your new environment variables.