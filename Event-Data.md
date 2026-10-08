# Event Data & Fetching

## Transition to Real Events
The application has transitioned from static mock data to fetching real events. 
* **External Provider:** All live event data is sourced via the Ticketmaster API.

## Caching Mechanism
To optimize performance and reduce redundant API calls to Ticketmaster, the application implements a caching mechanism using `localStorage`. Fetched event data is stored locally, allowing the app to load events quickly on subsequent visits while managing data freshness.