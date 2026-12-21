# Nexora Technologies — IT Service Desk Runbook

**Document Version:** 1.0  
**Document ID:** NEX-IT-RUN-001  
**Document Owner:** Enterprise IT Operations  
**Target Audience:** IT Service Desk and Technical Support Engineers  
**Classification:** Internal Use Only (Simulated)

---

## 1. Purpose and Scope

This runbook provides standardized troubleshooting procedures, incident classification guidelines, escalation criteria, and operational best practices for the Nexora Technologies IT Service Desk.

The objectives of this runbook are to:

- Reduce incident resolution time.
- Ensure consistent troubleshooting procedures.
- Minimize business disruption.
- Maintain security and compliance requirements.
- Improve incident documentation and knowledge sharing.

## 2. Standard Troubleshooting Workflow

IT support engineers should follow the following workflow when handling incidents:

1. Identify the reported issue.
2. Determine the business impact and urgency.
3. Collect relevant diagnostic information.
4. Check for existing incidents and known issues.
5. Identify potential root causes.
6. Apply approved remediation procedures.
7. Verify service restoration with the affected user.
8. Document the resolution.
9. Close or escalate the incident.

Engineers must not make unauthorized production changes or bypass security controls during troubleshooting.

## 3. Email and Messaging Troubleshooting

### Common Symptoms

- Unable to send or receive emails.
- Email synchronization failures.
- Authentication errors.
- Delayed message delivery.
- Inaccessible mailbox.
- Microsoft Teams connectivity issues.

### Troubleshooting Procedure

1. Determine whether the issue affects one user, multiple users, or the entire organization.
2. Verify network connectivity.
3. Check the approved service health dashboard.
4. Confirm that the user's account is active.
5. Verify mailbox storage quota.
6. Test access through the web-based email client.
7. Sign out and sign in again.
8. Review application error messages and authentication logs where authorized.

### Escalation Criteria

Escalate to the Messaging and Collaboration Team when:

- Multiple users experience the same issue.
- A suspected service outage is identified.
- Message delivery failures persist after initial troubleshooting.
- Mailbox permissions or configuration require administrative changes.

For widespread incidents, avoid repeatedly reinstalling client applications on individual devices.

## 4. Laptop Performance Troubleshooting

### Common Symptoms

- Slow startup.
- Frequent application freezing.
- High CPU or memory utilization.
- Unexpected system shutdowns.
- Insufficient storage space.
- Excessive device temperature.

### Troubleshooting Procedure

1. Review CPU utilization.
2. Review memory utilization.
3. Check available disk space.
4. Identify resource-intensive processes.
5. Review startup applications.
6. Check pending operating system updates.
7. Verify endpoint security scan status.
8. Run approved hardware diagnostics.

Corporate laptops should maintain at least 15% available disk space.

Sustained CPU or memory utilization above 90% should be investigated to identify the responsible processes.

### Escalation Criteria

Escalate to Endpoint Engineering when:

- Hardware diagnostics report a failure.
- Unexpected shutdowns continue after software remediation.
- Storage devices report health warnings.
- Performance degradation persists after standard troubleshooting.

Endpoint protection and security monitoring agents must not be disabled as a troubleshooting shortcut.

## 5. VPN Connectivity Troubleshooting

### Common Symptoms

- VPN authentication failure.
- Connection timeout.
- Frequent disconnections.
- Internal applications inaccessible after VPN connection.

### Troubleshooting Procedure

1. Confirm internet connectivity.
2. Verify corporate account status.
3. Check MFA authentication.
4. Confirm that the Nexora Connect VPN client is up to date.
5. Attempt connection through another approved regional gateway.
6. Review VPN client error logs.
7. Check whether the issue affects other remote employees.
8. Verify the corporate VPN service status.

### Escalation Criteria

Escalate to Network Operations when:

- Multiple users cannot connect to the same gateway.
- VPN gateway availability issues are suspected.
- Connectivity failures persist across different approved gateways.
- Internal network routing issues are suspected.

Do not disable corporate firewall settings or endpoint security controls.

## 6. Account Lockout and Password Recovery

Corporate accounts may be temporarily locked after five consecutive unsuccessful authentication attempts.

### Troubleshooting Procedure

1. Verify the employee's identity using the approved identity verification procedure.
2. Confirm the account status in the identity management system.
3. Review recent failed authentication attempts where authorized.
4. Determine whether the issue is caused by expired credentials, cached credentials, or suspected unauthorized access.
5. Direct the employee to the Corporate Identity Portal for password recovery.
6. Verify successful authentication following recovery.

### Security Considerations

- Never request the employee's password.
- Never request an MFA verification code.
- Do not reset credentials without identity verification.
- Escalate suspicious repeated authentication failures to the Security Operations Center.

## 7. MFA Troubleshooting

### Common Symptoms

- Authentication notifications not received.
- Lost authentication device.
- Invalid verification requests.
- Hardware security key not recognized.

### Troubleshooting Procedure

1. Verify the employee's identity.
2. Confirm that the account is enrolled in MFA.
3. Check the registered authentication methods.
4. Verify network connectivity on the authentication device.
5. Confirm that the device time is correctly synchronized.
6. Assist the employee with the approved MFA recovery process.

Unexpected or repeated MFA requests may indicate unauthorized authentication attempts.

If an employee reports approving an unexpected MFA request, immediately escalate the incident to the Security Operations Center for investigation and session revocation where appropriate.

## 8. Software Installation Requests

All software installation requests must comply with the corporate software management policy.

### Standard Procedure

