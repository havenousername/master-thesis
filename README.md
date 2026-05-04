# Hierarchical Knowledge Graph Based Recommendation

**Master's Thesis** Technical University of Munich · Chair of Connected Mobility

**Author:** Cristea Andrei

**Supervisor:** Wolfgang Wörndl

**Grade:** 1.7 (Gut)

**Defended:** July 2025

---

## Abstract

This thesis introduces a hierarchical knowledge graph architecture for travel destination recommendation. The system encodes semantic dependencies between regions, subregions, and points of interest (POIs) using RDF and OWL 2, enabling ontology-driven reasoning over a 5-level geographic hierarchy (Earth → Continent → Continent Region → Country → District).

A formal OWL 2 ontology with Description Logic axioms (TBox/RBox) defines the knowledge structure. A TBox decidability limitation caused by recursive quality class containment was resolved through role composition refactoring, replacing class-based modeling with `hasFQuality` relations inferred via composition rules.

The system constructs its knowledge base through a parallel federated SPARQL pipeline over Wikidata and DBpedia, producing **7.4M+ statements** with a **13.97× expansion ratio** through inference. A node-based Ant Colony Optimization (ACO) algorithm handles POI selection using pheromone-guided search with entropy-weighted diversity.

Two SPARQL-based recommendation strategies were implemented: **ExactlyAs** (exact preference matching) and **GreaterThan** (relaxed threshold matching with tolerance μ and weighted delta scoring), both with built-in explainability.

Evaluation through a user study showed **83.3% preferred the hierarchical version** for usefulness. Quantitative ILD analysis across 4 profiles validated the accuracy-diversity tradeoff. Graph model quality was confirmed by reducing spurious blank nodes from 15,895 to 1,952 through corrected semantic modeling.

## Architecture

The system consists of four main components:

- **Content Analyzer** — Federated SPARQL queries over Wikidata/DBpedia with ACO-based POI selection, populating a GraphDB instance
- **Profile Learner** — Computes user-to-region influence scores from preferences mapped to the ontology's feature-quality model
- **Filtering Component** — SPARQL-based recommendation algorithms (ExactlyAs / GreaterThan) with spreading activation for personalization
- **Feedback Loop** — Spring Boot service managing user history and preference evolution

## Key Contributions

- **Formal OWL 2 ontology** with DL axioms for hierarchical geographic and feature-quality modeling, including a novel resolution of TBox undecidability via role composition
- **Node-based ACO algorithm** for POI selection with entropy-weighted diversity scoring, adapted from classical graph-based ACO to independent node selection
- **Parallel federated SPARQL pipeline** constructing a 5-level hierarchy from Wikidata/DBpedia (7.4M+ statements, 13.97× expansion)
- **Two SPARQL-based recommendation strategies** with explainability — ExactlyAs (exact matching) and GreaterThan (relaxed threshold with weighted delta scoring)
- **Comprehensive evaluation** combining user study (83.3% preference), ILD diversity analysis across 4 profiles, and graph quality validation (blank node reduction from 15,895 → 1,952)

## Tech Stack

`RDF` `OWL 2` `SPARQL` `GraphDB` `Java` `Spring Boot` `Wikidata` `DBpedia` `React` `Leaflet`

## Documents

| Document | Description |
|---|---|
| [`documents/thesis.pdf`](documents/thesis.pdf) | Full thesis document |
| [`documents/presentation.pdf`](documents/presentation.pdf) | Defence presentation slides (27 slides) |

## Implementation Repositories

The system is implemented as a microservice architecture across three repositories:

| Repository | Description |
|---|---|
| [destirec-rdf](https://github.com/havenousername/destirec-rdf) | Core backend — ontology, SPARQL pipelines, ACO algorithm, federated queries, recommendation engine (Java/Spring) |
| *[Frontend](https://github.com/havenousername/destination-finder)* | React application with Leaflet map visualization, preference controls, and hierarchical region browsing |
| *[Legacy backend](https://github.com/havenousername/destination-finder-server)* | Original data backend (from guided research and prev. work) |

## Citation

```bibtex
@mastersthesis{cristea2025hierarchical,
  title     = {Hierarchical Knowledge Graph Based Recommendation},
  author    = {Cristea, Andrei},
  school    = {Technical University of Munich},
  year      = {2025},
  type      = {Master's Thesis},
  note      = {Chair of Connected Mobility, Supervisor: Wolfgang Wörndl}
}
```

## License

This thesis and its contents are the intellectual property of the author. The code repositories are available under their respective licenses.
