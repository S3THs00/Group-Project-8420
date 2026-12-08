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

The review focuses on areas including authentication and multi-factor authentication, authorization and access control, patient-record access, session security, account recovery, input handling, and external pharmacy/ePrescription interactions.

The team also uses relevant Common Weakness Enumerations (CWEs) as a checklist to guide the manual and automated portions of the code review.

---

## Anticipated Challenges

The size and complexity of the OpenEMR codebase were expected to be major challenges during the review. OpenEMR contains numerous interconnected modules, and security controls such as authentication, authorization, session management, and database access may rely on shared functions rather than being implemented entirely within individual modules.

The scenario- and weakness-based strategy addresses these challenges by limiting the review to security-critical functions associated with the team's previously developed misuse cases, assurance claims, and threat models. Relevant CWEs provide an additional checklist for identifying specific weaknesses during the review.

Another anticipated challenge was distinguishing between proposed security requirements and controls that could be verified in the existing OpenEMR implementation. The team therefore documents whether a control was identified, requires additional verification, or represents a potential enhancement rather than assuming that the existence of a security mechanism establishes complete mitigation.

---

## Security Scenarios Included in the Review

- Authentication and unauthorized access
- Multi-factor authentication
- Authorization and access control
- Patient-record access
- Account recovery
- Session management
- Prescription processing
- External pharmacy/ePrescription communication

---

## CWE Checklist

| CWE | Weakness | Relevant Security Area |
|---|---|---|
| CWE-287 | Improper Authentication | Authentication and MFA |
| CWE-307 | Improper Restriction of Excessive Authentication Attempts | Authentication |
| CWE-308 | Use of Single-factor Authentication | MFA |
| CWE-294 | Authentication Bypass by Capture-Replay | MFA |
| CWE-862 | Missing Authorization | Authorization and protected resources |
| CWE-639 | Authorization Bypass Through User-Controlled Key | Patient/resource authorization |
| CWE-613 | Insufficient Session Expiration | Session management |
| CWE-352 | Cross-Site Request Forgery (CSRF) | Authenticated application functions |
| CWE-89 | SQL Injection | Database interactions |
| CWE-79 | Cross-Site Scripting (XSS) | Web application output |

> **TEAM:** Finalize this 5–10 CWE team checklist after Mai/Jacob findings are available. Individual findings may reference additional CWEs when supported by their specific review.

---

# Manual Code Review

## Seth – Authentication and Authorization

### Review Scope

**Security scenario:** Unauthorized access, authentication, MFA, and authorization.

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
- **Potential risk:** High if these authentication controls were bypassed or incorrectly implemented because unauthorized users could potentially gain access to protected OpenEMR resources and sensitive healthcare information.
- **Evidence:** `AuthUtils.php`, particularly the authentication checks in `confirmUserPassword()`.

#### Seth CR-02 – Failed-Login and Brute-Force Protection

- **Relevant CWE:** CWE-307 – Improper Restriction of Excessive Authentication Attempts
- **Related security scenario:** Unauthorized access and credential-guessing attacks
- **Code reviewed:** `src/Common/Auth/AuthUtils.php`
- **Description:** OpenEMR implements failed-login protections at both the user-account and IP-address levels. The authentication process checks failed-login counters before permitting additional authentication attempts, increments the appropriate counters after failed attempts, and can temporarily block further attempts after configured thresholds are reached. Authentication failures are also recorded through the audit logging system.
- **Security significance:** These controls reduce the ability of an attacker to perform unrestricted password guessing or credential-stuffing attacks against OpenEMR accounts. Using both account-based and IP-based counters provides multiple layers of protection against repeated authentication attempts.
- **Status:** Control identified; effectiveness is configuration dependent
- **Potential risk:** High if failed-login protections are disabled or configured with ineffective thresholds. The relevant maximum-failed-login settings can disable these checks when configured as zero, so deployment configuration affects the strength of the protection.
- **Evidence:** `AuthUtils.php`, including the user failed-login counter, IP failed-login counter, blocking logic, counter increments, and audit logging associated with unsuccessful authentication attempts.

#### Seth CR-03 – Centralized Authorization and Default-Deny Access Control

