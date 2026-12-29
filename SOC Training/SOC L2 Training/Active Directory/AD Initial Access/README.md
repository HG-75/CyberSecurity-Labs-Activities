# 🌐 Investigating Windows Server Activity with Splunk

## 📌 Overview
In this lab, I explored how to investigate different Windows Server security activities using Splunk. I worked with IIS web-shell activity, Exchange/OWA authentication, VPN/NPS events, and correlated them with Windows Security and Sysmon logs to understand how different events can be connected during a security investigation.

## 🎯 What I Learned
- 🌐 Investigated IIS web-server activity and potential web-shell indicators.
- 🔐 Analyzed Exchange and Outlook Web Access (OWA) authentication events.
- 🔑 Monitored VPN authentication and Network Policy Server (NPS) events.
- 🖥️ Investigated Windows Security event logs.
- 🔍 Analyzed Sysmon events for suspicious system activity.
- 🔗 Correlated events from different log sources to build a clearer picture of security incidents.
- 🛡️ Improved my understanding of Windows Server monitoring and investigation using Splunk.

## 🛠️ Tools & Technologies
- Splunk
- Microsoft IIS
- Microsoft Exchange / OWA
- VPN / NPS
- Windows Security Logs
- Sysmon

## 📸 Screenshots (SC)

### Identifying Scanning Activity
![scanning](./IdentifyingScanningActivity.png)

---

### Suspicious File Uploaded

![File](./SuspiciousAspx.png)

---

### Web-Shell Deployment

![Webshell](./WebShellDeployment.png)

---

### Time of Creation of Web-Shell

![creation](./TimeOfCreation.png)

---

### Result

![Result](./Result.png)

---


## 📝 Key Takeaway
This lab helped me understand how to investigate Windows Server activity by analyzing multiple log sources in Splunk. I learned the importance of correlating IIS, Exchange, VPN, Windows Security, and Sysmon events to identify suspicious activity and support incident investigations.

---

