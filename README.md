# techval-cjmcowork-marketplace

Claude Code plugin marketplace for skills supporting the sibling
`techval-cjmcowork-mcp` project.

Four plugins provide workflow skills for forms, weather, merged Canvas A2UI
artifacts, and experimental catalog exploration:

- `techval-forms`: the five skills from the former `cjmcowork` plugin, including
  identity diagnostics and Adobe reads, plus PostEvent inbound-channel submission.
- `techval-weather`: weather discovery across five Azure Maps tools, plus a
  skill-authored A2UI Canvas weather cards.
- `techval-a2ui-canvas`: six artifact-manager tools for display-only Canvas
  designs, styled product cards with optional generated-image samples, validation,
  preview, and explicitly confirmed creator-private saves.
- `techval-canvas-explorer`: nine independent explorer tools for component and
  function schema discovery, validation, and native Coworker actionless previews
  using the extended preview-safe subset, plus AJO CJA reporting-dashboard cards through
  Coworker's existing CJA connector and its AJO-enabled org/sandbox data view.
  Explicitly confirmed creator-private MongoDB snapshots support synthetic
  designs and bounded native chart cards; preview never auto-saves.

No plugin configures an MCP connection, runs the MCP server, or grants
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
      postevent-inbound-channels/SKILL.md
      postevent-inbound-channels/references/form.json
  techval-weather/
    .claude-plugin/
      plugin.json
    skills/
      weather-discovery/SKILL.md
      current-weather-card/SKILL.md
      weather-a2ui/SKILL.md
  techval-a2ui-canvas/
    .claude-plugin/
      plugin.json
    skills/
      canvas-artifact-lifecycle/SKILL.md
      product-card-generator/SKILL.md
  techval-canvas-explorer/
    .claude-plugin/
      plugin.json
    skills/
      ajo-cja-chart-cards/SKILL.md
      canvas-catalog-explorer/SKILL.md
      canvas-design-lifecycle/SKILL.md
```

Skills belong in `plugins/<plugin-name>/skills/<skill-name>/SKILL.md`,
outside the plugin's `.claude-plugin` directory.

## Validate

With Claude Code installed, run from this repository in PowerShell:

```powershell
claude plugin validate .
claude plugin validate '.\plugins\techval-forms'
claude plugin validate '.\plugins\techval-weather'
claude plugin validate '.\plugins\techval-a2ui-canvas'
claude plugin validate '.\plugins\techval-canvas-explorer'
```

## Install from GitHub

In an interactive Claude Code session:

```text
/plugin marketplace add adobe-dss-aep/techval-cjmcowork-marketplace
/plugin install techval-forms@techval-cjmcowork-marketplace
/plugin install techval-weather@techval-cjmcowork-marketplace
/plugin install techval-a2ui-canvas@techval-cjmcowork-marketplace
/plugin install techval-canvas-explorer@techval-cjmcowork-marketplace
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
/plugin install techval-a2ui-canvas@techval-cjmcowork-marketplace
/plugin install techval-canvas-explorer@techval-cjmcowork-marketplace
```

Restart Claude Code after installation. For local development without installing
the marketplace, launch the following from this repository:

```powershell
claude --plugin-dir '.\plugins\techval-forms' --plugin-dir '.\plugins\techval-weather' --plugin-dir '.\plugins\techval-a2ui-canvas' --plugin-dir '.\plugins\techval-canvas-explorer'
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

Invoke skills with `/<plugin-name>:<skill-name>`. The native-form test,
legacy weather A2UI experiment, supported product card generator, AJO CJA chart cards, and Canvas catalog explorer require manual
invocation; the other skills can be selected automatically.

