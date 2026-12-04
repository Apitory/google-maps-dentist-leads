# How to get Google Maps leads for dental practices via API

You need a list of dental practices — in one city, or across a whole region — with a working public email or phone for each one. This guide shows the manual route, where it grinds, and the automated route.

## The manual way, and its friction

Google Maps is built for looking at one practice at a time. Building a list by hand means:

- Running searches term by term ("dentist", "dental clinic", "orthodontist"…), then opening every result card one by one to copy the name, address, phone, and website.
- Then visiting each practice's own website separately to hunt for the contact page — because the email address usually is not on Maps at all.
- Then deduplicating by hand when the same practice shows up under several searches.

An afternoon of clicking gets you a few dozen rows, with gaps.

## The Actor way

The [Google Maps Dentist Leads](https://apify.com/apitory/google-maps-dentist-leads) Actor on Apify is the Google Maps Business Contact Extractor engine, prefilled for dentistry: the search box comes with a **five-term dental pack** already in it (the documented example targets Berlin) and a 200-place cap, so a first run is "point the terms at your city and go". Like the parent Actor, it does both phases in one run — it searches Google Maps for your terms and returns one structured record per practice (name, category, address, phone, website, rating, review count), then visits each practice's own website (homepage plus likely contact pages) to extract the **public** contact details it publishes: emails, phone numbers, and social profile links. Places are deduplicated by Google place ID across all your search terms before anything is charged.

Quickstart input (Console or Apify API, same JSON) — edit the prefilled terms to your city:

```json
{
  "searchTerms": ["dentist in Berlin"],
  "maxPlaces": 200
}
```

Contact extraction is on by default; turn `extractContacts` off for place data only. Anywhere Google Maps has listings works — set `proxyCountry` to the search's country for the most consistent results.

## Sample output

The engine and the output schema are identical to the parent Actor, so the full record in [`sample-output.json`](sample-output.json) is a real record from a run of that engine (contact values redacted in this public sample; real runs return them in full):

```json
{
  "name": "Baldoria Madrid",
  "category": "Restaurante italiano",
  "address": "C. de José Ortega y Gasset, 100, Salamanca, 28006 Madrid",
  "website": "https://baldoriamadrid.com/",
  "rating": 4.8,
  "reviewsCount": 28976,
  "contactFound": true
}
```

In this variant's pre-publish smoke test — 15 dental practices — **93% produced a public contact and 87% a public email**. Hit rates vary by niche and country; some regions publish far fewer contacts.

## What people use it for

- **Agency lead generation** — dental practices in a city or region, with a working public email or phone, ready for a CRM or sequencer — including the ones whose websites and listings you could improve.
- **Supplier and service outreach** — a complete list of practices in a territory instead of a bought directory that went stale last year.
- **Local market research** — who practices in an area, how they are rated, and how they can be contacted.
- **List enrichment** — start from Maps searches instead of stale directories, so contacts are the ones practices publish today.

## Pricing

Pay per event, in two tiers — the same pricing as the parent Actor:

| Event | Price | When it is charged |
|---|---|---|
| Actor start | $0.00005 per GB of memory | Once, when the run starts |
| Place scraped | $0.004 / place | For every place record in the dataset |
| Lead scraped | $0.10 / lead | **Only** when the business's website yields at least one public email or phone |

No contact found → no lead charge. No website → no lead charge. You never pay the premium for an empty record, and duplicates are never charged.

## Run it

**[Google Maps Dentist Leads — Apify Store](https://apify.com/apitory/google-maps-dentist-leads)**

Public data only: the Actor collects contact details that businesses publish on Google Maps and on their own websites. Two honest limits from the listing: website fetching is plain HTTP, so a minority of sites that block datacenter IPs or hide contacts behind JavaScript come back with empty contact arrays (and are not charged as leads); and phone numbers found in page text rather than `tel:` links can include false positives — treat text-only numbers as unverified. Support: support@apitory.com.

---

## More from Apitory

Same family, different cut:

- [Google Maps Contacts & Leads](https://github.com/Apitory/google-maps-contacts) — run it on Apify: https://apify.com/apitory/google-maps-contacts
- [Google Maps Home Services Leads](https://github.com/Apitory/google-maps-home-services-leads) — run it on Apify: https://apify.com/apitory/google-maps-home-services-leads
- [Google Maps Real Estate Leads](https://github.com/Apitory/google-maps-real-estate-leads) — run it on Apify: https://apify.com/apitory/google-maps-real-estate-leads

- [Google Maps Restaurant & Hospitality Leads](https://github.com/Apitory/google-maps-restaurant-leads) — run it on Apify: https://apify.com/apitory/google-maps-restaurant-leads

- [Google Maps Law Firm Leads](https://github.com/Apitory/google-maps-law-firm-leads) — run it on Apify: https://apify.com/apitory/google-maps-law-firm-leads
- [Google Maps Coffee Shop Leads](https://github.com/Apitory/google-maps-coffee-shop-leads) — run it on Apify: https://apify.com/apitory/google-maps-coffee-shop-leads

- [Google Maps Gym Leads](https://github.com/Apitory/google-maps-gym-leads) — run it on Apify: https://apify.com/apitory/google-maps-gym-leads

- [Google Maps Salon Leads](https://github.com/Apitory/google-maps-salon-leads) — run it on Apify: https://apify.com/apitory/google-maps-salon-leads

- [Google Maps Auto Repair Leads](https://github.com/Apitory/google-maps-auto-repair-leads) — run it on Apify: https://apify.com/apitory/google-maps-auto-repair-leads

- [Google Maps Vet Leads](https://github.com/Apitory/google-maps-vet-leads) — run it on Apify: https://apify.com/apitory/google-maps-vet-leads

- [Google Maps Hotel Leads](https://github.com/Apitory/google-maps-hotel-leads) — run it on Apify: https://apify.com/apitory/google-maps-hotel-leads

- [Google Maps France Leads](https://github.com/Apitory/google-maps-france-leads) — run it on Apify: https://apify.com/apitory/google-maps-france-leads

- [Google Maps Italy Leads](https://github.com/Apitory/google-maps-italy-leads) — run it on Apify: https://apify.com/apitory/google-maps-italy-leads

- [Google Maps No-Website Leads](https://github.com/Apitory/google-maps-no-website-leads) — run it on Apify: https://apify.com/apitory/google-maps-no-website-leads

Full catalogue: https://apitory.com · All Actors: https://apify.com/apitory · All projects: https://github.com/Apitory
