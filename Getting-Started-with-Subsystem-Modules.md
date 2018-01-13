# Overview
This document captures the overall steps that need to happen for each subsystem module (which, for the most part, equals each MSP430 or MSP432) on the spacecraft, along with related notes on best-practices, resources available, and common pitfalls.

# Getting Started On New Subsystem Modules
Subsystem module software is in this Git repo, under ./src/ssmods.  Each module is a separate folder in ssmods, with the general title ss_<name>_<subname>.  Do NOT create a new projects/folders in ssmods, or move any of the folders.  The folder layout is designed to work well with Code Composer Studio by setting CCS "Workspace" directory to ssmods itself, and then using Project-->Import CCS Projects... to import all the subsystem module folders, which then become projects in CCS.  Each project is completely set up currently to build with the correct predefined symbols set, particularly those that specify which subsystem module is being built.  Please make sure you don't move the location that binaries are dropped when builds are run - though if you don't know how you would go about doing that, don't worry about it - it's hard to do accidentally.

# Tasks
The general set of tasks when starting work on a new subsystem module includes:
1. Contact **subsystem lead**
  * Make sure the subsystem lead knows you are working on the MSP43x, so you can get from them the latest engineering boards (though you will likely be able to start development just using a Launchpad), get an update on whether new boards are coming (particularly if they have design changes coming down the pike that affects MSP interface points), etc.
  * Also, coordinate via the subsystem lead and CDH lead to make sure you understand which other MSP43x's are on the same board, so you can coordinate with that developer as well.
2. Collect **reference material**
3. Identify **interface points** between MSP43x and board it is installed on
4. **Get acquainted** with the boilerplate code already in the subsystem module project
5. Create **proper definitions** for accessing interface points
6. Write initial wrapper functions (along with any enums and structs, as needed) to **enable core functionality** for the MSP/board
7. Hard-wire a **repeatable "standard behavior"** for initial (and potentially environmental) testing
8. Expose core telemetry information via the backchannel interface to COSMOS
  * Use TLM_SEGMENT constructs to store any data that are destined for the backchannel
  * This work also includes writing the COSMOS packet definitions, as it has to match the layout of your structs/segments perfectly in order to function
9. Enable core commands via the backchannel interface from COSMOS
10. Enable integration with the CAN bus, including all relevant messages sent or received by module





