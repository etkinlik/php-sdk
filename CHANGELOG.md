## 2.2.1

- OpenAPI 2.2.1.
- From 25 January 2027, event `phone` and `email` are also null once 30 days have passed since the event ended. Documentation only; fields are unchanged.

## 2.2.0

- OpenAPI 2.2.0.
- **Type change:** `lat` and `lng` are nullable in the Venue model.
- Venue `lat` and `lng` are null when the real location is not known. Placeholder coordinates such as `0,0` or a city's general point are no longer returned.
- Venue `status` `1` now means the venue is published on etkinlik.io. Venues are published by automatic checks instead of manual approval.

## 2.1.0

- OpenAPI 2.1.0.
- **Breaking for code that reads them:** the deprecated `start`, `end` and `venue` fields are removed from the Event model. Use `start_r001` and `end_r001` with `timezone`, and `venue_type` with `venue_data`.
- API responses are unchanged: the legacy fields are still returned, so apps on earlier SDK versions keep working.
- `end_r001` is null when the end time is unknown. The legacy `end` field was `start` plus 2 hours in that case, not a real end time.

## 2.0.16

- OpenAPI 2.0.16: `GET /events`: `take` is no longer capped at 100 in the schema, so the SDK accepts larger values for a one-time initial import. Up to 100 per request stays the recommendation, and larger values are not guaranteed. `GET /venues` still returns at most 100.

## 2.0.15

- OpenAPI 2.0.15: `modified_at` is also set when an event becomes available in the API after its approval, so integrations following `sort_by=updated` do not miss it. Documentation only; fields are unchanged.

## 2.0.14

- OpenAPI 2.0.14: Event resource adds `event_status` (`SCHEDULED`, `CANCELED` or `POSTPONED`). Canceled and postponed events stay in `GET /events` until their start time passes, so integrations following `sort_by=updated` learn of the cancellation. Existing fields are unchanged.

## 2.0.13

- OpenAPI 2.0.13: impression endpoint documents `user_agent` and `ip` as required fields, defines an impression as an event detail page opening, and notes silent bot filtering, 30-minute deduplication, and privacy/cookie handling.

## 2.0.12

- Regenerated from OpenAPI 2.0.12; new release tag (`v2.0.11` is immutable on GitHub after first publish).
- Event resource: added `modified_at` (UTC ISO8601). `GET /events` supports `sort_by=updated`.

## 2.0.11

- OpenAPI 2.0.11; Packagist tag may be missing or stale if CI could not re-tag `v2.0.11` — use **2.0.12**.

## 2.0.10

- Regenerated from OpenAPI 2.0.10.
- OpenAPI schemas: `required` arrays added for response models (Event, Venue, pagination, errors, etc.). Nullable optional fields marked explicitly. Wire format unchanged.

## 2.0.9

- Regenerated from OpenAPI 2.0.9.
- Event resource: `start`, `end`, and `venue` marked **deprecated** in the API contract. Fields remain in JSON responses for backward compatibility.
- New integrations: use `start_r001`, `end_r001`, `timezone`, and `venue_type` / `venue_data` instead.

## 2.0.8

- Regenerated from OpenAPI 2.0.8. API surface unchanged from 2.0.7.
- New release tag; same immutable-version policy as 2.0.6 → 2.0.7.

## 2.0.7

- Regenerated from OpenAPI 2.0.7. API surface unchanged from 2.0.6; use v2.0.7 on Packagist (v2.0.6 could not be re-tagged after publish).
- See 2.0.6 release notes below for event time field changes.

## 2.0.6

- Regenerated from OpenAPI 2.0.6.
- Event resource: added `start_r001` and `end_r001` (UTC instants, ISO8601) and `timezone` (IANA, always present).
- `end_r001` is nullable when the event has no scheduled end time.
- Legacy fields `start` and `end` are unchanged for existing integrations (local wall-clock with offset). `end` remains always present; when `end_r001` is null, `end` is local `start` plus 2 hours.
- New integrations should use `start_r001`, `end_r001`, and `timezone` for time handling.

## 2.0.5

- Initial release of the Etkinlik.io V2 API PHP client (Guzzle). Packagist: `etkinlik/php-sdk`. Regenerated from OpenAPI 2.0.5.
- Requires PHP ^8.1.