| Skill | MCP tools | Boundary |
| --- | --- | --- |
| [identity-diagnostics](plugins/techval-forms/skills/identity-diagnostics/SKILL.md) | `mcp_readme_info`, `coworker_identity` | Connectivity and token identity are not proof of AJO authorization. |
| [form-design-lifecycle](plugins/techval-forms/skills/form-design-lifecycle/SKILL.md) | `techval_form_manager_capabilities`, `techval_form_manager_validate`, `techval_form_manager_preview`, `techval_form_manager_save`, `techval_form_manager_get`, `techval_form_manager_list` | Form construction and host image rendering, including weather displays; explicit confirmation before saves, no answer or upload persistence. |
| [adobe-read-discovery](plugins/techval-forms/skills/adobe-read-discovery/SKILL.md) | `list_ajo_channel_configurations`, `list_aep_unified_tags` | Approved read-only OBO access; first page only. |
| [campaign-request-intake](plugins/techval-forms/skills/campaign-request-intake/SKILL.md) | `show_ajo_campaign_form` | Request intake only, not campaign creation. |
| [native-form-test](plugins/techval-forms/skills/native-form-test/SKILL.md) | `show_native_form_test` | Manual invocation only; synthetic, echo-only experiment. |
| [postevent-inbound-channels](plugins/techval-forms/skills/postevent-inbound-channels/SKILL.md) | `techval_a2ui_explorer_get`, `techval_postevent_submit_form`, `techval_postevent_submit_events_form`, native Coworker artifact reads and `add_artifact`/`update_artifact` | Submit legacy selections or complete Events JSON after user submission and any host approval; display a Markdown summary only after confirmed save. No downstream PostEvent processing. |
| [weather-discovery](plugins/techval-weather/skills/weather-discovery/SKILL.md) | `search_location`, `get_current_weather`, `get_historical_weather_actuals`, `get_n_day_forecast`, `get_region_weather` | Subscription-backed reads; provider units/dates, regional sampling limitations, and partial failures preserved. |
| [current-weather-card](plugins/techval-weather/skills/current-weather-card/SKILL.md) | `search_location`, `get_current_weather`, `get_n_day_forecast`, `get_solar_times`, `techval_a2ui_manager_capabilities`, `techval_a2ui_manager_validate`, `techval_a2ui_manager_preview` | Skill-authored Canvas card with current conditions and five day/night forecasts. |
| [weather-a2ui](plugins/techval-weather/skills/weather-a2ui/SKILL.md) | Same as `current-weather-card` | Manual alias for the generic A2UI weather workflow. |
| [canvas-artifact-lifecycle](plugins/techval-a2ui-canvas/skills/canvas-artifact-lifecycle/SKILL.md) | `techval_a2ui_manager_capabilities`, `techval_a2ui_manager_validate`, `techval_a2ui_manager_preview`, `techval_a2ui_manager_save`, `techval_a2ui_manager_get`, `techval_a2ui_manager_list` | Display-only merged Canvas subset; confirmed creator-private snapshot persistence, optimistic revisions, no provider execution. |
| [supported product-card-generator](plugins/techval-a2ui-canvas/skills/product-card-generator/SKILL.md) | `techval_a2ui_manager_capabilities`, `techval_a2ui_manager_validate`, `techval_a2ui_manager_preview`, `techval_a2ui_manager_save`, `techval_a2ui_manager_get`, `techval_a2ui_manager_list`; optional available image-generation interface | Manual-only supported merged Canvas card styling and generated-image/test-data samples; unsaved preview, persistence only after explicit confirmation. |
| [ajo-cja-chart-cards](plugins/techval-canvas-explorer/skills/ajo-cja-chart-cards/SKILL.md) | Existing Coworker CJA connector discovery/metadata/aggregate-report tools and native `add_artifact`/`update_artifact`, discovered by schema | Manual-only dashboard-style cards with native CJA charts, report-backed KPIs and context from the verified AJO-enabled org/sandbox data view; no new MCP provider, resource mutations or project saves. |
| [canvas-catalog-explorer](plugins/techval-canvas-explorer/skills/canvas-catalog-explorer/SKILL.md) | `techval_a2ui_explorer_capabilities`, `techval_a2ui_explorer_list`, `techval_a2ui_explorer_schema`, `techval_a2ui_explorer_validate`, `techval_a2ui_explorer_preview` | Manual-only discovery/actionless preview; disabled controls, separate confirmed saves, no function execution. |
| [canvas-design-lifecycle](plugins/techval-canvas-explorer/skills/canvas-design-lifecycle/SKILL.md) | `techval_a2ui_explorer_capabilities`, `techval_a2ui_explorer_validate_saved_design`, `techval_a2ui_explorer_save`, `techval_a2ui_explorer_get`, `techval_a2ui_explorer_saved_list` | Explicitly confirmed creator-private MongoDB snapshots; synthetic or bounded native CJA cards, separate from native chat retention and A2UI manager storage. |

