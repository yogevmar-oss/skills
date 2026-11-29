# Sources for real competitor prices

The examples here are real finds as of Nov 2026, kept to show what a hit looks like. Check any of them before reusing it.

## Contents
1. UK G-Cloud price lists
2. UK contract awards (Find a Tender)
3. US documents through Google
4. US state purchase orders (Oklahoma)
5. US federal awards (USASpending)
6. Vendr (private deals)
7. Low value: skip in round 1
8. Resellers by category

---

## 1. UK G-Cloud price lists

**What it gives.** Every G-Cloud service has a "Pricing document" PDF, often the supplier's own price list with unit prices. G-Cloud 15 service pages also show a table of volume discounts by contract size.

**How to find it.**
- Google: `site:assets.applytosupply.digitalmarketplace.service.gov.uk "<product>"`, and add `pricing` if there are many results. This also finds G-Cloud 14 documents that the marketplace's own search no longer shows.
- Marketplace search: `https://www.applytosupply.digitalmarketplace.service.gov.uk/g-cloud/search?q=<one term>`. Use one term at a time, because `OR` returns nothing, and it covers only the current framework. On a service page, the pricing PDF is the link whose URL contains `pricing-document`.
- `site:.gov` never matches `gov.uk`, so US-style queries miss all of this.

**History.** The framework version is in the URL (`g-cloud-12` through `g-cloud-15`), so older lists can be compared with newer ones.

