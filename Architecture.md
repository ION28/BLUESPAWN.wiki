BLUESPAWN consists of three main modules - Hunt, Monitor, and React. Each of these modules, while a largely self-contained project, will have a way to interact with other modules. For example, Monitor may notice something fishy going on and notify Hunt. Hunt could then perform a deeper analysis of the suspicious file or process, and depending on its decision, inform React that something must be done about it.

Each module consists of multiple sub-modules.

Sub-modules in Hunt:
* Registry
* Processes
* Services
* File System
* Drivers

Sub-modules in Monitor
* Logging
* Network
* ETW
* SDDT Hooking via Kernel Mode Driver
* File System Minifilter Driver

Sub-modules in react:
* Registry
* Processes
* Services
* File System
* Drivers