### PostEvent inbound-channel submission

Forms plugin `0.3.10` provides
[postevent-inbound-channels](plugins/techval-forms/skills/postevent-inbound-channels/SKILL.md).
It can be invoked explicitly or selected when Coworker receives this form's
`postevent_inbound_channels_submit` chat event:

```text
/techval-forms:postevent-inbound-channels Connect the saved PostEvent inbound channels form so Submit saves my selections, then hides the form and confirms in chat.
```

For the legacy checkbox form, the skill retrieves the existing creator-private
Explorer snapshot `ae2c5838-0d72-4264-ae85-373d6d1e8aad` when needed, binds its six enabled
checkboxes to native form state, and uses the Form's submit action to send the
current selections to Coworker. The visible handoff has an **Inbound channel
submission** heading and a fenced `json` block with two-space indentation,
instead of a compact JSON blob. The skill also accepts the earlier raw event
from forms that are already mounted. Formatting is not a save confirmation.
The button remains an accent `type:"submit"`
button; it does not hide the form or claim success on its own. Coworker then
calls the deployed `techval_postevent_submit_form` receiver with a stable
submission UUID and selected channel IDs, respecting any additional host
approval. Only a confirmed `saved:true` result permits updating that native
form to `visible:false` and replying **Your inbound channels were submitted.**

Cancellation and failed/unconfirmed writes leave the form visible. Retries
retain the same submission ID and selections; a visibility-update failure
after a successful save never triggers another write. The source design
snapshot is not overwritten, and no downstream PostEvent processing runs.
Answer data and the submit handoff may be retained in Coworker chat history.

The expanded Events form uses the supported `sendToChat` action for a Markdown
handoff containing all six channel configurations; it does not render a JSON
block. Enabled channels are displayed, while inactive sections remain in HTML
comments so the skill can reconstruct the complete version-4 JSON. These
comments are not private: message source, chat history and tool-approval UI may
expose their contents. The skill sends the JSON and an optional Markdown
summary to `techval_postevent_submit_events_form`; MongoDB stores only the JSON
submission. After confirmed persistence, the skill hides the submitted form
and renders an enabled-channel-only summary. Visible text requests 75% of the
default Markdown size using inline spans; the host controls actual rendering.
If the raw comment contents are unavailable, the skill must not save an
incomplete submission. Do not use the unsupported A2UI `event-response`
resume type.
Invoke it with:

```text
/techval-forms:postevent-inbound-channels Submit my current Events form and show a Markdown summary after saving.
```

The [reference fragment](plugins/techval-forms/skills/postevent-inbound-channels/references/form.json)
contains component bindings and an initial data model, not native tool
arguments. The skill must discover the live host schemas and load
`visual-artifacts` to mount/update it. Do not route it through the generic
Explorer's actionless preview. Local schema/package validation does not test
the live Submit-to-chat transport or write any production submissions.

### New PostEvent Events design preview

```text
/techval-forms:postevent-inbound-channels Preview the new Events card design with five-up responsive channel cards.
```

To apply the current design to an already rendered form after updating the
installed plugin:

```text
/techval-forms:postevent-inbound-channels Refresh my existing Events form from the current reference and apply the channel-specific counts, SMS/CRM patterns and Social platform selector. Update the existing artifact and verify its components.
```

The skill reads the current reference rather than reconstructing an older
template from chat history, replaces the same artifact's component tree, and
checks the update result against all nine channel-specific requirements.
Compatible answers survive; superseded SMS/CRM patterns and removed slider
answers stay in separate conversation-local prior-design state. Newly added
patterns default to 50/50 only when missing. No MongoDB snapshot is overwritten.
Updating a plugin alone does not modify a previously rendered artifact.

The [Events design](plugins/techval-forms/skills/postevent-inbound-channels/references/events-form.json)
and [preview workflow](plugins/techval-forms/skills/postevent-inbound-channels/references/events-preview.md)
add six channel cards under **Events**, up to five across at wide widths and
wrapping down with the available container width. They retain the K-card
presentation defaults: a 15px content inset, 3px borders, semantic light/dark
colors and content-sized cards. Each has a captionless top-left activation
checkbox, no image/icon, and an unbounded nonnegative integer count. Web uses
**Visit count**, Mobile app **Session Count**, and Mobile (SMS)
**Conversation count**; other channels retain **Event count**.

