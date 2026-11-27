# MediRoza Hospital — Web Application Penetration Testing

**NetworkWalks | Batch B084**

## Project Overview

This project documents an authorized educational penetration testing assessment of the MediRoza Hospital website, conducted as part of the NetworkWalks cybersecurity training program.

The assessment focused on identifying security weaknesses, examining authentication mechanisms, evaluating exposed resources, and analyzing potential confidentiality risks.

## Objectives

- Perform reconnaissance and identify exposed services.
- Examine authentication mechanisms and input handling.
- Assess access to restricted patient reports.
- Analyze PDF password protection.
- Investigate publicly exposed server resources.
- Identify sensitive data exposure in an accessible database backup.
- Document findings, assess risks, and propose remediation measures.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| WHOIS | Domain registration information |
| DNSRecon | DNS enumeration |
| WhatWeb | Web technology identification |
| WAFW00F | Web Application Firewall detection |
| Nmap | Port and service discovery |
| cURL | HTTP requests and header inspection |
| Browser Developer Tools | Authentication and session analysis |
| NetworkWalks Hash Calculator | PDF hash extraction |
| NetworkWalks Password Cracker | PDF password recovery |
| RockYou Wordlist | Password recovery attempts |

## Assessment Phases

### 1. Initial Access and Reconnaissance

- Domain and DNS enumeration.
- Identification of exposed services and application entry points.
- Authentication and input-handling assessment.
- Examination of the patient portal.

### 2. PDF Password Recovery

- Extraction and analysis of PDF password hashes.
- Password recovery attempts using NetworkWalks tools.
- Additional attempts using the RockYou wordlist.

### 3. Critical Data Exposure Investigation

- Examination of previously retrieved files.
- Inspection of `robots.txt` and publicly exposed server resources.
- Discovery of an exposed database backup.
- Analysis of employee salary records and shareholder information.

### 4. Risk Assessment

Security findings were classified according to their potential impact:

- Critical
- High
- Medium
- Low

### 5. Recommendations and Remediation

Actionable recommendations were documented to address the identified weaknesses, including backup protection, access control, session security, and error handling.

## Key Findings

- Exposed database backup containing employee and shareholder information.
- Access to restricted PDF laboratory reports during the assessment.
- Publicly accessible directory listing.
- Missing `HttpOnly` attribute on the PHP session cookie.
- Verbose PHP/MySQL error messages.
- Authentication error-message disclosure.

## Repository Structure

```text
MediRoza-Penetration-Testing/
│
├── README.md
│
├── Report/
│   └── Penetration_Testing_Report.pdf
│
└── Screenshots/
    ├── Initial_Access/
    ├── PDF_Password_Recovery/
    └── Critical_Data_Exposure/
```

## Documentation

The complete penetration testing report is available in the `Report/` directory.

Screenshots documenting the assessment process and findings are available in the `Screenshots/` directory.

## Disclaimer

This project was conducted within the authorized educational environment provided by NetworkWalks. All testing activities were intended for cybersecurity learning and assessment purposes.

Sensitive information, including patient details, personal identifiers, credentials, and recovered passwords, has been excluded or redacted from publicly shared materials.

---

**Author:** Marouane Doaa  
**Program:** NetworkWalks Cybersecurity Training  
**Batch:** B084
