---
name: branded-deck
owner: dougschaefer
description: >-
  Produce an on-brand slide deck that matches a reference design and sounds like
  the writing-voice profile, via the compose-branded-deck workflow. Use when
  asked to build a branded deck, marketing deck, sales deck, pitch deck, slide
  deck, or on-brand presentation from a website or design reference. Triggers on
  "branded deck", "marketing deck", "sales deck", "pitch deck", "make a deck",
  "slide deck", "on-brand presentation", "deck from <site>".
---

# Branded Deck

Produce an on-brand slide deck by pairing the **writing-voice** profile (how the
copy sounds) with **openai-document.webpageDesign** (how it looks), rendered and
optionally converted to PPTX by the `compose-branded-deck` workflow. The
workflow now owns the deterministic half end to end: the deck contract (sizing
and fragmentation rules) is appended to every prompt, fonts are embedded from
local files after generation, local images are inlined as data URIs so the HTML
is portable, print-safety guard CSS is injected, and the rendered PDF's page
count is validated against the slide count. This skill covers the judgment the
workflow cannot: authoring the brief in voice, choosing the reference, pinning
the brand tokens, and the visual polish pass.

## Prerequisites

- A `doc-processor` instance of `@dougschaefer/openai-document` (>= 2026.12.14.1; earlier versions accept only GPT-4o/4.1 models and reject the workflow's `gpt-6.1-terra` default)
  with the OpenAI API key in its vault.
- An instance of `@dougschaefer/writing-voice` holding the voice profile. Find
  its name with `swamp behavior list writing-voice --json`; it is `<voice>` below.
- Optional PPTX step: poppler (`pdftoppm`) + python3 with `python-pptx`
  installed (a dedicated venv works well).
- A working headless browser. On macOS set
  `SWAMP_CHROMIUM_BIN="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"`.

## Steps

1. **Load the voice.** Follow the `writing-voice` skill, or refresh and read the
   profile directly:
   ```bash
   swamp model method run <voice> get --json >/dev/null
   swamp data query 'behavior("<voice>") && name == "voice-profile"' --select content
   ```
   Internalize `voiceIdentity`, `proseRules`, `antiPatterns`, and `killList`.
   On a deck the voice governs **diction and tone, not word count** — keep
   slides sparse and let layout carry the weight.

2. **Choose the design reference.** A page URL (e.g. the product's site) or
   local image(s). `webpageDesign` rasterizes a page URL automatically, so pass
   the URL directly in `references`.

3. **Pin the brand tokens.** Vision infers color and type from the screenshot,
   but exact hex and fonts are more reliable stated explicitly. Pull them from
   the reference's CSS and pass as `styleNotes`:
   ```bash
   curl -sL <url> -o /tmp/ref.html   # some sites need a Chrome User-Agent
   grep -oE '#[0-9a-fA-F]{6}' /tmp/ref.html | sort | uniq -c | sort -rn | head
   grep -oiE 'font-family:[^;}"]+' /tmp/ref.html | sort -u | head
   ```
   If the brand has real font files (woff2/ttf), download them locally and pass
   them via the workflow's `fontFiles` input — the extension embeds them as
   data URIs after generation. **Never ask the model to embed fonts or images
   itself**: the completion is token-capped and hallucinates base64.

4. **Author the brief.** Write it slide by slide, verbatim copy plus layout
   directives, in the loaded voice. The mechanical deck rules (16:9 sections,
   no viewport clamps, no base64, 2x2 grids, decor conventions, footer
   clearance) are appended automatically by the workflow's deck contract — do
   not restate them. What the brief must still carry:
   - Verbatim slide copy, sparse, **no em dashes**, scanned against `killList`.
   - Absolute local paths for every image asset.
   - **Your house layout standard**, stated explicitly so every slide follows
     it. Replace this example with your own: *for example, a house standard
     might be that all content slides are left-aligned (kicker, thin accent
     rule, headline, body at 96px margins) with large visuals centered beneath,
     only the title and closing slides center-composed, and maps, dashboards,
     and logo walls sized as large as the slide allows while keeping clear air
     above the footer.*
   - Palette roles (background, panel, ink, accent) and where dark slides go.

5. **Run the workflow.**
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
   `deckContract` and `inlineLocalAssets` default to true. Artifacts land in
   `.swamp/generated-documents/` (HTML, PDF, PNG). Set `SWAMP_OUTPUT_COPY_DIR`
   to also drop copies somewhere handy.

6. **Check the preflight, then review visually.** The method output's
   `preflight` block reports `slideCount`, `pdfPages`, `pageCountMatch`, and
   `missingAssets`. A mismatch or missing asset is a hard stop: fix and rerun.
   The preflight cannot measure per-slide vertical crowding, so rasterize and
   eyeball every page:
   ```bash
   pdftoppm -png -r 72 "<deck>.pdf" /tmp/slide
   ```
   Look for content clipped at the slide's bottom edge (the guard CSS clips
   overflow rather than letting it fragment) and captions colliding with
   footers. Fix by shrinking the slide's image `max-height` or tightening
   margins in the generated HTML directly, then re-render locally — do not
   re-run the whole workflow for spacing fixes:
   ```bash
   "$SWAMP_CHROMIUM_BIN" --headless --disable-gpu --no-pdf-header-footer \
     --print-to-pdf="deck.pdf" "<deck>.html"
   ```

7. **Optional: convert to PPTX.** One rendered page per slide:
   ```bash
   pdftoppm -png -r 150 deck.pdf /tmp/frames/s
   python3 - <<'PY'   # use the interpreter that has python-pptx
   import glob
   from pptx import Presentation
   from pptx.util import Inches
   prs = Presentation(); prs.slide_width = Inches(13.333); prs.slide_height = Inches(7.5)
   for f in sorted(glob.glob('/tmp/frames/s-*.png')):
       s = prs.slides.add_slide(prs.slide_layouts[6])
       s.shapes.add_picture(f, 0, 0, width=prs.slide_width, height=prs.slide_height)
   prs.save('deck.pptx')
   PY
   ```

## Notes

- The PPTX is a faithful image of each slide, not editable text boxes; it
  presents cleanly in PowerPoint and Google Slides.
- Partner/vendor logos: Wikimedia Commons `Special:FilePath/<File>.svg` covers
  most major brands; company sites' header assets cover the rest. Recolor
  white-on-transparent logos for light slides by sed-replacing fills in the
  SVG; on dark slides put color logos in white rounded chips.
- Reusable raster assets from an earlier deck can be recovered from its
  rendered PDF with `pdfimages -png` even when the source files are gone.
- For original hero art or icons, generate them with the
  `@dougschaefer/openai-image` model and point the brief at the saved files.
