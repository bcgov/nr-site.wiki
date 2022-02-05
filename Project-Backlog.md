# Summary of Work to be completed

The work being summarized here is about re-creating the functionality that is currently being delivered by [bconline](https://www.bconline.gov.bc.ca/).  The url below links to a document that describes what the existing application does:
[https://www.bconline.gov.bc.ca/].  The next sections attempt to break the problem up into the features that the current application delivers.

Existing app docs (https://www.bconline.gov.bc.ca/pdf/site_reg.pdf)

## Login

* user can login to the application, and authenticates using the BC Online keycloak.
* user has the option of creating a new user that will pay for products by credit card using bconline api that links to paybc.
* is an existing BC Online user and has the option of linking previous BC online account with the new account they are creating.
* messaging informing the user that existing funds will eventually be transferred

## Site Search

User can query for site information by providing the following information:
* Crown Lands PIN ($26)
* Crown Lands PID ($26)
* Crown Lands File Number ($26)
* Site ID ($11)
* Site Address ($51)
* Geographic Coordinates ($51)

This view of should also itemize the costs associated with selecting each option.

All the above queries will return a list of potential sites.  The list shows the following information:
* site id
* site status (is it pending)
* date the site was last updated
* city / town / village /municipality that the site is located in

## Site Selection

user will select site from previous step and identify what type of report they would like:
* synopsis
* detailed

## Billing / Payment

Unlike shopping cart based apps, it appears (needs confirmation) that simply doing a search results in a cost regardless of whether it turns up any data.  This should be verified.  Based on docs it looks like the following actions will trigger calls to the payment api.

* Site search using PIN/PID/Crown lands File/Site id/address search/area search
* From site search selecting a detailed or synposis product.

*Need to determine whether charges are cumulative.  For example if someone does a site id search and then selects a site for a detailed report are they billed for the search AND the detailed report*


* [link to existing app](https://www.bconline.gov.bc.ca/)
* [link to site registry help doc](https://www.bconline.gov.bc.ca/pdf/site_reg.pdf)


# Related Information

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




