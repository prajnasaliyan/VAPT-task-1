# VAPT-task-1
#  VAPT Learning Project (Beginner to Intermediate)

## Overview
This project documents my learning journey in Vulnerability Assessment and Penetration Testing (VAPT). It includes theoretical concepts, methodology, tools, and practical lab exercises using open-source security tools in a controlled environment.

##  Objectives
- Understand security assessment concepts
- Learn VAPT methodology (PTES/OWASP style)
- Identify common vulnerabilities in systems
- Perform vulnerability scanning using open-source tools
- Practice risk assessment and reporting
- Build structured security documentation skills

## Theoretical Knowledge

### 1. Security Assessment
- Vulnerability Assessment using tools like OpenVAS
- Penetration Testing using Kali Linux tools
- Compliance Testing based on CIS Benchmarks and standards

### 2. VAPT Methodology
Phases followed:
- Planning (scope definition)
- Discovery (Nmap, OWASP ZAP)
- Exploitation (Metasploit Framework)
- Reporting (structured documentation)

### 3. Security Standards
- OWASP Top 10
- GDPR
- HIPAA
- ISO 27001

These standards help prioritize and manage security risks.

### 4. Risk Assessment
- CVSS scoring system
- Risk classification: High / Medium / Low
- Risk matrix based on impact and likelihood

### 5. Common Vulnerabilities
- Open ports and misconfigurations (Nmap)
- SQL Injection and XSS (OWASP Juice Shop)
- Outdated services and weak authentication.

### 6. Documentation
Tools used:
- CherryTree (notes)
- Dradis CE (reporting)
- Google Sheets (tracking vulnerabilities)

##  Tools Used
- Kali Linux
- OpenVAS
- Nmap
- Nikto
- Metasploit Framework
- OWASP ZAP
- VirtualBox

##  Practical Lab Setup

### Step 1: Environment Setup
- Install Kali Linux
- Install Metasploitable 3 (vulnerable VM)
- Configure VirtualBox networking

### Step 2: Vulnerability Scanning
Example:
```bash
sudo openvas-start