- **Relevant CWE:** CWE-862 – Missing Authorization
- **Related security scenario:** Unauthorized access and authorization
- **Code reviewed:** `src/Common/Acl/AclMain.php`
- **Description:** OpenEMR implements centralized authorization checks through the `AclMain` class. The `aclCheckCore()` function determines whether a user has permission to access a specified protected resource. If no applicable ACL entries are found, the function denies access. The authorization logic also tracks explicit allow and deny results, with a denial taking precedence when determining the final access decision.
- **Security significance:** Centralized authorization and default-deny behavior reduce the risk that authenticated users can access functions or information outside their assigned permissions. This is especially important for protecting sensitive patient records and administrative functions after a user has successfully authenticated.
- **Status:** Control identified
- **Potential risk:** High if application components fail to invoke the centralized ACL checks before providing access to protected resources. The reviewed ACL implementation provides authorization controls, but consistent use of those controls throughout OpenEMR remains important.
- **Evidence:** `AclMain.php`, particularly the `aclCheckCore()` function, its default-deny behavior when no applicable ACL is found, and its handling of explicit allow and deny results.

#### Seth CR-04 – Authenticated Session Validation and Expiration

- **Relevant CWE:** CWE-613 – Insufficient Session Expiration
- **Related security scenario:** Unauthorized access and session management
- **Code reviewed:** `library/auth.inc.php`
- **Description:** OpenEMR validates existing authenticated sessions before allowing continued access. The authentication logic calls `AuthUtils::authCheckSession()` for an already logged-in user. If the session fails validation, OpenEMR records the event, closes the session, and redirects the user to the login screen. The code also checks session expiration through `SessionTracker::isSessionExpired()` and forces logout when the configured timeout has been reached.
- **Security significance:** Revalidating authenticated sessions and enforcing expiration reduce the risk that an invalid, stale, or expired session can continue to access protected OpenEMR resources. Destroying the session when validation fails also limits continued access after authentication state changes.
- **Status:** Control identified
- **Potential risk:** High if session validation or expiration controls were bypassed or improperly configured because an attacker with access to an authenticated session could potentially retain unauthorized access to sensitive OpenEMR resources.
- **Evidence:** `auth.inc.php`, particularly the existing-session validation using `AuthUtils::authCheckSession()`, forced session closure after failed validation, and session-expiration enforcement using `SessionTracker::isSessionExpired()`.

#### Seth CR-05 – MFA Verification and TOTP Replay Protection

- **Relevant CWE:** CWE-294 – Authentication Bypass by Capture-Replay
- **Related security scenario:** Unauthorized access and multi-factor authentication
- **Code reviewed:** `src/Common/Auth/MfaUtils.php`
- **Description:** OpenEMR supports multiple MFA methods, including TOTP and U2F. For TOTP authentication, the implementation validates the submitted code against the user's registered MFA secret and uses the TOTP time-step to prevent reuse of previously accepted codes. The database update records the last successfully used time-step and only accepts a new authentication attempt when its time-step is newer. The update is performed atomically so concurrent requests cannot successfully reuse the same valid TOTP code. Failed MFA challenges are also recorded and subject to MFA attempt blocking.
- **Security significance:** MFA provides an additional authentication barrier if a user's password is compromised. Preventing reuse of previously accepted TOTP codes further reduces the risk that an attacker could capture a valid second-factor code and replay it to authenticate.
- **Status:** Control identified
- **Potential risk:** High if MFA verification or replay protection were bypassed because an attacker possessing compromised credentials and a captured second-factor token could potentially gain unauthorized access to protected OpenEMR resources.
- **Evidence:** `MfaUtils.php`, particularly the TOTP verification logic, MFA challenge blocking, failed-challenge recording, and atomic `last_used_step` update used to prevent replay of previously accepted TOTP codes.

### Summary of Key Findings

| Finding | CWE | Potential Risk | Status |
|---|---|---|---|
| User Authentication and Credential Validation | CWE-287 | High | Control Identified |
| Failed-Login and Brute-Force Protection | CWE-307 | High | Control Identified; Configuration Dependent |
| Centralized Authorization and Default-Deny Access Control | CWE-862 | High | Control Identified |
| Authenticated Session Validation and Expiration | CWE-613 | High | Control Identified |
| MFA Verification and TOTP Replay Protection | CWE-294 | High | Control Identified |

The manual review identified controls for credential validation, failed-login and brute-force protection, centralized authorization, authenticated session validation and expiration, and MFA replay protection. These controls work together to reduce the risk of unauthorized access rather than relying on a single authentication mechanism.

Within the hypothetical healthcare environment, failures in these controls could expose sensitive patient information or allow unauthorized access to protected OpenEMR functionality. Some protections, particularly failed-login restrictions, are configuration dependent, and the presence of centralized security controls does not independently establish that every OpenEMR component invokes them consistently.

### Automated Code Scanning

**Selected tools:** Semgrep and Psalm

Semgrep was successfully executed against the OpenEMR repository using the `security-audit` ruleset. The scan evaluated 7,944 Git-tracked files using 117 applicable rules and produced 212 findings requiring further review.

