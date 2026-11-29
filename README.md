# competitive-exams-chapters

Canonical chapter sources for the existing academic-content pipeline:

- NEET-UG: retain `neet-ug/<source-set>/class11|class12/<subject>/<book>/<code>.pdf`
  and its existing one-to-one OCR/Markdown mirror. Codes are stable keys, not
  display titles. `ncert` and `ncert-old` remain distinct source sets.
- Other exams: use lowercase kebab-case paths such as
  `jee-main/class11/physics/units-and-measurements.yaml`. These default to the
  `syllabus` source set. An explicit source-set folder is also supported.
- Display title and ordering are explicit metadata, independent of permanent
  chapter IDs. Do not change an ID when correcting a title.

  For subjects that need an explicit ordering independent of source filenames,
  `chapter-order.yaml` lists every chapter ID exactly once. The offline index
  validates complete coverage and uses this sequence instead of inferred filename
  weights. The NEET `ncert` Class 11 and 12 Chemistry manifests place the
  supplemental p-block chapters in their production-reference positions.

## Chapter-syllabus YAML, version 1

```yaml
schema_version: 1
document_type: chapter-syllabus
id: units-and-measurement
title: Units and Measurement
order: 1
placeholder: true
topics:
  - title: Units
    subtopics:
      - Fundamental and derived units
exclusions:
  - Demonstration only; replace with the approved exam syllabus.
```

All shown fields except `exclusions` are required; `subtopics` is optional.
An empty `topics` list is allowed only when `placeholder: true`; it records
that topic-level syllabus information is unavailable, not an approved syllabus.
`order` is a positive integer sorting weight. Duplicate YAML keys and unknown
fields are rejected. `.yaml` and `.yml` use the same schema; unrelated YAML
specifications are not chapter sources.

The three dummy Class 11 Physics workflow fixtures are isolated under each exam's
`workflow-fixtures` source set. They are not verified syllabi and deliberately
use `placeholder: true`.

The direct JEE Main, JEE Advanced and WBJEE class/subject folders contain 370
title-only placeholders from the respective production Class 11 and 12 course
structures. They use the default `syllabus` source set. Titles and order were
compared across the available language variants. In all three Class 11
Mathematics courses, Logarithms is chapter 21, between Geometric Progressions
and Some Special Series. These are not verified official syllabi and have no
topic-level content; review and complete them before generating content.
The production Class 12+ courses were empty shells, so no chapters were inferred
for them.

The [pipeline](../academic-content-pipeline/README.md#shared-chapter-sources-and-offline-index)
normalizes these inputs to Markdown for the existing generators. It derives
relative source/output references from the existing scanner/mirroring rules;
there is no second manually maintained path catalog. An offline generated index
records provenance and uses identities scoped by
`exam:source-set:class:subject:chapter-id`.

## NCERT to Exemplar chapter crosswalk

[`ncert-exemplar-crosswalk.yaml`](./ncert-exemplar-crosswalk.yaml) associates every
PDF currently in the `neet-ug/ncert` source set with an Exemplar source identity.
It contains 81 matched associations, including the confirmed NEET p-block
supplements. The 16 other Exemplar chapters are explicitly
listed as unmapped; they are not deleted or automatically added to new courses.

The `ncert` source set is NEET syllabus-aligned, not restricted to chapters
printed in newer NCERT textbooks. Class 11 Chemistry `kech204` (The p-Block
Elements) was intentionally copied from `ncert-old` because NEET includes the
topic. Its `keep511` association is confirmed; byte identity with an old source
does not make it an accidental duplicate or a reason to exclude it.
The same supplementation policy applies to Class 12: `lech107` is associated
with `class12:chemistry:leep507`. Rebuild the resolved map and index after
changing this crosswalk; older snapshots do not contain this association.

Mappings were reviewed against local chapter titles/content, not numeric offsets.
For example, `keph101` maps to `keep302`, Class 11 Biology `kebo111`
(Photosynthesis) maps to `keep413`, and Class 12 Chemistry `lech101`
(Solutions) maps to `leep502`. Singular/plural title differences are explicit
where needed. References store semantic IDs, not manually duplicated paths.

`scope: chapter-association` is important: a mapped chapter does not approve
every old Exemplar question for the current exam syllabus. Different
language-specific question counts are allowed and do not invalidate the mapping.
The crosswalk is language-independent; quiz integration should resolve each
course's requested language against the existing Exemplar output inventory.

See the [offline resolver](../academic-content-pipeline/README.md#ncert-exemplar-crosswalk)
for validating complete source coverage and producing a source-hashed JSON map.
The existing tutorial/question source scanner ignores this metadata YAML.
The extended chapter index now consumes this crosswalk to attach separate
language-specific Exemplar quiz inventories. Approved titles are used only
when the chapter PDF path/checksum matches the resolved map; neither source
PDFs nor generated tutorial/question content is modified.
