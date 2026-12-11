# Türkiye Electrification Simulator — Ember Labs

Ember Labs copy of [elektrifikasyon.org](https://www.elektrifikasyon.org) by Bahadır Gümüş:
four bilingual (TR/EN) interactive pages on how far Türkiye's final energy consumption can be electrified,
plus a methodology page.

- **Site:** `docs/` — published with GitHub Pages from `/docs` at
  <https://ember-labs-org.github.io/turkiye-electrification-simulator/>
- **Source of truth:** the upstream repository `bsgumus/elektrifikasyon`. `docs/` here is a
  generated mirror (the pages verbatim, plus the Ember Labs `config.js` and `assets/style.css`),
  pushed by the upstream `tools/publish_labs.sh` whenever the site changes. Edit upstream, not here.
- **Methodology:** [`docs/methodology.html`](docs/methodology.html), linked from the navigation of every
  page: sources, factors, calculation steps, assumptions, data terms of use and the AI-use disclosure.
- **Model and API:** all calculations run in a Cloudflare Worker that stays in the upstream repository
  and on its author's Cloudflare account; this repository holds no model code or coefficients.
  The pages call it at the `API_URL` set in `docs/config.js`.

## Owner

| Role | Person |
| :-- | :-- |
| Owner | Bahadır Gümüş |
| Backup | Carla Brown |
| Team | Europe |

## Where the model and source are kept

| What | Where | Who can get to it |
| :-- | :-- | :-- |
| Source of the pages | Bahadır's own repository [`bsgumus/elektrifikasyon`](https://github.com/bsgumus/elektrifikasyon), folder `docs/`. `docs/` in this repository is a copy of it, so the page source can also be read here. | The repository is public at the time of writing (11 Dec 2026), so anyone can read it; only Bahadır Gümüş can change it. If it is made private later, ask him for access. |
| Model, coefficients and API (Cloudflare Worker) | Folder `worker/` of the same repository. The live copy runs on Bahadır's own Cloudflare account and is deployed by him by hand. | Reading: as above. Deploying or changing the live API: Bahadır Gümüş only. |
| Ember Labs branding (`docs/config.js`, `docs/assets/style.css`) | Edited here by the Labs team; a copy is kept in `labs/` of the upstream repository and re-applied at every publish. | Labs team and Bahadır Gümüş. The publish script stops if the two copies differ, so an edit made here is not overwritten; it is copied upstream first. |

The model is not in this repository, so the [methodology page](docs/methodology.html) is where the
calculation is documented: every source, factor, calculation step and assumption, in English and Turkish.

## Data sources and terms of use

Full detail is in section 8 of the [methodology page](docs/methodology.html).

| Publication | What is used | Where it was downloaded | Terms of use |
| :-- | :-- | :-- | :-- |
| Ministry of Energy and Natural Resources (ETKB), “2025 Yılı Ulusal Enerji Denge Tablosu” (2025 National Energy Balance Table), published 13 Nov 2026 | Sheet “BİN TEP 2025”: electricity and total final consumption by sector and sub-sector, non-energy use, total final consumption | <https://enerji.gov.tr/eigm-raporlari>, section “Ulusal Enerji Denge Tabloları”, file `2025.xlsx` | The Ministry's site has no terms-of-use or licence page. Its footer carries a general copyright notice (all rights reserved) and no statement on reuse. No open licence is stated. Used with the source cited. |
| TurkStat, “Motorlu Kara Taşıtları, Nisan 2026” (Road Motor Vehicles, April 2026), bulletin no. 58042, 18 May 2026 | Attached table “Trafiğe kayıtlı otomobillerin yakıt cinsine göre dağılımı”: registered cars by fuel type at the end of April 2026 | <https://veriportali.tuik.gov.tr/tr/press/58042> | TurkStat's legal notice (<https://www.tuik.gov.tr/Kurumsal/Yasal_Uyari>) allows reuse without permission provided the source is cited. Copyright stays with TurkStat. |
| TurkStat, “İstatistiklerle Aile, 2021” (Statistics on Family, 2021), bulletin no. 45632, 12 May 2022 | Attached household tables: 25,329,833 households, reference year 2021 | <https://veriportali.tuik.gov.tr/tr/press/45632> | As above. |

EPDK: no EPDK table is used for the car counts. An earlier footnote named EPDK alongside TurkStat, but
every count on the site matches the TurkStat table above. For reference, EPDK's site has no terms-of-use
page; its annual market reports state that all rights are reserved and that content may not be used
without citing the source.

Efficiency factors, annual mileage, fuel consumption, heating values and the 950 m³ household average
are the author's assumptions, not official statistics. They are listed on the methodology page.

## Disclosure of AI use

This statement also appears inside the tool, in section 10 of the [methodology page](docs/methodology.html).

**Disclosure of AI use**  
The pages, the charts and the calculation service were coded with an AI assistant (Claude, by Anthropic),
working to the author's instructions. AI was also used to read the figures out of the energy balance
spreadsheet, to run the consistency checks, and to draft the on-page text, the methodology and the
English translation.  
The definition of the electrification rate, the choice of data sources, the car and household data, and
every efficiency and consumption assumption were set by the author, who also reviewed the text and
checked the published figures.  
As per Ember's AI use policy, responsibility for the quality and accuracy of the output lies with the author.
