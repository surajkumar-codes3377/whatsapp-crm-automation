# WhatsApp CRM Automation

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-009688?style=for-the-badge)
![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)

## Overview

An automated customer communication workflow built using
n8n, MySQL and REST APIs for a retail CRM application.

The workflow automates customer follow-ups, purchase
confirmations and message status tracking.

## Workflow Preview

![Automation Workflow](screenshots/workflow.png)

## Features

- Scheduled workflow execution
- MySQL database integration
- Conditional customer segmentation
- Personalised WhatsApp messaging
- Purchase confirmation automation
- Customer visit follow-ups
- Duplicate message prevention
- Automated database status updates

## Workflow Architecture

```mermaid
flowchart TD
    A[Schedule Trigger] --> B[Fetch Customer Records]
    B --> C{Customer Status}
    C -->|Purchased| D[Check Eligibility]
    C -->|Other| E[Check Eligibility]
    D --> F[Prepare Purchase Message]
    E --> G[Prepare Thank You Message]
    F --> H[HTTP Request]
    G --> I[HTTP Request]
    H --> J[Update Message Status]
    I --> K[Update Message Status]
```

## Technology Stack

| Technology | Purpose |
|------------|---------|
| n8n | Workflow orchestration |
| MySQL | Customer database |
| REST APIs | Service integration |
| Evolution API | WhatsApp messaging |
| JSON | Data exchange |

## How It Works

1. A scheduled trigger initiates the workflow.
2. MySQL retrieves eligible customer records.
3. A Switch node categorises customers by purchase status.
4. Conditional nodes validate eligibility.
5. Edit Fields nodes prepare personalised messages.
6. HTTP requests submit messages to the messaging API.
7. MySQL updates the messaging status.

## Installation

1. Install and configure n8n.
2. Import workflow.public.json.
3. Configure MySQL credentials.
4. Configure the required database tables.
5. Replace placeholder HTTP endpoints.
6. Configure API authentication as required.
7. Test with dummy customer records.
8. Activate the workflow after successful testing.

## Security

The public workflow is provided as an inactive template
with placeholder API endpoints and removed credential
references.

Users must configure their own credentials before use.

## Related Project

[Retail CRM Desktop Application](https://github.com/surajkumar-codes3377/retail-crm-desktop)

## Future Improvements

- API failure handling and retries
- Message delivery tracking
- AI-powered customer segmentation
- Automated lead scoring
- Follow-up analytics

## Author

**Suraj Kumar**

BCA 2028 | IGNOU

[GitHub](https://github.com/surajkumar-codes3377)

[LinkedIn](https://www.linkedin.com/in/suraj-kumar-bb56521a5/)
