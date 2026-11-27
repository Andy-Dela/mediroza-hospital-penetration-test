# Web Application Penetration Test

## Mediroza General Hospital

**Week 4 Project | Black-box assessment | Batch B083**

**CLIENT | TARGET | ASSESSMENT WINDOW**

- Mediroza General Hospital: https://medirozahospital.com — 5 days (project brief)

Networkwalks Practical Project

This assessment was conducted in the authorised, controlled training environment described in the project brief.

## 1. Executive Summary

A black-box penetration test was carried out against the Mediroza General Hospital web application. Testing covered external reconnaissance, the patient portal authentication process and access to password-protected pathology reports.

The patient portal was found vulnerable to SQL injection. A crafted username value altered the authentication query and allowed access to the “My lab reports” area without a valid password. Three encrypted PDF reports were then downloaded. Password recovery testing was successful against all three files. The screenshots supplied for this report show the recovered values 123456, password and !@#$%^&.

The demonstrated access exposed confidential pathology information. The principal issue is the authentication bypass, rated Critical. Weak PDF passwords are a separate High-risk issue because they provided little protection once the files had been obtained.

Milestone 3 was also completed. Metadata in the third decrypted PDF disclosed a staff account and a legacy server path. Following that reference exposed an unauthenticated directory listing containing a full SQL database backup. The backup included a staff table with 30 employee records and a shareholders table containing the hospital equity register.

### Key Findings

**ID · Finding · Severity · Status**

- **M1-01: SQL injection in patient portal authentication | CRITICAL | Exploited**

- **M2-01: Weak password protection on downloaded PDF reports | HIGH | Passwords recovered**

- **REC-01: Application and server information disclosure during reconnaissance | LOW / Informational | Observed; impact limited**

- **M3-01: Sensitive information disclosed through PDF metadata | HIGH | Confirmed**

- **M3-02: Unauthenticated database backup exposure | CRITICAL | Confirmed**

## 2. Scope and Methodology

### 2.1 Scope

**Item · Description**

- Client: Mediroza General Hospital

- Target: https://medirozahospital.com

- Assessment type: Black-box penetration test and vulnerability assessment

- Duration: 5 days, as stated in the project brief

- Authorisation: Written permission stated as granted in the Networkwalks project brief

- Restrictions: Testing limited to the target domain. No social engineering, denial of service or out-of-scope testing.

### 2.2 Approach

Testing followed the project milestones. Reconnaissance was performed first to identify the exposed web application and collect basic technology information. The patient portal was then examined for weaknesses in its authentication handling. After access was obtained, the three PDF reports were downloaded, their password hashes extracted and password recovery attempted.

Findings are based on the supplied project evidence. Tool names and file-to-password mappings are left unspecified where the screenshots do not establish them.

### 2.3 Tools and Evidence

**Tool / evidence · Use recorded in the supplied material**

WhatWeb: Web technology and service fingerprinting

Wafw00f: Identification of the web application firewall; output identified LiteSpeed

Nslookup: DNS lookup attempt; the captured command used the full URL and returned NXDOMAIN, so it does not establish a valid DNS result

Curl: Retrieval of the web page source and review of response content

Browser / patient portal: Authentication testing and confirmation of access to “My lab reports”

PDF hash extraction utility: Extraction of password hashes from the three downloaded reports; exact utility name not visible in the evidence

Password recovery tool: Dictionary/password attempts against the PDF hashes; exact product name not visible in the evidence

## 3. Technical Findings and Evidence

### 3.1 M1 — Initial Access

### Reconnaissance

WhatWeb fingerprinted the web service. Wafw00f identified LiteSpeed as the web application firewall; this identifies the technology but does not show that the firewall was bypassed.

**Figure 1. WhatWeb fingerprinting output against the target.**

![Figure 1. WhatWeb fingerprinting output against the target.](screenshots/new_image1.png)

**Figure 2. Wafw00f identified LiteSpeed as the web application firewall.**

![Figure 2. Wafw00f identified LiteSpeed as the web application firewall.](screenshots/new_image2.png)

