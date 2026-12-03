# gUFO-SVG 1.1 mapping

A gUFO specification ontology. Namespace `https://hiltonroscoe.com/ns/gufo/svg11#`. Turtle prefix `svg11`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary. Glossary generation, content-model automata, and infoset lowering are not part of the harness. Add them here only when this specification needs them.


Scalable Vector Graphics (SVG) 1.1 (Second Edition), W3C Recommendation, 16 August 2011. The pinned copy is `references/REC-SVG11-20110816.html`. No corrigendum of that recommendation is pinned. This repository maps that edition onto `https://hiltonroscoe.com/ns/gufo/svg2#` at `6d6dc5b555cc02943a9701128618585da5e29e6b`, whose modeled edition is "Scalable Vector Graphics (SVG) 2, W3C Candidate Recommendation Snapshot, 6 October 2026". It does not re-own SVG 2 classes. The editions differ, gufo-svg2 declares no domain class, and clause 1.3 stops before an axiom because the false owner axiom cannot be named. One recorded leaf, SVG 2 section 5.11.5 (`tabindex`), is only an SVG 2 construct with no 1.1 delta.

The gate re-extracts each `.html`, `.htm`, `.xhtml`, `.xml`, and `.txt` file in `references/` and compares it with `ontology/extracted-manifest.txt` and `ontology/provisions.tsv`. `gufo-harness-html` is already a test dependency. A PDF edition adds `com.hiltonroscoe.gufo:gufo-harness-pdf` and is not part of that comparison.


```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` is the question list. A negative is an inconsistency probe or an asserted `owl:disjointWith`. A phase passes only when all of them pass. The sibling checkout `../gufo-markup` supplies the markup import.

Definitions in the Turtle are original wording. `svg11:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.


```
references/                    pinned edition (PDF files are gitignored)
ontology/foundational.ttl      Phase 1 spine. Imports gUFO and markup. No domain class yet
ontology/foundational-abox.ttl Phase 1 examples. Empty until the first class
ontology/clauses.ttl           leaf manifest, empty until the clause map
ontology/coverage.ttl          one Coverage- entry per leaf, none yet
ontology/extracted-manifest.txt  re-extraction of references/, absent until an edition is pinned
ontology/provisions.tsv        requirement rows from that extraction
cq/                            competency-question catalogs the gate executes
docs/clause-map.md             clause to phase map, written before any class
tests are under src/test/java
skills/ontology-inconsistency-triage/
ci/gate.ps1
```

Write the clause map before adding a class. Generation declares no domain class. Do not fill the empty spine with a `gufo:Kind` of `gufo:Object`. For each construct that also exists in another ontology, record import, subclass, alignment, citation, or a shared third ontology in the module comment before the axiom. Modules of this specification import one another. Do not add classes to another specification's namespace.

Each later phase is one module, one A-box, one catalog, and one gate test. A normative production is encoded, or recorded with a rationale that names an expressivity limit.

## Event-B

This mapping stays in OWL. No Event-B context, machine, or coverage registry is added.

The closure document is `https://hiltonroscoe.com/ns/gufo/svg11#` (`ontology/foundational.ttl`). It imports `http://purl.org/nemo/gufo#` and `https://hiltonroscoe.com/ns/gufo/markup#`, and nothing else. It declares no domain class. It does not import `https://hiltonroscoe.com/ns/gufo/svg2#`. gufo-markup on main has no Event-B model; its README records that the markup modules stay unrefined. A publication, a formal language, a constraint, a violation, and a requirement level are the classes that closure contributes. Each of those is the same individual before and after every sentence of this mapping. None of them is a canvas, a DOM event, an animated value, a cloned tree, or a link traversal.

