# Lyric-CGR Modular Suite

**Version 6.0.0** — Unified modular framework for Chaos Game Representation (CGR), multifractal analysis, and parameter-mapped sonification of genomic sequences filtered by lyrical meter.

[![Version](https://img.shields.io/badge/version-6.0.0-blue.svg)](https://github.com/NewTerrapine/lyric-cgr-modular-suite)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

---

## Overview

This package documents and specifies the **Lyric-Genomic Fractal Analysis & Sonification Suite** at version 6. It unifies three previously separate concerns into a single modular architecture:

1. **Phonetic / strophic filtering** of DNA reading frames using lyric meter as a continuous envelope  
2. **Chaos Game Representation + multifractal descriptors** (box-counting dimension \(D\), DFA Hurst exponent \(H\))  
3. **Codon-to-pitch sonification** with ORF-aware dynamics and spatial CGR velocity mapping

The design treats song lyrics not as decorative labels but as *structural filters* that suppress uncorrelated sequence noise while preserving biologically meaningful motifs across the three concurrent reading frames.

### Design Goals (v6)

- Single cohesive module surface instead of scattered scripts  
- Explicit separation of theoretical framing, algorithmic specification, and (future) executable code  
- Reproducible reference points for real human genes (Beta-Globin `HUMHBB`, RAS proto-oncogene)  
- Clean export targets: stereo WAV + multi-track MIDI  
- Versioned releases that can be cited and extended independently of earlier v4 experimental code

---

## Architecture

### Core Functions (target module: `src/lyric_genomic_fractal_suite.py`)

| Function | Responsibility |
|----------|----------------|
| `phonetic_frame_filter(dna_seq, lyric_meter, threshold)` | Parses linear DNA into three concurrent reading frames and applies the lyric meter \(M(t)\) as a continuous filter envelope. Suppresses background while retaining structured motifs. |
| `text_embedding_cgr_boxcount(sequence_data, num_scales)` | Projects filtered sequence data into 2-D CGR space via iterated contractions \(x_k = \frac12(x_{k-1} + V_{s_k})\). Computes multi-scale box-counting dimensions and DFA Hurst exponents. |
| `human_gene_sonifier(human_gene_seq, lyric_meter, output_prefix)` | Maps 64 codons → 20 amino-acid pitch classes (Kyte-Doolittle hydrophobicity). Start codons (`ATG`) trigger octave / velocity boosts; stop codons initiate mute envelopes. Spatial velocity is scaled by Euclidean distance from CGR origin \((0.5, 0.5)\). Exports 3-channel WAV and Format-1 MIDI. |

### Intended Repository Layout

```text
lyric-cgr-modular-suite/
├── README.md                          # This document
├── LICENSE
├── CHANGELOG.md
├── docs/
│   ├── theoretical_framework.md       # Mathematical & biological grounding
│   └── algorithmic_spec.md            # Transformation & sonification pipeline (planned)
├── src/                               # Executable module (future / companion)
│   └── lyric_genomic_fractal_suite.py
├── data/                              # Reference matrices & gene excerpts
├── audio/                             # Example WAV / MIDI renders
└── plots/                             # Dashboard figures
```

This release (`v6.0.0`) focuses on the documentation and architectural contract. Executable source, data matrices, and rendered audio continue to live in the companion experimental repositories and will be consolidated in subsequent tagged releases.

---

## Theoretical Grounding

See [`docs/theoretical_framework.md`](docs/theoretical_framework.md) for the expanded framing.

Key ideas:

- **Chaos Game Representation** turns a symbolic sequence into a deterministic fractal point cloud in the unit square.  
- **Lyric meter** supplies a time-varying gain function that modulates which residues survive into the CGR and subsequent analysis.  
- **Multifractal descriptors** (box-counting \(D\), DFA \(H\)) quantify the scaling structure of the filtered point set.  
- **Sonification** closes the loop: codon hydrophobicity → pitch class, ORF boundaries → dynamics, CGR geometry → spatial velocity.

### Primary Literature Anchors

- Temple et al. — auditory display of DNA sequences (3-frame codon triggers)  
- PMC8459479 — protein sequence sonification via Kyte-Doolittle  
- PMC8836744 — frequency Chaos Game Representation fractal analysis of DNA  
- PMC4474631 / PMC10194960 — fractal and multifractal structure of linguistic sequences

---

## Versioning & Relation to Prior Work

| Repository | Role |
|------------|------|
| [`lyric-genomic-suite`](https://github.com/NewTerrapine/lyric-genomic-suite) | Earlier experimental Python modules (v4) |
| [`lyric-cgr-theoretical-suite`](https://github.com/NewTerrapine/lyric-cgr-theoretical-suite) | Theoretical notes and data sketches |
| **This repository** | v6 modular architecture & documentation contract |

Semantic versioning is used. Breaking changes to the three public function signatures will increment the major version.

---

## License

MIT — see `LICENSE`.

---

*Lyric-CGR Modular Suite v6.0.0*  
*Architecture & documentation release*
