# Common Hosted Email Service (CHES)

The Common Hosted Email Service is a highly available microservice designed to reliably deliver and manage email messages using NodeMailer.

Automate the submission of single or bulk email notifications and merge those emails with your beautiful html templates. Check your email before sending with a preview feature and check the status of emails after you send them or choose to delete emails you sent with a specified time delay from the message queue.

## Getting Started

If you would like to learn about this service and find out how to get access to use it please refer to the following:  

:page_facing_up: [API Documentation](https://ches.nrs.gov.bc.ca/api/v1/docs/)  
:page_facing_up: [Showcase Application](https://mssc.pathfinder.gov.bc.ca/mssc/)  
:page_facing_up: [Performance Dashboard](https://ches-metabase.apps.silver.devops.gov.bc.ca/public/dashboard/6f388f95-dba7-4632-be4c-8855ee645f31)  
:page_facing_up: [SMTP Best Practices](assets/bulk_email_best_practices.pdf) (for the `apps.smtp.gov.bc.ca` server)

> Read more about the [Onboarding Process](https://github.com/bcgov/nr-get-token/wiki/Onboarding-Process)

## Features

- Send single or bulk email notifications with optional scheduled delays
- Robust queue and retry support
- Merge html email templating support
- Check email statuses
- Cancel scheduled and delayed emails
- Promote stuck or delayed emails to immediately dispatch

We are still working on new features! Please see the project [Product Roadmap](Product-Roadmap) for more details.

## Contacts

CHES is developed by the [Common Services Team](https://bcgov.github.io/common-service-showcase/).  
Email: NR.CommonServiceShowcase@gov.bc.ca  
Community help: [Rocket.Chat](https://chat.developer.gov.bc.ca/channel/nr-common-services-showcase)
