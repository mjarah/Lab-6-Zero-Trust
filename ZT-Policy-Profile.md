# Lab 6: Zero Trust Policy Profile - Golden State Water Treatment

## 1. ZTA Component Definitions
* **Policy Engine (PE):** This is the "Brain." It evaluates access requests against security rules to decide if someone should be allowed in.
* **Policy Administrator (PA):** This is the "Rule Setter." Once the Brain decides "Yes," the PA creates the secure connection for the user.
* **Policy Enforcement Point (PEP):** This is the "Gatekeeper." it sits in front of the data and physically blocks or allows access based on the PA's orders.

## 2. Core Principle Application
**Principle:** Verify Explicitly
The Policy Engine enforces this by checking the user's location and device health every time they log in. For example, if an HR employee has a valid password but is logging in from a new country at 3:00 AM, the Policy Engine will "Verify Explicitly" and deny access to protect the water facility's data.

## 3. Simplified Policy Table
| Policy Requirement (Signal) | Condition to be Met by User | Action if Condition is Met |
| :--- | :--- | :--- |
| **User Identity** | Valid credentials + MFA | Grant Access |
| **Device Posture** | Antivirus must be active | Grant Access |
| **Network Context** | Must use Company VPN | Grant Access |

# Git Repository Metadata
Project: Lab 6 - Zero Trust Policy
Filename: ZT-Policy-Profile.md
Commit Message: Lab 6 - Zero Trust Policy Profile https://github.com/mjarah/github-portfolio
Due Date: March 2, 2026