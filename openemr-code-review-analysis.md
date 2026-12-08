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

The team agreed to use a scenario- and weakness-based code review strategy. This approach builds on the security scenarios examined throughout our previous OpenEMR assignments, including our misuse cases, assurance cases, and threat models.

Rather than attempting to review the entire OpenEMR codebase, the team focused the code review on modules and files associated with security-critical functions identified during our previous analysis.

The review focuses on areas including authentication and multi-factor authentication, authorization and access control, patient-record access, session security, account recovery, input handling, prescription processing, and external pharmacy/ePrescription interactions.

The team also used relevant Common Weakness Enumerations (CWEs) as a checklist to guide the manual and automated portions of the code review.

---

## Anticipated Challenges

The size and complexity of the OpenEMR codebase were expected to be major challenges during the review. OpenEMR contains numerous interconnected modules, and security controls such as authentication, authorization, session management, and database access may rely on shared functions rather than being implemented entirely within individual modules.

The scenario- and weakness-based strategy addresses these challenges by limiting the review to security-critical functions associated with the team's previously developed misuse cases, assurance claims, and threat models. Relevant CWEs provide an additional checklist for identifying specific weaknesses during the review.

Another anticipated challenge was distinguishing between proposed security requirements and controls that could be verified in the existing OpenEMR implementation. The team therefore documents whether a control was identified, requires additional verification, or represents a potential enhancement rather than assuming that the existence of a security mechanism establishes complete mitigation.

Automated scanning presented an additional challenge because static-analysis tools may identify potentially dangerous code patterns without understanding OpenEMR-specific security controls or application context. Automated findings were therefore treated as potential weaknesses requiring manual validation rather than automatically being classified as confirmed vulnerabilities.

---

## Security Scenarios Included in the Review

- Authentication and unauthorized access
- Multi-factor authentication
- Authorization and access control
- Patient-record access
- Nurse patient search and encounter management
- Account recovery
- Session management
- Prescription processing
- External pharmacy/ePrescription communication

---

## CWE Checklist

The team selected the following ten CWEs as the primary weakness checklist for the review. Individual reviewers identified additional CWEs where supported by their specific scenarios.

| CWE | Weakness | Relevant Security Area |
|---|---|---|
| CWE-287 | Improper Authentication | Authentication and MFA |
| CWE-307 | Improper Restriction of Excessive Authentication Attempts | Authentication |
| CWE-308 | Use of Single-Factor Authentication | MFA |
| CWE-294 | Authentication Bypass by Capture-Replay | MFA |
| CWE-862 | Missing Authorization | Authorization and protected resources |
| CWE-639 | Authorization Bypass Through User-Controlled Key | Patient/resource authorization |
| CWE-613 | Insufficient Session Expiration | Session management |
| CWE-352 | Cross-Site Request Forgery (CSRF) | Authenticated application functions |
| CWE-89 | SQL Injection | Database interactions |
| CWE-79 | Cross-Site Scripting (XSS) | Web application output |

Individual reviews also identified additional CWEs where relevant to their specific scenarios, including CWE-20, CWE-22, CWE-78, CWE-94, CWE-208, CWE-295, CWE-306, CWE-345, CWE-384, CWE-532, CWE-640, CWE-778, CWE-863, CWE-918, CWE-1004, and CWE-1275.

---

# Manual and Automated Code Review

## Seth Stutzman – Authentication and Authorization

### Review Scope

**Security scenario:** Unauthorized access, authentication, MFA, session security, and authorization.

### Source Code Reviewed

- `src/Common/Auth/AuthUtils.php` – Authentication, credential validation, and failed-login protections
- `src/Common/Acl/AclMain.php` – Centralized authorization and access-control checks
- `library/auth.inc.php` – Authentication and session validation
- `src/Common/Auth/MfaUtils.php` – Multi-factor authentication functionality

### Anticipated Challenges

One anticipated challenge was determining how OpenEMR implements authentication and authorization across multiple shared components rather than within a single file. Authentication, session validation, MFA, and authorization rely on separate utilities that work together to protect access to the application.

Another challenge was distinguishing between the presence of a security control and evidence that the control is consistently enforced throughout OpenEMR. The review therefore focused on identifying and evaluating the relevant authentication, MFA, session-validation, and authorization mechanisms without assuming that the existence of a control guarantees its use across every application component.

The scenario- and weakness-based review strategy helped address these challenges by narrowing the review to security-critical files associated with unauthorized access, authentication, MFA, session security, and authorization.

### Relevant CWEs

- CWE-287 – Improper Authentication
- CWE-307 – Improper Restriction of Excessive Authentication Attempts
- CWE-294 – Authentication Bypass by Capture-Replay
- CWE-862 – Missing Authorization
- CWE-613 – Insufficient Session Expiration

### Manual Code Review Findings

#### Seth CR-01 – User Authentication and Credential Validation