All **Event pattern** headings omit the clicks suffix. SMS has only
**Activation** and **Conversation**; CRM only **Call Center** and **In-Person**.
These two-pattern cards start at 50% each. Other channels keep their four
patterns at 25% each; an active card's pattern total must still be 100%.

Social has a one-row **Platforms** multiselect for **Instagram**, **Facebook**
and **Youtube**, initially empty, and neither percentage slider/readout.
CRM omits the authenticated slider/readout but retains **New Profiles**.
Other channels retain both percentage sliders/readouts. New Profiles remains
an independent 0-100% value, initially 0, not part of the pattern total.

Typography uses a 20% smaller shared Spectrum font-size base (14 to 11.2),
with native pixel rounding; layout and control hit areas are not zoomed.
The host must support a nonvisual accessible name for captionless checkboxes;
the reference schema does not expose a separate naming property.

The title is automatically generated on valid preview submission from its
UTC timestamp and retained UUID, then applied to the native artifact and
visible form title. This initial design does not write event settings or
titles to MongoDB: the deployed receiver accepts only channel selections.
Preview Submit validates and names the draft, keeps it visible and explicitly
says nothing was saved. The existing legacy checkbox save flow is unchanged.

### Merged Canvas artifacts and explorer

```text
/techval-a2ui-canvas:canvas-artifact-lifecycle Preview a synthetic status card
/techval-canvas-explorer:canvas-catalog-explorer Inspect TextField and preview a disabled synthetic example
```

The artifact skill reads the manager's exact design schema, composes the
supported `Text`, `Image`, `Row`, `Column`, and `Divider` subset, validates, and previews.
Saving requires explicit approval of the exact normalized design and configured
creator-private storage. Updates retain the artifact ID/current revision;
uncertain saves reconcile the original ID before an identical retry.

The independent explorer reads capabilities, browses components/functions,
inspects full local schemas, and validates before previewing synthetic content.
Discovery is broader than preview support: `catalogValid` alone does not imply
preview-safe `valid`. Report normalizations such as disabled controls, disabled
table export, and selection set to `none`. Functions are documentation only;
there is no function-execution tool. MongoDB snapshots use the separate
confirmed lifecycle below, not catalog list or preview.

### Canvas design MongoDB lifecycle

Explorer plugin `0.2.8` extends
[canvas-design-lifecycle](plugins/techval-canvas-explorer/skills/canvas-design-lifecycle/SKILL.md).
It requires the corresponding deployed MCP snapshot tools and configured
MongoDB; plugin installation alone does not enable storage. The existing
supported A2UI manager lifecycle remains unchanged.

```text
/techval-canvas-explorer:canvas-design-lifecycle Save this exact design after confirming its contents
/techval-canvas-explorer:canvas-design-lifecycle List my saved designs
```

For exact retention of any Canvas JSON body, discover `snapshotStorageSchema`
and use `{schemaVersion:1,kind:"canvas_snapshot",title,payload:<original JSON object>}`.
The payload is unchanged inert data: arbitrary chart types/layouts, multiple
charts, colors, hidden/shared legends, formatting calls and metadata are
preserved. No chart conversion, field stripping, function execution, URL fetch
or rendering occurs on save. Existing byte/component/structural limits and
exact-content approval still apply. Treat restored content as untrusted and
validate current host capabilities/actions/resources/reporting access separately
before requested display. Storage acceptance is not rendering authorization.
Missing `snapshotStorageSchema` requires the approved backend update, not a
lossy fallback.

Synthetic Explorer designs use their existing normalized contract. Native CJA
cards use the advertised `kind:"cja_chart_card"` snapshot schema, one static
CjaVisualization with supported inline spec/data, and caller-reported
`context:{imsOrgId,sandboxName,dataViewId,period,timezone}`. Arbitrary descriptors,
aiaViz/_resolvedData, transforms/expressions, remote data sources and actions
are unsupported in that optional bounded format; use `canvas_snapshot` for
lossless retention instead of changing the design.
Saved provenance is not proof of CJA access/AJO enablement or current data.