**Examples.**
- **Palantir** (G-Cloud 15, Jan 2026, [PDF](https://assets.applytosupply.digitalmarketplace.service.gov.uk/g-cloud-15/documents/92736/217236211507155-pricing-document-2026-01-29-1211.pdf)): platform licence £3,428,840 a year; engineer £175,000 per person per quarter; £66,000 per server core a year, the same as in their 2019 list; 0% volume discount.
- **Dassault 3DEXPERIENCE** (G-Cloud 14 document updated Feb 2026, [PDF](https://assets.applytosupply.digitalmarketplace.service.gov.uk/g-cloud-14/documents/718238/324277788767349-pricing-document-2026-02-17-1558.pdf)): CAD User £14,136 a year at list, £8,410 on deals above £30M list; most roles about 79% off on those deals.
- **Agentforce** through the reseller Arcus Global (G-Cloud 15, [PDF](https://assets.applytosupply.digitalmarketplace.service.gov.uk/g-cloud-15/documents/92207/641408832333863-pricing-document-2026-01-29-1108.pdf)): Public Sector add-on £88.42 per user per month at 1 to 99 users, £58.11 at 1,000+.

**Blind spots.** A reseller's list may only repeat public list prices. Enterprise tiers often say "price on request" (Notion did). G-Cloud lists consulting services for many products but not the licences themselves (SolidWorks wasn't listed at all).

## 2. UK contract awards (Find a Tender)

**What it gives.** Award notices with total value, supplier, duration and a short description. They seldom include seat counts, so they show the size of a deal rather than a unit price.

**How to find it.** Open `https://www.find-tender.service.gov.uk/Search/Results`, type the terms into the Keywords field and press "Update results" (the `keywords=` URL parameter is ignored). `OR` between terms works there. Notice links have the form `/Notice/<id>`.

Lower-value contracts are on Contracts Finder: `https://www.contractsfinder.service.gov.uk`.

**Examples.**
- UK Fusion Energy: 3DEXPERIENCE licences for 3 years, £16.9M, bought through G-Cloud 14 ([notice](https://www.find-tender.service.gov.uk/Notice/033654-2026)).
- UKRI: a Teamcenter + Solid Edge subscription for 3 years, £195,103 ([notice](https://www.find-tender.service.gov.uk/Notice/038885-2024)).

## 3. US documents through Google

**Queries.** Replace the placeholders; add `after:2024-01-01` to cut old documents.

```
filetype:pdf "<name>" quote site:.gov OR site:.us OR site:.edu
county quote "<name>" filetype:pdf
agenda "city council" "<name>" filetype:pdf
"<reseller 1>" OR "<reseller 2>" "<name>" quote filetype:pdf site:.gov OR site:.us OR site:.edu
site:.gov OR site:.us "order form" "<product name>" filetype:pdf
"<name>" "purchase order" site:.edu filetype:pdf
```

**Why `.us` and `.edu`.**
- Roughly three quarters of US cities and counties aren't on `.gov`. Examples are `state.wv.us` and `co.<county>.tx.us`.
- Public universities are big buyers, and Texas universities publish their purchase orders.

**Useful words** for council packets: `"not to exceed"`, `"sole source"`, `"purchase order"`, `"renewal"`.

**Examples.**
- **Texas A&M Corpus Christi, June 2025** ([PDF](https://www.tamucc.edu/finance-and-administration/financial-services/purchasing/sb20-assets/fy25/ab1040264-r1.pdf)): a SOLIDWORKS Premium network licence, bought outright, $6,295, plus 20 months of support for $2,370. This is academic pricing.
- **West Virginia, Dec 2025** ([PDF](https://www.state.wv.us/admin/purchase/Bids/FY2026/CRFP_0201_SEC2600000001_09.pdf)): a cost proposal with Agentforce lines. It is scanned, so hand the link to the user.
- **Penn State, FY 2024-25** ([PDF](https://www.pa.gov/content/dam/copapwp-pagov/en/education/documents/data-and-reporting/higher-education/stair-report/2024-25/pennsylvania%20state%20university%20stairs%20report%202024%E2%80%932025.pdf)): Pennsylvania's "STAIRS" reports list every vendor a state-related university paid in the year. MongoDB Inc. received 1,432,527 USD. These reports give an annual total per vendor and also cover Pitt and Temple. Find them with `"<vendor>" site:pa.gov stair report`.

**Blind spot.** Brand names return lots of noise, so lean on document words and SKU names.

## 4. US state purchase orders (Oklahoma)

**What it gives.** Purchase orders with line items: SKU, quantity and amount, from which a unit price can be computed. The portal launched in Nov 2026.

**How to find it.** Search `https://contracts.ok.gov/explore?limit=25&q=<term>`, then open each record (`/publications/<id>`) to see its line items.

**Example.** Medical Marijuana Authority, Nov 2025 ([order](https://contracts.ok.gov/publications/3ee167a4-1d66-4f34-9663-e7a60636927e)): Salesforce Public Sector Foundation, Unlimited Edition, 205 users for $303,882, which is $1,482 a year per user. Shield is billed as 30% of the net price.

**Blind spot.** It is one state's agencies only, so many products have no results (Notion, Palantir, SolidWorks and Autodesk all returned nothing). Other states have transparency portals too, so check whether one covers the competitor's customers.

## 5. US federal awards (USASpending)

**What it gives.** Total award value, agency, date and a description, and rarely a unit price. The recipient is often a reseller such as Carahsoft, so search descriptions by keyword as well as by recipient.

**Template.** Use `"recipient_search_text":["<company>"]` in place of `keywords` to search by recipient.

```bash
curl -sS -X POST "https://api.usaspending.gov/api/v2/search/spending_by_award/" \
  -H "Content-Type: application/json" \
  -d '{"filters":{"keywords":["<product>"],"award_type_codes":["A","B","C","D"],
       "time_period":[{"start_date":"2024-10-01","end_date":"<today>"}]},
       "fields":["Award ID","Recipient Name","Award Amount","Awarding Agency","Description","Start Date","generated_internal_id"],
       "sort":"Award Amount","order":"desc","limit":10,"page":1}'
```

The page for an award is `https://www.usaspending.gov/award/<generated_internal_id>`.

**Example.** Palantir: $637.6M for the Maven Smart System task order (Oct 2025).

## 6. Vendr (private deals)

**What it gives.** The median annual contract value, the number of purchases and the low-to-high range, at `https://www.vendr.com/marketplace/<slug>`. The slug is usually the company name in lower case.

**Where the numbers come from.** More than 95% are contracts submitted by companies that use Vendr. They are real paid prices, but skewed toward Vendr's own customers, and only medians are shown. The text below the headline numbers is generic guidance, so trust the headline numbers.

**Examples.** Notion: median $58,944 a year from 252 purchases. Salesforce: median $77,037 a year from 2,588 purchases.

**Blind spot.** Many enterprise and government-focused vendors have no page at all (Palantir has none).

## 7. Low value: skip in round 1

- **OMNIA Partners and Sourcewell cooperative contracts** list only a discount off list per manufacturer (for example, Carahsoft's OMNIA contract gives Salesforce and Notion 2%). That is a floor, not a price.
- **GovSpend, HigherGov and GovWin** are paid tools. This skill sticks to free public sources, so leave them out unless the user asks for them.

## 8. Resellers by category

| Category | US public sector | UK |
|---|---|---|
| SaaS and cloud | Carahsoft, SHI, CDW-G, Immix | Insight, Phoenix Software, and the vendor's own G-Cloud listing |
| Salesforce | Carahsoft | Arcus Global, Insight |
| CAD (SolidWorks) | GoEngineer, Hawk Ridge Systems, TriMech, DASI Solutions | Solid Solutions |
| Siemens PLM (Teamcenter, Solid Edge) | Siemens partners | Emixa |
| Dassault 3DEXPERIENCE | Dassault direct and partners | Dassault Systèmes UK direct, Technia |

If a category isn't listed, spend one search on "<product> reseller government" before running the reseller query.