1. Confirm whether the requested application is available in the Software Portal.
2. Verify the employee's software entitlement.
3. Check operating system compatibility.
4. Confirm licensing availability.
5. Obtain manager approval where required.
6. Obtain security approval for non-standard software.
7. Perform installation through an approved deployment mechanism.
8. Verify application functionality.

Unauthorized applications must not be installed manually to bypass approval procedures.

## 9. Network Connectivity Troubleshooting

### Common Symptoms

- No internet connection.
- Intermittent connectivity.
- Slow network performance.
- Internal applications inaccessible.
- DNS resolution failures.

### Troubleshooting Procedure

1. Determine the scope of the issue.
2. Verify physical or wireless network connectivity.
3. Check IP address configuration.
4. Verify connectivity to approved network gateways.
5. Test DNS resolution.
6. Review VPN connection status where applicable.
7. Check for known network incidents.

### Escalation Criteria

Escalate to Network Operations when:

- Multiple employees are affected.
- Network infrastructure failures are suspected.
- DNS or routing issues persist.
- Corporate network configuration changes are required.

## 10. Security Incident Handling

Potential security incidents include:

- Suspected phishing.
- Unauthorized account access.
- Malware detection.
- Lost or stolen corporate devices.
- Unexpected MFA requests.
- Accidental disclosure of confidential information.

### Initial Response Procedure

1. Record the incident immediately.
2. Collect relevant information without modifying potential evidence.
3. Identify affected users, devices, and systems.
4. Notify the Security Operations Center.
5. Follow approved containment instructions.
6. Maintain an accurate incident timeline.

IT Service Desk personnel must not independently delete suspicious files, modify security logs, or perform unauthorized forensic investigations.

## 11. Incident Priority Classification

Incident priority is determined by business impact and urgency.

| Priority | Classification | Description | Target Initial Response |
|---|---|---|---|
| P1 | Critical | Company-wide outage, critical infrastructure failure, or major security incident | 15 minutes |
| P2 | High | Major team or business function blocked without a viable workaround | 30 minutes |
| P3 | Medium | Individual user blocked or experiencing degraded service | 4 business hours |
| P4 | Low | Standard request, information request, or minor issue | 1 business day |

### Priority Examples

**P1 — Critical**

- Corporate identity service unavailable.
- Company-wide VPN outage.
- Confirmed ransomware incident.
- Critical production infrastructure unavailable.

**P2 — High**

- Department unable to access a business-critical application.
- Regional network outage.
- Major service degradation affecting multiple employees.

**P3 — Medium**

- Individual employee unable to connect to VPN.
- Laptop performance degradation.
- Individual mailbox access issue.

**P4 — Low**

- Standard software installation request.
- General IT policy inquiry.
- Request for technical documentation.
- Minor configuration assistance.

Incident priority must be reassessed if the business impact changes.

## 12. Incident Escalation Matrix

| Support Level | Responsible Team | Responsibilities |
|---|---|---|
| L1 | IT Service Desk | Initial diagnosis, standard troubleshooting, account recovery |
| L2 | Technical Support | Advanced application, endpoint, and network troubleshooting |
| L3 | Engineering and Security | Infrastructure failures, complex incidents, security investigations |
| L4 | External Vendor Support | Product defects and vendor-specific technical issues |

P1 incidents must be escalated immediately to the appropriate technical teams.

Security incidents must be reported immediately to the Security Operations Center regardless of their initial priority.

## 13. Major Incident Management

A major incident may be declared when a critical service disruption significantly affects business operations.

### Major Incident Procedure

1. Create a major incident record.
2. Assign an incident coordinator.
3. Identify affected business services.
4. Notify relevant technical teams and stakeholders.
5. Establish a communication channel.
6. Coordinate investigation and service restoration.
7. Provide periodic status updates.
8. Confirm service recovery.
9. Conduct a post-incident review.

During an active P1 incident, stakeholder status updates should be provided every 30 minutes or whenever a significant development occurs.

## 14. Incident Documentation Requirements

Every incident record should include:

- Incident reference number.
- Date and time reported.
- Affected user or business service.
- Incident description.
- Business impact.
- Assigned priority.
- Diagnostic findings.
- Troubleshooting actions performed.
- Escalation history.
- Resolution details.
- Root cause, when identified.

Diagnostic information must not contain plaintext passwords, API keys, authentication tokens, or unnecessary personal information.

## 15. Incident Resolution and Closure

An incident may be resolved when:

- The affected service has been restored.
- The remediation has been validated.
- The employee or monitoring system confirms normal operation.
- Resolution details have been documented.
- Any required follow-up actions have been recorded.

Temporary workarounds must be clearly documented.

Recurring incidents should be referred to Problem Management for root cause analysis.

## 16. Knowledge Management

IT support engineers should contribute reusable troubleshooting procedures to the internal knowledge base.

Knowledge articles should include:

- A descriptive title.
- Applicable systems.
- Common symptoms.
- Diagnostic procedures.
- Approved resolution steps.
- Escalation criteria.
- Document owner.
- Last review date.

Knowledge articles should be reviewed every six months or whenever relevant systems and procedures change.

## 17. Operational Security Principles

All IT support activities must comply with the following principles:

- Least privilege.
- Identity verification.
- Separation of duties.
- Secure credential handling.
- Auditability.
- Data minimization.
- Approved change management procedures.

Production systems must not be modified without appropriate authorization.

---

## Disclaimer

Nexora Technologies is a fictional organization created for educational and software engineering demonstration purposes.

All procedures, operational thresholds, escalation rules, and service-level targets in this document are synthetic.

This runbook is designed to support testing of enterprise Agentic RAG systems, including document retrieval, evidence grading, multi-document reasoning, source attribution, and grounded response generation.