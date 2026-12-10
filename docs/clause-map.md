# Clause-to-phase map

Modeled edition: RFC 20, 16 October 1969, Internet Standard, "ASCII format for Network Interchange." The code table is the one the RFC copies from USAS X3.4-1968. No corrigendum or erratum is in force for that RFC.

Pinned file: `references/rfc20.html`. It is the rfc-editor HTML of RFC 20. The extractor reads `h1`–`h6`, and that file marks the same sections as `span` elements with classes `h1`, `h2`, and `h3`. Those spans are promoted to headings, keeping the rfc-editor section ids. Paragraphs 6.1 through 6.5 are numbered in the text and are not marked as headings there; each is promoted to an `h3` so the numbered section is a leaf. The prose is the RFC text.

Family documents recorded by formalize-everything, and the row for each, decided before any class:

| Document | Cited edition | Ontology and modeled edition | Test and row |
|---|---|---|---|
| gUFO | — | `http://purl.org/nemo/gufo#` | Spine import. Not a reference-table row |
| markup | — | `https://hiltonroscoe.com/ns/gufo/markup#` | Spine import. Not a reference-table row |
| RFC 20 | 16 October 1969 | This ontology. Modeled edition "RFC 20, 16 October 1969, copying the USAS X3.4-1968 code table" | The subject |
| USAS X3.4-1968 | 1968, the table the RFC copies | No ontology | T4 citation. `markup:ReferencedPublication`. The code classes stay in this namespace because the RFC states that table |
| ANSI X3.4, undated (`https://w3id.org/xml-references/standard/ansi-x3.4`) | undated | No ontology | T4 citation. Not the 1968 edition and not the 1986 edition |
| ANSI X3.4-1986 | 1986 | No ontology | T4 citation. A later national edition. "Latest issue" does not make the edition strings match. Not an import and not a subclass |
| ECMA-6 | ISO 7-bit set | No ontology | T4 citation. A different standard. Not an import. No ECMA class is declared |
| RFC 20 info page | the same RFC | This document | Not a second edition |
| USAS X3.4-1968 appendixes | named in the notes, absent from the pinned text | No ontology | T4 citation. Their rules are not axioms |

Alternatives the text leaves open, encoded here rather than treated as other editions: the receiving host chooses the break character; line feed may be read as new line by agreement; column 2 row 3 may take a pounds-sterling substitute when the number sign is not required; several graphics are for international interchange only after the parties agree.

Grove, XDM, the function library, and serialization are not incorporated. XML, SGML, and Unicode are not incorporated.

## Phases

| Phase | Module | Leaves |
|---|---|---|
| P1 | `ontology/foundational.ttl` | None. Imports only |
| P2 | `ontology/language.ttl` | 0 interchange, 1 scope |
| P3 | `ontology/code.ttl` | 2 code table, 3 bit order and edition designation |
| P4 | `ontology/characters.ttl` | 4.1, 4.2, 5.1, 5.2, 5.3 |
| P5 | `ontology/constraints.ttl` | 6.1, 6.2, 6.3, 6.4, 6.5, and the shift and separator rules of 5.2 |
| Citation | `ontology/references.ttl` | The T4 individuals. Not a reasoned import of another specification ontology |

Parents `title`, `4`, `5`, and `6` are not leaves. Their openings do not add a norm beyond the child leaves, except the title opening, which is leaf 0.

## Type and token

A code position and a character are abstract individuals. The position is not the character. `ascii:assignedCharacter` is functional and inverse-functional. Delete is a character and is disjoint with the control characters. A host is a functional complex. A break convention and a new-line agreement are relators. A shifted span is a situation.

## Gate checks for the rows

No owner axiom is imported from a missing shared model. The negative probes are: the coded set is not an object; an interchange byte with the high-order bit set is inconsistent; a code value of 128 is inconsistent; a shifted span is not given the standard-table reading; the separator order is asymmetric; a pounds-sterling substitute is not the standard assignment of column 2 row 3; delete is disjoint with the control characters; a graphic is disjoint with a control.
