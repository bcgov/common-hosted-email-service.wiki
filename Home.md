# Common Hosted Email Service (CHES)

The Common Hosted Email Service is a highly available microservice designed to reliably deliver and manage email messages using NodeMailer.

Automate the submission of single or bulk email notifications and merge those emails with your beautiful personalized HTML templates. CHES lets you preview your emails before sending them, check the status of your sent emails and schedule emails to be sent at a later time and more.

## Getting Started

**There is a change to the onboarding process for the BC Government's hosted CHES service. If you will be calling the CHES API from outside the SPANBC network (for example if your application is not running on OpenShift and is hosted on Azure or AWS cloud) you must make an IStore request for a consultation with OCIO Messaging (the underlying SMTP service provider) before requesting your API credentials. Book your consultation through your service desk (Office Productivity > Consulting Services > Messaging and Collaboration - Consulting) or email <a href="mailto:mcs@gov.bc.ca">mcs@gov.bc.ca</a>.**

If you would like to learn about this service and find out how to get access to use it please refer to the following:  

:page_facing_up: [API Documentation](https://ches.api.gov.bc.ca/api/v1/docs/)  
:page_facing_up: [Showcase Application](https://chess-prod-master.apps.silver.devops.gov.bc.ca/)  
:page_facing_up: [Performance Dashboard](https://ches-metabase.apps.silver.devops.gov.bc.ca/public/dashboard/6f388f95-dba7-4632-be4c-8855ee645f31)  
:page_facing_up: [Best Practices](Best-Practices)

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
