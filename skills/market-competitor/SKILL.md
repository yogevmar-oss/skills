---
name: market-competitor
description: Find what a competitor really charges (per seat, per licence, per contract) from public procurement records. Sources are US city, county, state and university quotes and purchase orders, UK G-Cloud price lists, UK and US federal contract awards, and Vendr buyer medians for private deals. Use it whenever the user asks how much a vendor or product really costs, real versus list price, contract value, cost per license or seat for an organisation, or competitor or market pricing research. That includes casual asks like "how much does Palantir charge", "SolidWorks cost per license for a US org" or "what do cities pay for Agentforce", even without the word "procurement". It starts with a light round of examples and checks the direction with the user before going deeper.
---

# Market competitor: what they really charge

The goal is real prices from documents: a number, its unit, who paid or published it, when, and a link. Marketing price pages are only context.

This works because public buyers have to be transparent:
- **US:** cities, counties, states and public universities post quotes, purchase orders and council packets.
- **UK G-Cloud:** every supplier on the framework publishes a pricing document for each service.
- **Awards:** UK awards appear on Find a Tender and US federal awards on USASpending.

The limit is that it only covers competitors who sell to the public sector, and the data lags. Vendr covers some private deals, as medians only.

## Light first, deeper only on request

The user wants to see early whether the direction is right. Long silent digging feels like wasted time to them, even when it ends well. So the work comes in two rounds, with a stop between them.

### Round 1: light probe

Aim for about 10 to 15 minutes and roughly 10 searches. The goal is 3 to 6 real examples plus a clear picture of which sources work for this competitor.

1. **Pin the target in one line:** the product, the region (US, UK or both) and the unit wanted (per seat per year, per licence, or contract total). If something is unclear, assume both regions and per-seat pricing, state the assumption, and carry on.
   - **Fit check:** does this competitor sell to governments, public universities or public agencies? Public records only cover public buyers. Marketing and ad-tech tools mostly sell to private companies (a Nov 2026 test on mobile attribution vendors found nothing in any public source). If the fit is doubtful, run Vendr first and only one or two public probes, and say up front that public records probably won't cover this competitor.
2. **List the names to search for** before searching:
   - the legal entity (for example "Notion Labs", "Palantir USG");
   - catalogue or SKU names, because contracts use those rather than the marketing name;
   - who resells to government in this category. Resellers differ by field, and a SaaS reseller list finds nothing for CAD. See the reseller table in `references/sources.md`, and spend one search on it if the category is new.
3. **Probe each source once,** using the exact queries and URLs in `references/sources.md`:
   1. UK price lists: Google `site:assets.applytosupply.digitalmarketplace.service.gov.uk "<name>"`.
   2. US documents: Google with `site:.gov OR site:.us OR site:.edu`, plus the reseller query.
   3. UK award values: Find a Tender.
   4. US purchase orders with line items: contracts.ok.gov.
   5. US federal awards: the USASpending API.
   6. Private deals: the Vendr marketplace page.

   Stop a source at its first 1 or 2 relevant hits. After one empty attempt, mark it empty and move on.
4. **Open at most 2 or 3 of the most promising documents** to get actual unit prices.
5. **Report in the format below, then stop and ask.** Do not start round 2 on your own.

**Round 1 report format:**

```
**Direction check: <competitor>.** <one sentence: does this work for them, and where>

| Price | Unit | Buyer | Date | Type | Link |
|---|---|---|---|---|---|

Buyer is the organisation that paid. A list price has no buyer: write "none (list price)" and name the price list under Type.
Type is one of: list price (<which list>), paid (contract or purchase order), award total, academic, Vendr median.
Leave out rows that don't say what a customer pays for a unit, such as credits sold at face value, £1 trials or £0 promotions.

Worked: <sources with hits>. Empty: <sources with nothing>.

Next round would:
- <2 or 3 specific steps, e.g. "pull 5 more US orders to get a min/median/max per seat">
```

End with one question: go deeper, and on which part?

### Round 2: only after the user says go

Deepen only the sources that hit:
- **Spread:** 5 to 10 more buyers. Compute the unit price for each and give the min, median and max.
- **Pricing model:** volume tiers, the discount table by contract size (G-Cloud 15 service pages show one), and add-ons priced as a percentage of net (for example, Salesforce Shield at 30% of the net price).
- **History:** older G-Cloud versions (the version is in the URL: g-cloud-12, 13, 14, 15) and older orders, to see whether the price moved.

Report it as the table, 3 to 5 findings, and the caveats. If the user will share it, offer to publish it as a page.

## Keeping the numbers honest

- **No invented or extrapolated prices.** When you compute a unit price, show the math, for example "303,882 USD / 205 users = 1,482 USD a year". (Write amounts as "USD 1,482" in this file: the skill loader treats a dollar sign followed by a digit as an argument slot.) The user may quote it in public.
- **Label every number:** list or paid, academic or nonprofit, currency, VAT, and the date the price applied. A research licence for a university is not what a company pays.
- **Say what you didn't find.** An empty source is a finding, and it tells the user where the method stops.
- **Name organisations, not people.** Purchase orders contain buyer names, emails and phone numbers; leave them out of the report.
- **Expect noise on big brands.** Searches return lawsuits, 10-K filings and activist reports. Add document words such as `quote`, `"order form"`, `"price list"`, `"purchase order"`, `"not to exceed"` or a SKU name, plus `after:2024-01-01`.

## When a document fights back

Allow one retry, then hand it over. If `pdftotext` returns nothing (a scanned file), if the server returns an "Access Denied" HTML page instead of a PDF, or if the PDF viewer freezes, give the user the link with one line on what is inside, and move on.

## Tools

- **Google operators** (`site:`, `filetype:`, `after:`, `OR`): run them in a browser, because plain web search tools don't honour operators reliably. Pull title, URL and snippet from the results page with a small JavaScript query instead of screenshots. Without a browser, use web search with plain terms and say that coverage is lower.
- **PDFs:** download with `curl` into a fresh folder in the scratchpad, then run `pdftotext -layout file.pdf -` and grep for the product name, `qty`, `unit` and `$` or `£`. The Read tool can render a short PDF when the table layout breaks.
- **USASpending:** use the `curl` template in `references/sources.md`.

## Reference

`references/sources.md` covers each source: exact queries and URLs, what it gives, its blind spots, real examples (as of Nov 2026), and resellers by category.