The pinned edition is Scalable Vector Graphics (SVG) 1.1 (Second Edition), 16 August 2011 (`references/REC-SVG11-20110816.html`). Encoding stopped at clause 1.3, before an owner axiom. The one coverage leaf, SVG 2 section 5.11.5, is an SVG 2 construct with no 1.1 delta, and the owner declares no class for it. A machine for a later chapter would name a concept this ontology does not import, or would invent the class the spine refused. Neither is a refinement of this ontology.

| Clause | What the edition does | Why it is not a machine |
|---|---|---|
| 1.3 | Names the SVG namespace, the public identifier, and the system identifier. Notes that a validator may have to fetch the modules of the modular DTD. | The three identifiers are names present together. The spine stops before a class, because that DTD statement is false of an SVG 2 language class and no owner axiom can be named. The fetch note does not choose a single after-state, and a validator is not a class in the closure. |
| svg2:5.11.5 | SVG 2 introduces `tabindex` for sequential focus. The Second Edition has no such attribute. | No 1.1 sentence. The owner `https://hiltonroscoe.com/ns/gufo/svg2#` declares no class. Focus order is not a carrier here. |
| 3 | The painters model paints elements in document order. A group builds a temporary canvas, then composites it. | The element, the canvas, and the paint are not in the closure. |
| 5.6 | A `use` element clones the referenced contents into a non-exposed tree and draws that clone. | The element and the clone are not in the closure. |
| 5.8 | `switch` processes the first child whose conditional attributes match. | The element and the chosen child are not in the closure. |
| 5.9 | `externalResourcesRequired` stops rendering of an element when a required resource fails. | The element and the resource are not in the closure. |
| 6 | Styling computes a used value from presentation attributes, a style sheet, or XSLT. | CSS and XSLT are not imported. The property value is not a class here. |
| 7 | A transform or a `viewBox` establishes a new user space from the current one. | The coordinate system is not a class in the closure. |
| 8–9 | Path data and basic shapes describe geometry. | The commands and the shape elements are present together. They are not a phase, and this mapping does not declare them. |
| 10 | Text layout advances a current text position as each glyph is placed. | The text element, the glyph, and the position are not in the closure. |
| 11–15 | Fill, stroke, color, gradients, patterns, clipping, masking, compositing, and filters produce a painted result. A filter applies primitives in order. | The painted region and each filter primitive are not in the closure. The primitive list is a shape of co-existing parts, not a phase this ontology holds. |
| 16 | A pointing-device action, a focus change, or a cursor move is enabled only for a hit target, and may start an animation, a script, or a hyperlink. Zoom and pan depend on the user agent. | The event and the target element are not in the closure. Zoom and pan name no single after-state. |
| 17 | Activating an `a` element traverses an IRI. An IRI reference is resolved to a resource or a fragment. | XLink is not imported. The link and the target are not classes here. |
| 18 | A script runs when the document loads or when an event attribute fires, and it may change the document through the DOM. | The script, the event, and the document are not in the closure. |
| 19 | Animation elements change an attribute over a timing interval. The model follows SMIL Animation. The DOM can change the same values from script. | SMIL Animation is not imported. The animation element, the interval, and the animated value are not classes here. |
| 20 | Font selection and kerning choose a glyph while text is laid out. | The font and the glyph are not in the closure. |
| Appendix B, and the DOM interfaces in each chapter | Interface operations read or replace document state. | DOM Level 1 and DOM Level 2 are not imported. |
| Appendix F | Several processing requirements leave the result to the implementation, or name an error value. | No single after-state is a class in the closure. |
| Appendix G | Conformance classes are conditions on a document or a viewer. | A constraint would stay a `markup:Constraint`, the same rule for every subject. This mapping declares none. gufo-markup stays unrefined. |

Chapters 1.1, 1.2, 1.4, 1.5, 1.6, 2, 4, 21, and 23, and appendices A, C, D, E, H, I, J, K, L, M, N, O, and Q, define terms, syntax, citations, or indexes. They do not distinguish a state before an event from a state after it. Appendix K names the incorporated documents. None of those documents is imported.

The OWL modules are the whole formalization.
