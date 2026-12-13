# Mamadou Foune Barry

**BSc Mathematics with Statistics · Lancaster University**<br>
Predicted First-Class Honours · Expected graduation July 2027

Interested in fundamental machine learning, natural language processing and representation learning, particularly discrete latent representations and alternatives to autoregressive generation. My broader research interests include Bayesian inference, inverse problems, decision-making under uncertainty and AI for scientific discovery.

## Language models and discrete representations

### [Discrete Text Representations: BPE, VQ-VAE and RVQ-VAE](https://github.com/mamadoufoune6-spec/Discrete-Text-Representations)

PyTorch implementations of vector and residual vector quantization, with
controlled one-, two- and three-codebook comparisons on WikiText-2. Includes
analytical gradient checks, codebook-usage diagnostics, reconstruction curves
and representation-cost analysis. The three-stage model achieved **87.04%
validation token reconstruction accuracy**; this is non-contextual reconstruction,
with no demonstrated compression advantage.

### [BPE Autoregressive Transformer](https://github.com/mamadoufoune6-spec/BPE-Autoregressive-Transformer)

A decoder-only language model with a 32,000-token BPE vocabulary, causal
multi-head attention, rotary positional embeddings and a next-token training
pipeline. Includes validation-based checkpoint selection, training curves and
documented experiments on learning rate, model depth and embedding tying.

### [BPE Tokenizer](https://github.com/mamadoufoune6-spec/BPE-Tokenizer)

A standalone Python implementation of weighted pair counting and greedy BPE
merges, alongside a Hugging Face native training alternative. Includes
encoder/decoder integration, a saved 32,000-entry vocabulary and checks against
the original learning implementation.

### [Character-Level Transformer on Tiny Shakespeare](https://github.com/mamadoufoune6-spec/tiny-shakespeare-transformer)

An earlier decoder-only Transformer implementation with learning-rate and
context-length experiments. Best validation cross-entropy improved from
**2.229 to 1.603 nats per character**; held-out test evaluation remains pending.

## Scientific and mathematical research

### [Belief-Space Planning for Autonomous Source Localisation](https://github.com/mamadoufoune6-spec/belief-space-source-localisation)

Simulating radio-source search with noisy RSSI measurements, Bayesian belief
updates, greedy pursuit and information-seeking control. Dual-control variants
remain experimental; general performance advantages are not established.

### [Inpainting PHANGS–ALMA Spectral Cubes](https://github.com/mamadoufoune6-spec/radio-astronomy-reconstruction-report)

Studying masked-autoencoder reconstruction with linear, Conv3D and neural
cellular automata heads, evaluating reconstruction quality and scientific
quantities such as flux recovery. [Technical manuscript (PDF)](https://github.com/mamadoufoune6-spec/radio-astronomy-reconstruction-report/blob/main/radio_astronomy_reconstruction_technical_report.pdf), October 2026; implementation remains private.

### [Scientific Functional Ambiguity in Inverse Problems](https://github.com/mamadoufoune6-spec/inverse-problems-functional-ambiguity)

A preliminary investigation of scientific quantities that can differ between
states with identical observations. The report examines finite perturbations,
nullspace geometry and linear-fractional functionals. [Preliminary technical report (PDF)](https://github.com/mamadoufoune6-spec/inverse-problems-functional-ambiguity/blob/main/scientific_functional_ambiguity_technical_report.pdf), September 2026.

## Earlier PyTorch projects

- **[CIFAR-10 CNN](https://github.com/mamadoufoune6-spec/cifar10-cnn-pytorch)** — reproducible training, validation-based checkpoint selection and held-out evaluation.
- **[KMNIST MLP](https://github.com/mamadoufoune6-spec/kmnist-mlp-pytorch)** — multilayer classification, seeded splits and evaluation diagnostics.

Learning implementations with measured results, limitations and documented
AI-assisted engineering; no tuned-benchmark or research-novelty claim.

Python · NumPy · SciPy · pandas · PyTorch · Scientific computing

**Contact:** [Lancaster University email](mailto:F.barry@lancaster.ac.uk)



