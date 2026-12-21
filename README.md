<div align="center">

# Rescaling OLS-Merged Adapters To Improve Personalized Image Generation

[![Paper](https://img.shields.io/badge/paper-arxiv.2611.22969-B31B1B.svg)](https://arxiv.org/pdf/2611.22969)
[![Project page](https://img.shields.io/badge/project-page-5a005b.svg)](https://explainableml.github.io/ols-merging/)

<br/>

[Leander Girrbach](mailto:leander.girrbach@tum.de) &#8198; Niklas Schweiger &#8198; Zeynep Akata

<small>
Technical University of Munich (TUM), Munich Center for Machine Learning (MCML), Helmholtz Munich
</small>
</div>

<br/>

## Abstract

Merging multiple adapters into a single image generation model reduces deployment costs while preserving diverse task capabilities or personalization modes.  State-of-theart methods such as RegMean, Mix-of-Show, and Subspace Routing fit the outputs of the merged model to those of the individual adapters using ordinary least squares (OLS). We show that this reconstruction objective systematically shrinks task-specific signals whenever the activation distributions of different tasks overlap, producing a merged adapter that is too weak for downstream use. We derive a decomposition that quantifies this shrinkage and propose rescaling the merged update to restore signal strength. On multi-subject personalization with up to 30 merged adapters, rescaling substantially improves subject fidelity over unscaled baselines. Our approach also improves results on style transfer, concept erasure, image classification, and LLM-based text classification.

## Code

✨ Coming soon. ✨

## Citation
```bibtex
@inproceedings{girrbach2026rescaling,
  title   = {Rescaling OLS-Merged Adapters To Improve Personalized Image Generation},
  author  = {Girrbach, Leander and Schweiger, Niklas and Akata, Zeynep},
  booktitle = {arXiv},
  year    = {2026}
}
```

## Acknowledgements
This work was partially funded by the Alfried Krupp von Bohlen und Halbach Foundation, which we thank for their generous support. The authors gratefully acknowledge the scientific support and resources of the AI service infrastructure LRZ AI Systems provided by the Leibniz Supercomputing Centre (LRZ) of the Bavarian Academy of Sciences and Humanities (BAdW), funded by Bayerisches Staatsministerium für Wissenschaft und Kunst (StMWK). The authors gratefully acknowledge the Gauss Centre for Supercomputing e.V. (www.gausscentre.eu) for funding this project by providing computing time on the Supercomputer JUPITER at Jülich Supercomputing Centre (JSC). This work was supported by the EuroHPC JU and the Gauss Centre for Supercomputing (GCS) through funding by the European Commission, German Federal Ministry of Research, Technology and Space (BMFTR), the Ministry of Culture and Science of the State of North Rhine-Westphalia (MKW). The authors also acknowledge the use of the HPC cluster at Helmholtz Munich for the computational resources used in this study.
