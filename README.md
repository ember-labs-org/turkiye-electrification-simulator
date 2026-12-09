# Türkiye Electrification Simulator — Ember Labs

Ember Labs copy of [elektrifikasyon.org](https://www.elektrifikasyon.org) by Bahadır Gümüş:
four bilingual (TR/EN) interactive pages on how far Türkiye's final energy consumption can be electrified.

- **Site:** `docs/` — published with GitHub Pages from `/docs` at
  <https://ember-labs-org.github.io/turkiye-electrification-simulator/>
- **Source of truth:** the private upstream repository `bsgumus/elektrifikasyon`. `docs/` here is a
  generated mirror (the four pages verbatim, plus the Ember Labs `config.js` and `assets/style.css`),
  pushed by the upstream `tools/publish_labs.sh` whenever the site changes. Edit upstream, not here.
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
| Source of the four pages | Private repository `bsgumus/elektrifikasyon` | Bahadır Gümüş; ask him for access |
| Model, coefficients and API (Cloudflare Worker) | The same private repository, deployed on Bahadır's own Cloudflare account | Bahadır Gümüş |

The methodology notes need to explain how results are calculated, because the model itself isn't in this repository.

## Disclosure of AI use

> **Draft for the owner to confirm.** Edit the second line so it says what AI and people each did on this tool, copy the statement into the tool's methodology or info panel, then delete this note.

**Disclosure of AI use**  
Front-end designed with AI. Data and methodology curated and verified by humans.  
As per Ember's AI use policy, responsibility for the quality and accuracy of the output lies with the author.
