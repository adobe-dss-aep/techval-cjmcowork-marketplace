---
name: product-card-generator
description: "Explicitly generate or revise a product card using advertised artifact-manager validation and Coworker's native add_artifact/update_artifact display. Disclose chat retention; separate MongoDB saving needs confirmation. Configure supported styling and optional model-generated test images. No catalog overrides or explorer fallback."
disable-model-invocation: true
---

# Supported Canvas product card generator

Use the supported artifact-manager workflow, not the experimental explorer.
Both target `https://ns.adobe.com/genui/catalogs/canvas/v1`, but this skill uses
manager tools and its exact validated display-only design contract, followed
by Coworker's native display tool.
The catalog identifier in this skill is not evidence that the host advertises
it. Never select an unadvertised catalog or supply a catalog-support override.

## Discover the supported contract

1. Discover the connected techval-cjmcowork MCP's actual qualified names and
   schemas for `techval_a2ui_manager_capabilities`,
   `techval_a2ui_manager_validate`, `techval_a2ui_manager_preview`,
   `techval_a2ui_manager_save`, `techval_a2ui_manager_get`, and
   `techval_a2ui_manager_list`. Do not substitute explorer or unrelated tools.
2. Call the advertised capabilities tool with `{}`. Inspect its live
   `designSchema`, limits, `componentTypes`, and `storageConfigured`. Use only
   components, properties, and enum values that this connected server actually
   advertises. The styling recommendations below are not permission to use
   fields from a newer local implementation or catalog snapshot. If a requested
   field/tool is absent, report it as unavailable and ask before using an
   advertised alternative; do not silently drop styling or call explorer tools.
3. Tools require `A2UI_MANAGER_ENABLED=true` and approved IMS/access policy.
   The host connector independently needs A2UI support and compatible catalog
   negotiation. Storage is needed only for saves/get/list, not preview.
   Do not enable flags, edit manifests, request credentials, or claim local
   validation proves the deployed host renders the card.
4. Discover Coworker's native `add_artifact` and `update_artifact` tools and
   load its `visual-artifacts` skill before display. The native tool validates
   the actual session catalog. An external MCP resource does not itself create
   a visible Coworker artifact. Never invent host metadata/catalog support or
   pass `supportedCatalogIds`. Missing per-call MCP metadata is not evidence
   that the separately advertised native display tool is unavailable.
   Explicit incompatible/malformed metadata must not be bypassed.
5. Explain that native display retains an artifact in Coworker chat history,
   separately from this MCP's opt-in MongoDB snapshots. A request to show/render
   permits chat display after that disclosure, not a manager save. If the user
   requires strictly unsaved output, do not call native display; offer validation
   and text only. If native tools/catalog are unavailable, explain this before
   consuming image-generation quota.

## Collect an editable card specification

Gather missing choices together through the host's question/form interface.
Honor supplied values without asking again. Offer recommendations as editable
defaults; an explicit request for defaults or a sample does not require real
product details. Confirm supported alternatives before substituting them.
Offer only choices present in the live capabilities schema; label any requested
but unadvertised control unavailable rather than offering it as supported.