The findings were grouped into four rule categories:

| Findings | Semgrep Rule | Security Concern |
|---:|---|---|
| 94 | `unquoted-attribute-var` | Potential unsafe use of template variables in HTML attributes |
| 72 | `var-in-href` | Potential unsafe use of template variables in hyperlinks |
| 45 | `var-in-script-tag` | Potential cross-site scripting risk from template variables used in JavaScript contexts |
| 1 | `missing-ssl-version` | Potentially insecure TLS protocol configuration |

The Semgrep results were treated as potential security findings rather than confirmed vulnerabilities. A representative review was performed on `templates/portal/patient/onsite_document_list_view.html.twig`, which contained the largest concentration of findings at 22. The flagged JavaScript-context variables predominantly used OpenEMR's `js_escape` filter. This indicates that many of these alerts may represent false positives or risks already mitigated by application-specific escaping rather than confirmed instances of CWE-79 (Cross-Site Scripting).

The remaining Semgrep finding identified a missing explicit `ssl_protocols` directive in `ci/nginx/nginx.conf`. Because this file is associated with the project's continuous-integration environment, the finding was not treated as evidence that a production OpenEMR deployment permits obsolete TLS protocols.

Psalm was also selected because OpenEMR is primarily a PHP application. An attempt was made to configure Psalm in a separate analysis environment so that OpenEMR's project dependencies would not be modified. The scan could not be completed because the local PHP environment lacked required extensions and supporting dependencies, including `mbstring` and ZIP/unzip support. Rather than bypassing these requirements, the limitation was documented and Semgrep was retained as the successfully completed automated static-analysis scan.

**Automated scan outputs:**

- [Semgrep Full JSON Results](semgrep-results.json)
- [Semgrep Findings Summary](semgrep-summary.txt)

---

## Mai – Nurse Authorization / Patient Record Access

### Review Scope

[MAI – ADD REVIEW SCOPE AND OPENEMR FILES/MODULES REVIEWED]

### Manual Code Review Findings

[MAI – ADD MANUAL CODE REVIEW FINDINGS AND CWE MAPPINGS]

---

## Trey – Patient Authentication, MFA, Authorization, and Session Security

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
- `AuthUtils.php` – Password verification and authentication logic
- `MfaUtils.php` – MFA implementation and verification
- `portal/home.php` – Authenticated patient access
- `portal/account/` – Originally selected for patient account management and recovery; scope adjusted during review
- `SessionUtil.php` – Session and cookie security
- `C_Prescription.class.php` – Prescription access and processing
- `AclMain.php` – Access control and authorization

### Anticipated Challenges

The size and complexity of OpenEMR presented the biggest challenge because the application contains numerous interconnected modules. Another challenge was determining how security controls were implemented across different application components. Authentication, authorization, session management, and database interactions may rely on shared utility functions rather than being implemented directly within individual modules.

Some assurance claims and threats identified during earlier phases of the project may also represent proposed security requirements rather than verified implementations.

### Relevant CWEs

- CWE-287 – Improper Authentication
- CWE-307 – Improper Restriction of Excessive Authentication Attempts
- CWE-208 – Observable Timing Discrepancy
- CWE-308 – Use of Single-factor Authentication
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
- **Description:** The patient portal authentication interface contains server-side authentication functionality responsible for processing patient login requests. The interface also includes a separate one-time authentication workflow that verifies CSRF tokens before processing authentication requests and records authentication events. These controls address misuse cases involving unauthorized patient account access and patient impersonation. However, the existence of primary authentication controls does not independently establish that a second authentication factor is required before access is granted.
- **Status:** Authentication controls identified; consistent MFA enforcement requires additional verification.
- **Potential Risk:** High
- **Evidence:** `portal/index.php` – Patient Portal Authentication; `AuthUtils.php` – Authentication Utilities

#### Trey CR-02 – Credential Verification and Brute-Force Protection

- **CWE:** CWE-287, CWE-307, CWE-208
- **Security Requirement:** SR-01, SR-05; restriction of excessive authentication attempts
- **Assurance Claim:** C1.1.1, C1.1.4, C1.1.5
- **Description:** The OpenEMR authentication utility contains server-side controls for validating credentials, restricting excessive authentication attempts, and recording unsuccessful authentication events. The reviewed source code includes failed-login counters associated with IP addresses and individual accounts, including patient portal accounts. The authentication utility also implements timing-attack mitigation through `preventTimingAttack()`, which is invoked during several authentication failure conditions to reduce observable differences in response times.
- **Status:** Credential verification, failed-login restrictions, and timing-attack mitigation controls identified; configuration and runtime effectiveness require additional verification.
- **Potential Risk:** High
- **Evidence:** `AuthUtils.php` – Authentication and Failed-Login Controls

