# Secure Logging and Access Control

## Overview
This project demonstrates basic security controls for an application, including access control, security event logging, sensitive information redaction, and simple request limiting.

The project uses simulated identities and documents to demonstrate how applications can record access decisions while reducing exposure of sensitive information.

## Objectives
- Implement basic role-based access control concepts.
- Record access requests and decisions.
- Redact sensitive information from logs.
- Demonstrate request rate limiting.
- Apply an input-length restriction.

## Tools and Technologies
- Python
- Jupyter Notebook
- JSON
- Access control concepts

## Security Controls
- **Access control:** Checks whether an identity is permitted to access a document.
- **Security logging:** Records request IDs, identities, document IDs, and access decisions.
- **Sensitive data redaction:** Reduces exposure of sensitive information in log entries.
- **Rate limiting:** Demonstrates a simple limit on requests per identity.
- **Input validation:** Applies a maximum input-length restriction.

## Key Learnings
- Access should be granted according to defined permissions.
- Security logs help support monitoring and investigations.
- Sensitive information should not be unnecessarily exposed in logs.
- Rate limiting and input restrictions can help protect application resources.

## Limitations
- This is an educational simulation.
- Test identities and documents are fictional.
- The controls are simplified and are not a production security implementation.

## Project File
- `SecAI_Chapter5_Secure_Logging.ipynb` — Jupyter Notebook containing the implementation and tests.

## Disclaimer
Created for educational and cybersecurity portfolio purposes.
