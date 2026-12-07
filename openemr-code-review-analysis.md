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

The team's code review builds on security scenarios examined during previous OpenEMR assignments.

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

The team identified CWEs relevant to the security scenarios and OpenEMR components included within the review.

| CWE | Weakness | Relevant Security Area |
|---|---|---|
| CWE-287 | Improper Authentication | Authentication and MFA |
| CWE-307 | Improper Restriction of Excessive Authentication Attempts | Authentication |
| CWE-308 | Use of Single-factor Authentication | MFA |
| CWE-294 | Authentication Bypass by Capture-replay | MFA |
| CWE-862 | Missing Authorization | Authorization and protected resources |
| CWE-639 | Authorization Bypass Through User-Controlled Key | Patient/resource authorization |
| CWE-613 | Insufficient Session Expiration | Session management |
| CWE-352 | Cross-Site Request Forgery (CSRF) | Authenticated application functions |
| CWE-89 | SQL Injection | Database interactions |
| CWE-79 | Cross-Site Scripting (XSS) | Web application output |

> **TEAM:** Review the final CWE list before submission and make sure it reflects the weaknesses actually examined during the team's manual and automated code review.

---

# Manual Code Review

## Seth – Authentication and Authorization

### Review Scope

**Primary contributor:** Seth Stutzman

**Security scenario:** Unauthorized access, authentication, MFA, and authorization.

**Source Code Reviewed:**

- `src/Common/Auth/AuthUtils.php` – Authentication, credential validation, and failed-login protections
- `src/Common/Acl/AclMain.php` – Centralized authorization and access-control checks
- `library/auth.inc.php` – Authentication and session validation
- `src/Common/Auth/MfaUtils.php` – Multi-factor authentication functionality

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

---

## Mai – Nurse Authorization / Patient Record Access

### Review Scope

**Primary contributor:** Mai Abdalla

[MAI – ADD REVIEW SCOPE AND OPENEMR FILES/MODULES REVIEWED]

### Manual Code Review Findings

[MAI – ADD MANUAL CODE REVIEW FINDINGS AND CWE MAPPINGS]

---

## Trey – Patient Authentication and MFA

### Review Scope

**Primary contributor:** Trey Moore

Trey reviewed OpenEMR functionality associated with patient authentication, MFA, patient authorization, password/account recovery, session management, prescription processing, and centralized access control.

### Source Code Reviewed

- `portal/index.php`
- `AuthUtils.php`
- `MfaUtils.php`
- `portal/home.php`
- Patient account/recovery functionality
- `SessionUtil.php`
- `C_Prescription.class.php`
- `AclMain.php`

### Manual Code Review Findings

[TREY – ADD/REVIEW FINAL MANUAL CODE REVIEW FINDINGS]

Areas examined include:

- Patient portal authentication enforcement
- Credential verification and brute-force protection
- MFA and replay protection
- Authenticated patient portal access
- Patient account recovery and one-time authentication
- Session management and termination
- Prescription data protection
- Centralized access control and authorization

---

## Jacob – Physician MFA

### Review Scope

**Primary contributor:** Jacob Linke

[JACOB – ADD REVIEW SCOPE AND OPENEMR FILES/MODULES REVIEWED]

### Manual Code Review Findings

[JACOB – ADD MANUAL CODE REVIEW FINDINGS AND CWE MAPPINGS]

---

## Erik – External Pharmacy Prescription Exchange

### Review Scope

**Primary contributor:** Erik Osmera

Erik's review focuses on the external pharmacy prescription exchange and builds on the security requirements, assurance claims, and threat model developed for that scenario.

### Source Code Reviewed

- `interface/eRx.php`
- `controllers/C_Prescription.class.php`
- `interface/globals.php`
- `library/auth.inc.php`
- `src/Common/Auth/AuthUtils.php`

### Manual Code Review Findings

[ERIK – ADD/REVIEW FINAL MANUAL CODE REVIEW FINDINGS]

Areas examined include:

- Prescription authorization enforcement
- TLS certificate validation
- SQL injection protection
- Cross-site scripting protection
- Prescription and authentication audit logging
- External pharmacy authentication and authorization
- MFA enforcement for electronic prescribing
- Existing MFA authentication architecture