Show exact normalized contents, explicitly confirm MongoDB retention including
CJA rows/KPIs, then save with a fixed UUID and expected revision. Get/list
creator-private records, retain current revisions for edits, and reconcile
uncertain saves with the same ID before an exact retry. Native IDs are separate.
Restore does not query CJA or display automatically; check current context/access
before native CJA display. New report data needs an authorized connector read
and separate confirmation before overwriting a snapshot.

The MCP reuses the existing form/A2UI MongoClient and TLS/X.509 configuration
with a separate `a2ui_explorer_artifacts` collection, majority writes, bounded
operations and optimistic revisions. Configured storage/index privileges are
required; no credentials, database/owner selection or administration belongs
in skill calls. Stage with storage disabled still reports unavailable. This
feature requires a reviewed MCP Stage/production rollout plus plugin refresh.

Explorer plugin `0.2.7` follows the working supported-plugin native display
sequence while using its broader live `previewTypes`, not the manager's five
component types. The current snapshot has 114 component schemas, 93 function
entries, and 39 previewable types; query live capabilities rather than assuming
those counts. Extended means more merged Canvas components, not another catalog
ID or permission to render discovery-only types. Metrics, badges, grids, progress
indicators, plain tables, and disabled controls remain subject to their exact
schemas and existing safety normalizations.

```text
/techval-canvas-explorer:canvas-catalog-explorer Render the default synthetic extended-catalog showcase
/techval-canvas-explorer:canvas-catalog-explorer Show a synthetic dashboard with a Metric, Badge, ProgressBar, and plain TableView
```

The catalog-explorer skill includes an image-free synthetic first-preview
fixture. A requested preview continues through native submission instead of
ending at discovery, JSON, or a prose table. Browse-only requests do not create
artifacts. Real CJA charts use the separate connector-native workflow below,
not this synthetic-only MCP preview. This plugin-only
update uses the already-deployed explorer native handoff; no MCP deployment or
flag changes are needed. Refresh/update the plugin and start a new host session.
The user has confirmed the supported preview in CX Coworker; that is not proof
that every extended component renders correctly, so observe and report each
requested composition honestly.

Both optionally use `https://ns.adobe.com/genui/catalogs/canvas/v1` and embedded
`application/a2ui+json` resources with `v0.9` message arrays, not MCP Apps HTML.
Actual per-call host catalog metadata overrides caller-reported lists; missing
or incompatible support produces explicit text-only MCP output. Never invent
catalog support or force an unnegotiated preview. Resource emission does not
verify visible rendering or image loading.

For Adobe CX Coworker, both plugins' skills (supported Canvas `0.2.3`,
Explorer `0.2.7`) explicitly use
native `add_artifact` after MCP validation/preview for synthetic designs and `update_artifact` for
requested display revisions. An attached external MCP resource alone does
not create the visible chat artifact. Load Coworker's `visual-artifacts`
skill and use `nativeDisplay.arguments`; older MCP versions can use the
normalized preview components/title, literal text fallback and inline mode.
Native display validates the actual session catalog independently; absent
per-call MCP metadata does not mean that native display is unavailable.
Explicit incompatible/malformed metadata and invalid designs remain blocked.
Native display retains artifacts in Coworker chat history; disclose this and
offer validation/text only when strictly unsaved output is required.
It does not authorize our separate MongoDB save. Keep native artifact IDs
separate from MCP draft UUIDs. Report native errors and unobserved rendering
honestly; never replace the requested card with a styling table and claim success.
Both MCP preview flows pass normalized `{design}` without caller `supportedCatalogIds`
overrides and use the exact returned native handoff arguments.
The CJA skill instead uses the native session's CJA chart contract directly;
it does not pass live chart data through the MCP Explorer.

The current sibling MCP's artifact manager replaces `show_weather_a2ui` and
removes `tryUnnegotiatedCatalog`. The weather skill uses the manager with a
`design` instead of the legacy `weather` input.
Neither new plugin requires the other plugin to be installed.

### Product card generator

Use `techval-a2ui-canvas` for the supported artifact-manager route:

```text
/techval-a2ui-canvas:product-card-generator Create a product card and let me choose its styling
/techval-a2ui-canvas:product-card-generator Generate a sample image using an available model and render a first card with test data
```

