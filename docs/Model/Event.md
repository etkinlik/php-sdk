# Event

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Event ID. |
**name** | **string** | Event name. |
**slug** | **string** | Event slug. |
**url** | **string** | Event page on Etkinlik.io. Includes &#x60;publisher_code&#x60; for the authenticated publisher so the page can remember that publisher for 30 days. This value is the publisher code, not the API token. |
**content** | **string** | Event HTML content with detailed information. |
**start_r001** | **\DateTime** | Event start instant in UTC (ISO8601). Use with &#x60;timezone&#x60; to show local time.  Responses may also contain an undocumented legacy &#x60;start&#x60; field, kept for existing integrations. Do not use it; use &#x60;start_r001&#x60; with &#x60;timezone&#x60;. |
**end_r001** | **\DateTime** | Actual scheduled end instant in UTC (ISO8601) when available; null when the end time is unknown.  Responses may also contain an undocumented legacy &#x60;end&#x60; field, kept for existing integrations. Do not use it: when the end time is unknown, it is not a real end time but &#x60;start&#x60; plus 2 hours. | [optional]
**modified_at** | **\DateTime** | Last content or source-data update instant in UTC (ISO8601). Also set when an event becomes available in this API after its approval. Use with &#x60;sort_by&#x3D;updated&#x60; to list recently changed events. |
**event_status** | **string** | Whether the event itself is going ahead. &#x60;SCHEDULED&#x60;: it takes place as planned (this includes events whose tickets are sold out or sold only elsewhere; ticket sales are not part of this field). &#x60;CANCELED&#x60;: the event will not take place; its page stays available, but there is no ticket link to follow and no countdown. &#x60;POSTPONED&#x60;: the event has been postponed and the date shown may no longer apply. A canceled or postponed event stays in the list until its start time passes, so integrations that follow &#x60;sort_by&#x3D;updated&#x60; learn of the change there. Unknown future values must be treated as &#x60;SCHEDULED&#x60;. |
**timezone** | **string** | IANA timezone identifier for the event (e.g. &#x60;Europe/Istanbul&#x60;). Always present and valid. Use with &#x60;start_r001&#x60; / &#x60;end_r001&#x60; for display in local wall-clock time. |
**is_free** | **bool** | &#x60;true&#x60; if the event is free, otherwise &#x60;false&#x60;. |
**poster_url** | **string** | Event poster image URL. |
**ticket_url** | **string** | Direct ticket URL. Includes &#x60;publisher_code&#x60; (not the API token). When a ticket partner URL is missing, the redirect falls back to the event page. |
**phone** | **string** | Contact phone for the event; null when not set. From 25 January 2027 also null once 30 days have passed since the event ended. | [optional]
**email** | **string** | Contact email for the event; null when not set. From 25 January 2027 also null once 30 days have passed since the event ended. | [optional]
**facebook_url** | **string** | Facebook profile or page for the event; null when not set. | [optional]
**twitter_url** | **string** | Twitter handle or URL for the event; null when not set. | [optional]
**hashtag** | **string** | Hashtag for the event; null when not set. | [optional]
**web_url** | **string** | Website URL for the event; null when not set. | [optional]
**live_url** | **string** | Live stream URL for the event; null when not set. | [optional]
**android_url** | **string** | Android app URL for the event; null when not set. | [optional]
**ios_url** | **string** | iOS app URL for the event; null when not set. | [optional]
**format** | [**\EtkinlikIo\Api\Model\Format**](Format.md) |  |
**category** | [**\EtkinlikIo\Api\Model\Category**](Category.md) |  |
**venue_type** | **string** | Venue type. - VENUE: Registered venue (&#x60;venue_data&#x60; is a Venue object) - ONLINE: Online event (&#x60;venue_data&#x60; is null) - MANUAL: Manually entered venue (&#x60;venue_data&#x60; is a VenueManual object)  Responses may also contain an undocumented legacy &#x60;venue&#x60; field, kept for existing integrations. Do not use it; use &#x60;venue_type&#x60; with &#x60;venue_data&#x60;. |
**venue_data** | [**\EtkinlikIo\Api\Model\EventVenueData**](EventVenueData.md) |  | [optional]
**tags** | [**\EtkinlikIo\Api\Model\Tag[]**](Tag.md) | Tags associated with the event. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
