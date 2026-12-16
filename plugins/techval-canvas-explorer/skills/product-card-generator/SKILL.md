---
name: product-card-generator
description: "Explicitly generate or revise an actionless merged Canvas product card with live extended preview-safe components, validate through explorer tools, and display with native Coworker add_artifact/update_artifact. Disclose chat retention; no MCP saving. Optional generated test images."
disable-model-invocation: true
---

# Product card generator

Create one configurable, actionless product card. This is the primary
product-design workflow in the Canvas explorer plugin; generic catalog
investigation belongs to [canvas-catalog-explorer](../canvas-catalog-explorer/SKILL.md).
Use the same native display sequence as the supported Canvas plugin, but do
not restrict requested additions to its five-component manager subset. The
explorer's live `previewTypes` and each component's `previewFields` define the
broader contract. This is not a new catalog ID or a bypass of preview safety.

## Discover the connected contract

1. Discover the connected techval-cjmcowork MCP's actual qualified names and
   schemas for `techval_a2ui_explorer_capabilities`,
   `techval_a2ui_explorer_list`, `techval_a2ui_explorer_schema`,
   `techval_a2ui_explorer_validate`, and `techval_a2ui_explorer_preview`.
   Do not substitute the artifact manager or unrelated servers.
2. Call capabilities with `{}`, then inspect component schemas for `Row`,
   `Column`, `Image`, `Text`, and `Divider`. Use `previewFields`, local `$defs`,
   and literal enum values as authoritative; do not fetch remote schema refs.
   For requested extended elements, use live `previewTypes`, list as needed,
   and inspect every additional component's schema before authoring. Examples
   include Badge or StatusLight for supplied availability text, LabeledValue
   for attributes, Metric for a supplied numeric quantity, and plain TableView
   for supplied comparisons. Add them only when requested; do not invent facts.
   Discovery-only components remain unavailable for preview.
3. The MCP requires `A2UI_EXPLORER_ENABLED=true` and approved IMS access.
   If layout `previewFields` omit border/background/overflow properties or
   Divider omits `staticColor`, explain that the product-styling extension
   needs approved deployment and refreshed discovery. Do not silently drop
   requested styling, change flags, or request credentials.
4. Discover native Coworker `add_artifact`/`update_artifact` and load its
   `visual-artifacts` skill before display. Explain that native display retains
   an artifact in chat history, not in this MCP's snapshot store. If strictly
   unsaved output is required, offer validation/text only instead. Check native
   tools/catalog availability before consuming generation quota. An attached
   MCP JSON resource alone is not a visible Coworker artifact.

## Collect the user's card specification

Use the host's available question/form interface to gather missing choices in
one focused interaction. Honor values already supplied; do not ask again.
Offer the recommendations below as editable defaults, not fixed requirements.
If the user asks to use defaults, proceed with them. Confirm any unsupported
styling alternative before substituting it.

