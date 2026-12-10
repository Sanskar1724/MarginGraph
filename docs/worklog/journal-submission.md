# Journal submission (2026-12-10)

**Goal (San):** get the MarginGraph paper published in a journal, so it is no longer only a preprint.
San clarified that the "preprint" wording stays until a journal accepts the paper; nothing was relabelled.

## Shortlist (checked on the web, 2026-12-10)

Figures come from the journals' own pages where they could be read, otherwise from the named third-party page.
"Free route" means the subscription route of a hybrid journal: no fee to publish, the article sits behind the publisher's paywall, and the preprint on GitHub stays free to read.

| Rank | Journal (publisher) | Fit | Indexing / quartile | Cost to publish | Speed | Peer review | Preprint on GitHub OK? |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | **Electronic Commerce Research and Applications** (Elsevier) | Best: e-commerce recommenders, pricing and profit are its core topics | SCIE + SSCI, JCR Q1 (Business; CS Information Systems; CS Interdisciplinary Applications); IF 6.8, CiteScore 12.0 | **Free** on the subscription route; gold OA about USD 3,210 (OpenAlex estimate) | First decision after review about 81 days; submission to acceptance 266 days (median) | Not confirmed: the guide for authors page could not be read | Yes. Elsevier: "Authors can share their preprint anywhere at any time" |
| 2 | **Expert Systems with Applications** (Elsevier) | Good: applied ML + optimisation systems; very broad | SCIE, Q1; IF 9.4 | **Free** on the subscription route; gold OA USD 3,630 | About 5 days to first decision, about 147 days to acceptance with one revision | **Double-anonymised** | Yes (Elsevier policy), but the review copy must be anonymised |
| 3 | **Electronic Commerce Research** (Springer) | Good: e-commerce technology and economics | Q1/Q2 depending on category; 5-year IF 4.3 (2022 figure) | **Free** on the subscription route; OA about USD 2,890 (OpenAlex estimate) | About 27 days to first decision | Not confirmed | Yes (Springer Nature: preprints unrestricted) |
| 4 | **Decision Support Systems** (Elsevier) | Fair: wants a clear managerial / IS contribution, not mainly ML results | SCIE + SSCI, Q1; IF 7.5, CiteScore 13.5 | **Free** on the subscription route | Submission to acceptance 285 days | Not confirmed | Yes (Elsevier policy) |
| 5 | **J. of Theoretical and Applied Electronic Commerce Research** (MDPI) | Good: has a data science / e-commerce analytics section | SSCI + Scopus; JCR Q2 (Business), CiteScore Q1; IF 4.5 | **Paid**: fully open access, APC not shown on the pages read; waivers on request | About 21 days to first decision, about 5 days acceptance to publication | Not confirmed | Yes |

Also considered: **ACM Transactions on Recommender Systems** (best topic fit of all). ACM went fully open access in 2026, so every article pays an APC: USD 1,450 without an ACM member co-author (USD 950 with one), with a 50% discount for World Bank lower-middle-income countries such as India. Not free, so not on the shortlist.

## Recommendation

Submit to **Electronic Commerce Research and Applications** on the free subscription route.
It is Q1 in SCIE and SSCI, the topic is its centre, it costs nothing, and Elsevier allows the GitHub preprint.
If it is rejected, send it next to Expert Systems with Applications, then Electronic Commerce Research.

## Odds and what would raise them

- A single student author is not a problem for these journals; the evidence is what gets judged.
- The weakest point a reviewer will raise: unit cost and stock are **simulated** in the UCI, Olist, Dunnhumby and Instacart results.
  The AdventureWorks run (PR #23) uses the data's own cost, price and stock (Hit@10 80.8% vs 75.4%; MILP λ=0.5 +59% add-on profit for -2.2 pts hit; 30-day sim $80,898 vs $39,240) and is **not in the paper yet**. Adding it as a section directly answers that objection.
  It is Microsoft sample data, so the paper must say it is synthetic sample data with real-looking cost, not a live store.
- No online A/B test. Say so in Limitations (already there) and frame the work as offline + simulation evidence.

## Things to know before submitting

- **Double-anonymised review (ESWA, possibly ECRA):** the public GitHub PDF is allowed, but the submitted file must drop the author name, MITAOE, e-mail and the GitHub link, and the repo must not be cited by name in the review copy.
- **Elsevier requires a generative-AI declaration** in the manuscript when AI tools were used in writing. The "Use of AI tools" section was removed from the GitHub paper at San's request; an Elsevier submission still needs the short declaration statement.
- **After acceptance:** Elsevier lets the preprint stay public; add the DOI and "published in ..." to it. The published PDF itself cannot be posted. The accepted manuscript can be posted after the journal's embargo under CC BY-NC-ND.
- **Format:** Elsevier `elsarticle` LaTeX template, highlights (3-5 bullets, each at most 85 characters), keywords, CRediT statement, data-availability statement, conflict-of-interest declaration. A 21-page `elsarticle` version (targeted at ESWA) exists as a PDF in the project files (`paper-q1/MarginGraph_Q1_journal.pdf`), but its LaTeX source was not saved, so it has to be rebuilt from `paper/main.tex`.

## Sources

- ECRA metrics: <https://www.sciencedirect.com/journal/electronic-commerce-research-and-applications/about/insights>, <https://www.peeref.com/journals/2452/electronic-commerce-research-and-applications>, <https://www.journalmetrics.org/journal/electronic-commerce-research-and-applications>
- ESWA: <https://manusights.com/blog/expert-systems-with-applications-submission-guide>
- DSS: <https://www.sciencedirect.com/journal/decision-support-systems/about/insights>
- Electronic Commerce Research: <https://westland.github.io/ecr-journal/electronic-commerce-research>, <https://www.journalmetrics.org/journal/electronic-commerce-research>
- JTAER: <https://www.mdpi.com/journal/JTAER>
- ACM APCs: <https://www.acm.org/publications/policies/policy-on-geographic-apc-waivers-and-discounts>
- Elsevier preprint policy: <https://www.elsevier.com/about/policies-and-standards/sharing>
- Preprint policies by publisher: <https://en.wikipedia.org/wiki/List_of_academic_publishers_by_preprint_policy>

Pages that could not be read (fetch errors): the ECRA and ESWA guides for authors, the ECRA open-access options page, and Springer's pages for Electronic Commerce Research.
