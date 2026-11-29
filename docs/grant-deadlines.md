# Grant Radar homepage widget

The Home panel contains a native details/summary dropdown, closed by default.
Its heading shows a custom kawaii calendar emoji and the nearest deadline; opening
it reveals the full three-item list and the Open app link. Keyboard Enter/Space
toggles the native control without JavaScript.

The Home panel displays the next three public faculty funding deadlines, ordered
by their cutoff. Every title and the Open app link opens the existing private
Grant Radar workspace through `https://chikuang.github.io/grant-radar/`;
its usual sign-in and access rules still apply. The widget
never requests profile data, proposal notes, tracked items, or private reminders.
It is a public opportunity list, not a synchronized view of saved proposals.

`data/grant_deadlines.json` is the reviewed public subset of Grant Radar's curated
catalog. Update this file when funding calls change, then rebuild Hugo and publish
the corresponding output. The widget recomputes upcoming dates on page load,
once per minute while visible, and when returning to the page. It does not search
for new calls or automatically import catalog changes from the private app.

Only announced faculty deadlines are included. Rolling programs, unannounced
cycles, student-only awards, and calls requiring an unmet earlier application
stage are excluded. Amazon's Fall 2026 tracks are grouped because a PI can
submit one proposal per call period. Eligibility still depends on each call.

The November 29 review preserves all four closed Amazon Fall 2026 tracks and
previously closed rounds in the catalogues with their original dates. Microsoft
AIEI extended its deadline from November 30 to December 31 at 6 pm Pacific.
Expired dates are excluded from this widget, and saved proposal dates in either
app are never changed by a catalogue refresh.

The next three faculty dates are Microsoft AIEI (December 31, 6 pm Pacific),
GSU (January 13; cutoff time unpublished) and NSF MRI (January 29, 5 pm Eastern).
MRI's January 4–29 window is explicitly announced in NSF 27-500, which removes
organisational proposal limits and requires neither an LOI nor a preliminary
proposal. A shared instrument, institutional operating commitment and GSU routing
are still required; general-purpose equipment is not eligible. Microsoft needs
a policy-relevant AI/work project and workshop commitments. NIH R21 (February 16,
new applications) and CAREER remain queued after these dates.

Simons Travel Support is excluded until the mathematics-department, tenure and
other-funding restrictions are confirmed. Simons Empire AI needs a consortium
lead; Math+AI funding needs an eligible established institute. GADRC's November
30 LOI is catalogued separately but GSU participation remains unconfirmed; its
January 10 invited full application cannot replace the required LOI stage.
NSTC recruitment requires a Taiwan host and a substantial approved leave
arrangement. Swiss AI needs a qualifying Swiss partner and is rolling. Student
awards, OLCF/Neocortex rolling compute and monthly/quarterly review batches are
excluded from this faculty widget. NSF Future CoRe uses review targets rather than
hard deadlines. CloudBank ACCESS and NIH Cloud Lab are ongoing services;
Nebius PhD fellowship now confirms January 15 but remains student-only, as does
NSTC–DAAD summer research. IBM Goldstine is for eligible recent PhDs; Simons
Scientific Software requires a newly created faculty position. Both are excluded.
The separately announced 2027 AI Datasets and AI Infrastructure Hubs records
preserve their closed 2026 rounds; neither displaces the nearer widget dates.
NSERC Alliance International closed November 25 and has no announced 2027 date.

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
Publish relevant generated pages plus `css/grant-deadlines.css` and
`js/grant-deadlines.js`; preserve the separately maintained courses and CV files.

The original transparent mascot was generated with the built-in image generation
tool. Its optimized 160px PNG is `static/images/grant-radar-kawaii.png`.

## App address

`static/grant-radar/` contains the production interface at
`https://chikuang.github.io/grant-radar/`. It does not redirect. The same app
interface handles discovery, student resources, proposal editing, reminders,
and calendar downloads at the GitHub address.

Select Sign in with ChatGPT. Sign-in uses the same tab and returns to the fixed
GitHub app address. Single-use PKCE codes become revocable, time-limited sessions;
the interface does not open a persistent connection window. Profiles and
proposals remain in the existing cloud database, and every data endpoint
restricts access to the configured owner. GitHub receives only the interface
bundle, never private defaults, records, or backend credentials.

The private Grant Radar source owns `github-portal/`. Build it with its
`vite.github.config.ts` and copy only `github-portal-dist/` here and to the Pages
repository. The authenticated API requires a public Sites gateway; the separate
application owner restriction remains mandatory. Do not change the Sites access
setting without the user's explicit approval. Deploy the owner-protected
backend before publishing this interface.
