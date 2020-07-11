# Project Roadmap

## Project Organization

Encourage more people to get involved in the development
* Wiki pages
* Make docs easy to find
* More Discord development sessions
* Contribution guidelines

## Client Windows

### Short Term (~1 month)
* Scan Mode / Multithreading / Internals Overhaul
* Strict adherence to code style guidelines
* Add JSON Sink
* Clangformat package for styling
* Add mitigation for installing Sysmon (use winhttp, see message from Jack)

### Medium Term (2 - 6 months)
* Scan mode improvements
* Modify hunts to contextualize detections
* More Utilities
  * Scheduled Tasks
  * CollectInfo to gather local system info (ie to record stuff like hostname, ip, etc) and add functions (ie to determine if running on a DC)
* Begin agent DLL
* Add `--config` option with YML
* Add Network Sink
* More and improved hunts & mitigations

### Long Term (6+ months)
* Alice in Kernelland
* BaaS (Bluespawn as a [Windows] Service)
* Add support for AMSI
* More and improved hunts & mitigations

### Ongoing/Medium Term Hunts / detection work
* Operation CustomInstruction
* Add these YARA rules https://github.com/sbousseaden/YaraHunts
* T1197 - BITS Jobs
  * https://github.com/harleyQu1nn/AggressorScripts/blob/master/Persistence/Bitsadmin.cna
  * https://github.com/Kudaes/LOLBITS
* T1053 - Scheduled Tasks
* T1504 - PowerShell Profiles
* T1209 - Time Providers
* T1180 - Screensaver
* Phantom DLL Hunt
  * Wsearch (See Hexacorn Beyond the run key 5 for others)
  * https://www.cybereason.com/hubfs/Cybereason%20Labs%20Analysis%20Operation%20Cobalt%20Kitty-Part1.pdf
* Analyze & Implement additional Runkeys from Hexacorn and Autoruns (including AeDebug, Terminal Services, Active Setup, and Taskman)
  * TrustedSec Autorun https://www.trustedsec.com/blog/abusing-windows-telemetry-for-persistence/
  * Read through every Hexacorn blog
  * GINA DLL (slide 167) https://github.com/zerosum0x0/defcon-25-workshop/blob/master/DEFCON25.pdf
* T1027 - Looking for sketchy desktop.ini's https://isc.sans.edu/forums/diary/Desktopini+as+a+postexploitation+tool/25912/
* CLR persistence - https://vxug.fakedoma.in/papers/Common%20Language%20Runtime%20Hook%20for%20Persistence%20_%20Context%20Information%20Security.pdf
* All process command line related hunts (source: event logs process creation command line, and eventually agent DLL)
* T1112 - Modify Registry, https://gist.github.com/Cyb3rWard0g/a4a115fd3ab518a0e593525a379adee3
* T1202 - Indirect Command Execution (ie LOLBINS)
* T1075 - Pass the hash, see sigma
* T1088 - UAC Bypasses
* T1054 - Hosts file tampering
* File Association hunt
* T1113 - (needs API monitoring), screen capture (see conversation with Jack in Discord)
* T1117 - Regsvr32
  * https://github.com/0xpwntester/CB-Threat-Hunting/blob/master/ATT%26CK/T1117%20-%20Regsvr32%20detection
* T1178 and others - Active Directory Persistence - https://adsecurity.org/?p=1929
  * Kerberoasting hunt - https://www.trimarcsecurity.com/post/trimarcresearch-detecting-kerberoasting-activity
    * ensure correct audit is enabled (add to mitigation)
* WMI things [1](https://github.com/bluscreenofjeff/AggressorScripts/blob/master/CCDC/sysinternal-killer.cna), [2](https://pentestarmoury.com/2016/07/13/151/), and other much better references for WMI persistence
* T1158 - Hidden Files/Directories
* Hersey's Gate https://zerosum0x0.blogspot.com/2020/06/heresys-gate-kernel-zwntdll-scraping.html
  * analyze services with .sys endings
* T1137 - Office Application Startup
* [Long term] WMI persistence
* Mitigation: Print Spooler service should be disabled on domain controllers
* PoshC2 IOCs
  * https://labs.nettitude.com/blog/detecting-poshc2-indicators-of-compromise/
  * https://github.com/nettitude/PoshC2_IOCs
* Shell open command persistence described here: https://blog.malwarebytes.com/threat-analysis/2016/07/untangling-kovter/
* Mitigation to Disable SMB Compression

## Client Linux

### Short Term  (~1 month)

### Medium Term (2 - 6 months)

### Long Term (6+ months)


## Server

### Short Term (~1 month)
* Meet to discuss ELK vs other options with Wasabi and David
  * Alternative: support our own API that forwards to a back end, (replace logstash ?)
    * Create our own parser for BLUESPAWN logs
    * Other people can write adapters for other log types
  * At the least: be backend agnostic
* Get SSL for Logstash
* Get WinLogBeats set up with working SSL and Filebeats with BS logs
  * Incorporate into Ansible playbook
* Create ‘First Log In’ scripts to enforce proper credentials and SSL keys
* Document tech stack and general server architecture
* Change Ansible script to use autorun keys instead of service installation

### Medium Term (2 - 6 months)
* Create Logstash parsers to support MITRE stuff
  * More unified BLUESPAWN logging format
* Create basic web gui
* Continue to document scripts and tech stack
* Speak with more stakeholders and professional security admins and active threat hunters about EDRs and the features they need
  * Create feature priority list
* Create simple endpoint control and management
  * Refresh credentials
  * Run specific hunts
  * Deploy mitigations
  * Listing machine info
* Ensure the server is deployable to existing architecture
  * Support existing ELK stuff
  * Support other backends
* Create basic analysis plugins
  * Integrate Sigma rules
  * Create Sigma rules for bluespawn?
* Support more deployment options (design to be easily downloadable from the server)
  * GPO
  * Batch scripts / installers
  * API

### Long Term (6+ months)
* Support more advanced endpoint control
  * Support remediation options from the web server
  * Support firewall configuration from the web server
* Create more analysis plugins
* Support users, groups, and other administration type use cases
  * Extend the backend’s users, eg kibana
* Use parsed MITRE tags to recreate attacks
* Report generation and custom display / views that can be saved to a specific URL
  * For example, go to `myserver/report1` to see a search and visualization of brute force login attacks
* Ensure server can scale to most corporate performance needs
  * Kubernetes, support multiple ELK nodes, load balancers, message queue





