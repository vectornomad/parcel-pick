# Parcel Pick

[Try the demo](https://vectornomad.github.io/parcel-pick/) · Independent implementation by Taahirah Denmark

[Pango’s public homepage](https://pango.ai/) describes comparing shipping services, selecting the cheapest one that meets a promise, and booking a label. This prototype isolates that decision so a reviewer can see why a cheaper quote loses.

## Try it

Leave Wednesday selected. Drift misses the deadline, so Relay wins at $8.40 and saves $1.35 over Summit. Change to Thursday for Drift ($6.20), Tuesday for Bolt ($14.90), or today to see booking blocked. Book a mock label and reset to repeat.

## Assumptions

- A single domestic parcel ships Monday, June 8, 2026. All four carriers, prices, dates and order details are fictional. Dates are inclusive and quotes include all fees.
- Filter by arrival, then minimize integer cents. Earlier arrival breaks a price tie. This deterministic rule is my interpretation, with no access to Pango internals.
- Booking creates a browser-only confirmation with a sample reference. Refresh clears it. No API, payment, customer data, valid postage or AI model is involved.

## What I would build next

1. Normalize sandbox carrier responses and test time zones, cutoff times, holidays, expired quotes and partial outages.
2. Revalidate price and delivery before purchase. Require approval for changes. Persist a unique booking key per order and reconcile uncertain responses before retrying to prevent duplicate charges.
3. Compare promised and actual arrivals by route. Track late deliveries alongside savings to catch unreliable low-cost services.

## Run locally

Open index.html directly in a browser. No dependencies or build step.
