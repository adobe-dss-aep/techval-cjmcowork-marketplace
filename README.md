# techval-cjmcowork-marketplace

Claude Code plugin marketplace for skills supporting the sibling
`techval-cjmcowork-mcp` project.

Two plugins provide seven workflow skills covering 18 MCP tools:

- `techval-forms`: all five skills from the former `cjmcowork` plugin, including
  identity diagnostics and Adobe reads alongside the form workflows.
- `techval-weather`: weather discovery across five Azure Maps tools, plus a
  current-weather/five-day forecast card using weather and forms tools together.

Neither plugin configures an MCP connection, runs the MCP server, or grants
access to Adobe or Azure Maps services. Connect the approved MCP separately
using your host's credential provider; never put tokens or keys in chat.

## Structure

```text
.claude-plugin/
  marketplace.json
plugins/
  techval-forms/
    .claude-plugin/
      plugin.json
    skills/
      identity-diagnostics/SKILL.md
      form-design-lifecycle/SKILL.md
      adobe-read-discovery/SKILL.md
      campaign-request-intake/SKILL.md
      native-form-test/SKILL.md
  techval-weather/
    .claude-plugin/
      plugin.json
    skills/
      weather-discovery/SKILL.md
      current-weather-card/SKILL.md
```

Skills belong in `plugins/<plugin-name>/skills/<skill-name>/SKILL.md`,
outside the plugin's `.claude-plugin` directory.

## Validate

With Claude Code installed, run from this repository in PowerShell:

```powershell
claude plugin validate .
claude plugin validate '.\plugins\techval-forms'
claude plugin validate '.\plugins\techval-weather'
```

## Install from GitHub

In an interactive Claude Code session:

```text
/plugin marketplace add adobe-dss-aep/techval-cjmcowork-marketplace
/plugin install techval-forms@techval-cjmcowork-marketplace
/plugin install techval-weather@techval-cjmcowork-marketplace
```

For a private repository, authenticate with GitHub through your approved local
credential provider before installation. Restart Claude Code afterward.

## Try locally

In an interactive Claude Code session, add this local marketplace and install
its plugin:

```text
/plugin marketplace add "C:\Users\phjohnso\OneDrive - Adobe\azfiles\vscode\techval-cjmcowork-marketplace"
/plugin install techval-forms@techval-cjmcowork-marketplace
/plugin install techval-weather@techval-cjmcowork-marketplace
```

Restart Claude Code after installation. For local development without installing
the marketplace, launch the following from this repository:

```powershell
claude --plugin-dir '.\plugins\techval-forms' --plugin-dir '.\plugins\techval-weather'
```

These instructions target Claude Code; compatibility with other Claude hosts
must be verified separately, especially interactive forms.

### Migrating from cjmcowork

The old plugin name is no longer published in this marketplace. Refresh the
marketplace, uninstall the old plugin, then install the renamed plugin:

```text
/plugin marketplace update techval-cjmcowork-marketplace
/plugin uninstall cjmcowork@techval-cjmcowork-marketplace
/plugin install techval-forms@techval-cjmcowork-marketplace
```

Use the same installation scope as before, and restart Claude Code afterward.
Existing `/cjmcowork:<skill-name>` invocations become
`/techval-forms:<skill-name>`; skill names and existing tool workflows are
unchanged. Saved form designs belong to the MCP's creator-private storage, not
the plugin name; renaming the plugin does not migrate or modify stored designs.

