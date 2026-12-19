# Reference Source — the data

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22115966.svg)](https://doi.org/10.5281/zenodo.22115966)

**142,793 checkable facts across 312 reference datasets. Every record
carries the URL it came from and the verbatim line on that page which states
it.**

This repository is a daily snapshot of the files. The live copy, which is
re-checked against its sources on a schedule, is at
**[referencesource.org](https://referencesource.org/)**.

## Three places to start

- **Do AI model shutdown dates hold?** We keep the date a vendor's page showed
  *before* it changed, which nobody else publishes. As of December 2026, 37 of
  the 38 retirement dates we have watched move were pushed later and one was
  pulled forward by 105 days. Data:
  [`ai-model-deprecation-and-retirement/`](ai-model-deprecation-and-retirement/),
  20 vendors. Every move, with both passages quoted:
  [Do AI model retirement dates actually hold?](https://referencesource.org/news/do-ai-shutdown-dates-move/)
- **State-by-state law, quoted from the state's own code.** 29 surveys, each
  record with the section and the passage that states the number. Two to open:
  [`state-civil-statute-of-limitations/`](state-civil-statute-of-limitations/)
  ([live](https://referencesource.org/state-civil-statute-of-limitations/)),
  238 records from 32 states, and
  [`will-execution-requirements-by-state/`](will-execution-requirements-by-state/)
  ([live](https://referencesource.org/will-execution-requirements-by-state/)),
  49 states and DC. All 29 in one table, with how many states each holds and how many
  of its records quote the state's own site:
  [US state law surveys](https://referencesource.org/us-state-law-surveys/).
  (Other state surveys here quote a national compilation instead; each record
  names the page it quotes.)
- **Use it without downloading anything.** A free JSON API with no key:
  `curl -s https://referencesource.org/api/supported/python/3.9` answers whether
  a release still gets security fixes, with the publisher's line quoted.
  [API reference](https://referencesource.org/api/) ·
  [ask a question in a browser](https://referencesource.org/tools/) ·
  [MCP server for AI assistants](https://referencesource.org/connect/)

The full list of datasets is the table at the [bottom of this page](#datasets).

## Why the quote matters

Most reference data on the web asks you to trust it, and a plausible number is
indistinguishable from a checked one once it has been copied twice.

So beyond the value itself, every record carries:

- `source` — the page the value was taken from;
- `source_quote` — the exact sentence on that page which states it;
- `verified_fields` — the fields mechanically confirmed to appear inside that
  quote;
- `derived_fields` — the fields that are our own classification rather than the
  page's words, so you never have to guess which is which.

You can check any record here against its source without asking us anything.
That is the entire product. Where a source does not state something the row is
omitted rather than guessed, so the gaps are deliberate.

```json
{
  "state": "Massachusetts",
  "exempt_share_of_earnings": "85 per cent of the debtor's gross wages",
  "fully_exempt_threshold": "50 times the greater of the federal or the Massachusetts hourly minimum wage",
  "statute_section": "Section 28: Wages and pensions; exemptions; exceptions",
  "url": "https://referencesource.org/wage-garnishment-exemption-thresholds-by-state/massachusetts/",
  "source": "https://malegislature.gov/Laws/GeneralLaws/PartIII/TitleIV/Chapter246/Section28",
  "source_quote": "attached for a debt or claim, an amount not exceeding the greater of 85 per cent of the debtor's gross wages or 50 times the greater of the federal or the Massachusetts hourly minimum wage for each week or portion thereof out of the wages then due to the defendant for labor performed or se",
  "verified_fields": ["exempt_share_of_earnings", "fully_exempt_threshold", "statute_section"],
  "derived_fields": ["state"]
}
```

## Layout

```
catalog.json        every dataset: name, description, record count, last
                    verified date, canonical URL
<slug>/data.json    one dataset — metadata, licence position, sources, records
<slug>/README.md    what it covers, when it was last verified, canonical link
```

## Freshness, and what "verified" does not mean

Reference data decays, and the re-checking is the part that matters rather than
the assembling. Every dataset carries `last_verified` and `stale_after`.
Verification means the value was mechanically confirmed to appear inside the
quoted line, and the quote to appear on the page — **not** that a human has
adjudicated the underlying question. What that does and does not cover:
[referencesource.org/method/](https://referencesource.org/method/)

For current data read the site. Each dataset publishes an Atom feed of what
changed, so you can poll instead of re-fetching. There is an MCP server —
[`referencesource-mcp`](https://www.npmjs.com/package/referencesource-mcp) — and
a machine entry point at
[referencesource.org/llms.txt](https://referencesource.org/llms.txt).

## Coverage is uneven, on purpose

Datasets are built until their sources are exhausted, which takes more than one
pass, and a dataset covering part of its territory is not claiming to be
complete. Where a jurisdiction is missing it is usually because its source could
not be read from an official host; the dataset's `sources` list normally names
what was left out and why.

## Licence and attribution

Three different things are in this repository and they are not on the same
footing, so they are set out separately.

**What we made — [CC BY 4.0](LICENSE).** The selection, the verification and the
schema are ours, and that is the licence on them: use this for anything,
including commercially, as long as you credit referencesource.org. That covers
the case you probably care about — pulling `catalog.json` or any `data.json`
into your own product. It is the same licence as the
[Zenodo deposit](https://doi.org/10.5281/zenodo.22115966) these snapshots are
archived under, deliberately, so the DOI record and the repository say one
thing rather than two.

**The facts themselves — nobody's.** An individual fact is not copyrightable
(*Feist Publications v. Rural Telephone Service*, 499 U.S. 340 (1991)). You do
not need our permission for the values; the licence above exists because the
*compilation* is a separate question from the facts in it. So if you take a
handful of values and not the compilation, attribution is requested rather than
required. The machine-readable position for the canonical site is at
[license.xml](https://referencesource.org/license.xml).

**The quotes — the publishers'.** `source_quote` fields are short verbatim
excerpts from the pages named in `source`, reproduced so a reader can check the
value. They are not ours and the licence above does not reach them: we claim no
rights over
them, they are attributed and linked in every record, and they exist to send you
to the original rather than replace it. Where a source's own terms govern reuse
those terms govern, and several datasets record a `licence` position saying
exactly that. We do not mirror whole compilations from publishers whose product
*is* the compilation — we record the fact and link the document.

## Citing this

Each release is archived on Zenodo with a DOI. Use the **concept DOI**
[10.5281/zenodo.22115966](https://doi.org/10.5281/zenodo.22115966), which always
resolves to the most recent snapshot; individual releases have their own DOIs if
you need to pin one.

> Pringle, J. *Reference Source: checkable reference facts with per-record source
> provenance.* Zenodo. https://doi.org/10.5281/zenodo.22115966

## Corrections

If a record is wrong that is worth more to us than one that is right. Open an
issue with the dataset, the record and the source URL — anything found wrong gets
fixed or pulled rather than left up.

## Datasets


| Dataset | Records | Last verified | Canonical |
|---|---:|---|---|
| [Withdrawn and superseded ISO standards](iso-standard-supersessions/) | 24,640 | 2026-09-14 | [referencesource.org/iso-standard-supersessions/](https://referencesource.org/iso-standard-supersessions/) |
| [FDA import alert red lists: firms subject to detention without physical examination](fda-import-alert-red-list/) | 20,263 | 2026-11-29 | [referencesource.org/fda-import-alert-red-list/](https://referencesource.org/fda-import-alert-red-list/) |
| [NETGEAR, TP-Link, ASUS and Linksys routers, network gear and smart-home devices — end-of-life and end-of-support dates by model](router-firmware-support-status/) | 10,508 | 2026-12-18 | [referencesource.org/router-firmware-support-status/](https://referencesource.org/router-firmware-support-status/) |
| [OEM maintenance schedule by vehicle model and year, sourced from the manufacturer's own document](oem-vehicle-maintenance-schedule-by-model/) | 6,111 | 2026-12-11 | [referencesource.org/oem-vehicle-maintenance-schedule-by-model/](https://referencesource.org/oem-vehicle-maintenance-schedule-by-model/) |
| [FIPS 140 validated cryptographic modules: active, historical or revoked](fips-140-module-validation-status/) | 5,617 | 2026-12-16 | [referencesource.org/fips-140-module-validation-status/](https://referencesource.org/fips-140-module-validation-status/) |
| [Domain registrar accreditation status and ICANN enforcement history, by IANA ID](icann-registrar-accreditation-status/) | 4,549 | 2026-10-26 | [referencesource.org/icann-registrar-accreditation-status/](https://referencesource.org/icann-registrar-accreditation-status/) |
| [Which OSHA-recognized labs (NRTLs) can certify to a given test standard](nrtl-recognized-test-standards/) | 4,334 | 2026-11-15 | [referencesource.org/nrtl-recognized-test-standards/](https://referencesource.org/nrtl-recognized-test-standards/) |
| [Software end-of-life date changes — which dates moved and what they were before](software-eol-change-feed/) | 3,378 | 2026-10-26 | [referencesource.org/software-eol-change-feed/](https://referencesource.org/software-eol-change-feed/) |
| [2026 conforming loan limits by county: one- to four-unit properties](conforming-loan-limits/) | 3,235 | 2026-08-07 | [referencesource.org/conforming-loan-limits/](https://referencesource.org/conforming-loan-limits/) |
| [FDA import alert green lists: firms exempt from detention without physical examination](fda-import-alert-green-list/) | 3,198 | 2026-12-06 | [referencesource.org/fda-import-alert-green-list/](https://referencesource.org/fda-import-alert-green-list/) |
| [IECC/Building America climate zone by U.S. county, 2021 code cycle](iecc-climate-zone-by-county/) | 3,134 | 2026-12-16 | [referencesource.org/iecc-climate-zone-by-county/](https://referencesource.org/iecc-climate-zone-by-county/) |
| [What can be mailed: USPS hazardous materials, plus item rules for post and couriers](shipping-restrictions-by-class/) | 3,068 | 2026-08-10 | [referencesource.org/shipping-restrictions-by-class/](https://referencesource.org/shipping-restrictions-by-class/) |
| [Security and compliance controls, one provision at a time: NIST SP 800-53, SP 800-171, the SSDF, SP 800-63B, the Cybersecurity Framework 2.0, the HIPAA Security Rule, the FTC Safeguards Rule (16 CFR 314) and 21 CFR Part 11 in their own words](security-compliance-controls/) | 2,697 | 2026-12-13 | [referencesource.org/security-compliance-controls/](https://referencesource.org/security-compliance-controls/) |
| [Chemical resistance ratings for common elastomers](chemical-elastomer-material-compatibility/) | 2,086 | 2026-12-11 | [referencesource.org/chemical-elastomer-material-compatibility/](https://referencesource.org/chemical-elastomer-material-compatibility/) |
| [Nursing homes under CMS Special Focus Facility oversight: current SFFs, candidates, graduates and terminations, by CMS certification number](nursing-home-special-focus-facilities/) | 1,927 | 2026-12-19 | [referencesource.org/nursing-home-special-focus-facilities/](https://referencesource.org/nursing-home-special-focus-facilities/) |
| [SEC PAUSE list: names used by unregistered soliciting entities, impersonators of genuine firms and fictitious regulators](sec-pause-list/) | 1,668 | 2026-12-10 | [referencesource.org/sec-pause-list/](https://referencesource.org/sec-pause-list/) |
| [Federal Reserve enforcement actions against banks and holding companies: action type, effective date and whether it has been terminated](bank-enforcement-actions/) | 1,561 | 2026-11-03 | [referencesource.org/bank-enforcement-actions/](https://referencesource.org/bank-enforcement-actions/) |
| [Planned US generating-unit retirements, as EIA published them in one named month's Electric Power Monthly](power-plant-retirement-schedule/) | 1,519 | 2026-12-13 | [referencesource.org/power-plant-retirement-schedule/](https://referencesource.org/power-plant-retirement-schedule/) |
| [Vehicle inspection defect categories: MOT major, minor and dangerous verdicts](vehicle-inspection-defect-categories/) | 1,491 | 2026-08-06 | [referencesource.org/vehicle-inspection-defect-categories/](https://referencesource.org/vehicle-inspection-defect-categories/) |
| [US federal chemical regulatory reporting thresholds by program (CERCLA and EPCRA)](chemical-regulatory-reporting-thresholds/) | 1,340 | 2026-12-15 | [referencesource.org/chemical-regulatory-reporting-thresholds/](https://referencesource.org/chemical-regulatory-reporting-thresholds/) |
| [US EPA pesticide residue tolerance limits by active ingredient and crop commodity](pesticide-residue-tolerance-limits/) | 1,324 | 2026-12-15 | [referencesource.org/pesticide-residue-tolerance-limits/](https://referencesource.org/pesticide-residue-tolerance-limits/) |
| [NFPA 704 fire diamond ratings by chemical](nfpa-704-hazard-ratings/) | 1,292 | 2026-12-13 | [referencesource.org/nfpa-704-hazard-ratings/](https://referencesource.org/nfpa-704-hazard-ratings/) |
| [FDA drug shortage duration tracker](drug-shortage-duration-tracker/) | 1,192 | 2026-11-01 | [referencesource.org/drug-shortage-duration-tracker/](https://referencesource.org/drug-shortage-duration-tracker/) |
| [AI model deprecation and retirement dates by provider](ai-model-deprecation-and-retirement/) | 1,147 | 2026-11-30 | [referencesource.org/ai-model-deprecation-and-retirement/](https://referencesource.org/ai-model-deprecation-and-retirement/) |
| [Hospital price-transparency machine-readable file index (cms-hpt.txt)](hospital-price-transparency-mrf-index/) | 1,043 | 2026-10-12 | [referencesource.org/hospital-price-transparency-mrf-index/](https://referencesource.org/hospital-price-transparency-mrf-index/) |
| [Federal rules taking effect: every US final rule in the Federal Register, by effective date](federal-rules-taking-effect/) | 1,029 | 2026-12-11 | [referencesource.org/federal-rules-taking-effect/](https://referencesource.org/federal-rules-taking-effect/) |
| [GS pay scale 2026: General Schedule pay by grade, step and locality, and 2027](general-schedule-pay/) | 887 | 2026-12-15 | [referencesource.org/general-schedule-pay/](https://referencesource.org/general-schedule-pay/) |
| [Stihl chainsaw chain and bar specifications by model](stihl-chainsaw-chain-and-bar-specs/) | 843 | 2026-09-02 | [referencesource.org/stihl-chainsaw-chain-and-bar-specs/](https://referencesource.org/stihl-chainsaw-chain-and-bar-specs/) |
| [US workplace chemical exposure limits: federal OSHA, Cal/OSHA and NIOSH, side by side](workplace-exposure-limits/) | 802 | 2026-08-05 | [referencesource.org/workplace-exposure-limits/](https://referencesource.org/workplace-exposure-limits/) |
| [ESAB recommended filler metals and suggested preheat group, by ASTM steel grade](esab-filler-metal-recommendations-by-astm-steel-grade/) | 794 | 2026-12-15 | [referencesource.org/esab-filler-metal-recommendations-by-astm-steel-grade/](https://referencesource.org/esab-filler-metal-recommendations-by-astm-steel-grade/) |
| [Hazmat load segregation — which hazard classes may travel together, highway vs vessel](hazmat-segregation-matrix/) | 788 | 2026-12-09 | [referencesource.org/hazmat-segregation-matrix/](https://referencesource.org/hazmat-segregation-matrix/) |
| [MAPA Professional glove chemical breakthrough times](chemical-resistant-glove-breakthrough-times/) | 753 | 2026-12-12 | [referencesource.org/chemical-resistant-glove-breakthrough-times/](https://referencesource.org/chemical-resistant-glove-breakthrough-times/) |
| [HPLC column equivalents to other manufacturers' columns](hplc-column-equivalents-by-manufacturer/) | 696 | 2026-09-30 | [referencesource.org/hplc-column-equivalents-by-manufacturer/](https://referencesource.org/hplc-column-equivalents-by-manufacturer/) |
| [Garage door opener remote and keypad compatibility, by opener model](garage-door-opener-remote-keypad-compatibility/) | 663 | 2026-12-10 | [referencesource.org/garage-door-opener-remote-keypad-compatibility/](https://referencesource.org/garage-door-opener-remote-keypad-compatibility/) |
| [California DFPI Crypto Scam Tracker: every website and name with a complaint entry](dfpi-crypto-scam-tracker/) | 643 | 2026-12-06 | [referencesource.org/dfpi-crypto-scam-tracker/](https://referencesource.org/dfpi-crypto-scam-tracker/) |
| [Software interface version compatibility](software-interface-version-compatibility/) | 640 | 2026-11-27 | [referencesource.org/software-interface-version-compatibility/](https://referencesource.org/software-interface-version-compatibility/) |
| [State Insurance Department Complaint Index by Company](state-insurance-complaint-index-by-company/) | 622 | 2026-12-11 | [referencesource.org/state-insurance-complaint-index-by-company/](https://referencesource.org/state-insurance-complaint-index-by-company/) |
| [Blood donor deferral criteria compared across national blood services](blood-donor-deferral-criteria/) | 618 | 2026-08-06 | [referencesource.org/blood-donor-deferral-criteria/](https://referencesource.org/blood-donor-deferral-criteria/) |
| [Federal controlled substance schedule (I-V) by drug, with DEA code number](dea-controlled-substance-schedule-by-drug/) | 595 | 2026-12-10 | [referencesource.org/dea-controlled-substance-schedule-by-drug/](https://referencesource.org/dea-controlled-substance-schedule-by-drug/) |
| [Per diem rates 2027 and 2026: the federal lodging and meals rate for every destination](federal-per-diem-rates/) | 593 | 2026-12-16 | [referencesource.org/federal-per-diem-rates/](https://referencesource.org/federal-per-diem-rates/) |
| [Current CPSC consumer product recalls, with hazard and remedy](cpsc-consumer-product-recalls-current/) | 576 | 2026-11-20 | [referencesource.org/cpsc-consumer-product-recalls-current/](https://referencesource.org/cpsc-consumer-product-recalls-current/) |
| [Tap drill size and drill-size decimal equivalents](drill-tap-decimal-equivalents/) | 570 | 2026-12-12 | [referencesource.org/drill-tap-decimal-equivalents/](https://referencesource.org/drill-tap-decimal-equivalents/) |
| [Federal civil penalty maximums — current inflation-adjusted amounts across agencies](federal-civil-penalty-maximums/) | 570 | 2026-08-10 | [referencesource.org/federal-civil-penalty-maximums/](https://referencesource.org/federal-civil-penalty-maximums/) |
| [Food additive regulatory approval status — US FDA vs EU](food-additive-approval-status-us-vs-eu/) | 479 | 2026-08-15 | [referencesource.org/food-additive-approval-status-us-vs-eu/](https://referencesource.org/food-additive-approval-status-us-vs-eu/) |
| [Current EPA nonattainment county designations by pollutant](nonattainment-county-designations-by-pollutant/) | 463 | 2026-11-15 | [referencesource.org/nonattainment-county-designations-by-pollutant/](https://referencesource.org/nonattainment-county-designations-by-pollutant/) |
| [NVIDIA GPU CUDA compute capability by model](nvidia-cuda-compute-capability-by-gpu/) | 444 | 2026-12-10 | [referencesource.org/nvidia-cuda-compute-capability-by-gpu/](https://referencesource.org/nvidia-cuda-compute-capability-by-gpu/) |
| [Interstate Professional Licensure Compact Participation by State](interstate-licensure-compact-participation/) | 421 | 2026-10-10 | [referencesource.org/interstate-licensure-compact-participation/](https://referencesource.org/interstate-licensure-compact-participation/) |
| [Which FedRAMP Rev5 baseline contains which NIST SP 800-53 control: Class B, Class C and Class D, in FedRAMP's own words](fedramp-rev5-baseline-controls/) | 409 | 2026-12-11 | [referencesource.org/fedramp-rev5-baseline-controls/](https://referencesource.org/fedramp-rev5-baseline-controls/) |
| [CFPB complaints by company, 2025: how many complaints the CFPB's public database holds about each financial company](cfpb-complaints-by-company/) | 380 | 2026-12-14 | [referencesource.org/cfpb-complaints-by-company/](https://referencesource.org/cfpb-complaints-by-company/) |
| [VA disability rates 2027: the monthly pay chart for every rating, and last year's](va-disability-compensation-rates/) | 366 | 2026-12-16 | [referencesource.org/va-disability-compensation-rates/](https://referencesource.org/va-disability-compensation-rates/) |
| [Industrial VFD fault and alarm codes by brand](industrial-vfd-fault-alarm-codes-by-brand/) | 340 | 2026-10-10 | [referencesource.org/industrial-vfd-fault-alarm-codes-by-brand/](https://referencesource.org/industrial-vfd-fault-alarm-codes-by-brand/) |
| [File format magic numbers](file-format-signatures/) | 337 | 2026-12-12 | [referencesource.org/file-format-signatures/](https://referencesource.org/file-format-signatures/) |
| [Deer hunting season dates by state, 2026–27: archery, firearm and muzzleloader seasons from state wildlife agencies](deer-season-dates-by-state/) | 336 | 2026-12-14 | [referencesource.org/deer-season-dates-by-state/](https://referencesource.org/deer-season-dates-by-state/) |
| [English test score equivalence: TOEFL, IELTS, CEFR, PTE Academic and the Cambridge English Scale, as published by each test's owner](english-test-score-equivalence/) | 336 | 2026-12-15 | [referencesource.org/english-test-score-equivalence/](https://referencesource.org/english-test-score-equivalence/) |
| [US state notifiable disease reporting timeframes by condition](notifiable-disease-reporting-timeframes/) | 335 | 2026-09-22 | [referencesource.org/notifiable-disease-reporting-timeframes/](https://referencesource.org/notifiable-disease-reporting-timeframes/) |
| [CFTC RED List: foreign firms the CFTC lists as soliciting US customers without being registered](cftc-red-list/) | 279 | 2026-12-16 | [referencesource.org/cftc-red-list/](https://referencesource.org/cftc-red-list/) |
| [Which Python versions and platforms each release has a wheel for](pypi-wheel-availability-by-release/) | 277 | 2026-12-16 | [referencesource.org/pypi-wheel-availability-by-release/](https://referencesource.org/pypi-wheel-availability-by-release/) |
| [Civil statute of limitations by state and type of claim](state-civil-statute-of-limitations/) | 238 | 2026-08-25 | [referencesource.org/state-civil-statute-of-limitations/](https://referencesource.org/state-civil-statute-of-limitations/) |
| [OSHA PSM vs EPA RMP: chemical threshold quantities side by side](psm-rmp-chemical-threshold-crossref/) | 225 | 2026-11-15 | [referencesource.org/psm-rmp-chemical-threshold-crossref/](https://referencesource.org/psm-rmp-chemical-threshold-crossref/) |
| [VOC content limits for architectural coatings by jurisdiction](voc-limits-architectural-coatings/) | 222 | 2026-08-06 | [referencesource.org/voc-limits-architectural-coatings/](https://referencesource.org/voc-limits-architectural-coatings/) |
| [AP exam score to college credit, compared across universities](ap-exam-credit-by-university/) | 221 | 2026-08-05 | [referencesource.org/ap-exam-credit-by-university/](https://referencesource.org/ap-exam-credit-by-university/) |
| [Software end-of-support dates](software-end-of-support/) | 204 | 2026-12-10 | [referencesource.org/software-end-of-support/](https://referencesource.org/software-end-of-support/) |
| [Pilot licence minimum hours, age and prerequisites by civil aviation authority](pilot-licence-minimum-requirements-by-authority/) | 203 | 2026-11-15 | [referencesource.org/pilot-licence-minimum-requirements-by-authority/](https://referencesource.org/pilot-licence-minimum-requirements-by-authority/) |
| [SBA disaster loan filing deadlines, live](sba-disaster-loan-deadlines/) | 202 | 2026-12-13 | [referencesource.org/sba-disaster-loan-deadlines/](https://referencesource.org/sba-disaster-loan-deadlines/) |
| [Superseded and deprecated identifier mappings](superseded-standards-mappings/) | 198 | 2026-09-30 | [referencesource.org/superseded-standards-mappings/](https://referencesource.org/superseded-standards-mappings/) |
| [Power tool battery platform and accessory interface compatibility](power-tool-battery-compatibility/) | 197 | 2026-08-11 | [referencesource.org/power-tool-battery-compatibility/](https://referencesource.org/power-tool-battery-compatibility/) |
| [UFLPA Entity List: every company DHS lists under the Uyghur Forced Labor Prevention Act, with the clause and effective date](uflpa-entity-list/) | 196 | 2026-12-10 | [referencesource.org/uflpa-entity-list/](https://referencesource.org/uflpa-entity-list/) |
| [Camera mount flange focal distance and adapter feasibility](camera-lens-body-adapter-compatibility/) | 191 | 2026-08-13 | [referencesource.org/camera-lens-body-adapter-compatibility/](https://referencesource.org/camera-lens-body-adapter-compatibility/) |
| [Carbide insert grade cross-reference by ISO application group and manufacturer](carbide-insert-grade-cross-reference/) | 184 | 2026-08-11 | [referencesource.org/carbide-insert-grade-cross-reference/](https://referencesource.org/carbide-insert-grade-cross-reference/) |
| [Drinking water contaminant limits by regulator](drinking-water-contaminant-limits/) | 182 | 2026-08-06 | [referencesource.org/drinking-water-contaminant-limits/](https://referencesource.org/drinking-water-contaminant-limits/) |
| [Federal figures for 2026 and 2027: IRS limits, tax brackets, Medicare and Social Security](federal-figures-by-year/) | 174 | 2026-12-14 | [referencesource.org/federal-figures-by-year/](https://referencesource.org/federal-figures-by-year/) |
| [Can I put regulated data in this cloud service? What the vendor's own page says, and the government's own FedRAMP file](cloud-service-hipaa-baa-and-fedramp-status/) | 173 | 2026-12-13 | [referencesource.org/cloud-service-hipaa-baa-and-fedramp-status/](https://referencesource.org/cloud-service-hipaa-baa-and-fedramp-status/) |
| [Packaging specification equivalence: neck finishes, corrugated grades and pallet standards](packaging-material-specification-equivalence/) | 170 | 2026-12-13 | [referencesource.org/packaging-material-specification-equivalence/](https://referencesource.org/packaging-material-specification-equivalence/) |
| [Fastener standard equivalences: DIN to ISO / EN crossover](fastener-thread-standard-equivalence/) | 166 | 2026-10-12 | [referencesource.org/fastener-thread-standard-equivalence/](https://referencesource.org/fastener-thread-standard-equivalence/) |
| [FAA flight training hour minimums: Part 61 vs Part 141, by certificate and rating](flight-training-hour-minimums-61-vs-141/) | 164 | 2026-08-18 | [referencesource.org/flight-training-hour-minimums-61-vs-141/](https://referencesource.org/flight-training-hour-minimums-61-vs-141/) |
| [Sizes where a DIN fastener and its ISO equivalent are not interchangeable](fastener-standard-interchangeability-exceptions/) | 140 | 2026-10-12 | [referencesource.org/fastener-standard-interchangeability-exceptions/](https://referencesource.org/fastener-standard-interchangeability-exceptions/) |
| [Appliance fault and error codes](appliance-fault-error-codes/) | 136 | 2026-08-04 | [referencesource.org/appliance-fault-error-codes/](https://referencesource.org/appliance-fault-error-codes/) |
| [US state PFAS product restriction effective dates by category](state-pfas-product-restrictions/) | 134 | 2026-12-10 | [referencesource.org/state-pfas-product-restrictions/](https://referencesource.org/state-pfas-product-restrictions/) |
| [Deprecated npm packages and their maintainer-named replacement](npm-deprecated-package-recommended-replacement/) | 133 | 2026-12-13 | [referencesource.org/npm-deprecated-package-recommended-replacement/](https://referencesource.org/npm-deprecated-package-recommended-replacement/) |
| [CLEP exam credit policies by university](clep-credit-by-university/) | 130 | 2026-12-11 | [referencesource.org/clep-credit-by-university/](https://referencesource.org/clep-credit-by-university/) |
| [EPA national recommended water quality criteria for human health: pollutant concentration thresholds](epa-water-quality-criteria-human-health/) | 127 | 2026-12-11 | [referencesource.org/epa-water-quality-criteria-human-health/](https://referencesource.org/epa-water-quality-criteria-human-health/) |
| [Texas electrician licensing: practice questions with the answer quoted from TDLR](texas-electrician-licensing-practice-questions/) | 127 | 2026-08-25 | [referencesource.org/texas-electrician-licensing-practice-questions/](https://referencesource.org/texas-electrician-licensing-practice-questions/) |
| [EPA NESHAP Source Category Applicability Crosswalk](neshap-source-category-crosswalk/) | 125 | 2026-12-13 | [referencesource.org/neshap-source-category-crosswalk/](https://referencesource.org/neshap-source-category-crosswalk/) |
| [North American vs IEC/ATEX explosion protection designations](ex-classification-system-crosswalk/) | 122 | 2026-08-06 | [referencesource.org/ex-classification-system-crosswalk/](https://referencesource.org/ex-classification-system-crosswalk/) |
| [CGA cylinder valve connection number by gas](cga-cylinder-valve-connection-by-gas/) | 117 | 2026-12-15 | [referencesource.org/cga-cylinder-valve-connection-by-gas/](https://referencesource.org/cga-cylinder-valve-connection-by-gas/) |
| [NIST cryptographic algorithm deprecation schedule: what is approved, deprecated, and disallowed, and when](nist-cryptographic-algorithm-deprecation-schedule/) | 112 | 2026-12-19 | [referencesource.org/nist-cryptographic-algorithm-deprecation-schedule/](https://referencesource.org/nist-cryptographic-algorithm-deprecation-schedule/) |
| [Solar inverter–battery compatibility](solar-inverter-panel-battery-compatibility/) | 112 | 2026-10-12 | [referencesource.org/solar-inverter-panel-battery-compatibility/](https://referencesource.org/solar-inverter-panel-battery-compatibility/) |
| [HVAC refrigerant replacements: retrofit compatibility, safety class, GWP and lubricant](hvac-component-refrigerant-compatibility/) | 109 | 2026-10-10 | [referencesource.org/hvac-component-refrigerant-compatibility/](https://referencesource.org/hvac-component-refrigerant-compatibility/) |
| [Accuracy classes and maximum permissible errors for trade measuring instruments](legal-metrology-accuracy-classes/) | 102 | 2026-11-15 | [referencesource.org/legal-metrology-accuracy-classes/](https://referencesource.org/legal-metrology-accuracy-classes/) |
| [Flying with restricted items: FAA, TSA and IATA baggage and air cargo rules](air-travel-item-restrictions/) | 99 | 2026-11-15 | [referencesource.org/air-travel-item-restrictions/](https://referencesource.org/air-travel-item-restrictions/) |
| [FMCSA commercial driver disqualification offenses and periods](cdl-disqualification-offenses-and-periods/) | 96 | 2026-12-11 | [referencesource.org/cdl-disqualification-offenses-and-periods/](https://referencesource.org/cdl-disqualification-offenses-and-periods/) |
| [Deadlines to notify or sue a government body, by state](government-tort-claim-notice-deadlines-by-state/) | 96 | 2026-08-31 | [referencesource.org/government-tort-claim-notice-deadlines-by-state/](https://referencesource.org/government-tort-claim-notice-deadlines-by-state/) |
| [TLS cipher suites NIST allows, and what each one needs](tls-cipher-suites-nist/) | 94 | 2026-12-18 | [referencesource.org/tls-cipher-suites-nist/](https://referencesource.org/tls-cipher-suites-nist/) |
| [Firewall and network security appliance hardware end-of-life dates by brand](firewall-hardware-end-of-life-dates-by-brand/) | 93 | 2026-10-05 | [referencesource.org/firewall-hardware-end-of-life-dates-by-brand/](https://referencesource.org/firewall-hardware-end-of-life-dates-by-brand/) |
| [Every numeric requirement in OSHA's scaffold standard (29 CFR 1926.451) — dimensions, strengths, angles, safety factors and trigger heights](osha-scaffold-dimensional-tolerances/) | 91 | 2026-08-31 | [referencesource.org/osha-scaffold-dimensional-tolerances/](https://referencesource.org/osha-scaffold-dimensional-tolerances/) |
| [FDA nutrient content claim qualification criteria](fda-nutrient-content-claim-criteria/) | 90 | 2026-08-17 | [referencesource.org/fda-nutrient-content-claim-criteria/](https://referencesource.org/fda-nutrient-content-claim-criteria/) |
| [PFAS drinking water concentration limits by US state — MCLs, notification levels, action levels, and health advisories for PFOA, PFOS, and other per- and polyfluoroalkyl substances](pfas-drinking-water-limits-by-state/) | 89 | 2026-08-28 | [referencesource.org/pfas-drinking-water-limits-by-state/](https://referencesource.org/pfas-drinking-water-limits-by-state/) |
| [Assisted living facility minimum staffing requirements by US state — how many staff must be on duty, and what that guarantees](assisted-living-facility-staffing-ratios-by-state/) | 85 | 2026-08-18 | [referencesource.org/assisted-living-facility-staffing-ratios-by-state/](https://referencesource.org/assisted-living-facility-staffing-ratios-by-state/) |
| [Bike drivetrain and groupset compatibility](bike-drivetrain-groupset-compatibility/) | 85 | 2026-12-15 | [referencesource.org/bike-drivetrain-groupset-compatibility/](https://referencesource.org/bike-drivetrain-groupset-compatibility/) |
| [Pseudoephedrine purchase limits: federal gram limits and stricter state rules](pseudoephedrine-purchase-limits-by-state/) | 84 | 2026-11-15 | [referencesource.org/pseudoephedrine-purchase-limits-by-state/](https://referencesource.org/pseudoephedrine-purchase-limits-by-state/) |
| [State Window Tint Darkness (VLT%) Limits by Window Position](state-window-tint-vlt-limits/) | 83 | 2026-08-27 | [referencesource.org/state-window-tint-vlt-limits/](https://referencesource.org/state-window-tint-vlt-limits/) |
| [OSHA injury and illness recordkeeping exemptions by industry (NAICS)](osha-recordkeeping-exemptions/) | 82 | 2026-11-15 | [referencesource.org/osha-recordkeeping-exemptions/](https://referencesource.org/osha-recordkeeping-exemptions/) |
| [GC column stationary phase cross-reference by manufacturer](lab-instrument-consumables-equivalence/) | 81 | 2026-11-15 | [referencesource.org/lab-instrument-consumables-equivalence/](https://referencesource.org/lab-instrument-consumables-equivalence/) |
| [Notary Public Maximum Fees by State](notary-public-maximum-fees-by-state/) | 81 | 2026-08-31 | [referencesource.org/notary-public-maximum-fees-by-state/](https://referencesource.org/notary-public-maximum-fees-by-state/) |
| [Galvanic series and surface energy of engineering materials](process-compatibility-coatings-adhesives-treatments/) | 80 | 2026-12-13 | [referencesource.org/process-compatibility-coatings-adhesives-treatments/](https://referencesource.org/process-compatibility-coatings-adhesives-treatments/) |
| [US state unclaimed property dormancy periods by property type](state-unclaimed-property-dormancy-periods/) | 80 | 2026-12-19 | [referencesource.org/state-unclaimed-property-dormancy-periods/](https://referencesource.org/state-unclaimed-property-dormancy-periods/) |
| [ASME Code Section stamps and National Board stamps required for boilers and pressure vessels in each US state, Canadian province and US city, county or territory](boiler-pressure-vessel-stamp-requirements-by-jurisdiction/) | 79 | 2026-08-28 | [referencesource.org/boiler-pressure-vessel-stamp-requirements-by-jurisdiction/](https://referencesource.org/boiler-pressure-vessel-stamp-requirements-by-jurisdiction/) |
| [Residential gas furnace fault code lookup by brand](residential-furnace-fault-codes-by-brand/) | 79 | 2026-12-18 | [referencesource.org/residential-furnace-fault-codes-by-brand/](https://referencesource.org/residential-furnace-fault-codes-by-brand/) |
| [Comparative fault system and joint and several liability rules by state](state-comparative-fault-joint-liability-rules/) | 75 | 2026-08-31 | [referencesource.org/state-comparative-fault-joint-liability-rules/](https://referencesource.org/state-comparative-fault-joint-liability-rules/) |
| [FIPS-approved algorithms: the CMVP's own list, and what it leaves out](fips-140-3-approved-algorithms/) | 74 | 2026-12-10 | [referencesource.org/fips-140-3-approved-algorithms/](https://referencesource.org/fips-140-3-approved-algorithms/) |
| [Certification marks and hazardous-area classifications: cross-market equivalences](certification-standards-equivalence/) | 73 | 2026-08-11 | [referencesource.org/certification-standards-equivalence/](https://referencesource.org/certification-standards-equivalence/) |
| [Gas group, temperature class and autoignition temperature by substance](hazardous-area-substance-classification/) | 73 | 2026-08-06 | [referencesource.org/hazardous-area-substance-classification/](https://referencesource.org/hazardous-area-substance-classification/) |
| [US AIM Act sector-specific refrigerant GWP limits and compliance dates (40 CFR 84.54)](aim-act-refrigerant-gwp-sector-limits/) | 71 | 2026-12-11 | [referencesource.org/aim-act-refrigerant-gwp-sector-limits/](https://referencesource.org/aim-act-refrigerant-gwp-sector-limits/) |
| [AI law and regulation effective dates by jurisdiction](ai-regulation-effective-dates/) | 70 | 2026-10-05 | [referencesource.org/ai-regulation-effective-dates/](https://referencesource.org/ai-regulation-effective-dates/) |
| [Federal Hazardous Occupations Orders for Minors (29 CFR Part 570)](federal-child-labor-hazardous-occupations/) | 67 | 2026-12-12 | [referencesource.org/federal-child-labor-hazardous-occupations/](https://referencesource.org/federal-child-labor-hazardous-occupations/) |
| [How often hazmat cylinders, cargo tanks, IBCs and portable tanks must be retested](hazmat-container-retest-intervals/) | 67 | 2026-10-05 | [referencesource.org/hazmat-container-retest-intervals/](https://referencesource.org/hazmat-container-retest-intervals/) |
| [IRS payroll and withholding forms by year: which revision is current, and is this year's out yet?](irs-withholding-forms-by-year/) | 67 | 2026-12-19 | [referencesource.org/irs-withholding-forms-by-year/](https://referencesource.org/irs-withholding-forms-by-year/) |
| [State employment law headcount triggers that deviate from federal thresholds](state-employment-law-headcount-triggers/) | 66 | 2026-12-11 | [referencesource.org/state-employment-law-headcount-triggers/](https://referencesource.org/state-employment-law-headcount-triggers/) |
| [Plumbing fitting and pipe thread standards](plumbing-fitting-thread-standards/) | 65 | 2026-08-12 | [referencesource.org/plumbing-fitting-thread-standards/](https://referencesource.org/plumbing-fitting-thread-standards/) |
| [Medical malpractice noneconomic damages caps by state](state-medical-malpractice-damages-caps/) | 62 | 2026-09-03 | [referencesource.org/state-medical-malpractice-damages-caps/](https://referencesource.org/state-medical-malpractice-damages-caps/) |
| [Federal holidays 2026, 2027 and 2028: the day off for each, and closings by executive order](federal-holidays-and-closings/) | 61 | 2026-12-15 | [referencesource.org/federal-holidays-and-closings/](https://referencesource.org/federal-holidays-and-closings/) |
| [How long an insurer has to acknowledge, decide and pay a claim, by state: statutory and regulatory claim-handling deadlines](insurance-claim-handling-deadlines/) | 61 | 2026-10-10 | [referencesource.org/insurance-claim-handling-deadlines/](https://referencesource.org/insurance-claim-handling-deadlines/) |
| [CNSA 2.0: the algorithms NSA allows and the deadlines, in NSA's own words](cnsa-2-0-algorithms-and-deadlines/) | 60 | 2026-12-16 | [referencesource.org/cnsa-2-0-algorithms-and-deadlines/](https://referencesource.org/cnsa-2-0-algorithms-and-deadlines/) |
| [US minimum wage rates by state, city, and worker type](minimum-wage-rates-by-jurisdiction/) | 60 | 2026-12-19 | [referencesource.org/minimum-wage-rates-by-jurisdiction/](https://referencesource.org/minimum-wage-rates-by-jurisdiction/) |
| [Commercial refrigeration controller alarm codes by brand and controller model](commercial-refrigeration-controller-alarm-codes-by-brand/) | 58 | 2026-12-15 | [referencesource.org/commercial-refrigeration-controller-alarm-codes-by-brand/](https://referencesource.org/commercial-refrigeration-controller-alarm-codes-by-brand/) |
| [Which edition of the International Building Code, Residential Code and 15 other I-Codes the ICC's adoption chart of January 2024 records for each US state](ibc-irc-code-edition-adoption-by-state/) | 56 | 2026-12-16 | [referencesource.org/ibc-irc-code-edition-adoption-by-state/](https://referencesource.org/ibc-irc-code-edition-adoption-by-state/) |
| [Minimum marriage age and exceptions by state](state-minimum-marriage-age-exceptions/) | 56 | 2026-09-30 | [referencesource.org/state-minimum-marriage-age-exceptions/](https://referencesource.org/state-minimum-marriage-age-exceptions/) |
| [US boiler and pressure vessel inspection requirements by state](boiler-inspection-requirements-by-state/) | 55 | 2026-08-05 | [referencesource.org/boiler-inspection-requirements-by-state/](https://referencesource.org/boiler-inspection-requirements-by-state/) |
| [Outboard motor spark plugs and gaps by brand, with Yamaha oil and gear lube capacities](outboard-motor-service-specs/) | 53 | 2026-12-13 | [referencesource.org/outboard-motor-service-specs/](https://referencesource.org/outboard-motor-service-specs/) |
| [PDMP Mandatory Prescriber Check Requirements by State](pdmp-mandatory-check-requirements/) | 53 | 2026-11-15 | [referencesource.org/pdmp-mandatory-check-requirements/](https://referencesource.org/pdmp-mandatory-check-requirements/) |
| [CPA continuing professional education (CPE) requirements by US jurisdiction](professional-licensing-continuing-education-by-jurisdiction/) | 53 | 2026-12-13 | [referencesource.org/professional-licensing-continuing-education-by-jurisdiction/](https://referencesource.org/professional-licensing-continuing-education-by-jurisdiction/) |
| [State public works payment bond requirements (Little Miller Acts)](state-public-works-bond-thresholds/) | 53 | 2026-12-11 | [referencesource.org/state-public-works-bond-thresholds/](https://referencesource.org/state-public-works-bond-thresholds/) |
| [Asbestos Abatement Notification Requirements, Thresholds, and Fees by State](asbestos-notification-requirements-by-state/) | 52 | 2026-08-15 | [referencesource.org/asbestos-notification-requirements-by-state/](https://referencesource.org/asbestos-notification-requirements-by-state/) |
| [Minimum auto liability insurance limits by state](auto-insurance-minimums/) | 51 | 2026-08-10 | [referencesource.org/auto-insurance-minimums/](https://referencesource.org/auto-insurance-minimums/) |
| [US graduated driver licensing requirements by state](graduated-driver-licensing/) | 51 | 2026-10-07 | [referencesource.org/graduated-driver-licensing/](https://referencesource.org/graduated-driver-licensing/) |
| [2027 health insurance open enrollment deadlines by state](health-insurance-open-enrollment-deadlines/) | 51 | 2026-12-11 | [referencesource.org/health-insurance-open-enrollment-deadlines/](https://referencesource.org/health-insurance-open-enrollment-deadlines/) |
| [Mechanics lien filing deadlines, preliminary notice requirements, and enforcement windows by US state and party role](mechanics-lien-deadlines-by-state/) | 51 | 2026-11-15 | [referencesource.org/mechanics-lien-deadlines-by-state/](https://referencesource.org/mechanics-lien-deadlines-by-state/) |
| [Nursing home minimum staffing requirements by US state — hours per resident day and RN coverage mandates after the 2026 federal repeal](nursing-home-minimum-staffing-by-state/) | 51 | 2026-11-15 | [referencesource.org/nursing-home-minimum-staffing-by-state/](https://referencesource.org/nursing-home-minimum-staffing-by-state/) |
| [Certificate of need programs by US state](state-certificate-of-need-programs/) | 51 | 2026-12-11 | [referencesource.org/state-certificate-of-need-programs/](https://referencesource.org/state-certificate-of-need-programs/) |
| [State health insurance marketplace assistance by state: who runs it, where subsidies start and stop, and what the state adds](state-marketplace-assistance-programs/) | 51 | 2026-08-19 | [referencesource.org/state-marketplace-assistance-programs/](https://referencesource.org/state-marketplace-assistance-programs/) |
| [State conformity to federal Section 179 and bonus depreciation rules](state-section-179-bonus-depreciation-conformity/) | 51 | 2026-11-26 | [referencesource.org/state-section-179-bonus-depreciation-conformity/](https://referencesource.org/state-section-179-bonus-depreciation-conformity/) |
| [Hypodermic needle gauge dimensions (OD, ID, wall thickness, dead volume)](syringe-needle-gauge-dimensions/) | 51 | 2026-08-27 | [referencesource.org/syringe-needle-gauge-dimensions/](https://referencesource.org/syringe-needle-gauge-dimensions/) |
| [Duplicate vehicle title fee and processing time by state](duplicate-vehicle-title-fee-by-state/) | 50 | 2026-08-27 | [referencesource.org/duplicate-vehicle-title-fee-by-state/](https://referencesource.org/duplicate-vehicle-title-fee-by-state/) |
| [Federal pay period calendar 2027: every pay period end and pay date](federal-pay-periods/) | 50 | 2026-12-16 | [referencesource.org/federal-pay-periods/](https://referencesource.org/federal-pay-periods/) |
| [Food color additive status in the US and the EU: FDA color additive listings and EU E-number authorisations](food-color-additive-status-us-vs-eu/) | 50 | 2026-12-12 | [referencesource.org/food-color-additive-status-us-vs-eu/](https://referencesource.org/food-color-additive-status-us-vs-eu/) |
| [Will execution requirements by state: witnesses, notarization, holographic and electronic wills](will-execution-requirements-by-state/) | 50 | 2026-08-18 | [referencesource.org/will-execution-requirements-by-state/](https://referencesource.org/will-execution-requirements-by-state/) |
| [Workers' compensation insurance requirements by US state: employee thresholds, who counts, and industry exceptions](workers-comp-coverage-thresholds-by-state/) | 50 | 2026-08-12 | [referencesource.org/workers-comp-coverage-thresholds-by-state/](https://referencesource.org/workers-comp-coverage-thresholds-by-state/) |
| [State unemployment insurance taxable wage bases and new employer tax rates by US state](state-ui-taxable-wage-bases/) | 49 | 2026-09-28 | [referencesource.org/state-ui-taxable-wage-bases/](https://referencesource.org/state-ui-taxable-wage-bases/) |
| [TLS certificate and CA requirement effective dates (CA/Browser Forum, Chrome, Mozilla)](tls-certificate-requirement-effective-dates/) | 49 | 2026-12-11 | [referencesource.org/tls-certificate-requirement-effective-dates/](https://referencesource.org/tls-certificate-requirement-effective-dates/) |
| [ACA marketplace subsidy income limits by coverage year, household size and state group](marketplace-subsidy-income-thresholds/) | 48 | 2026-11-15 | [referencesource.org/marketplace-subsidy-income-thresholds/](https://referencesource.org/marketplace-subsidy-income-thresholds/) |
| [Medicare IRMAA brackets 2027: Part B and Part D at each income](medicare-irmaa-brackets/) | 48 | 2026-12-16 | [referencesource.org/medicare-irmaa-brackets/](https://referencesource.org/medicare-irmaa-brackets/) |
| [Driver's license point systems: suspension thresholds and lookback periods by US state](driver-license-points-thresholds-by-state/) | 47 | 2026-08-10 | [referencesource.org/driver-license-points-thresholds-by-state/](https://referencesource.org/driver-license-points-thresholds-by-state/) |
| [PyTorch release, CUDA build and NVIDIA driver pairings](gpu-cuda-pytorch-compatibility/) | 47 | 2026-12-16 | [referencesource.org/gpu-cuda-pytorch-compatibility/](https://referencesource.org/gpu-cuda-pytorch-compatibility/) |
| [Home Energy Rebates — is my state's programme open, and what does it still pay for?](home-energy-rebate-program-status-by-state/) | 47 | 2026-10-30 | [referencesource.org/home-energy-rebate-program-status-by-state/](https://referencesource.org/home-energy-rebate-program-status-by-state/) |
| [SNAP gross income and asset limits by US state (BBCE)](snap-gross-income-limits-by-state/) | 47 | 2026-10-07 | [referencesource.org/snap-gross-income-limits-by-state/](https://referencesource.org/snap-gross-income-limits-by-state/) |
| [Vehicle trade-in sales tax credit rules by state -- full price taxed, or only the difference](vehicle-trade-in-sales-tax-credit-by-state/) | 47 | 2026-08-19 | [referencesource.org/vehicle-trade-in-sales-tax-credit-by-state/](https://referencesource.org/vehicle-trade-in-sales-tax-credit-by-state/) |
| [How long before a car left on your property or towed from it can legally be sold — by US state](abandoned-vehicle-private-property-timelines-by-state/) | 44 | 2026-08-18 | [referencesource.org/abandoned-vehicle-private-property-timelines-by-state/](https://referencesource.org/abandoned-vehicle-private-property-timelines-by-state/) |
| [Gas cylinder color codes by standard and country](gas-cylinder-color-codes/) | 44 | 2026-12-10 | [referencesource.org/gas-cylinder-color-codes/](https://referencesource.org/gas-cylinder-color-codes/) |
| [Workers' compensation waiting periods and retroactive thresholds by US state](wc-waiting-periods-by-state/) | 44 | 2026-08-17 | [referencesource.org/wc-waiting-periods-by-state/](https://referencesource.org/wc-waiting-periods-by-state/) |
| [Construction prompt payment act deadlines by US state — owner-to-contractor and contractor-to-subcontractor payment windows, retention release deadlines, and late-payment interest rates](construction-prompt-payment-deadlines-by-state/) | 43 | 2026-12-11 | [referencesource.org/construction-prompt-payment-deadlines-by-state/](https://referencesource.org/construction-prompt-payment-deadlines-by-state/) |
| [Criminal record expungement and sealing waiting periods by state](criminal-record-expungement-waiting-periods-by-state/) | 43 | 2026-09-02 | [referencesource.org/criminal-record-expungement-waiting-periods-by-state/](https://referencesource.org/criminal-record-expungement-waiting-periods-by-state/) |
| [LIHEAP income eligibility limits by state and household size](liheap-income-eligibility-by-state/) | 43 | 2026-11-15 | [referencesource.org/liheap-income-eligibility-by-state/](https://referencesource.org/liheap-income-eligibility-by-state/) |
| [State construction apprentice-to-journeyman ratio requirements by trade](state-apprenticeship-ratios-by-trade/) | 43 | 2026-11-26 | [referencesource.org/state-apprenticeship-ratios-by-trade/](https://referencesource.org/state-apprenticeship-ratios-by-trade/) |
| [HFC refrigerant GWP regulations by US state](hfc-refrigerant-regulations-by-state/) | 42 | 2026-12-12 | [referencesource.org/hfc-refrigerant-regulations-by-state/](https://referencesource.org/hfc-refrigerant-regulations-by-state/) |
| [OSHA fall protection trigger height by standard](osha-fall-protection-trigger-height-by-standard/) | 42 | 2026-12-13 | [referencesource.org/osha-fall-protection-trigger-height-by-standard/](https://referencesource.org/osha-fall-protection-trigger-height-by-standard/) |
| [What a food must legally contain to use its name: FDA standards of identity, in one table](food-standards-of-identity/) | 41 | 2026-08-11 | [referencesource.org/food-standards-of-identity/](https://referencesource.org/food-standards-of-identity/) |
| [State Residential Radon Disclosure, Testing, and Certification Requirements](state-radon-disclosure-requirements/) | 41 | 2026-12-11 | [referencesource.org/state-radon-disclosure-requirements/](https://referencesource.org/state-radon-disclosure-requirements/) |
| [Respirator assigned protection factors — federal OSHA and Cal/OSHA, with maximum use concentrations](respirator-assigned-protection-factors/) | 40 | 2026-11-15 | [referencesource.org/respirator-assigned-protection-factors/](https://referencesource.org/respirator-assigned-protection-factors/) |
| [Country-code top-level domain (ccTLD) local presence and eligibility requirements cross-reference](cctld-local-presence-eligibility-cross-reference/) | 39 | 2026-08-26 | [referencesource.org/cctld-local-presence-eligibility-cross-reference/](https://referencesource.org/cctld-local-presence-eligibility-cross-reference/) |
| [US state data breach notification deadlines by state](data-breach-notification-clocks/) | 39 | 2026-08-18 | [referencesource.org/data-breach-notification-clocks/](https://referencesource.org/data-breach-notification-clocks/) |
| [Annual Report Filing Requirements by State for LLCs and Corporations](state-annual-report-filing-requirements/) | 39 | 2026-10-05 | [referencesource.org/state-annual-report-filing-requirements/](https://referencesource.org/state-annual-report-filing-requirements/) |
| [Wage garnishment limits and exempt earnings by state](wage-garnishment-exemption-thresholds-by-state/) | 39 | 2026-10-05 | [referencesource.org/wage-garnishment-exemption-thresholds-by-state/](https://referencesource.org/wage-garnishment-exemption-thresholds-by-state/) |
| [Real estate transfer tax by state: rate, who pays, brackets and first-time buyer relief](state-real-estate-transfer-tax/) | 38 | 2026-08-29 | [referencesource.org/state-real-estate-transfer-tax/](https://referencesource.org/state-real-estate-transfer-tax/) |
| [What a newspaper may legally charge to publish a legal notice — by US state](legal-notice-publication-rates-by-state/) | 37 | 2026-11-15 | [referencesource.org/legal-notice-publication-rates-by-state/](https://referencesource.org/legal-notice-publication-rates-by-state/) |
| [What must pass before the next step: mandated step order in regulated processes](prerequisite-sequencing-regulated-processes/) | 37 | 2026-12-13 | [referencesource.org/prerequisite-sequencing-regulated-processes/](https://referencesource.org/prerequisite-sequencing-regulated-processes/) |
| [Vehicle Lemon Law Eligibility Thresholds by State](vehicle-lemon-law-thresholds-by-state/) | 37 | 2026-08-31 | [referencesource.org/vehicle-lemon-law-thresholds-by-state/](https://referencesource.org/vehicle-lemon-law-thresholds-by-state/) |
| [Medicaid Estate Recovery Rules by State](medicaid-estate-recovery-rules-by-state/) | 35 | 2026-09-01 | [referencesource.org/medicaid-estate-recovery-rules-by-state/](https://referencesource.org/medicaid-estate-recovery-rules-by-state/) |
| [Small Claims Court Dollar Limits by State](small-claims-court-limits-by-state/) | 35 | 2026-08-31 | [referencesource.org/small-claims-court-limits-by-state/](https://referencesource.org/small-claims-court-limits-by-state/) |
| [Final paycheck deadlines by US state — how long an employer has to pay a departing employee's last wages, quoted from the state's own labor law](final-paycheck-deadlines-by-state/) | 34 | 2026-08-31 | [referencesource.org/final-paycheck-deadlines-by-state/](https://referencesource.org/final-paycheck-deadlines-by-state/) |
| [Fire extinguisher inspection, maintenance and hydrostatic test intervals by agent type](fire-extinguisher-inspection-testing-intervals-by-type/) | 34 | 2026-08-19 | [referencesource.org/fire-extinguisher-inspection-testing-intervals-by-type/](https://referencesource.org/fire-extinguisher-inspection-testing-intervals-by-type/) |
| [Real estate appraiser temporary practice permit requirements by state: fee, duration, and per-year limit](real-estate-appraiser-temporary-permit-by-state/) | 33 | 2026-08-28 | [referencesource.org/real-estate-appraiser-temporary-permit-by-state/](https://referencesource.org/real-estate-appraiser-temporary-permit-by-state/) |
| [State insurer-of-last-resort programs — FAIR Plan / Citizens eligibility and coverage limits](state-insurer-of-last-resort-coverage-limits/) | 32 | 2026-12-11 | [referencesource.org/state-insurer-of-last-resort-coverage-limits/](https://referencesource.org/state-insurer-of-last-resort-coverage-limits/) |
| [Maximum legal vehicle size and weight limits by US state](truck-size-weight-limits-by-state/) | 32 | 2026-12-19 | [referencesource.org/truck-size-weight-limits-by-state/](https://referencesource.org/truck-size-weight-limits-by-state/) |
| [Federal hours-of-service exemptions by commercial driver operation type](federal-hours-of-service-exemptions-by-operation-type/) | 31 | 2026-12-10 | [referencesource.org/federal-hours-of-service-exemptions-by-operation-type/](https://referencesource.org/federal-hours-of-service-exemptions-by-operation-type/) |
| [Gift card expiration, fee and cash-redemption rules by state](gift-card-consumer-protections-by-state/) | 31 | 2026-08-18 | [referencesource.org/gift-card-consumer-protections-by-state/](https://referencesource.org/gift-card-consumer-protections-by-state/) |
| [OSHA training requirements by standard: topic, frequency, and CFR citation](osha-training-requirements-by-standard/) | 31 | 2026-12-13 | [referencesource.org/osha-training-requirements-by-standard/](https://referencesource.org/osha-training-requirements-by-standard/) |
| [Security deposit return deadlines by US state — the statutory clock a landlord has to return a tenant's deposit, quoted from the state statute](security-deposit-return-deadlines-by-state/) | 31 | 2026-08-26 | [referencesource.org/security-deposit-return-deadlines-by-state/](https://referencesource.org/security-deposit-return-deadlines-by-state/) |
| [Consumer contract cooling-off and rescission periods by US state and transaction type](state-consumer-cooling-off-periods/) | 31 | 2026-08-16 | [referencesource.org/state-consumer-cooling-off-periods/](https://referencesource.org/state-consumer-cooling-off-periods/) |
| [Construction retainage limits by US state — maximum withholding percentages, release deadlines, escrow requirements, and public vs private distinctions with statutory citations](construction-retainage-limits-by-state/) | 30 | 2026-08-16 | [referencesource.org/construction-retainage-limits-by-state/](https://referencesource.org/construction-retainage-limits-by-state/) |
| [Microsoft end-of-support dates: Windows, Windows Server, SQL Server, Office and .NET](microsoft-support-end-dates/) | 30 | 2026-12-16 | [referencesource.org/microsoft-support-end-dates/](https://referencesource.org/microsoft-support-end-dates/) |
| [How far off a US fuel pump, LPG meter or EV charger is allowed to be (NIST Handbook 44)](motor-fuel-dispenser-measurement-tolerances-nist/) | 30 | 2026-12-19 | [referencesource.org/motor-fuel-dispenser-measurement-tolerances-nist/](https://referencesource.org/motor-fuel-dispenser-measurement-tolerances-nist/) |
| [US state hazardous waste generator annual fees by category](hazardous-waste-generator-fees-by-state/) | 29 | 2026-10-05 | [referencesource.org/hazardous-waste-generator-fees-by-state/](https://referencesource.org/hazardous-waste-generator-fees-by-state/) |
| [Minimum wage on 1 January 2027, state by state](minimum-wage-january-2027/) | 29 | 2026-12-18 | [referencesource.org/minimum-wage-january-2027/](https://referencesource.org/minimum-wage-january-2027/) |
| [Anti-SLAPP special motion deadlines, fee-shifting and discovery stay by state](anti-slapp-motion-provisions-by-state/) | 28 | 2026-09-02 | [referencesource.org/anti-slapp-motion-provisions-by-state/](https://referencesource.org/anti-slapp-motion-provisions-by-state/) |
| [Discontinued electronic component replacement mapping](discontinued-part-replacement-mapping/) | 28 | 2026-11-01 | [referencesource.org/discontinued-part-replacement-mapping/](https://referencesource.org/discontinued-part-replacement-mapping/) |
| [Landlord retaliation presumption period by US state](landlord-retaliation-presumption-period-by-state/) | 28 | 2026-09-02 | [referencesource.org/landlord-retaliation-presumption-period-by-state/](https://referencesource.org/landlord-retaliation-presumption-period-by-state/) |
| [Military pay chart 2026: monthly basic pay by grade and years of service, and 2027](military-basic-pay/) | 28 | 2026-12-15 | [referencesource.org/military-basic-pay/](https://referencesource.org/military-basic-pay/) |
| [State controlled-substance scheduling of xylazine and tianeptine](state-emerging-substance-scheduling/) | 28 | 2026-08-19 | [referencesource.org/state-emerging-substance-scheduling/](https://referencesource.org/state-emerging-substance-scheduling/) |
| [Vehicle emissions testing: which counties require it, in which states](vehicle-emissions-testing-by-state/) | 28 | 2026-08-18 | [referencesource.org/vehicle-emissions-testing-by-state/](https://referencesource.org/vehicle-emissions-testing-by-state/) |
| [State insurance mandates for fertility treatment and IVF coverage](state-fertility-insurance-mandates/) | 26 | 2026-12-11 | [referencesource.org/state-fertility-insurance-mandates/](https://referencesource.org/state-fertility-insurance-mandates/) |
| [UL-Classified replacement circuit breaker cross-reference by panel brand](ul-classified-circuit-breaker-cross-reference-by-brand/) | 26 | 2026-12-18 | [referencesource.org/ul-classified-circuit-breaker-cross-reference-by-brand/](https://referencesource.org/ul-classified-circuit-breaker-cross-reference-by-brand/) |
| [US reciprocal (IEEPA) tariff add-on and Section 232 exceptions by HTS chapter](import-duty-and-tariffs/) | 25 | 2026-11-09 | [referencesource.org/import-duty-and-tariffs/](https://referencesource.org/import-duty-and-tariffs/) |
| [SSI state supplement amounts by state and living arrangement](ssi-state-supplement-amounts-by-state/) | 25 | 2026-12-19 | [referencesource.org/ssi-state-supplement-amounts-by-state/](https://referencesource.org/ssi-state-supplement-amounts-by-state/) |
| [State OSHA plan civil penalty maximums by violation type compared with federal](state-osha-plan-penalty-maximums/) | 25 | 2026-08-15 | [referencesource.org/state-osha-plan-penalty-maximums/](https://referencesource.org/state-osha-plan-penalty-maximums/) |
| [Federal Whistleblower Protection Filing Deadlines by Statute](whistleblower-filing-deadlines/) | 25 | 2026-08-15 | [referencesource.org/whistleblower-filing-deadlines/](https://referencesource.org/whistleblower-filing-deadlines/) |
| [EPCRA Tier II hazardous chemical inventory reporting thresholds by state](epcra-tier-ii-state-reporting-thresholds/) | 24 | 2026-09-22 | [referencesource.org/epcra-tier-ii-state-reporting-thresholds/](https://referencesource.org/epcra-tier-ii-state-reporting-thresholds/) |
| [Low-voltage fuse cross-reference by UL class and manufacturer](fuse-cross-reference-by-manufacturer-class/) | 24 | 2026-12-16 | [referencesource.org/fuse-cross-reference-by-manufacturer-class/](https://referencesource.org/fuse-cross-reference-by-manufacturer-class/) |
| [Percentage method income tax withholding: the 2027 rate schedules row by row](irs-percentage-method-withholding/) | 24 | 2026-12-19 | [referencesource.org/irs-percentage-method-withholding/](https://referencesource.org/irs-percentage-method-withholding/) |
| [Which release of your software has ML-KEM, and is post-quantum TLS on by default?](ml-kem-support-by-release/) | 24 | 2026-12-14 | [referencesource.org/ml-kem-support-by-release/](https://referencesource.org/ml-kem-support-by-release/) |
| [How long federal regulations require records to be kept: retention periods, what starts the clock, and who they bind](record-retention-periods-federal/) | 24 | 2026-12-13 | [referencesource.org/record-retention-periods-federal/](https://referencesource.org/record-retention-periods-federal/) |
| [US federal employment law thresholds by employee count](regulatory-threshold-triggers/) | 24 | 2026-09-29 | [referencesource.org/regulatory-threshold-triggers/](https://referencesource.org/regulatory-threshold-triggers/) |
| [DOT hazmat placarding requirements by hazard class (any-quantity vs. 1,001 lb threshold)](dot-hazmat-placarding-thresholds/) | 23 | 2026-12-11 | [referencesource.org/dot-hazmat-placarding-thresholds/](https://referencesource.org/dot-hazmat-placarding-thresholds/) |
| [Federal incident notification deadlines by regulation](incident-notification-deadlines/) | 23 | 2026-08-12 | [referencesource.org/incident-notification-deadlines/](https://referencesource.org/incident-notification-deadlines/) |
| [OSHA medical surveillance trigger thresholds by substance](osha-medical-surveillance-triggers/) | 23 | 2026-11-27 | [referencesource.org/osha-medical-surveillance-triggers/](https://referencesource.org/osha-medical-surveillance-triggers/) |
| [TLS certificate maximum validity by Certificate Authority: what each CA actually issues today](ca-issuance-validity/) | 22 | 2026-11-28 | [referencesource.org/ca-issuance-validity/](https://referencesource.org/ca-issuance-validity/) |
| [Filial responsibility laws by state — what each statute actually says about an adult child's liability for a parent's care](filial-responsibility-laws-by-state/) | 22 | 2026-08-29 | [referencesource.org/filial-responsibility-laws-by-state/](https://referencesource.org/filial-responsibility-laws-by-state/) |
| [Hydraulic and pipe connection type identification](hydraulic-pipe-connection-types/) | 21 | 2026-12-12 | [referencesource.org/hydraulic-pipe-connection-types/](https://referencesource.org/hydraulic-pipe-connection-types/) |
| [Meal and rest break requirements by US state — hours worked before a break is owed, its length, and whether it's paid, quoted from the state's own labor law](meal-and-rest-break-requirements-by-state/) | 21 | 2026-09-02 | [referencesource.org/meal-and-rest-break-requirements-by-state/](https://referencesource.org/meal-and-rest-break-requirements-by-state/) |
| [State pharmacy technician-to-pharmacist supervision ratios](pharmacy-technician-supervision-ratios/) | 21 | 2026-08-16 | [referencesource.org/pharmacy-technician-supervision-ratios/](https://referencesource.org/pharmacy-technician-supervision-ratios/) |
| [Life insurance premium grace periods and lapse protections by US state](life-insurance-grace-periods-by-state/) | 20 | 2026-08-17 | [referencesource.org/life-insurance-grace-periods-by-state/](https://referencesource.org/life-insurance-grace-periods-by-state/) |
| [State construction defect statute of limitations and statute of repose periods](state-construction-defect-limitations-periods/) | 20 | 2026-12-11 | [referencesource.org/state-construction-defect-limitations-periods/](https://referencesource.org/state-construction-defect-limitations-periods/) |
| [Dam safety hazard classification, inspection frequency, and owner obligations by US state](state-dam-safety-classification/) | 20 | 2026-08-18 | [referencesource.org/state-dam-safety-classification/](https://referencesource.org/state-dam-safety-classification/) |
| [The dated, ordered steps for taking a dog, cat or ferret into the United States, the European Union or Great Britain — microchip, rabies vaccination, blood test and the waiting periods between them, quoted from the law itself](pet-travel-entry-requirements/) | 19 | 2026-08-28 | [referencesource.org/pet-travel-entry-requirements/](https://referencesource.org/pet-travel-entry-requirements/) |
| [Special education initial evaluation deadlines by state — days, day type, and what starts the clock](special-education-evaluation-timelines-by-state/) | 19 | 2026-08-31 | [referencesource.org/special-education-evaluation-timelines-by-state/](https://referencesource.org/special-education-evaluation-timelines-by-state/) |
| [Does paying old debt restart the statute of limitations, by state](time-barred-debt-revival-rules-by-state/) | 19 | 2026-09-01 | [referencesource.org/time-barred-debt-revival-rules-by-state/](https://referencesource.org/time-barred-debt-revival-rules-by-state/) |
| [Eviction record sealing and expungement by US state](eviction-record-sealing-and-expungement-by-state/) | 18 | 2026-09-02 | [referencesource.org/eviction-record-sealing-and-expungement-by-state/](https://referencesource.org/eviction-record-sealing-and-expungement-by-state/) |
| [State below-cost motor fuel selling laws and minimum-markup percentages](motor-fuel-minimum-markup-laws-by-state/) | 18 | 2026-11-15 | [referencesource.org/motor-fuel-minimum-markup-laws-by-state/](https://referencesource.org/motor-fuel-minimum-markup-laws-by-state/) |
| [Notary public commission term length by US state — how many years a commission lasts before it must be renewed, quoted from the state's own statute](notary-public-commission-term-length-by-state/) | 18 | 2026-09-02 | [referencesource.org/notary-public-commission-term-length-by-state/](https://referencesource.org/notary-public-commission-term-length-by-state/) |
| [US state consumer data privacy laws: applicability thresholds by state](state-data-privacy-applicability-thresholds/) | 18 | 2026-08-12 | [referencesource.org/state-data-privacy-applicability-thresholds/](https://referencesource.org/state-data-privacy-applicability-thresholds/) |
| [Homestead exemption amounts by state](state-homestead-exemption-amounts/) | 18 | 2026-08-29 | [referencesource.org/state-homestead-exemption-amounts/](https://referencesource.org/state-homestead-exemption-amounts/) |
| [Medical conditions that disqualify a commercial driver under 49 CFR 391.41](dot-cdl-medical-disqualifying-conditions/) | 17 | 2026-12-12 | [referencesource.org/dot-cdl-medical-disqualifying-conditions/](https://referencesource.org/dot-cdl-medical-disqualifying-conditions/) |
| [Electrician licence reciprocity by state: which states accept which licences, in which direction, on what conditions](electrician-licence-reciprocity-by-state/) | 17 | 2026-10-15 | [referencesource.org/electrician-licence-reciprocity-by-state/](https://referencesource.org/electrician-licence-reciprocity-by-state/) |
| [Hazardous waste generator categories — federal vs California vs Washington thresholds and obligations](hazwaste-generator-category-thresholds/) | 17 | 2026-08-10 | [referencesource.org/hazwaste-generator-category-thresholds/](https://referencesource.org/hazwaste-generator-category-thresholds/) |
| [How long medical certificates last for pilots, commercial drivers and merchant mariners — by class, age and service type](medical-certificate-validity-by-occupation/) | 17 | 2026-12-13 | [referencesource.org/medical-certificate-validity-by-occupation/](https://referencesource.org/medical-certificate-validity-by-occupation/) |
| [Underground storage tank financial responsibility minimum coverage amounts](ust-financial-responsibility-minimum-coverage/) | 17 | 2026-08-26 | [referencesource.org/ust-financial-responsibility-minimum-coverage/](https://referencesource.org/ust-financial-responsibility-minimum-coverage/) |
| [Toll transponder interoperability: which pass works in which states](toll-transponder-interoperability/) | 16 | 2026-12-11 | [referencesource.org/toll-transponder-interoperability/](https://referencesource.org/toll-transponder-interoperability/) |
| [EPA TSCA Section 6 chemical risk management status: prohibitions, effective dates, and exemptions](tsca-section-6-chemical-risk-management-status/) | 16 | 2026-12-11 | [referencesource.org/tsca-section-6-chemical-risk-management-status/](https://referencesource.org/tsca-section-6-chemical-risk-management-status/) |
| [Clean Air Act "major source" emission thresholds by pollutant and area classification](clean-air-act-major-source-thresholds/) | 15 | 2026-12-11 | [referencesource.org/clean-air-act-major-source-thresholds/](https://referencesource.org/clean-air-act-major-source-thresholds/) |
| [Which energy code each US state enforces for new homes: the IECC edition (or state equivalent) actually in force, with effective dates and amendments, from the state rules themselves](energy-code-adoption-by-state/) | 15 | 2026-12-14 | [referencesource.org/energy-code-adoption-by-state/](https://referencesource.org/energy-code-adoption-by-state/) |
| [Lithium battery shipping limits (49 CFR 173.185)](lithium-battery-shipping-limits/) | 15 | 2026-12-13 | [referencesource.org/lithium-battery-shipping-limits/](https://referencesource.org/lithium-battery-shipping-limits/) |
| [State paid family and medical leave program contribution rates, benefits, and eligibility](state-paid-family-leave-programs/) | 15 | 2026-11-26 | [referencesource.org/state-paid-family-leave-programs/](https://referencesource.org/state-paid-family-leave-programs/) |
| [Does this vendor train AI models on your data? Per-product, per-tier, quoted from the current policy](ai-training-data-use-by-vendor/) | 14 | 2026-08-10 | [referencesource.org/ai-training-data-use-by-vendor/](https://referencesource.org/ai-training-data-use-by-vendor/) |
| [Ordering a birth certificate: each state's own fee and process](birth-certificate-fees-by-state/) | 14 | 2026-08-18 | [referencesource.org/birth-certificate-fees-by-state/](https://referencesource.org/birth-certificate-fees-by-state/) |
| [Property tax assessment appeal deadlines by state](property-tax-appeal-deadlines-by-state/) | 14 | 2026-12-15 | [referencesource.org/property-tax-appeal-deadlines-by-state/](https://referencesource.org/property-tax-appeal-deadlines-by-state/) |
| [State minimum standards for hospital financial assistance (charity care)](state-hospital-financial-assistance-thresholds/) | 14 | 2026-08-26 | [referencesource.org/state-hospital-financial-assistance-thresholds/](https://referencesource.org/state-hospital-financial-assistance-thresholds/) |
| [State pay transparency laws — salary range disclosure requirements](state-pay-transparency-salary-range-disclosure/) | 14 | 2026-08-19 | [referencesource.org/state-pay-transparency-salary-range-disclosure/](https://referencesource.org/state-pay-transparency-salary-range-disclosure/) |
| [Aircraft inspection and test intervals under 14 CFR Part 91](aircraft-inspection-and-test-intervals/) | 13 | 2026-12-11 | [referencesource.org/aircraft-inspection-and-test-intervals/](https://referencesource.org/aircraft-inspection-and-test-intervals/) |
| [Competitive bid thresholds for local government by US state — the dollar amount at which a city, county or school district must formally bid, with statutory citations](competitive-bid-thresholds-by-state/) | 13 | 2026-08-19 | [referencesource.org/competitive-bid-thresholds-by-state/](https://referencesource.org/competitive-bid-thresholds-by-state/) |
| [Certificate of Need capital expenditure thresholds by US state — dollar thresholds by facility type, covered services, reviewing agencies, and program status](con-capital-expenditure-thresholds-by-state/) | 13 | 2026-08-18 | [referencesource.org/con-capital-expenditure-thresholds-by-state/](https://referencesource.org/con-capital-expenditure-thresholds-by-state/) |
| [State small estate affidavit and simplified probate thresholds](state-small-estate-affidavit-thresholds/) | 13 | 2026-11-26 | [referencesource.org/state-small-estate-affidavit-thresholds/](https://referencesource.org/state-small-estate-affidavit-thresholds/) |
| [Winter utility shutoff/disconnection moratorium by state](utility-shutoff-moratorium-by-state/) | 13 | 2026-12-18 | [referencesource.org/utility-shutoff-moratorium-by-state/](https://referencesource.org/utility-shutoff-moratorium-by-state/) |
| [After a car is repossessed, can you get it back by paying only what's late, or must you pay off the whole loan, by state](vehicle-repossession-cure-rights-by-state/) | 13 | 2026-09-01 | [referencesource.org/vehicle-repossession-cure-rights-by-state/](https://referencesource.org/vehicle-repossession-cure-rights-by-state/) |
| [Vehicle title transfer deadlines and late penalties by state](vehicle-title-transfer-deadlines-by-state/) | 13 | 2026-08-18 | [referencesource.org/vehicle-title-transfer-deadlines-by-state/](https://referencesource.org/vehicle-title-transfer-deadlines-by-state/) |
| [Private well water testing at property sale: which states require it](well-water-testing-at-property-transfer/) | 13 | 2026-08-18 | [referencesource.org/well-water-testing-at-property-transfer/](https://referencesource.org/well-water-testing-at-property-transfer/) |
| [Captive-audience meeting bans by US state — whether an employer can require attendance at a meeting on political or religious matters, quoted from the state's own statute](captive-audience-meeting-ban-by-state/) | 12 | 2026-09-02 | [referencesource.org/captive-audience-meeting-ban-by-state/](https://referencesource.org/captive-audience-meeting-ban-by-state/) |
| [Reckless / excessive-speeding mph thresholds that trigger a criminal charge, by state](reckless-driving-speed-thresholds-by-state/) | 12 | 2026-11-15 | [referencesource.org/reckless-driving-speed-thresholds-by-state/](https://referencesource.org/reckless-driving-speed-thresholds-by-state/) |
| [Thermocouple type letter to alloy pair, ANSI/IEC color code and tolerance class](thermocouple-type-color-code-crosswalk/) | 12 | 2026-12-18 | [referencesource.org/thermocouple-type-color-code-crosswalk/](https://referencesource.org/thermocouple-type-color-code-crosswalk/) |
| [General contractor license requirements and dollar thresholds by US state](general-contractor-license-thresholds-by-state/) | 11 | 2026-10-05 | [referencesource.org/general-contractor-license-thresholds-by-state/](https://referencesource.org/general-contractor-license-thresholds-by-state/) |
| [Recreational boat safety equipment requirements by vessel length](recreational-boat-safety-equipment-requirements-by-length/) | 11 | 2026-12-13 | [referencesource.org/recreational-boat-safety-equipment-requirements-by-length/](https://referencesource.org/recreational-boat-safety-equipment-requirements-by-length/) |
| [Security deposit interest requirements by US state — which states make a landlord pay interest on a held deposit, and at what rate, quoted from the statute](security-deposit-interest-requirements-by-state/) | 11 | 2026-09-02 | [referencesource.org/security-deposit-interest-requirements-by-state/](https://referencesource.org/security-deposit-interest-requirements-by-state/) |
| [SR-22 filing duration by US state — how long you must carry the certificate, quoted from the state DMV](sr22-filing-duration-by-state/) | 11 | 2026-08-31 | [referencesource.org/sr22-filing-duration-by-state/](https://referencesource.org/sr22-filing-duration-by-state/) |
| [State Earned Wage Access (EWA) Regulatory Frameworks — Classification, Fee Caps, and Licensing Requirements](state-earned-wage-access-regulations/) | 11 | 2026-12-19 | [referencesource.org/state-earned-wage-access-regulations/](https://referencesource.org/state-earned-wage-access-regulations/) |
| [State mini-WARN act thresholds: layoff notice requirements beyond federal WARN](state-mini-warn-act-thresholds/) | 11 | 2026-08-18 | [referencesource.org/state-mini-warn-act-thresholds/](https://referencesource.org/state-mini-warn-act-thresholds/) |
| [State Opioid Initial Prescribing Limits](state-opioid-prescribing-limits/) | 11 | 2026-08-18 | [referencesource.org/state-opioid-prescribing-limits/](https://referencesource.org/state-opioid-prescribing-limits/) |
| [State prevailing wage law applicability thresholds](state-prevailing-wage-thresholds/) | 11 | 2026-08-15 | [referencesource.org/state-prevailing-wage-thresholds/](https://referencesource.org/state-prevailing-wage-thresholds/) |
| [ANSI roller chain sizes and their ISO 606 A-series and BS/DIN B-series counterparts](ansi-to-iso-roller-chain-cross-reference/) | 10 | 2026-12-18 | [referencesource.org/ansi-to-iso-roller-chain-cross-reference/](https://referencesource.org/ansi-to-iso-roller-chain-cross-reference/) |
| [State drug price transparency reporting thresholds, triggers, and penalties for pharmaceutical manufacturers](drug-price-transparency-thresholds/) | 10 | 2026-12-11 | [referencesource.org/drug-price-transparency-thresholds/](https://referencesource.org/drug-price-transparency-thresholds/) |
| [Eviction notice periods for nonpayment of rent by US state — how long a landlord must wait, quoted from the state statute](eviction-notice-periods-for-nonpayment-by-state/) | 10 | 2026-09-02 | [referencesource.org/eviction-notice-periods-for-nonpayment-by-state/](https://referencesource.org/eviction-notice-periods-for-nonpayment-by-state/) |
| [Medical malpractice certificate/affidavit of merit requirements by US state — quoted from the state statute or court rule](medical-malpractice-certificate-of-merit-by-state/) | 10 | 2026-09-02 | [referencesource.org/medical-malpractice-certificate-of-merit-by-state/](https://referencesource.org/medical-malpractice-certificate-of-merit-by-state/) |
| [Process server licensing and bond requirements by US state — who must be licensed to serve legal papers, and the dollar bond or insurance figure the statute sets, quoted from the statute itself](process-server-licensing-requirements-by-state/) | 10 | 2026-09-02 | [referencesource.org/process-server-licensing-requirements-by-state/](https://referencesource.org/process-server-licensing-requirements-by-state/) |
| [US state universal occupational license recognition laws — conditions and scope](state-universal-license-recognition-laws/) | 10 | 2026-11-13 | [referencesource.org/state-universal-license-recognition-laws/](https://referencesource.org/state-universal-license-recognition-laws/) |
| [State Worker Classification Tests — Independent Contractor vs Employee](state-worker-classification-tests/) | 10 | 2026-08-18 | [referencesource.org/state-worker-classification-tests/](https://referencesource.org/state-worker-classification-tests/) |
| [Miele vacuum cleaner bag type by model series](vacuum-filter-fitment/) | 10 | 2026-08-04 | [referencesource.org/vacuum-filter-fitment/](https://referencesource.org/vacuum-filter-fitment/) |
| [CPA licensure pathway by state](cpa-licensure-pathway-by-state/) | 9 | 2026-08-31 | [referencesource.org/cpa-licensure-pathway-by-state/](https://referencesource.org/cpa-licensure-pathway-by-state/) |
| [FLSA overtime exemption duties tests by category (29 CFR Part 541)](flsa-overtime-exemption-duties-tests/) | 9 | 2026-12-11 | [referencesource.org/flsa-overtime-exemption-duties-tests/](https://referencesource.org/flsa-overtime-exemption-duties-tests/) |
| [Jury duty employer pay requirements by US state — whether an employer must keep paying wages during jury service, how much, for how long, quoted from the state's own statute](jury-duty-employer-pay-requirements-by-state/) | 9 | 2026-09-02 | [referencesource.org/jury-duty-employer-pay-requirements-by-state/](https://referencesource.org/jury-duty-employer-pay-requirements-by-state/) |
| [Medical Debt Interest Caps and Collection Restrictions by State](medical-debt-collection-protections-by-state/) | 9 | 2026-12-19 | [referencesource.org/medical-debt-collection-protections-by-state/](https://referencesource.org/medical-debt-collection-protections-by-state/) |
| [PostgreSQL extension compatibility with PostgreSQL major versions](postgres-extension-postgresql-version-compatibility/) | 9 | 2026-11-26 | [referencesource.org/postgres-extension-postgresql-version-compatibility/](https://referencesource.org/postgres-extension-postgresql-version-compatibility/) |
| [Assistive device lemon laws by state: wheelchair and mobility device repair, replacement and refund thresholds](state-assistive-device-lemon-laws/) | 9 | 2026-08-31 | [referencesource.org/state-assistive-device-lemon-laws/](https://referencesource.org/state-assistive-device-lemon-laws/) |
| [Stolen EBT/SNAP benefit replacement policy by US state](stolen-ebt-benefit-replacement-by-state/) | 9 | 2026-08-18 | [referencesource.org/stolen-ebt-benefit-replacement-by-state/](https://referencesource.org/stolen-ebt-benefit-replacement-by-state/) |
| [State Property Tax Exemptions for Disabled Veterans — Exemption Amounts, Disability Rating Thresholds, and Eligibility Rules](veteran-property-tax-exemptions-by-state/) | 9 | 2026-08-17 | [referencesource.org/veteran-property-tax-exemptions-by-state/](https://referencesource.org/veteran-property-tax-exemptions-by-state/) |
| [Building Energy Benchmarking and Performance Standard Requirements by Jurisdiction](building-energy-benchmarking-requirements/) | 8 | 2026-08-15 | [referencesource.org/building-energy-benchmarking-requirements/](https://referencesource.org/building-energy-benchmarking-requirements/) |
| [HOA/condo assessment lien and foreclosure notice requirements by US state — quoted from the state common-interest-community statute](hoa-lien-foreclosure-notice-requirements-by-state/) | 8 | 2026-09-02 | [referencesource.org/hoa-lien-foreclosure-notice-requirements-by-state/](https://referencesource.org/hoa-lien-foreclosure-notice-requirements-by-state/) |
| [How long a money judgment stays enforceable before it must be renewed, by state](judgment-renewal-deadlines-by-state/) | 8 | 2026-09-01 | [referencesource.org/judgment-renewal-deadlines-by-state/](https://referencesource.org/judgment-renewal-deadlines-by-state/) |
| [Building permit expiry, progress and renewal rules by jurisdiction](building-permit-validity-and-renewal/) | 7 | 2026-08-11 | [referencesource.org/building-permit-validity-and-renewal/](https://referencesource.org/building-permit-validity-and-renewal/) |
| [Catalytic converter sale and possession laws by US state — who can legally buy a used converter, and what a seller must prove](catalytic-converter-theft-laws-by-state/) | 7 | 2026-08-18 | [referencesource.org/catalytic-converter-theft-laws-by-state/](https://referencesource.org/catalytic-converter-theft-laws-by-state/) |
| [DOT minimum random drug and alcohol testing rates by transportation mode](dot-random-drug-alcohol-testing-rates-by-mode/) | 7 | 2026-08-19 | [referencesource.org/dot-random-drug-alcohol-testing-rates-by-mode/](https://referencesource.org/dot-random-drug-alcohol-testing-rates-by-mode/) |
| [Septic system inspection at property sale: which states require it](septic-inspection-at-property-transfer/) | 7 | 2026-11-26 | [referencesource.org/septic-inspection-at-property-transfer/](https://referencesource.org/septic-inspection-at-property-transfer/) |
| [State Heat Illness Prevention Standards — Temperature Triggers and Required Employer Actions](state-heat-illness-prevention-standards/) | 7 | 2026-08-17 | [referencesource.org/state-heat-illness-prevention-standards/](https://referencesource.org/state-heat-illness-prevention-standards/) |
| [Short-term rental registration rules, city by city, from each city's own page](str-registration-rules-major-cities/) | 7 | 2026-10-05 | [referencesource.org/str-registration-rules-major-cities/](https://referencesource.org/str-registration-rules-major-cities/) |
| [Underground Storage Tank Operator Training Requirements by State](ust-operator-training-requirements/) | 7 | 2026-11-26 | [referencesource.org/ust-operator-training-requirements/](https://referencesource.org/ust-operator-training-requirements/) |
| [Automatic-renewal notice window by US state — how many days before a subscription renews a business must warn the consumer, quoted from the state's own statute](automatic-renewal-notice-window-by-state/) | 6 | 2026-09-03 | [referencesource.org/automatic-renewal-notice-window-by-state/](https://referencesource.org/automatic-renewal-notice-window-by-state/) |
| [Franchise termination notice and good-cause requirements by US state — quoted from the state franchise relationship statute](franchise-termination-notice-and-good-cause-requirements-by-state/) | 6 | 2026-09-02 | [referencesource.org/franchise-termination-notice-and-good-cause-requirements-by-state/](https://referencesource.org/franchise-termination-notice-and-good-cause-requirements-by-state/) |
| [Kubernetes component version skew policy: how far apart component versions can be in a supported cluster](kubernetes-version-skew-policy/) | 6 | 2026-12-10 | [referencesource.org/kubernetes-version-skew-policy/](https://referencesource.org/kubernetes-version-skew-policy/) |
| [NFA firearm category definitions and current transfer/making tax](nfa-firearm-category-definitions-and-transfer-tax/) | 6 | 2026-12-12 | [referencesource.org/nfa-firearm-category-definitions-and-transfer-tax/](https://referencesource.org/nfa-firearm-category-definitions-and-transfer-tax/) |
| [State Right-to-Repair Laws: Coverage, Requirements, and Effective Dates](state-right-to-repair-laws/) | 6 | 2026-12-11 | [referencesource.org/state-right-to-repair-laws/](https://referencesource.org/state-right-to-repair-laws/) |
| [Unemployment insurance: maximum weekly benefit and weeks of duration by US state](ui-weekly-benefit-and-duration-by-state/) | 6 | 2026-12-11 | [referencesource.org/ui-weekly-benefit-and-duration-by-state/](https://referencesource.org/ui-weekly-benefit-and-duration-by-state/) |
| [Workers' compensation medical fee schedule conversion factors by US state — reimbursement rates, service category breakdowns, fee schedule basis, and effective dates](wc-medical-fee-schedule-multipliers-by-state/) | 6 | 2026-08-18 | [referencesource.org/wc-medical-fee-schedule-multipliers-by-state/](https://referencesource.org/wc-medical-fee-schedule-multipliers-by-state/) |
| [How often gas pumps and retail scales get inspected, by state](weights-measures-device-inspection-intervals-by-state/) | 6 | 2026-08-20 | [referencesource.org/weights-measures-device-inspection-intervals-by-state/](https://referencesource.org/weights-measures-device-inspection-intervals-by-state/) |
| [CDL endorsement prerequisites and testing sequence](cdl-endorsement-prerequisites/) | 5 | 2026-12-11 | [referencesource.org/cdl-endorsement-prerequisites/](https://referencesource.org/cdl-endorsement-prerequisites/) |
| [How often elevators must be inspected in each US state: intervals, filing rules, fees and the ASME A17.1 edition enforced](elevator-inspection-requirements-by-state/) | 5 | 2026-08-11 | [referencesource.org/elevator-inspection-requirements-by-state/](https://referencesource.org/elevator-inspection-requirements-by-state/) |
| [FAA drone weight thresholds that trigger a different rule set](faa-drone-weight-thresholds/) | 5 | 2026-08-26 | [referencesource.org/faa-drone-weight-thresholds/](https://referencesource.org/faa-drone-weight-thresholds/) |
| [State life and health insurance guaranty association benefit limits — how much is protected if your insurer fails](insurance-guaranty-association-limits-by-state/) | 5 | 2026-09-30 | [referencesource.org/insurance-guaranty-association-limits-by-state/](https://referencesource.org/insurance-guaranty-association-limits-by-state/) |
| [Third-party litigation funding disclosure requirements by US state — whether the law requires a party to disclose a litigation funding agreement, to whom, and on what trigger, quoted from the statute itself](litigation-funding-disclosure-requirements-by-state/) | 5 | 2026-09-02 | [referencesource.org/litigation-funding-disclosure-requirements-by-state/](https://referencesource.org/litigation-funding-disclosure-requirements-by-state/) |
| [Which National Electrical Code edition each US state enforces: adoption status, effective dates and amendments, from the state boards themselves](nec-edition-adoption-by-state/) | 5 | 2026-11-15 | [referencesource.org/nec-edition-adoption-by-state/](https://referencesource.org/nec-edition-adoption-by-state/) |
| [Financial power of attorney execution requirements by US state — notary, witnesses, or both, quoted from the state's own statute](power-of-attorney-execution-requirements-by-state/) | 5 | 2026-09-02 | [referencesource.org/power-of-attorney-execution-requirements-by-state/](https://referencesource.org/power-of-attorney-execution-requirements-by-state/) |
| [Real estate deed witness requirements by US state — quoted from the state's own statute](real-estate-deed-witness-requirements-by-state/) | 5 | 2026-09-02 | [referencesource.org/real-estate-deed-witness-requirements-by-state/](https://referencesource.org/real-estate-deed-witness-requirements-by-state/) |
| [State tuition-free college (promise) programs: eligibility rules by state](state-promise-free-college-programs/) | 5 | 2026-10-06 | [referencesource.org/state-promise-free-college-programs/](https://referencesource.org/state-promise-free-college-programs/) |
| [DEA telemedicine controlled-substance prescribing flexibility -- extension history](dea-telemedicine-prescribing-flexibility-extensions/) | 4 | 2026-10-30 | [referencesource.org/dea-telemedicine-prescribing-flexibility-extensions/](https://referencesource.org/dea-telemedicine-prescribing-flexibility-extensions/) |
| [GIS vector format capabilities and limitations in GDAL](file-format-software-version-compatibility/) | 3 | 2026-12-12 | [referencesource.org/file-format-software-version-compatibility/](https://referencesource.org/file-format-software-version-compatibility/) |
| [Intrastate truck driver hours-of-service rules by state — where they differ from federal](intrastate-driver-hours-by-state/) | 3 | 2026-12-12 | [referencesource.org/intrastate-driver-hours-by-state/](https://referencesource.org/intrastate-driver-hours-by-state/) |
| [Electrician licence progression: training hours and prerequisites by US state](electrician-licence-progression-by-state/) | 2 | 2026-10-15 | [referencesource.org/electrician-licence-progression-by-state/](https://referencesource.org/electrician-licence-progression-by-state/) |
