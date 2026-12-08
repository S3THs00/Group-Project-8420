# OpenEMR Code Review Analysis

## Team Members

- Seth Stutzman
- Mai Abdalla
- Trey Moore
- Jacob Linke
- Erik Osmera

---

# Part 1 – Code Review

## Code Review Strategy

The team agreed to use a scenario- and weakness-based code review strategy. This approach builds on the security scenarios examined throughout our previous OpenEMR assignments, including our misuse cases, assurance cases, security requirements, and threat models.

Rather than attempting to review the entire OpenEMR codebase, the team focused the review on modules and files associated with security-critical functions identified during previous analysis.

The review focuses on areas including authentication and multi-factor authentication, authorization and access control, patient-record access, session security, account recovery, input handling, encounter management, prescription processing, and external pharmacy/ePrescription interactions.

Relevant Common Weakness Enumerations (CWEs) were used as a checklist to guide the manual and automated portions of the review.

---

## Anticipated Challenges

The size and complexity of the OpenEMR codebase were expected to be major challenges. OpenEMR contains numerous interconnected modules, and security controls such as authentication, authorization, session management, and database access frequently rely on shared functions rather than being implemented entirely within individual modules.

The scenario- and weakness-based strategy addresses these challenges by limiting the review to security-critical functions associated with the team's previously developed misuse cases, assurance claims, security requirements, and threat models.

Another challenge was distinguishing between proposed security requirements and controls that could actually be verified in the existing OpenEMR implementation. The team therefore documents whether a control was identified, requires additional verification, represents a potential weakness, or represents a possible enhancement.

Automated scanning presented an additional challenge because static-analysis tools can identify potentially dangerous patterns without understanding the complete application context. Automated findings were therefore treated as potential weaknesses requiring manual review rather than automatically being classified as confirmed vulnerabilities.

---

## Security Scenarios Included in the Review

- Authentication and unauthorized access
- Multi-factor authentication
- Authorization and access control
- Patient-record access
- Patient searching
- Encounter management
- Account recovery
- Session management
- Prescription processing
- External pharmacy/ePrescription communication

---

## Team CWE Checklist

| CWE | Weakness | Relevant Security Area |
|---|---|---|
| CWE-287 | Improper Authentication | Authentication and MFA |
| CWE-307 | Improper Restriction of Excessive Authentication Attempts | Authentication |
| CWE-308 | Use of Single-Factor Authentication | MFA |
| CWE-294 | Authentication Bypass by Capture-Replay | MFA |
| CWE-862 | Missing Authorization | Authorization and protected resources |
| CWE-639 | Authorization Bypass Through User-Controlled Key | Patient/resource authorization |
| CWE-613 | Insufficient Session Expiration | Session management |
| CWE-352 | Cross-Site Request Forgery | Authenticated application functions |
| CWE-89 | SQL Injection | Database interactions |
| CWE-79 | Cross-Site Scripting | Web application output |

Individual reviews reference additional CWEs when supported by their specific scenarios and findings.

---

# Manual Code Review

## Seth Stutzman – Authentication, MFA, Session Security, and Authorization

### Review Scope

Seth's scenario-based review focused on unauthorized access, authentication, MFA, session security, and authorization.

### Source Code Reviewed

- `src/Common/Auth/AuthUtils.php`
- `src/Common/Acl/AclMain.php`
- `library/auth.inc.php`
- `src/Common/Auth/MfaUtils.php`

### Relevant CWEs

- CWE-287 – Improper Authentication
- CWE-307 – Improper Restriction of Excessive Authentication Attempts
- CWE-294 – Authentication Bypass by Capture-Replay
- CWE-862 – Missing Authorization
- CWE-613 – Insufficient Session Expiration

### Seth CR-01 – User Authentication and Credential Validation

- **CWE:** CWE-287
- **Potential Risk:** High
- **Status:** Control Identified
- **Evidence:** `src/Common/Auth/AuthUtils.php`

The `confirmUserPassword()` function performs multiple authentication checks before allowing a user to authenticate. The reviewed code verifies that credentials are supplied, confirms that the user exists and is active, verifies authentication and ACL group membership, retrieves the stored credential, and verifies the supplied password.

These controls reduce the risk that an unauthenticated, inactive, or improperly configured user could gain access to OpenEMR.

### Seth CR-02 – Failed-Login and Brute-Force Protection

- **CWE:** CWE-307
- **Potential Risk:** High
- **Status:** Control Identified; Configuration Dependent
- **Evidence:** `src/Common/Auth/AuthUtils.php`

OpenEMR implements failed-login protections at both the user-account and IP-address levels. Authentication failures can increment counters, trigger blocking after configured thresholds, and generate audit events.

The relevant maximum-failed-login settings can disable these protections when configured as zero, making their effectiveness dependent on deployment configuration.

### Seth CR-03 – Centralized Authorization and Default-Deny Access Control

- **CWE:** CWE-862
- **Potential Risk:** High
- **Status:** Control Identified
- **Evidence:** `src/Common/Acl/AclMain.php`

OpenEMR implements centralized authorization through `AclMain`. The reviewed `aclCheckCore()` functionality determines whether an authenticated user possesses the permissions required for a protected operation.

The reviewed authorization logic includes default-denial behavior when applicable permissions cannot be established.

### Seth CR-04 – Authenticated Session Validation and Expiration

