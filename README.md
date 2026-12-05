# Physics Lab — Practical Physics Experiments Site

A static, dependency-free study site (three files: `index.html`, `style.css`, `script.js`) for the
assigned second-year practical physics experiments. English UI (LTR), warm charcoal/graphite and
warm-white theme with gold, amber, copper and violet accents (no green), inline SVG atom logo,
hash routing, per-experiment PDF links, transcribed recorded readings, a results-check calculator,
no user accounts, and an optional AI explanation served only through a secure backend endpoint.

## Files

```
index.html                     main page (links style.css, loads script.js with defer)
style.css                      all styling (warm palette, logo styles, table styles)
script.js                      site logic: data, calculators, routing, AI hook
assets/
  lab-manual-first-term.pdf    the full experiments manual (from «تجارب الترم الاول.pdf»)
  experiment-em1.pdf … wa7.pdf per-experiment PDF extracts (only that experiment's pages)
  lab-recorded-readings.pdf    the scanned handwritten record sheets (from «جداول.pdf») — data source, NOT the manual
  em1.jpg, em2.jpg, …          figures extracted from the manual
README.md                      this file (setup notes)
```

Deploy: upload the whole folder to a GitHub Pages repository. All asset references are **relative**
(`assets/...`) and internal navigation uses **hash links** (`#/experiment/em1`), so the site works at
any sub-path, e.g. `https://<user>.github.io/my-project/`.

## 1) Experiments and sources

| ID | Experiment | Manual pages | PDF extract | Recorded sheet (جداول.pdf) |
|----|------------|--------------|-------------|------------------------------|
| em1 | Magnetic field of a Helmholtz coil | pp. 5–8 | `assets/experiment-em1.pdf` | page 4 |
| em2 | Determination of the Earth's magnetic field | pp. 9–15 | `assets/experiment-em2.pdf` | page 2 |
| em6 | The tangent galvanometer (TG) | pp. 37–40 | `assets/experiment-em6.pdf` | page 5 |
| wa1 | The physical (compound) pendulum | pp. 42–51 | `assets/experiment-wa1.pdf` | page 7 |
| wa3 | Diffraction of light at a single slit | pp. 69–76 | `assets/experiment-wa3.pdf` | page 6 |
| wa4 | Diffraction grating | pp. 77–83 | `assets/experiment-wa4.pdf` | page 1 |
| wa6 | Newton's rings | pp. 90–95 | `assets/experiment-wa6.pdf` | page 8 |
| wa7 | Michelson interferometer | pp. 96–101 | `assets/experiment-wa7.pdf` | page 3 |

Manual page numbers are the **printed** page numbers in the manual. Each experiment page links to
its own PDF extract (only that experiment's pages) and to the full manual.

### About the recorded readings

The "Recorded lab readings" tables on each experiment page were transcribed from the scanned
handwritten sheets «جداول.pdf» (matched to experiments by the handwritten sheet titles; the
Newton's rings sheet has no title and was matched by its content). Policy followed strictly:

- Only values actually written on the sheets — or resolved from the correction images supplied by
  the project owner — are shown. **Nothing was invented, estimated or silently corrected**; the
  correction images were read cell by cell and transcribed as displayed.
- Cells that were previously shown as `unclear` have been replaced with the corrected values read
  from the supplied correction images. Cells left blank on the sheet show `—`. The notes below each
  table still describe which readings were ambiguous in the original scan.
- Columns computed on the sheet from measured values (tanθ, cotθ, sinθ, D², means, …) are marked
  "(calculated)".
- The original scanned sheet is one click away ("View the scanned sheet (PDF)") for verification.

## 2) No user accounts

This site has **no user accounts, no sign-in and no sign-up**: there is no account UI, no
authentication route and no account-dependent feature in the code. Every visitor can browse,
search, read, run the calculators and use the AI explanation without an account, and no personal
data is collected or stored.

## 3) AI explanation (optional, secure backend only)

The "Explain this review with AI" button sends the current experiment's equations, the user's
entered readings and the computed outputs to `CONFIG.AI_PROXY_URL` — a backend endpoint you run
(e.g. a Supabase Edge Function). **No AI key is ever placed in the browser**, and no personal data
(email/phone) is sent.

```js
AI_PROXY_URL: 'https://YOUR-PROJECT.supabase.co/functions/v1/ai-review',
```

Example Edge Function sketch (`supabase/functions/ai-review/index.ts`): read the JSON body, call
your AI provider using a server-side secret, and return `{ "text": "…" }` (fields `explanation` or
`message` are also accepted). Keep the provider key in the function's secrets
(`supabase secrets set ...`), never in this repository.

**Behaviour when AI is not configured or fails** (this is intentional and honest):

- The button is disabled until a calculation succeeds; clicking it with no data asks the user to
  enter readings and calculate first.
- With no `AI_PROXY_URL`, the panel states plainly that no AI request was made and **no AI reply is
  shown**, and offers a clearly-labelled **non-AI fallback summary** ("NOT AI — site calculator")
  generated deterministically from the site's own calculator.
- On network/timeout errors it reports the failure and never fabricates a reply.

## 4) Quality checklist (verified before delivery)

- No console or page errors on every route.
- English LTR on desktop and mobile; wide tables scroll horizontally.
- All 8 experiment hash routes and calculators preserved (same IDs, same equations).
- Recorded-reading tables appear on the correct experiment pages; previously unclear cells were
  filled from the supplied correction images, nothing invented.
- No sign-in, sign-up, account or "Save to my log" feature remains anywhere in the site.
- The empty "Result table from the manual and reference value" section was removed from every
  experiment page (measurement data, calculators and review features are untouched).
- AI button explains status honestly and scrolls to the explanation panel below the results.
- Full-manual and per-experiment PDF links open the correct files; scanned-sheets PDF is labelled
  as data, not as the manual.
- Relative paths verified under a `/my-project/`-style sub-path.
