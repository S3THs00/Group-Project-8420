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

- [SETH – ADD REVIEWED OPENEMR FILES/MODULES]

### Manual Code Review Findings

[SETH – ADD MANUAL CODE REVIEW FINDINGS]

For each significant finding, include:

- Finding identifier/title
- Relevant CWE(s)
- Related security requirement/assurance claim when applicable
- Description of the code/control reviewed
- Security significance
- Status
- Potential risk
- Evidence/source code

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
