BLUESPAWN consists of three main modules - Hunt, Monitor, and React. Each of these modules, while a largely self-contained project, will have a way to interact with other modules. For example, Monitor may notice something fishy going on and notify Hunt. Hunt could then perform a deeper analysis of the suspicious file or process, and depending on its decision, inform React that something must be done about it.

Each module consists of multiple sub-modules.

* Hunt
    * Configuration-Settings
        * `CollectInfo.(h/cpp)`
        * `Registry.(h/cpp)`
        * `Services.(h/cpp)`
        * `Drivers.(h/cpp)`
    * FileSystem
        * `FileSystem.(h/cpp)`
    * ProcessAnalyze
    * `Hunt.(h/cpp)`
* Monitor
    * FileMonitor (File System Minifilter)
    * ProcessMonitor
    * RegistryMonitor
    * UserHooking
    * ETW??
    * SSDTHooking??
* React
* BLUESPAWN (main)
    * BLUESPAWN.cpp
* Logging
    * `Output.(h/cpp)`