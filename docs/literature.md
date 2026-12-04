# FIRETEC: research and citation context

Linn, Reisner, Colman and Winterkamp (2002) anchor the model’s research lineage. QUIC-Fire is a related faster framework, not another name for FIRETEC; evaluations against FIRETEC are model comparisons rather than observed-fire validation.

## Reviewed starting points

- [2002 foundational paper](https://doi.org/10.1071/WF02007)
- [LANL vegetation construction tool](https://github.com/lanl/Trees)
- [LANL model project presentation](https://www.nmlegis.gov/handouts/STTC%20072925%20Item%207%20FireTEC%20Fire%20Modeling%20Project.pdf)

## Seed publications

These are the explicit starting works for the network below. They include model
descriptions and selected later applications or evaluations, where listed.

- [Studying wildfire behavior using FIRETEC](https://doi.org/10.1071/wf02007) — Rodman Linn; Jon Reisner; Jonah J. Colman; J. Winterkamp (2002).
- [Numerical simulations of grass fires using a coupled atmosphere–fire model: Basic fire behavior and dependence on wind speed](https://doi.org/10.1029/2004jd005597) — Rodman Linn; Philip Cunningham (2005).

## Search scope and coverage

Source review: **2026-12-04**. Metadata retrieved: **2026-12-04T18:27:27.878324+00:00**.

Discovery used model names, developer documentation and primary publication titles.
The reproducible citation search resolves the listed seeds in OpenAlex, retrieves
their indexed references, and pages through every result of `filter=cites:SEED_ID`.
Crossref DOI lookups additionally preserve deposited reference lists in the JSON.

| Seed | OpenAlex references | Crossref deposited references | Citing records captured / query total |
| --- | ---: | ---: | ---: |
| [2002 · W2099722563](https://openalex.org/W2099722563) | 17 | 0 | 506 / 506 |
| [2005 · W2083789510](https://openalex.org/W2083789510) | 28 | 37 | 249 / 249 |

Across these seeds: **40 distinct indexed references**,
**671 distinct indexed citing works**, and **799 directed citation edges**.

This is a **one-hop citation neighborhood**, not an exhaustive bibliography of the
model or a recursive expansion of every cited paper. Zero references means no
references were supplied by that index, not that the source has no bibliography.
OpenAlex headline citation counts may differ from its retrievable query results;
both values are retained in the snapshot. Non-DOI reports, manuals, unresolved
references and recently published works may be missing. Crossref references are
deposits and are not all resolved to OpenAlex graph nodes.

Citation links are index assertions. They do not establish that a paper used the
simulator, independently validated it, or endorsed its performance. Check the
original source and tested configuration before using a work as scientific evidence.

## Download the complete captured records

- [Indexed references (CSV)](research/references.csv)
- [Indexed citing works (CSV)](research/citing-works.csv)
- [Seeds, works, directed edges, counts and Crossref reference deposits (JSON)](research/citation-network.json)

The CSVs contain all unique OpenAlex works captured in each direction; the JSON
preserves which seed cites, or is cited by, each work. Crossref-only reference
strings appear in the JSON rather than being silently omitted or guessed.

## A sample of recent citing literature

The following is an automatically selected discovery sample of up to eight records,
ordered by publication year and title. It is not a quality ranking or a manually
verified list of model applications. The downloads retain the complete captured set.

- [Προσομοίωση Εξάπλωσης Επιφανειακής Δασικής Φωτιάς σε Πειραματικές Διατάξεις Μικρής Κλίμακας](https://doi.org/10.26240/heal.ntua.30931) — Konstantinos Evangelou (2026).
- [vegFireFOAM v1.0: a Lagrangian vegetation-fire spread module for OpenFOAM](https://doi.org/10.5194/egusphere-2026-4837) — Yujia Sun; Lin Jiang (2026).
- [duet-tools: A python package for interacting with the DUET program](https://doi.org/10.1016/j.softx.2026.102686) — Niko J. Tutland (2026).
- [Wind and Slope Effects on Wildland Fire Spread: A Review of Experimental, Empirical, Mathematical, and Physics-Based Models](https://doi.org/10.3390/fire9030100) — Suhaib M. Hayajneh; Mohammad I. Alzghoul; Jamal Naser (2026).
- [Wildfire Perimeters Align with Topographic Ridge Lines: A Null Model Benchmark for Fire-Spread Modelling in 118 Korean Wildfires (2018–2025)](https://doi.org/10.3390/fire9060247) — J H Choi; Heemun Chae (2026).
- [WildFireGS: Physics-Based Wildfire Simulation in Large-Scale Semantics-Enriched Gaussian Splatting Forest Scenes](https://doi.org/10.48550/arxiv.2608.11100) — Nienke Driessen; Joris Rijsdijk; Sören Pirk; Wojtek Pałubicki; Dominik Ludewig Michels; Michael Weinmann (2026).
- [The wildfire problem – a path forward](https://doi.org/10.1016/j.firesaf.2026.104744) — Sara S. McAllister (2026).
- [The Role of Canopy Turbulence in Wildland Fire Behavior](https://doi.org/10.1146/annurev-fluid-112723-062216) — Tirtha Banerjee (2026).

## Reuse and refresh

OpenAlex supplies its metadata under [CC0](https://docs.openalex.org/additional-help/faq).
Crossref bibliographic metadata is generally reusable; deposited reference strings
may have third-party terms. Article full text, figures, simulator code and model
datasets retain their own rights. No article full text or model data is included.

The reviewed seed catalog and explicit refresh script live in the
[administration repository](https://github.com/Burnament/administration-).
See its `docs/model-catalog.md` for the command, coverage gaps and review procedure.
Refresh does not run during site builds. [Model assumptions and integration status](model.md)
remain separate from bibliographic discovery.