| Choice | Supported control and recommendation |
| --- | --- |
| First-preview mode | Offer three choices: supplied product data/image, a generated sample image with labeled test data, or text-only. Any connected image-generation model is allowed; generation is opt-in, not a prerequisite. For an explicit sample request, use recommended card styling unless overridden; do not require real product details first. |
| Product content | Name, short description, price with currency, optional category or availability text, and a trusted public HTTPS image URL with alt text. Preserve supplied facts; label synthetic samples. Never invent a price, promotion, availability, or product claim. |
| Card dimensions | Ask for width and height in positive numeric dimensions or the layout's named size tokens. Recommend 320 x 420 for top/bottom media, 560 x 280 for left/right. Explain these are requested layout dimensions, not verified screenshot measurements. |
| Image placement | Top, bottom, left, right, or no image. Recommend top. Ask for image width/height and fit; recommend 286 x 160 for the 320-wide card (allowing 16 padding and 1 border on each side), or 200 x 160 for horizontal cards, with `contain` to avoid cropping. |
| Typography per text role | Choose `style` (`ui`, `heading`, `title`, `body`, `detail`, `code`), optional `size` (`2xs`, `xs`, `sm`, `lg`, `xl`, `2xl`, `3xl`), semantic `type`, color, and wrap. Recommend title/lg for name, body/sm for description, heading/xl for price, and detail/xs for metadata. Omitting size uses the host default; there is no `md` token. |
| Text color/wrap | Colors: `default`, `accent`, `negative`, `disabled`, `positive`, `notice`. Wrap: `normal`, `pre`, `truncate`. Recommend default/normal for content and accent for price; explain truncation may hide text. |
| Border | Width 0, 1, 2, or 4; radius `none`, `sm`, `md`, `lg`, `xl`, `full`, `pill`; color `gray-200`, `gray-300`, `negative`, `blue-900`, `disabled`. Recommend width 1, radius md, gray-200. Width 0 means no visible border. |
| Divider | Optional separator at a user-selected boundary, horizontal or vertical, size `S`, `M`, `L`, staticColor `auto`, `white`, `black`. Recommend a horizontal S/auto divider before price; use vertical only between side-by-side groups. |
| Spacing/alignment | Gap, padding, and margin use 0/4/8/12/16/24/32. Recommend outer padding 16, outer gap 12, content gap 8, start alignment, nowrap layout. Confirm smaller spacing or larger dimensions if content does not fit. |
| Background/overflow | Use the discovered background enum; recommend gray-50 (transparent and subtle theme colors are alternatives). Overflow is `auto`, `clip`, `hidden`, `scroll`, or `visible`. Explain hidden/clip can conceal content; do not quietly crop a long description. |

Typography sizes are host design-system tokens, not exact pixel font sizes.
The supported Text schema has no custom font family, font weight, italic,
letter spacing, or line-height control. Layouts also do not allow arbitrary CSS,
custom hex borders/backgrounds, shadows, or gradients in this preview.
Explicitly disclose these limitations and offer supported tokens; never invent
fields or promise an exact font-size conversion. Semantic headings are not
guarantees of a particular bold weight. Do not add HTML/Markdown to fake styling.

If no image is supplied, offer a trusted public URL, the optional generated sample
path below, or a text-only card. Do not silently generate an image or invent a
product image URL. No uploads or real answer collection. User-supplied public
product facts are literal display data.

## Optional generated-image sample-first preview

1. Use this branch only when the user selects generated sample mode or explicitly
   requests a generated sample image and test card. Explain that image
   generation is a separate provider operation that may consume quota; this
   option does not save the card or authorize repeated generations.
2. Use Coworker's available image-generation interface or any connected
   image-generation model. Honor an explicitly selected model; otherwise use
   an available supported generator. Discover its actual generation/result
   interface and input/output schemas; never invent tool names or parameters.
   No Firefly MCP or other specific provider is required. If generation is
   unavailable or access fails, report that explicitly and offer a supplied
   public image or text-only sample. Do not request credentials or alter setup.
3. Use only a synthetic prompt, not confidential product assets or customer
   data. Honor a supplied sample subject; otherwise recommend a fictional
   unbranded ceramic mug on a neutral studio background, without logos or
   embedded text. Match a supported generation aspect ratio to the selected
   media region when possible; generation dimensions are separate from card
   display dimensions. Never invent unsupported provider parameters.
4. Request one image using the discovered schema. If the tool returns an
   asynchronous job, follow its documented status/result workflow until a
   completed result or an explicit failure/timeout; do not treat a job ID as
   an image. Do not retry paid generation automatically or generate variations
   for styling-only revisions.
