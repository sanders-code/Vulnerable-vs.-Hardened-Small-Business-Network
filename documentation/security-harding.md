# Security Hardening Documentation

## 1. Project Purpose

The purpose of this project was to design and secure a simulated small-business network using Cisco Packet Tracer. The project demonstrates how a flat, unrestricted network can be improved by implementing network segmentation, access controls, secure remote management, switch port security, and attack surface reduction.

The network was divided into three departments: Human Resources (HR), Finance, and Information Technology (IT). Each department has different security requirements, making network segmentation and access control necessary.

---

## 2. Initial Security Problem

The original network was configured as a flat network where all devices were located on the same subnet. This allowed devices from different departments to communicate freely with each other.

For example, an HR workstation could communicate directly with a Finance workstation even though the two departments handle different types of sensitive information.

This created several security concerns:

* Lack of network segmentation
* Unrestricted communication between departments
* Increased risk of unauthorized access
* Larger attack surface
* Unused switch ports available for unauthorized devices
* Insecure remote management if Telnet is used

---

## 3. Network Segmentation

To improve security, the network was divided into separate VLANs.

| Department | VLAN ID | Network         |
| ---------- | ------: | --------------- |
| HR         |      10 | 192.168.10.0/24 |
| Finance    |      20 | 192.168.20.0/24 |
| IT         |      30 | 192.168.30.0/24 |
| Management |      99 | 192.168.99.0/24 |

VLAN segmentation separates departments into different logical networks. This reduces unnecessary communication and helps limit the potential impact of a compromised device.

---

## 4. Inter-VLAN Routing

Router-on-a-stick was configured to allow the router to route traffic between VLANs when appropriate. The router used subinterfaces with 802.1Q encapsulation for each VLAN.

The router connection to the switch was configured as a trunk, allowing multiple VLANs to communicate across the same physical connection.

---

## 5. Access Control Lists

Access Control Lists (ACLs) were configured to enforce the network security policy.

The security policy included the following rules:

* HR is blocked from directly accessing Finance.
* Finance is blocked from directly accessing HR.
* IT is permitted to communicate with HR and Finance for administrative and technical support.

ACLs were used to enforce these rules and demonstrate the principle of least privilege.

---

## 6. Secure Remote Management

SSH was configured to secure remote administrative access to the switch.

SSH was used instead of Telnet because SSH encrypts management traffic, while Telnet does not provide encrypted communication.

A local administrative account was also configured for switch management.

---

## 7. Switch Port Security

Port security was configured on the active workstation ports.

The following security controls were implemented:

* A maximum of one MAC address was allowed per port.
* Sticky MAC addressing was used to learn authorized devices.
* Unauthorized devices generated a port-security violation and were restricted.

This helps prevent unauthorized devices from easily connecting to active switch ports.

---

## 8. Unused Port Security

Unused FastEthernet ports were administratively shut down.

Disabling unused ports reduces the attack surface by preventing unauthorized devices from connecting to available network ports.

The unused ports included:

* Fa0/7 through Fa0/24

The router trunk connection and active workstation ports were left enabled.

---

## 9. Security Testing

The network was tested to verify that the security controls functioned as expected.

The following tests were performed:

| Test                                | Expected Result       |
| ----------------------------------- | --------------------- |
| HR to HR communication              | Allowed               |
| Finance to Finance communication    | Allowed               |
| HR to Finance communication         | Blocked               |
| Finance to HR communication         | Blocked               |
| IT to HR communication              | Allowed               |
| IT to Finance communication         | Allowed               |
| SSH remote management               | Allowed               |
| Telnet remote management            | Blocked               |
| Unauthorized device on secured port | Restricted            |
| Device connected to unused port     | No network connection |

The testing process demonstrated that the implemented controls successfully restricted unauthorized communication while allowing approved network activity.

---

## 10. Conclusion

This project demonstrates how multiple security controls can be combined to improve the security of a small-business network. Beginning with a flat and unrestricted network, security was improved through VLAN segmentation, ACLs, SSH, switch port security, and the disabling of unused ports.

The project also demonstrates the importance of defense in depth. Rather than relying on one security control, multiple layers of protection were implemented to reduce risk and limit unauthorized access.