#### Trey CR-03 – Multifactor Authentication and Replay Protection

- **CWE:** CWE-308, CWE-294
- **Security Requirement:** Mandatory MFA enforcement; prevention of authentication token reuse
- **Assurance Claim:** C1.1, C1.1.2, C1.1.3
- **Description:** The OpenEMR multifactor authentication utility contains functionality for validating time-based one-time passwords. The reviewed implementation maintains information about previously accepted authentication time intervals to prevent reuse of authentication codes. Invalid authentication attempts are rejected and recorded. OpenEMR Issue #12034 indicates that practitioner-facing MFA is not integrated into the patient portal authentication workflow and proposes native patient MFA.
- **Status:** Existing practitioner MFA and replay-prevention controls identified; patient MFA enforcement remains an assurance gap based on available evidence.
- **Potential Risk:** High
- **Evidence:** `MfaUtils.php`; OpenEMR Issue #12034 – Add Multifactor Authentication to Patient Portal

#### Trey CR-04 – Authenticated Patient Portal Access

- **CWE:** CWE-287, CWE-862, CWE-639
- **Security Requirement:** SR-01, SR-02
- **Assurance Claim:** C1, C1.1
- **Description:** The patient portal home module includes server-side session verification before providing access to patient portal functionality. The reviewed source code also generates CSRF tokens for use within the patient portal. These controls address unauthorized access, patient impersonation, and unauthorized actions through authenticated sessions. Patient-specific authorization must remain independently enforced to ensure authenticated patients cannot access records belonging to other patients.
- **Status:** Session verification and CSRF controls identified; patient-specific authorization across all portal endpoints requires additional verification.
- **Potential Risk:** High
- **Evidence:** `portal/home.php`; `portal/verify_session.php`

#### Trey CR-05 – Patient Account Recovery and One-Time Authentication

- **CWE:** CWE-640, CWE-294, CWE-352
- **Security Requirement:** Identity verification during account recovery; prevention of authentication bypass through recovery mechanisms
- **Assurance Claim:** C1.1.2, C1.1.3, C1.1.5
- **Description:** The patient portal login interface contains security controls associated with one-time authentication and account-related authentication workflows. The reviewed source code includes CSRF-token verification before processing one-time authentication requests and exception handling for invalid or expired authentication tokens. Authentication errors result in an unsuccessful attempt being recorded, destruction of the associated portal session, and redirection rather than authenticated access.
- **Status:** One-time authentication security controls identified; complete password-recovery and hardware-backed MFA recovery workflows require additional verification.
- **Potential Risk:** High
- **Evidence:** `portal/index.php`; OpenEMR Issue #12034
- **Scope adjustment:** The originally selected `portal/account/` directory could not be retrieved during the review. Existing one-time authentication functionality within `portal/index.php` was reviewed instead. This finding should not be treated as verification of the entire password-recovery implementation.

#### Trey CR-06 – Session Management and Session Termination

- **CWE:** CWE-613, CWE-384, CWE-1004, CWE-1275
- **Security Requirement:** SR-04; protection of authenticated session identifiers
- **Assurance Claim:** C1
- **Description:** The OpenEMR session-management utility contains functionality responsible for managing and terminating application sessions. The reviewed source includes `portalSessionCookieDestroy()` for initiating destruction of patient portal sessions. Session cleanup also includes functionality for expiring session cookies and destroying active server-side sessions, while the patient portal home module retrieves a configurable session-timeout value.
- **Status:** Session-termination controls and timeout configuration identified; server-side inactivity enforcement, session-identifier regeneration, and authentication-cookie attributes require additional verification.
- **Potential Risk:** High
- **Evidence:** `SessionUtil.php`; `portal/home.php`

#### Trey CR-07 – Prescription Data Protection and Secure Processing

- **CWE:** CWE-89, CWE-79, CWE-862
- **Security Requirement:** SR-26; secure processing of prescription data
- **Assurance Claim:** C1.1
- **Description:** The OpenEMR prescription controller contains functionality for retrieving, processing, modifying, and displaying patient prescription information. Reviewed operations use parameterized SQL queries when retrieving medication information and output-encoding functions when constructing prescription content. These controls reduce SQL-injection and cross-site-scripting risks within the reviewed operations. Previous project work also referenced OpenEMR Issue #11851 concerning a missing authorization check within the electronic prescribing interface.
- **Status:** Parameterized database queries and output-encoding controls identified; prescription-specific authorization and external pharmacy transaction authenticity require additional verification.
- **Potential Risk:** High
- **Evidence:** `C_Prescription.class.php`; `eRx.php` lines 30–63; OpenEMR Issue #11851

