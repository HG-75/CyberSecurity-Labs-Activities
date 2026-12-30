# 🔐 Detecting Active Directory Lateral Movement

## 🎯 Overview
In this room, I used Splunk to investigate Active Directory discovery and lateral movement techniques across Windows systems. I analyzed Sysmon and PowerShell logs to identify suspicious commands, investigated SMB administrative share access, and traced remote activity between different hosts.

## 🔍 What I Investigated

- **Active Directory Discovery:** Analyzed Sysmon process creation and PowerShell Script Block logs to identify commands used for discovering domain information.
- **SMB Administrative Share Access:** Investigated network share activity to identify access to administrative shares and trace the source computer.
- **PsExec Activity:** Examined suspicious service installations, process execution, and named pipe events to identify potential PsExec-based lateral movement.
- **RDP Investigation:** Analyzed Remote Desktop logon events and correlated Logon IDs to trace connections between Windows systems.
- **Lateral Movement Investigation:** Correlated events across multiple hosts to understand how an attacker moved through the environment and identify the origin of suspicious activity.

## 🛠️ Tools & Techniques
- Splunk
- Windows Security Event Logs
- Sysmon
- PowerShell Logging
- Active Directory
- SMB
- PsExec
- Remote Desktop Protocol (RDP)
- Event Correlation
- MITRE ATT&CK

## 📸 Screenshots

### Services Installed 

![Service](./DetectingServiceInstallation.png)

---

### Account Used to Access ADMIN$

![admin](./AccountUsedToAccessAdmin$.png)

---

### IP Address Used for Lateral Movement

![lateralMovement](./IPAddressForLaterlMovement.png)

---

### First Command Run by the Adversary

![1stCommand](./FirstCommand.png)

---

### Hostname of the Machine Where the Attack Originated

![name](./HostnameOfMachineAttackOriginated.png)

---

### Result

![Result](./Result.png)

---

## 📚 Key Takeaways
- Improved my understanding of Active Directory discovery techniques.
- Learned how to investigate SMB administrative share access.
- Understood how PsExec can be abused for lateral movement.
- Practiced identifying suspicious service installations and named pipe activity.
- Learned how to trace RDP connections and correlate Logon IDs across different systems.
- Improved my ability to correlate Windows events across multiple hosts to reconstruct an attack timeline.

---

> QXV0aG9yOiBodHRwczovL2dpdGh1Yi5jb20vSEctNzU=