- **CWE:** CWE-613
- **Potential Risk:** High
- **Status:** Control Identified
- **Evidence:** `library/auth.inc.php`

OpenEMR validates existing authenticated sessions before allowing continued access. The authentication logic invokes `AuthUtils::authCheckSession()` and checks session expiration.

Failed validation results in termination of the session and redirection to authentication.

### Seth CR-05 – MFA Verification and TOTP Replay Protection

- **CWE:** CWE-294
- **Potential Risk:** High
- **Status:** Control Identified
- **Evidence:** `src/Common/Auth/MfaUtils.php`

OpenEMR supports MFA mechanisms including TOTP and U2F. TOTP verification records the last successfully used time-step and prevents reuse of an already accepted code.

The implementation also contains MFA failure tracking and blocking mechanisms.

### Seth Summary of Key Findings

| Finding | CWE | Potential Risk | Status |
|---|---|---|---|
| User Authentication and Credential Validation | CWE-287 | High | Control Identified |
| Failed-Login and Brute-Force Protection | CWE-307 | High | Control Identified; Configuration Dependent |
| Centralized Authorization | CWE-862 | High | Control Identified |
| Session Validation and Expiration | CWE-613 | High | Control Identified |
| MFA Replay Protection | CWE-294 | High | Control Identified |

### Seth Automated Code Scanning

Seth successfully executed Semgrep against the OpenEMR repository using the `security-audit` ruleset.

The scan evaluated:

- **7,944 Git-tracked files**
- **117 applicable rules**
- **212 findings requiring review**

| Findings | Semgrep Rule | Security Concern |
|---:|---|---|
| 94 | `unquoted-attribute-var` | Potential unsafe template variables in HTML attributes |
| 72 | `var-in-href` | Potential unsafe template variables in hyperlinks |
| 45 | `var-in-script-tag` | Potential XSS risk in JavaScript contexts |
| 1 | `missing-ssl-version` | Potential TLS configuration issue |

The findings were treated as potential security findings rather than confirmed vulnerabilities.

A representative review of `templates/portal/patient/onsite_document_list_view.html.twig` showed that many flagged JavaScript-context variables use OpenEMR's `js_escape` filter. This indicates that many of the alerts may represent false positives or risks already mitigated by application-specific escaping.

The single Nginx finding occurred in `ci/nginx/nginx.conf` and was not treated as evidence that a production OpenEMR deployment permits obsolete TLS protocols.

Psalm was also selected because OpenEMR is primarily a PHP application. Seth attempted to configure Psalm in an isolated analysis environment, but the local PHP environment lacked required extensions and supporting dependencies, including `mbstring` and ZIP/unzip support. The limitation was documented rather than bypassing the requirements.

### Seth Automated Scan Outputs

- [Semgrep Full JSON Results](semgrep-results.json)
- [Semgrep Findings Summary](semgrep-summary.txt)

<!-- PLACEHOLDER: Upload Seth's Semgrep screenshot and verify path -->
![Seth Semgrep Security Audit Scan Summary](code-review-images/Semgrep_01_Scan_Summary.png)

*Figure: Semgrep security-audit scan of the OpenEMR repository completed successfully, scanning 7,944 Git-tracked files with 117 rules and reporting 212 findings for further review.*

---

## Mai Abdalla – Nurse Patient Search, Encounter Management, and Prescription Processing

### Review Scope

Mai's scenario-based review focused on nurse interactions with OpenEMR, particularly searching for patients, managing encounters, and entering prescriptions for assigned patients.

### Source Code Reviewed

- `patient_select.php`
- `encounters.php`
- `forms.php`

### Mai MR-01 – Potential Insufficient Authorization at the Individual Patient Level

- **CWE:** CWE-862
- **File:** `patient_select.php`
- **Potential Risk:** Medium
- **Status:** Requires Additional Verification

The reviewed file checks general nurse permissions through `AclMain::aclCheckCore('patients', 'demo')`, while patient-specific authorization was not explicitly established within the reviewed section.

### Mai MR-02 – Potential Cross-Site Scripting Through Generated HTML

- **CWE:** CWE-79
- **File:** `patient_select.php`
- **Potential Risk:** High
- **Status:** Potential Weakness Requiring Verification

The reviewed calls to `generate_display_field()` and `collectItemizedRuleDisplayTitle()` require verification of downstream output handling to determine whether patient-controlled data is adequately encoded.

### Mai MR-03 – Potential Improper Input Validation

- **CWE:** CWE-20
- **File:** `patient_select.php`
- **Potential Risk:** Low
- **Status:** Requires Verification

Several parameters originating from HTTP requests are passed to additional functions without validation of expected types or permitted values visible in the reviewed file.

### Mai MR-04 – Potential Insufficient Encounter Authorization

- **CWE:** CWE-862
- **File:** `encounters.php`
- **Potential Risk:** High
- **Status:** Requires Additional Verification

Encounter documents and notes are retrieved without an explicit encounter-sensitivity authorization check visible in the reviewed code section.

### Mai MR-05 – Potential DOM-Based Cross-Site Scripting Through jQuery `.html()`

- **CWE:** CWE-79
- **File:** `encounters.php`
- **Potential Risk:** Low
- **Status:** Potential Weakness Dependent on Input Provenance

The reviewed `setDivContent(id, content)` function uses jQuery `.html(content)`. If untrusted content can reach the function without appropriate sanitization, script injection may become possible.

