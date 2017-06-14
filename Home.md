# The Quarky solution architecture and components

## Quarky Mobile App
* Ionic Framework v1
* iOS and Android phones and tablets

**Cordova Plugins:**
* Standard: device, console, whitelist etc...
* inappbrowser: used by Ionic and Auth0
* geolocation: used with Places, Analytics, Push
* Social sharing; used with Articles and Places
* Google analytics: app instrumented to capture usage metrics
* Pushwoosh: used to receive push notifications

## Quarky public website: [https://quarkyapp.com/](https://quarkyapp.com/)
Wordpress theme hosted on godaddy
Quarky dashboard for authors
* secured access, integrated with Auth0
* Enables authors to create articles and associated media
* Exposes a REST API for access to data

## q-api website for authors: https://q-api.mybluemix.net
* Auth0 secured site to manage Places and Taxonomy data 
* Angular UI Bootstrap
* Uses our backend REST API, q-api to manage the data

## Cloud hosted REST APIs
* q-api backend: is custom REST API using loopback (node.js) hosted on ibm bluemix (Cloud Foundry) with a postgres database with GIS hosted on compose.io
* Wordpress REST API: provides API access to Articles

## Cloud Services

1. Authentication: Auth0 is our user store and auth services including social identity
1. Geolocation: Google Geolocation data and lookup services 
1. Places: Google Places information services 
1. Analytics: Google Analytics data on app usage and user behavior
1. Mobile Push: Pushwoosh used to send iOS and Android push notifications
1. Workflow automation: Zapier used to implement workflows:

### Automated Workflows (using Zapier)
1. New Published Articles -> send push notification to all users
1. New Published Articles -> publish a post on our Facebook page
1. Every Monday -> Send email to stakeholders with data from Google Analytics

