# Limitations

Stated up front, not buried:

1. **n = 2 sites, one owner, one market.** This is a strong signal, not a
   statistical law. Two data points cannot support broad claims about "how AI
   citation works" in general — only about what happened to these two sites,
   under one owner's full control, in one geographic market (Canada), in this
   specific window.

2. **This measures Microsoft Copilot and its partners only.** It does not
   measure ChatGPT, Perplexity, Gemini, Google AI Overviews, or Grok — none of
   which currently expose citation-level data to publishers. Behavior on
   those engines may be similar, different, or the opposite. Anyone who
   claims certainty about cross-engine behavior from Bing data alone is
   guessing.

3. **Same-owner control is a confound, not just a feature.** Because both
   sites share an owner, there were no competing stakeholders, no committee
   approvals, and no legacy technical debt on the newer site. A business
   without that level of control over its own site should expect slower or
   messier results than HomeCalc's curve shows.

4. **The dataset publishes outcomes, not method.** This package tells you
   *what* got cited, *how much*, and *how fast* — it does not explain *how*
   the HomeCalc pages were built or structured to earn those citations. That
   is a deliberate line: the method is what Hami Tahm is paid to apply to
   other businesses, and publishing it here would give it away for free.

5. **Citations are not traffic.** The `05_commercial_reality.csv` file exists
   specifically to show this: the single most-cited page in the entire study
   (6,500 AI citations) produced 24 Google clicks over the same three-month
   window. A large citation count should not be read as a proxy for business
   results without checking what happens after the citation. (An earlier
   version of this file also claimed a specific lead count for this page;
   that claim was removed before publication because it had no traceable
   source — see DATA_DICTIONARY.md.)

6. **This is a selected sample, not a full export.** The "most cited pages"
   and "top queries" tables show the leaders, not every page or query that
   received at least one citation. The full per-page export is available on
   request (Hami@Hamitahm.com) for anyone who wants to verify or extend this
   analysis.

7. **Bing's own figures are aggregated and sampled, not a raw log.** This is
   a limitation of the source, separate from #6 above. Bing's AI Performance
   report groups related prompt activity into "grounding queries" — these are
   aggregated categories, not verbatim end-user prompts — and Bing describes
   the underlying reporting itself as sampled and aggregated, not a complete
   record of every citation event. This dataset publishes those figures
   faithfully; it cannot de-aggregate what Bing itself aggregates.
