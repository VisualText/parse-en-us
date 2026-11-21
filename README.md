# Full USA English Parser

[![PyPI: NLPPlus](https://img.shields.io/pypi/v/NLPPlus?label=PyPI%20NLPPlus&logo=pypi&logoColor=white)](https://pypi.org/project/NLPPlus/) [![npm: nlpplus](https://img.shields.io/npm/v/nlpplus?label=npm%20nlpplus&logo=npm)](https://www.npmjs.com/package/nlpplus)

This is a full English Parser for USA English created by Amnon Meyers

It was developed over the period of many years in a bottom up manner. It uses the older Wordnet dictionary for parts of speech and uses only syntax, no semantics.

## Starting Template

It is recommended that if full parsing of English is needed in an analyzer, to start with this. It has been used as the basis for numerous text analyzers throughout the years.

## Cross-repo release automation

This repo participates in the VisualText cross-repo release "percolation"
system: submodule bumps flow downstream automatically via `repository_dispatch`.
See **[nlp-engine/docs/PERCOLATION.md](https://github.com/VisualText/nlp-engine/blob/master/docs/PERCOLATION.md)** for the full map.
