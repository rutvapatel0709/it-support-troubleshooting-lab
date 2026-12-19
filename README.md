<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Build a Help Desk Troubleshooting Lab

**Project Link:** [View Project](https://nextwork.ai/projects/c31b5073-3f5c-4c0e-92ee-5b6ad1b48f95)

**Author:** Rutva Patel

---

![](https://nextwork.ai/authentic_amber_brave_moose/uploads/c31b5073-3f5c-4c0e-92ee-5b6ad1b48f95_2c7jjcm3)

## Building the Troubleshooting Lab Environment

### Why this project matters

In this project, I'm building a local help desk troubleshooting lab with Docker, a Pappermint ticketing system, and an Ubuntu problem server so that I can practice diagnosing network, performance, and permission issues while documenting my fixes using the CompTIA troubleshooting methodology.

### Lab environment setup

In this step, I'm setting up an Ubuntu problem server with Linux diagnostic tools, logging my first Peppermint ticket, and adding the CompTIA checklist to systematically investigate and document IT issues.

### Diagnostic tools installed on the problem server

I installed network and system diagnostic tools including ping, traceroute, nslookup (dnsutils), ss (iproute2), curl, htop, and procps (free, ps, top), along with stress and nano. A support technician needs these utilities to test network connectivity, verify DNS resolution, map routing paths, monitor live CPU/memory usage, inspect open ports, and isolate the root cause of server issues without guessing.

![Building the Troubleshooting Lab Environment](https://nextwork.ai/authentic_amber_brave_moose/uploads/c31b5073-3f5c-4c0e-92ee-5b6ad1b48f95_qfq25h6l)

### CompTIA troubleshooting methodology

The six steps are: (1) Identify the problem, (2) Establish a theory, (3) Test the theory, (4) Plan and implement, (5) Verify, and (6) Document.

## Deploying a Self-Hosted Help Desk with Docker

### Project setup overview

In this step, I'm setting up Docker Engine, Docker Compose, and the Pappermint ticketing system (with its PostgreSQL database) so that I can run isolated lab environments and log, track, and document all of my support tickets like a real technician.

![Deploying a Self-Hosted Help Desk with Docker](https://nextwork.ai/authentic_amber_brave_moose/uploads/c31b5073-3f5c-4c0e-92ee-5b6ad1b48f95_y5xr9ajg)

### Navigating the Peppermint interface

I would navigate to the left sidebar menu and click on New Issue (or click Create your first Issue directly on the dashboard) to open the new ticket form.

## Scenario 1: Diagnosing and Resolving a Network Connectivity Issue

### Scenario overview

n this step, I'm diagnosing and fixing a DNS misconfiguration on the problem server using ping, nslookup, and /etc/resolv.conf, verifying full network connectivity, and documenting the entire resolution to close Ticket #1 in Peppermint.

### Root cause and diagnostic commands

I found that the root cause was a DNS misconfiguration in /etc/resolv.conf, which was pointing to a non-existent nameserver (10.0.0.1). I identified it using nslookup google.com (which timed out and confirmed DNS resolution was failing even though ping -c 4 8.8.8.8 worked) and cat /etc/resolv.conf (which revealed the broken nameserver entry).

![Scenario 1: Diagnosing and Resolving a Network Connectivity Issue](https://nextwork.ai/authentic_amber_brave_moose/uploads/c31b5073-3f5c-4c0e-92ee-5b6ad1b48f95_z4rd9wc0)

### Applying the CompTIA methodology

The six steps I followed were: \
(1) Identify the problem by reviewing the user's report and confirming raw internet access worked with ping -c 4 8.8.8.8 while hostname lookups failed.\
(2) Establish a theory that a DNS misconfiguration was blocking hostname resolution. \
(3) Test the theory using nslookup google.com (which timed out) and cat /etc/resolv.conf (which revealed the invalid 10.0.0.1 nameserver).\
(4) Plan and implement a fix by updating /etc/resolv.conf to nameserver 8.8.8.8.\
(5) Verify full connectivity with nslookup google.com, ping -c 4 google.com, and traceroute google.com.\
(6) Document the entire resolution in Ticket #1 and close the ticket in Peppermint.

## Scenario 2: Identifying a System Performance Bottleneck

### Scenario overview

In this step, I'm investigating a system performance slowdown by monitoring CPU, memory, disk space, and system logs so that I can identify and terminate the runaway process, verify normal performance, and document the full resolution in Peppermint Ticket #2.

### Identifying the resource-hogging process

I identified two stress worker processes (stress --cpu 2 --timeout 600, PIDs 2694 and 2695) as the resource hogs, each consuming 99.8% CPU.

![Scenario 2: Identifying a System Performance Bottleneck](https://nextwork.ai/authentic_amber_brave_moose/uploads/c31b5073-3f5c-4c0e-92ee-5b6ad1b48f95_xg166vs6)

### Ruling out disk and memory as bottlenecks

I ran df -h, which showed healthy disk usage with only 1% used (5.6G used and 951G available out of 1007G), and free -h, which showed plenty of available memory (6.7Gi available out of 7.6Gi total, with only 704Mi used and 0B swap).

## Scenario 3: Resolving a File Permissions Issue and Practicing Escalation

### Scenario overview

In this step, I'm diagnosing a Linux file permissions issue, adding a locked-out user to the appropriate group to restore read and write access to a shared directory, and documenting the resolution along with a professional escalation note in Peppermint Ticket #3.

![Scenario 3: Resolving a File Permissions Issue and Practicing Escalation](https://nextwork.ai/authentic_amber_brave_moose/uploads/c31b5073-3f5c-4c0e-92ee-5b6ad1b48f95_64uqaegq)

### Root cause and fix

The root cause was that /share-projects is restricted to root and the devteam group (chmod 770 / drwxrwx---), and techuser was not a member of devteam. I fixed it by running usermod -aG devteam techuser to append the user to the devteam group while preserving their existing group memberships.

### When to escalate in a production environment

In production, this type of change requires escalation because modifying group memberships alters access control across shared resources, and adding a user to the wrong group could expose sensitive files or violate the principle of least privilege. Requiring approval from a team lead or senior admin through a formal change management process ensures the access is authorized and maintains a clear audit trail for security and compliance.

## Writing a Knowledge Base Article for the Support Team

![Writing a Knowledge Base Article for the Support Team](https://nextwork.ai/authentic_amber_brave_moose/uploads/c31b5073-3f5c-4c0e-92ee-5b6ad1b48f95_1lkqrzhd)

### Sections included and the value of internal documentation

In this project extension, I included sections for Symptoms, Diagnostic Steps, Root Cause, Resolution Steps, and Prevention Tips for troubleshooting DNS resolution failures on Linux servers. This documentation helps a support team resolve recurring issues faster without starting from scratch, ensures consistent troubleshooting across technicians, and allows new hires to follow proven, copy-pasteable steps independently.

## Key Takeaways and Reflections

### Tools and concepts mastered

The key tools I used include Docker Engine, Docker Compose, the Peppermint ticketing system (backed by PostgreSQL), and Linux CLI utilities such as ping, nslookup, traceroute, htop, df, free, pkill, ls -la, id, groups, and usermod. Key concepts I learnt include deploying containerized lab environments, applying the six-step CompTIA troubleshooting methodology to isolate DNS, CPU performance, and file permission issues, documenting full ticket lifecycles with professional escalation and change management notes, and writing reusable knowledge base articles for a support team.

### Time and challenges

This project took me approximately 1 hour to complete. The most challenging part was navigating the differences in the containerized lab environment—such as journalctl not being available in the minimal Ubuntu container and adapting to Peppermint's updated interface (using Documents instead of Notebooks)—while making sure every ticket had clear, thorough documentation and a realistic escalation note following the CompTIA methodology.

I did this project today to learn how to deploy a self-hosted ticketing system with Docker Compose, troubleshoot realistic Linux network, performance, and permission issues using the CompTIA methodology, and document resolutions with professional escalation notes and knowledge base articles. Another skill I want to learn is automating server monitoring and incident alerting so I can detect and resolve issues proactively before they impact users.
