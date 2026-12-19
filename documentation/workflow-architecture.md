# NexTA Workflow Architecture

## 1. System Overview

The NexTA Scholarship Application Acknowledgment System automates the process of confirming scholarship applications submitted through Google Forms.

## 2. Architecture

Google Forms → Google Sheets → n8n Google Sheets Trigger → Edit Fields → Gmail

## 3. Workflow Execution

### Step 1: Application Submission
Applicants complete and submit the Google Form.

### Step 2: Data Storage
Google Sheets automatically records the submitted information.

### Step 3: Trigger Detection
The n8n Google Sheets Trigger monitors the response sheet and detects newly added rows.

### Step 4: Data Transformation
The Edit Fields node extracts and maps:
- Applicant name
- Applicant email address
- Selected training programme

### Step 5: Email Delivery
The Gmail node uses the mapped information to generate and send a personalized HTML acknowledgment email.

## 4. Testing

A fresh test application was submitted through Google Forms. The workflow detected the new response and successfully delivered one personalized acknowledgment email to the test recipient.

## 5. Security Considerations

- Protect applicant information.
- Avoid exposing OAuth credentials and access tokens.
- Use test records when demonstrating the workflow.
- Validate email recipients before delivery.

## 6. Future Enhancements

- Duplicate application detection.
- Error notifications.
- Application tracking.
- Admissions team notifications.

