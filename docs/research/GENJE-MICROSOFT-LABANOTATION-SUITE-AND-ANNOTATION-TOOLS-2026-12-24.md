# GENJE — Microsoft Labanotation Suite and Movement Annotation Tooling: Evidence Addendum

**Date:** 2026-12-24  
**Status:** RESEARCH ADDENDUM / TOOL IDENTITY VERIFIED AT DOCUMENTATION LEVEL  
**Implementation:** No software adopted, built, validated or deployed.  
**Authority:** GENJE retains movement, notation, choreography and creative authorship; WARENA provides technical systems research.

## 1. Principal finding: the Microsoft suite is identifiable

The likely Microsoft research reference is **Microsoft Applied Robotics Research Library — LabanotationSuite**:

https://github.com/microsoft/LabanotationSuite

The repository describes open-source software tools intended to give service robots the ability to perform human-like gestures. Its components include:

- **KinectCaptureEditor:** Windows application that loads human joint-position CSV files produced by KinectReader or other gesture-authoring tools, with optional corresponding video/audio. It provides timeline-based editing of audio and joint-movement sequences into gestures.
- **LabanEditor:** Python application that loads Kinect joint CSV data, offers algorithmic keyframe extraction options corresponding to Labanotation data, and provides a GUI for selecting and modifying extracted keyframes.
- **Outputs:** JSON gesture data for robot gesture interpretation and PNG renderings of charts/diagrams.
- **Scope caveat:** the repository FAQ says its capture system currently addresses upper human torso movement, with whole-skeleton support described only as a possible future expansion.

### 1.1 What it is

A robotics-oriented gesture-authoring pipeline that uses measured joint data to assist construction of symbolic gesture descriptions, with human selection and editing.

### 1.2 What it is not

- Not a complete Kinetography Laban/Labanotation notation editor.
- Not a full-body dance motion-capture solution.
- Not a comprehensive implementation of Laban Movement Analysis.
- Not a substitute for a trained notator or choreographer.
- Not proof that a model-derived keyframe is semantically or artistically correct.
- Not evidence of current compatibility with modern Kinect hardware, current Windows/Python versions or modern robotics stacks.

### 1.3 Reuse questions

Before any reuse:
1. Inspect repository activity, commit history, releases and issue response.
2. Verify the exact licence and notices for each component and dependency.
3. Identify Kinect hardware/API assumptions and supported operating systems.
4. Reconstruct the expected CSV joint schema, coordinate frames, units, timestamps and missing-data semantics.
5. Run the supplied sample data before attempting capture hardware.
6. Determine whether the algorithmic output encodes a limited gesture vocabulary or actual notation symbols and grammar.
7. Obtain notator review of every mapping and preserve the human-authored correction history.

## 2. Other specialist notation software

### LabanWriter

Ohio State University's Dance Notation Bureau resource describes LabanWriter as a Macintosh Labanotation editor, with more than 700 symbols for body parts, direction, levels, movement types and duration. Its published download instructions state that version 4.7.2 and fonts are for macOS 10.12.3 or earlier.

**Disposition:** historically important notation-editor and file-format reference. Do not treat as a supported modern deployment candidate until compatibility, source/format accessibility and export are tested.

Source: https://dance.osu.edu/research/dnb/laban-writer

### KineScribe

Reed College describes KineScribe as an iPad application for reading and editing scores in structured Labanotation, Motif and Language of Dance. It was developed with support from Reed College and the US National Endowment for the Humanities, with cooperation from Ohio State University.

**Disposition:** important specialist workflow comparator. Investigate current availability, supported iPadOS versions, score exchange, export, licensing, practitioner use and accessibility. It is not a general motion-capture platform.

Source: https://www.reed.edu/kinescribe/

## 3. General video and behavioural annotation

### VideoAnnotator

VideoAnnotator 1.6.0 was published on Zenodo on 18 October 2026. Its release description calls it a consolidation release with a unified repository, updated dependencies, researcher-oriented outputs and pipeline guides; it states the viewer redesign is expected in v1.7.0.

**Disposition:** promising comparator for reproducible behavioural-video annotation and research pipelines. Do not label it a Labanotation editor or assume that its data model captures choreographic simultaneity, body-part pathways or notation grammar.

Source: https://zenodo.org/records/23457429

### General-purpose candidates

Compare ELAN, BORIS, CVAT, Label Studio and VGG Image Annotator for temporal segmentation, event labels, multiple annotators, adjudication, export, local hosting and provenance. Evaluate each against a defined task; a bounding-box or frame-label tool is not a movement notation system.

## 4. Proposed Kinetography Lab architecture implications

Preserve separate, linked representations:

1. **Media source:** video/audio and capture metadata, rights and consent.
2. **Observation:** human description of what is visible or audible.
3. **Measurement:** sensor or model output with coordinate frame, calibration, uncertainty and missingness.
4. **Annotation:** time-indexed labels and event segmentation.
5. **Notation:** human-authored Kinetography Laban/Labanotation or other formal score.
6. **Interpretation:** attributed analytical or choreographic reading.
7. **Generation:** algorithmically proposed material, always marked as generated and subject to human review.