#### Trey CR-08 – Centralized Access Control and Authorization Enforcement

- **CWE:** CWE-862, CWE-639
- **Security Requirement:** SR-02, SR-26
- **Assurance Claim:** C1, C1.1
- **Description:** The OpenEMR access-control utility contains centralized functionality for determining whether authenticated users possess the permissions required to access resources and perform restricted actions. `aclCheckCore()` retrieves the authenticated user's identity from the active session when a user is not explicitly supplied, evaluates applicable permissions, and denies access when the relevant permissions cannot be established. The code also evaluates individual and group-based permissions according to defined precedence rules.
- **Status:** Centralized authorization and default-denial behavior identified; consistent enforcement across application modules and patient-specific record ownership require additional verification.
- **Potential Risk:** High
- **Evidence:** `AclMain.php`; OpenEMR Issue #11851

### Summary of Key Findings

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

Within the hypothetical healthcare environment, unauthorized access to patient records and prescription functionality could compromise patient confidentiality, data integrity, and patient safety. Hardware-backed MFA could reduce risks associated with compromised credentials, but it does not independently address authorization, session hijacking, account recovery, or insecure data processing.

### Automated Code Scanning

**Selected tools:** Semgrep and Psalm

The team-level Semgrep scan and results are documented in the Automated Code Scanning section below.

---

## Jacob – Physician MFA

### Review Scope

[JACOB – ADD REVIEW SCOPE AND OPENEMR FILES/MODULES REVIEWED]

### Manual Code Review Findings

[JACOB – ADD MANUAL CODE REVIEW FINDINGS AND CWE MAPPINGS]

---

## Erik – External Pharmacy Prescription Exchange

### Review Scope

Following the team's scenario-based code review strategy, Erik's review focused on the external pharmacy prescription exchange. The scope was derived from previous misuse cases, security requirements SR-25 through SR-30, assurance claims C1.1 through C1.4, and the threat model.

In addition to reviewing security controls associated with electronic prescribing, the review evaluated how OpenEMR's existing authentication architecture protects sensitive prescription functions and identified areas where expanding MFA functionality could provide additional protection.

### Source Code Reviewed

- `interface/eRx.php` – Electronic prescribing interface
- `controllers/C_Prescription.class.php` – Prescription processing
- `interface/globals.php` – Application initialization and session handling
- `library/auth.inc.php` – Authentication and session validation
- `src/Common/Auth/AuthUtils.php` – Authentication utilities and MFA-related controls

### Anticipated Challenges

The biggest anticipated challenge was determining which portions of the OpenEMR codebase were responsible for the electronic prescribing workflow. OpenEMR relies on shared authentication and authorization functions as well as third-party electronic prescribing integrations, meaning that not all security controls associated with this scenario exist within a single module.

The scenario-based approach narrowed the review to files and functions associated with the existing security requirements and assurance claims.

### Manual Code Review Findings

#### Erik MR-01 – Prescription Authorization Enforcement

- **CWE:** CWE-862 – Missing Authorization
- **Security Requirement:** SR-26
- **Assurance Claim:** C1.1
- **Description:** The electronic prescribing interface performs a server-side access-control check requiring users to have the appropriate prescription permissions. It also verifies that an authenticated user is associated with the active session.
- **Status:** Control identified; pharmacy-specific authorization requires additional verification.
- **Potential Risk:** High
- **Evidence:** `eRx.php` lines 30–63; OpenEMR Issue #11851

#### Erik MR-02 – TLS Certificate Validation

- **CWE:** CWE-295 – Improper Certificate Validation
- **Security Requirement:** SR-27
- **Assurance Claim:** C1.2
- **Description:** The electronic prescribing interface passes a configurable certificate-verification setting to its integration component. Certificate verification defaults to enabled, but its effectiveness depends on the integration and deployment configuration.
- **Status:** Configuration-dependent control
- **Potential Risk:** High
- **Evidence:** `eRx.php` lines 44–55

#### Erik MR-03 – SQL Injection Protection

- **CWE:** CWE-89 – SQL Injection
- **Security Requirement:** SR-29
- **Assurance Claim:** C1.3
- **Description:** The prescription controller contains database operations that utilize parameterized queries and bound values.
- **Status:** Control identified within reviewed operations
- **Potential Risk:** High
- **Evidence:** `C_Prescription.class.php` lines 187–202

#### Erik MR-04 – Cross-Site Scripting Protection

