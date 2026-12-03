---
layout: page
title: TerraMind
description: Large-scale Generative Multimodality for Earth Observation
img: assets/img/terramind.png
importance: 2
category: earth observation
related_publications: false
---

## TerraMind: Large-scale Generative Multimodality for Earth Observation

TerraMind is the first any-to-any generative, multimodal foundation model for Earth observation. Published at **ICCV 2025** and developed together with ESA Φ-lab and FZ Jülich, it learns jointly across optical and radar imagery, elevation, land cover, vegetation indices, captions, and geolocation.

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/terramind.png" class="img-fluid rounded z-depth-1" %}
    </div>
</div>

### Key Features

- **Multimodal Architecture**: Dual-scale early fusion of token- and pixel-level representations across nine geospatial modalities (Sentinel-1 SAR, Sentinel-2 optical, DEM, land use/land cover, NDVI, captions, and geolocation)
- **Large-scale Pretraining**: Trained on 500B tokens from TerraMesh, a dataset of ~9M globally distributed, spatiotemporally aligned multimodal samples
- **Generative Capabilities**: Any-to-any generation between modalities (e.g., radar → optical, optical → land cover), and *Thinking-in-Modalities* (TiM) — generating an intermediate modality at fine-tuning or inference time to improve predictions
- **Open Source**: Four model sizes (tiny, small, base, large) under Apache-2.0, with code on GitHub, weights on HuggingFace, and fine-tuning via TerraTorch

### Impact

- **Best average performance on the PANGAEA benchmark** (59.57 mIoU for TerraMind-L vs. 55.29 for the next-best foundation model) — and the only foundation model to outperform the U-Net baseline
- **Thinking-in-Modalities** improves flood mapping on Sen1Floods11 from 68.00 to 72.25 water IoU by generating land cover as an intermediate modality
- **Zero-shot and few-shot**: 69.75 IoU for zero-shot water mapping; 70.83% 1-shot 5-way accuracy on EuroSAT (vs. 61.06% for Prithvi 2.0)
- **190+ Citations** and featured at ICCV 2025, one of the top computer vision conferences
- Developed with ESA Φ-lab and FZ Jülich (FAST-EO); fine-tuned versions are used for flood and wildfire mapping

### Resources

<div class="resource-cards">
  <a href="https://ibm.github.io/terramind/" class="resource-card" target="_blank">
    <div class="resource-preview">
      <img src="https://api.microlink.io/?url=https://ibm.github.io/terramind/&screenshot=true&meta=false&embed=screenshot.url" alt="Project Website Preview" loading="lazy">
    </div>
    <div class="resource-content">
      <h4>Project Website</h4>
      <p>ibm.github.io/terramind</p>
    </div>
  </a>
  
  <a href="https://arxiv.org/pdf/2504.11171" class="resource-card" target="_blank">
    <div class="resource-preview">
      <img src="https://api.microlink.io/?url=https://arxiv.org/abs/2504.11171&screenshot=true&meta=false&embed=screenshot.url" alt="Paper Preview" loading="lazy">
    </div>
    <div class="resource-content">
      <h4>Paper (arXiv)</h4>
      <p>arxiv.org/pdf/2504.11171</p>
    </div>
  </a>
  
  <a href="https://github.com/ibm/terramind" class="resource-card" target="_blank">
    <div class="resource-preview">
      <img src="https://api.microlink.io/?url=https://github.com/ibm/terramind&screenshot=true&meta=false&embed=screenshot.url" alt="GitHub Preview" loading="lazy">
    </div>
    <div class="resource-content">
      <h4>Code (GitHub)</h4>
      <p>github.com/ibm/terramind</p>
    </div>
  </a>
  
  <a href="https://huggingface.co/ibm-esa-geospatial" class="resource-card" target="_blank">
    <div class="resource-preview">
      <img src="https://api.microlink.io/?url=https://huggingface.co/ibm-esa-geospatial&screenshot=true&meta=false&embed=screenshot.url" alt="HuggingFace Preview" loading="lazy">
    </div>
    <div class="resource-content">
      <h4>Pre-trained Models</h4>
      <p>huggingface.co/ibm-esa-geospatial</p>
    </div>
  </a>

  <a href="https://huggingface.co/datasets/ibm-esa-geospatial/TerraMesh" class="resource-card" target="_blank">
    <div class="resource-content">
      <h4>TerraMesh Dataset</h4>
      <p>~9M multimodal pretraining samples (CVPR EarthVision 2025)</p>
    </div>
  </a>

  <a href="https://github.com/IBM/terratorch" class="resource-card" target="_blank">
    <div class="resource-content">
      <h4>Fine-tuning (TerraTorch)</h4>
      <p>github.com/IBM/terratorch</p>
    </div>
  </a>
</div>
