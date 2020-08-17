You can manage local admin passwords in one of a few ways

## Feature comparison between the Microsoft LAPS agent and the Lithnet Access Manager Agent

 ✔❌✅

| Feature | Microsoft LAPS Agent | Lithnet Access Manager Agent  |
| -- | -- | -- |
| Regularly rotates the local admin password | ✔ | ✔ |
| Stores passwords securely in Active Directory | ✔ | ✔ |
| Stores a history of previous local admin passwords | ❌ | ✔ |
| Stores passwords in plain-text | ✔ | ❌ 1 |
| Encrypts passwords | ❌ | ✔ |
| Works without dependencies | ✔ | ❌ 2 |

_1. Access Manager agent can store unencrypted passwords in the Microsoft LAPS attributes when in compatibility mode_

_2. Access Manager agent requires .NET Framework 4.7.2 or later to be installed_

## Feature comparison between the Microsoft LAPS client and the Lithnet Access Manager Service


| Feature | Microsoft LAPS Client | Lithnet Access Manager Service  |
| -- | -- | -- |
| Allows access to Microsoft LAPS passwords stored in the Directory | ✔ | ✔ |
| Allows access to Lithnet Access Manager encrypted passwords stored in the directory | ❌ | ✔ |
| Supports accessing passwords over cross-forest trusts | ✔ | ✔ |
| Static permissions via ACLs | ✔ | ✔ |
| Dynamic permissions via PowerShell scripts | ❌ | ✔ |
| Allows basic audit information to be captured | ✔ 1 | ✔ |
| Allows detailed audit information to be captured | ❌ | ✔ |
| Log audit events to Windows event log | ✔ | ✔ |
| Log audit events to a file | ❌ | ✔ |
| Send audit events via email | ❌ | ✔ |
| Send audit events via a webhook | ❌ | ✔ |
| Send audit events via PowerShell | ❌ | ✔ |
| Allows web-based access | ❌ | ✔ |
| Access password from mobile devices | ❌ | ✔ |
| Allows modern authentication and multi-factor authentication | ❌ | ✔ |
| Per-user and per-IP rate-limiting to prevent password harvesting | ❌ | ✔ |
| Restrict directory access to the passwords to a single service account | ❌ | ✔ |

_1. Enabling auditing of access ot Microsoft LAPS passwords requires enabling directory object auditing, and LAPS events can be lost in a sea of other directory-related audit events_

