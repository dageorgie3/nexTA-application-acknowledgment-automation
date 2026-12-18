# NexTA Scholarship Application Acknowledgment Automation

## Project Overview

The NexTA Scholarship Application Acknowledgment Automation is a workflow automation project built with **n8n** to streamline the application acknowledgment process for the NexTA Scholarship Programme.

The system automatically detects newly submitted applications through Google Forms, retrieves applicant information from Google Sheets, processes the relevant fields, and sends a personalized confirmation email through Gmail.

The goal is to reduce manual administrative work, improve response time, and provide applicants with immediate confirmation that their applications have been received.

## Problem Statement

Manually acknowledging scholarship applications can become time-consuming, particularly when a large number of applicants submit responses.

Without an automated process, admissions teams may experience delays, inconsistent communication, and additional administrative workload.

## Solution

An event-driven automation workflow was developed using n8n to:

1. Detect newly added application responses in Google Sheets.
2. Extract the applicant's name, email address, and selected training programme.
3. Map and organize the information using the Edit Fields node.
4. Generate a personalized HTML acknowledgment email.
5. Send the confirmation to the applicant through Gmail.

## Workflow Architecture

**Google Forms → Google Sheets → n8n Google Sheets Trigger → Edit Fields → Gmail**

### Workflow Components

| Component        | Function |
|---|---|
| Google Forms | Collects scholarship applications |
| Google Sheets | Stores submitted application data |
| Google Sheets Trigger | Detects newly added rows |
| Edit Fields | Extracts and maps applicant information |
| Gmail | Sends personalized acknowledgment emails |
| HTML | Provides branded email formatting |

## Technologies Used

- n8n – Workflow automation
- Google Forms – Application collection
- Google Sheets – Data storage
- Gmail – Email delivery
- HTML – Email template design
- Cloudinary – Company logo hosting

## Key Features

- Automatic detection of new applications.
- Dynamic extraction of applicant information.
- Personalized email acknowledgments.
- Automatic inclusion of selected training programmes.
- Branded email template with NEXOVIAN identity.
- Clickable social media links.
- Reduced manual administrative effort.

## Testing and Validation

The workflow was tested using a fresh Google Forms submission.

**Test results:**

- A new application was submitted through Google Forms.
- The response was successfully recorded in Google Sheets.
- n8n detected the newly added row.
- Applicant details were correctly mapped.
- Gmail successfully delivered one personalized acknowledgment email to the test recipient.

The test confirmed that a single new submission triggered one acknowledgment email.

## Security and Privacy Considerations

- Applicant information should be treated as confidential.
- Real applicant records must not be published in the repository.
- Credentials and API tokens must not be included in workflow exports.
- Screenshots should use anonymized or test information.
- Email recipients should be validated before sending messages.

## Project Outcomes

This project demonstrates practical experience in:

- Workflow automation and event-driven processing.
- Third-party application integration.
- Data extraction and transformation.
- Email automation.
- HTML email design.
- Testing and troubleshooting automated workflows.
- Handling sensitive information in automation systems.

## Future Improvements

Potential enhancements include:

- Duplicate-submission prevention.
- Application status tracking.
- Automated notifications to the admissions team.
- Error handling and failure notifications.
- Application analytics and reporting.

## Author

**David George**

Cybersecurity | Data Analytics | AI & Automation

[GitHub Profile](https://github.com/dageorgie3)

---

*This project was developed as a practical automation solution for streamlining scholarship application acknowledgments.*
