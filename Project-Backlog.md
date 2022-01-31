# Architecture Recommendations

## Authn/Authz

Thinking if we use the BC Online api's for auth (keycloak) we may  be able to
recycle existing users that exist in the system.  Means that users   would
continue to use existing credentials to log into new system.

## Payment
Needs investigation but suspect that BC Online payment api is likely the best
way to proceed as based on initial evaluation it most closely matches existing
payment flow.

* the following is a link to the BC Online api services:
https://github.com/bcgov/entity/blob/master/docs/relationships/partner_onboarding.md

*note: regardless how we handle payment, we want to abstract the implementation*
         *allowing us to easily switch to a different payment api*

# Questions

## BC Online API
Contact for BC Online's new api is Jyoti.Kumar@gov.bc.ca.  Likely the best starting
place for questions.  The following is a link to BC Online api based docs:
https://github.com/bcgov/entity/blob/master/docs/relationships/partner_onboarding.md

* authn/authz - Will existing users in the BC Online mainframe based app be ported
to keycloak, meaning that they would be able to log into the new application using
their existing credentials.

* Is there a cost related to using the BC Online api?

## Contaminated Sites Staff

* Currently it looks like the BC Online application provides the following
searches listed below.  Are they all still relevant. Do they all need to be
duplicated?

  * by registry number (Land Titles PID, Crown Lands PIN, or Crown Lands File).
  * by the site’s ID number.
  * by the site’s address.
  * by geographic area (a specific area centred around a point of latitude and longitude
or around a postal code).

* Can someone from Contaminated Sites section act as a reviewer to ensure the
work we are doing is on track, and going to be suitable to replace the BC Online
functionality.

# Pre Code with us Architecture work

## Billing
Need to figure out how we we want this to work, and provide direction to developer.
Currently leaning towards using the payment api provided by BC Online services

# Code With Us Deliverables

## User Interface

In summary we are trying to provide the following functionality:
https://www.bconline.gov.bc.ca/pdf/site_reg.pdf

excerpt from the pdf above:

```
There are four ways to search for sites on the Site Registry:
• by registry number (Land Titles PID, Crown Lands PIN, or Crown Lands File).
• by the site’s ID number.
• by the site’s address.
• by geographic area (a specific area centred around a point of latitude and longitude
or around a postal code).
```

## API Augementation
An API built using python/fastapi has been created that provides an end point
which provides the data required to assemble a detailed report for PIN/PID.

Create new PIN PID end point that returns the following reports:
* Overview report - Pin / PID
* Profile History Report

New end points that can provide Details/Overview/Profile History reports for a
given:
* site ID
* site Address
* geographic area

The api currently does not have any security builtin.  Access to data through the
api should include authentication.

### Authentication
API currently is not secured.  For access to API should authenticate users.


