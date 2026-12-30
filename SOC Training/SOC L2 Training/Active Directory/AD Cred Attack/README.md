# 🔐 Detecting Active Directory Credential Attacks

## 🎯 Overview
In this room, I used Splunk to investigate different credential-access techniques targeting Active Directory. I analyzed Windows Security and Sysmon events to identify suspicious activity and understand how attackers attempt to steal domain credentials.

## 🔍 What I Investigated

- **Kerberoasting:** Analyzed Event ID `4769` to identify unusual Kerberos service ticket requests, RC4 encryption usage, and suspicious request patterns.
- **AS-REP Roasting:** Investigated Event ID `4768` to identify accounts with Kerberos preauthentication disabled and examined related authentication activity.
- **LSASS Credential Dumping:** Used Sysmon Event ID `10` to investigate processes accessing `lsass.exe`, focusing on `GrantedAccess` and `CallTrace`.
- **DCSync:** Analyzed Event ID `4662` to identify suspicious directory replication activity and correlated it with Event ID `4624` to investigate the source.
- **NTDS.dit Extraction:** Examined Sysmon Events `1` and `11` to investigate suspicious process execution, shadow-copy activity, and file creation related to Active Directory database extraction.

## 🛠️ Tools & Techniques
- Splunk
- Windows Security Event Logs
- Sysmon
- Active Directory
- Kerberos Authentication
- Event Log Analysis
- Credential Access Detection
- MITRE ATT&CK

## 📸 Screenshots

### Account Affected by AS-REP Roasting

![ASREP](./AnamolyDetection(RC4).png)

---

### Account That Performed Kerberoasting

![kerberoasting](./AccountPerformedKerberosting.png)

---

### Process That Accessed LSASS

![process](./EveryProcessAccessLsass.png)

---

### GrantedAccess Value Used to Access LSASS 

![value](./GrantedAcessValue.png)

---

### User Who Performed the DCSync Attack

![DCSync](./UserPerfomedDCSyncAttack.png)

---

### Result

![Result](./Result.png)

---


## 📚 Key Takeaways
- Understood how Kerberoasting and AS-REP Roasting target Kerberos authentication.
- Learned how to identify suspicious processes accessing LSASS.
- Improved my understanding of DCSync and Active Directory replication abuse.
- Learned how attackers can extract the NTDS.dit database.
- Practiced correlating Windows Security and Sysmon events in Splunk to investigate credential-access activity.

---

> QXV0aG9yOiBodHRwczovL2dpdGh1Yi5jb20vSEctNzU=