**Figure 3. Nslookup attempt. The command includes the URL scheme and path; the NXDOMAIN response should not be treated as a confirmed DNS finding.**

![Figure 3. Nslookup attempt. The command includes the URL scheme and path; the NXDOMAIN response should not be treated as a confirmed DNS finding.](screenshots/new_image3.png)

**Figure 4. Curl output showing retrieved HTML source. The page source included a Mediroza CMS generator value (1.4.2).**

![Figure 4. Curl output showing retrieved HTML source. The page source included a Mediroza CMS generator value (1.4.2).](screenshots/new_image4.png)

Curl retrieved the page source, which disclosed the generator value Mediroza CMS 1.4.2. This assists technology fingerprinting; the evidence does not establish that the version itself is vulnerable.

### SQL Injection — Authentication Bypass

The patient portal login form was selected for input testing. The username field was supplied with the following value while a test password was entered:

**Parameter · Value**

- Username: admin'-- -

- Password: (test value)

The application displayed the “My lab reports” dashboard after the request. This behaviour is consistent with SQL injection: the comment sequence appears to have caused the remainder of the authentication query to be ignored, bypassing the password check.

**Figure 5. Patient portal login form with the test username entered.**

![Figure 5. Patient portal login form with the test username entered.](screenshots/new_image5.png)

**Figure 6. “My lab reports” dashboard displayed after the authentication bypass.**

![Figure 6. “My lab reports” dashboard displayed after the authentication bypass.](screenshots/new_image6.png)

#### Finding M1-01: SQL Injection in Patient Portal Authentication

**Attribute · Assessment**

- Severity: CRITICAL

- Affected component: Patient Portal login / authentication function

- Evidence: The supplied username payload resulted in access to the restricted “My lab reports” dashboard without a valid password.

- Impact: An unauthenticated user could access the patient report area. In this test, three confidential PDF pathology reports were available for download.

- Cause: The observed behaviour is consistent with unsafe handling of user input in a database query. Source code was not supplied, so the exact vulnerable statement was not confirmed.

- Recommendation: Use parameterised queries or prepared statements for all database operations. Do not concatenate user input into SQL statements. Apply server-side input handling, return generic authentication errors, and review all login-related database queries.

### 3.2 M2 — PDF Password Recovery and Data Review

### Hash Extraction

After the three reports had been downloaded from the dashboard, password hashes were extracted for offline testing. The supplied screenshot shows extracted hash material. The exact extraction utility and hash format are not legible enough in the evidence to identify with confidence.

**Figure 7. Extracted PDF hash material prepared for password recovery.**

![Figure 7. Extracted PDF hash material prepared for password recovery.](screenshots/new_image7.png)

### Password Recovery

A dictionary-based approach was used first. The screenshot shows a built-in wordlist containing 100 entries and a PDF target identified as 128-bit. The captured results show successful password recovery for all three protected reports. The recovered values shown in the evidence are:

**Recovered value shown · Result**

123456: Successful

password: Successful

!@#$%^&: Successful

**Figure 8. Password recovery result showing 123456.**

![Figure 8. Password recovery result showing 123456.](screenshots/new_image8.png)

**Figure 9. Password recovery result showing password.**

![Figure 9. Password recovery result showing password.](screenshots/new_image9.png)

**Figure 10. Password recovery result showing !@#$%^&.**

