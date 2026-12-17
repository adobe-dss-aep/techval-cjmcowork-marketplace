---
name: current-weather-card
description: "Compose a compact A2UI Canvas current-weather and five-day forecast card from live weather tools, with day and night periods and available local sunrise and sunset times."
---

# Compact weather Canvas card

Use the generic `techval_a2ui_manager_*` tools and the host's native Canvas
artifact display, not a bespoke weather renderer. This skill owns the weather
layout. Load `techval-a2ui-canvas:canvas-artifact-lifecycle` when available and
follow its validation, native display, and explicit-save requirements.

## Resolve and retrieve

1. Discover the connected MCP's `search_location`, `get_current_weather`,
   `get_n_day_forecast`,    `get_solar_times`, and `techval_a2ui_manager_capabilities`, `validate`,
   and `preview` tools. If any are unavailable, report the missing capability.
   Never assume similarly named tools on another server are equivalent.
2. Resolve a city or postal code using the exact query and a small limit.
   Clarify ambiguous matches. For supplied coordinates,
   do not invent an address or timezone; use a supported lookup if available.
3. Use the same coordinates and requested unit for `get_current_weather` and
   `get_n_day_forecast` with `days:5`. Default to metric if unspecified.
   Require a current observation and five consecutive provider calendar dates.
   Preserve actual observations, units, offsets, day/night phrases and codes.
   Never shift provider dates or fabricate a missing forecast.
4. Call `get_solar_times` for the same coordinates and the five exact provider
   forecast timestamps. For each result, display sunrise and sunset only when
   its `status` is `ok` and its returned `wallTime` and event calendar dates
   match that forecast date. Use each event's local clock and UTC offset, plus
   `timezoneId` if helpful. Missing/failed results, date mismatches, and polar
   nulls are explicitly unavailable, never estimated or copied to other dates.
   Do not equate the viewer's local timezone with the selected location.

## Compose the design

Read `techval_a2ui_manager_capabilities` first; its current schema and limits
are authoritative. Compose one flat tree with a `Column` root, a compact
current-conditions header, a `Divider`, and a `Row` containing five dated
`Column` children. Each forecast column contains, in order:

- Date and weekday from that forecast's local calendar date.
- `Day`, the day icon, a tiny sunrise line, and the day phrase.
- A horizontal `Divider`.
- `Night`, the night icon, a tiny sunset line, and the night phrase.
- High and low temperatures with the provider's units; null is unavailable.

Use provider icon codes only: 1-8, 11-26, and 29-44. For each known code use
`https://publish-p236661-e2388956.adobeaemcloud.com/content/dam/ma11126/weather/{code}-s.svg`
with the period phrase as alt text. Unknown or absent codes are explicit
`Icon unavailable` text, not inferred from conditions. Place the solar-time
`Text` immediately below its corresponding `Image`; use the smallest available
text token such as `2xs`. Include source attribution where supplied.

Use a 500-pixel root width only when supported by the advertised schema, and
do not use a larger width. The current schema does not expose a responsive
`max-width`, gradients, arbitrary CSS, or guaranteed white text. Use supported
tokens such as `blue-subtle` where available, and explain the visual difference
from the blue-gradient mock. Host sizing and narrow-screen layout are unverified;
do not claim a responsive 500px cap or an exact visual match without observing it.
Do not add unsupported styling, actions, bindings, or guessed component properties.

## Validate and display

1. Pass `{design}` to `techval_a2ui_manager_validate`; correct reported schema
   issues without changing weather facts. Use the normalized design in
   `techval_a2ui_manager_preview`. Check `valid`, not only transport success.
2. Follow `nativeDisplay` instructions and the host's `visual-artifacts` skill.
   Do not bypass blocked catalog metadata. Coworker's `add_artifact` creates an
   artifact retained in chat history, separately from an MCP database save;
   disclose that distinction. Preserve the native ID for `update_artifact`
   when revising. Resource emission and submission do not prove visible layout
   or loaded icons; report observed and unverified outcomes separately.
3. Do not save a database snapshot without an explicit request and confirmation
   of the exact design. Do not invoke provider actions or schedule refresh.
   Missing data must remain visibly unavailable.

Examples: `/techval-weather:current-weather-card Denver` or
`/techval-weather:current-weather-card 90204` with an optional unit preference.