### Mai MR-06 – Potential Cross-Site Scripting Through Unsanitized Popover Content

- **CWE:** CWE-79
- **File:** `encounters.php`
- **Potential Risk:** High
- **Status:** Potential Weakness Requiring Verification

The reviewed Bootstrap popover configuration uses `sanitize: false` and `html: true`. Additional review is required to determine whether untrusted content can reach the popover.

### Mai MR-07 – Potential Missing CSRF Protection When Attaching Procedure Orders

- **CWE:** CWE-352
- **File:** `forms.php`
- **Potential Risk:** High
- **Status:** Potential Weakness Requiring Verification

The reviewed code uses an `attached` GET parameter to attach procedure orders and update database records without an explicit CSRF-token validation visible in the reviewed block.

### Mai MR-08 – Potential Incorrect Encounter Sensitivity Authorization Check

- **CWE:** CWE-863
- **File:** `forms.php`
- **Potential Risk:** Medium
- **Status:** Requires Additional Verification

The reviewed sensitivity logic involving `$attendant_type` may affect which sensitivity values are retrieved. Psalm also identified `$attendant_type` as an undefined variable.

### Mai MR-09 – Potential Missing Explicit Authorization Before Attaching Procedure Orders

- **CWE:** CWE-862
- **File:** `forms.php`
- **Potential Risk:** Medium
- **Status:** Requires Additional Verification

The reviewed block updates and attaches procedure orders without an explicit authorization check visible immediately before the operation.

### Security Controls Identified

Mai identified existing use of:

- Parameterized SQL queries and bound values
- CSRF protection through `CsrfUtils`
- Access control through `AclMain::aclCheckCore()`
- Output encoding through functions such as `attr()` and `text()`

The review indicates that security controls exist, while additional investigation is required to determine whether they are consistently applied throughout each workflow.

### Mai Automated Code Scanning

Mai used **Semgrep and Psalm** to supplement her manual review.

Psalm successfully executed through GitHub Actions. The successful workflow included:

- Running the Psalm security scan
- Displaying the Psalm security results
- Uploading Psalm results to GitHub
- **10 errors and 1 warning** shown in the workflow annotations

Mai's automated results overlapped with several manual-review concerns, including potential CWE-79 cross-site scripting, CWE-20 input-validation issues, and the `$attendant_type` issue associated with the potential CWE-863 authorization concern.

Mai also documented Semgrep findings involving potential CWE-79 patterns. The original Semgrep output link currently returns a 404 error, so the findings are retained in the analysis without linking to the dead output page.

### Mai Automated Scan Outputs

- **Psalm:** Successfully executed through GitHub Actions.
- **Semgrep:** Findings documented; original output link currently unavailable.

<!-- PLACEHOLDER: Upload Mai's Psalm screenshot and verify path -->
![Mai Psalm Security Scan Workflow](code-review-images/Mai_Psalm_01_Workflow_Results.png)

*Figure: GitHub Actions workflow showing Mai's successful Psalm security scan of OpenEMR. The workflow completed the Psalm scan, displayed the security results, uploaded results to GitHub, and reported 10 errors and 1 warning.*

<!-- PLACEHOLDER: Add Mai's Psalm output/workflow link or file if available -->

### Mai Summary of Key Findings

Mai's manual and automated reviews identified potential weaknesses involving:

- CWE-862 – Missing Authorization
- CWE-20 – Improper Input Validation
- CWE-79 – Cross-Site Scripting
- CWE-352 – Cross-Site Request Forgery
- CWE-863 – Incorrect Authorization

CWE-79 appeared frequently in the automated scanning results. These findings require manual validation to determine whether untrusted data can actually reach the identified output contexts without appropriate encoding or sanitization.

---

## Trey Moore – Patient Authentication, MFA, Authorization, and Session Security

### Review Scope

Trey reviewed:

- Patient authentication
- MFA authentication
- Patient authorization
- Password recovery
- Session management
- Prescription exchange

### Source Code Reviewed

- `portal/index.php`
- `src/Common/Auth/AuthUtils.php`
- `src/Common/Auth/MfaUtils.php`
- `portal/home.php`
- `portal/verify_session.php`
- `src/Common/Session/SessionUtil.php`
- `controllers/C_Prescription.class.php`
- `interface/eRx.php`
- `src/Common/Acl/AclMain.php`

### Relevant CWEs

- CWE-287
- CWE-307
- CWE-208
- CWE-308
- CWE-294
- CWE-862
- CWE-639
- CWE-640
- CWE-613
- CWE-384
- CWE-1004
- CWE-1275
- CWE-352
- CWE-345
- CWE-89
- CWE-79

### Trey CR-01 – Patient Portal Authentication Enforcement

