# 🔐 Active Directory Monitoring with Splunk

## 📌 Overview
In this lab, I explored how to monitor Active Directory activities using Splunk. I investigated authentication events, account and group changes, logon patterns, and audit policies to understand how user activity is recorded and monitored in a Windows domain environment.

## 🎯 What I Learned
- 🔍 Monitored Active Directory authentication events using Splunk.
- 👤 Investigated user account creation events (**Event ID 4720**).
- 👥 Tracked security group membership changes (**Event IDs 4728, 4732, 4756**).
- 🔑 Investigated Kerberos Ticket Granting Ticket (TGT) requests (**Event ID 4768**).
- 📊 Analyzed logon patterns and authentication activity.
- 🛡️ Reviewed Windows audit policies and their importance in security monitoring.
- 🕵️ Identified the source of a newly created employee's first TGT request.

## 🧪 Practical Investigation
For the final investigation, I used Splunk to verify a new employee's onboarding activity by checking:

1. Whether the employee's domain account was successfully created.
2. Whether the account was added to the appropriate security groups.
3. The earliest recorded TGT request (Event ID 4768).
4. The source from which the first TGT request originated.

## 🛠️ Tools & Technologies
- Splunk
- Windows Event Logs
- Active Directory
- Kerberos Authentication
- Windows Security Event IDs

## 📸 Screenshots

### Monitoring User Account Creation
![UserCreated](./ADUserCreation.png)

---

### Monitoring Group Membership Changes

![Group](./GROUPAdditionAD.png)

---

### Identifying the Source IP of the First TGT Request

![TGT](./AddressForTGT.png)

---

### Result 

![result](./Result.png)


## 📝 Key Takeaway
This lab helped me understand how Active Directory events can be monitored through Splunk and how account creation, group membership changes, and Kerberos authentication activity can be correlated during a SOC investigation.

---

> QXV0aG9yOiBodHRwczovL2dpdGh1Yi5jb20vSEctNzU=