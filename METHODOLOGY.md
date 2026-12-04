# Methodology

## Source

Every citation figure in this dataset was read directly from **Bing Webmaster
Tools → AI Performance** (Microsoft's report covering Copilot and its
partners), with the site selector confirmed for each domain before reading
any number. Click, impression, and position data (used only in
`05_commercial_reality.csv`) came from **Google Search Console** for the same
window.

Nothing in this dataset is modelled, estimated, or projected. Every figure is
a number that was visible on a console screen on the pull date below.

## Window and pull date

- **Window:** April 25, 2026 – July 25, 2026 (trailing 3 months)
- **Pulled:** July 27, 2026
- Both sites were read on the same day, on the same trailing-window setting,
  so the comparison is apples-to-apples.

## What "citations" means here

Bing's AI Performance report counts instances where Microsoft Copilot (or a
partner surface using the same grounding data) cited a page from the site as
a source when answering a user's prompt. It is **not** a ranking signal, a
backlink, or a click — it is a count of "this exact page was used as a
grounding source."

## Rounding

Bing displays its own rounded figures for larger numbers (e.g. `1.7K` instead
of an exact integer). Where the console showed a rounded display value, this
dataset publishes that same rounded value rather than a de-rounded estimate,
so it never implies more precision than the source actually gave.

## Same owner, disclosed

Both sites in this study are owned and operated by the same person (Hami
Tahm). This is disclosed deliberately — see `LIMITATIONS.md` for what that
means for how this data should and shouldn't be used.