Marketplace source:
[adobe-dss-aep/techval-cjmcowork-marketplace](https://github.com/adobe-dss-aep/techval-cjmcowork-marketplace).
The local sibling MCP source is:

```text
C:\Users\phjohnso\OneDrive - Adobe\azfiles\vscode\techval-cjmcowork-mcp
```

## Skills and tool coverage

Invoke a forms skill with `/techval-forms:<skill-name>` or a weather skill with
`/techval-weather:<skill-name>`. All except the experimental test can also be
selected automatically from their descriptions.

| Skill | MCP tools | Boundary |
| --- | --- | --- |
| [identity-diagnostics](plugins/techval-forms/skills/identity-diagnostics/SKILL.md) | `mcp_readme_info`, `coworker_identity` | Connectivity and token identity are not proof of AJO authorization. |
| [form-design-lifecycle](plugins/techval-forms/skills/form-design-lifecycle/SKILL.md) | `techval_form_manager_capabilities`, `techval_form_manager_validate`, `techval_form_manager_preview`, `techval_form_manager_preview_weather`, `techval_form_manager_save`, `techval_form_manager_get`, `techval_form_manager_list` | Form construction/rendering, including weather displays; explicit confirmation before saves, no answer or upload persistence. |
| [adobe-read-discovery](plugins/techval-forms/skills/adobe-read-discovery/SKILL.md) | `list_ajo_channel_configurations`, `list_aep_unified_tags` | Approved read-only OBO access; first page only. |
| [campaign-request-intake](plugins/techval-forms/skills/campaign-request-intake/SKILL.md) | `show_ajo_campaign_form` | Request intake only, not campaign creation. |
| [native-form-test](plugins/techval-forms/skills/native-form-test/SKILL.md) | `show_native_form_test` | Manual invocation only; synthetic, echo-only experiment. |
| [weather-discovery](plugins/techval-weather/skills/weather-discovery/SKILL.md) | `search_location`, `get_current_weather`, `get_historical_weather_actuals`, `get_n_day_forecast`, `get_region_weather` | Subscription-backed reads; provider units/dates, regional sampling limitations, and partial failures preserved. |
| [current-weather-card](plugins/techval-weather/skills/current-weather-card/SKILL.md) | `search_location`, `get_current_weather`, `get_n_day_forecast`, `techval_form_manager_capabilities`, `techval_form_manager_validate`, `techval_form_manager_preview_weather` | One location, current conditions and five forecast days; colored provider-code icons, preview only, no save. |

### Single-location weather card

```text
/techval-weather:current-weather-card Denver
/techval-weather:current-weather-card 90204
```

The weather skill resolves the supplied city or ZIP and retrieves current
conditions and exactly five forecast days. The forms workflow builds the
populated `weather_card` design, validates it, and renders it using
`techval_form_manager_preview_weather`. Weather tools supply data only; they
never need a card schema or display support. The MCP Apps resource is
`ui://techval-cjm/weather-card.html`; the older native form preview is not the
weather renderer.
It preserves returned dates, units, and day/night icon codes. Colored icons use
the approved asset pattern:

```text
https://publish-p236661-e2388956.adobeaemcloud.com/content/dam/ma11126/weather/{code}-s.svg
```

This requires the card-capable MCP update and an MCP Apps-capable host.
Installing this marketplace alone does not update the server. Missing icon
codes, failed images, unsupported rendering, and unavailable weather data must
be reported explicitly. A preview is not a saved form or proof of rendering.
Installing `techval-forms` is not required for this skill: the forms tools come
from the connected MCP, not from the other plugin. When installed, its
`form-design-lifecycle` skill owns the weather-display branch; otherwise the
weather skill contains the equivalent forms-tool procedure.

### Diagnosing a missing display

Check the layer that failed rather than attributing every display problem to
the weather API:

1. Call `techval_form_manager_capabilities`. Its actual field types/schema must
   include `weather_card`.
2. Confirm discovery includes `techval_form_manager_preview_weather`. Both this
   tool and its schema support are part of the forms MCP update, registered
   with `FORM_MANAGER_ENABLED=true`.
3. If either is missing, the connected forms server needs that update (or a
   discovery refresh after deployment). Publishing/installing this marketplace
   does not commit, build, deploy, or enable the separate MCP application.
4. If form validation and weather preview succeed, check host MCP Apps resource
   rendering. Diagnose blocked icon assets separately from form rendering.

The local source tree having the renderer is not evidence that the connected
deployment includes it. Do not claim deployment success without verifying the
deployed version and live tool discovery.

### Availability

- Identity and README diagnostics are always registered but still pass through
  the server's authentication policy.
- Form-manager tools require `FORM_MANAGER_ENABLED=true`; saved designs also
  require configured storage and remain private to the validated creator.
- Adobe reads are independently gated by `AJO_READ_ENABLED` and
  `AEP_UNIFIED_TAGS_READ_ENABLED`.
- Both campaign/UI tools require `AJO_CAMPAIGN_FORM_ENABLED=true`.
- All five weather/location tools require `AZURE_MAPS_ENABLED=true`, IMS,
  enabled access policy, and a managed Azure Maps key file. Keys stay on the
  server; callers do not supply them. This is not IMS OBO.

Skills do not turn on these flags. They discover the current tool schemas and
stop with an explicit explanation if a capability is unavailable. Tool names
in the skills are server-local; the connected host may qualify them differently.
No tool in this MCP creates, publishes, activates, or sends an AJO campaign.

### Acceptance checks with an approved connected host

Manifest validation does not exercise live authentication, storage, or UI:

1. Invoke identity diagnostics for connectivity only; expect the README
   diagnostic, not a claim of authenticated downstream access.
2. Ask for a form preview without saving; expect capability discovery, validation,
   and preview, with no save call. Confirm a subsequent save explicitly and
   verify its returned design ID/revision. A revision conflict must not overwrite
   another edit; an uncertain save must reconcile the original ID.
3. Request tags with missing business context; expect clarification, not guessed
   IDs. Request more than the first page; expect an explicit tool limitation.
4. Open campaign intake in an unsupported host; expect an unsupported-rendering
   report, not a created campaign or submitted request.
5. Invoke `/techval-forms:native-form-test` explicitly; expect only the experiment
   tool, synthetic input, and an echo of actual submitted answers, if supported.
6. With any optional tool disabled, expect an unavailable-capability explanation
   and no configuration changes or substitute success claims.
7. Invoke `/techval-weather:weather-discovery` for an ambiguous city; expect
   clarification of geocoding candidates, not guessed coordinates. A historical
   range over 31 days or forecast over 45 days must not be silently truncated.
8. Request regional weather with partial sample failures; expect an explicit
   partial result with reporting counts, not a complete regional average or
   a wet-sample percentage described as a regional rain probability.
9. Request a forecast needing unavailable S1 access; expect the actual error,
   not a silently shortened forecast. Preserve returned units, timestamps,
   attribution, and missing values.
10. Request a weather card for Denver or ZIP `90204`; expect one resolved
    location, current conditions and five dated forecast entries, and the forms
    capability/validation/weather-preview sequence without a save. Clarify ambiguous or
    unmatched locations rather than replacing the ZIP.
11. Confirm the supported host displays colored current/day/night icons for
    returned codes. Missing/unknown codes or blocked images must retain condition
    text and disclose icon unavailability, not invent codes or show emoji.
12. With an older form schema or a host lacking MCP Apps support, expect an
    explicit capability/rendering limitation rather than an invalid form design
    or a claimed successful card.
13. With data-only weather tools and working forms card capabilities, expect
    the forms workflow to validate/render the populated display, not a refusal
    demanding card support from the weather API. Require an actual forms
    capability call before reporting a missing form field type.

## References

- [Claude Code marketplaces](https://code.claude.com/docs/en/plugin-marketplaces)
- [Claude Code plugin manifest](https://code.claude.com/docs/en/plugins-reference)
