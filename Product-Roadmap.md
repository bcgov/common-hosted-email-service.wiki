# Product Roadmap

Below is a rough outline of the features that we are targeting for CHES.

## v0.1.0 - PoC: Direct Email

* [x] Send single email notifications
* [x] Add attachments to emails
* [x] Check email statuses

## v1.0.0 - MVP: Message queueing and scheduling, template merge support

* [x] Send bulk email notifications with optional scheduled delays
* [x] Implement robust queue and priority system
* [x] Merge html email templating support
* [x] Cancel scheduled and delayed emails

## Ongoing Support - Post-MVP

* [ ] ~~PGP Encryption support~~ (Incompatible Licenses)
* [x] Implement Horizontal Autoscaling support
* [x] Promote stuck or delayed emails to immediately dispatch
* [x] CORS and CSR security header support
* [ ] Add validation error number definitions
* [ ] Update FK cascade triggers
* [ ] Fix bug on cancel requests
* [ ] Fix bug on app shutdown behaviour
* [ ] Message only (bodyless) email support
* [ ] Implement rate limiting support
