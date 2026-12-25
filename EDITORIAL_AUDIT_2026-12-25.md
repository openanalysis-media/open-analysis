# OPEN ANALYSIS — Editorial Archive Audit

**Audit date:** 25 December 2026  
**Repository snapshot:** `main` at `3c3bb67ff3c10223959aab81bf08195e151ef354`  
**Status:** Initial diagnostic audit; not a certification of all published material.

## 1. Scope and method

The repository snapshot contains 90 HTML files: the homepage, 86 article pages and three public standards pages. The archive spans ten sections: Civilization, Foundations, Future of Humanity, Human Condition, Ideas, Literature, People, Planetary Future, Research and Years.

This first pass examined the repository tree and homepage structure; read the complete Editorial Policy, Corrections Policy and Research Standards; and inspected a cross-section of 15 article pages from research, contemporary literature, people profiles and year-in-review coverage. The sample included both long investigations and short profiles. This is a diagnostic sample, not a page-by-page verification of all 86 articles. No claim is made here that every statistic, quotation, URL or legal/medical statement in the archive has been independently rechecked.

## 2. What is already in place

- The archive has a coherent international remit and ten identifiable subject sections.
- The homepage links to the public Editorial Policy, Research Standards and Corrections Policy.
- The standards distinguish primary evidence, independent secondary reporting and interested sources.
- The policies explicitly reject invented credentials, fabricated quotations, promotional sourcing presented as independent evidence and fictional journalist biographies.
- The policies distinguish editorial research from formal academic peer review.
- The corrections framework distinguishes factual corrections, clarifications, updates and retractions.
- The inspected long-form investigations generally provide a substantial bibliography with direct links to institutional, academic, journalistic and organisational sources.
- Several recent investigations include methodological caveats and identify when figures are organisation-reported or datasets are not directly comparable.

## 3. Main findings and risks

### A. Claim-level traceability is the highest editorial priority

The Research Standards correctly require important factual claims to be linked to supporting evidence near the claim. In the sampled articles, source links were concentrated in the final “Sources and Further Reading” section. A bibliography is useful, but it does not consistently tell a reader which source supports a particular number, causal statement or contested account.

**Required action:** add claim-level links or numbered citations throughout the body, especially beside statistics, dates, causal claims, allegations, legal developments and descriptions of scientific findings. Keep the bibliography, but make it possible to trace the important claims without guessing.

### B. Some people profiles are too short for the journal’s stated research ambition

The sampled profiles of Mona Hanna-Attisha, Agnes Binagwaho and Salim Abdool Karim have substantially less analytical space than the major investigations. Short profiles are not inherently weak, but a 1,000–1,200-word treatment may not adequately examine a person's documented contribution, independent assessment, criticism, institutional context and limits of influence.

**Required action:** classify short pages honestly as concise profiles or expand only where reliable independent sources support a deeper treatment. Do not add length through repetition.

### C. Authorship presentation needs consistent implementation

The public policy says the publication will not invent journalist biographies or credentials and that editorial-desk work should be attributed to OPEN ANALYSIS Editorial Desk. The sample includes both desk bylines and individual-style bylines alongside desk labels. That can be legitimate only where responsibility is clear and the named person is a real, accountable author.

**Required action:** audit every byline. Use the Editorial Desk for unattributed collective work. Use an individual byline only for a real contributor who has accepted responsibility for the piece; do not create fictional author profiles or imply credentials that have not been verified.

### D. Independence of sources must be assessed, not inferred from link count

The FLIPEI case study usefully distinguishes organiser-reported attendance and sales figures from independent reporting and includes both the organisers’ account and the municipality’s stated rationale in the venue dispute. This is the right direction. The same discipline should be applied consistently: institutional, company, advocacy and project sources can establish what those organisations say, but do not independently prove the success or significance of their own work.

**Required action:** label interested and primary sources in context; seek independent corroboration for claims of impact, reach, success, controversy and historical significance.

### E. Technical discoverability remains incomplete

The inspected homepage and article pages did not contain canonical URL tags or JSON-LD structured data. The repository root at the audited snapshot did not contain a sitemap.xml or robots.txt. These are discoverability and search-engine clarity gaps, not evidence that the journalism itself is inaccurate.

**Required action:** establish one canonical URL pattern; add valid sitemap.xml and robots.txt; add suitable structured data (WebSite, Organization and Article/NewsArticle only where accurate); verify page titles, descriptions, language and social metadata. Do not add invented author entities or fake review ratings.