![Figure 10. Password recovery result showing !@#$%^&.](screenshots/new_image10.png)

All three PDF passwords were recovered. The evidence does not map each recovered value to a specific filename, so no file-to-password assignment is made.

### PDF Data Review

The reports contained pathology results and patient-identifying information. Names and identifiers are omitted; the relevant clinical flags are summarised below.

**Report · Visible data of security relevance**

- Report 1: A full blood count report contained a white blood cell result flagged HIGH. Other displayed results were marked within the stated reference ranges.

- Report 2: A lipid profile showed total cholesterol, LDL cholesterol and triglycerides flagged HIGH.

- Report 3: The report showed haemoglobin, ferritin and vitamin D results flagged LOW.

**Figure 11. First pathology report reviewed; identifying details are not repeated in the report text.**

![Figure 11. First pathology report reviewed; identifying details are not repeated in the report text.](screenshots/new_image11.png)

**Figure 12. Second pathology report reviewed; identifying details are not repeated in the report text.**

![Figure 12. Second pathology report reviewed; identifying details are not repeated in the report text.](screenshots/new_image12.png)

**Figure 13. Third pathology report reviewed; identifying details are not repeated in the report text.**

![Figure 13. Third pathology report reviewed; identifying details are not repeated in the report text.](screenshots/new_image13.png)

#### Finding M2-01: Weak Password Protection on PDF Reports

**Attribute · Assessment**

- Severity: HIGH

- Affected component: Three downloadable pathology PDF reports

- Evidence: The supplied screenshots show successful password recovery for all three files.

- Impact: Anyone able to obtain the files could recover their contents using weak, predictable passwords. The reports contained confidential patient information.

- Cause: The passwords shown are weak or predictable and do not provide meaningful protection against offline guessing.

- Recommendation: Do not rely on simple passwords to protect sensitive reports. Restrict report access through authenticated, authorised server-side controls. If encrypted PDFs must be used, generate unique high-entropy passwords and deliver them through a separate secure channel. Review whether downloaded reports can be accessed directly and enforce access checks on every request.

## 4. Milestone 3 — Metadata and Database Exposure

ExifTool was used to inspect the decrypted PDFs. The third report contained an internal operational note in its Comments field and a staff account in its Author field.

**Figure 14. ExifTool output showing the PDF Author and Comments metadata fields.**

![Figure 14. ExifTool output showing the PDF Author and Comments metadata fields.](screenshots/new_image14.png)

The metadata disclosed a staff/system username, a legacy web path left after a site migration, and a note that a database backup had been moved there. The path was used for the next test.

#### Finding M3-01: Sensitive Information Disclosure Through PDF Metadata

- Severity: HIGH

- Affected component: Metadata embedded in patient_report_3.pdf.

- Evidence: ExifTool output showed a staff account in the Author field and an internal comment referencing a legacy path and a database backup.

- Impact: Information stored in document metadata disclosed an internal account identifier and the location and nature of a sensitive server-side file. This reduced the effort required to locate the exposed backup.

- Recommendation: Remove internal comments, author names, usernames, file paths and other operational metadata before publishing documents. Apply a metadata-sanitisation process to generated PDFs and review existing documents for unintended disclosures.

### Unauthenticated Exposure of Database Backup

The legacy path returned a directory listing without authentication and exposed a SQL database backup.

**Figure 15. Exposed SQL database backup retrieved through the legacy web path.**

![Figure 15. Exposed SQL database backup retrieved through the legacy web path.](screenshots/new_image15.png)

The backup contained 30 fictitious employee records with full name, job title, department, email, phone number, national ID number, monthly salary and date joined.

The shareholders table contained shareholder names, shareholding percentages, number of shares and share classes.

**Figure 16. Exposed shareholders table structure and records in the database backup.**

![Figure 16. Exposed shareholders table structure and records in the database backup.](screenshots/new_image16.png)

#### Finding M3-02: Unauthenticated Database Backup Exposure

- Severity: CRITICAL

- Affected component: Legacy web directory containing the SQL database backup.

- Evidence: The legacy path returned a directory listing without authentication and exposed a complete SQL backup. The backup included staff and shareholders tables.

- Impact: An unauthenticated user could obtain employee personal and employment information, including national ID numbers and monthly salaries, as well as confidential shareholder and equity information. The exposure of a full database backup creates a serious confidentiality risk.

- Recommendation: Remove database backups from all web-accessible directories. Store backups outside the web root in access-controlled storage. Disable directory listing at the web server, enforce authentication and authorisation for sensitive resources, and review server logs for access to the exposed path. Rotate credentials or secrets that may be present in the backup and assess any applicable privacy and breach-notification obligations.

Milestone 3 result: The required salary and shareholder information was located in the exposed backup. The evidence confirms that the staff table contained 30 employee records and that the shareholders table held the hospital equity register. Individual national ID numbers, salaries and shareholder details are not reproduced in this report because they are not needed to demonstrate the finding.

## 5. Risk Summary

**Finding · Severity · Reason**

- M1-01 — SQL injection authentication bypass: CRITICAL | Unauthenticated access to a restricted patient-report area was demonstrated.

- M2-01 — Weak PDF passwords: HIGH | All three downloaded reports were successfully opened after password recovery.

- Reconnaissance information disclosure: LOW / Informational — Application generator information was visible in page source; no direct exploit impact was demonstrated.

- M3-01 — PDF metadata disclosure: HIGH | Metadata exposed a staff account identifier and the legacy path to a database backup.

- M3-02 — Unauthenticated database backup exposure: CRITICAL | A web-accessible SQL backup exposed employee and shareholder records.

Severity ratings are based on the demonstrated access and the sensitivity of the information exposed. They are qualitative ratings for this training report; no CVSS score has been calculated.

## 6. Recommended Actions

Correct the patient portal SQL injection. Replace dynamically constructed SQL statements with parameterised queries or prepared statements. Review every authentication and report-retrieval query for the same coding pattern.

Review authentication logic. Ensure that a successful login depends on valid credentials verified by the server. Return the same general error for invalid usernames and passwords, and log failed authentication attempts.

Restrict access to patient reports. Verify the authenticated user and their authorisation on the server for every report request. Do not rely on hidden links or knowledge of a file name.

Replace weak PDF passwords. Avoid common words, short numeric strings and predictable patterns. Prefer access-controlled delivery rather than treating PDF encryption as the primary access control.

Review exposure and access logs. Check for requests to the patient portal and report-download endpoints during the relevant period. Investigate access that cannot be tied to an authorised user.

Remove unnecessary version information from public page source where practical. Keep the CMS and associated components patched, and maintain an accurate inventory of deployed software.

Remove the exposed backup and legacy directory from the web root. Disable directory listing and review server access logs for requests to the affected path.

## 7. Notes and Limitations

This report is based on the screenshots and written notes in the supplied Week 4 project document, including the completed Milestone 3 evidence.

The exact names of the PDF hash extraction and password recovery utilities are not visible in the supplied screenshots.

The supplied evidence does not clearly map each recovered password to a specific PDF filename.

The Nslookup screenshot shows a URL entered as the lookup target; the resulting NXDOMAIN response is not treated as a confirmed DNS issue.

No source code review was performed or evidenced. The precise vulnerable SQL statement and root cause require confirmation by the application owner.

No retest evidence was supplied. The findings should be considered open until fixes have been implemented and verified.

## 8. Conclusion

The assessment confirmed an SQL injection authentication bypass, recovery of all three downloaded PDF passwords, metadata disclosure and unauthenticated access to a legacy SQL backup containing employee and shareholder records.

## Appendix A — Evidence Index

**Figure · Evidence**

- 1: WhatWeb fingerprinting

- 2: Wafw00f output identifying LiteSpeed WAF

- 3: Nslookup attempt (invalid target format for a clean DNS conclusion)

- 4: Curl page-source output and CMS generator metadata

- 5: Login form with SQL injection test value

- 6: Patient report dashboard access

- 7: PDF hash extraction output

8–10: Successful PDF password recovery results

11–13: The three pathology reports reviewed

## Appendix B — References

OWASP, “OWASP Testing Guide v3.0” (archived). Used as a historical reference for documenting the root cause, testing technique, risk and countermeasure.

OWASP Web Security Testing Guide, “Reporting” (v4.2). Used as a supplementary reference for report structure and clear technical findings.

- <https://owasp.org/www-project-web-security-testing-guide/assets/archive/OWASP_Testing_Guide_v3.pdf>

- <https://wstg.owasp.org/stable/5-Reporting/README/>
