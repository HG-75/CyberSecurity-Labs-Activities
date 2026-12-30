# 🔍 Splunk – Data Processing, Parsing & Manipulation

## 📌 Overview
In this room, I explored how Splunk processes raw machine data and transforms it into structured, searchable events. I worked with core configuration files to control event parsing, extract custom fields, normalize data, and mask sensitive information.

## 🎯 Key Learnings
- 📥 Understood how Splunk ingests and processes raw machine data.
- ⚙️ Created and configured a Splunk app and worked with core configuration files.
- 🧩 Used `props.conf` to configure event boundaries and handle multiline authentication logs.
- 🔐 Applied `SEDCMD` to mask sensitive payment information.
- 🔎 Used `transforms.conf`, `props.conf`, and `fields.conf` to extract custom searchable fields.
- 🛡️ Learned how proper parsing and normalization improve security monitoring and incident investigations.

## 🛠️ Tools & Technologies
- Splunk Enterprise
- Splunk Configuration Files (`inputs.conf`, `props.conf`, `transforms.conf`, `fields.conf`)
- Regular Expressions (Regex)
- Search Processing Language (SPL)

## 📸 Screenshots

### Splunk App 

![SplunkAPP](CreatedDummySPlunkAPP.png)

---

### Adding First Script

![SampleScript](ScriptAdded.png)

---

### Testing First Script

![SampleScriptTest](ScriptWorking.png)

---

### Addition of Second Script

![2ndScript](ConfigFile.png)

---

### Testing of Second Script

![2ndScriptTesting](Testing2ndScript.png)

---

### Purchase logs Before Data Masking

![maskinNoSensitiveData](./Purchase_logsTesting.png)

---

### Configuring Sensitive Data Masking 

![maskingDetailAdded](./MaskingDetailsAdded.png)

---

### Verifying Data Masking 

![TesingMAsking](./MaskedSensitiveData.png)

---

## 💡 Key Takeaway
This room helped me understand how proper data parsing, field extraction, and normalization make machine data more useful for security analysis. I also learned the importance of masking sensitive information to protect data while maintaining its value for investigation and monitoring.

---

> QXV0aG9yOiBodHRwczovL2dpdGh1Yi5jb20vSEctNzU=