| Choice | Supported values and recommendation |
| --- | --- |
| First preview | Supplied product/image, opt-in generated sample with labeled test data, or text-only. Coworker may use any connected image-generation model; no specific provider is required. |
| Content | Name, description, price/currency, optional category or availability text, trusted public image URL and alt text. Preserve actual facts; never invent commercial claims. |
| Card dimensions | Positive numeric width/height or `full`, `min`, `max`, `fit`, `screen`. Recommend 320 x 420 for top/bottom media or 560 x 280 for left/right. These are requested dimensions, not verified screenshot measurements. |
| Image | Top, bottom, left, right, or none; positive integer width/height up to 1,024. Recommend top, 286 x 160 for the 320-wide card (16 padding and 1 border each side), or 200 x 160 for horizontal cards. Fit: `contain`, `cover`, `fill`, `none`, `scale-down`; recommend contain to avoid cropping. |
| Typography per role | Style: `ui`, `heading`, `title`, `body`, `detail`, `code`. Optional size: `2xs`, `xs`, `sm`, `lg`, `xl`, `2xl`, `3xl`; omission uses the host default, not an invented md token. Recommend title/lg for name, body/sm for description, heading/xl for price, detail/xs for metadata. |
| Text semantics/color/wrap | Types: `p`, `span`, `div`, `label`, `code`, `h1`-`h6`. Colors: `default`, `accent`, `negative`, `disabled`, `positive`, `notice`. Wrap: `normal`, `pre`, `truncate`. Recommend default/normal for content and accent for price. |
| Border | Width 0/1/2/4; radius `none`, `sm`, `md`, `lg`, `xl`, `full`, `pill`; color `gray-200`, `gray-300`, `negative`, `blue-900`, `disabled`. Recommend 1/md/gray-200; width 0 hides the border. |
| Divider | Optional separator at a selected boundary. Orientation horizontal/vertical, size S/M/L, staticColor auto/white/black. Recommend horizontal S/auto before price; vertical belongs between side-by-side groups. |
| Spacing/alignment | Gap, padding, margin, and text margin/marginTop: 0/4/8/12/16/24/32. Recommend outer padding 16, gap 12, content gap 8, start alignment, nowrap layout. Use discovered justify/align/flex enums. |
| Background/overflow | Use the exact background enum from capabilities; recommend gray-50, with transparent or subtle theme colors as alternatives. Overflow: auto/clip/hidden/scroll/visible. Hidden/clip can conceal content; disclose clipping and revise dimensions or content only with approval. |

Font sizes/styles are design-system tokens, not exact pixel font sizes or
guaranteed bold weights. Custom font families, weights, italic, letter spacing,
line-height, arbitrary CSS, hex borders/backgrounds, shadows, and gradients are
not supported. Explain limitations and offer supported tokens; do not fake
styling with HTML/Markdown or invent properties.

## Optional generated-image sample-first preview

1. Generate only after explicit selection/request for a generated sample.
   Explain the separate provider operation may consume quota; it does not
   authorize saves, repeated generations, or variations.
   If host-advertised Canvas support is unavailable, explain that limitation
   before consuming generation quota; do not generate solely for a first-card
   render that cannot proceed unless the user separately requests the image.
2. Use Coworker's available image-generation interface or any connected
   image-generation model. Honor an explicitly selected model; otherwise use
   an available supported generator. Discover its actual generation/result
   interface and schemas; never invent tool names or parameters. No Firefly
   MCP or other specific provider is required. Missing generation tools or
   failed access require an explicit explanation and a choice of supplied
   public image or text-only sample.
3. Use a synthetic prompt only, without confidential product/customer data.
   Honor a supplied sample subject; otherwise recommend a fictional unbranded
   ceramic mug, neutral studio background, no logos or embedded text.
   Match a supported generation aspect ratio to the media region when possible.
   Generation dimensions and card display dimensions are separate.
4. Request one image with supported arguments. Follow the actual documented
   status/result workflow for asynchronous jobs; a job ID is not an image.
   Report failures/timeouts without automatically retrying paid generation.
5. Use only an actual returned credential-free HTTPS image URL compatible with
   `Image.src`. Preserve attribution and disclose expiry. Do not invent a URL,
   use a job/status URL, strip signatures, or convert local paths, base64, data
   URIs, or resource URIs into guessed HTTPS. Incompatible or credential-bearing
   delivery requires an explicit limitation and supplied-image/text-only choice.
   Do not upload/publish assets or loosen manager validation to force delivery.
6. Use labeled fixtures such as "Sample ceramic mug", "Synthetic product for
   layout testing", and "Test price: USD 19.00". Add visible card text
   "AI-generated sample image; not a real product offer" and generated-sample
   alt text. These are test fixtures, not actual inventory or commercial facts.
7. Continue through manager validation and preview below; do not stop after
   image generation. Report generation, resource emission, and observed
   card/image rendering separately. Reuse the image and fixtures for styling
   revisions; a new generation needs another explicit request.

## Compose, validate, and preview

