BLUESPAWN consists of three main modules - Hunt, Monitor, and React. Each of these modules, while a largely self-contained project, will have a way to interact with other modules. For example, Monitor may notice something fishy going on and notify Hunt. Hunt could then perform a deeper analysis of the suspicious file or process, and depending on its decision, inform React that something must be done about it.

Each module consists of multiple sub-modules.

## Project Structure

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
    * `Techniques.(h/cpp)`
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
    * `ConsoleOutput.(h/cpp)`
    * `FileOutput.(h/cpp)`

## Module Relationship
* A Hunt can be customized by Tactic, Data Source, Verbosity, Reaction Type, Aggressiveness.
    * Tactic - `{Initial Access, Execution, Persistence, Privilege Escalation, Defense Evasion, Credential Access, Discovery, Lateral Movement, Collection, Command and Control, Exfiltration, Impact}`
    * Data Source - `{Configuration-Settings,  File System, Processes}`
        * MITRE Data Sources - `{Windows Event Logs, Anti-virus, Binary File Metadata, Data Loss Prevention, DLL Monitoring, Loaded DLLs, Malware Reverse Engineering, Netflow/Enclave Netflow, Network Intrusion Detection System, Network Protocol Analysis, SSL/TLS Inspection, System Calls}`
    * Verbosity - `{{Good, Bad, Good + Bad}, {Item, Item + Detail}`
    * Reaction Type
    * Aggressiveness - `{Cursory, Moderate, Careful}`
* A Technique should have 3 levels of aggressiveness (see above).
* Logging output can take the following forms: `{Regular, Markdown, JSON, XML}`