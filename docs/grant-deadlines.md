# Grant Radar homepage widget

The Home panel contains a native details/summary dropdown, closed by default.
Its heading shows a custom kawaii calendar emoji and the nearest deadline; opening
it reveals the three-item list and the Full list link. Keyboard Enter/Space
toggles the native control without JavaScript. Keep the green ongoing and
rose past-due links pointed at the matching list anchors. The widget uses local
funder logos and the existing Georgia State mark. Eligibility and official
sources expand independently. Last Update shows the New York build date.
The reviewed field in the data file remains the source verification date.

The Home panel displays the next three public faculty funding deadlines, ordered
by their cutoff. Full list opens `https://chikuang.github.io/grant-radar/`.
Titles open the relevant public row with `#grant=ID`. GSU and Georgia entries
link directly to their official notices. The Georgia and Canada shortcuts open
the public directory filtered by region. The Canada view can narrow results to
faculty based abroad. Keep host, partner and eligibility conditions visible.
Neither page requests an account or profile.

`data/grant_deadlines.json` is the reviewed public subset of Grant Radar's curated
catalog. Update this file when funding calls change, then rebuild Hugo and publish
the corresponding output. The widget recomputes upcoming dates on page load,
once per minute while visible, and when returning to the page. It does not search
for new calls or automatically import catalog changes from the private app.

Keep the widget and the entire public catalogue within the same non-sensitive
academic scope. Exclude biological, medical, military, surveillance, weapons,
offensive security, cryptanalysis and other sensitive calls, including past
rounds, related links and tags. Check the full record before publishing.
Remove obsolete mirrored scripts containing excluded records when replacing
the build. Keep unrelated website files intact.

Only announced faculty deadlines are included. Exclude rolling or unannounced
cycles, student-only awards, calls with unmet earlier requirements, and
opportunities with unconfirmed host or appointment conditions.

The December 28 review puts Microsoft AI Economy Institute (December 31,
6 pm Pacific), GSU Cycle 2 (January 13, 11:59 pm, zone to confirm) and NSF
Major Research Instrumentation (January 29, 5 pm at the submitting institution)
first. For MRI the January 4–29 window requires shared instrumentation and
institutional support. No earlier letter of intent is required.

NOAA's February 9 climate prediction call allows full proposals without the
optional November letter. Affordable Learning Georgia Round 31, Georgia Sea
Grant coastal forecasting and NSF CAREER follow. Keep the Georgia pre-proposal
and GSU deadlines date-only until their zones are confirmed.

The two February 1 IMS travel awards are for specific career stages and
meetings. Keep these in the directory, alongside the Maximize ACCESS compute
window, student fellowships, conditional host routes and rolling compute.

For each record:

- `date` is the official calendar day in `timezone` (an IANA time zone).
- `expires_at` is the confirmed cutoff converted to UTC. Daylight saving time
  must be considered for that particular date, not today's offset.
- For `date_only: true`, `expires_at` is the start of the next day in the funder's
  zone, solely for removing the card. It is **not** an asserted submission time;
  the visible timing must tell readers to confirm the cutoff.
- Keep official source links and the overall `reviewed` date current. Never
  extrapolate an annual deadline when the next call has not been announced.

Hugo renders an initial selection for readers without JavaScript and labels it
as the latest build's snapshot. JavaScript removes expired cards, promotes the
next known date, and shows an empty message when the reviewed list is exhausted.
It never fabricates replacement deadlines just to fill three rows.

Run `node tests/grant-deadlines.cjs` for cutoff, ordering, and date-zone checks.
Build into a temporary directory with `hugo --destination /absolute/temp/path`.
Publish the generated widget wherever Home is embedded (root, Publication,
Software, Teaching, Group and Resource). Preserve other content on each page.
When changed, also publish `css/grant-deadlines.css` and
`js/grant-deadlines.js`; preserve the separately maintained courses and CV files.

The original transparent mascot was generated with the built-in image generation
tool. Its optimized 160px PNG is `static/images/grant-radar-kawaii.png`.

## Public list

Both GitHub addresses serve the same public, read-only list. Maintain the
independent catalogue in `chikuang/grant-radar-public` under `lib/catalog.ts`.
Check award labels against full amounts and preserve verification dates unless
the official sources were checked. Run `npm test` and `npm run build`, then
publish the source and `docs/` together on that repository's main branch.

Copy its relative-path build from `docs/` (index, referenced assets, `funders/`
logos, favicon and mascot) to `static/grant-radar/` here and `grant-radar/` in
the Pages checkout. Verify local logo paths on both sites. Unrecognised funders
display their names alone. Keep the homepage dropdown, review the three faculty dates
and test the row links. Check both published lists without an account.
Do not deploy the retired sign-in portal or include a private backend,
profile, personal recommendations, browser records, notes or credentials.