A measured trajectory does not establish movement meaning. An inferred pose does not establish ground truth. A notation score is a symbolic human artefact, not simply a compressed motion-capture file.

## 5. Interoperability requirements

Every adapter must state:
- body/joint schema and mapping;
- coordinate axes, handedness, origin and units;
- frame rate, timestamps and clock source;
- performer/body-part identity policy;
- calibration and uncertainty;
- gaps, occlusion and missing values;
- temporal segmentation and simultaneity;
- notation vocabulary and symbol grammar;
- author, notator, tool and version;
- rights, consent, permitted uses and retention;
- transformations, losses and round-trip limitations.

Retain source artefacts. Never silently overwrite notation with model output or treat a successful file conversion as semantic equivalence.

## 6. Research priorities

| Priority | Task | Evidence required |
|---|---|---|
| P0 | Inspect Microsoft LabanotationSuite | Source revision, licence, dependencies, data schema, runnable example |
| P1 | Practitioner comparison | Notators/choreographers assess LabanWriter, KineScribe and proposed workflows |
| P1 | Historical and scholarly map | Primary works and attributable accounts for Laban, Wigman, Bartenieff, Hutchinson Guest and related practitioners |
| P1 | Format analysis | Actual samples and documented semantics for notation, C3D, BVH, FBX, glTF, OSC/MIDI and annotation formats |
| P1 | Tool qualification | Local operation, export, accessibility, maintenance and rights matrix |
| P2 | Synthetic fixtures | Reproducible phrases covering direction, level, body part, duration, simultaneity and uncertainty |
| P2 | MVP decision | One narrow practitioner-validated workflow, not a universal movement platform |

## 7. MVP consequence

Retain the existing research-only MVP hypothesis: a local-first, human-authored score/annotation workspace with a rights-cleared sample set, event timing, score/media synchronisation, manual correction, source-preserving import/export, provenance and transformation reports.

Do not begin with automatic choreography, full-body AI capture or a universal editor. First determine whether the practitioner workflow is sufficiently painful, frequent and funded to justify a prototype.

## 8. Source register

- Microsoft Applied Robotics Research Library — LabanotationSuite: https://github.com/microsoft/LabanotationSuite
- Ohio State University — LabanWriter: https://dance.osu.edu/research/dnb/laban-writer
- Reed College — KineScribe: https://www.reed.edu/kinescribe/
- VideoAnnotator 1.6.0, Zenodo: https://zenodo.org/records/23457429
- GENJE Kinetography Lab Research Programme (2026-12-24): `docs/KINETOGRAPHY-LAB-RESEARCH-PROGRAMME-2026-12-24.md`
- WARENA Movement + Compute foundations and KineKit architecture: see WARENA documentation index.

**Disposition:** the Microsoft suite is now identified precisely and its narrow robotics/upper-torso scope is documented. It should inform comparative research, not dictate KineKit architecture or be represented as a complete digital Labanotation solution.


## Evidence refresh — 24 December 2026: notation authority and practitioner governance

The International Council of Kinetography Laban (ICKL) identifies Kinetography Laban/Labanotation as the movement-notation system originating with Rudolf Laban. ICKL states that it was founded in 1959 and that its members/fellows work on the system's orthography, principles, research and application. The Dance Notation Bureau describes Labanotation as a symbolic system for recording movement and documents its role in preserving choreographic works for later study and performance. Its library description notes that ICKL technical papers and proceedings preserve the ongoing consensus-based development of notation standards.

**Research consequence:** software interoperability must not be allowed to redefine the notation system. GENJE's research should consult qualified notators, choreographers, performers and the ICKL/DNB knowledge base before fixing symbol grammar, score semantics or validation rules. A computer-vision estimate, joint trajectory, event annotation or robotics gesture JSON is not automatically a valid Labanotation score.

### Revised authority and validation rules

1. Record the notation tradition and orthographic version used by every score.
2. Attribute the notator, choreographer, performer, editor and any machine-assisted transformation separately.
3. Preserve the original score and revision history; never silently rewrite notation from inferred pose data.
4. Test score readability and interpretability with qualified practitioners, not only software round-trips.
5. Treat simultaneity, body-part pathways, support, direction, level, duration and dynamic/qualitative interpretation as notation semantics requiring domain review.
6. Separate copyright in choreography, notation authorship, performance, recording, source software and datasets.
7. Preserve cultural context and practitioner authority; do not assume one notation vocabulary captures all African movement practices.

Sources:
- https://ickl.org/ — ICKL mission, history and orthographic/principle authority.
- https://www.dancenotation.org/about-the-dnb/ — Dance Notation Bureau's Labanotation and preservation mandate.
- https://www.dancenotation.org/about-the-library/ — ICKL collection, technical papers and consensus-based notation development.
- https://microsoft.github.io/LabanotationSuite/ — Microsoft suite's stated upper-torso scope.

**Disposition:** this strengthens the practitioner/standards review gate. It does not imply ICKL endorsement, DNB partnership, rights clearance or software adoption.
