# Clause-to-phase map

Scalable Vector Graphics (SVG) 1.1 (Second Edition), W3C Recommendation, 16 August 2011. The pinned copy is `references/REC-SVG11-20110816.html`. This version is `https://www.w3.org/TR/2011/REC-SVG11-20110816/`. No corrigendum of that recommendation is pinned.

This repository is a mapping item, not a second SVG language. Namespace `https://hiltonroscoe.com/ns/gufo/svg11#`. Prefix `svg11`. `tracks` is null. `members` is empty. This item owns no citation-graph IRIs.

The clause map is written before any axiom. No axiom follows it.

## Edition test

The cited edition is the bibliographic entry on the pinned recommendation: "Scalable Vector Graphics (SVG) 1.1 (Second Edition), W3C Recommendation, 16 August 2011".

The modeled edition is the string in the spine comment of `https://hiltonroscoe.com/ns/gufo/svg2#` at `6d6dc5b555cc02943a9701128618585da5e29e6b`: "Scalable Vector Graphics (SVG) 2, W3C Candidate Recommendation Snapshot, 6 October 2026". The pinned SVG 2 copy in that repository is `references/CR-SVG2-20261006.html`.

The strings match only for the same document, the same edition, and the same date, and the entry is not an implementation-defined alternative. These strings name different editions and different dates. Same edition is an import only when no owner axiom is false. These are not the same edition, so the spine does not `owl:imports` `https://hiltonroscoe.com/ns/gufo/svg2#` and does not subclass an SVG 2 class.

SVG 1.0 (4 September 2001), this Second Edition, and SVG Tiny 1.2 (22 December 2008) roll up under gufo-svg2. This mapping does not declare `cit:citedEdition`, `cit:modeledBy`, or `cit:modeledEdition`. There is no citation-record module. The spine does not import `https://hiltonroscoe.com/ns/gufo/citation#`.

## Owner

gufo-svg2 at that commit records the Candidate Recommendation and declares no domain class. It states no owner axiom. This mapping does not re-own SVG 2 classes and does not declare them in `https://hiltonroscoe.com/ns/gufo/svg11#`.

Where a 1.1 construct would be that same class and no owner axiom is false, the row would use the SVG 2 IRI. No such class IRI is declared. Where a 1.1 axiom is false of the SVG 2 class, the row would be a new class, `markup:alignsWith`, and the named axiom. The axiom cannot be named, so that row stops.

## Incorporated documents

Appendix K.1 of the pinned recommendation names these normative references. None is imported. None receives a citation individual. The mapping stops at clause 1.3, before a class of any of them: ATAG, BCP47, COLORIMETRY, CSS2, DOM1, DOM2, DOM2EVENTS, DOM2STYLE, DOM2VIEWS, ECMA-262, ICC42, ISO8601, JPEG, GML, PNG, PORTERDUFF, RFC1951, RFC1952, RFC2046, RFC2119, RFC2318, RFC2397, RFC2616, RFC2732, RFC3023, RFC3629, RFC3986, RFC3987, RFC4329, SMILANIM, SRGB, UAX9, UNICODE, XLINK, XML10, XML-BASE, XML-NS, XML-SS, XSL.

CSS2's entry points authors at a later CSS edition. That is not a match with one modeled edition, and it is not decided here.

## Rows

| Construct | Clause | Sentence | Row |
|---|---|---|---|
| Public identifier and system identifier of the SVG 1.1 DTD | 1.3 `intro-NamespaceAndDTDIdentifiers` | The 1.1 statement is false of an SVG 2 language class, and gufo-svg2 states no axiom that names that fact | Stop. Do not import. Do not subclass. Do not declare a class. Do not state `markup:alignsWith` |
| `tabindex` | SVG 2 5.11.5 `struct-tabindexattribute` | Only an SVG 2 construct with no 1.1 delta | Recorded. The owner declares no class |

The namespace name `http://www.w3.org/2000/svg` is stated in clause 1.3 and is not the false axiom. It is not given a class in either namespace by this mapping.

## Stop

Clause 1.3, "SVG Namespace, Public Identifier and System Identifier".

The clause states a public identifier and a system identifier for an SVG 1.1 DTD. Appendix K.2.1 of the modeled SVG 2 edition removes references to the SVG DTD, and K.2.27 removes the DTD appendix. That 1.1 statement is false of an SVG 2 language class. gufo-svg2 declares no such class and no such axiom, so the owner axiom cannot be named. Encoding stops at this clause.

## Recorded leaf

SVG 2 section 5.11.5 is the `tabindex` attribute. The Second Edition does not define that attribute, so there is no 1.1 delta to align. The leaf is recorded. The rationale names that limit and the missing owner `https://hiltonroscoe.com/ns/gufo/svg2#`.

## How this ontology refers to others

| Construct | Relation | Where it is written |
|---|---|---|
| gUFO | Import | The spine |
| markup | Import | The spine. Publication, formal language, constraint, violation, amends, and alignsWith stay in `https://hiltonroscoe.com/ns/gufo/markup#`. `markup:alignsWith` is not redeclared |
| SVG 2 | Not an import | Editions differ, and no owner axiom can be named. The spine comment states the stop |
| citation vocabulary | Not imported | This item owns no citation-graph IRIs. The spine does not import `https://hiltonroscoe.com/ns/gufo/citation#` |

## Phases

| Phase | Module | Leaves |
|---|---|---|
| P1 | `ontology/foundational.ttl` | No domain class. Clause 1.3 is the stop. |
| P1 | `ontology/clauses.ttl` | `svg2:5.11.5`, recorded. Not an axiom. |

The leaf enumeration is `ontology/clauses.ttl`. Coverage is `ontology/coverage.ttl`. One entry for the recorded leaf. Predicates are the `cov` vocabulary at `https://hiltonroscoe.com/ns/gufo/coverage#`. The reasoned spine does not import that vocabulary.

## Leaf rules

- Status of `svg2:5.11.5` is `recorded`, with `nonAxiomatizationRationale`.
- Clause 1.3 is not closed by a recorded rationale. It is the stop.
- `ontology/extracted-manifest.txt` and `ontology/provisions.tsv` are the re-extraction of the pinned Second Edition. They are not a clause-to-class map.
