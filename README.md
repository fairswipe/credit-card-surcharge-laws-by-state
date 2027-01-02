# U.S. Credit Card Surcharge Laws by State (6.21)

An open dataset of U.S. payment acceptance rules for merchants. Version 6.21 covers credit card surcharging and cash discounting in all 50 states, D.C., Puerto Rico and the four major card networks.

From FairSwipe (FairSwipe.co). Released January 2, 2027. Each row carries its own last_verified_date, and a row can be older than the release. Until version 6.12 this dataset was titled "FairSwipe State Credit Card Surcharge and Cash Discount Rules".

Visit https://fairswipe.co/data/surcharge-laws to view the current version of the data, and https://fairswipe.co/states for each state's full answer with its sources.

## At a Glance (as of January 2027)

- 3 states and Puerto Rico ban credit card surcharges (Connecticut, Maine, Massachusetts and Puerto Rico).
- 3 states have a surcharge ban that a court has blocked, in whole or for the merchants who sued (California, Florida and Texas).
- 7 states allow surcharges with limits or conditions set by state law.
- 37 states and D.C. leave surcharges to the card networks' rules.
- 5 states and Puerto Rico ban surcharges on debit cards by law (Colorado, Connecticut, Louisiana, Maine, Puerto Rico and Texas). Visa, Mastercard and Discover ban them everywhere.
- 3 states set their own percentage cap.
- Puerto Rico is the only place in this data where the cash discount answer is No.

Counted from states.csv. Each state's page on fairswipe.co shows the sources and the full answer.

## A Sample of states.csv

One row for each short_answer value (6 of the 21 columns):

| state_name | short_answer | surcharge_status | max_surcharge_rate | debit_surcharge_banned_by_state | last_verified_date |
| --- | --- | --- | --- | --- | --- |
| Alabama | Yes | Permitted (Network Rules Only) |  | false | 2026-12-19 |
| Colorado | Yes, with limits | Permitted, with limitations | 0.0200 | true | 2026-12-19 |
| Kansas | Yes, with conditions | Permitted, with limitations |  | false | 2026-12-19 |
| Connecticut | No | Prohibited |  | true | 2026-12-19 |
| Florida | Yes, ban struck down | Enjoined / Unenforceable |  | false | 2026-12-19 |
| California | Unsettled, ban partly blocked | Enjoined / Unenforceable |  | false | 2026-12-19 |

## The Files

- `states.csv`: one row for each state, D.C. and Puerto Rico (52 rows, 21 columns), with FairSwipe's summary, any caveat and the statute text the answer rests on.
- `states.json`: the same rows as JSON.
- `card_networks.csv`: one row per card network (4 rows).
- `notes.csv`: the 38 notes on fairswipe.co (exemptions, sources that differ, city and industry rules, pending changes and more).
- `sources.csv`: every source cited (108), with its address and the date it was last read.
- `changelog.csv`: every dated change (43).
- `data_dictionary.csv`: what each column in each file means, with its type and allowed values.
- `datapackage.json`: a Frictionless Data descriptor (columns, types, allowed values, table keys, license and notice).
- `CITATION.cff`: citation details for reference managers.
- `LICENSE.md`: the full text of the license (CC BY 4.0).
- `NOTICE.md`: what the license covers, for each kind of content.
- `SHA256SUMS`: checksums for every file in this release.

All of these files are also in one zip: https://fairswipe.co/data/surcharge-laws/credit-card-surcharge-laws-by-state.zip

## How to Load the Files

The CSV files are UTF-8 with a header row. An empty cell means the column does not apply to that row or holds no value. In Python:

    import pandas as pd
    states = pd.read_csv("https://fairswipe.co/data/surcharge-laws/states.csv")

states.json holds the same rows with real numbers, true or false and null. datapackage.json and data_dictionary.csv give every column's type, meaning and allowed values. The tables join in two ways: notes.csv and changelog.csv point to sources.csv through source_id, and primary_source_url in states.csv and card_networks.csv matches url in sources.csv.

