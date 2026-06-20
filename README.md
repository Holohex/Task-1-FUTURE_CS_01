# Nmap for Vulnerability Assessment

## Introduction

Nmap (Network Mapper) is an open-source network scanning and security auditing tool used to discover hosts, identify open ports, detect running services, determine operating systems, and assess potential security risks. Security professionals use Nmap during the reconnaissance and vulnerability assessment phases of a security audit.

## Objectives

* Identify active hosts on a network
* Discover open TCP/UDP ports
* Detect service versions
* Identify operating systems
* Gather information for vulnerability assessment
* Support security auditing and asset inventory

## Key Concepts

### Host Discovery

Host discovery determines whether a target system is online and reachable before performing detailed scans.

### Port Scanning

A port is a communication endpoint on a computer. Open ports indicate services that are accepting connections.

Common Ports:

* 21 – FTP
* 22 – SSH
* 25 – SMTP
* 53 – DNS
* 80 – HTTP
* 443 – HTTPS
* 3306 – MySQL

### Service Detection

Nmap can identify the software and version running on open ports.

Example:

* Apache 2.4.58
* Nginx 1.28.3
* OpenSSH 9.6

### Operating System Detection

Nmap analyzes network responses to estimate the target's operating system.

### NSE (Nmap Scripting Engine)

NSE provides scripts for security auditing, service discovery, and information gathering.

## Practical Steps

### Step 1: Basic Scan

Command:

```bash
nmap target.com
```

Purpose:

* Check whether the host is reachable.
* Identify common open ports.

### Step 2: Fast Scan

Command:

```bash
nmap -F target.com
```

Purpose:

* Scan the most common ports quickly.

### Step 3: Full Port Scan

Command:

```bash
nmap -p- target.com
```

Purpose:

* Scan all TCP ports (1-65535).

### Step 4: Service Version Detection

Command:

```bash
nmap -sV target.com
```

Purpose:

* Identify service names and versions.

### Step 5: Default Script Scan

Command:

```bash
nmap -sC target.com
```

Purpose:

* Run safe default scripts for additional information.

### Step 6: Operating System Detection

Command:

```bash
sudo nmap -O target.com
```

Purpose:

* Estimate the target operating system.

### Step 7: Comprehensive Scan

Command:

```bash
sudo nmap -sC -sV -O target.com
```

Purpose:

* Collect detailed information for assessment.

### Step 8: Save Results

Command:

```bash
nmap -sC -sV target.com -oN report.txt
```

Purpose:

* Save findings for documentation.

## Risk Analysis Examples

### Finding 1: Unnecessary Open Port

Risk: Medium

Impact:
An unused service increases the attack surface.

Recommendation:
Close unused ports and disable unnecessary services.

### Finding 2: Outdated Software Version

Risk: High

Impact:
Known vulnerabilities may be exploited.

Recommendation:
Update to the latest supported version.

### Finding 3: Exposed Administrative Service

Risk: High

Impact:
Administrative interfaces may be targeted by attackers.

Recommendation:
Restrict access using firewall rules and strong authentication.

## Conclusion

Nmap is one of the most widely used tools for network reconnaissance and vulnerability assessment. By identifying open ports, services, and system information, organizations can better understand their attack surface and implement appropriate security controls.

