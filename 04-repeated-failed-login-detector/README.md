# Repeated Failed Login Detection

## Overview
This project demonstrates a simple Python-based detector for identifying repeated failed login attempts in authentication events.

The goal is to help identify potentially suspicious authentication behavior that may require further investigation by a security analyst.

## Objectives
- Analyze authentication events.
- Identify repeated failed login attempts.
- Test detection logic against different scenarios.
- Understand how simple detection rules can support security monitoring.

## Tools and Technologies
- Python
- Jupyter Notebook
- Authentication event data

## Detection Approach
The detector evaluates authentication events and checks for repeated failed login activity.

It uses predefined test scenarios to evaluate whether the detection logic behaves as expected.

## Key Learnings
- Repeated failed logins can be useful indicators for security investigations.
- Detection rules should be tested against expected and unexpected scenarios.
- Alerts require context and analyst review before conclusions are made.
- Simple detection logic can support early-stage SOC monitoring.

## Limitations
- This is an educational simulation using test events.
- It is not connected to a production authentication system.
- Repeated failures alone do not prove malicious activity.

## Project File
- `repeated_failed_login_detector.ipynb` — Jupyter Notebook containing the detection logic and test scenarios.

## Disclaimer
Created for educational and cybersecurity portfolio purposes.
