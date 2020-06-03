# Introduction
BLUESPAWN is an active defense and Endpoint Detection and Response (EDR) tool designed to be operated by a technical expert to detect, identify, and eliminate malicious activity from a Windows machine. It consists of a client with three modes:

* **Hunt**: actively hunt for malware on a Windows machine. These are all attached to specific MITRE attack techniques.
* **Monitor**: passively operate in the background and monitor for suspicious activity. This mode launches a hunt when something is detected.
* **Mitigate**: reduces the risk present on a Windows system by looking for weak security policies and settings, then helping an operator fix them.

If you want to contribute to BLUESPAWN or are interested in how it works, please refer to our [contributing](contributing) or [architecture](architecture) pages.

# Using BLUESPAWN
Download BLUESPAWN binary [here](https://github.com/ION28/BLUESPAWN/releases), then open an Administrative Command Prompt and navigate to the binary.

### Hunt
Hunts can be run at three levels (**Cursory**, **Normal**, and **Intensive**) which each look for threats at a varying level of thoroughness.

```cmd
# Run a basic hunt
BLUESPAWN-client.exe --hunt -l Normal --reaction=carve-memory,log,remove-value --log=console,xml --debug
```
This command will run all the implemented hunts at the normal level. These hunts will print information about anything suspicious they find, but will not actively do anything about them. More information can be found [here](hunts). Other examples of running hunts:

```cmd
BLUESPAWN-client.exe --hunt -l Cursory --hunts=TXXX,TXXX
BLUESPAWN-client.exe --hunt -l Cursory --exclude-hunts=TXXX,TXXX
```

### Monitor
```cmd
BLUESPAWN-client.exe --monitor -l Normal --reaction=carve-memory,log,remove-value --log=console,xml
```

## Mitigate
```cmd
BLUESPAWN-client.exe --mitigate=enforce
```