- **CWE:** CWE-287
- **Potential Risk:** High
- **Status:** Control Identified; Consistent MFA Enforcement Requires Additional Verification
- **Evidence:**
  - [Patient Portal Authentication](https://github.com/openemr/openemr/blob/master/portal/index.php)
  - [Authentication Utilities](https://github.com/openemr/openemr/blob/master/src/Common/Auth/AuthUtils.php)

### Trey CR-02 – Credential Verification and Brute-Force Protection

- **CWE:** CWE-287, CWE-307, CWE-208
- **Potential Risk:** High
- **Status:** Control Identified; Configuration and Runtime Effectiveness Require Verification
- **Evidence:**
  - [Authentication and Failed-Login Controls](https://github.com/openemr/openemr/blob/master/src/Common/Auth/AuthUtils.php)
  - [CWE-307](https://cwe.mitre.org/data/definitions/307.html)
  - [CWE-208](https://cwe.mitre.org/data/definitions/208.html)

### Trey CR-03 – Multifactor Authentication and Replay Protection

- **CWE:** CWE-308, CWE-294
- **Potential Risk:** High
- **Status:** Existing Practitioner MFA and Replay Controls Identified; Patient MFA Remains an Assurance Gap
- **Evidence:**
  - [MFA Implementation](https://github.com/openemr/openemr/blob/master/src/Common/Auth/MfaUtils.php)
  - [OpenEMR Issue #12034](https://github.com/openemr/openemr/issues/12034)

### Trey CR-04 – Authenticated Patient Portal Access

- **CWE:** CWE-287, CWE-862, CWE-639
- **Potential Risk:** High
- **Status:** Session Verification and CSRF Controls Identified; Patient-Specific Authorization Requires Additional Verification
- **Evidence:**
  - [Authenticated Patient Portal](https://github.com/openemr/openemr/blob/master/portal/home.php)
  - [Patient Session Verification](https://github.com/openemr/openemr/blob/master/portal/verify_session.php)

### Trey CR-05 – Patient Account Recovery and One-Time Authentication

- **CWE:** CWE-640, CWE-294, CWE-352
- **Potential Risk:** High
- **Status:** Partially Verified
- **Evidence:**
  - [One-Time Authentication and Account Recovery Interface](https://github.com/openemr/openemr/blob/master/portal/index.php)
  - [OpenEMR Issue #12034](https://github.com/openemr/openemr/issues/12034)

The originally selected `portal/account/` directory could not be retrieved during Trey's review. Issue #12034 also describes it as a proposed location for patient MFA enrollment. The existing one-time authentication functionality within `portal/index.php` was therefore reviewed instead.

### Trey CR-06 – Session Management and Session Termination

- **CWE:** CWE-613, CWE-384, CWE-1004, CWE-1275
- **Potential Risk:** High
- **Status:** Control Identified; Additional Session Characteristics Require Verification
- **Evidence:**
  - [Session Management and Termination](https://github.com/openemr/openemr/blob/master/src/Common/Session/SessionUtil.php)
  - [Patient Portal Timeout Configuration](https://github.com/openemr/openemr/blob/master/portal/home.php)

### Trey CR-07 – Prescription Data Protection and Secure Processing

- **CWE:** CWE-89, CWE-79, CWE-862
- **Potential Risk:** High
- **Status:** Controls Identified; Additional Verification Required
- **Evidence:**
  - [Prescription Processing](https://github.com/openemr/openemr/blob/master/controllers/C_Prescription.class.php)
  - [eRx.php – Lines 30–63](https://github.com/openemr/openemr/blob/master/interface/eRx.php#L30-L63)
  - [OpenEMR Issue #11851](https://github.com/openemr/openemr/issues/11851)

### Trey CR-08 – Centralized Access Control and Authorization Enforcement

- **CWE:** CWE-862, CWE-639
- **Potential Risk:** High
- **Status:** Control Identified; Consistent Enforcement Requires Additional Verification
- **Evidence:**
  - [Centralized Access Control Implementation](https://github.com/openemr/openemr/blob/master/src/Common/Acl/AclMain.php)
  - [OpenEMR Issue #11851](https://github.com/openemr/openemr/issues/11851)

### Trey Summary of Key Findings

| Finding | CWE | Potential Risk | Status |
|---|---|---|---|
| Patient Portal Authentication | CWE-287 | High | Control Identified |
| Credential Verification and Brute-Force Protection | CWE-287, CWE-307, CWE-208 | High | Control Identified |
| MFA and Replay Protection | CWE-308, CWE-294 | High | Enhancement Opportunity |
| Authenticated Patient Portal Access | CWE-287, CWE-862, CWE-639 | High | Requires Additional Verification |
| Account Recovery | CWE-640, CWE-294, CWE-352 | High | Partially Verified |
| Session Management | CWE-613, CWE-384, CWE-1004, CWE-1275 | High | Control Identified |
| Prescription Processing | CWE-89, CWE-79, CWE-862 | High | Control Identified |
| Centralized Authorization | CWE-862, CWE-639 | High | Control Identified |

The most significant assurance gap identified during Trey's review was the lack of verified MFA enforcement within the patient portal despite practitioner-facing MFA functionality.

### Trey Automated Code Scanning

Trey did not perform a separate automated scan for his individual review. Automated scanning was conducted at the team level using Semgrep and Psalm, with results documented elsewhere in this analysis.

Trey supplemented the team-level automated analysis with a scenario-based manual review and direct source-code evidence.

---

## Jacob Linke – Physician MFA and Patient Medical History Access

### Review Scope

Jacob's review focuses on a physician authenticating with multi-factor authentication to access patient medical history records.

The scope aligns with the team's threat model, DFD, and identified CWEs across login, MFA verification, session and ACL enforcement, and patient-history retrieval.

### Source Code Reviewed

- `interface/login/login.php`
- `interface/globals.php`
- `library/auth.inc.php`
- `src/Common/Auth/AuthUtils.php`
- `interface/patient_file/history/history.php`
- `interface/patient_file/history/encounters.php`
- `interface/patient_file/download_template.php`

### Relevant CWEs

| CWE | Weakness | Relevance |
|---|---|---|
| CWE-287 | Improper Authentication | Credential and MFA verification logic for physician logins |
| CWE-308 | Use of Single-Factor Authentication | Ensuring MFA is enforced rather than allowing password-only access |
| CWE-613 | Insufficient Session Expiration | Idle timeouts, logout invalidation, and session/token lifetime |
| CWE-862 | Missing Authorization | Server-side permission/ACL checks before returning patient history |
| CWE-639 | Authorization Bypass Through User-Controlled Key | Authorized access to patient/encounter/record IDs |
| CWE-89 | SQL Injection | Parameterized queries |
| CWE-79 | Cross-Site Scripting | Contextual output encoding |
| CWE-22 | Path Traversal | Patient document/history file operations |
| CWE-532 | Sensitive Information in Log File | Credentials, MFA data, and PHI logging |
| CWE-778 | Insufficient Logging | Audit coverage for authentication and PHI access |

### Jacob MR-01 – Physician Authentication & MFA Flow

- **CWE:** CWE-287, CWE-308
- **Potential Risk:** High
- **Status:** Needs Investigation

`AuthUtils::confirmUserPassword()` validates active-user status, authentication/ACL group membership, failed-login lockouts, password verification, and password expiration.

Additional functions track and restrict failed MFA challenges.

End-to-end MFA enforcement on physician login and record-access paths still requires verification at the relevant caller and login-enforcement points.

### Jacob MR-02 – Session Lifecycle, Cookies & Token/Session State

- **CWE:** CWE-613
- **Potential Risk:** High
- **Status:** Needs Investigation

`AuthUtils::authCheckSession()` verifies authenticated session values. Password changes can also revoke active OAuth tokens.

Session idle timeouts, logout invalidation, and cookie attributes still require verification across the relevant handlers and configuration.

### Jacob MR-03 – Patient History Authorization & Object-Level Access

- **CWE:** CWE-862, CWE-639
- **Potential Risk:** High
- **Status:** Control Identified; Related Endpoints Require Additional Verification

The reviewed patient-history workflow obtains `$pid` from the active server session and performs patient ACL checks before retrieving medical history.

Additional write/add authorization is also present for editing functionality.

### Jacob MR-04 – SQL Query Parameterization in Authentication and History Lookups

- **CWE:** CWE-89
- **Potential Risk:** High
- **Status:** Control Identified in Reviewed Authentication Queries

Reviewed authentication and MFA queries use bound parameters through OpenEMR query functions.

Underlying history queries and encounter handlers require separate verification.

### Jacob MR-05 – Output Encoding & File Path Handling in History Views

- **CWE:** CWE-79, CWE-22
- **Potential Risk:** Medium–High
- **Status:** Control Identified in Reviewed Paths; Delegated Rendering Requires Verification

The reviewed code uses contextual escaping helpers including `xlt()`, `attr()`, `js_escape()`, and `text()`.

Reviewed include paths rely on application globals rather than direct raw user input.

Rendering delegated to `history.inc.php` requires additional verification.

### Jacob MR-06 – Audit Logging & Sensitive Data in Logs

- **CWE:** CWE-778, CWE-532
- **Potential Risk:** Medium–High
- **Status:** Needs Investigation

Authentication successes, failures, lockouts, and password-update outcomes are logged.

The reviewed `history.php` page does not directly invoke `EventAuditLogger`, so end-to-end PHI read auditing and log hygiene require additional verification.

### Jacob Summary of Key Findings

**PLACEHOLDER – JACOB: ADD SUMMARY OF KEY FINDINGS**

### Jacob Automated Code Scanning

**PLACEHOLDER – JACOB: ADD AUTOMATED SCANNING RESULTS**

Include:

- Tool(s) used
- Scope/files scanned
- Findings
- Manual validation/disposition
- Output links/files

<!-- PLACEHOLDER: Add Jacob automated scan image if applicable -->

### Jacob Automated Scan Outputs

**PLACEHOLDER – JACOB: ADD OUTPUT LINKS/FILES**

---

## Erik Osmera – External Pharmacy Prescription Exchange

### Review Scope

Erik's scenario-based review focused on the external pharmacy prescription exchange. The scope was derived from previous misuse cases, security requirements SR-25 through SR-30, assurance claims C1.1 through C1.4, and the threat model.

The review also evaluated how OpenEMR's authentication architecture protects sensitive prescription functions and how hardware-backed MFA could provide additional protection.

### Code Review Environment

- **Repository:** [OpenEMR](https://github.com/openemr/openemr)
- **Reviewed Commit:** [8fbfb66f4eb85ba5b5bfffb3538dbe5c43de9f29](https://github.com/openemr/openemr/commit/8fbfb66f4eb85ba5b5bfffb3538dbe5c43de9f29)
- **Review Strategy:** Scenario-based
- **Automated Tool:** Semgrep Community Edition 1.188.0

### Source Code Scope

- `interface/eRx.php`
- `interface/eRxGlobals.php`
- `interface/eRxStore.php`
- `controllers/C_Prescription.class.php`
- `interface/globals.php`
- `library/auth.inc.php`
- `src/Common/Auth/`
- `src/Rx/`
- `src/Common/Acl/`

### Relevant CWEs

- CWE-287 – Improper Authentication
- CWE-308 – Use of Single-Factor Authentication
- CWE-306 – Missing Authentication for Critical Function
- CWE-862 – Missing Authorization
- CWE-863 – Incorrect Authorization
- CWE-319 – Cleartext Transmission of Sensitive Information
- CWE-295 – Improper Certificate Validation
- CWE-778 – Insufficient Logging
- CWE-89 – SQL Injection
- CWE-79 – Cross-Site Scripting

### Erik MR-01 – Prescription Authorization Enforcement

- **CWE:** CWE-862
- **Potential Risk:** High
- **Status:** Control Identified; Pharmacy-Specific Authorization Requires Additional Verification

### Erik MR-02 – TLS Certificate Validation

- **CWE:** CWE-295
- **Potential Risk:** High
- **Status:** Configuration-Dependent Control

### Erik MR-03 – SQL Injection Protection

- **CWE:** CWE-89
- **Potential Risk:** High
- **Status:** Control Identified Within Reviewed Operations

### Erik MR-04 – Cross-Site Scripting Protection

- **CWE:** CWE-79
- **Potential Risk:** High
- **Status:** Control Identified Within Reviewed Operations

### Erik MR-05 – Prescription and Authentication Audit Logging

- **CWE:** CWE-778
- **Potential Risk:** Medium–High
- **Status:** Logging Controls Identified; Completeness Requires Verification

### Erik MR-06 – External Pharmacy Authentication and Authorization

- **CWE:** CWE-306, CWE-863
- **Potential Risk:** High
- **Status:** Requires Investigation; Assurance Evidence Gap

### Erik MR-07 – MFA Enforcement for Electronic Prescribing

- **CWE:** CWE-308
- **Potential Risk:** High
- **Status:** Enhancement Opportunity

### Erik MR-08 – Existing MFA Authentication Architecture

- **CWE:** CWE-287
- **Potential Risk:** High if an additional factor is incorrectly integrated
- **Status:** Existing MFA Architecture Identified

### Erik Automated Code Scanning

Erik performed a scenario-specific Semgrep scan covering electronic prescribing, authentication, MFA, session management, and authorization.

| Metric | Result |
|---|---|
| Semgrep Version | 1.188.0 |
| Ruleset | Auto |
| Engine | OSS |
| Files Scanned | 89 |
| Total Findings | 4 |
| Unique Rules Triggered | 3 |
| Error-Severity Findings | 1 |
| Warning-Severity Findings | 3 |
| Scanning Errors | 0 |
| Duration | Approximately 4.44 seconds |
| Automatically Validated Vulnerabilities | 0 |

### Erik AR-01 – Potential Command Injection / Command Execution

- **CWE:** CWE-94 / CWE-78
- **Severity:** Error
- **Confidence:** Low
- **Status:** Potential Weakness; Requires Investigation

### Erik AR-02 – Potential Server-Side Request Forgery

- **CWE:** CWE-918
- **Severity:** Warning
- **Confidence:** Medium
- **Status:** Likely False Positive

### Erik AR-03 and AR-04 – Potential Unsafe File Deletion

- **CWE:** CWE-22
- **Severity:** Warning
- **Confidence:** Low
- **Status:** Likely False Positives Pending Verification

### Erik Automated Findings Summary

| Finding | CWE | Severity | Assessment |
|---|---|---|---|
| AR-01 – Command Execution | CWE-94 / CWE-78 | Error | Potential Weakness; Requires Investigation |
| AR-02 – SSRF | CWE-918 | Warning | Likely False Positive |
| AR-03 – Private Key Deletion | CWE-22 | Warning | Likely False Positive |
| AR-04 – Public Key Deletion | CWE-22 | Warning | Likely False Positive |

### Erik Scan Outputs

<!-- PLACEHOLDER: Upload/link Erik Semgrep-Results.json -->
<!-- PLACEHOLDER: Upload/link Erik Semgrep-Metadata.txt -->

<!-- PLACEHOLDER: Upload Erik Semgrep screenshot -->
![Erik Semgrep Scenario-Specific Scan Summary](code-review-images/Erik_Semgrep_01_Scan_Summary.png)

*Figure: Erik's scenario-specific Semgrep scan of OpenEMR electronic prescribing and authentication components scanned 89 files and reported four findings across three rules with no scanning errors.*

### Erik Summary of Key Findings

| Finding | CWE | Potential Risk | Status |
|---|---|---|---|
| Prescription Authorization | CWE-862 | High | Control Identified |
| Certificate Validation | CWE-295 | High | Configuration Dependent |
| SQL Injection Protection | CWE-89 | High | Control Identified |
| XSS Protection | CWE-79 | High | Control Identified |
| Audit Logging | CWE-778 | Medium–High | Requires Verification |
| External Pharmacy Authentication | CWE-306, CWE-863 | High | Requires Verification |
| MFA Enforcement | CWE-308 | High | Enhancement Opportunity |
| Existing MFA Architecture | CWE-287 | High | Control Identified |
| Command Execution | CWE-94 / CWE-78 | High | Requires Investigation |
| SSRF | CWE-918 | Undetermined | Likely False Positive |
| Private Key Deletion | CWE-22 | Undetermined | Likely False Positive |
| Public Key Deletion | CWE-22 | Undetermined | Likely False Positive |

---

# Automated Code Scanning

## Team Scanning Strategy

The team selected **Semgrep and Psalm** to supplement the scenario- and weakness-based manual review.

Automated scanning included:

1. A broad Semgrep `security-audit` scan of the OpenEMR repository.
2. Erik's scenario-specific Semgrep scan.
3. Mai's Semgrep and Psalm analysis of selected nurse-interaction files.

Automated findings were treated as potential weaknesses requiring source-code context and manual validation rather than automatically being classified as confirmed vulnerabilities.

## Team Automated Scan Outputs

- [Seth Semgrep Full JSON Results](semgrep-results.json)
- [Seth Semgrep Findings Summary](semgrep-summary.txt)
- **PLACEHOLDER – Erik `Semgrep-Results.json`**
- **PLACEHOLDER – Erik `Semgrep-Metadata.txt`**
- **PLACEHOLDER – Mai Psalm output/workflow link if available**

---

# Part 2 – Key Findings and Contributions

## Summary of Key Findings

The combined manual and automated reviews identified both existing security controls and areas requiring additional verification.

Important controls identified across the team's review include:

- Credential verification
- Failed-login and brute-force protection
- MFA challenge handling
- TOTP replay protection
- Authenticated-session validation
- Centralized authorization
- Patient-record access controls
- Parameterized SQL queries
- Contextual output encoding
- CSRF protections
- Audit logging
- Prescription authorization
- TLS certificate-validation configuration

Potential weaknesses or assurance gaps requiring additional investigation include:

- Consistent MFA enforcement
- Patient-specific authorization
- Account-recovery security
- Session-security characteristics
- Encounter and procedure-order authorization
- Potential XSS paths
- Potential CSRF weaknesses
- External pharmacy authentication
- Prescription audit completeness
- Potential command execution
- PHI access audit coverage

Automated scanning also demonstrated that scanner alerts require manual validation. Several findings appeared to represent false positives or patterns already protected by application-specific controls.

---

## Operational Risk

Within the hypothetical healthcare environment, failures in authentication, authorization, session security, input handling, and data-processing controls could expose sensitive patient information or permit unauthorized access to protected clinical functionality.

Authorization weaknesses affecting patient records could compromise confidentiality. Weaknesses affecting prescription functionality could affect both information integrity and patient safety.

Cross-site scripting could potentially expose authentication material or sensitive information if attacker-controlled content reaches an unsafe browser context.

The team's proposed hardware-backed MFA enhancement could reduce risks associated with compromised credentials but would not independently replace authorization, session security, recovery controls, input validation, secure output handling, or system-to-system authentication.

Risk ratings throughout this review represent potential operational consequences if the associated controls are absent, bypassed, or ineffective. They do not necessarily indicate confirmed exploitable vulnerabilities.

---

# Planned or Ongoing Upstream Contributions

## Seth

My planned contribution to OpenEMR is to support the team's proposed expansion of multi-factor authentication through hardware-backed authentication.

My code review focused on OpenEMR's existing authentication, authorization, session-validation, and MFA functionality, which provides a foundation for evaluating how a hardware-backed authentication factor could be integrated securely.

My contribution will focus on helping ensure that any proposed MFA enhancement works with OpenEMR's existing security controls rather than bypassing or duplicating them.

I also plan to contribute to documentation and security validation by using the manual-review findings to identify security requirements and test cases that should be considered before an upstream contribution is submitted.

## Mai

Mai plans to contribute to improving OpenEMR documentation and authentication guidance.

Potential contribution areas include updating outdated documentation, supporting development of authentication methods such as WebAuthn/FIDO2, and providing clearer documentation explaining how OpenEMR MFA should be configured, where it currently applies, and what limitations organizations should consider when developing authentication policies.

## Trey

Trey plans to investigate extending OpenEMR's existing MFA capabilities to the patient portal through hardware-backed authentication.

The proposed implementation will focus on server-side MFA enforcement, secure authentication-challenge verification, and prevention of authentication bypass while retaining existing authorization and session-management controls.

The intended contribution will consist of proposed source-code modifications, supporting security tests, and documentation submitted through the OpenEMR GitHub repository.

## Jacob

**PLACEHOLDER – JACOB: ADD PLANNED OR ONGOING UPSTREAM CONTRIBUTION**

## Erik

Erik plans to support the team's investigation into expanding OpenEMR's existing MFA capabilities through hardware-backed authentication using Nitrokey.

His analysis uses electronic prescribing as a security-sensitive use case where stronger authentication could provide additional protection.

Proposed validation criteria include:

- Successful authentication using a registered hardware security device
- Access denied when a required second factor is not successfully verified
- Preservation of existing prescription-specific permissions
- Preservation of existing MFA failure tracking and session protections
- Appropriate logging of hardware-backed authentication events
- Compatibility with existing authentication methods

---

# Team Collaboration

The team used the CYBR-8420 GitHub repository to assign responsibilities, document individual work, share findings, store automated scan results, and collaborate on the final code review.

**Team GitHub Repository:**

https://github.com/S3THs00/Group-Project-8420

The team also communicated outside GitHub to coordinate completion of individual portions, automated scanning, and final compilation.

---

# Learning Reflection

## Seth

### What did you learn?

I learned how much more manageable a security code review becomes when it is based on previously identified security scenarios and weaknesses. Instead of attempting to review the entire OpenEMR codebase, I was able to use our previous work involving authentication, MFA, authorization, and unauthorized access to identify the specific security-critical files and functions that needed to be examined.

The review also helped me better understand how multiple security controls work together. Authentication alone does not protect the application. Failed-login protections, MFA, session validation, replay protection, and authorization checks all contribute to preventing unauthorized access.

I also learned that automated scanning results need to be manually reviewed rather than automatically treated as confirmed vulnerabilities.

### What did you find most useful?

I found reviewing the actual OpenEMR source code and connecting it to the CWEs from our previous work most useful.

The scenario-based approach was particularly useful because OpenEMR is a large project. Reviewing the Semgrep results was also useful because it demonstrated the importance of validating automated findings against the actual source code before classifying them as vulnerabilities.

---

## Mai

### What did you learn?

This was my first time working on code analysis and using tools to identify weaknesses in code. I learned the importance of selecting tools that support the programming language used by the project.

I also encountered a configuration issue with one of the tools and treated troubleshooting that problem as part of the learning experience.

### What did you find most useful?

While reviewing the security and error findings generated by the tools, I learned that security is not only about sophisticated perimeter tools. It is also necessary to address the underlying causes of weaknesses and attempt to eliminate them.

Overall, I found it useful to work directly with the code and experiment with multiple analysis tools.

---

## Trey

### What did you learn?

Trey enjoyed moving from the project's higher-level OpenEMR analysis into the source-code portion of the project. Reviewing the code helped connect the team's earlier work on MFA, misuse cases, and security issues to the actual implementation.

### What did you find most useful?

OpenEMR is well documented but very large, which made identifying the most relevant code challenging.

Trey found generative AI useful for narrowing the review to files associated with his misuse cases and for organizing his analysis into a more professional form.

---

## Jacob

### What did you learn?

**PLACEHOLDER – JACOB: ADD RESPONSE**

### What did you find most useful?

**PLACEHOLDER – JACOB: ADD RESPONSE**

---

## Erik

### What did you learn?

Erik found that reviewing electronic prescribing clarified the distinction between authentication and authorization. A user may have permission to access prescription functionality without that alone establishing that the user's identity has been verified to the level appropriate for such a sensitive function.

This helped demonstrate where stronger MFA could add value, particularly because compromised prescribing credentials could have patient-safety consequences.

### What did you find most useful?

Erik found the scenario-based approach particularly useful because it allowed the code review to build directly on previously developed security requirements, assurance claims, and threat models instead of starting with the entire OpenEMR codebase.

He also found the automated scanning portion useful because manually reviewing Semgrep findings demonstrated that automated alerts do not automatically represent exploitable vulnerabilities.

---

# Team Reflection

**PLACEHOLDER – FINALIZE AFTER JACOB PROVIDES HIS REFLECTION**

The team's individual reflections demonstrate several common themes.

The scenario-based strategy made the large OpenEMR codebase more manageable by allowing team members to build directly on previous misuse cases, assurance cases, security requirements, and threat models.

The team also found that manual review and automated scanning complement one another. Automated tools such as Semgrep and Psalm can efficiently identify potentially risky patterns, but the findings must be reviewed in context before being classified as vulnerabilities.

Finally, the review helped connect high-level security concepts such as authentication, MFA, authorization, session management, input validation, and output encoding to their actual implementation within a large open-source healthcare application.

---

# References

## Team Project Sources

- https://github.com/S3THs00/Group-Project-8420
- https://github.com/S3THs00/Group-Project-8420/blob/main/proposal.md
- https://github.com/S3THs00/Group-Project-8420/blob/main/openemr-security-requirements-analysis.md
- https://github.com/S3THs00/Group-Project-8420/blob/main/Team-Assurance-Case.md
- https://github.com/S3THs00/Group-Project-8420/blob/main/openemr-threat-modeling-analysis.md

## OpenEMR Sources

- https://github.com/openemr/openemr
- https://www.open-emr.org/wiki/index.php/Multi-factor_Authentication
- https://www.open-emr.org/wiki/index.php/3.1_Auditing_in_OpenEMR
- https://github.com/openemr/openemr/issues/11851
- https://github.com/openemr/openemr/issues/12034

## Security and Analysis References

- https://cwe.mitre.org/
- https://docs.semgrep.dev/

**PLACEHOLDER – ADD PSALM DOCUMENTATION LINK**

---

# Remaining Items Before Submission

> **REMOVE THIS ENTIRE SECTION BEFORE FINAL SUBMISSION.**

- **Jacob:** Add Summary of Key Findings.
- **Jacob:** Add automated scanning results/output if his scan was completed.
- **Jacob:** Add planned upstream contribution.
- **Jacob:** Add both individual reflection responses.
- **Mai:** Add Psalm output/workflow link or output file if available.
- **Erik:** Upload/link `Semgrep-Results.json`.
- **Erik:** Upload/link `Semgrep-Metadata.txt`.
- **Evidence image:** Upload `Semgrep_01_Scan_Summary.png`.
- **Evidence image:** Upload `Mai_Psalm_01_Workflow_Results.png`.
- **Evidence image:** Upload `Erik_Semgrep_01_Scan_Summary.png`.
- Finalize Team Reflection after Jacob's reflection is received.
- Add Psalm documentation reference.
- Search this Markdown for `PLACEHOLDER` and resolve every occurrence.
- Verify all evidence links.
- Remove this Remaining Items section.
- Perform final assignment-requirement review.

# References

[TEAM – ADD FINAL REFERENCES USED DURING THE CODE REVIEW]
