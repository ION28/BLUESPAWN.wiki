# Mitigations
BLUESPAWN has the capability to apply settings to a system in order to make it more secure. This is done through mitigation mode.

## What are Mitigations
In BLUESPAWN, mitigations refer to general area of security settings that can be applied. For example, ensuring a system has proper auditing or hardening settings for MySQL may be a mitigation. Each mitigation in BLUESPAWN has a name corresponding to either a software to be hardened or a MITRE ATT&CK Mitigation, along with a brief description describing what it does. Each mitigation also has exactly one associated software, either the base OS or another software product. While hardening non-default services may fall under a MITRE ATT&CK mitigation, it is instead given its own BLUESPAWN mitigation.

Mitigations consist of some number policies, which refer to a single setting or change to be applied. For example, a mitigation policy may require that a particular registry value hold a certain value. Each policy may set a minimum or maximum software version for the associated mitigation's software. For example, if one setting is required up until version 5.3, and after that it is deprecated in lieu of another setting, one policy could apply the older setting if the version is below 5.3 and another could apply the newer setting after 5.3. 

## Enforcing and Auditing Mitigations
...