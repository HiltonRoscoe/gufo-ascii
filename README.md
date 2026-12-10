# gUFO-ASCII

A gUFO specification ontology. Namespace `https://hiltonroscoe.com/ns/gufo/ascii#`. Turtle prefix `ascii`.

The ontology is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Each ontology document states `dct:license` with that URI.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary.

Generated from `gufo-spec-archetype` at its default branch. `ci/upstream.lock` names `gufo-coverage`, `gufo-harness`, and `gufo-markup` at `main`.

## Edition

RFC 20, 16 October 1969, the Internet Standard "ASCII format for Network Interchange." The code table is the USAS X3.4-1968 table the RFC copies. ANSI X3.4-1986, the undated ANSI X3.4 identifier, and ECMA-6 are citations. They are not imports. No corrigendum is in force.

`references/rfc20.html` is the pinned edition. The gate re-extracts it into `ontology/extracted-manifest.txt` and `ontology/provisions.tsv`. The USA standard text uses shall / should / may, so `ci/policy.properties` selects that extractor. No PDF is committed. `ascii:specQuote` is declared and unused.

## Gate

```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` is the question list. A negative is an inconsistency probe or an asserted `owl:disjointWith`. The sibling checkout `../gufo-markup` supplies the markup import.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

## Layout

```
references/rfc20.html          pinned RFC 20
ontology/foundational.ttl      spine. Imports gUFO and markup. No domain class
ontology/language.ttl          publication, coded set, interchange byte, host breaks
ontology/code.ttl              128 positions, bits, binary collation
ontology/characters.ttl        controls, graphics, delete
ontology/constraints.ttl       shift, separators, topics left undefined
ontology/references.ttl        citation records. Not an import of another code ontology
ontology/clauses.ttl           leaf manifest
ontology/coverage.ttl          one Coverage- entry per leaf
docs/clause-map.md             clause to phase map and reference rows
eventb/                        Camille developments and the coverage registry
```

The reference rows are in `docs/clause-map.md` and in each module comment, ahead of the axioms.

## Event-B

`references/rfc20.html` is the sentence. Camille text under `eventb/` is the formalization of the transitions that reading selects. `eventb/behavior-coverage.ttl` is the registry. It imports `https://hiltonroscoe.com/ns/gufo/eventb-coverage#` and does not import an ASCII module. No reasoned module imports that vocabulary. Rodin project saves are not committed. The ontology text remains CC BY 4.0.

Shift out and shift in are two developments on `ascii:ShiftedSpan`, because the after-states differ. Backspace, line feed, carriage return, space, delete, the heading and text bounds, end of transmission, and end of block each have their own development. International use of the marked graphics is enabled only when the parties agree. Collation order and the separator hierarchy stay in OWL. A host break, a new-line agreement, and the other optional control effects are recorded, because the edition does not choose one after-state.
