# Plant Phenology Ontology (PPO) at a glance

![Plant Phenology Ontology (PPO) overview: Top level; Reused ontologies; Domain](overview.svg)

Drawn from PPO in this repository. Counts include imported terms where the release contains them.

## What is inside

| Layer | Parts |
| --- | --- |
| Top level | Continuants (5), Occurrents (3) |
| Reused ontologies | Plant Ontology (127), Gene Ontology (31), Uberon anatomy (3) |
| Domain | Plant phenological trait (273), Reproductive structure (32), Strobilus development stage (12), Non-senesced flower (11), True leaf (11), Non-senesced megasporangiate strobilus (6), New vegetative shoot system (5), Non-dormant reproductive bud (5) |

## Relationships on the map

- Plant phenological trait → `quality of` → Plant Ontology
- Non-senesced megasporangiate strobilus → `participates in` → Strobilus development stage
- Reproductive structure → `participates in` → Strobilus development stage
- Reproductive structure → `has visible part` → Non-senesced flower
- Reproductive structure → `participates in` → Gene Ontology

## Try a query

This lists the largest class families. It works in any SPARQL 1.1 tool.

```sparql
# The classes with the most direct subclasses: a quick way to see how an ontology is organized.
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?children (SAMPLE(STR(?l)) AS ?label) ?class WHERE {
  { SELECT ?class (COUNT(DISTINCT ?child) AS ?children) WHERE {
      ?child rdfs:subClassOf ?class FILTER(isIRI(?class) && isIRI(?child))
    } GROUP BY ?class ORDER BY DESC(?children) LIMIT 12 }
  OPTIONAL { ?class rdfs:label|skos:prefLabel ?l FILTER(LANG(?l) = "" || LANGMATCHES(LANG(?l), "en")) }
} GROUP BY ?class ?children ORDER BY DESC(?children) ?class
```

## Browse the graph

[`webvowl/`](webvowl/) holds a static [WebVOWL](https://github.com/VisualDataWeb/WebVOWL) graph of the main terms. It needs no server code. From the repository root:

```bash
python -m http.server -d docs/overview/webvowl 8000
```

Then open <http://localhost:8000>. It also works as it is on GitHub Pages. WebVOWL keeps its MIT license.
