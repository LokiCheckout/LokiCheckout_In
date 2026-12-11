# Replace incorrect pl_PL translation with hi_IN

- Date: 2026-12-11
- Status: Accepted

## Context
The file `i18n/pl_PL.csv` contained Dutch translations of the strings "Street Name", "Housenumber" and "Addition". None of these strings are used by this module, and the translations were not Polish. The field labels that this module actually sets for Indian addresses had no translation at all.

## Decision
Remove `i18n/pl_PL.csv` and add `i18n/hi_IN.csv` with Hindi translations of the field labels set in `view/frontend/layout/loki_checkout_billing_address_country_in.xml` and `view/frontend/layout/loki_checkout_shipping_address_country_in.xml`. Hindi fits the target market of this module, Polish does not.

## Consequences
- Backward compatibility: none. The removed strings were not used by this module.
- Templates and layout: unchanged.
- Configuration, DB schema, DI, events, API: unchanged.
- Behavior: stores using the `hi_IN` locale show Hindi labels for the Indian address fields.

## Upgrade notes
Stores that relied on the Polish file for the Dutch strings should define these translations in their own theme or language pack.