- **CWE:** CWE-79 – Cross-Site Scripting
- **Security Requirement:** SR-30
- **Assurance Claim:** C1.3
- **Description:** The electronic prescribing interface utilizes contextual output-encoding functions, including `text()` and `attr()`, when presenting information.
- **Status:** Control identified within reviewed operations
- **Potential Risk:** High
- **Evidence:** `eRx.php` lines 158–180

#### Erik MR-05 – Prescription and Authentication Audit Logging

- **CWE:** CWE-778 – Insufficient Logging
- **Security Requirement:** SR-28
- **Assurance Claim:** C1.4
- **Description:** The electronic prescribing interface incorporates OpenEMR's logging infrastructure. Shared authentication code also contains audit logging for certain authentication and session-related events. The initial review did not establish whether all prescription creation, modification, transmission, and refill activities generate sufficiently detailed audit records.
- **Status:** Logging controls identified; completeness requires additional verification.
- **Potential Risk:** Medium–High
- **Evidence:** `eRx.php`; `auth.inc.php`; OpenEMR auditing documentation

#### Erik MR-06 – External Pharmacy Authentication and Authorization

- **CWE:** CWE-306, CWE-863
- **Security Requirements:** SR-25, SR-26
- **Assurance Claim:** C1.1
- **Description:** OpenEMR provides authentication and authorization controls for users initiating electronic prescribing activities. However, authentication and authorization of external pharmacy systems also depend on the configured electronic prescribing integration.
- **Status:** Needs investigation; assurance evidence gap rather than a confirmed vulnerability.
- **Potential Risk:** High
- **Evidence:** OpenEMR prescription integration components

#### Erik MR-07 – MFA Enforcement for Electronic Prescribing

- **CWE:** CWE-308 – Use of Single-factor Authentication
- **Assurance Claim:** C1.1
- **Description:** The electronic prescribing interface verifies that a user has an authenticated session and appropriate prescription permissions. However, the reviewed interface did not reveal a separate requirement that the user must have completed MFA before accessing electronic prescribing functionality.
- **Status:** Potential security enhancement; application-wide MFA enforcement requires further verification.
- **Potential Risk:** High if password-only authentication is permitted for sensitive practitioner accounts.
- **Evidence:** `eRx.php` lines 30–63; OpenEMR MFA documentation

#### Erik MR-08 – Existing MFA Authentication Architecture

- **CWE:** CWE-287 – Improper Authentication
- **Assurance Claim:** C1.1
- **Description:** OpenEMR's shared authentication code contains mechanisms for managing authentication attempts awaiting second-factor verification. The code distinguishes between a completed authenticated session and a login still awaiting MFA verification.
- **Status:** Existing MFA architecture identified; Nitrokey compatibility and integration require further evaluation.
- **Potential Risk:** High if an additional authentication factor is incorrectly integrated.
- **Evidence:** `auth.inc.php` lines 30–133; `AuthUtils.php` lines 1616–1659; Team Project Proposal

### Erik Summary

The manual code review identified several security controls supporting Erik's previous assurance claims and demonstrated the relationship between OpenEMR's shared authentication architecture and the authorization controls protecting electronic prescribing functionality.

Within the hypothetical healthcare operational environment, unauthorized access to prescription functionality is particularly concerning because it could directly affect patient safety.

---

# Automated Code Scanning

## Scanning Strategy

The team selected Semgrep and Psalm for automated code scanning of the OpenEMR codebase. These tools were selected to supplement the team's scenario- and weakness-based manual code review by identifying potential security and code-quality issues within the OpenEMR source code.

## Selected Automated Scanning Tools

- **Semgrep**
- **Psalm**

## Automated Scanning Results

Semgrep was successfully executed against the OpenEMR repository using the `security-audit` ruleset. The scan evaluated 7,944 Git-tracked files using 117 applicable rules and produced 212 findings requiring further review.

The 212 findings consisted of:

- 94 `unquoted-attribute-var` findings
- 72 `var-in-href` findings
- 45 `var-in-script-tag` findings
- 1 `missing-ssl-version` finding

The first three categories represent potentially unsafe uses of template variables and are particularly relevant to CWE-79 (Cross-Site Scripting). These results were treated as potential findings rather than confirmed vulnerabilities.

A representative review was performed on `templates/portal/patient/onsite_document_list_view.html.twig`, which contained 22 Semgrep findings. The reviewed JavaScript-context template variables predominantly used OpenEMR's `js_escape` filter. This suggests that many of these alerts may represent false positives or patterns mitigated by application-specific escaping.

