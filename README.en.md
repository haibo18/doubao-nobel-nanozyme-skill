# Nanozymes: intrinsic enzyme-like catalysis by inorganic nanomaterials

- Date (Asia/Shanghai): 2026-12-06 04:08
- Field: Chemistry (nanomaterials, catalysis, biocatalysis interface)
- Status: Open — formal statement, NOT proved
- Toolchain: leanprover/lean4:v4.37.0-rc1

## 1. Background

Natural enzymes are efficient, highly specific biocatalysts, but they suffer from poor stability, high cost, and difficult storage and recycling. Nanozymes are inorganic or solid nanomaterials that carry intrinsic enzyme-like catalytic activity: they catalyze reactions of natural-enzyme substrates under physiological or mild conditions and often show enzyme-like kinetics, while also offering the advantages of nanomaterials such as large specific surface area, scalable fabrication, heat and acid-base tolerance, recyclability, and integrated multifunctionality.

Milestone work: In 2007, Gao, Zhuang, Nie and co-workers, with corresponding author Xiyun Yan, reported in Nature Nanotechnology that magnetic magnetite (Fe3O4) nanoparticles possess intrinsic peroxidase-like activity. Antibody-modified magnetic nanoparticles were further used to build a novel immunoassay combining three functions in one particle: capture, separation and detection. Before this finding, magnetic nanoparticles were mostly regarded as inert separation and imaging media.

Later development: In 2013, Wei and Wang used the term nanozymes to define nanomaterials with enzyme-like properties as a next-generation class of artificial enzymes. Around 2021, a broadly accepted definition was phrased as: nanozymes are nanomaterials that catalyze substrates of natural enzymes under physiological conditions and generally follow enzyme kinetics, even though their molecular mechanism may differ from that of natural enzymes. According to a 2024 review, more than 1200 types of nanozymes and over ten thousand papers had been reported by more than 420 laboratories across 42 countries. Nanozymes were selected among the IUPAC Top Ten Emerging Technologies in Chemistry in 2022.

Representative researcher: Xiyun Yan, researcher and group leader at the Institute of Biophysics, Chinese Academy of Sciences, and director of the CAS Nanozyme Engineering Laboratory. She was elected CAS Academician in 2015 and TWAS Fellow in 2023. Her work received the 2012 State Natural Science Award (Second Class) and the 2015 Atlas International Award, as well as the Tan Jiazhen Life Science Achievement Award and the Ho Leung Ho Lee Foundation Science and Technology Progress Award, among other honors.

## 2. Open problem

This repository records the candidate direction as an open conjecture. Core scientific questions include:

1. Structure-activity relationship: how particle size, crystal facet, surface oxidation state, defect density, coordination environment and surface termination determine nanozyme activity, substrate scope and enzyme-mimetic class (peroxidase, catalase, oxidase, superoxide dismutase, oxidoreductase, etc.).
2. Mechanistic clarification: whether nanozyme catalysis follows an enzyme-consistent mechanism or proceeds through non-enzymatic Fenton-type radical pathways, and how the two contributions can be separated and quantified at the molecular level.
3. Specificity and selectivity: how substrate channels and active-site architectures of natural enzymes can be borrowed to improve substrate recognition and selectivity, narrowing the gap with natural enzymes.
4. Standardized evaluation: unified protocols for activity-unit measurement, kinetic fitting, batch reproducibility and safety assessment.

The candidateStatement in Topic.lean is a formal placeholder (True), and theorem candidate is marked with sorry as an open goal. It does not represent a completed proof.

## 3. Expected contribution and application scenarios

Potential application directions:

- In vitro diagnostics and biosensing: nanozyme strips, colorimetric and electrochemical immunoassays, detection of infectious-disease markers and proteins.
- Biomedicine: antibacterial and wound care, tumor-microenvironment-responsive catalytic therapy, reactive oxygen species regulation.
- Environment and green chemistry: degradation of organic pollutants and dyes, wastewater treatment, sensing and monitoring.
- Materials and reagents: stable, recyclable, low-cost enzyme-substitute catalysts and functional coatings.

Main production and preparation process points:

- Synthesis: co-precipitation, thermal decomposition, hydrothermal or solvothermal, and sol-gel routes to iron oxides, metal oxides, noble metals, and carbon-based or single-atom nanozymes.
- Surface engineering: conjugation with antibodies, aptamers, polymers or small-molecule ligands to tune hydrophilicity, active-site exposure and selectivity.
- Control parameters: particle size and size distribution, crystal phase and facet, metal oxidation state and defects, dispersibility and stability.
- Quality control: activity-unit calibration, kinetic curve fitting, batch consistency and safety testing.

## 4. Limitations and risks

- Mechanistic controversy: some peroxidase-like nanozymes generate hydroxyl radicals through Fenton-type non-catalytic pathways, which differs from the two-electron oxidation of natural peroxidases; whether the behavior is truly enzymatic remains debated.
- Insufficient specificity: most nanozymes recognize substrates less selectively than natural enzymes and are prone to interference from coexisting substrates.
- Condition dependence: activity varies markedly with pH, temperature, ionic strength, surface modification and particle aggregation state.
- In vivo safety: long-term biodistribution, metabolism, accumulation and toxicity of nanomaterials still need systematic evaluation, and in vivo therapeutic evidence is still accumulating.
- Definition and standards: the terminology boundary and activity evaluation and standardization of nanozymes are still being refined.

This direction differs from the already catalogued single-atom catalysis (isolated metal sites on heterogeneous surfaces), long-range protein electron transfer, and artificial photosynthesis topics: nanozymes focus on enzyme-like catalysis of biological reactions by solid nanomaterials.

## 5. References

1. Gao, L., Zhuang, J., Nie, L., Zhang, J., Zhang, Y., Gu, N., Wang, T., Feng, J., Yang, D., Perrett, S., Yan, X. Intrinsic peroxidase-like activity of ferromagnetic nanoparticles. Nature Nanotechnology 2, 577–583 (2007). https://www.nature.com/articles/nnano.2007.260
2. Gao et al. Nanozymes. Advanced Materials (2024 review). https://onlinelibrary.wiley.com/doi/full/10.1002/adma.202305249
3. Institute of Biophysics, CAS. Xiyun Yan group homepage. http://ibp.cas.cn/caseln/kydw_168711/yxyktz/202412/t20241216_7492998.html
4. University of Chinese Academy of Sciences, School of Life Sciences. Xiyun Yan biography and honors. https://bio.ucas.edu.cn/index.php/xwzx/76323-2024-04-12-06-30-59
5. Nanozymes expanding the boundaries of biocatalysis. Nature Communications (2025 review). https://www.nature.com/articles/s41467-025-62063-8.pdf

## 6. Repository structure

- README.md: Chinese abstract (this file's counterpart).
- README.en.md: English version aligned section by section with the Chinese README.
- Topic.lean: Lean 4 open-conjecture stub, namespace NobelDaily.
- lakefile.toml: Lake project configuration; default target and lean_lib named NobelDaily.
- lean-toolchain: locked Lean toolchain version.
- .gitignore: ignores .lake build artifacts, *.olean, *.ilean and lake-manifest.json.
- CHANGELOG.md: bilingual version changelog.

## 7. Honesty notes and license

- Nobel-class candidacy is a selection judgement based on public research heat, influence and existing honors. It is not a prediction of an award and does not represent original research conclusions.
- The cloud runtime does not install the Lean toolchain or a Mathlib cache; lake build success is not guaranteed, and sorry in Topic.lean does not mean a completed proof.
- This repository stores no credentials; tokens and passwords must not be written into files or commit messages.
- License: Apache-2.0.
