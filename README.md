# @dougschaefer/branded-deck

An on-brand slide deck pipeline for swamp. A workflow renders a deck from a
voiced brief and a design reference, and a bundled skill carries the creative
half: authoring the copy in a writing-voice profile, pinning brand tokens, and
converting the result to PPTX.

## What's inside

The package has two parts, a workflow that does the mechanical rendering and a
skill that carries the judgment around it, and they are meant to be used
together:

- **`compose-branded-deck` workflow** runs `@dougschaefer/openai-document`'s
  `webpageDesign` method: GPT vision matches a reference design (a page URL or
  image) and a headless browser renders the deck to HTML, PDF, and PNG.
- **`branded-deck` skill** covers the judgment the workflow cannot mechanize:
  load the voice profile, choose the reference, pull exact brand tokens, author
  a sparse voiced brief (slide-density and layout rules), run the workflow,
  review the render, and optionally convert the PDF to a 16:9 PPTX.

## Dependencies

The package depends on three other extensions, all declared in the manifest and
resolved on pull. `@dougschaefer/openai-document` >= 2026.12.14.1 is the render
engine (`webpageDesign`), and the version floor matters, because earlier
versions accept only GPT-4o/4.1 models and reject the workflow's
`gpt-6.1-terra` default. `@dougschaefer/writing-voice` holds the copy voice
profile, and `@dougschaefer/openai-image` supplies optional original imagery to
embed.

## Setup the consumer completes

The workflow and skill reference model instances and a secret, which are
per-environment and do not travel with the extension:

- A `doc-processor` instance of `@dougschaefer/openai-document` with an OpenAI
  API key in its vault (the `webpageDesign` step reads it).
- An instance of `@dougschaefer/writing-voice` holding your voice profile, for
  the copy voice (the skill finds it with `swamp behavior list writing-voice`).
- For the optional PPTX conversion: poppler (`pdftoppm`, which rasterizes each
  PDF page) and python3 with `python-pptx` installed locally.
- A working headless browser. On WSL the render auto-uses Windows Chrome or
  Edge; otherwise `chromium-browser`, or set `SWAMP_CHROMIUM_BIN`.

## Usage

A run takes the voiced brief, at least one design reference, and the brand
tokens, and writes the rendered deck under a base name you choose:

```bash
swamp workflow run @dougschaefer/compose-branded-deck --input '{
  "brief": "<slide-by-slide copy + layout directives, authored in voice>",
  "references": ["https://example.com"],
  "styleNotes": "<hex palette + fonts + motifs>",
  "outputName": "my-deck"
}'
```

Artifacts land in `.swamp/generated-documents/`. Follow the `branded-deck` skill
for the full process, including authoring the brief in voice and converting the
PDF to PPTX.

### Workflow inputs

Only `brief` and `references` are required; everything else has a default that
suits a standard 16:9 deck:

| Input | Default | Purpose |
| --- | --- | --- |
| `brief` | required | Slide-by-slide copy plus layout directives, authored in voice |
| `references` | required | One or more page URLs (rasterized automatically) or local image paths |
| `styleNotes` | `""` | Explicit brand tokens (hex palette, fonts, motifs) |
| `outputName` | `branded-deck` | Base name for the HTML, PDF, and PNG artifacts |
| `model` | `gpt-6.1-terra` | OpenAI vision model for the design pass |
| `fontFiles` | `[]` | Local font files embedded as `@font-face` data URIs after generation |
| `inlineLocalAssets` | `true` | Inline local images so the HTML is self-contained |
| `deckContract` | `true` | Sizing rules, print-safety CSS, asset validation, page-count check |
| `pageWidth` / `pageHeight` | `1280` / `720` | Deck page size in px |

### Embedding brand fonts

I pass real font files rather than asking the model to embed them; the
extension adds them as data URIs after generation. Longer briefs read more
easily from stdin:

```bash
swamp workflow run @dougschaefer/compose-branded-deck --stdin --json <<'EOF'
{
  "brief": "<the slide brief>",
  "references": ["https://example.com"],
  "styleNotes": "<hex palette + fonts + motifs>",
  "fontFiles": [
    {"family": "Brand Sans", "path": "/abs/path/brand-rg.woff2", "weight": 400},
    {"family": "Brand Sans", "path": "/abs/path/brand-bd.woff2", "weight": 700}
  ],
  "outputName": "my-deck"
}
EOF
```

### Checking the render

The `webpageDesign` output carries a `preflight` block with `slideCount`,
`pdfPages`, `pageCountMatch`, and `missingAssets`. A page-count mismatch or a
missing asset means the brief needs fixing before a rerun. The preflight cannot
see per-slide crowding, so I rasterize the PDF and look at every page:

```bash
pdftoppm -png -r 72 "<deck>.pdf" /tmp/slide
```

For a PPTX, rasterize at 150 dpi and place one image per 16:9 slide with
`python-pptx`; the skill has the full snippet. The result is an image of each
slide rather than editable text boxes.

## Testing attestation

Verified in my lab: the workflow renders a multi-slide deck end to end via
`webpageDesign`, and the PDF-to-PPTX conversion produces a 16:9 deck (one
rendered page per slide).
