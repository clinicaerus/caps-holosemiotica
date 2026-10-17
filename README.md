# CAPS Digital HoloSemiótica Ontology v3.0

**OWL ontology for holonic precision medicine — the formal semantic backbone of the CAPS Digital ecosystem.**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21023177.svg)](https://doi.org/10.5281/zenodo.21023177)
[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)
[![OWL](https://img.shields.io/badge/OWL-2%20DL-blue.svg)]()
[![HermiT](https://img.shields.io/badge/Reasoner-HermiT%201.4.x-green.svg)]()
[![Validation](https://img.shields.io/badge/rdflib-validated-brightgreen.svg)]()

---

## Overview

`caps_holosemiotica_v3.0.ttl` is a formal OWL 2 ontology that encodes the epistemological model of **Holomedicina®** (Carmona Aguirre, 2014; UNESCO, 2016) as computable axioms. It serves as the semantic validation layer (Layer 2) of the OODA-MAS clinical multi-agent system (13MIL v7.0) developed by [UNIMED Consulting](https://unimed-consulting.es).

Unlike statistical or purely data-driven approaches, this ontology models the person as a **holonic subject** — a complex adaptive system with singular historicity — across five bidirectional holons (H-0 through H-4) and eight HoloMed dimensions.

### Key numbers

| Metric | Value |
|--------|-------|
| Triples | 732 |
| OWL Classes | 46 |
| Object Properties | 21 |
| Datatype Properties | 99 |
| Named Individuals | 28 |
| Namespaces (own) | 10 |
| Standard vocabularies mapped | 5 (SNOMED-CT, LOINC, FHIR R4, CPIC, OBO) |

## Architecture

The ontology is organized in 16 parts:

```
PART 1  — Foundational classes (Patient, VitalIdentityNode, LifePhase)
PART 2  — 5 Holons H-0→H-4 with bidirectional informsHolon ★
PART 3  — HoloFractal Profile (network metrics, fractal dimension)
PART 4  — GDH: Holonic Digital Twin (formerly GDC) ★
PART 5  — HoloSemiotic layer (Index Ψ, 5 semiotic levels) ★
PART 6  — Causal reasoning (DAG, causal queries, edges)
PART 7  — Neurophysiology + Expanded PGx (14 CPIC + 9 MTHFR pathway) ★
PART 8  — NDD reference profiles (ASD, Dyslexia, Giftedness, ADHD, 2e, 3e)
PART 9  — HoloMed 8D Profile (8 dimensions with urn:holomed:* URIs)
PART 10 — 4-layer pipeline: EKO → OWL → HoloVM → 13MIL ★
PART 11 — OODA-MAS: 5 clinical agents (Crow, Falcon, Finch, Juez, GDH) ★
PART 12 — OODA+S+L cycle (Observe, Orient, Simulate, Decide, Act, Learn)
PART 13 — EU AI Act compliance (mandatory supervision axiom) ★
PART 14 — Standard vocabulary mappings (SNOMED-CT, LOINC, FHIR R4, CPIC, OBO) ★
PART 15 — owl:hasKey identity rules
PART 16 — ABox: clinically validated cases (anonymized) ★
```

Parts marked with ★ are new in v3.0.

## The 5 Holons

| Holon | Scope | Key instruments |
|-------|-------|-----------------|
| **H-0 · Ecosystemic** | Macro-determinants, exposome, structural factors | Territorial analysis, public policy context |
| **H-1 · Biological-molecular** | Genomics, epigenetics, pharmacogenomics | ClawBio, N-GENE/ADNTRO RAW SNP data |
| **H-2 · Psychological-behavioral** | Neurocognition, emotion, behavior | CAB CogniFit PRO (22 capacities), DIVA 2.0 |
| **H-3 · Relational-familial** | Family historicity, transgenerational load | FHH (Historicity and Holography Form) |
| **H-4 · Digital-semiotic** | Semantic brain mapping, language as identity | Clinical Semantic Scanner v1.3 (Huth et al. 2016) |

Holons are connected via `caps:informsHolon` — a symmetric property reflecting bidirectional information flow.

## OODA-MAS Pipeline

```
Layer 1 · EKO  →  Crow (AC1):   PubMed search from holonic profile
Layer 2 · OWL  →  Falcon (AC2): Synthesis + ontological validation
Layer 3 · HoloVM → Finch (AC3) + Juez (AC4): Causal DAG + ARENA + ranking
Layer 4 · 13MIL →  GDH (AC5):   Holonic integration + entropy convergence
```

## Epistemological foundation

- **Holonic ≠ holistic**: We do not "sum dimensions" — we structure a holarchy where each level is simultaneously an autonomous whole and part of a larger system (Koestler, 1967).
- **Historicity ≠ personal history**: Historicity is how the subject lives collective history in first person through their body, family, and environment.
- **Health = holarchic coherence**: Health is not the absence of disease. It is the adaptive capacity of the complete holonic system.

## Validation

- **rdflib** (Python): Syntax and structural validation ✅
- **HermiT 1.4.x** (Protégé): OWL-DL consistency check (pending on this version; v1.0 with 239 axioms and v2.0 previously validated)
- **Clinical validation**: Two cases validated through the full OODA-MAS pipeline (June 2026)

## Usage

### Load with rdflib (Python)

```python
from rdflib import Graph

g = Graph()
g.parse("caps_holosemiotica_v3_0.ttl", format="turtle")

# Query all holons
for s, p, o in g.triples((None, None, None)):
    if "Holon" in str(o):
        print(s, p, o)
```

### Open in Protégé

1. Download [Protégé](https://protege.stanford.edu/)
2. File → Open → select `caps_holosemiotica_v3_0.ttl`
3. Reasoner → HermiT → Start reasoner
4. Verify: "Ontology is consistent" ✅

## Version history

| Version | Date | Axioms/Triples | Key changes |
|---------|------|----------------|-------------|
| v1.4 | 2026-02 | ~150 | Base CAPS ontology, HermiT validated |
| v2.0 | 2026-03-20 | 907 lines | GDC, causal DAG, PGx 6 genes, TND profiles, OODA+S+L |
| HoloSem v1.0 | 2026-04-09 | 239 axioms | HoloSemiotic framework, GDC→GDH transition, Index Ψ |
| HoloSem v2.0 | 2026-05 | 789 triples, 87 classes | Full ABox, EU AI Act axiom, 75 individuals |
| **v3.0** | **2026-06-28** | **732 triples, 46 classes** | 5 holons, OODA-MAS agents, 4-layer pipeline, PGx expanded, standard vocabulary mappings |

## Regulatory compliance

This ontology includes a formal **mandatory supervision axiom** (`caps:SupervisionRequired`) encoding EU AI Act Article 14 requirements. Every OODA-MAS cycle must have at least one `ClinicalSupervision` instance before clinical output is emitted. The system operates at **Level B** (clinical decision support, non-autonomous).

## Related resources

- **ClawBio** — Genomic integration hub: [github.com/ClawBio](https://github.com/ClawBio) (PR #133: `claw-methylation-cycle` by UNIMED)
- **CAPS Digital instruments**: [clinicaerus.github.io/caps-digital](https://clinicaerus.github.io/caps-digital/)
- **Holomedicina®**: Registered intellectual property (PI 02/2014/2385, UNESCO 2016)

## Índice Ψ — módulo de medición (piloto 1.0)

La versión v3.1 del repositorio incorpora `caps_psi_measurement_v1_0.ttl`: un módulo que extiende la capa HoloSemiotic con una **representación declarativa de la operacionalización experimental del índice Ψ** como índice de articulación semiótica documentada entre niveles relevantes de un caso, en un episodio y una ventana de observación definidos (escala 0-100).

- **Especificación completa:** `docs/indice_psi_definicion_operacional.md` (rúbrica anclada de tres criterios, fórmula de agregación, reglas de datos faltantes y no estimabilidad, ejemplo numérico y plan de validación en siete fases).
- **Estado:** propuesta de diseño pendiente de revisión experta y validación empírica. Los pesos iguales son una convención inicial transparente, no un resultado empírico.
- **Integridad:** el módulo no operacionaliza ni modifica `holosem:cierreOperacional`; la suficiencia observacional se registra en la propiedad propia `holosem:suficienciaObservacional`.
- **Versionado:** el escalar Ψ se publica siempre con su perfil de relaciones dirigidas, número de oportunidades evaluadas, cobertura y procedencia.

```bibtex
@software{carmona_aguirre_2026_psi_module,
  author       = {Carmona Aguirre, Samuel},
  title        = {CAPS Digital HoloSemiótica — Módulo de medición del índice Ψ (piloto 1.0)},
  year         = {2026},
  publisher    = {Zenodo},
  url          = {https://github.com/clinicaerus/caps-holosemiotica}
}
```

## Citation

```bibtex
@software{carmona_aguirre_2026_caps_holosemiotica,
  author       = {Carmona Aguirre, Samuel},
  title        = {CAPS Digital HoloSemiótica Ontology v3.0},
  year         = {2026},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.21023177},
  url          = {https://github.com/clinicaerus/caps-holosemiotica}
}
```

## License

This work is licensed under [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/).

Commercial use requires a separate agreement with UNIMED Consulting.

## Author

**Samuel Carmona Aguirre, MSc**
Biomedical Scientist · Founder, UNIMED Consulting
Creator of Holomedicina® (2014 / UNESCO 2016)

C/ Monlau 5, 1º-5º, 08027 Barcelona
salud@unimed-consulting.es · +34 673 815 148

---

*"La Holomedicina no es medicina 'más humana' — es medicina más científica porque integra la complejidad real del ser humano como sistema adaptativo en historicidad singular."*
