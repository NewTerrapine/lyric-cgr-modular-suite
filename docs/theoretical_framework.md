# Theoretical & Conceptual Framework

**Lyric-CGR Modular Suite — Version 6.0.0**

---

## 1. Problem Statement

Genomic sequences are long, noisy, and multi-scale. Traditional statistical summaries often discard the spatial correlations that distinguish functional regions from background. Conversely, purely linguistic treatments of sequence data risk anthropomorphism.  

This framework treats **song lyrics** as an external, human-authored *filter function* that can be applied to genomic reading frames. The lyric meter becomes a continuous envelope \(M(t)\) that modulates which residues are admitted into subsequent geometric and sonic representations. The result is a cross-domain analysis pipeline that is both mathematically grounded and aesthetically legible.

## 2. Chaos Game Representation (CGR)

Given an alphabet \(\Sigma = \{A, C, G, T\}\) and a sequence \(s = s_1 s_2 \dots s_n\), the Chaos Game Representation is the iterated map

\[
x_k = \frac12 \bigl( x_{k-1} + V_{s_k} \bigr), \qquad k = 1,\dots,n
\]

where the four corner vectors \(V_A, V_C, V_G, V_T\) are fixed at the corners of the unit square and \(x_0\) is conventionally placed at the center \((0.5, 0.5)\).

The resulting point cloud is a deterministic fractal whose local density encodes subsequence statistics. Frequency-CGR (FCGR) variants further quantize the square into a grid and count occupancy, enabling multifractal analysis.

## 3. Lyric Meter as Filter Envelope

A lyric meter is formalized as a non-negative function \(M(t)\) defined over the discrete time index of the sequence (or over a resampled continuous time base). Typical constructions include:

- binary or ternary stress patterns derived from scansion,
- amplitude envelopes taken from a reference performance,
- hand-designed strophic windows that emphasize refrains or bridge sections.

The filtered sequence is obtained by soft or hard thresholding:

\[
s'_k = 
\begin{cases}
s_k & \text{if } M(k) \ge \theta \\
\varepsilon & \text{otherwise}
\end{cases}
\]

where \(\varepsilon\) denotes a neutral / suppressed symbol. Because three concurrent reading frames exist in DNA, the same meter is applied (with possible phase offsets) to each frame, producing three parallel filtered streams.

## 4. Multifractal Descriptors

Two complementary scaling measures are extracted from the CGR point set:

- **Box-counting dimension** \(D\): the scaling of the number of occupied boxes of side length \(\varepsilon\) with \(\varepsilon\).
- **Detrended Fluctuation Analysis (DFA) Hurst exponent** \(H\): quantifies long-range correlations in the projected or occupancy time series.

Together they provide a compact signature of how “structured” versus “noise-like” the lyric-filtered sequence remains.

## 5. Sonification Mapping

The final stage maps biological and geometric features into the auditory domain:

| Source feature              | Auditory parameter                          |
|----------------------------|---------------------------------------------|
| Codon → amino acid         | Pitch class (Kyte-Doolittle hydrophobicity) |
| Start codon (`ATG`)        | Octave boost + velocity spike               |
| Stop codon (`TAA/TAG/TGA`) | Rest / mute envelope                        |
| Euclidean distance from CGR origin | Spatial velocity / panning intensity |
| Reading-frame index        | Stereo / multi-track channel assignment     |

Outputs are standard PCM WAV (stereo or 3-channel) and Format-1 MIDI files containing one track per reading frame.

## 6. Design Principles for v6

1. **Separation of concerns** — theoretical framing, algorithmic specification, and executable code live in distinct layers.
2. **Reproducibility** — real human gene excerpts (Beta-Globin, RAS) serve as fixed reference targets.
3. **Extensibility** — the three public functions form a stable surface; new meters, alphabets, or sonification strategies can be swapped without rewriting the core loop.
4. **Citability** — each tagged release is intended to be a stable reference point for further artistic or scientific work.

## 7. Relation to Prior Art

This framework synthesizes ideas from auditory display of DNA (Temple et al.), protein hydrophobicity sonification, frequency-CGR fractal analysis of genomic sequences, and studies of fractal structure in natural language. It does not claim biological causality for the lyric filter; rather, it offers a controlled experimental instrument for exploring the intersection of sequence geometry, linguistic rhythm, and auditory perception.

---

*Lyric-CGR Modular Suite v6.0.0*  
*Theoretical framework document*
