# Udacity Security Engineer Nanodegree - Project 1

## TimeSheets Threat Model

This repository contains my first project for the **Udacity Security Engineer Nanodegree Program**. The project evaluates the security posture of a custom employee timesheet application after it was exposed to the internet and experienced unauthorized logins.

## Project Outcomes

- Reviewed the existing threat model and completed a threat assessment.
- Analyzed vulnerabilities in the partially completed threat report.
- Ranked identified risks based on likelihood and impact.
- Created mitigation plans for the identified security weaknesses.
- Developed recommendations for the security audit team.

## Scenario

The company uses a custom in-house application called **TimeSheets** to record employee working hours. The application was originally accessible only from the internal corporate network. As the workforce became increasingly mobile, the application was exposed externally to allow remote access.

Shortly after this change, the IT and Security Operations Center teams observed unusual behavior. Users reported incorrect data, while the SOC detected successful logins from unexpected locations and at unusual times. An incident investigation confirmed that unauthorized logins had occurred.

Following incident containment, the security engineering team was asked to assess the application and provide recommendations. An initial threat model identified the incident's root cause and several additional vulnerabilities, primarily involving weak or missing encryption controls. This project completes the assessment and proposes appropriate mitigations.

## Key Security Findings

- Employee data was not encrypted at rest.
- Authentication data was stored using reversible encryption.
- Authentication requests were transmitted without encryption.
- Sensitive data relied on the outdated DES algorithm.
- The architecture lacked adequate traffic filtering and access controls.

## Recommended Controls

- Enforce HTTPS using modern TLS for all client-to-application communication.
- Replace reversible password encryption with salted, adaptive password hashing.
- Encrypt sensitive data at rest using a modern standard such as AES-256.
- Replace DES and retire outdated cryptographic implementations.
- Add firewall controls, network segmentation, and least-privilege access.
- Establish audit checks to verify that remediation measures remain effective.

## Project Report

The complete assessment, risk analysis, and mitigation plan are available here:

- [TimeSheets Threat Model Report](./TimeSheets-Threat-Model-Report.pdf)

## Skills Demonstrated

`Threat Modeling` · `Risk Assessment` · `Vulnerability Analysis` · `Cryptography` · `Security Auditing` · `Mitigation Planning`

## Disclaimer

This repository is an educational project completed as part of the Udacity Security Engineer Nanodegree Program. The scenario and systems described are simulated for learning purposes.
