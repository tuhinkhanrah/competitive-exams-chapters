# competitive-exams-chapters

Canonical chapter sources for the existing academic-content pipeline:

- NEET-UG: retain `neet-ug/<source-set>/class11|class12/<subject>/<book>/<code>.pdf`
  and its existing one-to-one OCR/Markdown mirror. Codes are stable keys, not
  display titles. `ncert` and `ncert-old` remain distinct source sets.
- Other exams: use lowercase kebab-case paths such as
  `jee-main/class11/physics/units-and-measurements.yaml`. These default to the
  `syllabus` source set. An explicit source-set folder is also supported.
- Display titles and ordering are independent of permanent chapter IDs. Do not
  change an ID when correcting a title.

  JEE Main, JEE Advanced and WBJEE use a `chapter-order.yaml` in each
  exam/class/subject folder. It lists every chapter ID exactly once; insert or
  remove IDs there when the chapter inventory changes. The offline index
  validates complete coverage and uses this sequence. The NEET `ncert` Class 11
  and 12 Chemistry manifests place the supplemental p-block chapters in their
  production-reference positions.
  Rebuild index and proposal snapshots after changing chapters or their order.
  Removing an `order` field changes the source-file checksum even when syllabus
  text is unchanged, so existing generated-artifact provenance may be reported
  as stale and must be reviewed.

## Chapter-syllabus YAML, version 1

```yaml
schema_version: 1
document_type: chapter-syllabus
id: units-and-measurement
title: Units and Measurement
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
An optional `order` is a positive integer sorting weight for chapters without a
manifest. A manifest overrides individual chapter order values; if neither
provides an order, the index reports `missing-chapter-order`. Duplicate YAML
keys and unknown fields are rejected. `.yaml` and `.yml` use the same schema;
unrelated YAML specifications are not chapter sources.

## Syllabus-to-chapter rules

The collected subject syllabus references are organized under
[`syllabus-references/`](./syllabus-references/):

- [Mathematics](./syllabus-references/mathematics-syllabus.md)
- [Chemistry](./syllabus-references/chemistry-syllabus.md)
- [Physics](./syllabus-references/physics-syllabus.md)

Use the exam-specific official syllabus prompts in
[`academic-content-pipeline/prompts/generator/syllabus`](../academic-content-pipeline/prompts/generator/syllabus)
as the authority for exam coverage. Use the collected subject references to
guide chapter boundaries, names, and topic grouping; do not include reference
topics that are outside the applicable official syllabus.

Keep separate chapter inventories for each exam, class, and subject. Preserve
the chapter IDs, titles, and order unless a syllabus-driven structural change is
needed. Map each applicable official syllabus item into its chapter with enough
detail to retain its stated concepts, methods, conditions, and named cases;
avoid compressing distinct requirements into vague umbrella topics.

When an official syllabus explicitly names a subject area that the reference
does not provide as a separate chapter, it may be represented by its own
exam-specific chapter rather than hidden inside a broader chapter. For example,
WBJEE Class 11 Mathematics has a standalone `Logarithms` chapter because the
official syllabus lists it explicitly (definition, general properties, and
change of base); the collected Mathematics reference groups topics differently.
WBJEE Class 11 also has a `Mathematical Induction` chapter because the official
syllabus includes it, although it is absent from the collected Mathematics
reference.

Treat these YAMLs as syllabus compilations that still need review against the
relevant official prompt and reference before content generation. Physics and
Chemistry chapter files remain marked as placeholders until that review is
complete.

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
