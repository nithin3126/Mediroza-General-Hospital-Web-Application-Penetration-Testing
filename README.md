# Mediroza Hospital – Web Security Assessment

**NetworkWalks | Cybersecurity Practical Assignment | Week 4**

## About the Project

This repository documents a practical web application security assessment carried out in the Mediroza General Hospital training environment.

The exercise focused on understanding common weaknesses in web-based systems, particularly authentication vulnerabilities, insecure document protection, exposed server resources, and information disclosure.

The assessment involved examining the target application's externally accessible components, investigating suspicious behaviour, validating security weaknesses, and preparing technical documentation with appropriate corrective measures.

## Engagement Information

| Parameter | Details |
|---|---|
| Project | Mediroza Web Security Assessment |
| Training Program | NetworkWalks |
| Module | Week 4 |
| Assessment Type | Black-Box Testing |
| Target Environment | Mediroza General Hospital |
| Tester | Nithin S |
| Date | 27 November 2026 |

## Project Goals

1. Examine the externally visible attack surface of the web application.
2. Identify additional subdomains and accessible endpoints.
3. Investigate directory indexing and resource exposure.
4. Evaluate the security of login functionality.
5. Test for database query manipulation vulnerabilities.
6. Examine the strength of password-protected PDF documents.
7. Investigate the accessibility of database backup files.
8. Document security risks and propose suitable countermeasures.

## Technical Environment and Tools

The assessment was conducted using Kali Linux and various information-gathering and security-testing utilities.

| Tool | Application |
|---|---|
| Kali Linux | Security testing operating system |
| WHOIS | Domain information analysis |
| NSLookup | DNS resolution and investigation |
| WhatWeb | Website technology identification |
| Subfinder | Subdomain discovery |
| Amass | External attack surface enumeration |
| Gobuster | Web directory discovery |
| WPScan | Web application scanning |
| cURL | HTTP communication testing |
| QPDF | PDF encryption inspection |
| PikePDF | PDF document processing |
| ExifTool | File metadata examination |
| grep / strings | Searching file contents |

## Assessment Workflow

### Phase 1 – Information Gathering

Initial investigation was performed to understand the target's publicly visible infrastructure.

Activities included:
- Domain registration examination.
- DNS record lookup.
- Identification of web technologies.
- Subdomain discovery.
- Collection of information about accessible services.

### Phase 2 – Web Resource Enumeration

The application was examined for resources that were not directly visible through its normal navigation.

Activities included:
- Directory and file enumeration.
- Inspection of publicly accessible folders.
- Identification of login-related resources.
- Examination of application page source.

### Phase 3 – Authentication Security Investigation

The Patient Portal was examined for weaknesses in its authentication process.

During testing, an SQL Injection issue was identified. The application exposed database errors when processing specially crafted input, indicating unsafe database query handling.

Further validation demonstrated that the weakness could be used to bypass the login mechanism.

### Phase 4 – PDF Document Protection Analysis

The security of downloaded laboratory PDF documents was examined.

The analysis included:
- Checking document encryption.
- Extracting password verification hashes.
- Performing dictionary-based password testing.
- Evaluating the effectiveness of the existing password protection.

The assessment successfully recovered passwords for two of the three tested documents.

### Phase 5 – Server Information Exposure

Additional investigation focused on publicly accessible server resources.

An exposed SQL backup file was discovered. Examination of its contents indicated that it contained internal staff and shareholder information.

This highlighted the risks associated with storing sensitive backup files in web-accessible locations.

### Phase 6 – Documentation and Risk Evaluation

The identified issues were organised according to their potential impact.

Each finding was documented with:
- Vulnerability description.
- Technical evidence.
- Severity classification.
- Potential security consequences.
- Suggested mitigation measures.

## Identified Security Issues

The assessment resulted in four documented findings.

### 1. Patient Portal SQL Injection

<badge color="danger">Critical</badge>

**Observation:**

The application's login functionality did not properly handle database-related user input. Testing revealed SQL Injection behaviour that could interfere with the authentication process.

**Security Impact:**
- Authentication bypass.
- Unauthorised application access.
- Potential exposure of confidential information.

**Suggested Countermeasures:**
- Adopt prepared statements.
- Use parameterised database queries.
- Implement server-side input validation.
- Prevent database error details from appearing in user-facing responses.

### 2. Inadequate PDF Password Security

<badge color="warning">High</badge>

**Observation:**

Some password-protected laboratory documents used easily guessable passwords. Dictionary-based analysis recovered two passwords during the assessment.

**Security Impact:**
- Reduced document confidentiality.
- Increased possibility of unauthorised document access.

**Suggested Countermeasures:**
- Generate strong, unique passwords.
- Avoid common dictionary words and predictable patterns.
- Deliver document credentials through a separate secure channel.

### 3. Exposed SQL Database Backup

<badge color="danger">Critical</badge>

**Observation:**

A database backup file was accessible through a publicly reachable directory without authentication.

The file contained internal organisational information, including staff-related and shareholder records.

**Security Impact:**
- Disclosure of sensitive organisational data.
- Exposure of personal and financial information.
- Potential misuse of confidential records.

**Suggested Countermeasures:**
- Remove backup files from public web directories.
- Maintain backups in restricted storage.
- Apply encryption to stored backups.
- Review access permissions.
- Rotate credentials if exposure is confirmed.

### 4. Directory Indexing Misconfiguration

<badge color="warning">Medium</badge>

**Observation:**

Certain directories displayed their contents directly when accessed through a browser.

**Security Impact:**
- Unnecessary disclosure of server resources.
- Easier identification of potentially sensitive files.
- Increased visibility of the application's internal structure.

**Suggested Countermeasures:**
- Disable automatic directory indexing.
- Restrict access to internal resources.
- Review web server directory permissions.

## Vulnerability Distribution

| Risk Category | Findings |
|---|---:|
| Critical | 2 |
| High | 1 |
| Medium | 1 |
| Low | 0 |
| **Total** | **4** |

## Skills and Knowledge Gained

This practical assignment helped develop knowledge in the following areas:

- Web application attack surface analysis.
- DNS and subdomain enumeration.
- Directory discovery techniques.
- Authentication security testing.
- SQL Injection identification.
- Document encryption assessment.
- Information disclosure analysis.
- Vulnerability prioritisation.
- Security evidence documentation.
- Remediation planning.

## Conclusion

The assessment provided practical insight into how weaknesses in application logic and server configuration can affect the security of an organisation's web infrastructure.

The findings demonstrated the importance of secure database interaction, reliable document protection, proper access restrictions, and safe backup management.

Working through the assessment also improved my ability to investigate application behaviour, interpret technical evidence, and communicate security issues through structured documentation.

## Project Documentation

The project includes a detailed technical assessment report covering the methodology, observations, evidence, severity classifications, and proposed security improvements.

## Disclaimer

This work was completed as part of an authorised cybersecurity training exercise in a controlled environment.

The information presented is intended for educational and defensive security learning. No unauthorised testing is intended or encouraged.

Sensitive records, recovered credentials, patient documents, and confidential database contents are excluded from this public repository.

## Author

**Nithin S**

Cybersecurity Learner | Web Security | Ethical Hacking

**Training:** NetworkWalks Cybersecurity Program  
**Project:** Week 4 – Mediroza Web Security Assessment
