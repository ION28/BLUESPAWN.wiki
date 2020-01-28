## Introduction
BLUESPAWN is an active defense and Endpoint Detection and Response (EDR) tool designed to be operated by a technical expert to detect, identify, and eliminate malicious activity from a Windows machine. It consists of a client with three modes:

* **Hunt**: actively hunt for malware on a Windows machine. These are all attached to specific MITRE attack techniques.
* **Monitor**: passively operate in the background and monitor for suspicious activity. This mode launches a hunt when something is detected.
* **Mitigate**: reduces the risk present on a Windows system by looking for weak security policies and settings, then helping an operator fix them.

If you want to contribute to BLUESPAWN or are interested in how it works, please refer to our [contributing](contributing) or [architecture](architecture) pages.

## Using BLUESPAWN
Download BLUESPAWN binary [here](https://github.com/ION28/BLUESPAWN/releases), then open an Administrative Command Prompt and navigate to the binary.

### Hunt
```cmd
# Run a basic hunt
.\BLUESPAWN.exe --hunt -l Cursory
```
This command will run all the implemented hunts at the cursory level. These hunts will print information about anything suspicious they find, but will not actively do anything about them. More information can be found [here](hunts)

### Monitor
```cmd
# Coming soon
```

## Mitigate
```cmd
# Coming soon
```

## Hunting Malware
Below is an overview of the hunts in BLUESPAWN, a description and the MITRE attack technique it's based on.

| Name | MITRE Attack | Description |
|:---:|:---:| ---
| Winlogon Helper DLL | T1004 | [Checks registry for DLL persistence through Winlogon Helper](Hunts#T1004) |
| Logon Scripts | T1037 | [Checks for logon script registry keys](Hunts#T1037) |
| New Service | T1050 | [Checks for service installation events](Hunts#T1050) |
| Registry Autoruns | T1060 | [Checks the registry for run keys and startup folders](Hunts#T1060) |
| Web Shells | T1100 | [Checks local file system for possible web shells](Hunts#T1100) |
| Security Support Provider | T1101 | [Checks registry for DLL persistence through LSA-loaded DLLs](Hunts#T1101) |
| AppInit DLLs | T1103 | [Checks registry for DLL persistence through AppInit](Hunts#T1103) |
| Authentication Package | T1131 | [Checks registry for DLL persistence through authentication packages](Hunts#T1131) |
| Application Shimming | T1138 | [Checks registry for persistence through application shimming](Hunts#T1138) |
| AppCert DLLs | T1182 | [Checks registry for DLL persistence through AppCert](Hunts#T1182) |