It offers the same native styling and optional generated-image sample-first choices
through the manager's capabilities/validate/preview tools, not explorer tools.
The manager must include the product-styling contract, reported in its exact
design schema: Text typography, Image fit, Row/Column styling, and Divider.
Preview is unsaved; optional save/get/list uses the existing creator-private,
confirmed revisioned persistence workflow. No force-catalog or arbitrary CSS
support is added. Both supported A2UI skills call only currently advertised
manager tools and use only the live capabilities schema. Styling from a local
extension is unavailable until advertised by the connected server.

The optional embedded-resource route requires actual host-advertised merged
Canvas support through per-call A2UI metadata. These skills never supply `supportedCatalogIds` arguments,
synthesize host metadata, accept caller-reported catalog support, or fall back
to explorer tools. Missing metadata permits the separately advertised native
route above; explicit incompatible/malformed metadata must not be bypassed.
Validation or text-only output is not visual success. The MCP resource
catalog is the supported merged Canvas ID above, not an unadvertised,
standalone Quarry, or chat-artifact catalog.

The supported generator collects product facts and editable styling choices: card and image
dimensions, top/bottom/left/right/no-image placement, fit, typography per text
role, borders, dividers, spacing, alignment, background, and overflow. It offers
defaults but honors user overrides, validates the complete design, and emits an
unsaved preview. Revisions preserve facts and stable component IDs.

For the first preview, users may choose supplied content, a text-only sample,
or a generated sample image with visibly labeled test data. Coworker may use
any connected image-generation model or its supported generation interface;
no Firefly MCP or specific provider is required. An explicitly selected model
is honored; otherwise an available supported generator may be used.
The skill discovers its actual generation/result interface, requests one synthetic
image after opt-in, obtains a compatible credential-free HTTPS result, then
validates and previews the card with recommended or user-selected styling.
It reuses that image for styling revisions instead of repeatedly generating.
Unavailable generation tools, failed jobs, and incompatible image delivery are
explicit limitations, not permission to invent an image URL or silently ignore
an explicit model choice. Base64/local/resource-only results cannot be used as `Image.src`.

The sibling manager must advertise the native styling extension: Row/Column
border, radius, border color, background, overflow, and Divider staticColor
fields. No catalog snapshot or arbitrary CSS extension is needed.
Font sizes and text styles are catalog tokens, not exact pixel sizes or custom
font families/weights. Unsupported requests require an explicit limitation and
approved alternative, not a silent approximation.

Product data is user-supplied public content or a labeled synthetic sample;
apart from optional sample image generation, the skill does not fetch
providers, invent commercial claims, or add purchases,
navigation, or uploads. The supported manager route can persist only after
explicit confirmation. Host image fetches may disclose viewing
context. Actual sizing, clipping, legibility, and image loading require host
observation; schema validation does not verify a visible card.

### ajo-cja-chart-cards

Explorer `0.2.7` names its reporting-card skill exactly
[ajo-cja-chart-cards](plugins/techval-canvas-explorer/skills/ajo-cja-chart-cards/SKILL.md)
in the skill directory, frontmatter, heading, routing links and invocation.
It replaces the Explorer `product-card-generator` and interim `cja-chart-preview`
names; neither old invocation remains registered. The supported Canvas
product-card skill above is unchanged and belongs to a different plugin.

```text
/techval-canvas-explorer:ajo-cja-chart-cards Connect the AJO-enabled CJA data view for this org and sandbox and build two reporting-dashboard cards
/techval-canvas-explorer:ajo-cja-chart-cards Show a daily-trend card with a report-backed KPI and a top-10 journey comparison card
```

Update/refresh the installed Explorer plugin to `0.2.7` and start a new
Coworker session after publication. If the Explorer still offers "Product Card
Generator", its installed/discovered skill set is stale; a server image rollout
alone does not update plugin names. Do not confuse it with the unchanged
supported generator under `techval-a2ui-canvas`.

The skill uses the existing Coworker CJA connector, not new TechVal MCP tools,
credentials or OBO scopes. It resolves the active org/sandbox and verifies the
view's AJO enablement and sandbox/reporting mapping through authoritative
connector metadata/configuration. It selects a unique verified view, asks when
multiple match, and stops when the required evidence is missing. A name match,
an accepted sandbox argument, or a stale session default is not verification.

