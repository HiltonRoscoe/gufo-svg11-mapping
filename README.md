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