---

# Automated Code Scanning

## Scanning Strategy

The team selected Semgrep and Psalm for automated code scanning of the OpenEMR codebase. These tools will supplement the team's scenario- and weakness-based manual code review by identifying potential security and code-quality issues within the selected OpenEMR source code.

### Selected Automated Scanning Tools

- **Semgrep**
- **Psalm**

## Automated Scanning Results

[TEAM – ADD SEMGREP RESULTS]

[TEAM – ADD PSALM RESULTS]

## Tool Outputs

- **Semgrep:** [ADD LINK TO OUTPUT]
- **Psalm:** [ADD LINK TO OUTPUT]

---

# Part 2 – Key Findings and Contributions

## Summary of Key Findings

The team's manual and automated review findings should be summarized here and mapped to the applicable CWEs.

| Finding | CWE | Potential Risk | Status | Contributor |
|---|---|---|---|---|
| [SETH FINDING] | [CWE] | [RISK] | [STATUS] | Seth |
| [MAI FINDING] | [CWE] | [RISK] | [STATUS] | Mai |
| [TREY FINDING] | [CWE] | [RISK] | [STATUS] | Trey |
| [JACOB FINDING] | [CWE] | [RISK] | [STATUS] | Jacob |
| [ERIK FINDING] | [CWE] | [RISK] | [STATUS] | Erik |

### Operational Risk

[TEAM – SUMMARIZE THE SIGNIFICANT FINDINGS AND THEIR POTENTIAL IMPACT WITHIN THE HYPOTHETICAL OPENEMR HEALTHCARE ENVIRONMENT]

Consider impacts involving:

- Patient confidentiality
- Integrity of clinical information
- Unauthorized access
- Prescription security
- Account compromise
- Patient safety
- Availability of healthcare information

---

# Planned or Ongoing Upstream Contributions

## Seth

[SETH – DESCRIBE PLANNED OR ONGOING OPENEMR CONTRIBUTION]

## Mai

[MAI – DESCRIBE PLANNED OR ONGOING OPENEMR CONTRIBUTION]

## Trey

Trey plans to investigate extending OpenEMR's existing MFA capabilities to the patient portal through hardware-backed authentication and to evaluate how the enhancement could integrate with existing authentication, authorization, and session-management controls.

## Jacob

[JACOB – DESCRIBE PLANNED OR ONGOING OPENEMR CONTRIBUTION]

## Erik

Erik plans to support the team's investigation into expanding OpenEMR's MFA capabilities through hardware-backed authentication, using electronic prescribing as a security-sensitive use case for evaluating stronger practitioner authentication.

---

# Team Collaboration

The team used the CYBR-8420 GitHub repository to assign responsibilities, document individual work, share findings, and collaborate on the final code review.

**Team GitHub Repository:**

[ADD TEAM GITHUB REPOSITORY LINK]

---

# Learning Reflection

## Seth

### What did you learn?

[SETH – ADD RESPONSE]

### What did you find most useful?

[SETH – ADD RESPONSE]

---

## Mai

### What did you learn?

[MAI – ADD RESPONSE]

### What did you find most useful?

[MAI – ADD RESPONSE]

---

## Trey

[TREY – ADD/REVIEW FINAL REFLECTION]

---

## Jacob

### What did you learn?

[JACOB – ADD RESPONSE]

### What did you find most useful?

[JACOB – ADD RESPONSE]

---

## Erik

[ERIK – ADD/REVIEW FINAL REFLECTION]

---

# Team Reflection

[TEAM LEAD – COMPILE THE INDIVIDUAL REFLECTIONS INTO A SHORT TEAM REFLECTION AFTER ALL TEAM MEMBERS HAVE ADDED THEIR RESPONSES]

---

# References

[TEAM – ADD FINAL REFERENCES USED DURING THE CODE REVIEW]

Potential reference categories include:

- OpenEMR source code
- OpenEMR security/documentation resources
- MITRE Common Weakness Enumeration (CWE)
- Automated scanning tool documentation
- Previous CYBR-8420 team assignments
