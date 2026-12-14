# GENJE — Spatial Movement, Choreography and Performance Interoperability

**Date:** 2026-12-14  
**Status:** RESEARCH / CREATIVE-TECHNOLOGY ARCHITECTURE  
**Authority:** GENJE owns creative authorship, movement practice, choreography, performance and creative provenance. WARENA owns compute, sensors, spatial runtime and reproducibility. IKAI owns reflective participant experience. FELOH Corpus owns shared governance and provenance.  
**Maturity:** Research only. No motion-capture system, parser, converter, XR application, notation generator or benchmark is claimed.

## 1. Purpose

This record connects GENJE's existing movement-interoperability research with WARENA's proposed Reflective Spatial Interface (RSI) and IKAI reflective-computing research.

The goal is not to force choreography into one supposedly neutral data format. Preserve the differences between:
- choreographer-authored intention;
- performer-embodied action;
- sensor measurements;
- tracking-system pose estimates;
- notator-authored symbolic representation;
- animation or simulation;
- musical timeline;
- human interpretation.

These records are related but not interchangeable. Conversion must disclose transformation, uncertainty and information loss.

## 2. Architecture and ownership

**The mirror is the interface. The physical environment is the canvas.**

| Component | Owner | Responsibility |
|---|---|---|
| Sensor drivers, runtime and spatial services | WARENA | Capture interfaces, timing, device integration and local processing |
| Reflective interaction | IKAI | Participant-facing mirror interaction, consent and personal-data semantics |
| Movement/choreographic model | GENJE | Authored movement concepts, creative structures and interpretation |
| Shared evidence/provenance | FELOH Corpus | Cross-project status, sources, rights and decisions |
| Asset rights/publication approval | Relevant rights holders and Gallery | Rights, consent, attribution and restrictions |

RSI is a proposed abstraction, not an existing standard. OpenXR may serve a headset presentation path where implemented; it is not required for a mirror or conventional desktop application.

## 3. Preserve separate data layers

A future system should distinguish:
1. **Work:** authored choreographic/performance work, version, creator and rights.
2. **Score/notation:** human-authored or human-reviewed notation, notation system and version.
3. **Performance event:** performer, date/context, permissions and relation to the work.
4. **Observation:** sensor source, sampling/timebase, capture conditions and raw measurement class.
5. **Estimated motion:** skeleton, pose or trajectory with coordinate frame, timestamp, confidence and method.
6. **Musical event:** tempo/timebase, meter where relevant, event source and relation to audio.
7. **Interpretation:** human or computational interpretation, author, method and uncertainty.
8. **Transformation record:** input/output formats, software/version, settings, coordinate conversion and known losses.
9. **Publication record:** rights, consent, attribution, allowed uses, restrictions and revocation.

Do not overwrite a score with a tracking result or treat an estimated skeleton as the definitive description of a person's movement.

## 4. Coordinate and timebase requirements

Identify:
- world and performer coordinate frames;
- units and handedness;
- sensor-to-world calibration;
- mirror/reflected frame transforms where relevant;
- sample timestamps and clock source;
- frame rate or sample rate;
- dropped samples and interpolation;
- tracking confidence and occlusion;
- transform history and calibration version.

Musical beat grids, audio sample clocks, video frame clocks and motion-capture timestamps need explicit mappings and drift reporting.

A reflected coordinate frame reverses handedness. For an ideal plane, the linear reflection transform has determinant -1. A mirror-aware skeletal adapter must explicitly handle reflection parity; quaternion-only orientation conversion is insufficient.

## 5. Format and notation roles

Existing GENJE research identifies Labanotation/Kinetography Laban, Benesh Movement Notation, Motif, C3D, BVH, FBX, OSC and MIDI. They do not compete at the same architectural layer.

| Format/system | Typical role | Caution |
|---|---|---|
| Labanotation / Kinetography Laban | Human-readable movement notation and analysis | Requires trained interpretation |
| Benesh Movement Notation | Structured written movement notation | Distinct representational conventions |
| Motif | Movement description and composition vocabulary | Not raw sensor interchange |
| C3D | Biomechanics and motion-capture exchange | Preserve point labels, units and analog channels |
| BVH | Skeletal hierarchy and motion animation | Skeleton conventions and semantic limits |
| FBX | 3D scene, rig and animation interchange | Version/tool differences and ecosystem constraints |
| OSC | Real-time message transport | Not a durable movement-score schema |
| MIDI | Musical event/control representation | Not general choreography or spatial motion |
| glTF | Runtime 3D asset/animation interchange | Not a complete choreography or provenance model |