5. Inspect the actual result for a usable, credential-free HTTPS image URL
   compatible with `Image.src`. Preserve any provider attribution or expiry
   information and explain that an expiring URL may stop loading. Never use
   a job/status URL, placeholder, guessed URL, or treat a local path, base64,
   data URI, or resource URI as HTTPS. If the result has no compatible URL or
   requires embedded credentials/secrets, report the delivery limitation and
   offer a supplied public asset or text-only preview. Do not strip signatures,
   upload/publish assets, or loosen explorer validation to force rendering.
6. Build labeled test data, for example name "Sample ceramic mug", description
   "Synthetic product for layout testing", price "Test price: USD 19.00", and
   metadata "AI-generated sample image; not a real product offer". Use these
   only as clearly disclosed fixtures, never actual price, inventory, or
   product claims. Include the sample disclosure visibly in the card, not only
   in the chat response. Alt text identifies the generated sample.
7. Compose, validate, and preview the card through the explorer steps below,
   using the actual returned image URL and selected styling. Do not stop after
   generating the image: the requested outcome is the first sample card.
   Generation success, resource emission, and observed card/image rendering
   are separate outcomes; disclose each honestly.
8. Reuse the generated image and fixtures while the user adjusts layout,
   typography, borders, or dividers. Replace sample content with supplied real
   product facts only when requested, and remove or update sample disclosures
   accurately. A new image requires another explicit generation request.

## Compose the card

1. Build a complete `schemaVersion:1` design with a title and a flat components
   array rooted at `id:"root"`. All IDs are unique; every other component has
   exactly one parent and is reachable. Follow capabilities limits (100
   components, 48 KiB UTF-8, 16 levels, 4,000 value nodes).
2. Use a styled root `Column` for top/bottom images, or `Row` for left/right.
   Root children order controls placement: image/content for top or left;
   content/image for bottom or right. No image means only the content column.
   Do not use `Canvas`, `Tile`, `CardView` image properties, or arbitrary CSS.
3. Put name, description, divider, price, and any supplied metadata in a
   content `Column`; keep a separate Text component for each typography role.
   Use only literal schema-supported values. Place dividers at the selected
   boundaries; never add an orphan divider.
   Requested extended components belong in the same connected tree, not
   flattened into prose or replaced with Text merely to fit the manager.
   Follow each live schema's literal types: Metric needs a numeric value,
   while LabeledValue needs a string. TableView cells are scalar literals,
   selection is `none`, and export is off. No custom cell presentations.
4. Apply width/height, spacing, alignment, borders, background, and overflow to
   the layout. Image width/height and fit belong on the top-level `Image`.
   Account for outer padding, border, and gaps when recommending media sizes.
   Recalculate recommendations if the user changes card size or placement.
5. Image URLs must be credential-free HTTPS. Explain that the host may fetch
   them and disclose viewing context to that origin. Never include tokens in
   URLs or card text. Provide meaningful alt text and report image failures.
6. No purchase button, links, event actions, functions, bindings, navigation,
   API calls, lifecycle hooks, exports, uploads, or saving. A requested call to
   action may be clearly labeled static text, never a working purchase control.

### Synthetic top-image example

This is a schema-valid example, not real product data or an available image.
Replace the example URL with the user's approved public asset or a compatible
actual generation result from the optional branch; otherwise omit the image and
its root child reference. For generated sample mode, also add its visible sample
disclosure as a Text component referenced by the content column.

```json
{
  "schemaVersion": 1,
  "title": "Synthetic product card",
  "components": [
    {
      "id": "root", "component": "Column", "children": ["image", "content"],
      "width": 320, "height": 420, "gap": 12, "padding": 16,
      "borderWidth": 1, "borderRadius": "md", "borderColor": "gray-200",
      "backgroundColor": "gray-50", "overflow": "hidden", "wrap": "nowrap"
    },
    {
      "id": "image", "component": "Image",
      "src": "https://example.test/product.png", "alt": "Synthetic sample product",
      "width": 286, "height": 160, "fit": "contain"
    },
    {
      "id": "content", "component": "Column",
      "children": ["name", "description", "divider", "price"], "gap": 8
    },
    {
      "id": "name", "component": "Text", "text": "Sample product",
      "style": "title", "size": "lg", "type": "h3", "color": "default"
    },
    {
      "id": "description", "component": "Text", "text": "Synthetic description",
      "style": "body", "size": "sm", "wrap": "normal"
    },
    {
      "id": "divider", "component": "Divider",
      "orientation": "horizontal", "size": "S", "staticColor": "auto"
    },
    {
      "id": "price", "component": "Text", "text": "Synthetic price: USD 49.00",
      "style": "heading", "size": "xl", "color": "accent"
    }
  ]
}
```

