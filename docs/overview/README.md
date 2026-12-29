# RealEstateCore (REC) at a glance

![RealEstateCore (REC) overview: Places; Things and people; Activity and records](overview.svg)

Drawn from RealEstateCore 4.2.0. Counts include imported terms where the release contains them.

## What is inside

| Layer | Parts |
| --- | --- |
| Places | Architecture (15), Rooms (92), Zones (6), Building elements (7) |
| Things and people | Assets (64), Agents (5), Collections (8) |
| Activity and records | Events (48), Information (19) |

## Relationships on the map

- Assets → `locatedIn` → Architecture
- Building elements → `locatedIn` → Architecture
- Collections → `includes` → Architecture
- Architecture → `ownedBy` → Agents
- Assets → `servicedBy` → Agents
- Events → `leasee` → Agents
- Architecture → `area` → Information
- Assets → `geometry` → Information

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