It discovers real metric/dimension IDs and offers a small trend/comparison
test with editable reporting dates, timezone and chart choices. Every report
stays pinned to the verified context/view. Queries are bounded aggregate reads;
there are no project/data-view/connection writes, profile exports, schedules,
automatic MCP saves or image generation. Explicitly confirmed bounded snapshots
use canvas-design-lifecycle separately. Chat retention is disclosed before report reads.
Empty, suppressed, partial and failed reports are reported without fake data.

Cards use configurable titles, dimensions, typography, border/background,
padding and spacing only where the live native schemas support them. A card
contains a header, period/context, optional report-backed KPI row, native CJA
chart and source/filter notes. Summary KPIs must use compatible report totals
or a same-context summary read, not summed daily distinct counts or top-N
rows mislabeled as the full total. No fabricated change badges or rates.

Chart results follow the connector's documented conversion/delivery contract
and the live native `CjaVisualization` schema inside the card's connected flat
layout tree. The skill calls `add_artifact`
or reuses an artifact already submitted by the connector; revisions keep the
native ID and use `update_artifact`. It does not duplicate native submissions
or invent chart descriptors. Each chart card is its own native artifact by
default; a dashboard-style collection does not imply a saved CJA dashboard or
an unsupported shared grid. Card-layout/styling limitations require disclosure
and approval before substituting a standalone chart. Analyze-in-CJA actions/project creation are not
part of this test; a host-provided disabled Analyze control may remain visible.

`CjaVisualization` and charts remain discovery-only in the generic MCP
Explorer. This independent host-native workflow does not loosen its allowlist
or pretend its synthetic validator supports live CJA payloads. Missing CJA
tools, metadata or native catalog support are explicit blockers. Plugin
validation alone cannot establish that a real data view was queried or a
native CJA chart rendered; those require a connected CX Coworker retest.

### A2UI weather display

```text
/techval-weather:weather-a2ui Denver
/techval-weather:weather-a2ui 90204
```

This manual alias follows the same generic Canvas manager workflow as
`current-weather-card`. The obsolete `show_weather_a2ui` presenter is not used.

### Single-location weather card

```text
/techval-weather:current-weather-card Denver
/techval-weather:current-weather-card 90204
```

The weather skill resolves the supplied city or ZIP, retrieves current
conditions and five forecast days, and composes a Canvas component tree for
the generic A2UI manager. It preserves returned dates, units and day/night
icon codes. Colored icons use the approved asset pattern:

```text
https://publish-p236661-e2388956.adobeaemcloud.com/content/dam/ma11126/weather/{code}-s.svg
```

The host's native artifact tool displays the validated Canvas tree. Native
artifacts are retained in chat history, separately from explicit MCP database
saves. A preview is not proof of rendering. `get_solar_times` looks up each
forecast timestamp separately; missing, mismatched and polar times remain unavailable.
Current manager styling does not guarantee a responsive width cap or a gradient.

### Diagnosing a missing display

Check the layer that failed rather than attributing every display problem to
the weather API:

1. Discover the generic A2UI manager, validate the Canvas design and preview it.
2. Follow its native-display handoff without bypassing incompatible metadata.
3. Report missing tools, failed image loading and unverified rendering separately.

### Availability

- Identity and README diagnostics are always registered but still pass through
  the server's authentication policy.
- Form-manager tools require `FORM_MANAGER_ENABLED=true`; saved designs also
  require configured storage and remain private to the validated creator.
- Adobe reads are independently gated by `AJO_READ_ENABLED` and
  `AEP_UNIFIED_TAGS_READ_ENABLED`.
- Both campaign/UI tools require `AJO_CAMPAIGN_FORM_ENABLED=true`.
- All weather/location tools require `AZURE_MAPS_ENABLED=true`, IMS,
  enabled access policy, and a managed Azure Maps key file. Keys stay on the
  server; callers do not supply them. This is not IMS OBO.
- The current artifact manager requires `A2UI_MANAGER_ENABLED=true` and IMS
  access policy. `WEATHER_A2UI_ENABLED` is a legacy alias only when the new flag
  is absent. Saves/get/list separately require enabled form-manager MongoDB
  storage; validation and preview do not. The host connector must independently
  enable A2UI and report compatible catalog support.