The remaining Semgrep finding identified a missing explicit `ssl_protocols` directive in `ci/nginx/nginx.conf`. Because the configuration is associated with the project's continuous-integration environment, the finding was not treated as evidence that production OpenEMR deployments necessarily permit obsolete TLS protocols.

Psalm was selected as a second tool because OpenEMR is primarily a PHP application. An attempt was made to configure Psalm in an isolated analysis environment so the OpenEMR project dependencies would not be modified. The Psalm scan could not be completed because the local PHP environment lacked required extensions and supporting dependencies, including `mbstring` and ZIP/unzip support. The team documented this limitation rather than bypassing the dependency requirements.

The automated review therefore demonstrates both the usefulness and limitations of static-analysis tools. Semgrep efficiently identified potentially risky code patterns across a large codebase, but manual review was necessary to determine whether individual alerts represented credible weaknesses or patterns already protected by application-specific security controls.

## Tool Outputs

- **Semgrep Full Results:** [semgrep-results.json](semgrep-results.json)
- **Semgrep Summary:** [semgrep-summary.txt](semgrep-summary.txt)
- **Psalm:** Scan not completed because of local PHP dependency and extension requirements.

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
| [MAI – ADD KEY FINDING(S)] | [CWE] | [RISK] | [STATUS] | Mai |
| Patient Portal Authentication Enforcement | CWE-287 | High | Control Identified | Trey |
| Credential Verification and Brute-Force Protection | CWE-287, CWE-307, CWE-208 | High | Control Identified | Trey |
| Multifactor Authentication and Replay Protection | CWE-308, CWE-294 | High | Enhancement Opportunity | Trey |
| Authenticated Patient Portal Access | CWE-287, CWE-862, CWE-639 | High | Requires Additional Verification | Trey |
| Patient Account Recovery and One-Time Authentication | CWE-640, CWE-294, CWE-352 | High | Partially Verified | Trey |
| Session Management and Session Termination | CWE-613, CWE-384, CWE-1004, CWE-1275 | High | Control Identified | Trey |
| Prescription Data Protection and Secure Processing | CWE-89, CWE-79, CWE-862 | High | Control Identified | Trey |
| Centralized Access Control and Authorization Enforcement | CWE-862, CWE-639 | High | Control Identified | Trey |
| [JACOB – ADD KEY FINDING(S)] | [CWE] | [RISK] | [STATUS] | Jacob |
| Prescription Authorization Enforcement | CWE-862 | High | Control Identified | Erik |
| TLS Certificate Validation | CWE-295 | High | Configuration Dependent | Erik |
| SQL Injection Protection | CWE-89 | High | Control Identified | Erik |
| Cross-Site Scripting Protection | CWE-79 | High | Control Identified | Erik |
| Prescription and Authentication Audit Logging | CWE-778 | Medium–High | Requires Verification | Erik |
| External Pharmacy Authentication and Authorization | CWE-306, CWE-863 | High | Requires Verification | Erik |
| MFA Enforcement for Electronic Prescribing | CWE-308 | High | Enhancement Opportunity | Erik |
| Existing MFA Authentication Architecture | CWE-287 | High | Control Identified | Erik |

### Operational Risk

The completed manual reviews show that OpenEMR contains important controls for authentication, failed-login protection, session validation, MFA, centralized authorization, SQL-injection protection, output encoding, and electronic-prescribing authorization. Several controls are configuration dependent or require additional verification to establish consistent enforcement across the application.

The automated Semgrep scan additionally identified potentially unsafe template-variable usage and one TLS configuration concern. Manual review of representative template findings showed that application-specific escaping was present in the reviewed code, reinforcing that automated scanner findings should not automatically be classified as confirmed vulnerabilities.

Within the hypothetical healthcare environment, failures in these controls could have significant consequences. Unauthorized access could expose sensitive patient information, compromise account security, or allow users to access functions outside their assigned permissions. Weaknesses affecting prescription functionality could also affect the integrity of clinical information and, in some circumstances, patient safety.

The team's proposed hardware-backed MFA enhancement could reduce risks associated with compromised credentials, but it would not independently replace authorization, session security, recovery controls, secure data handling, or system-to-system authentication.

[TEAM – UPDATE THIS SUMMARY AFTER MAI/JACOB FINDINGS ARE ADDED]

---

# Planned or Ongoing Upstream Contributions

## Seth

My planned contribution to OpenEMR is to support the team's proposed expansion of multi-factor authentication through hardware-backed authentication. My code review focused on OpenEMR's existing authentication, authorization, session-validation, and MFA functionality, which provides a foundation for evaluating how a hardware-backed authentication factor could be integrated securely.

