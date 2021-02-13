The following page outlines the firewall ports needed to be open for the Access Manager Agent and Access Manager Service to function correctly.

## Access Manager Agent
### Inbound ports
The Access Manager Agent requires no inbound firewall ports to be opened.

### Outbound ports
The Access Manager Agent requires outbound access to Active Directory, in line with the requirements of any [standard windows client](https://docs.microsoft.com/en-us/troubleshoot/windows-server/networking/service-overview-and-network-port-requirements#active-directory-local-security-authority).

## Access Manager Service
### Inbound ports
| Port | Protocol | Description |
| -- | -- | --- |
| 80 | TCP | HTTP access (required only for redirecting browsers to port 443 |
| 443 | TCP | HTTPS access |

### Outbound ports
The Access Manager service requires outbound access to Active Directory, in line with the requirements of any [standard windows client](https://docs.microsoft.com/en-us/troubleshoot/windows-server/networking/service-overview-and-network-port-requirements#active-directory-local-security-authority). Please ensure that the AMS service can access domain controllers in each domain and forest where users and computers will reside.

## JIT target computers
An optional requirement, when using JIT, is for AMS to be able to contact the netlogon service of the target computer using RPC. This is so AMS can determine which DC the computer is currently using. It uses this information to ensure the JIT group modification happens on a DC closest to the target computer, in order to minimize the chance of replication delays causing a delay to JIT access for a user. However, if the AMS service is unable to make contact with the netlogon service of the target computer, AMS will attempt to determine the closest site and DC manually, based on the computers IP address in DNS. 

If you want to ensure the most reliable DC is used, JIT target computers should allow access from the AMS server IP address to the following ports.
| Port | Protocol | Description |
| -- | -- | --- |
| 135| TCP | RPC locator service |
| 49152 - 65535| TCP | RPC randomly allocated ports |



