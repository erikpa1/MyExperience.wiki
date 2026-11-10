# Resources
Thanks to guys in:

https://www.youtube.com/watch?v=FYd0dMOKx3U&t=177s

# Basic vocabulary

Provisioning = decide/create the outbound connector object

Export = actually send the change to the connected system

## What is the MIM Metaverse ?

Think of the Metaverse (MV) as MIM Synchronization Service's **central identity database/model**.

You may have several connected systems:
- Active Directory
- HR database
- SQL database
- LDAP
- SAP
- CSV/file
- another directory

MIM doesn't normally synchronize an object directly from one system to another. Instead, the conceptual flow is:

```
HR -> Connector Space -> METAVERSE -> Connector Space -> Active Directory
```

The Metaverse contains MIM's unified representation of the identity.

### Connector Space vs Metaverse

This distinction is critical. Suppose you have an HR SQL database and Active Directory. MIM maintains a Connector Space (CS) for each Management Agent:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/d10edced-e690-4161-9c50-651747bb5c3b" />

The Connector Space represents objects as MIM sees them in a particular connected system.

# First run configuration

Go for Tools/Options

<img width="500" alt="image" src="https://github.com/user-attachments/assets/1fae057f-ab6d-4558-aa2d-5cc570392a32" />

Configure:
- Enable Synchronization Rule Provisioning - **Provisioning** means, “When an object exists in the Metaverse, should MIM create a corresponding object in another Management Agent's Connector Space?”
- Enable Password Synchronization

<img width="794" height="626" alt="image" src="https://github.com/user-attachments/assets/bf3e1270-985e-42d7-a217-86f983c58263" />

## Enable Synchronization Rule Provisioning

**Provisioning** means, “When an object exists in the Metaverse, should MIM create a corresponding object in another Management Agent's Connector Space?”

## Enable Password Synchronization

Enable Password Synchronization allows MIM Synchronization Service to participate in synchronizing password changes between connected systems, when appropriately configured and supported.

# MIM explanation

## Operations

Operations contain history of synchronizations which happened in the system.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/ad333f23-a792-46c7-97b1-409bac0ce70a" />

## Management agents

They are a little agnets that connects data sources with identity manager so 


