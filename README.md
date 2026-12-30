# Breno Soares Tiburcio

I build data pipelines and analytical models, and I like work where the method has to be
explained as well as run.

Website: [stiburcio.com](https://www.stiburcio.com)

## Projects

### Case studies

- **London's Railway Network** ([case study](https://www.stiburcio.com/cases/tfl)), in two repositories, split at the gold layer of the warehouse:
  - **[tfl-pipeline](https://github.com/Breno-st/tfl-pipeline)** (data engineering): collects TfL data from the REST API and the NUMBAT workbooks, lands it as raw files (bronze), cleans it into validated tables (silver), and models it as a star schema in a Microsoft Fabric warehouse (gold) with business views, orchestrated with Fabric notebooks.
  - **[tfl-railway-analysis](https://github.com/Breno-st/tfl-railway-analysis)** (data science): reads those gold views for the network analysis: backbones, communities, similarity, cross-layer, corridor and disruption indicators, and the data behind the visualisations. It starts from my MSc thesis code (a graph model in Neo4j and NetworkX) and follows the method through to the current implementation.

### Libraries and tools

- **[ds_utils](https://github.com/Breno-st/ds_utils)**: a small Python library of numerical analysis, learning algorithms and tuning tools that I wrote and reuse in my own projects.
- **[neat-it](https://github.com/Breno-st/neat-it)**: a small shell script that renames photos and videos to a standard date-based name.

## MSc in Data Science Coursework

Course projects that include code, kept as a record and not maintained:

- [numerical-analysis](https://github.com/Breno-st/numerical-analysis)
- [ml-classification-evaluation](https://github.com/Breno-st/ml-classification-evaluation)
- [data-mining-patterns](https://github.com/Breno-st/data-mining-patterns)
- [finance-stochastic](https://github.com/Breno-st/finance-stochastic)
- [artificial-intelligence](https://github.com/Breno-st/artificial-intelligence)