## Validate, preview, and revise

1. Call `techval_a2ui_explorer_validate` with `{design}`. Require `valid:true`,
   not merely `catalogValid:true`. Report issues and normalizations, fix
   unsupported values explicitly, and validate again. Never silently change
   the user's specification.
2. Call `techval_a2ui_explorer_preview` with the normalized `{design}`.
   The explorer's catalog ID remains
   `https://ns.adobe.com/genui/catalogs/canvas/v1`; extended components do not
   imply a separate catalog. Native display validates the actual session.
   Authoritative per-call
   `_meta.a2ui.clientCapabilities["v0.9"].supportedCatalogIds` overrides caller
   lists, including empty/incompatible metadata. Never force a catalog.
3. Pass `{design}` without caller `supportedCatalogIds` overrides, matching
   the working supported-plugin flow. Never fabricate support, synthesize
   metadata, or use `tryUnnegotiatedCatalog`. Missing metadata and
   `catalog_not_advertised` do not block independently validated native display.
4. Require `valid:true`, no tool error, and normalized actionless components.
   Check `reason`, `capabilitySource` and `nativeDisplay.status`. Explicitly
   incompatible/malformed metadata or a blocked handoff must not be bypassed.
   Missing per-call MCP metadata is not evidence that Coworker's independently
   advertised native display tool is absent. Resource emission and
   `a2uiIncluded:true` are not visual delivery.
5. On requested display, call native `add_artifact` using the exact
   `nativeDisplay.arguments` when status is `requires_host_tool`.
   Older MCP versions without that field: use normalized
   `preview.design.components`, its title, `display_mode:"inline"` and a
   literal `text_fallback`. Load `visual-artifacts`; let native display validate
   the actual session catalog. Never pass raw unnormalized controls, MCP
   message envelopes, guessed catalog IDs or `source_tool_call_id`.
   Report native tool/catalog errors explicitly rather than stopping at a
   styling table. Retain the returned native artifact ID separately.
6. Report the requested dimensions, image placement/fit, typography tokens,
   border/divider choices, and any unavailable styling. Verify visible layout,
   clipping, text legibility, theme contrast, and image loading if the host
   provides observation tools. Leave actual dimensions and unobserved behavior
   unverified; resource emission alone proves none of these.
7. For revisions, retain stable component IDs, change only requested choices
   and directly dependent layout dimensions, then revalidate and preview.
   Use native `update_artifact` with its returned ID for requested display
   revisions; never create duplicates or substitute an MCP draft ID.
   Do not silently change product facts. There is no explorer save operation;
   preserve `saved:false` and `actionsEnabled:false`. Explain that these refer
   to MCP storage/actions, not absence of native Coworker chat retention.

## Examples

- `/techval-canvas-explorer:product-card-generator Create a product card and let me choose its styling`
- `/techval-canvas-explorer:product-card-generator Generate a sample image using an available model and render a first card with test data and recommended styling`
- `/techval-canvas-explorer:product-card-generator Use a 560 x 280 card, image left, title xl, gray-300 border, and a divider above price`
- `/techval-canvas-explorer:product-card-generator Move the image to the bottom and make the price size 2xl`
- `/techval-canvas-explorer:product-card-generator Add a Badge for my supplied availability and a LabeledValue for material, keeping the same native card`
