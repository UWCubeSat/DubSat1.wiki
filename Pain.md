# Painful bugs and how to fix them

## Out of memory

Mysterious bugs can occur when the MSP is near full RAM utilization. You might track down a line of code that causes an unrelated variable in another file to change.

Check the project's memory allocation in Code Composer Studio (CCS) by navigating to View --> Memory Allocation.

![](https://i.imgur.com/fEsV8V3.png)

At 93% RAM allocated or higher, changes to the GPS code seem to cause unrelated issues with the MSP's temperature sensor, photodiode timers, and debugTool's action handlers.

### Steps to reproduce

* `git checkout 4f4921adce1de2f695535b42e64f9c6124c98978`
* Disable the photodiodes by setting `ENABLE_PHOTODIODES` to 0 in `adcs_sensorproc_main.c`
* Set a breakpoint at line 342 of `debugtools.c`
* Run the code with the GNSS receiver and sun sensor installed
* Enable GPS through COSMOS
* Disable GPS through COSMOS
* See that the `entityCount` variable in the `debugInvokeActionHandler` function of `debugtools.c` is now set to 0
* The command will not be handled and so the GPS will fail to disable

### Solution

Use less RAM. The example above was fixed by lowering `FLEX_ARRAY_BUFFER_LENGTH` in `gps.h` from 500 to 100, thus lowering the RAM utilization from 93% to 83%.


***


## `debugPrintF` fails to insert variables

`debugPrintF` will not insert some formatted variables if `printf` support is not set to full. For example:

```C
debugPrintF("value: %u", 123); // output is "value: " (123 is missing!)
```

### Solution

Right click the project and navigate to Properties -> Build -> MSP430 Compiler -> Advanced Options -> Language Options.

Set the level of printf/scanf support to full.

![](https://i.imgur.com/thhn5ee.png)