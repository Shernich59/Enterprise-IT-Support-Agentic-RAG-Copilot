# Nexora Technologies — Internal IT Support Handbook

**Document Version:** 1.0  
**Document Owner:** Enterprise IT Operations  
**Classification:** Internal Use Only (Simulated)  
**Organization:** Nexora Technologies (Fictional)

## 1. Overview

This handbook provides employees with guidelines for accessing corporate systems, resolving common technical issues, protecting company information, and requesting IT support.

All employees, contractors, and authorized third-party users are expected to comply with these policies when accessing corporate resources.

## 2. VPN Access and Remote Connectivity

Employees working remotely must connect to the corporate VPN before accessing restricted internal applications.

To establish a VPN connection:

1. Download the Nexora Connect VPN client from the corporate Software Portal.
2. Sign in using your corporate email address and password.
3. Complete multi-factor authentication (MFA).
4. Select the nearest available regional gateway.
5. Verify that the connection status displays "Connected."

If the VPN connection fails:

- Verify your internet connection.
- Restart the VPN application.
- Attempt to connect through another approved regional gateway.
- Confirm that your corporate credentials have not expired.

Employees must not disable firewalls, antivirus software, or endpoint protection to resolve connectivity issues.

If the issue persists, submit an IT support ticket containing the error message, operating system version, and time of occurrence.

## 3. Password and Account Recovery Policy

Corporate passwords must meet the following requirements:

- Minimum length of 14 characters.
- Must not contain easily predictable personal information.
- Must not reuse any of the previous five passwords.
- Must not be shared with colleagues or support personnel.

Employees should use the Corporate Identity Portal to perform password resets.

Accounts will be temporarily locked after five consecutive unsuccessful authentication attempts.

If an employee cannot recover their account through the self-service portal, they must contact the IT Service Desk for identity verification.

IT personnel will never request an employee's password or MFA verification code.

## 4. Multi-Factor Authentication (MFA)

MFA is mandatory for accessing:

- Corporate email.
- Virtual private networks.
- Cloud management platforms.
- Administrative applications.
- Systems containing confidential company information.

Approved authentication methods include:

- Corporate authenticator applications.
- Registered FIDO2 hardware security keys.
- Approved passkeys.

Employees receiving unexpected MFA approval requests must reject the request and report the incident to the Security Operations Center (SOC).

Lost authentication devices must be reported immediately so that existing authentication credentials can be revoked.

## 5. Software Installation and Licensing

Employees must obtain business applications through the corporate Software Portal.

Software that is not available in the portal requires:

1. A formal software request.
2. Business justification.
3. Line manager approval.
4. IT security assessment.
5. Software licensing verification.

Employees must not install unauthorized applications, browser extensions, cracked software, or unapproved remote-access tools on corporate devices.

Local administrator privileges are restricted to authorized personnel and approved business requirements.

## 6. Identity and Access Management

Access to corporate systems follows the principle of least privilege.

Employees may request additional application access through the IT Service Portal.

Access requests must include:

- Application or system name.
- Required permission level.
- Business justification.
- Approving manager.
- Expected access duration.

Privileged access requires additional security approval.

Temporary privileged access expires after 24 hours unless an extension has been explicitly approved.

Access permissions are reviewed quarterly and revoked when no longer required.

## 7. Lost or Stolen Corporate Devices

Employees must immediately report lost or stolen laptops, mobile phones, hardware security keys, and other corporate devices.

The incident report should include:

- Device asset identification number.
- Last known location.
- Approximate time of loss.
- Description of the circumstances.

The IT Security team will assess the incident and may initiate remote device locking, credential revocation, or remote data wiping.

Employees must not attempt unauthorized remote recovery or independently erase corporate devices.

## 8. Phishing and Suspicious Emails

Employees must remain alert to suspicious emails, unexpected attachments, credential requests, and fraudulent links.

Common phishing indicators include:

- Unexpected requests for urgent payments.
- Unfamiliar sender addresses.
- Links directing users to unofficial login pages.
- Requests for passwords or authentication codes.
- Unexpected document attachments.

Suspicious emails should be reported using the "Report Phishing" function in the corporate email application.

If an employee has already entered credentials on a suspicious website, they must immediately contact the Security Operations Center and follow the incident response instructions.

Do not forward suspicious emails to other employees.

## 9. Cloud Services and Data Storage

Corporate documents must be stored in approved enterprise storage platforms.

Employees must not upload confidential company information to personal cloud storage accounts, unauthorized file-sharing platforms, or unapproved third-party AI services.

Production cloud environments are accessible only to authorized engineering and operations personnel.

Changes to production infrastructure require an approved change request and must comply with the organization's change management procedures.

Cloud access credentials must never be stored in source code repositories.

## 10. Data Classification and Handling

Nexora Technologies uses four data classification levels:

| Classification | Description | Examples |
|---|---|---|
| Public | Approved for public distribution | Marketing materials |
| Internal | Restricted to authorized company personnel | Internal procedures |
| Confidential | Sensitive business or employee information | Financial records, employee information |
| Restricted | Highly sensitive or security-critical information | Credentials, encryption keys, security incident records |

Confidential and restricted information must be encrypted during storage and transmission.

External disclosure requires authorization from the appropriate data owner.

## 11. Artificial Intelligence Usage Policy

Employees may use approved enterprise AI applications for authorized business activities.

Employees must not submit the following information to unauthorized AI platforms:

- Customer personal information.
- Employee personal information.
- Production credentials.
- Confidential source code.
- Internal security incident details.
- Restricted company documents.

AI-generated responses must be reviewed before being used for operational decisions.

If an AI assistant cannot provide sufficient supporting evidence, employees should consult official documentation or contact the IT Service Desk.

## 12. Laptop Performance and Troubleshooting

Employees experiencing slow laptop performance should:

1. Restart the device.
2. Close unused applications.
3. Check available disk space.
4. Install approved operating system updates.
5. Check for pending corporate security updates.

Employees should maintain at least 15% available disk space on their primary storage drive.

If performance problems persist, submit a support ticket with the device model, operating system, and description of the affected applications.

Do not disable security monitoring tools to improve system performance.

## 13. IT Incident Reporting

All IT incidents must be submitted through the corporate IT Service Portal.

Incidents are categorized according to business impact and urgency.

| Priority | Description | Target Response Time |
|---|---|---|
| P1 — Critical | Major business disruption or critical security incident | 15 minutes |
| P2 — High | Significant service disruption affecting multiple users | 30 minutes |
| P3 — Medium | Individual user issue with limited business impact | 4 business hours |
| P4 — Low | General assistance or minor service request | 1 business day |

Security incidents must be reported immediately regardless of their initial priority classification.

Response times represent the target initial acknowledgment