### F. Corrections policy has no verified public intake channel

The policy is appropriately candid that there is no monitored public corrections mailbox yet. This protects readers from being directed to an unattended address, but it also means the correction process is not yet operationally easy to use.

**Required action:** establish and test a monitored editorial contact channel before publishing an address. Add a clear contact route to the policy and article pages only after monitoring and response responsibility are assigned.

### G. A publication date is not a verification date

The standards already acknowledge that older pages may not have been re-audited. This distinction should be made visible on articles whose facts are time-sensitive, particularly health, technology, climate, policy and legal reporting.

**Required action:** use separate “Published” and “Last reviewed” dates. Add a review date only after a documented check; never backdate a review or imply that an automatic date update represents editorial verification.

## 4. Priority order

| Priority | Work | Why it matters |
|---|---|---|
| P0 | Claim-level citations for high-impact investigations | Lets readers verify consequential claims |
| P0 | Verify statistics, quotations, legal/medical claims and disputed events in the highest-risk articles | Reduces factual and reputational risk |
| P1 | Audit bylines and clarify responsibility | Protects author and editorial transparency |
| P1 | Add canonical tags, sitemap, robots and accurate structured data | Improves technical discoverability |
| P1 | Establish a monitored corrections contact | Makes accountability usable |
| P2 | Expand or relabel short profiles | Aligns depth with editorial ambition |
| P2 | Add documented review dates to time-sensitive work | Prevents stale claims from appearing current |
| P2 | Build real contributor profiles and external review relationships | Creates a verifiable editorial community |

## 5. Article-level audit protocol

Every article should be checked against the following record before it is marked reviewed:

1. **Identity and scope:** correct title, author responsibility, publication date, topic classification and clear public-interest rationale.
2. **Central claims:** list the material factual claims and connect each to the source that actually supports it.
3. **Source quality:** distinguish primary records, independent secondary sources and interested sources; check independence and source diversity.
4. **Numbers:** verify date, denominator, population, geography, unit, definition, method and uncertainty.
5. **People and contested issues:** verify names, roles, quotations and serious claims; include credible criticism and relevant responses.
6. **Analysis:** identify what the article adds beyond a summary; distinguish fact, interpretation and uncertainty.
7. **Links and metadata:** test every source URL, internal link, canonical URL and structured-data field.
8. **Decision:** mark as Reviewed, Needs citations, Needs fact-check, Needs update, Needs substantial rewrite or Retire/replace. Record reviewer and date.

## 6. Limits of this audit

This report records structural findings and patterns observed in a cross-section. It does not certify the factual accuracy of all 86 article pages. It does not constitute peer review, legal review, medical review or an external audit. A page should not be described as “verified” merely because it has a bibliography or has been included in this diagnostic sample.

The live Cloudflare deployment was not verified as part of this repository inspection. A successful GitHub merge is not proof that the live site has deployed the change.

## 7. Editorial conclusion

OPEN ANALYSIS has the foundations of a serious independent publication: a clear international scope, a growing body of substantive work and public standards that acknowledge the limits of the existing archive. Its next stage should be defined by traceability, verification and accountability—not by publication volume alone.

The most important improvement is straightforward: readers must be able to see exactly why the journal believes a consequential claim, where the evidence comes from, who is responsible for the article and how an error can be challenged.


## 8. Additional archive signals identified after the initial sample

A targeted comparison of six people-profile pages found two same-subject pairs that require editorial reconciliation:

- `people/mariana-mazzucato-common-good-economy.html` and `research/mariana-mazzucato.html` both profile Mariana Mazzucato’s work on public value, innovation and the entrepreneurial state.
- `people/ruha-benjamin-technology-inequality.html` and `people/ruha-benjamin.html` both examine Ruha Benjamin’s scholarship on technology, inequality and social imagination.

These may have different intended formats, but the archive should not make readers navigate overlapping profiles without a clear reason. The next review should compare their central arguments, unique reporting, sources and search intent, then either merge them into one stronger article or make the distinction explicit and cross-link them.

The same targeted check also found bylines that combine individual-style names with “Editorial Desk”. This is ambiguous under the publication’s own authorship policy. Each such byline must be matched to a real contributor who accepts responsibility for the article; otherwise it should be changed to OPEN ANALYSIS Editorial Desk. No conclusion about a person’s identity should be inferred from a pen name alone.
