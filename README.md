# LinkedIn Credibility Analyzer & Content Prioritizer

A **100% client-side** decoder for LinkedIn's `Inferred Credibility Scores.csv`.
Drop in your data archive export, see what LinkedIn actually thinks you're
credible for, catch the topic tags it got wrong, and decide what to publish
next — without a backend, an account, or a single byte leaving your browser.

**Live demo:** https://craftypixeldesigns.github.io/linkedin-credibility-decoder/

Built by [Carrie Mah](https://carriemdesigns.com) — Staff Product Designer &
Design Manager.

---

## What it does

| Step | What you get |
| --- | --- |
| **01 · Data** | Drop your `Inferred Credibility Scores.csv` (raw LinkedIn export *or* a long-format CSV). Parsed locally with `FileReader` / `TextDecoder`. A Steve Aoki sample is preloaded so you can kick the tires first. |
| **02 · Snapshot** | A credibility dashboard: notability tier, strongest expertise (x/20), top "known for" tags, notability dimensions, and duplicate topic labels that were silently split by LinkedIn's per-export renames. |
| **03 · Goal & Gaps** | Set the positioning goal you actually want, then read the ranked gap list — every gap points at the one signal that closes it. |
| **04 · Pillars & Rubric** | Three content pillars derived from your anchors + gaps, plus a 30-point idea rubric (6 dimensions × 5) that scores any draft hook and tells you to ship, sharpen, or skip. |
| **05 · Headline & AI** | Headline/About drafts, a copy-paste positioning prompt, an evaluator prompt, and a downloadable **PNG snapshot card** + LinkedIn post copy rendered on a `<canvas>`. |

## Privacy-first architecture

There is no server. This repo is two static files:

```
index.html    # markup + all app logic (parser, scoring, canvas export)
decoder.css   # design tokens, reset, components, dark mode
```

- The CSV is read with the browser's `FileReader` API and never leaves the tab.
- No analytics, no cookies, no third-party scripts, no network calls after load.
- The only external requests are Google Fonts (`Poppins`, `Inter`, `Caveat`).
- The only thing persisted is your light/dark preference in `localStorage`.
- "Export" writes a PNG via `canvas.toBlob()` straight to your downloads folder.

Verify it yourself: open DevTools → Network, load a CSV, and watch zero requests
fire.

## How to export `Inferred Credibility Scores.csv` from LinkedIn

1. **Use a desktop browser.** The full archive option is hidden on mobile.
2. Click **Me → Settings & Privacy**.
3. Open **Data privacy** (left rail) → *How LinkedIn uses your data*.
4. Click **Download your data** → **Request archive**.
5. Choose **Download larger data archive**. Individual checkboxes leave the
   credibility scores out.
6. Wait for the **second** email — *"Your full LinkedIn data archive is ready!"*
   The first email only contains a partial installment.
7. Download within 72 hours, unzip it, and grab
   `Inferred Credibility Scores.csv`.
8. Drop that file into the tool.

> LinkedIn starts trimming fields from its data export in **December 2026**.
> Pull your archive before your full credibility scores disappear from it.

The tool also accepts a long-format CSV (`snapshot_date, subject_type,
subject_id, subject_label, signal_key, value, scale`) — one measurement per row —
which is what you want if you plan to diff exports over time. See
`sample-scores.txt` in the parent project for the full recommended data model.

## Run it locally

No build step, no dependencies:

```bash
git clone https://github.com/craftypixeldesigns/linkedin-credibility-decoder.git
cd linkedin-credibility-decoder
python3 -m http.server 8000
# then open http://localhost:8000
```

Opening `index.html` directly with `file://` also works.

## Notes

- Dark mode follows `prefers-color-scheme` and remembers an override.
- Everything is keyboard accessible, with a skip link and visible focus rings.
- The 30-point rubric, the goal/gap engine, and the CSV parser are all plain
  vanilla JS in `index.html` — read them, fork them, disagree with them.

## License

MIT © 2026 Carrie Mah. See [LICENSE](./LICENSE).
