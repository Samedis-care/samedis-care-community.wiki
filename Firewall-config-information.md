# Firewall config information

This document provides essential information regarding the firewall configuration for our web app.

## IPs

We don’t document the IPs we use, since we don’t have a static IP range. The IPs used by our services can vary based on location and are subject to change without notice.

## Emails

We send emails from the following domains:
- ident.services
- samedis.care

## Web application

All of the following domains are used to serve essential web content using HTTPS (port TCP/443). When accessing them using HTTP (port TCP/80) you'll be redirected to HTTPS. Allowlisting is required.

Domain | Notes
------ | -------
app.samedis.care | Main application
my.samedis.care | End user portal
bi.samedis.care | Business intelligence
mdm.samedis.care | Master Data Management for manufacturers
enterprise.samedis.care | Enterprise portal for service partners
samedis-care-master.s3.eu-central-1.amazonaws.com | Samedis.care images and documents
ident.services | Identity Management for samedis.care
identity-management-master.s3.eu-central-1.amazonaws.com | Identity Management images and documents
www.samedis.care | Samedis.care home page and CMS host for the main application


### External/Optional Services

#### ReCaptcha

We use ReCaptcha to protect our Identity Management from registration spam. You need to allowlist this so users can register with our service.

These domains are used by them:
- www.google.com
- www.gstatic.com
- fonts.gstatic.com (optional)

#### Stripe

This is used for setting up billing. Allowlisting is only required for users responsible for managing billing.

These domains are used by them (not documented by them, may change):
- hooks.stripe.com
- api.stripe.com
- js.stripe.com
- merchant-ui-api.stripe.com
- m.stripe.com
- m.stripe.network
- r.stripe.com

#### Sentry

We have a self-hosted [Sentry](https://sentry.io) instance for error reporting and performance monitoring. Allowlisting is optional.
Domain: sentry.samedis.care

#### Tutorials

Our tutorials are self hosted and can be found at [tutorial.samedis.care](https://tutorial.samedis.care).
Allowlisting is optional, but recommended.

#### Livechat

Our Livechat is hosted by Hubspot. Allowlisting is optional. List of domains to access the live chat support:

- [support.samedis.care](https://support.samedis.care/en/support)
- www.samedis.care
- kitchensink.samedis.care
- Hubspot domains (not documented by them, may change)
  - api-eu1.hubspot.com
  - app-eu1.hubspot.com
  - forms-eu1.hscollectedforms.net
  - js-eu1.hs-analytics.net
  - js-eu1.hs-banner.com
  - js-eu1.hscollectedforms.net
  - js-eu1.hs-scripts.com
  - js-eu1.usemessages.com
  - static.hsappstatic.net

#### Business Intelligence MongoDB Charts

We're using MongoDB Charts for our business intelligence portal. Allowlisting is required when bi.samedis.care is being used.
These domains are used by them (not documented by them, may change):
- charts.mongodb.com
- compass-maps.mongodb.com
- us-east-1.aws.data.mongodb-api.com

#### Business Intelligence PowerBI

Some custom reports use PowerBI. Allowlisting is probably not needed (unless you use one of them).

These domains are used by them (not documented by them, may change):
- app.powerbi.com
- appsource.powerbi.com
- content.powerapps.com
- pbipweu2-westeurope.pbidedicated.windows.net
- pbivisuals.powerbi.com
