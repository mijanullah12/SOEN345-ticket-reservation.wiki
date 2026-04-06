# External APIs

Our application integrates with two external APIs to handle user notifications efficiently and reliably:

## Resend (Email Notifications)

We use [Resend ](https://resend.com/)as our email delivery service. It provides a simple, developer-friendly API for sending transactional emails such as verification codes, password reset messages, and general notifications. Its high deliverability and modern API design make it suitable for scalable production environments.

## Twilio (SMS/Phone Notifications)

For phone-based notifications, including SMS verification codes and important alerts, we use [Twilio](https://console.twilio.com/dashboard). Twilio’s robust infrastructure ensures reliable message delivery and offers support for future expansion into voice calls or additional communication channels if needed.