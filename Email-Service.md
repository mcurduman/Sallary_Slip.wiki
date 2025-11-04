This page explains how the Mailtrap tutorials were used to build the EmailService for sending both batch and single emails with templates and attachments.

***
### [Batch Mail Sending](https://github.com/mailtrap/mailtrap-python/blob/main/examples/sending/batch_sending_with_template.py)

The batch sending feature is based on Mailtrap’s Batch Sending with Template tutorial. It uses a shared email template and sends personalized messages to multiple recipients in one request. For each recipient, it fills in dynamic template variables like name, month, and date, and attaches a unique PDF payslip encoded in base64. All messages are grouped and sent through the Mailtrap bulk client, making it efficient for large batches of emails.

* Uses Mailtrap’s bulk client for grouped sending.
* Reads sender and template UUID from configuration.
* Supports dynamic template variables and per-user attachments.

### [Single Mail Sending](https://github.com/mailtrap/mailtrap-python/blob/main/examples/sending/sending_with_template.py)
The single mail feature follows Mailtrap’s Sending with Template tutorial and is used for individual notifications, such as sending a report to a manager. It creates one templated email with personalized variables and includes a CSV report attached in base64.

* Uses a separate template UUID for single sends.
* Relies on the same helper for template variables as batch mode.
* Sent through the Mailtrap default client for one-off emails.


I adapted the example code to fit my application's needs, including dynamic template variables and bulk sending with attachments.