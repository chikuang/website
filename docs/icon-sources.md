# Link icons

Icons are stored in `assets/icons/` and embedded as inline SVG by
`layouts/partials/icon-link.html`. All use `currentColor` so they follow the
site's light and dark themes. Link destinations retain accessible names and
hover labels.

- GitHub, globe, email, file, code, package, and book icons: extracted from the
  site's bundled [Feather Icons](https://github.com/feathericons/feather),
  distributed under the [MIT license](https://github.com/feathericons/feather/blob/main/LICENSE).
- Google Scholar, arXiv, ResearchGate, and R (for CRAN):
  [Simple Icons v14](https://github.com/simple-icons/simple-icons/tree/14.0.0/icons),
  downloaded from its jsDelivr npm distribution. Simple Icons is distributed
  under [CC0](https://github.com/simple-icons/simple-icons/blob/14.0.0/LICENSE.md).

The R icon identifies CRAN links; the globe identifies external web pages.
No icon CDN request is needed to display these links.

Group software links use `static/images/software-coder.svg`, an original vector
illustration made for this site. Its simplified design uses geometric blue-gray
short hair, a face, and a mint laptop with a code symbol, without a hood or
background decorations. The transparent image uses fixed colors for both themes
and has `Software` alternative text inside
the bracketed S1 link, whose hover label remains `Software 1`.

Group paper links use `static/images/paper-note.svg`, an original smiling-paper
illustration with a cream page, mint folded corner, and simple navy face.
It matches the software illustration's outline and compact size, with `Project`
alternative text and descriptive project short names such as Agentic RAG,
Multi-Hop RAG, PUAudit, AURA and ragR. Hover labels show the full paper titles.

Group talk and award links use `static/images/talk-microphone.svg` and
`static/images/award-medal.svg`, original smiling mint-microphone and gold-medal
illustrations made for this site. They share the paper/software icons' navy
outlines, pastel accents, transparent backgrounds, and 1em inline sizing. The
decorative images have empty alternative text; the bracketed T/A links have
descriptive accessible names including the student, title, and event.

Publication Poster and AI Podcast links use
`static/images/publication-poster-kawaii.png` and
`static/images/publication-podcast-kawaii.png`. These transparent mascots were
made with the built-in image-generation tool, using the site's Reference Letter,
Grant Radar and Faculty Scout artwork as style references: cream characters,
cocoa outlines, pastel mint/coral accents and smiling faces with pink cheeks.
Each decorative image sits alongside the paper's other link icons at the same
size, enclosed in square brackets with a short text label and no background or border. Its link names the
paper and announces that the resource opens in a new tab. Podcast labels
identify AI-generated discussion and link to the original YouTube page.

## Publication mascot prompts (29 November 2026)

Built-in image generation, transparent background. Style reference images:
`grant-radar-kawaii.png`, `reference-letter-kawaii.png`, `faculty-scout-kawaii.png`.
Generated PNGs were downscaled to 160 × 160 pixels for the site while retaining alpha.

### Podcast

Use case: logo-brand. Asset type: a small website icon in an existing kawaii academic mascot family. The three supplied images are STYLE REFERENCES only: Grant Radar, Reference Letter, Faculty Scout. Match their warm cream body, thick cocoa-brown hand-drawn outlines, simple brown dot eyes, small curved smile, peach-pink blush, rounded stubby hands and feet, pastel sage/mint and pale coral accessories, subtle watercolor/paper texture. A single centered character, close crop with modest padding, clean readable silhouette at 40px. No text, letters, labels, watermark, frame, background, or cast shadow. Truly transparent background. Create a NEW PODCAST mascot: a smiling cream rounded microphone character with pale mint over-ear headphones, a few simple cocoa microphone-grille lines above its face, two small cream hands and feet. Keep it simple, adorable, and clearly recognizable as audio/podcast, with the same friendly face as references.

### Poster

Use case: logo-brand. Asset type: a small website icon in an existing kawaii academic mascot family. The three supplied images are STYLE REFERENCES only: Grant Radar, Reference Letter, Faculty Scout. Match their warm cream body, thick cocoa-brown hand-drawn outlines, simple brown dot eyes, small curved smile, peach-pink blush, rounded stubby hands and feet, pastel sage/mint and pale coral accessories, subtle watercolor/paper texture. A single centered character, close crop with modest padding, clean readable silhouette at 40px. No text, letters, labels, watermark, frame, background, or cast shadow. Truly transparent background. Create a NEW POSTER mascot: a smiling cream research poster-board character with rounded corners and two tiny cream feet. A pale coral header strip and just three simple mint and yellow diagram blocks indicate a research poster without any readable text. Face centered on board, little hands on the sides, one holding a short brown presentation pointer. Keep it simple, adorable, recognizable as a research poster, with the same friendly face as references.
