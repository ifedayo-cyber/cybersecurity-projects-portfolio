# AI-Assisted Incident Ticket Workflow

## Overview
This project demonstrates a simulated incident ticket workflow that uses AI-assisted drafting to help organize security incident information.

The workflow creates draft incident tickets and includes validation and human approval controls before any action is taken.

## Objectives
- Generate structured incident ticket drafts.
- Validate ticket information.
- Prevent duplicate ticket creation.
- Handle unavailable or invalid AI-generated output.
- Require human approval before proceeding.

## Tools and Technologies
- Python
- Jupyter Notebook
- JSON
- AI-assisted workflow concepts

## Key Security Controls
- **Human approval:** Tickets remain drafts until reviewed and approved.
- **Input validation:** Ticket information is checked before use.
- **Duplicate prevention:** Duplicate tickets are detected.
- **Safe failure handling:** Unavailable or invalid AI output does not automatically proceed.
- **Mock execution:** The workflow is educational and does not connect to production ticketing systems.

## Key Learnings
- AI can assist with incident documentation.
- Automation should include validation and approval controls.
- AI-generated content should be reviewed by a human analyst.
- Safe failure handling helps prevent unreliable output from triggering unintended actions.

## Limitations
- This is a simulated workflow.
- No real incidents or customer information were used.
- No production ticketing system or external messaging service was connected.

## Project File
- `incident_ticket_workflow.ipynb` — Jupyter Notebook containing the workflow implementation and tests.

## Disclaimer
Created for educational and cybersecurity portfolio purposes.
