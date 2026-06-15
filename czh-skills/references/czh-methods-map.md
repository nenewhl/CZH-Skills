# CZH Methods Map

Use this reference to organize methods and protocol descriptions.

## Method Categories

### Plant Material And Growth

Include genotype, growth medium, photoperiod, temperature, treatment, tissue, developmental stage, and replicate design.

### RNA Preparation And m6A Profiling

Typical steps:

1. harvest tissue or isolate chromatin-associated fraction;
2. extract total RNA or caRNA;
3. enrich poly(A)+ RNA or remove rRNA when appropriate;
4. fragment RNA if using antibody-based enrichment;
5. perform m6A immunoprecipitation or sequencing library construction;
6. sequence and analyze enrichment, peak distribution, and differential methylation.

Critical controls:

- input RNA;
- m6A writer-deficient or reader-mutant samples;
- spike-in where quantitative comparison is needed;
- biological replicates.

### Transcriptome And RNA Fate

For expression, export, stability, or translation-related assays, distinguish:

- transcription rate;
- steady-state RNA abundance;
- nuclear/cytoplasmic localization;
- RNA half-life or decay;
- translation efficiency.

Do not merge these into one generic "expression change" unless the assay supports it.

### Chromatin And Interaction

For chromatin:

- ChIP-seq or ChIP-qPCR should specify antibody, mark/protein, input, control genotype, and target region.
- H3K9me2 and H3K27me1 should be described as heterochromatin-associated marks in Arabidopsis contexts.

For interaction:

- yeast two-hybrid, pull-down, Co-IP, BiFC, or colocalization evidence should be described separately.
- Interaction does not automatically prove recruitment; phrase recruitment only when the experiment supports it.

### Stress And Phenotype

For salt, cold, or light assays:

- specify concentration, duration, developmental stage, growth condition, and phenotype readout;
- connect phenotype claims back to molecular target evidence;
- separate stress-induced expression from stress tolerance.

## Protocol Writing Checklist

- Purpose stated.
- Inputs and controls explicit.
- Conditions preserved.
- Output/readout stated.
- Analysis endpoint stated.
- Caveats or assay boundary included.
