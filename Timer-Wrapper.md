# Overview
The timer wrapper is designed to abstract away the complicated bits of using timers on the MSP430FR5994 (and eventually, the MSP432, used in the ADCS system).

# General Requirements
A successful, complete timer wrapper will include the following:
* A given subsystem module (MSP43x) must be able to track different time durations at the same time
  * Only **one timer peripheral** instance (e.g. TimerA2) should be used to service ALL durations
  * The user code should be able to refer to the different durations it cares about with **an opaque "handle"**, NOT a timer value
  * A **maximum of 8** separate durations should be supported by the wrapper
* The timer wrapper must be optimized such that:
  * **Only durations that are actively in-use** - i.e. have been requested by user code and not released - will contribute to the runtime overhead of the wrapper.
  * Interrupt call frequency must be managed carefully so that interrupts are triggered with **only as high a frequency as necessary**, and no more
  * As with all code relying on interrupts, care must be taken to **minimize the calculations or other work performed while running at "interrupt level"** (in other words, in the actual interrupt handler, or functions called directly or indirectly from the interrupt handler)
* Two separate APIs (function or set of functions meant to be called by the user code) should be provided:
  1. **Polling-based** timer
      * Resolution required:  1 millisecond
      * Acceptable error:  -0ms / +10ms 
  2. **Callback** timer
      * Resolution required:  0.1 millisecond (100 us)
      * Acceptable error:  -0us / + 300us

Note that the resolution and acceptable error margins in generally SHOULD allow the use of the 32.768kHz ACLK on the MSP43x device, which in turn should keep interrupt call rates to a reasonable level.  The asymmetry to the error bounds are important to remember, however:  timers in general must NOT "go off" early, under any circumstances.

Also, note that the "callback" timer is also known as the "interrupt timer", but both APIs will need to use interrupts, so the language has been changed to be more clear.

# API Details
## Polling-Based Timer
Some stuff



