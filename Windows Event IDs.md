
# Important Windows Event IDs

## Security Log Event IDs

| Event ID | Meaning                                            |
| -------- | -------------------------------------------------- |
| 4624     | Successful logon                                   |
| 4625     | Failed logon                                       |
| 4634     | Logoff                                             |
| 4648     | Logon using explicit credentials                   |
| 4672     | Admin privileges assigned                          |
| 4688     | Process created                                    |
| 4689     | Process exited                                     |
| 4697     | Service installed                                  |
| 4700     | Scheduled task enabled                             |
| 4701     | Scheduled task disabled                            |
| 4702     | Scheduled task updated                             |
| 4719     | Audit policy changed                               |
| 4720     | User account created                               |
| 4722     | User account enabled                               |
| 4723     | Password change attempt                            |
| 4724     | Password reset                                     |
| 4725     | User account disabled                              |
| 4726     | User account deleted                               |
| 4732     | User added to local group                          |
| 4733     | User removed from local group                      |
| 4738     | User account changed                               |
| 4740     | Account locked out                                 |
| 4767     | Account unlocked                                   |
| 4768     | Kerberos TGT requested                             |
| 4769     | Kerberos service ticket requested                  |
| 4771     | Kerberos pre-auth failed                           |
| 4776     | NTLM authentication                                |
| 4781     | Account name changed                               |
| 4798     | User group membership enumerated                   |
| 4799     | Security-enabled local group membership enumerated |
| 4800     | Workstation locked                                 |
| 4801     | Workstation unlocked                               |
| 4946     | Firewall rule added                                |
| 4947     | Firewall rule modified                             |
| 4948     | Firewall rule deleted                              |
| 5156     | Windows Filtering Platform allowed connection      |
| 5157     | Connection blocked                                 |
| 5379     | Credential Manager credentials read                |
| 1102     | Security log cleared                               |

---

## System Log Event IDs

| Event ID | Meaning                           |
| -------- | --------------------------------- |
| 41       | Unexpected shutdown/reboot        |
| 1074     | System shutdown/restart initiated |
| 6005     | Event log service started         |
| 6006     | Event log service stopped cleanly |
| 6008     | Unexpected shutdown               |
| 6013     | System uptime                     |
| 7000     | Service failed to start           |
| 7001     | Service dependency failed         |
| 7009     | Service start timeout             |
| 7011     | Service timeout                   |
| 7034     | Service terminated unexpectedly   |
| 7035     | Service control sent              |
| 7036     | Service started/stopped           |
| 7040     | Service startup type changed      |
| 7045     | New service installed             |

---

## PowerShell Event IDs

| Event ID | Meaning                 |
| -------- | ----------------------- |
| 400      | PowerShell engine start |
| 403      | PowerShell engine stop  |
| 4103     | Module logging          |
| 4104     | Script block logging    |
| 4105     | Command started         |
| 4106     | Command completed       |

---

## Sysmon Event IDs

From [Sysinternals Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon?utm_source=chatgpt.com)

| Event ID | Meaning                         |
| -------- | ------------------------------- |
| 1        | Process creation                |
| 2        | File creation time changed      |
| 3        | Network connection              |
| 5        | Process terminated              |
| 6        | Driver loaded                   |
| 7        | Image loaded                    |
| 8        | CreateRemoteThread              |
| 10       | Process access                  |
| 11       | File created                    |
| 12       | Registry object created/deleted |
| 13       | Registry value set              |
| 15       | File stream created             |
| 17       | Pipe created                    |
| 18       | Pipe connected                  |
| 22       | DNS query                       |
| 23       | File deleted                    |
| 24       | Clipboard changed               |
| 25       | Process tampering               |

---

## Windows Defender Event IDs

| Event ID | Meaning                       |
| -------- | ----------------------------- |
| 1116     | Malware detected              |
| 1117     | Malware action taken          |
| 5001     | Real-time protection disabled |
| 5007     | Defender settings changed     |

---

## Task Scheduler Event IDs

| Event ID | Meaning         |
| -------- | --------------- |
| 100      | Task started    |
| 101      | Task failed     |
| 102      | Task completed  |
| 106      | Task registered |
| 140      | Task updated    |
| 141      | Task deleted    |

---

# Common Blue Screen / Crash IDs

| Event ID | Meaning                   |
| -------- | ------------------------- |
| 1001     | BugCheck (BSOD details)   |
| 41       | Kernel-Power crash/reboot |
| 6008     | Unexpected shutdown       |

