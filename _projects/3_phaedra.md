---
layout: page
title: Phaedra
description: Learning high-fidelity discrete tokenization for the physical sciences
img: assets/img/phaedra.png
importance: 3
category: quantization
related_publications: true
---

## Phaedra: Learning High-Fidelity Discrete Tokenization for the Physical Sciences

Accepted at **NeurIPS 2026** (main track), Phaedra introduces a new approach to discrete tokenization for physical sciences data. Trained on 2D PDE simulations, it generalizes to unseen PDEs as well as to real-world Earth observation and ERA5 weather data. This work addresses a fundamental challenge in applying modern deep learning to physical sciences: how to transform high-dimensional data into sequences that can be efficiently learned, generated, and generalized.

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include video.liquid path="assets/img/phaedra.mp4" class="img-fluid rounded z-depth-1" controls=true autoplay=true %}
    </div>
</div>

### The Challenge

Tokens are discrete representations that allow modern deep learning to scale by transforming high-dimensional data into sequences. However, existing tokenizers designed for realistic visual perception of images struggle to capture **both fine details and precise magnitudes** - properties that are crucial for physical sciences applications.

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/phaedra.png" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    <strong>Figure 1:</strong> Phaedra's tokenization pipeline. <em>Top Left:</em> Density field of compressible Euler equations showing fine details and ground truth. <em>Bottom Left:</em> The encoding-decoding process with amplitude and morphology tokens, demonstrating how Phaedra separates magnitude and shape information. <em>Right:</em> Visualization showing how Phaedra captures both high-frequency information and smooth structures, enabling accurate reconstruction of physical phenomena.
</div>

### Key Innovation

Inspired by classical **shape-gain quantization** and **proper orthogonal decomposition**, Phaedra proposes a novel tokenization approach that:

- **Captures Fine Details**: Preserves the intricate spatial patterns and structures in physical data
- **Maintains Precise Magnitudes**: Accurately represents the quantitative values essential for scientific analysis
- **Dual-Stream Architecture**: Separates amplitude (magnitude) and morphology (shape) information into two token streams
- **Enables High-Fidelity Reconstruction**: Achieves superior reconstruction quality across multiple metrics
- **Generalizes Across Domains**: Demonstrates out-of-distribution generalization to new conditions of the training PDEs, entirely new PDEs (e.g., Poisson, Darcy, Allen–Cahn, acoustic wave), and real-world Earth observation and ERA5 data

### Technical Approach

Phaedra's tokenization pipeline works in two streams — each 4×4 patch is encoded into one morphology token (FSQ codebook) and one amplitude token (scalar quantizer):

1. **Amplitude Tokens**: Encode the precise magnitudes and global coherent structures
2. **Morphology Tokens**: Capture fine details and local high-frequency features

This decomposition, inspired by classical signal processing, allows the model to:
- Focus on fine details while maintaining precise amplitudes
- Learn global and local features separately
- Achieve better reconstruction with fewer tokens
- Generalize to new physical systems

### Key Results

- **More than 40% lower reconstruction error** than the strongest discrete tokenizers in-distribution (nMAE 1.52 vs. 2.60 for FSQ), with the gap holding on unseen PDEs
- **~6× lower error than NVIDIA Cosmos** at 16× compression on 512² data (nMAE 2.33 vs. 14.53)
- **ERA5 weather, zero-shot**: relative L2 error drops from 14.0 (FSQ) to 9.1
- **94.7% storage saving**: the training dataset shrinks from 65.0 GB to 3.44 GB as tokens
- **Operator learning on tokens** matches or beats FNO and CNO on several PDE forecasting tasks

### Resources

<div class="resource-cards">
  <a href="https://camlab-ethz.github.io/Phaedra/" class="resource-card" target="_blank">
    <div class="resource-preview">
      <img src="https://api.microlink.io/?url=https://camlab-ethz.github.io/Phaedra/&screenshot=true&meta=false&embed=screenshot.url" alt="Project Website Preview" loading="lazy">
    </div>
    <div class="resource-content">
      <h4>Project Website</h4>
      <p>camlab-ethz.github.io/Phaedra</p>
    </div>
  </a>
  
  <a href="https://arxiv.org/abs/2602.03915" class="resource-card" target="_blank">
    <div class="resource-preview">
      <img src="https://api.microlink.io/?url=https://arxiv.org/abs/2602.03915&screenshot=true&meta=false&embed=screenshot.url" alt="Paper Preview" loading="lazy">
    </div>
    <div class="resource-content">
      <h4>Paper (arXiv)</h4>
      <p>arxiv.org/abs/2602.03915</p>
    </div>
  </a>
  
  <a href="https://github.com/camlab-ethz/Phaedra" class="resource-card" target="_blank">
    <div class="resource-preview">
      <img src="https://api.microlink.io/?url=https://github.com/camlab-ethz/Phaedra&screenshot=true&meta=false&embed=screenshot.url" alt="GitHub Preview" loading="lazy">
    </div>
    <div class="resource-content">
      <h4>Code (GitHub)</h4>
      <p>github.com/camlab-ethz/Phaedra</p>
    </div>
  </a>

  <a href="https://huggingface.co/llingsch/phaedra" class="resource-card" target="_blank">
    <div class="resource-content">
      <h4>Pretrained Weights</h4>
      <p>huggingface.co/llingsch/phaedra</p>
    </div>
  </a>

  <a href="https://huggingface.co/datasets/llingsch/phaedra-tokens" class="resource-card" target="_blank">
    <div class="resource-content">
      <h4>Token Datasets</h4>
      <p>huggingface.co/datasets/llingsch/phaedra-tokens</p>
    </div>
  </a>
</div>

### Impact

This work bridges the gap between modern deep learning tokenization approaches and the rigorous requirements of physical sciences, enabling more accurate and reliable AI systems for scientific applications.