My contribution will focus on helping ensure that any proposed MFA enhancement works with OpenEMR's existing security controls rather than bypassing or duplicating them. This includes maintaining failed-login protections, session validation and expiration, centralized authorization checks, MFA challenge protections, and safeguards against replay of previously accepted authentication credentials.

I also plan to contribute to the documentation and security validation of the proposed enhancement by using the findings from the manual code review to identify security requirements and test cases that should be considered before an upstream contribution is submitted to OpenEMR.

## Mai

[MAI – DESCRIBE PLANNED OR ONGOING OPENEMR CONTRIBUTION]

## Trey

Trey plans to investigate extending OpenEMR's existing MFA capabilities to the patient portal through hardware-backed authentication and to evaluate how the enhancement could integrate with existing authentication, authorization, and session-management controls.

The intended contribution will consist of proposed source-code modifications, supporting security tests, and documentation submitted through the OpenEMR GitHub repository.

## Jacob

[JACOB – DESCRIBE PLANNED OR ONGOING OPENEMR CONTRIBUTION]

## Erik

Erik plans to support the team's investigation into expanding OpenEMR's existing MFA capabilities through hardware-backed authentication using Nitrokey.

His individual analysis uses electronic prescribing as a security-sensitive use case where stronger authentication could provide additional protection. The planned contribution also includes supporting documentation and proposed validation criteria demonstrating how hardware-backed MFA could protect practitioner accounts with access to sensitive clinical functionality.

---

# Team Collaboration

The team used the CYBR-8420 GitHub repository to assign responsibilities, document individual work, share findings, and collaborate on the final code review.

**Team GitHub Repository:**

https://github.com/S3THs00/Group-Project-8420

---

# Learning Reflection

## Seth

### What did you learn?

I learned how much more manageable a security code review becomes when it is based on previously identified security scenarios and weaknesses. Instead of attempting to review the entire OpenEMR codebase, I was able to use our previous work involving authentication, MFA, authorization, and unauthorized access to identify the specific security-critical files and functions that needed to be examined.

The review also helped me better understand how multiple security controls work together. Authentication alone does not protect the application. Failed-login protections, MFA, session validation, replay protection, and authorization checks all contribute to preventing unauthorized access. I also learned that automated scanning results need to be manually reviewed rather than automatically treated as confirmed vulnerabilities.

### What did you find most useful?

I found reviewing the actual OpenEMR source code and connecting it to the CWEs from our previous work most useful. It was helpful to see how concepts we discussed throughout the semester, such as default-deny authorization, brute-force protection, session expiration, and MFA replay protection, are implemented in a real-world application.

I also found the scenario-based approach useful because OpenEMR is a large project. Using our previous security analysis to narrow the scope made it much easier to identify the portions of the codebase that were relevant to our project. Reviewing the Semgrep results was also useful because it demonstrated the importance of validating automated findings against the actual source code before classifying them as vulnerabilities.

---

## Mai

### What did you learn?

[MAI – ADD RESPONSE]

### What did you find most useful?

[MAI – ADD RESPONSE]

---

## Trey

### What did you learn?

Trey enjoyed moving from the project's higher-level OpenEMR analysis into the source-code portion of the project. Reviewing the code helped connect the team's earlier work on MFA, misuse cases, and security issues to the actual implementation.

### What did you find most useful?

OpenEMR is well documented but very large, which made identifying the most relevant code challenging. Trey found generative AI useful for narrowing the review to files associated with his misuse cases and for organizing his analysis into a more professional form.

---

## Jacob

### What did you learn?

[JACOB – ADD RESPONSE]

### What did you find most useful?

[JACOB – ADD RESPONSE]

---

## Erik

### What did you learn?

Erik found that reviewing electronic prescribing clarified the distinction between authentication and authorization. A user may have permission to access prescription functionality without that alone establishing that the user's identity has been verified to the level appropriate for such a sensitive function. This helped demonstrate where stronger MFA could add value, particularly because compromised prescribing credentials could have patient-safety consequences.

### What did you find most useful?

Erik found the scenario-based approach particularly useful because it allowed the code review to build directly on previously developed security requirements, assurance claims, and threat models instead of starting with the entire OpenEMR codebase. He also found it useful to see that OpenEMR already has authentication architecture that can support secondary factors, meaning the proposed hardware-backed MFA work could build on existing mechanisms rather than creating an entirely separate authentication process.

---

# Team Reflection

[TEAM LEAD – COMPILE THE INDIVIDUAL REFLECTIONS INTO A SHORT TEAM REFLECTION AFTER ALL TEAM MEMBERS HAVE ADDED THEIR RESPONSES]

---

# References

[TEAM – ADD FINAL REFERENCES USED DURING THE CODE REVIEW]