Adapters must disclose field survival, approximation and loss. Do not claim lossless conversion without field-level tests and round-trip evidence.

## 6. Local-first creative workflow

1. Author the work and creative metadata.
2. Record permissions and intended use before capture.
3. Validate import/export with synthetic motion and non-personal fixtures.
4. If a participant study is approved, collect only task-necessary data with visible activation and explicit consent.
5. Store raw capture separately from derived pose and authored notation.
6. Allow performer/choreographer review and correction.
7. Export documented files and provenance without mandatory cloud services.
8. Publish only after rights, attribution, cultural context and consent review.

A performance recording does not automatically grant rights to choreography, music, performer image, community knowledge or derivative training data.

## 7. African heritage and cultural governance

Applications may support community-authorised dance documentation, choreography, performance history, rhythm research and education. They must not flatten diverse communities into a single African movement ontology.

Before recording or modelling cultural material, document community/knowledge-holder authority, performer and choreographer consent, purpose, audience, attribution, language/context, allowed transformations, licensing, access restrictions, whether material is restricted or not to be recorded, retention, withdrawal and publication authority.

Community consent is not always a one-time checkbox. Provenance and restrictions must travel with assets and derivatives.

## 8. Human authorship

Computational tools may assist with trajectory visualisation, timeline synchronisation, spatial composition, version comparison, format conversion and candidate annotations for human review.

They must not claim to infer artistic intention, cultural meaning, authenticity, skill, emotion or identity from sensor measurements. Automated Labanotation generation remains a research hypothesis until evaluated by qualified notators and practitioners.

## 9. Validation sequence

- **S0 — Synthetic fixtures:** exact format/specification versions; known skeletons, timestamps, coordinate frames and musical events.
- **S1 — Adapter correctness:** round-trip fixtures; units, handedness, hierarchy, labels, timebase, missing data and field-level losses.
- **S2 — Reflective spatial interoperability:** synthetic trajectories across physical/reflected frames; parity and skeletal orientation tests.
- **S3 — Practitioner review:** approved, consent-based review by qualified practitioners/notators; document disagreement and uncertainty.
- **S4 — Culturally governed archive:** proceed only with community-defined provenance, access, licensing and publication permissions.

## 10. Maturity register

| Capability | Status |
|---|---|
| Existing movement format research | RESEARCH; see linked GENJE records |
| Shared movement IR | PROPOSED; not implemented |
| Parser/converter | UNKNOWN / not claimed |
| Motion capture pipeline | UNKNOWN / not claimed |
| Mirror-aware skeletal transform | Mathematical requirement identified; implementation untested |
| OpenXR movement presentation | Candidate; runtime/device dependent |
| Local-first archive | Design direction; no deployed archive claimed |
| Automated notation generation | Research hypothesis; not validated |
| Community-authorised cultural dataset | Not claimed |

## 11. Source and project register

- [Movement IR and motion research](GENJE-MOVEMENT-IR-AND-MOTION-RESEARCH-2026-11-20.md)
- [Movement and music interoperability study](GENJE-MOVEMENT-MUSIC-INTEROPERABILITY-STUDY-2026-11-20.md)
- [Movement notation and interoperability validation](GENJE-MOVEMENT-NOTATION-AND-INTEROPERABILITY-VALIDATION-2026-11-24.md)
- [Labanotation and movement-score research](LABANOTATION-MOVEMENT-SCORE-RESEARCH-2026-11.md)
- [Embodied spatial interaction research](EMBODIED-SPATIAL-INTERACTION-RESEARCH-2026-11-14.md)
- [WARENA XR and RSI update](https://github.com/donfelohke/WARENA/blob/research/xr-spatial-rsi-update-2026-12-14/docs/research/WARENA-XR-SPATIAL-COMPUTING-AND-RSI-UPDATE-2026-12-14.md)
- [IKAI RSI architecture](https://github.com/donfelohke/Ikai/blob/research/reflective-spatial-interface-2026-12-14/docs/IKAI-REFLECTIVE-SPATIAL-INTERFACE-ARCHITECTURE-2026-12-14.md)
- [Corpus oral history, translation and knowledge governance method](https://github.com/donfelohke/feloh-corpus/blob/main/docs/research/RESEARCH-METHOD-ORAL-HISTORY-TRANSLATION-AND-KNOWLEDGE-GOVERNANCE-2026-12-02.md)

**Status:** RESEARCH. No implementation, recording programme, dataset, commercial offer or publication approval is proposed by this document.
