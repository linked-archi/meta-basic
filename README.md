# Linked.Archi Basic

Basic is a minimal modelling language with three element types and three relationship types. It provides fallback visual notation for custom model concepts derived from Linked.Archi Core.

| Source | Published asset |
| --- | --- |
| [`basic-metamodel.ttl`](basic-metamodel.ttl) | [Metamodel manifest](https://meta.linked.archi/basic/metamodel) |
| [`basic-onto.ttl`](basic-onto.ttl) | [Ontology](https://meta.linked.archi/basic) |
| [`basic-tax.ttl`](basic-tax.ttl) | [Taxonomy](https://meta.linked.archi/basic/tax) |
| [`basic-notation.ttl`](basic-notation.ttl) | [Default rectangular notation](https://meta.linked.archi/basic/notation) |
| [`notation-bubble/basic-notation-bubble.ttl`](notation-bubble/basic-notation-bubble.ttl) | [Workshop bubble notation](https://meta.linked.archi/basic/notation-bubble) |
| [`basic-presentation-contexts.ttl`](basic-presentation-contexts.ttl) | [Presentation contexts](https://meta.linked.archi/basic/presentation-contexts) |

The metamodel manifest ties the vocabulary, taxonomy, default notation, and presentation contexts together. The Workshop context selects the [bubble notation](notation-bubble/README.md). [`module.json`](module.json) lists the canonical asset namespaces and the icon mounts. Basic imports [Core](https://meta.linked.archi/core) and [CoreVis](https://meta.linked.archi/core-vis).

Changes follow the [contributor rules](https://github.com/linked-archi/meta-index/blob/main/AGENTS.md) of `meta-index`, which validates these files and builds [meta.linked.archi](https://meta.linked.archi/) from them.

The six Turtle files retain their attribution and [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) declarations.
