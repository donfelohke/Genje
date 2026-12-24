# GENJE — KINETOGRAPHY LAB Research Programme

**Date:** 2026-12-24  
**Status:** RESEARCH / PROGRAMME SPECIFICATION  
**Implementation:** No released product, production parser, notation editor, motion-capture pipeline or validated commercial market is claimed.

## 1. Purpose

KINETOGRAPHY LAB is a proposed research environment for the study, authoring, annotation, preservation, analysis and interoperability of human movement. It builds on GENJE's existing Movement IR, Labanotation, movement/music interoperability and notation-validation records. It does not replace those specialist records.

The programme treats movement as embodied knowledge. A notation score, measured trajectory, observed performance, choreographic intention and computationally generated sequence are different kinds of artefacts and must remain distinguishable.

## 2. Research questions

1. How do Kinetography Laban/Labanotation, LMA, choreology and related traditions represent movement?
2. What do their practitioners, teachers, notators, books, archives and first-person accounts say about practice and interpretation?
3. Which parts of movement can be represented computationally without erasing ambiguity, context or authorship?
4. How can notation, annotation, motion capture, animation and music timelines interoperate while exposing information loss?
5. What workflows do notators, choreographers, performers, teachers, researchers and archivists actually need?
6. Which tools can support those workflows locally, accessibly and sustainably?
7. What institutional and commercial needs are evidenced, and who has budget authority?

## 3. Historical and scholarly programme

Build a source-led bibliography and historical map around Rudolf Laban, Mary Wigman, Irmgard Bartenieff and Ann Hutchinson Guest, alongside relevant practitioners, notators, theatre/dance institutions and scholarly critics.

For each individual or institution record:
- primary books, papers, scores, interviews and archival records;
- edition, publisher, date, language and bibliographic identifiers;
- documented teaching and professional lineage where supported;
- first-person accounts and practitioner experience, clearly attributed;
- differences in terminology and method across periods and institutions;
- controversies, limitations, critique and unresolved interpretation.

Do not invent personal experiences or imply that a biography establishes a universal movement theory. Distinguish primary testimony, archival description, scholarly interpretation and later recollection.

## 4. Movement data taxonomy

| Record class | Meaning | Must not be mistaken for |
|---|---|---|
| Notation | Human-authored symbolic representation | Sensor ground truth |
| Annotation | Descriptive labels attached to media/events | Complete notation |
| Observation | Contextual account of an event | Calibrated measurement |
| Motion capture | Instrument-derived measurements | Meaning or intent |
| Pose estimation | Model-estimated body configuration | Ground truth without validation |
| Kinematics | Mathematical description of motion | Choreographic meaning |
| Choreography | Authored arrangement and intention | Neutral motion sequence |
| Generation | Model/algorithm-produced candidate | Human authorship or cultural validity |
| Interpretation | Attributed human reading | Universal fact |

## 5. Tool landscape to investigate

### Notation and specialist movement tools
Investigate established Labanotation/Kinetography Laban tools, score digitisation and archival systems, Benesh tools and Motif practice. Verify current maintenance, formats, licensing and practitioner adoption before recommending any product.

### Video and behavioural annotation
Candidate comparisons include Microsoft Research and Microsoft Azure offerings, CVAT, Label Studio, VGG Image Annotator, ELAN and BORIS. The phrase “Microsoft labelling suite” remains unresolved: identify the exact suite/product/paper/repository before evaluating it as a candidate. Azure AI Video Indexer is not automatically a dance-notation platform.

Compare:
- temporal segmentation and frame-level annotation;
- custom vocabularies and hierarchical taxonomies;
- multi-annotator review and adjudication;
- event relations and simultaneous movement;
- score and media synchronisation;
- import/export and API contracts;
- self-hosting, offline/local operation and data residency;
- provenance, version history and audit logs;
- accessibility, licensing, cost and maintenance.

### Capture and scientific data
Assess camera-based pose estimation, calibrated optical systems, inertial sensors, C3D, BVH, FBX, glTF, OpenLABEL, HDF5 and Zarr by their actual data semantics. Do not infer that a general-purpose annotation product supports full Labanotation.

## 6. Movement IR and interoperability

The existing GENJE Movement IR remains the semantic integration layer. It should link, not flatten, source artefacts.

Minimum event fields to specify include stable event/work identifiers, performer reference under privacy policy, body map, action/vocabulary reference, spatial frame, start/end or timebase, simultaneity/relations, uncertainty, source reference, author/notator, rights/access policy and transformation provenance.

