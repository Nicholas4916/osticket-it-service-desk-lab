# IT Service Desk Lab | osTicket & Active Directory

I built a service desk for a fictional company, Davis Technology Solutions, and worked through employee support calls from intake to closure. I used osTicket to track each request and Windows Server to make and verify account changes.

**10 ticket closures** · **5 public FAQs** · **4 custom SLA plans**

![Closed queue with ticket subjects, timestamps and closing agents](screenshots/queue.png)

## Three cases from the queue

| Ticket | What I investigated and decided | Evidence |
| --- | --- | --- |
| #304752 · DNS failure | One employee lost access to both the intranet and public sites while coworkers stayed online. In the simulation, I compared the workstation settings with the network record, replaced a retired DNS server and checked internal and external name resolution. | [Ticket thread and resolution](screenshots/dns.png) |
| #913984 · Phishing | The caller entered credentials on a lookalike site and denied unexpected MFA prompts. I practiced disabling an AD account and reviewed Windows event 4725 on DC01. I escalated the simulated cloud investigation to Cybersecurity. | [Windows security event](screenshots/audit.png) |
| #451091 · Finance onboarding | HR requested the same access as other Finance staff. I checked the approved role, added the new hire to Finance-Security and left payroll access pending separate approval. | [AD group membership](screenshots/finance.png) |

## How I built the lab

- **LINUX01** ran osTicket on Ubuntu Server with Apache, MariaDB and PHP. I used VirtualBox NAT port forwarding to reach the help desk from my Windows host.
- **DC01** ran Windows Server 2025 and Active Directory Domain Services. I managed users and groups manually alongside the tickets.
- **Service desk configuration** included department routing, agent roles and [SLA grace periods](screenshots/sla.png) of 1, 4, 8 and 24 hours for critical, high, normal and low priority work.
- **Self-service** gave employees [five articles across four categories](screenshots/portal.png) covering lockouts, access requests, phishing, printers and connectivity.

## What I learned

When both osTicket and SSH stopped responding, VirtualBox still showed LINUX01 as running. The SSH connection timed out before the server sent its banner. Checking the VM console revealed that Ubuntu was still starting. I now check guest readiness before troubleshooting the web application.

**Lab scope.** I ran osTicket and Active Directory in separate VMs. Employee conversations, workstation troubleshooting, file access tests and Microsoft 365 actions were simulated. The [original help-topic report](reports/service-desk-statistics.csv) records 13 openings and 10 closures. The queue includes two entries for a missing drive, so the closure count includes repeated subjects.