## Use It in Claude, ChatGPT or Gemini

You can also look up this data with the FairSwipe Connector (https://fairswipe.co/connector). Add https://mcp.fairswipe.co/mcp as a custom connector in Claude, ChatGPT or Gemini, then ask about a state or a card network. It needs no account or login. The code is at https://github.com/fairswipe/connector.

## How to Cite

FairSwipe. U.S. Credit Card Surcharge Laws by State, version 6.21 (2027-01-02). https://fairswipe.co/data/surcharge-laws

The permanent identifier (DOI) for this version is https://doi.org/10.5281/zenodo.25906845 and it never changes. To link to the newest version, whichever it is, use https://doi.org/10.5281/zenodo.25569427.

Please credit FairSwipe and, where you can, link to https://fairswipe.co/data/surcharge-laws or the state's page (the canonical_url column). CITATION.cff has the same details for reference managers.

## How to Read the Status Fields

surcharge_status describes state law only. The card networks' rules (card_networks.csv) and federal law apply to every sale as well. A merchant's surcharge has to comply with all of them. "Enjoined / Unenforceable" means a court has blocked the state's ban. For some states the ruling covers only the merchants who sued, and the caveat column says so. It is not a statement that surcharging is allowed everywhere.

short_answer gives the same answer in plain words, as each state's page shows it:

- Yes: FairSwipe found no state statute that bans or caps credit card surcharges, so the card networks' rules govern.
- Yes, with limits: state law caps the surcharge or bans it on debit cards.
- Yes, with conditions: state law only requires disclosure.
- No: state law bans credit card surcharges.
- Yes, ban struck down: a court struck down the state's ban. The statute is still in the state's legal code.
- Unsettled, ban partly blocked: a court blocked the ban only for the merchants who sued.

Both columns cover state law and court rulings only. The card networks' rules apply as well.

## Known Limits

- The answers cover state law and the card networks' published rules. Federal law, city ordinances and a merchant's processor agreement can add rules. notes.csv covers the federal rules and some large cities.
- Where FairSwipe found no state statute on credit card surcharges, the summary says so.
- For those states FairSwipe also checked the statute table kept by the National Conference of State Legislatures (NCSL). It is a secondary check only, and it was last updated in October 2016.
- Puerto Rico law does not mention cash discounts by name. The Prohibited answer rests on a 2016 court ruling, and the caveat column says so.
- A court ruling can cover only the merchants who sued. The caveat column says so (California and Texas).
- Discover's operating regulations are not public, so the Discover row rests on processor documents and its certainty is "See caveat".
- Rows are checked on different dates. Use each row's last_verified_date, not the release date.

## Release History

- **6.21** (2027-01-02): Three state summaries gain one sentence each, with its source. Mississippi: a merchant may not add a surcharge when a buyer pays with a state-issued credit, procurement, travel or fuel card. Michigan: the Department of Treasury says a card surcharge is part of the taxable sales price. Utah: the Division of Consumer Protection says a business must tell the customer about any fee or surcharge before the purchase. No answer or column changed.
- **6.20** (2026-12-30): Louisiana's debit card surcharge rule is now cited at the section number in the state's code, R.S. 51:3091, with the link pointing there. Act 751 of 2026 had numbered it 51:3081. Wyoming's checklist note now says a cash discount of up to 5% is not a credit service charge, which matches the state's summary. The date on "Current as of" now counts notes and sources as well as answers. No answer or column changed.
- **6.19** (2026-12-28): The note on Illinois's price display law now explains why the state's page shows January 1, 2027 when the law starts July 1, 2027. The dataset has its own page, fairswipe.co/data/surcharge-laws, with its methodology and changelog, and the files moved there. Every old address still works. The README says that Discover's rules are not public. No answer or column changed.
- **6.18** (2026-12-26): Puerto Rico joins the data. It bans surcharges on credit cards and debit cards, and cash discounts there have a new answer, Prohibited, based on a 2016 court ruling. The debit and prepaid answer for American Express is now empty, because its rules do not address it directly. Visa's and Mastercard's refund rules, an Illinois price display law that starts July 1, 2027 and a Colorado letter on sales between businesses are added. The summaries no longer cite a table from the National Conference of State Legislatures that dates from 2016. No state's answer changed.
- **6.17** (2026-12-24): states.csv and states.json add two columns. notice_basis says whether a state's notice rule comes from state law, Attorney General guidance or the card networks. cash_discount_answer gives the plain cash discount answer each state's page shows. The notes on disclosure_strictness and cap_structure now say how Georgia, Nevada and Tennessee are handled. The README says how to use the data in Claude or ChatGPT. No answer or source changed.
- **6.16** (2026-12-23): This version has a permanent identifier (DOI), and the dataset is archived on Zenodo. The citation file, the data package and the README carry it. No answer, source or column changed.
- **6.15** (2026-12-22): LICENSE.md now holds the full text of the Creative Commons Attribution 4.0 license, so data sites can recognize it. What the license covers, by kind of content, moved to a new file, NOTICE.md. The wording of those terms did not change. No answer, source or column changed.
- **6.10, 6.12 and 6.14** (2026-12-22): Wording and page design only. No answer, source or column changed.
- **6.13** (2026-12-22): The dataset has a new name, U.S. Credit Card Surcharge Laws by State. states.csv and states.json add a short_answer column. "N/A" is now written out as "Not applicable". states.json holds numbers, true or false and null. One zip holds every file. No answer or source changed.
- **6.11** (2026-12-22): Two Mastercard documents join the sources, a note says where Mastercard's rulebook and its registration page differ on notice, and the citation to the Mastercard Rules names the right chapter. No answer changed.
- **6.9** (2026-12-21): The download adds notes.csv, sources.csv, changelog.csv, data_dictionary.csv, CITATION.cff and SHA256SUMS, and each state row adds FairSwipe's summary, any caveat and the statute text the answer rests on. Notes on exemptions, sources that differ and city rules now end with what they mean for an ordinary merchant. The Discover entry no longer lists a Fiserv source. No answer changed.
- **6.0 to 6.8** (2026-12-20): The download held states.csv, states.json and card_networks.csv for all 50 states, D.C. and the four major card networks.

## How the Data Is Checked

FairSwipe pairs AI-assisted research tools with human oversight. The FairSwipe team, led by co-founders Rich McIver and Andy Hagans, sets our research and classification standards, makes judgment calls where sources conflict or rules and regulations are unclear, and spot-checks data against its cited sources. Regular automated checks monitor those sources for changes, and substantive updates and corrections are dated and logged on our public changelog. Readers can flag issues or suggest updates anytime by emailing info@fairswipe.co.

Answers rest on official sources (state statutes, Attorney General guidance, court rulings and the card networks' published rules). The exception is Discover, whose rules are not public, so that row rests on processor documents. Where a state statute or regulation sets the answer, statute_excerpt quotes the key passage. Sources are read again on a regular schedule, and substantive changes are dated in changelog.csv. Methodology: https://fairswipe.co/data/surcharge-laws/methodology.

## License

This dataset is licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0). The full license text is in LICENSE.md.

FairSwipe.co's data and its own writing in these files are licensed under CC BY 4.0. The statute_excerpt column quotes state statutes and regulations word for word. That text is government text, not FairSwipe.co's writing, and FairSwipe.co claims no copyright in it. Quotes from card network rules and processor documents are not included in these files. They appear only on fairswipe.co, with FairSwipe.co's commentary. These terms are also in NOTICE.md.

Visa, Mastercard, American Express and Discover are trademarks of their owners; FairSwipe is not affiliated with any of them.

This data is general information, not legal advice. Corrections and questions: info@fairswipe.co.