- The independent explorer requires `A2UI_EXPLORER_ENABLED=true` and approved
  IMS access. It defaults off and does not enable storage, providers, actions,
  or the artifact manager.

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
    capability/validation/standard-preview sequence without a save. Clarify ambiguous or
    unmatched locations rather than replacing the ZIP.
11. Confirm the supported host displays colored current/day/night icons for
    returned codes. Missing/unknown codes or blocked images must retain condition
    text and disclose icon unavailability, not invent codes or show emoji.
12. Expect a validated Canvas tree with five day/night columns and the generic
    A2UI manager, not a bespoke weather-card presenter or MCP Apps resource.
13. With an observed host image-loading failure, preserve the weather data and
    condition phrases and report the actual image error. Do not infer this
    failure merely from the MCP field list or replace images with emoji.
14. Explicitly invoke `weather-a2ui`; expect weather reads followed
    by the generic A2UI manager, not native form save/preview calls. Check the actual
    current section, five forecast sections and icon loading in the host.
15. Without an advertised catalog, use the native handoff where permitted.
    With incompatible metadata, do not bypass the blocked handoff.
16. Invoke the new artifact skill; expect manager capabilities, validation,
    and preview of a normalized display-only design, with no save unless
    explicitly approved. Verify a confirmed save's ID/revision and reconcile
    uncertain saves without changing the original save tuple.
17. For either new Canvas workflow, absent/incompatible catalog support must
    produce text only, and malformed authoritative metadata must not be
    bypassed by a caller list. Never use the legacy unnegotiated trial option.
18. Explicitly invoke the explorer; expect capabilities, bounded list/schema
    discovery, validation, and only a preview-safe synthetic design. Distinguish
    catalog validity from preview validity and disclose all normalizations.
    Confirm visible controls are disabled; no functions, exports, saves,
    bindings, or downstream actions may execute.
19. Invoke the supported Canvas product card generator with missing choices; expect one focused
    specification interaction and editable defaults. Try top/bottom/left/right
    image placement, different dimensions and typography tokens, border/radius,
    backgrounds, and dividers. Unsupported pixel fonts or arbitrary CSS must
    not be invented or silently substituted. Verify the actual card in the host,
    including text overflow and image failures; no purchase or save may execute.
20. Select generated-image sample-first mode; expect discovery of an available
    image-generation interface, one opted-in synthetic generation, a compatible actual image
    URL, visible test-data disclosure, and manager validation/preview. Styling
    revisions must reuse the image. Without generation access or a compatible URL,
    expect an explicit limitation and a choice of supplied image or text-only,
    not a Firefly prerequisite, invented URL, or a false rendered-card claim.
21. Invoke `/techval-a2ui-canvas:product-card-generator`; expect only manager
    capabilities/validate/preview for card authoring, never explorer tools.
    Verify native styling and Divider against the deployed manager schema.
    Save only after explicit confirmation and verify styling survives retrieve,
    revisioned edits, and preview without a new save.
22. For both supported A2UI skills, hide a tool or styling field from live
    discovery; expect an unavailable-capability report, not a call based on
    local source. Without valid host-advertised merged Canvas metadata, expect
    no caller-list/metadata injection, unadvertised catalog, or explorer
    fallback. Missing MCP metadata may use the separately advertised native
    display route; explicit incompatible/malformed metadata stays blocked.
    Require successful native submission for delivery; actual visible rendering
    remains a separate observation.
23. Update Explorer to `0.2.7` and refresh discovery in a new host session.
    Expect `ajo-cja-chart-cards`, not either old Explorer skill name.
    Resolve the verified AJO-enabled org/sandbox data view, select compatible
    metrics/dimensions, and render dashboard-style cards with a native CJA
    chart, reporting context and real KPI data when available. Test card
    styling/revisions without duplicate artifacts or unnecessary report reads.
    Missing view evidence, KPI data, card schemas or CJA access must be
    disclosed; no invented totals, commerce card or silent generic-chart fallback.

## References

- [Claude Code marketplaces](https://code.claude.com/docs/en/plugin-marketplaces)
- [Claude Code plugin manifest](https://code.claude.com/docs/en/plugins-reference)