- **Relevant CWE:** CWE-287 – Improper Authentication
- **Related security scenario:** Unauthorized access and authentication
- **Code reviewed:** `src/Common/Auth/AuthUtils.php`
- **Description:** The `confirmUserPassword()` function performs multiple authentication checks before allowing a user to successfully authenticate. The code verifies that the username and password are not empty, confirms that the user exists and is active, verifies authentication and ACL group membership, retrieves the stored credential, validates the stored password hash, and verifies the supplied password against the stored hash.
- **Security significance:** These controls reduce the risk that an unauthenticated, inactive, or improperly configured user could gain access to OpenEMR. Authentication is also tied to account and group status rather than relying solely on possession of a valid password.
- **Status:** Control identified
- **Potential Risk:** High if these authentication controls were bypassed or incorrectly implemented because unauthorized users could potentially gain access to protected OpenEMR resources and sensitive healthcare information.
- **Evidence:** [AuthUtils.php – Authentication Utilities](https://github.com/openemr/openemr/blob/master/src/Common/Auth/AuthUtils.php)

#### Seth CR-02 – Failed-Login and Brute-Force Protection

- **Relevant CWE:** CWE-307 – Improper Restriction of Excessive Authentication Attempts
- **Related security scenario:** Unauthorized access and credential-guessing attacks
- **Code reviewed:** `src/Common/Auth/AuthUtils.php`
- **Description:** OpenEMR implements failed-login protections at both the user-account and IP-address levels. The authentication process checks failed-login counters before permitting additional authentication attempts, increments the appropriate counters after failed attempts, and can temporarily block further attempts after configured thresholds are reached. Authentication failures are also recorded through the audit logging system.
- **Security significance:** These controls reduce the ability of an attacker to perform unrestricted password guessing or credential-stuffing attacks against OpenEMR accounts. Using both account-based and IP-based counters provides multiple layers of protection against repeated authentication attempts.
- **Status:** Control identified; effectiveness is configuration dependent.
- **Potential Risk:** High if failed-login protections are disabled or configured with ineffective thresholds. The relevant maximum-failed-login settings can disable these checks when configured as zero, so deployment configuration affects the strength of the protection.
- **Evidence:**
  - [AuthUtils.php – Authentication and Failed-Login Controls](https://github.com/openemr/openemr/blob/master/src/Common/Auth/AuthUtils.php)
  - [CWE-307 – Improper Restriction of Excessive Authentication Attempts](https://cwe.mitre.org/data/definitions/307.html)
  - [CWE-208 – Observable Timing Discrepancy](https://cwe.mitre.org/data/definitions/208.html)

#### Seth CR-03 – Centralized Authorization and Default-Deny Access Control

- **Relevant CWE:** CWE-862 – Missing Authorization
- **Related security scenario:** Unauthorized access and authorization
- **Code reviewed:** `src/Common/Acl/AclMain.php`
- **Description:** OpenEMR implements centralized authorization checks through the `AclMain` class. The `aclCheckCore()` function determines whether a user has permission to access a specified protected resource. If no applicable ACL entries are found, the function denies access. The authorization logic also tracks explicit allow and deny results, with a denial taking precedence when determining the final access decision.
- **Security significance:** Centralized authorization and default-deny behavior reduce the risk that authenticated users can access functions or information outside their assigned permissions.
- **Status:** Control identified
- **Potential Risk:** High if application components fail to invoke the centralized ACL checks before providing access to protected resources.
- **Evidence:** [AclMain.php – Centralized Access Control Implementation](https://github.com/openemr/openemr/blob/master/src/Common/Acl/AclMain.php)

#### Seth CR-04 – Authenticated Session Validation and Expiration

- **Relevant CWE:** CWE-613 – Insufficient Session Expiration
- **Related security scenario:** Unauthorized access and session management
- **Code reviewed:** `library/auth.inc.php`
- **Description:** OpenEMR validates existing authenticated sessions before allowing continued access. The authentication logic calls `AuthUtils::authCheckSession()` for an already logged-in user. If the session fails validation, OpenEMR records the event, closes the session, and redirects the user to the login screen. The code also checks session expiration through `SessionTracker::isSessionExpired()` and forces logout when the configured timeout has been reached.
- **Security significance:** Revalidating authenticated sessions and enforcing expiration reduce the risk that an invalid, stale, or expired session can continue to access protected OpenEMR resources.
- **Status:** Control identified
- **Potential Risk:** High if session validation or expiration controls were bypassed or improperly configured.
- **Evidence:** [auth.inc.php – Authentication and Session Validation](https://github.com/openemr/openemr/blob/master/library/auth.inc.php)

#### Seth CR-05 – MFA Verification and TOTP Replay Protection

- **Relevant CWE:** CWE-294 – Authentication Bypass by Capture-Replay
- **Related security scenario:** Unauthorized access and multi-factor authentication
- **Code reviewed:** `src/Common/Auth/MfaUtils.php`
- **Description:** OpenEMR supports multiple MFA methods, including TOTP and U2F. For TOTP authentication, the implementation validates the submitted code against the user's registered MFA secret and uses the TOTP time-step to prevent reuse of previously accepted codes. The database update records the last successfully used time-step and only accepts a new authentication attempt when its time-step is newer. The update is performed atomically so concurrent requests cannot successfully reuse the same valid TOTP code. Failed MFA challenges are also recorded and subject to MFA attempt blocking.
- **Security significance:** MFA provides an additional authentication barrier if a user's password is compromised. Preventing reuse of previously accepted TOTP codes further reduces the risk that an attacker could capture a valid second-factor code and replay it.
- **Status:** Control identified
- **Potential Risk:** High if MFA verification or replay protection were bypassed.
- **Evidence:**
  - [MfaUtils.php – Multifactor Authentication Implementation](https://github.com/openemr/openemr/blob/master/src/Common/Auth/MfaUtils.php)
  - [OpenEMR Multi-factor Authentication Documentation](https://www.open-emr.org/wiki/index.php/Multi-factor_Authentication)

### Seth Summary of Key Findings

| Finding | CWE | Potential Risk | Status |
|---|---|---|---|
| User Authentication and Credential Validation | CWE-287 | High | Control Identified |
| Failed-Login and Brute-Force Protection | CWE-307 | High | Control Identified; Configuration Dependent |
| Centralized Authorization and Default-Deny Access Control | CWE-862 | High | Control Identified |
| Authenticated Session Validation and Expiration | CWE-613 | High | Control Identified |
| MFA Verification and TOTP Replay Protection | CWE-294 | High | Control Identified |

The manual review identified controls for credential validation, failed-login and brute-force protection, centralized authorization, authenticated session validation and expiration, and MFA replay protection. These controls work together to reduce the risk of unauthorized access rather than relying on a single authentication mechanism.

### Seth Automated Code Scanning

**Selected tools:** Semgrep and Psalm

Semgrep was successfully executed against the OpenEMR repository using the `security-audit` ruleset.

- **Git-tracked files evaluated:** 7,944
- **Rules loaded:** 225
- **Applicable rules run:** 117
- **Findings:** 212
- **Parsing success:** Greater than 99.9%
- **Files larger than 1 MB skipped:** 26
- **Files skipped through `.semgrepignore`:** 2,482

| Findings | Semgrep Rule | Security Concern |
|---:|---|---|
| 94 | `generic.html-templates.security.unquoted-attribute-var.unquoted-attribute-var` | Potential unsafe use of template variables in HTML attributes |
| 72 | `generic.html-templates.security.var-in-href.var-in-href` | Potential unsafe use of template variables in hyperlinks |
| 45 | `generic.html-templates.security.var-in-script-tag.var-in-script-tag` | Potential XSS risk from template variables used in JavaScript contexts |
| 1 | `generic.nginx.security.missing-ssl-version.missing-ssl-version` | Potentially insecure TLS protocol configuration |

The Semgrep results were treated as potential security findings rather than confirmed vulnerabilities.

A representative review was performed on `templates/portal/patient/onsite_document_list_view.html.twig`, which contained 22 `var-in-script-tag` findings. Many flagged variables use OpenEMR's `js_escape` filter, suggesting that a number of the alerts may represent false positives or risks already mitigated by application-specific escaping. One flagged use of `catname|attr` would require additional data-flow analysis before it could be classified as vulnerable.

The TLS-related finding identified a missing explicit `ssl_protocols` directive in `ci/nginx/nginx.conf`. Because this file is associated with the project's continuous-integration environment, the finding was not treated as evidence that a production OpenEMR deployment permits obsolete TLS protocols.

Psalm was also selected because OpenEMR is primarily a PHP application. An attempt was made to configure Psalm in a separate analysis environment so that OpenEMR's project dependencies would not be modified. The scan could not be completed locally because the PHP environment lacked required extensions and supporting dependencies, including `mbstring` and ZIP/unzip support. The limitation was documented rather than bypassing the tool requirements.

### Seth Automated Scan Outputs

- [Semgrep Full JSON Results](semgrep-results.json)
- [Semgrep Findings Summary](semgrep-summary.txt)

![Seth Semgrep Security Audit Scan Summary](Semgrep_01_Scan_Summary.PNG)

*Figure: Seth's repository-wide Semgrep security-audit scan of OpenEMR. The scan evaluated 7,944 Git-tracked files using 117 applicable rules and reported 212 findings for manual review.*

---

## Mai Abdalla – Nurse Patient Search, Encounter Management, and Prescription Entry

### Review Scope

Mai used the team's scenario-based strategy to review nurse interactions with OpenEMR. Her review focused on three functions previously examined through misuse cases, assurance cases, and threat modeling:

- Searching for patients
- Managing patient encounters
- Entering prescriptions for assigned patients

The scenario-based approach was selected because OpenEMR has a large codebase. Rather than reviewing files randomly, the previous security analysis was used to identify modules associated with the nurse workflow.

### Source Code Reviewed

- `patient_select.php`
- `encounter.php`
- `forms.php`

### Anticipated Challenges

The primary challenge was determining where to begin within OpenEMR's large codebase. Reviewing every file individually would be inefficient and difficult without extensive code-analysis experience.

The scenario-based approach addressed this challenge by using the team's earlier misuse cases, assurance cases, and threat model to identify the functions and files most relevant to the nurse workflow.

Another challenge was that several potentially insecure operations depend on functions implemented outside the reviewed files. Therefore, some findings require additional investigation before they can be treated as confirmed vulnerabilities.

### Relevant CWEs

- CWE-862 – Missing Authorization
- CWE-20 – Improper Input Validation
- CWE-79 – Improper Neutralization of Input During Web Page Generation
- CWE-352 – Cross-Site Request Forgery
- CWE-863 – Incorrect Authorization

### Manual Code Review Findings

#### Mai MR-01 – Potential Insufficient Patient-Level Authorization

- **CWE:** CWE-862 – Missing Authorization
- **File:** `patient_select.php`
- **Lines:** 42–44
- **Potential Risk:** Medium
- **Description:** The file checks general nurse permissions using `AclMain::aclCheckCore('patients', 'demo')`. The reviewed database retrieval did not demonstrate a patient-specific authorization check within this file.
- **Status:** Potential weakness; implementation of related functions requires additional verification.

#### Mai MR-02 – Potential Cross-Site Scripting Through Generated HTML

- **CWE:** CWE-79 – Improper Neutralization of Input During Web Page Generation
- **File:** `patient_select.php`
- **Lines:** 349 and 521–524
- **Potential Risk:** High
- **Description:** The review identified `generate_display_field()` and `collectItemizedRuleDisplayTitle()` as functions requiring verification of contextual output encoding. If patient-controlled or otherwise untrusted data reaches generated HTML without appropriate encoding, malicious JavaScript could potentially execute in another user's browser.
- **Status:** Requires additional verification; automated scanning also identified related code.

#### Mai MR-03 – Potential Improper Input Validation

- **CWE:** CWE-20 – Improper Input Validation
- **File:** `patient_select.php`
- **Lines:** 255–269
- **Potential Risk:** Low
- **Description:** Several values retrieved from HTTP requests are passed to `collectItemizedPatientsCdrReport()` without validation of expected data types or permitted values within the reviewed file.
- **Status:** Potential weakness; automated Psalm results also identified a type-related problem in this area.

#### Mai MR-04 – Potential Insufficient Encounter Authorization

- **CWE:** CWE-862 – Missing Authorization
- **File:** `encounter.php`
- **Lines:** 98–118
- **Potential Risk:** High
- **Description:** Encounter documents and notes are retrieved and displayed, while the reviewed code did not establish explicit encounter-sensitivity authorization for all of these operations.
- **Status:** Requires additional verification.

#### Mai MR-05 – Potential DOM-Based Cross-Site Scripting

- **CWE:** CWE-79 – Improper Neutralization of Input During Web Page Generation
- **File:** `encounter.php`
- **Lines:** 249–252
- **Potential Risk:** Low
- **Description:** The function `setDivContent(id, content)` uses jQuery `.html(content)`. If untrusted data can reach the `content` argument, HTML or JavaScript injection could occur.
- **Status:** Potential weakness dependent on data provenance.

#### Mai MR-06 – Potential Cross-Site Scripting Through Popover Content

- **CWE:** CWE-79 – Improper Neutralization of Input During Web Page Generation
- **File:** `encounter.php`
- **Lines:** 936–966
- **Potential Risk:** High
- **Description:** The reviewed Bootstrap popover configuration permits HTML and disables Bootstrap's built-in sanitization. Security depends on the trust and encoding of the content supplied to the popover.
- **Status:** Requires additional verification.

#### Mai MR-07 – Missing CSRF Protection When Attaching Procedure Orders

- **CWE:** CWE-352 – Cross-Site Request Forgery
- **File:** `forms.php`
- **Lines:** 100–118
- **Potential Risk:** High
- **Description:** The reviewed code uses a request parameter to attach orphaned procedure orders to the current encounter and update database records. The reviewed operation did not show CSRF-token verification in the identified code path.
- **Status:** Potential weakness requiring confirmation of surrounding request protections.

#### Mai MR-08 – Incorrect Encounter Sensitivity Authorization Check

- **CWE:** CWE-863 – Incorrect Authorization
- **File:** `forms.php`
- **Lines:** 603–617
- **Potential Risk:** Medium
- **Description:** The reviewed code uses `$attendant_type` when determining the sensitivity query. Psalm also identified the variable as undefined in the analyzed context, potentially causing the expression to default to `pid` and retrieve an unintended sensitivity value.
- **Status:** Manual and automated review identified the same concern.

#### Mai MR-09 – Missing Explicit Authorization Check Before Attaching Procedure Orders

- **CWE:** CWE-862 – Missing Authorization
- **File:** `forms.php`
- **Lines:** 112–121
- **Potential Risk:** Medium
- **Description:** The reviewed block updates a procedure order and calls `addForm()`, but an explicit permission check for modifying the encounter or attaching the procedure order was not identified within the reviewed block.
- **Status:** Requires verification of authorization in surrounding or called functions.

### Critical Security Functions Identified

The reviewed files contain several important defensive mechanisms:

- Parameterized SQL queries and bound values through functions such as `sqlStatement()`
- CSRF token generation and verification using `CsrfUtils`
- Access-control checks using `AclMain::aclCheckCore()`
- Output-encoding functions such as `attr()` and `text()`

The review also indicated that some of these controls may not be applied consistently across every examined operation.

### Mai Automated Code Scanning

Mai used **Semgrep and Psalm** to supplement the manual review.

Psalm successfully executed through GitHub Actions after configuration issues were resolved. The successful workflow included:

- Running the Psalm security scan
- Displaying the Psalm security results
- Uploading Psalm results to GitHub
- Reporting 10 errors and 1 warning in the workflow annotations

For `patient_select.php`, both Semgrep and Psalm identified concerns around code associated with `collectItemizedRuleDisplayTitle()`. Semgrep associated the pattern with potential CWE-79 cross-site scripting, while Psalm identified an invalid argument. Psalm also identified a type mismatch associated with `collectItemizedPatientsCdrReport()`, overlapping with the manual CWE-20 input-validation concern.

For `encounter.php`, Psalm identified a concern involving an `AclMain::aclCheckCore()` call and generated security labels involving potentially tainted HTML/text. Semgrep also identified several potential CWE-79 patterns.

For `forms.php`, Psalm identified `$attendant_type` as undefined in the analyzed context, overlapping with the manual CWE-863 authorization concern. Psalm and Semgrep also identified several potential CWE-79 patterns.

Automated findings were treated as potential weaknesses requiring validation rather than automatically being classified as confirmed vulnerabilities.

### Mai Automated Scan Outputs

- **Psalm:** Successfully executed through GitHub Actions.
  

![Mai Psalm Security Scan Workflow](Mai_Psalm_01_Workflow_Results.PNG)

*Figure: GitHub Actions workflow showing Mai's successful Psalm security scan of OpenEMR. The workflow completed the Psalm scan, displayed the security results, uploaded results to GitHub, and reported 10 errors and 1 warning.*

- **Semgrep:**
  
![Mai Semgrep Code Scanning](https://github.com/S3THs00/Group-Project-8420/blob/main/Mai-Semgrep%20Code%20Scanning%20Alert.png)

*Figure: GitHub code scanning showing Mai's successful Semgrep security scan of OpenEMR. The workflow completed the Semgrep scan, displayed the security results, uploaded results to GitHub*

### Mai Summary of Key Findings

| Finding | CWE | Potential Risk | Status |
|---|---|---|---|
| Patient-Level Authorization | CWE-862 | Medium | Requires Investigation |
| Generated HTML / XSS | CWE-79 | High | Requires Investigation |
| Improper Input Validation | CWE-20 | Low | Potential Weakness |
| Encounter Authorization | CWE-862 | High | Requires Investigation |
| DOM-Based XSS | CWE-79 | Low | Input Dependent |
| Popover Content / XSS | CWE-79 | High | Requires Investigation |
| Procedure-Order CSRF Protection | CWE-352 | High | Requires Investigation |
| Encounter Sensitivity Authorization | CWE-863 | Medium | Manual and Automated Concern |
| Procedure-Order Authorization | CWE-862 | Medium | Requires Investigation |

Mai's manual and automated reviews identified potential weaknesses involving authorization, input validation, cross-site scripting, CSRF protection, and encounter sensitivity decisions. CWE-79 was one of the most frequently identified weakness patterns in the automated results.

---

## Trey Moore – Patient Authentication, MFA, Authorization, and Session Security

### Review Scope

**Security scenarios reviewed:**

- Patient Authentication
- MFA Authentication
- Patient Authorization
- Password Recovery
- Session Management
- Prescription Exchange

### Source Code Reviewed

- `portal/index.php` – Patient portal login and authentication
- `src/Common/Auth/AuthUtils.php` – Password verification and authentication logic
- `src/Common/Auth/MfaUtils.php` – MFA implementation and verification
- `portal/home.php` – Authenticated patient access
- `portal/verify_session.php` – Patient portal session verification
- `src/Common/Session/SessionUtil.php` – Session and cookie security
- `controllers/C_Prescription.class.php` – Prescription access and processing
- `interface/eRx.php` – Electronic prescribing
- `src/Common/Acl/AclMain.php` – Access control and authorization

### Anticipated Challenges

The size and complexity of OpenEMR presented the biggest challenge because the application contains numerous interconnected modules. Another challenge was determining how security controls were implemented across different application components. Authentication, authorization, session management, and database interactions may rely on shared utility functions rather than being implemented directly within individual modules.

Some assurance claims and threats identified during earlier phases of the project may also represent proposed security requirements rather than verified implementations.

### Relevant CWEs

- CWE-287 – Improper Authentication
- CWE-307 – Improper Restriction of Excessive Authentication Attempts
- CWE-208 – Observable Timing Discrepancy
- CWE-308 – Use of Single-Factor Authentication
- CWE-294 – Authentication Bypass by Capture-Replay
- CWE-862 – Missing Authorization
- CWE-639 – Authorization Bypass Through User-Controlled Key
- CWE-640 – Weak Password Recovery Mechanism for Forgotten Password
- CWE-613 – Insufficient Session Expiration
- CWE-384 – Session Fixation
- CWE-1004 – Sensitive Cookie Without HttpOnly Flag
- CWE-1275 – Sensitive Cookie with Improper SameSite Attribute
- CWE-352 – Cross-Site Request Forgery
- CWE-345 – Insufficient Verification of Data Authenticity
- CWE-89 – SQL Injection
- CWE-79 – Cross-Site Scripting

### Manual Code Review Findings

#### Trey CR-01 – Patient Portal Authentication Enforcement

- **CWE:** CWE-287 – Improper Authentication
- **Security Requirement:** SR-01
- **Assurance Claim:** C1.1, C1.1.1
- **Description:** The patient portal authentication interface contains server-side authentication functionality responsible for processing patient login requests. The interface also includes a separate one-time authentication workflow that verifies CSRF tokens before processing authentication requests and records authentication events.
- **Status:** Authentication controls identified; consistent MFA enforcement requires additional verification.
- **Potential Risk:** High
- **Evidence:**
  - [portal/index.php – Patient Portal Authentication](https://github.com/openemr/openemr/blob/master/portal/index.php)
  - [AuthUtils.php – Authentication Utilities](https://github.com/openemr/openemr/blob/master/src/Common/Auth/AuthUtils.php)

#### Trey CR-02 – Credential Verification and Brute-Force Protection

- **CWE:** CWE-287, CWE-307, CWE-208
- **Security Requirement:** SR-01, SR-05
- **Assurance Claim:** C1.1.1, C1.1.4, C1.1.5
- **Description:** OpenEMR contains server-side controls for validating credentials, restricting excessive authentication attempts, recording unsuccessful authentication events, and reducing timing differences during authentication failures.
- **Status:** Credential verification, failed-login restrictions, and timing-attack mitigation controls identified; configuration and runtime effectiveness require additional verification.
- **Potential Risk:** High
- **Evidence:**
  - [AuthUtils.php – Authentication and Failed-Login Controls](https://github.com/openemr/openemr/blob/master/src/Common/Auth/AuthUtils.php)
  - [CWE-307](https://cwe.mitre.org/data/definitions/307.html)
  - [CWE-208](https://cwe.mitre.org/data/definitions/208.html)

#### Trey CR-03 – Multifactor Authentication and Replay Protection

- **CWE:** CWE-308, CWE-294
- **Security Requirement:** Mandatory MFA enforcement; prevention of authentication token reuse
- **Assurance Claim:** C1.1, C1.1.2, C1.1.3
- **Description:** OpenEMR's multifactor authentication utility contains functionality for validating time-based one-time passwords and preventing reuse of previously accepted authentication time intervals. OpenEMR Issue #12034 indicates that practitioner-facing MFA is not integrated into the patient portal authentication workflow and proposes native patient MFA.
- **Status:** Existing practitioner MFA and replay-prevention controls identified; patient MFA enforcement remains an assurance gap based on available evidence.
- **Potential Risk:** High
- **Evidence:**
  - [MfaUtils.php – Multifactor Authentication Implementation](https://github.com/openemr/openemr/blob/master/src/Common/Auth/MfaUtils.php)
  - [OpenEMR Issue #12034 – Patient MFA](https://github.com/openemr/openemr/issues/12034)

#### Trey CR-04 – Authenticated Patient Portal Access

- **CWE:** CWE-287, CWE-862, CWE-639
- **Security Requirement:** SR-01, SR-02
- **Assurance Claim:** C1, C1.1
- **Description:** The patient portal home module includes server-side session verification before providing access to patient portal functionality. The reviewed source code also generates CSRF tokens for use within the portal. Patient-specific authorization must remain independently enforced after authentication.
- **Status:** Session verification and CSRF controls identified; patient-specific authorization across all portal endpoints requires additional verification.
- **Potential Risk:** High
- **Evidence:**
  - [portal/home.php – Authenticated Patient Portal](https://github.com/openemr/openemr/blob/master/portal/home.php)
  - [portal/verify_session.php – Patient Session Verification](https://github.com/openemr/openemr/blob/master/portal/verify_session.php)

#### Trey CR-05 – Patient Account Recovery and One-Time Authentication

- **CWE:** CWE-640, CWE-294, CWE-352
- **Security Requirement:** Identity verification during account recovery; prevention of authentication bypass through recovery mechanisms
- **Assurance Claim:** C1.1.2, C1.1.3, C1.1.5
- **Description:** The patient portal login interface contains security controls associated with one-time authentication and account-related authentication workflows. Recovery procedures must provide sufficient identity verification without creating an alternative pathway that undermines the primary MFA requirement.
- **Status:** One-time authentication security controls identified; complete password-recovery and hardware-backed MFA recovery workflows require additional verification.
- **Potential Risk:** High
- **Evidence:**
  - [portal/index.php](https://github.com/openemr/openemr/blob/master/portal/index.php)
  - [OpenEMR Issue #12034](https://github.com/openemr/openemr/issues/12034)

#### Trey CR-06 – Session Management and Session Termination

- **CWE:** CWE-613, CWE-384, CWE-1004, CWE-1275
- **Security Requirement:** SR-04
- **Assurance Claim:** C1
- **Description:** OpenEMR's session-management utility contains functionality responsible for managing and terminating application sessions, including expiring session cookies and destroying active server-side sessions.
- **Status:** Session termination controls and timeout configuration identified; server-side inactivity enforcement, session identifier regeneration, and authentication-cookie attributes require additional verification.
- **Potential Risk:** High
- **Evidence:**
  - [SessionUtil.php – Session Management](https://github.com/openemr/openemr/blob/master/src/Common/Session/SessionUtil.php)
  - [portal/home.php](https://github.com/openemr/openemr/blob/master/portal/home.php)

#### Trey CR-07 – Prescription Data Protection and Secure Processing

- **CWE:** CWE-89, CWE-79, CWE-862
- **Description:** The reviewed prescription functionality uses parameterized database operations and output-encoding functions. Previous project work also referenced OpenEMR Issue #11851 concerning a missing authorization check in the electronic prescribing interface.
- **Status:** Parameterized database queries and output-encoding controls identified; prescription-specific authorization and external pharmacy transaction authenticity require additional verification.
- **Potential Risk:** High
- **Evidence:**
  - [C_Prescription.class.php](https://github.com/openemr/openemr/blob/master/controllers/C_Prescription.class.php)
  - [eRx.php – Lines 30–63](https://github.com/openemr/openemr/blob/master/interface/eRx.php#L30-L63)
  - [OpenEMR Issue #11851](https://github.com/openemr/openemr/issues/11851)

#### Trey CR-08 – Centralized Access Control and Authorization Enforcement

- **CWE:** CWE-862, CWE-639
- **Security Requirement:** SR-02, SR-26
- **Assurance Claim:** C1, C1.1
- **Description:** The OpenEMR access-control utility contains centralized functionality responsible for determining whether authenticated users possess the permissions required to access application resources and perform restricted actions.
- **Status:** Centralized authorization and default-denial behavior identified; consistent enforcement across application modules and patient-specific record ownership require additional verification.
- **Potential Risk:** High
- **Evidence:**
  - [AclMain.php – Centralized Access Control](https://github.com/openemr/openemr/blob/master/src/Common/Acl/AclMain.php)
  - [OpenEMR Issue #11851](https://github.com/openemr/openemr/issues/11851)

### Trey Summary of Key Findings

| Finding | CWE | Potential Risk | Status |
|---|---|---|---|
| Patient Portal Authentication Enforcement | CWE-287 | High | Control Identified |
| Credential Verification and Brute-Force Protection | CWE-287, CWE-307, CWE-208 | High | Control Identified |
| Multifactor Authentication and Replay Protection | CWE-308, CWE-294 | High | Enhancement Opportunity |
| Authenticated Patient Portal Access | CWE-287, CWE-862, CWE-639 | High | Requires Additional Verification |
| Patient Account Recovery and One-Time Authentication | CWE-640, CWE-294, CWE-352 | High | Partially Verified |
| Session Management and Session Termination | CWE-613, CWE-384, CWE-1004, CWE-1275 | High | Control Identified |
| Prescription Data Protection and Secure Processing | CWE-89, CWE-79, CWE-862 | High | Control Identified |
| Centralized Access Control and Authorization Enforcement | CWE-862, CWE-639 | High | Control Identified |

The manual review identified credential verification, brute-force protection, authentication logging, session termination, parameterized database queries, output encoding, and centralized authorization. The most significant assurance gap identified was the lack of verified MFA enforcement within the patient portal despite practitioner-facing MFA functionality.

### Trey Automated Code Scanning

The team-level Semgrep and Psalm scans documented in this report supplement Trey's scenario-based manual review.

---

## Jacob Linke – Physician MFA and Patient Medical History Access

### Review Scope

Following the team's scenario-based code review strategy, Jacob's review focuses on a physician authenticating with multi-factor authentication to access patient medical history records in OpenEMR. The scope aligns with the team's threat model, data flow diagram, and identified CWEs across login, MFA verification, session/ACL enforcement, and patient-history retrieval paths.

Because unauthorized access to patient medical history exposes protected health information and can affect clinical-care decisions, authentication, authorization, session security, and data-access controls are the primary focus.

### Source Code Reviewed

- `interface/login/login.php` – Login form rendering, session/cookie initialization, and framing/transport posture
- `interface/globals.php` – Global bootstrap, session handling, and application-wide security gates
- `library/auth.inc.php` – Authentication state and session validation routines
- `src/Common/Auth/AuthUtils.php` – Credential verification, MFA handling, and authentication utilities
- `interface/patient_file/history/history.php`
- `interface/patient_file/history/encounters.php` – Patient clinical history and encounter retrieval/rendering
- `interface/patient_file/download_template.php` – Patient-scoped document/history file handling

### Relevant CWEs

| CWE | Weakness | Relevance |
|---|---|---|
| CWE-287 | Improper Authentication | Credential and MFA verification logic for physician logins |
| CWE-308 | Use of Single-Factor Authentication | Ensuring MFA is enforced rather than allowing password-only access |
| CWE-613 | Insufficient Session Expiration | Idle timeouts, logout invalidation, and session/token lifetime |
| CWE-862 | Missing Authorization | Server-side permission/ACL checks before returning patient history |
| CWE-639 | Authorization Bypass Through User-Controlled Key | Verifying authorized access to requested patient/encounter/record IDs |
| CWE-89 | SQL Injection | Parameterized queries across credential, MFA, and patient-history lookups |
| CWE-79 | Cross-Site Scripting | Contextual output encoding when rendering history/encounter data |
| CWE-22 | Path Traversal | Safe path handling in patient document/history file operations |
| CWE-532 | Insertion of Sensitive Information into Log File | Avoiding credentials, MFA secrets/tokens, or excessive PHI in logs |
| CWE-778 | Insufficient Logging | Audit trail coverage for logins, MFA events, and PHI accesses |

### Manual Code Review Findings

#### Jacob MR-01 – Physician Authentication and MFA Flow

- **CWE:** CWE-287, CWE-308
- **Threat Model Link:** Spoofing / MFA and Credential Verification flows
- **Description:** `AuthUtils::confirmUserPassword()` validates active-user status, authentication/ACL group membership, per-IP and per-user failed-login lockouts, password verification, and password expiration before establishing user session variables. Held second-factor login functions re-check several authentication conditions, while separate functions track and gate MFA brute-force attempts.
- **Status:** Needs investigation; MFA tracking and lockout mechanics are present in `AuthUtils.php`, but end-to-end MFA enforcement for physician logins and history access requires verification.
- **Potential Risk:** High
- **Evidence:** `src/Common/Auth/AuthUtils.php`

#### Jacob MR-02 – Session Lifecycle, Cookies, and Token/Session State

- **CWE:** CWE-613
- **Threat Model Link:** Spoofing / Tampering
- **Description:** `AuthUtils::authCheckSession()` verifies active authentication session values against user records. Password-update functionality also revokes active OAuth2 refresh/access tokens. In `history.php`, `top.restoreSession()` is invoked on the edit action. Session idle timeouts, logout invalidation, and cookie flags such as Secure, HttpOnly, and SameSite still require verification across session and web configuration.
- **Status:** Needs investigation; session-hash checking and OAuth token revocation are present, while timeout, logout, and cookie attributes require verification.
- **Potential Risk:** High
- **Evidence:**
  - `src/Common/Auth/AuthUtils.php`
  - `interface/patient_file/history/history.php`

#### Jacob MR-03 – Patient History Authorization and Object-Level Access

- **CWE:** CWE-862, CWE-639
- **Threat Model Link:** Information Disclosure / Elevation of Privilege
- **Description:** Authentication utilities verify group and ACL membership. Within `interface/patient_file/history/history.php`, the patient identifier is retrieved from the active server session, read access is gated by `AclMain::aclCheckCore('patients', 'med')`, and write/edit controls are gated by additional ACL permissions.
- **Status:** Control identified in `history.php` and `AuthUtils.php`; related sub-views and patient-file endpoints require additional verification.
- **Potential Risk:** High
- **Evidence:**
  - `src/Common/Auth/AuthUtils.php`
  - `interface/patient_file/history/history.php`

#### Jacob MR-04 – SQL Query Parameterization in Authentication and History Lookups

- **CWE:** CWE-89
- **Threat Model Link:** Tampering
- **Description:** Queries reviewed inside `AuthUtils.php`, including credential/MFA lookups and password/token updates, use bound parameters through OpenEMR query functions. In `history.php`, the patient identifier is sourced from the session and passed into history functions whose underlying SQL resides in additional modules.
- **Status:** Control identified in `AuthUtils.php` queries; underlying SQL queries in history and encounter handlers require separate verification.
- **Potential Risk:** High
- **Evidence:**
  - `src/Common/Auth/AuthUtils.php`
  - `interface/patient_file/history/history.php`

#### Jacob MR-05 – Output Encoding and File Path Handling in History Views

- **CWE:** CWE-79, CWE-22
- **Threat Model Link:** Tampering / Spoofing
- **Description:** The reviewed authentication and patient-history code uses contextual encoding helpers such as `text()`, `xlt()`, `attr()`, and `js_escape()`. Reviewed include paths rely on application globals rather than direct raw user input. Some rendering operations are delegated to additional history modules.
- **Status:** Controls identified in reviewed output and path handling; delegated rendering requires additional verification.
- **Potential Risk:** Medium–High
- **Evidence:**
  - `src/Common/Auth/AuthUtils.php`
  - `interface/patient_file/history/history.php`

#### Jacob MR-06 – Audit Logging and Sensitive Data in Logs

- **CWE:** CWE-778, CWE-532
- **Threat Model Link:** Repudiation / Information Disclosure
- **Description:** Authentication utilities record authentication successes, failures, lockouts, and password-update outcomes through OpenEMR's event-audit infrastructure. Sensitive password data is cleared from memory. The reviewed history page does not directly establish complete PHI-read audit coverage.
- **Status:** Authentication logging controls identified; complete PHI-access auditing and log hygiene require verification.
- **Potential Risk:** Medium–High
- **Evidence:** `src/Common/Auth/AuthUtils.php`

### Jacob Summary of Key Findings

| Finding | CWE | Potential Risk | Status |
|---|---|---|---|
| Physician Authentication and MFA Flow | CWE-287, CWE-308 | High | Requires Verification |
| Session Lifecycle and Token State | CWE-613 | High | Requires Verification |
| Patient History Authorization | CWE-862, CWE-639 | High | Control Identified |
| SQL Query Parameterization | CWE-89 | High | Control Identified |
| Output Encoding and Path Handling | CWE-79, CWE-22 | Medium–High | Control Identified / Requires Verification |
| Audit Logging and Sensitive Data | CWE-778, CWE-532 | Medium–High | Requires Verification |

### Jacob Automated Code Scanning

### Automated Code Scanning

The Semgrep extension in Visual Studio Code was run against the reviewed standalone OpenEMR files (`AuthUtils.php`, `history.php`, `login.php`, and `globals.php`) and completed with **0 findings** reported in the VS Code Problems panel.

Because these files were inspected as standalone copies outside a full OpenEMR repository checkout, automated rule matching provides a baseline check rather than full cross-file data-flow or runtime verification. Accordingly, findings `MR-01` through `MR-06` remain grounded in manual source inspection aligned with the DFD and STRIDE threat model, and items such as end-to-end MFA enforcement (`CWE-308`), session/cookie settings (`CWE-613`), authorization/IDOR coverage (`CWE-862`, `CWE-639`), and audit log completeness (`CWE-778`) still depend on manual code and configuration review.

---

## Erik Osmera – External Pharmacy Prescription Exchange

### Review Scope

Following the team's scenario-based code review strategy, Erik's review focused on the external pharmacy prescription exchange. The scope was derived from previous misuse cases, security requirements SR-25 through SR-30, assurance claims C1.1 through C1.4, and the threat model.

In addition to reviewing security controls associated with electronic prescribing, the review evaluated how OpenEMR's existing authentication architecture protects sensitive prescription functions and identified areas where expanding MFA functionality could provide additional protection.

### Review Environment

- **Project:** OpenEMR
- **Reviewed commit:** `8fbfb66f4eb85ba5b5bfffb3538dbe5c43de9f29`
- **Review strategy:** Scenario-based
- **Automated scanner:** Semgrep Community Edition 1.188.0

### Source Code Reviewed

- `interface/eRx.php`
- `interface/eRxGlobals.php`
- `interface/eRxStore.php`
- `controllers/C_Prescription.class.php`
- `interface/globals.php`
- `library/auth.inc.php`
- `src/Common/Auth/`
- `src/Rx/`
- `src/Common/Acl/`

### Anticipated Challenges

The biggest anticipated challenge was determining which portions of the OpenEMR codebase were responsible for the electronic prescribing workflow. OpenEMR relies on shared authentication and authorization functions as well as third-party electronic prescribing integrations, meaning that not all security controls associated with this scenario exist within a single module.

Another anticipated challenge was that automated scanning could identify potentially insecure coding practices without necessarily understanding the context in which they were used.

The scenario-based approach narrowed the review to files and functions associated with existing security requirements and assurance claims.

### Relevant CWEs

| CWE | Weakness | Relevance |
|---|---|---|
| CWE-287 | Improper Authentication | Verification of user identities |
| CWE-308 | Use of Single-Factor Authentication | MFA enforcement for sensitive functions |
| CWE-306 | Missing Authentication for Critical Function | Authentication of external systems |
| CWE-862 | Missing Authorization | Prescription permission enforcement |
| CWE-863 | Incorrect Authorization | Prescription-specific access restrictions |
| CWE-319 | Cleartext Transmission of Sensitive Information | Prescription data transmission |
| CWE-295 | Improper Certificate Validation | External service communications |
| CWE-778 | Insufficient Logging | Authentication and prescription accountability |
| CWE-89 | SQL Injection | Prescription database interactions |
| CWE-79 | Cross-Site Scripting | Presentation of prescription information |

### Manual Code Review Findings

#### Erik MR-01 – Prescription Authorization Enforcement

- **CWE:** CWE-862 – Missing Authorization
- **Security Requirement:** SR-26
- **Assurance Claim:** C1.1
- **Description:** The electronic prescribing interface performs a server-side access-control check requiring users to have the appropriate prescription permissions. It also verifies that an authenticated user is associated with the active session.
- **Status:** Control identified; pharmacy-specific authorization requires additional verification.
- **Potential Risk:** High
- **Evidence:**
  - [eRx.php – Lines 30–63](https://github.com/openemr/openemr/blob/master/interface/eRx.php#L30-L63)
  - [OpenEMR Issue #11851](https://github.com/openemr/openemr/issues/11851)

#### Erik MR-02 – TLS Certificate Validation

- **CWE:** CWE-295 – Improper Certificate Validation
- **Security Requirement:** SR-27
- **Assurance Claim:** C1.2
- **Description:** The electronic prescribing interface passes a configurable certificate-verification setting to its integration component. Certificate verification defaults to enabled, but effectiveness depends on integration and deployment configuration.
- **Status:** Configuration-dependent control
- **Potential Risk:** High
- **Evidence:** [eRx.php – Lines 44–55](https://github.com/openemr/openemr/blob/master/interface/eRx.php#L44-L55)

#### Erik MR-03 – SQL Injection Protection

- **CWE:** CWE-89 – SQL Injection
- **Security Requirement:** SR-29
- **Assurance Claim:** C1.3
- **Description:** The prescription controller contains database operations that use parameterized queries and bound values.
- **Status:** Control identified within reviewed operations
- **Potential Risk:** High
- **Evidence:** [C_Prescription.class.php – Lines 187–202](https://github.com/openemr/openemr/blob/master/controllers/C_Prescription.class.php#L187-L202)

#### Erik MR-04 – Cross-Site Scripting Protection

- **CWE:** CWE-79 – Cross-Site Scripting
- **Security Requirement:** SR-30
- **Assurance Claim:** C1.3
- **Description:** The electronic prescribing interface uses contextual output-encoding functions including `text()` and `attr()`.
- **Status:** Control identified within reviewed operations
- **Potential Risk:** High
- **Evidence:** [eRx.php – Lines 158–180](https://github.com/openemr/openemr/blob/master/interface/eRx.php#L158-L180)

#### Erik MR-05 – Prescription and Authentication Audit Logging

- **CWE:** CWE-778 – Insufficient Logging
- **Security Requirement:** SR-28
- **Assurance Claim:** C1.4
- **Description:** The electronic prescribing interface incorporates OpenEMR's logging infrastructure. Shared authentication code also contains audit logging for authentication and session-related events. The review did not establish whether all prescription creation, modification, transmission, and refill activities generate sufficiently detailed audit records.
- **Status:** Logging controls identified; completeness requires additional verification.
- **Potential Risk:** Medium–High
- **Evidence:**
  - [eRx.php](https://github.com/openemr/openemr/blob/master/interface/eRx.php)
  - [auth.inc.php](https://github.com/openemr/openemr/blob/master/library/auth.inc.php)
  - [OpenEMR Auditing Documentation](https://www.open-emr.org/wiki/index.php/3.1_Auditing_in_OpenEMR)

#### Erik MR-06 – External Pharmacy Authentication and Authorization

- **CWE:** CWE-306, CWE-863
- **Security Requirements:** SR-25, SR-26
- **Assurance Claim:** C1.1
- **Description:** OpenEMR provides authentication and authorization controls for users initiating electronic prescribing activities. Authentication and authorization of external pharmacy systems also depend on the configured electronic-prescribing integration.
- **Status:** Needs investigation; assurance evidence gap rather than a confirmed vulnerability.
- **Potential Risk:** High
- **Evidence:** [OpenEMR Rx Source Directory](https://github.com/openemr/openemr/tree/master/src/Rx)

#### Erik MR-07 – MFA Enforcement for Electronic Prescribing

- **CWE:** CWE-308 – Use of Single-Factor Authentication
- **Assurance Claim:** C1.1
- **Description:** The electronic prescribing interface verifies that the user has an authenticated session and appropriate prescription permissions. The reviewed interface did not independently establish that the user completed MFA before accessing electronic-prescribing functionality.
- **Status:** Potential security enhancement; application-wide MFA enforcement requires further verification.
- **Potential Risk:** High if password-only authentication is permitted for sensitive practitioner accounts.
- **Evidence:**
  - [eRx.php – Lines 30–63](https://github.com/openemr/openemr/blob/master/interface/eRx.php#L30-L63)
  - [OpenEMR MFA Documentation](https://www.open-emr.org/wiki/index.php/Multi-factor_Authentication)

#### Erik MR-08 – Existing MFA Authentication Architecture

- **CWE:** CWE-287 – Improper Authentication
- **Assurance Claim:** C1.1
- **Description:** OpenEMR's shared authentication code contains mechanisms for managing authentication attempts awaiting second-factor verification and for tracking failed MFA challenges.
- **Status:** Existing MFA architecture identified; Nitrokey compatibility and integration require further evaluation.
- **Potential Risk:** High if an additional authentication factor is incorrectly integrated.
- **Evidence:**
  - [auth.inc.php – Lines 30–133](https://github.com/openemr/openemr/blob/master/library/auth.inc.php#L30-L133)
  - [AuthUtils.php – Lines 1616–1659](https://github.com/openemr/openemr/blob/master/src/Common/Auth/AuthUtils.php#L1616-L1659)
  - [Team Project Proposal](https://github.com/S3THs00/Group-Project-8420/blob/main/proposal.md)

### Erik Automated Code Scanning

Erik used **Semgrep Community Edition 1.188.0** to supplement the manual code review. The automated scan followed the scenario-based strategy and was scoped to components associated with electronic prescribing, authentication, MFA, session management, and authorization.

### Scan Summary

- **Files scanned:** 89
- **Findings:** 4
- **Unique rules:** 3
- **Error severity:** 1
- **Warning severity:** 3
- **Scanning errors:** 0
- **Approximate scan time:** 4.44 seconds
- **Automatically validated vulnerabilities:** 0

#### Erik AR-01 – Potential Command Execution

- **Semgrep CWE:** CWE-94 – Code Injection
- **Related CWE:** CWE-78 – OS Command Injection
- **Severity:** Error
- **Confidence:** Low
- **File:** `controllers/C_Prescription.class.php`
- **Line:** 1213
- **Description:** Semgrep identified a dynamically constructed command used by prescription fax functionality. Manual review identified input validation associated with the fax number, but the use of dynamically constructed system commands warrants additional review.
- **Disposition:** Potential weakness; exploitability not established.
- **Evidence:**
  - [C_Prescription.class.php – Line 1213 at Reviewed Commit](https://github.com/openemr/openemr/blob/8fbfb66f4eb85ba5b5bfffb3538dbe5c43de9f29/controllers/C_Prescription.class.php#L1213)
  - [Semgrep exec-use Rule](https://semgrep.dev/r?q=php.lang.security.exec-use.exec-use)

#### Erik AR-02 – Potential Server-Side Request Forgery

- **CWE:** CWE-918 – Server-Side Request Forgery
- **Severity:** Warning
- **Confidence:** Medium
- **File:** `interface/globals.php`
- **Line:** 301
- **Description:** Semgrep identified a file-path operation involving externally influenced information. Manual review determined that the flagged operation checks whether a local site directory exists and does not explicitly initiate an external network request.
- **Disposition:** Likely false positive for the reported SSRF classification.
- **Evidence:**
  - [globals.php – Line 301 at Reviewed Commit](https://github.com/openemr/openemr/blob/8fbfb66f4eb85ba5b5bfffb3538dbe5c43de9f29/interface/globals.php#L301)
  - [Semgrep tainted-filename Rule](https://semgrep.dev/r?q=php.lang.security.injection.tainted-filename.tainted-filename)

#### Erik AR-03 – Potential Unsafe Private-Key File Deletion

- **CWE:** CWE-22 – Path Traversal
- **Severity:** Warning
- **Confidence:** Low
- **File:** `src/Common/Auth/OAuth2KeyConfig.php`
- **Description:** Semgrep generated a finding associated with a file-deletion operation involving an OAuth2 private-key path. The file path is constructed using application-controlled key configuration.
- **Disposition:** Likely false positive pending complete verification of path provenance.
- **Evidence:**
  - [OAuth2KeyConfig.php – Lines 55–77 at Reviewed Commit](https://github.com/openemr/openemr/blob/8fbfb66f4eb85ba5b5bfffb3538dbe5c43de9f29/src/Common/Auth/OAuth2KeyConfig.php#L55-L77)
  - [OAuth2KeyConfig.php – Lines 195–205 at Reviewed Commit](https://github.com/openemr/openemr/blob/8fbfb66f4eb85ba5b5bfffb3538dbe5c43de9f29/src/Common/Auth/OAuth2KeyConfig.php#L195-L205)
  - [Semgrep unlink-use Rule](https://semgrep.dev/r?q=php.lang.security.unlink-use.unlink-use)

#### Erik AR-04 – Potential Unsafe Public-Key File Deletion

- **CWE:** CWE-22 – Path Traversal
- **Severity:** Warning
- **Confidence:** Low
- **File:** `src/Common/Auth/OAuth2KeyConfig.php`
- **Description:** Semgrep generated a second finding associated with deletion of an OAuth2 public-key file. As with the private-key finding, the path is constructed through OpenEMR's OAuth2 key configuration.
- **Disposition:** Likely false positive pending complete verification of path provenance.
- **Evidence:**
  - [OAuth2KeyConfig.php – Lines 195–205 at Reviewed Commit](https://github.com/openemr/openemr/blob/8fbfb66f4eb85ba5b5bfffb3538dbe5c43de9f29/src/Common/Auth/OAuth2KeyConfig.php#L195-L205)
  - [Semgrep unlink-use Rule](https://semgrep.dev/r?q=php.lang.security.unlink-use.unlink-use)

The automated scan did not identify findings directly associated with MFA enforcement or second-factor verification. The absence of an automated finding does not establish that MFA is consistently enforced, demonstrating the importance of manual review for authentication requirements and business logic.

### Erik Automated Scan Output

![Erik Semgrep Scenario-Specific Scan Summary](Erik_Scan_Summary.png)

*Figure: Erik's scenario-specific Semgrep scan of OpenEMR electronic prescribing and authentication components scanned 89 files and reported four findings across three rules with no scanning errors.*

### Erik Summary of Key Findings

| Finding | CWE | Potential Risk | Status |
|---|---|---|---|
| Prescription Authorization | CWE-862 | High | Control Identified |
| Certificate Validation | CWE-295 | High | Configuration Dependent |
| SQL Injection Protection | CWE-89 | High | Control Identified |
| Cross-Site Scripting Protection | CWE-79 | High | Control Identified |
| Audit Logging | CWE-778 | Medium–High | Requires Verification |
| External Pharmacy Authentication | CWE-306, CWE-863 | High | Requires Verification |
| MFA Enforcement | CWE-308 | High | Enhancement Opportunity |
| Existing MFA Architecture | CWE-287 | High | Control Identified |
| Command Execution | CWE-94, CWE-78 | High | Requires Investigation |
| SSRF | CWE-918 | Undetermined | Likely False Positive |
| File Deletion | CWE-22 | Undetermined | Likely False Positive |

---

# Team Automated Code Scanning

## Scanning Strategy

The team selected **Semgrep** and **Psalm** to supplement the scenario- and weakness-based manual code review.

Semgrep provides static-analysis rules capable of identifying potentially dangerous patterns across PHP, templates, configuration files, and other source-code formats. Psalm provides PHP-specific static analysis and was useful for identifying type, taint, and application-security concerns.

Automated findings were not treated as confirmed vulnerabilities without manual review. This was especially important because generic static-analysis rules may not recognize OpenEMR-specific security functions, escaping mechanisms, data provenance, or application context.

## Semgrep Results

Two documented Semgrep approaches were used.

### Repository-Wide Semgrep Scan

Seth's repository-wide `security-audit` scan evaluated 7,944 Git-tracked files using 117 applicable rules and reported 212 findings.

The majority involved variables used within HTML/template contexts:

- 94 unquoted attribute-variable findings
- 72 variables used in hyperlinks
- 45 variables used in script tags
- 1 missing explicit SSL/TLS protocol configuration finding

Manual examination showed that some flagged values already use OpenEMR-specific escaping, demonstrating that scanner alerts require contextual validation.

Outputs:

- [Semgrep Full JSON Results](semgrep-results.json)
- [Semgrep Findings Summary](semgrep-summary.txt)

### Scenario-Specific Semgrep Scan

Erik's scenario-specific scan examined 89 files associated with electronic prescribing and supporting authentication components.

It reported four findings across three rules with no scanning errors. Manual validation indicated that three findings were likely false positives or required additional context, while the command-execution finding warranted additional investigation.

![Erik Semgrep Scenario-Specific Scan Summary](Erik_Scan_Summary.png)

## Psalm Results

Mai successfully executed Psalm through GitHub Actions.

The workflow:

- Checked out OpenEMR
- Configured PHP
- Installed dependencies
- Downloaded Psalm
- Initialized Psalm configuration
- Ran the Psalm security scan
- Displayed the security results
- Uploaded the results to GitHub

The workflow reported **10 errors and 1 warning**.

Mai's Psalm analysis overlapped with several manual findings involving input validation, potentially tainted output, and authorization-related code.

![Mai Psalm Security Scan Workflow](Mai_Psalm_01_Workflow_Results.PNG)

Seth also attempted to configure Psalm locally in a separate analysis environment. The local scan could not be completed because the environment lacked required PHP extensions and ZIP/unzip support. This limitation was documented rather than modifying the OpenEMR project simply to satisfy scanner dependencies.

## Automated Review Conclusion

The automated review demonstrated that static-analysis tools are useful for identifying areas that warrant closer investigation, but automated findings must be interpreted within application context.

The scans also showed the value of using more than one analysis method. Repository-wide scanning identified broad coding patterns, scenario-specific scanning focused attention on security-critical workflows, PHP-specific analysis identified language-level issues, and manual review helped distinguish meaningful findings from false positives or already-mitigated patterns.

---

# Part 2 – Key Findings and Contributions

## Summary of Key Findings

| Finding | CWE | Potential Risk | Status | Contributor |
|---|---|---|---|---|
| User Authentication and Credential Validation | CWE-287 | High | Control Identified | Seth |
| Failed-Login and Brute-Force Protection | CWE-307 | High | Control Identified; Configuration Dependent | Seth |
| Centralized Authorization and Default-Deny Access Control | CWE-862 | High | Control Identified | Seth |
| Authenticated Session Validation and Expiration | CWE-613 | High | Control Identified | Seth |
| MFA Verification and TOTP Replay Protection | CWE-294 | High | Control Identified | Seth |
| Patient-Level Authorization | CWE-862 | Medium | Requires Investigation | Mai |
| Generated HTML / XSS | CWE-79 | High | Requires Investigation | Mai |
| Improper Input Validation | CWE-20 | Low | Potential Weakness | Mai |
| Encounter Authorization | CWE-862 | High | Requires Investigation | Mai |
| Procedure-Order CSRF Protection | CWE-352 | High | Requires Investigation | Mai |
| Encounter Sensitivity Authorization | CWE-863 | Medium | Manual and Automated Concern | Mai |
| Patient Portal Authentication Enforcement | CWE-287 | High | Control Identified | Trey |
| Credential Verification and Brute-Force Protection | CWE-287, CWE-307, CWE-208 | High | Control Identified | Trey |
| Multifactor Authentication and Replay Protection | CWE-308, CWE-294 | High | Enhancement Opportunity | Trey |
| Authenticated Patient Portal Access | CWE-287, CWE-862, CWE-639 | High | Requires Additional Verification | Trey |
| Patient Account Recovery and One-Time Authentication | CWE-640, CWE-294, CWE-352 | High | Partially Verified | Trey |
| Session Management and Session Termination | CWE-613, CWE-384, CWE-1004, CWE-1275 | High | Control Identified | Trey |
| Prescription Data Protection and Secure Processing | CWE-89, CWE-79, CWE-862 | High | Control Identified | Trey |
| Centralized Access Control and Authorization Enforcement | CWE-862, CWE-639 | High | Control Identified | Trey |
| Physician Authentication and MFA Flow | CWE-287, CWE-308 | High | Requires Verification | Jacob |
| Session Lifecycle and Token State | CWE-613 | High | Requires Verification | Jacob |
| Patient History Authorization | CWE-862, CWE-639 | High | Control Identified | Jacob |
| SQL Query Parameterization | CWE-89 | High | Control Identified | Jacob |
| Output Encoding and Path Handling | CWE-79, CWE-22 | Medium–High | Control Identified / Requires Verification | Jacob |
| Audit Logging and Sensitive Data | CWE-778, CWE-532 | Medium–High | Requires Verification | Jacob |
| Prescription Authorization Enforcement | CWE-862 | High | Control Identified | Erik |
| TLS Certificate Validation | CWE-295 | High | Configuration Dependent | Erik |
| SQL Injection Protection | CWE-89 | High | Control Identified | Erik |
| Cross-Site Scripting Protection | CWE-79 | High | Control Identified | Erik |
| Prescription and Authentication Audit Logging | CWE-778 | Medium–High | Requires Verification | Erik |
| External Pharmacy Authentication and Authorization | CWE-306, CWE-863 | High | Requires Verification | Erik |
| MFA Enforcement for Electronic Prescribing | CWE-308 | High | Enhancement Opportunity | Erik |
| Existing MFA Authentication Architecture | CWE-287 | High | Control Identified | Erik |

---

## Operational Risk

The team's manual and automated reviews show that OpenEMR contains important controls for authentication, failed-login protection, MFA, session validation, centralized authorization, parameterized database access, output encoding, and electronic-prescribing authorization.

Several controls are configuration dependent or require additional verification to establish consistent enforcement across the application.

Within the hypothetical healthcare environment, failures in these controls could have significant consequences. Unauthorized access could expose protected health information, compromise user accounts, allow users to access records outside their assigned permissions, or permit unauthorized changes to clinical information.

Prescription-related weaknesses are particularly significant because unauthorized prescribing activity could affect both information security and patient safety.

Cross-site scripting and CSRF weaknesses could potentially allow an attacker to perform actions through another user's authenticated session or expose sensitive information. Weak session-management controls could allow unauthorized continued access after credentials or session identifiers are compromised.

Incomplete audit logging could make it more difficult to detect, investigate, or establish accountability for unauthorized activity involving patient records, authentication events, or prescriptions.

The team's proposed hardware-backed MFA enhancement could reduce risks associated with compromised credentials, but MFA does not replace authorization, session security, account-recovery protections, input/output security, secure system-to-system communication, or audit logging. These controls must operate together to provide defense in depth.

---

# Planned or Ongoing Upstream Contributions

## Seth Stutzman

My planned contribution to OpenEMR is to support the team's proposed expansion of multi-factor authentication through hardware-backed authentication. My code review focused on OpenEMR's existing authentication, authorization, session-validation, and MFA functionality, which provides a foundation for evaluating how a hardware-backed authentication factor could be integrated securely.

My contribution will focus on helping ensure that any proposed MFA enhancement works with OpenEMR's existing security controls rather than bypassing or duplicating them. This includes maintaining failed-login protections, session validation and expiration, centralized authorization checks, MFA challenge protections, and safeguards against replay of previously accepted authentication credentials.

I also plan to contribute to the documentation and security validation of the proposed enhancement by using the findings from the manual code review to identify security requirements and test cases that should be considered before an upstream contribution is submitted to OpenEMR.

## Mai Abdalla

Mai's planned contribution includes supporting improvements to OpenEMR documentation and authentication guidance. Her review identified opportunities to provide clearer information about MFA configuration, where authentication controls apply, and limitations that organizations should consider when developing authentication policies.

Additional potential contribution areas include supporting stronger authentication methods such as WebAuthn/FIDO2 and using manual and automated analysis to help identify security protections that may not be applied consistently across security-sensitive functions.

## Trey Moore

Trey plans to investigate extending OpenEMR's existing MFA capabilities to the patient portal through hardware-backed authentication and to evaluate how the enhancement could integrate with existing authentication, authorization, and session-management controls.

The intended contribution includes proposed source-code modifications, supporting security tests, and documentation submitted through the OpenEMR GitHub repository.

## Jacob Linke

Jacob plans to support the team's efforts around access control verification, session/audit reliability, and repeatable security checks across OpenEMR's authentication and clinical data workflows. Building on the code review, this includes helping document clear authorization and session lifecycle expectations, verifying audit trail coverage for sensitive patient record access, and establishing low-friction static analysis workflows that can be run consistently alongside manual review.

## Erik Osmera

Erik plans to support the team's investigation into expanding OpenEMR's existing MFA capabilities through hardware-backed authentication using Nitrokey.

His individual analysis uses electronic prescribing as a security-sensitive use case where stronger authentication could provide additional protection.

The planned contribution includes supporting documentation and proposed validation criteria demonstrating how hardware-backed MFA could protect practitioner accounts with access to sensitive clinical functionality.

Proposed validation criteria include:

- Successful authentication using a registered hardware security device
- Access denied when a required second factor is not successfully verified
- Preservation of existing prescription-specific permissions
- Preservation of existing MFA failure tracking and session protections
- Appropriate logging of hardware-backed authentication events
- Compatibility with existing authentication methods

These criteria would help evaluate the team's proposed implementation without requiring changes to the external pharmacy integration itself.

---

# Team Collaboration

The team used the CYBR-8420 GitHub repository to assign responsibilities, document individual work, share findings, and collaborate on the final code review.

- [OpenEMR Security Enhancement Project Repository](https://github.com/S3THs00/Group-Project-8420)
- [Project Proposal](https://github.com/S3THs00/Group-Project-8420/blob/main/proposal.md)
- [Security Requirements Analysis](https://github.com/S3THs00/Group-Project-8420/blob/main/openemr-security-requirements-analysis.md)
- [Team Assurance Case](https://github.com/S3THs00/Group-Project-8420/blob/main/Team-Assurance-Case.md)
- [Threat Modeling Analysis](https://github.com/S3THs00/Group-Project-8420/blob/main/openemr-threat-modeling-analysis.md)
- [Code Review Analysis](https://github.com/S3THs00/Group-Project-8420/blob/main/openemr-code-review-analysis.md)

The repository and GitHub Issues document the team's individual assignments, findings, automated scanning work, and collaboration throughout the project.

---

# Learning Reflection

## Seth Stutzman

### What did you learn?

I learned how much more manageable a security code review becomes when it is based on previously identified security scenarios and weaknesses. Instead of attempting to review the entire OpenEMR codebase, I was able to use our previous work involving authentication, MFA, authorization, and unauthorized access to identify the specific security-critical files and functions that needed to be examined.

The review also helped me better understand how multiple security controls work together. Authentication alone does not protect the application. Failed-login protections, MFA, session validation, replay protection, and authorization checks all contribute to preventing unauthorized access.

I also learned that automated scanning results need to be manually reviewed rather than automatically treated as confirmed vulnerabilities.

### What did you find most useful?

I found reviewing the actual OpenEMR source code and connecting it to the CWEs from our previous work most useful. It was helpful to see how concepts we discussed throughout the semester, such as default-deny authorization, brute-force protection, session expiration, and MFA replay protection, are implemented in a real-world application.

I also found the scenario-based approach useful because OpenEMR is a large project. Using our previous security analysis to narrow the scope made it much easier to identify the portions of the codebase that were relevant to our project.

Reviewing the Semgrep results was also useful because it demonstrated the importance of validating automated findings against the actual source code before classifying them as vulnerabilities.

---

## Mai Abdalla

### What did you learn?

This was my first time working on code analysis and using tools to identify weaknesses in code. I learned the importance of choosing tools that support the language used by the project.

I ran into configuration issues with one of the automated tools, but I treated those problems as part of the learning experience and worked through them.

While reviewing the security and error labels generated by the tools, I learned that security is not only about sophisticated perimeter security tools. It is also necessary to identify and address weaknesses within the application itself and attempt to eliminate the root causes.

### What did you find most useful?

I found working directly with the code and experimenting with multiple analysis tools most useful. The process showed how automated analysis can identify possible weaknesses while manual review is still necessary to determine whether a reported issue represents a real security problem.

---

## Trey Moore

### What did you learn?

Trey enjoyed moving from the project's higher-level OpenEMR analysis into the source-code portion of the project. Reviewing the code helped connect the team's earlier work on MFA, misuse cases, and security issues to the actual implementation.

### What did you find most useful?

OpenEMR is well documented but very large, which made identifying the most relevant code challenging. Trey found generative AI useful for narrowing the review to files associated with his misuse cases and for organizing his analysis into a more professional form.

---

## Jacob Linke

### What did you learn?
Inspecting the actual source code of a large open-source system like OpenEMR demonstrated how complex real-world security workflows are and why thoroughness is essential when drafting threat models and code review documentation. Although configuring static analysis tools posed environment challenges, combining automated scanning with systematic manual inspection proved to be a practical and effective strategy for security auditing.


### What did you find most useful?

Structuring the review around a scenario based model was especially helpful for focusing on high-value security logic. Pairing line-level manual inspection with a lightweight Semgrep check in VS Code gave a practical baseline without getting bogged down in local PHP/Composer installation, which I tried unsuccessfully, while keeping clear scope notes made the findings easier to follow and verify.

---

## Erik Osmera

### What did you learn?

Erik found that reviewing electronic prescribing clarified the distinction between authentication and authorization. A user may have permission to access prescription functionality without that alone establishing that the user's identity has been verified to the level appropriate for such a sensitive function.

This helped demonstrate where stronger MFA could add value, particularly because compromised prescribing credentials could have patient-safety consequences.

### What did you find most useful?

Erik found the scenario-based approach particularly useful because it allowed the code review to build directly on previously developed security requirements, assurance claims, and threat models instead of starting with the entire OpenEMR codebase.

He also found manual validation of Semgrep results useful because the automated scan demonstrated that a potentially dangerous function or pattern does not automatically establish the existence of an exploitable vulnerability.

Erik also found it useful to see that OpenEMR already has authentication architecture capable of supporting secondary factors, meaning the proposed hardware-backed MFA work could build on existing mechanisms rather than creating an entirely separate authentication process.

---

# Team Reflection

The code review demonstrated how the security-engineering activities completed earlier in the project can guide practical source-code analysis. Misuse cases, assurance cases, threat modeling, security requirements, and CWEs gave the team a starting point for determining which portions of OpenEMR required closer examination.

One of the most important lessons was that security controls rarely operate independently. Authentication, MFA, authorization, session management, input validation, output encoding, database security, secure communications, and audit logging all contribute to the overall security of the system.

The team also learned the importance of combining manual review with automated analysis. Static-analysis tools such as Semgrep and Psalm were useful for identifying potentially dangerous patterns across a large codebase, but the automated findings required human interpretation. Several findings appeared less significant after examining the surrounding source code, while other findings helped identify areas deserving additional investigation.

The scenario-based strategy was particularly useful because OpenEMR is too large for a comprehensive manual review within the scope of this assignment. Connecting each review area to previous project work made the process more manageable and helped maintain consistency across the team's analysis.

The review also reinforced the distinction between identifying that a security control exists and demonstrating that it is consistently enforced. OpenEMR contains significant authentication, authorization, session-management, data-handling, and logging functionality, but individual workflows must still be evaluated to determine whether those controls are applied correctly.

Finally, the team's proposed hardware-backed MFA enhancement illustrates how the results of security engineering and code review can inform an open-source contribution. Stronger MFA could reduce the risk of compromised credentials, particularly for security-sensitive healthcare functions, but it must be integrated with OpenEMR's existing authorization, session, logging, and authentication protections rather than treated as a replacement for them.

---

# References

## CYBR-8420 Team Project Materials

- S3THs00. **OpenEMR Security Enhancement Project Repository.** GitHub.  
  https://github.com/S3THs00/Group-Project-8420

- S3THs00. **OpenEMR Project Proposal.** GitHub.  
  https://github.com/S3THs00/Group-Project-8420/blob/main/proposal.md

- S3THs00. **OpenEMR Security Requirements Analysis.** GitHub.  
  https://github.com/S3THs00/Group-Project-8420/blob/main/openemr-security-requirements-analysis.md

- S3THs00. **Team Assurance Case.** GitHub.  
  https://github.com/S3THs00/Group-Project-8420/blob/main/Team-Assurance-Case.md

- S3THs00. **OpenEMR Threat Modeling Analysis.** GitHub.  
  https://github.com/S3THs00/Group-Project-8420/blob/main/openemr-threat-modeling-analysis.md

- S3THs00. **OpenEMR Code Review Analysis.** GitHub.  
  https://github.com/S3THs00/Group-Project-8420/blob/main/openemr-code-review-analysis.md

## OpenEMR Source Code and Documentation

- OpenEMR. **OpenEMR Source Code Repository.** GitHub.  
  https://github.com/openemr/openemr

- OpenEMR. **Reviewed Commit `8fbfb66f4eb85ba5b5bfffb3538dbe5c43de9f29`.** GitHub.  
  https://github.com/openemr/openemr/commit/8fbfb66f4eb85ba5b5bfffb3538dbe5c43de9f29

- OpenEMR. **AuthUtils.php.** GitHub.  
  https://github.com/openemr/openemr/blob/master/src/Common/Auth/AuthUtils.php

- OpenEMR. **MfaUtils.php.** GitHub.  
  https://github.com/openemr/openemr/blob/master/src/Common/Auth/MfaUtils.php

- OpenEMR. **AclMain.php.** GitHub.  
  https://github.com/openemr/openemr/blob/master/src/Common/Acl/AclMain.php

- OpenEMR. **auth.inc.php.** GitHub.  
  https://github.com/openemr/openemr/blob/master/library/auth.inc.php

- OpenEMR. **Patient Portal Authentication – portal/index.php.** GitHub.  
  https://github.com/openemr/openemr/blob/master/portal/index.php

- OpenEMR. **Patient Portal Home – portal/home.php.** GitHub.  
  https://github.com/openemr/openemr/blob/master/portal/home.php

- OpenEMR. **Patient Portal Session Verification – portal/verify_session.php.** GitHub.  
  https://github.com/openemr/openemr/blob/master/portal/verify_session.php

- OpenEMR. **SessionUtil.php.** GitHub.  
  https://github.com/openemr/openemr/blob/master/src/Common/Session/SessionUtil.php

- OpenEMR. **Electronic Prescribing Interface – eRx.php.** GitHub.  
  https://github.com/openemr/openemr/blob/master/interface/eRx.php

- OpenEMR. **eRx.php Lines 30–63.** GitHub.  
  https://github.com/openemr/openemr/blob/master/interface/eRx.php#L30-L63

- OpenEMR. **eRx.php Lines 44–55.** GitHub.  
  https://github.com/openemr/openemr/blob/master/interface/eRx.php#L44-L55

- OpenEMR. **eRx.php Lines 158–180.** GitHub.  
  https://github.com/openemr/openemr/blob/master/interface/eRx.php#L158-L180

- OpenEMR. **C_Prescription.class.php.** GitHub.  
  https://github.com/openemr/openemr/blob/master/controllers/C_Prescription.class.php

- OpenEMR. **C_Prescription.class.php Lines 187–202.** GitHub.  
  https://github.com/openemr/openemr/blob/master/controllers/C_Prescription.class.php#L187-L202

- OpenEMR. **C_Prescription.class.php Line 1213 at Reviewed Commit.** GitHub.  
  https://github.com/openemr/openemr/blob/8fbfb66f4eb85ba5b5bfffb3538dbe5c43de9f29/controllers/C_Prescription.class.php#L1213

- OpenEMR. **globals.php Line 301 at Reviewed Commit.** GitHub.  
  https://github.com/openemr/openemr/blob/8fbfb66f4eb85ba5b5bfffb3538dbe5c43de9f29/interface/globals.php#L301

- OpenEMR. **OAuth2KeyConfig.php Lines 55–77 at Reviewed Commit.** GitHub.  
  https://github.com/openemr/openemr/blob/8fbfb66f4eb85ba5b5bfffb3538dbe5c43de9f29/src/Common/Auth/OAuth2KeyConfig.php#L55-L77

- OpenEMR. **OAuth2KeyConfig.php Lines 195–205 at Reviewed Commit.** GitHub.  
  https://github.com/openemr/openemr/blob/8fbfb66f4eb85ba5b5bfffb3538dbe5c43de9f29/src/Common/Auth/OAuth2KeyConfig.php#L195-L205

- OpenEMR. **Rx Source Directory.** GitHub.  
  https://github.com/openemr/openemr/tree/master/src/Rx

- OpenEMR. **Multi-factor Authentication.** OpenEMR Wiki.  
  https://www.open-emr.org/wiki/index.php/Multi-factor_Authentication

- OpenEMR. **Auditing in OpenEMR.** OpenEMR Wiki.  
  https://www.open-emr.org/wiki/index.php/3.1_Auditing_in_OpenEMR

- OpenEMR. **Issue #11851.** GitHub.  
  https://github.com/openemr/openemr/issues/11851

- OpenEMR. **Issue #12034.** GitHub.  
  https://github.com/openemr/openemr/issues/12034

## Common Weakness Enumeration References

- MITRE. **Common Weakness Enumeration (CWE).**  
  https://cwe.mitre.org/

- MITRE. **CWE-20: Improper Input Validation.**  
  https://cwe.mitre.org/data/definitions/20.html

- MITRE. **CWE-22: Improper Limitation of a Pathname to a Restricted Directory (Path Traversal).**  
  https://cwe.mitre.org/data/definitions/22.html

- MITRE. **CWE-78: Improper Neutralization of Special Elements Used in an OS Command.**  
  https://cwe.mitre.org/data/definitions/78.html

- MITRE. **CWE-79: Improper Neutralization of Input During Web Page Generation (Cross-Site Scripting).**  
  https://cwe.mitre.org/data/definitions/79.html

- MITRE. **CWE-89: Improper Neutralization of Special Elements Used in an SQL Command (SQL Injection).**  
  https://cwe.mitre.org/data/definitions/89.html

- MITRE. **CWE-94: Improper Control of Generation of Code (Code Injection).**  
  https://cwe.mitre.org/data/definitions/94.html

- MITRE. **CWE-208: Observable Timing Discrepancy.**  
  https://cwe.mitre.org/data/definitions/208.html

- MITRE. **CWE-287: Improper Authentication.**  
  https://cwe.mitre.org/data/definitions/287.html

- MITRE. **CWE-294: Authentication Bypass by Capture-Replay.**  
  https://cwe.mitre.org/data/definitions/294.html

- MITRE. **CWE-295: Improper Certificate Validation.**  
  https://cwe.mitre.org/data/definitions/295.html

- MITRE. **CWE-306: Missing Authentication for Critical Function.**  
  https://cwe.mitre.org/data/definitions/306.html

- MITRE. **CWE-307: Improper Restriction of Excessive Authentication Attempts.**  
  https://cwe.mitre.org/data/definitions/307.html

- MITRE. **CWE-308: Use of Single-Factor Authentication.**  
  https://cwe.mitre.org/data/definitions/308.html

- MITRE. **CWE-352: Cross-Site Request Forgery.**  
  https://cwe.mitre.org/data/definitions/352.html

- MITRE. **CWE-384: Session Fixation.**  
  https://cwe.mitre.org/data/definitions/384.html

- MITRE. **CWE-532: Insertion of Sensitive Information into Log File.**  
  https://cwe.mitre.org/data/definitions/532.html

- MITRE. **CWE-613: Insufficient Session Expiration.**  
  https://cwe.mitre.org/data/definitions/613.html

- MITRE. **CWE-639: Authorization Bypass Through User-Controlled Key.**  
  https://cwe.mitre.org/data/definitions/639.html

- MITRE. **CWE-640: Weak Password Recovery Mechanism for Forgotten Password.**  
  https://cwe.mitre.org/data/definitions/640.html

- MITRE. **CWE-778: Insufficient Logging.**  
  https://cwe.mitre.org/data/definitions/778.html

- MITRE. **CWE-862: Missing Authorization.**  
  https://cwe.mitre.org/data/definitions/862.html

- MITRE. **CWE-863: Incorrect Authorization.**  
  https://cwe.mitre.org/data/definitions/863.html

- MITRE. **CWE-918: Server-Side Request Forgery (SSRF).**  
  https://cwe.mitre.org/data/definitions/918.html

- MITRE. **CWE-1004: Sensitive Cookie Without HttpOnly Flag.**  
  https://cwe.mitre.org/data/definitions/1004.html

- MITRE. **CWE-1275: Sensitive Cookie with Improper SameSite Attribute.**  
  https://cwe.mitre.org/data/definitions/1275.html

## Automated Analysis Tools

- Semgrep. **Semgrep Documentation.**  
  https://semgrep.dev/docs/

- Semgrep. **exec-use Rule Search.**  
  https://semgrep.dev/r?q=php.lang.security.exec-use.exec-use

- Semgrep. **tainted-filename Rule Search.**  
  https://semgrep.dev/r?q=php.lang.security.injection.tainted-filename.tainted-filename

- Semgrep. **unlink-use Rule Search.**  
  https://semgrep.dev/r?q=php.lang.security.unlink-use.unlink-use

- Semgrep. **VSCode Semgrep Extension**
  https://docs.semgrep.dev/extensions/semgrep-vs-code

- Psalm. **Psalm Documentation.**  
  https://psalm.dev/docs/