Adapters must declare coordinate axes, handedness, units, origin, scale, frame rate, clock mapping, missing-data semantics and known information loss. Preserve original files. A successful import/export is not proof of semantic equivalence.

Retain distinct adapters for Labanotation, Benesh, Motif, C3D, BVH, FBX, glTF, OSC, MIDI/SMF and relevant annotation schemas. Do not make any one of these the universal canonical format.

## 7. MVP hypothesis — research only

A defensible first MVP candidate is a human-authored score and annotation workspace with:
- project/work/session records;
- a rights-cleared sample set;
- notation/annotation references and timestamped events;
- manual correction and review;
- media-to-score synchronisation;
- source-preserving import/export for a deliberately small set of formats;
- transformation reports, provenance and uncertainty;
- local-first storage and documented backup/export.

Do not begin with automated capture, AI choreography or a universal notation editor. First test whether a narrow workflow solves a real problem for qualified notators and practitioners.

## 8. TAM / SAM / SOM research design

Do not quote an unsupported global TAM. Segment demand:
1. dance schools and conservatories;
2. university dance, theatre and movement-science departments;
3. professional companies, theatres and choreographers;
4. archives, libraries and cultural heritage institutions;
5. motion-capture, animation, film and game studios;
6. sports science and rehabilitation research (without making medical claims);
7. independent practitioners and digital-native creators.

For each segment establish geography, institution count, relevant staff/users, budget owner, procurement cycle, existing tool spend, willingness to pay, switching cost and actual workflow frequency. Calculate TAM from evidenced eligible buyers × defensible annual spend; derive SAM from reachable geography/use cases; derive SOM from realistic capacity and sales channels. Keep grants, institutional procurement, subscriptions, services and training as distinct revenue hypotheses.

## 9. Validation protocol

Start with founder-authored or rights-cleared synthetic phrases; no participant capture is necessary for the first experiment.

- Score structure: ordering, simultaneity, direction and editorial marks.
- Timing: duration, offsets, tempo map and accumulated drift.
- Space: coordinate conversion, units and rotation conventions.
- Missingness: preserve gaps and uncertainty; never silently invent values.
- Human interpretation: qualified notator/choreographer review.
- Performance: p50/p95/p99, maximum, sample count, clock source and uncertainty.
- Provenance: source, tool version, settings, author, licence and transformation history.

A numerical similarity metric does not establish semantic or artistic equivalence.

## 10. Cultural governance and rights

Record performers, choreographers, teachers, notators, musicians and communities according to their preferred attribution. Obtain separate permission for recording, annotation, publication, remixing, model training and commercial reuse. Public performance does not imply permission for every derivative use. Open technical formats do not create open cultural licences. CARE and FAIR principles must be considered together; community authority and creator rights are not overridden by data openness.

## 11. Work packages and gates

| ID | Work package | Acceptance evidence |
|---|---|---|
| KLAB-01 | Historical bibliography and practitioner accounts | Verified bibliography and source annotations |
| KLAB-02 | Notation taxonomy and institutional map | Expert-reviewed distinctions and lineage map |
| KLAB-03 | Microsoft suite identification and tool comparison | Exact product identity, current status and feature/licence matrix |
| KLAB-04 | Movement IR requirements | Reviewed schema and semantic boundaries |
| KLAB-05 | Synthetic fixtures and adapter tests | Reproducible fixtures and transformation reports |
| KLAB-06 | Practitioner discovery | Consented interviews/observations and coded needs |
| KLAB-07 | TAM/SAM/SOM | Bottom-up buyer and spend evidence |
| KLAB-08 | MVP decision | Explicit scope, acceptance tests and authorisation |

## 12. Existing GENJE records

Continue from:
- `GENJE-MOVEMENT-IR-AND-MOTION-RESEARCH-2026-11-20.md`
- `GENJE-MOVEMENT-MUSIC-INTEROPERABILITY-STUDY-2026-11-20.md`
- `GENJE-MOVEMENT-NOTATION-AND-INTEROPERABILITY-VALIDATION-2026-11-24.md`
- `LABANOTATION-MOVEMENT-SCORE-RESEARCH-2026-11.md`
- `GENJE-SPATIAL-MOVEMENT-AND-PERFORMANCE-INTEROPERABILITY-2026-12-14.md`

**Decision status:** research programme proposed; no product selection, market validation, implementation or commercial launch approved.