1. Build a complete object design with `schemaVersion:1`, title, and at most
   100 flat components within the 48 KiB normalized UTF-8 limit. Unique IDs
   start with a letter and have at most 64 letters/digits/underscores/hyphens.
   One connected acyclic tree is rooted at `root`, with exactly one parent for
   every other component. Layout children are nonempty literal ID arrays.
2. Use a styled root Column for top/bottom media or Row for left/right.
   Image/content child order means top/left; content/image means bottom/right.
   No image means only the content column. Put each text role and divider in
   that column. Apply typography to Text, card styling to layouts, and fit/
   dimensions to Image. Account for padding, borders, and gaps when sizing media.
3. Image URLs must be trusted, credential-free HTTPS. Explain host fetching
   may disclose viewing context to that origin; never include secrets.
   Supply meaningful alt text and keep condition text if image loading fails.
   Do not use Canvas/Tile chrome, CardView image properties, interactive
   controls, actions, functions, bindings, navigation, uploads, or API calls.
   Any call-to-action wording is static text, not a purchase control.
4. Call `techval_a2ui_manager_validate` with `{design}`. Require `valid:true`,
   correct explicit issues, and use the normalized design. Never silently
   substitute user styling or product facts.
5. Call `techval_a2ui_manager_preview` with normalized `{design}` for a new
   draft; retain `artifactId` and `expectedRevision`. For draft revisions,
   preserve those values. For a saved edit, get the artifact first and pass
   its ID/current revision as `expectedRevision`.
6. Require `valid:true` and no tool error. Preserve actual MCP metadata and
   check `reason`, `capabilitySource` and `nativeDisplay.status`; never fabricate
   metadata or pass caller catalog overrides. Stop on explicitly incompatible
   or malformed metadata or a blocked handoff. An attached resource or
   `a2uiIncluded:true` proves neither native delivery nor visual success.
7. For requested Coworker display, call the discovered native `add_artifact`
   with the exact returned `nativeDisplay.arguments` when its status is
   `requires_host_tool`. On older MCP versions without that field, pass
   `components: preview.design.components`, `title: preview.design.title`,
   `display_mode:"inline"` and a literal `text_fallback` summarizing the card.
   Use the normalized preview, not raw input, MCP messages, `source_tool_call_id`,
   or a guessed catalog ID. Load `visual-artifacts` and let the native tool
   validate the session catalog. Missing MCP metadata/`catalog_not_advertised`
   does not block this separately validated native route.
   If the native call fails or is unavailable, report it explicitly; do not
   end with a styling table and call the card displayed.
8. Retain the native artifact ID separately from the manager draft UUID.
   For requested revisions, revalidate/preview then use native `update_artifact`
   with that native ID and the normalized components according to its schema;
   never use the manager UUID or create duplicates after an uncertain result.
9. Report requested styling and observed layout, clipping, legibility, theme
   contrast, and image loading. Leave unobserved behavior unverified.
   A valid design or emitted resource does not prove actual dimensions,
   catalog compatibility, or visible rendering. Say "native display submitted"
   only after native success; do not claim screenshot verification.
   `saved:false` describes MCP storage, not absence from Coworker chat history.

## Save or retrieve only when requested

Use [canvas-artifact-lifecycle](../canvas-artifact-lifecycle/SKILL.md) for
confirmed creator-private saves, retrieval/listing, revision conflicts, and
uncertain-save reconciliation. Show the exact normalized design or complete
summary and obtain explicit save approval; generation and preview are not save
permission. Save with exact artifactId/design/expectedRevision and
`confirmed:true`. If styling/content changes after approval, confirm again.
Preserve expired-image warnings in any snapshot summary. No save executes a
purchase, refresh job, or provider action.

## Examples

- `/techval-a2ui-canvas:product-card-generator Create a card and let me choose its styling`
- `/techval-a2ui-canvas:product-card-generator Generate a sample image using an available model and render a first card with test data`
- `/techval-a2ui-canvas:product-card-generator Use a 560 x 280 card, image left, title xl, gray-300 border, and divider above price`
- `/techval-a2ui-canvas:product-card-generator Preview changes to my saved product card without saving`
