---
type: BTF
---

# Cyber Defense

**Next room:** [[CYBER OPERATIONS.md]]

## 1. Overview

Cyber defense is the practice of protecting IT infrastructure from malicious intrusion and compromise.

It combines policies, processes, technologies, and personnel to:

- Protect digital assets.
- Preserve confidentiality, integrity, and availability.
- Prevent, detect, respond to, and recover from cyber threats.
- Support proactive and reactive security activities.

## 2. Types of Cyber Defense

### Proactive Cyber Defense

Proactive cyber defense aims to prevent or stop attacks before they successfully compromise an organization.

- Identifies and reduces vulnerabilities.
- Implements layered security controls.
- Reduces the likelihood and impact of successful attacks.
- Examples: security operations center (SOC), risk assessment, and security tools and technologies.

### Reactive Cyber Defense

Reactive cyber defense investigates and responds after a compromise or security incident.

- Determines how an incident occurred.
- Identifies the root cause and affected systems.
- Contains threats and restores normal operations.
- Examples: digital forensics, incident response, threat intelligence, threat hunting, and malware analysis.

## 3. CIA Triad

The CIA triad defines three core objectives of information security and is used to design, implement, and evaluate security policies.

| Objective | Definition |
| --- | --- |
| **Confidentiality** | Prevent unauthorized access to digital assets and sensitive information. |
| **Integrity** | Prevent unauthorized modification or tampering with digital assets and information. |
| **Availability** | Ensure authorized users can access information and systems when needed. |

## 4. Enterprise Security

A complete enterprise security program should cover:

- Access control
- Network security
- Endpoint security
- Data security
- Physical security
- Application security
- Vulnerability management

![Enterprise security overview](screenshot/image.png)

## 5. Importance of Cyber Defense

Cyber defense is essential because organizations rely on interconnected IT systems and store large volumes of sensitive information, including:

- Customer information
- Financial records
- Intellectual property
- Authentication credentials
- Internal business data

Ineffective cyber defense can result in:

- Data breaches
- Loss of customer trust
- Damage to organizational reputation
- Disruption to business operations
- Financial loss
- Regulatory and compliance violations
- Failure to meet business continuity objectives

## 6. Breach Examples

### Uber Data Breach

Attackers gained access to Uber's IT environment by compromising credentials used for the organization's VPN infrastructure.

The attack involved:

1. Extracting credentials from the dark web.
2. Using MFA fatigue or spam to obtain VPN authentication.
3. Scanning the internal network.
4. Discovering sensitive files.
5. Escalating privileges.

### Okta Data Breach

Attackers compromised a third-party entity and extracted session cookies and authentication information.

The attack involved:

1. Compromising an Okta employee or a third-party entity.
2. Obtaining a HAR file containing session and authentication data.
3. Extracting session cookies.
4. Causing a reported decrease of approximately 11.5% in Okta's share value.

## 7. Security Team Models

### Red Team

The red team evaluates an organization's defenses by simulating adversarial attacks.

Responsibilities include:

- Identifying vulnerabilities.
- Testing security controls.
- Simulating real-world attacks.
- Demonstrating areas for improvement.

### Blue Team

The blue team defends the organization against external and internal threats.

Responsibilities include:

- Continuous monitoring
- Incident detection
- Incident response
- Threat investigation
- Security posture improvement
- Proactive and reactive security operations

### Purple Team

Purple teaming combines the skills of red and blue teams to improve security testing and defense.

It focuses on:

- Collaboration between offensive and defensive security teams.
- Continuous improvement.
- Breach and attack simulation.
- Scenario-based testing.
- Realistic security assessments.
- Reporting and remediation.

## 8. Roles and Responsibilities

The exact role hierarchy varies between organizations, but a typical cybersecurity structure is organized by responsibility and expertise.

![Cybersecurity role hierarchy](screenshot/image1.png)

### Entry-Level Positions

#### Security Analyst — Tier 1

- Performs foundational cybersecurity tasks.
- Monitors and reviews logs.
- Investigates alerts.
- Creates security reports.
- Performs basic security analysis.

### Mid-Level Positions

#### Security Analyst — Tier 2

- Conducts advanced security analysis.
- Investigates security incidents.
- Supports incident response activities.
- Performs incident triage and documentation.

#### Security Engineer

- Designs, implements, and manages security infrastructure.
- Troubleshoots security solutions.
- Improves security controls and architecture.
- Maintains security technologies.

### Senior-Level Positions

#### Security Manager

- Manages the security team.
- Oversees daily security operations.
- Implements and maintains security policies.
- Ensures compliance requirements are met.

#### Security Consultant

- Advises organizations on cybersecurity strategy.
- Conducts security assessments.
- Provides guidance on risk management.
- Recommends security improvements.

#### Senior Security Analyst

- Leads advanced investigations.
- Provides threat intelligence expertise.
- Guides incident response activities.
- Produces incident reports.
- Fine-tunes alerts and detections.
- Manages team activities.
- Engages with clients or stakeholders.

## 9. Cybersecurity Frameworks

### NIST Cybersecurity Framework

The National Institute of Standards and Technology (NIST) Cybersecurity Framework provides guidelines, standards, and best practices for managing cybersecurity risk.

Key characteristics:

- Uses a risk-based approach.
- Supports continuous improvement.
- Is flexible and scalable.
- Applies across industries and organization sizes.

The framework contains five core functions:

1. Identify
2. Protect
3. Detect
4. Respond
5. Recover

## 10. NIST Core Functions

### Identify

Develop organizational understanding to manage cybersecurity risk to systems, assets, data, and capabilities.

- Identify and document the organization's business model and operations.
- Understand the business context and prioritize cybersecurity activities.
- Align security efforts with risk tolerance and business needs.

Key areas include:

- **Asset Management:** Maintain an inventory of information systems and assets.
- **Business Environment:** Understand the organization's mission, objectives, stakeholders, and risk tolerance.
- **Governance:** Establish effective governance for managing cybersecurity risks.

### Protect

Implement safeguards to limit or contain the impact of a potential cybersecurity event.

Key areas include:

- **Access Control:** Limit and monitor access to systems and data based on business and security requirements.
- **Awareness and Training:** Provide employees with cybersecurity awareness education and training.
- **Data Security:** Protect data through measures such as encryption and data loss prevention.
- **Information Protection Processes and Procedures:** Develop and enforce information protection policies and procedures.
- **Physical Security:** Secure physical access to facilities, systems, and equipment.

### Detect

Develop and implement activities to identify the occurrence of cybersecurity events.

Key areas include:

- **Anomalies and Events:** Detect unusual activities and security events.
- **Continuous Monitoring:** Continuously monitor systems and networks for security events and incidents.
- **Detection Processes:** Develop processes for timely identification and escalation of security incidents.
- **Logging and Monitoring:** Use logging and monitoring technologies to detect unauthorized access.

### Respond

Develop and implement activities to contain the impact of a detected cybersecurity incident.

Key areas include:

- **Incident Response Planning:** Establish plans for handling cybersecurity incidents.
- **Communications:** Coordinate communication with internal and external stakeholders.
- **Analysis:** Investigate incidents and determine their scope and impact.
- **Mitigation:** Take action to contain and reduce the impact of incidents.
- **Documentation and Improvement:** Document incidents and lessons learned to improve future response.

### Recover

Develop and implement activities to restore systems and services after a cybersecurity incident.

Key areas include:

- **Recovery Planning:** Develop plans for restoring systems and data.
- **Improvements:** Apply lessons learned to improve recovery capabilities.
- **Communications:** Coordinate recovery communications with stakeholders.
- **Documentation:** Document the recovery process and update future plans.
