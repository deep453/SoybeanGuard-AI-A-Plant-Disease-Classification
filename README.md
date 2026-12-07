# SoybeanGuard AI

### Reliable Soybean Disease Recognition Across Changing Agricultural Environments


<p align="center">
  <a href="https://deep453.github.io/SoybeanGuard-AI-A-Plant-Disease-Classification/">
    <img src="https://img.shields.io/badge/🚀_Explore-Interactive_Project_Presentation-2ea44f?style=for-the-badge" alt="Explore Interactive Presentation">
  </a>
</p>

## 🌐 Interactive Project Presentation

Explore the complete interactive research workspace to understand the problem, datasets, proposed AI architecture, methodology, experiments, and research roadmap.

**[🚀 Open SoybeanGuard AI – Interactive Presentation](https://deep453.github.io/SoybeanGuard-AI-A-Plant-Disease-Classification/)**


> **Research project / interactive proposal prototype.** SoybeanGuard AI
> investigates how computer-vision models can recognise soybean leaf
> diseases more reliably when image-acquisition conditions, cameras,
> backgrounds, locations, or growing environments change.

[![Status](https://img.shields.io/badge/status-research_prototype-blue)]()
[![Focus](https://img.shields.io/badge/focus-computer_vision%20%7C%20domain_adaptation-green)]()
[![Validation](https://img.shields.io/badge/model_validation-pending-orange)]()

------------------------------------------------------------------------

## 1. Overview

A disease-classification model may perform well on images similar to its
training data but lose accuracy when used in a different agricultural
environment. Changes in lighting, camera hardware, image resolution,
background, geography, and growing season can create **domain shift**.

SoybeanGuard AI is a research initiative to investigate this problem for
soybean leaf disease recognition. It proposes a reproducible
experimental pipeline that compares convolutional neural networks
(CNNs), Vision Transformers (ViTs), hybrid feature representations,
domain adaptation, and test-time adaptation. It also studies prediction
reliability through calibration, uncertainty estimation,
out-of-distribution (OOD) warnings, and explainability.

The project has two connected deliverables:

1.  **Research track:** dataset auditing, controlled experiments,
    evaluation, analysis, and a research manuscript.
2.  **Interactive research workspace:** a visual, browser-based guide to
    the plant, disease symptoms, datasets, proposed AI pipeline,
    research questions, and execution roadmap.

The current HTML workspace is a proposal and educational prototype. It
is not a validated diagnostic tool and does not yet run a trained
disease-classification model.

## 2. The problem

Consider a model trained using soybean leaf images captured with one
camera under relatively consistent lighting. In a real field, it may
encounter:

-   Different cameras and image resolutions
-   Strong sunlight, shadows, or cloudy conditions
-   Soil, weeds, and other complex backgrounds
-   Different geographical locations and growing seasons
-   Different disease severity and image quality

These changes can alter the visual distribution of the input images. A
model can then become less reliable even when the underlying disease
classes are unchanged.

**Research question:** How can soybean leaf disease recognition remain
reliable when the model encounters image environments that differ from
those represented in its training data?

## 3. Research objectives

-   Audit soybean image datasets and their label taxonomies.
-   Establish leakage-resistant, reproducible train/validation/test
    splits.
-   Build CNN and Vision Transformer baselines.
-   Investigate whether CNN and ViT features provide complementary
    information.
-   Measure performance under within-dataset and cross-dataset domain
    shift.
-   Evaluate unsupervised domain adaptation (UDA) and test-time
    adaptation (TTA) using unlabelled target data.
-   Study confidence filtering and safeguards against unstable
    adaptation.
-   Evaluate calibration, uncertainty, OOD behaviour, and
    explainability.
-   Publish reproducible experiments, limitations, and findings.

## 4. Proposed research pipeline

``` mermaid
flowchart TD
    A["Soybean image datasets<br/>SoyNet · ASDID · compatible sources"] --> B["Dataset audit and label mapping"]
    B --> C["Cleaning, preprocessing and group-aware splits"]
    C --> D["Source-domain training"]
    D --> E1["CNN baselines<br/>ResNet18 · EfficientNet-B0"]
    D --> E2["Vision Transformer<br/>ViT / DeiT-Tiny"]
    E1 --> F["Compare representations"]
    E2 --> F
    F --> G["Candidate CNN–ViT feature fusion"]
    G --> H["Domain-shift evaluation"]
    H --> I["Unsupervised domain adaptation"]
    H --> J["Selective test-time adaptation"]
    I --> K["Reliability evaluation"]
    J --> K
    K --> L["Calibration · uncertainty · OOD · explainability"]
    L --> M["Reproducible results and research manuscript"]
```

This is the proposed workflow. Each component will be retained,
modified, or removed based on literature review and experimental
evidence.

## 5. Dataset strategy

### SoyNet

-   Indian soybean field-image resource.
-   The project workspace records the original publication as containing
    over 9,000 images.
-   The labels are healthy and diseased.
-   Images are associated with the Jabalpur region of Madhya Pradesh and
    include images captured using a Nikon camera and a Motorola phone.
-   Potential research value: regional relevance and acquisition
    variation.

### ASDID

-   The project workspace records 9,981 images across eight categories.
-   Categories listed in the workspace: healthy, bacterial blight,
    Cercospora, downy mildew, frogeye, soybean rust, target spot, and
    potassium deficiency.
-   The dataset is associated with Alabama, USA, two growing seasons,
    and field/controlled backgrounds.
-   Potential research value: multiclass disease and deficiency
    recognition.

### Dataset references

-   SoyNet paper: https://pmc.ncbi.nlm.nih.gov/articles/PMC10415694/
-   ASDID dataset: https://zenodo.org/records/7304859

**Important:** These are published dataset descriptions, not a claim
that all data have already been downloaded, audited, or validated
locally. Exact class counts, image resolutions, metadata, and splits
must be computed from the downloaded files.

### Dataset compatibility and leakage prevention

SoyNet and ASDID have different taxonomies and collection domains. A
shared-label mapping must be defined and justified before cross-dataset
classification is reported. If a compatible mapping is not defensible,
evaluate domain shift within a dataset using available camera,
background, session, or location metadata.

Avoid random image-level splitting when several photographs may come
from the same plant, plot, or session. Use group-aware splits where
metadata permits, check exact and near-duplicates, and keep target
adaptation images separate from target evaluation images.

## 6. Candidate model families

  -----------------------------------------------------------------------
  Model family            Candidate models        Purpose
  ----------------------- ----------------------- -----------------------
  CNN                     ResNet18                Efficient baseline for
                                                  local visual patterns

  CNN                     EfficientNet-B0         Compare an efficient
                                                  CNN architecture

  Transformer             ViT / DeiT-Tiny         Study patch-based
                                                  global representations

  Hybrid                  CNN + ViT feature       Test whether local and
                          fusion                  global features
                                                  complement each other
  -----------------------------------------------------------------------

The hybrid is a research candidate, not an assumed improvement. Compare
it against individual models under the same data protocol, compute
budget, and evaluation splits.

## 7. Domain adaptation strategy

The project distinguishes three settings:

1.  **Source-only baseline:** train on labelled source-domain data and
    evaluate on held-out source and target domains.
2.  **Unsupervised domain adaptation (UDA):** use unlabelled
    target-domain data during the adaptation/training stage.
3.  **Test-time adaptation (TTA):** adapt a pretrained model using
    unlabelled target inputs at inference time.

Candidate safeguards include confidence filtering, monitoring prediction
distributions, and detecting unstable or collapsed predictions.
Adaptation data must never be confused with the held-out target
evaluation set.

## 8. Reliability and explainability

The proposed evaluation goes beyond accuracy:

-   Accuracy and macro precision, recall, and F1
-   Per-class recall and confusion matrices
-   AUROC where the task definition supports it
-   Expected Calibration Error (ECE)
-   OOD warning behaviour
-   Cross-domain performance change and adaptation gain
-   Inference latency and computational overhead
-   Grad-CAM or other suitable explanation methods

Explanations such as Grad-CAM indicate influential image regions; they
are not proof of causal reasoning or biological correctness. Model
predictions should be presented as decision support only after
appropriate validation and expert review.

## 9. Experimental plan

  -----------------------------------------------------------------------
  Experiment              Setup                   Question
  ----------------------- ----------------------- -----------------------
  E1                      Source-domain holdout   What is the baseline
                                                  performance?

  E2                      Train on one source,    How large is the domain
                          test on a different     shift?
                          domain                  

  E3                      UDA with separate       Does adaptation improve
                          unlabelled target       target performance?
                          adaptation data         

  E4                      TTA with unlabelled     Can test-time
                          target inputs           adaptation help without
                                                  target labels?

  E5                      CNN vs ViT vs fusion    Are their
                                                  representations
                                                  complementary?

  E6                      Proposed full method    Which components
                          and ablations           contribute to the
                                                  observed result?
  -----------------------------------------------------------------------

Planned ablations include CNN alone, ViT alone, fusion, removal of
instance-level discrimination, removal of TTA, removal of confidence
filtering, and the complete candidate method.

All comparisons should use compatible labels, non-overlapping evaluation
images, documented random seeds, and consistent protocols. Report
negative results and failure cases as well as improvements.

## 10. Research hypothesis and novelty

**Candidate hypothesis:** A reliability-aware, instance-level domain
adaptation framework that combines complementary CNN and Vision
Transformer representations may improve cross-environment soybean
disease recognition when unlabelled target images are available.

This is a hypothesis, not an established novelty claim. The literature
review must compare the proposed method with existing soybean disease
classification, domain generalization, domain adaptation, and test-time
adaptation research. The final contribution must be based on what the
experiments demonstrate.

The project workspace specifically flags existing soybean
domain-generalization and cross-domain work for comparison. Novelty must
not be claimed merely because the project combines CNNs, ViTs, and
adaptation.

## 11. Nine-month execution roadmap

  ------------------------------------------------------------------------
  Phase                            Indicative timing Deliverable
  --------------------- ---------------------------- ---------------------
  Problem definition                         Month 1 Research proposal and
  and literature review                              literature matrix

  Dataset acquisition                    Months 1--2 Dataset audit report
  and audit                                          

  Preprocessing and                      Months 2--3 Reproducible data
  split design                                       pipeline

  CNN baseline                           Months 3--4 CNN baseline results
  experiments                                        

  ViT experiments                        Months 4--5 Transformer
                                                     comparison

  Ensemble and hybrid                    Months 5--6 Fusion evaluation
  experiments                                        

  Domain-shift                               Month 6 Cross-domain report
  experiments                                        

  Domain adaptation and                  Months 6--7 Adaptation results
  TTA                                                

  Explainability and                     Months 7--8 Reliability report
  uncertainty                                        

  Ablation and                           Months 8--9 Final experimental
  statistical                                        analysis
  evaluation                                         

  Paper writing and                      Months 8--9 Research manuscript
  submission                                         
  ------------------------------------------------------------------------

The timeline is indicative and may change based on dataset access,
compute, literature findings, and experiment outcomes.

## 12. Technology and tools

  Area                  Planned tools
  --------------------- ----------------------------------------------
  Programming           Python
  Deep learning         PyTorch
  Data processing       NumPy, Pandas, image-processing libraries
  Computer vision       CNNs, ViT/DeiT, augmentation
  Evaluation            scikit-learn, statistical analysis
  Explainability        Captum, Grad-CAM
  Experiment tracking   Weights & Biases, JSON/CSV logs, checkpoints
  Visualisation         Matplotlib, Plotly
  Future application    React + TypeScript frontend, FastAPI backend

The workspace proposes lightweight initial models and 224×224 inputs,
with small batches and mixed precision where supported. Larger
experiments may require a cloud GPU. Final configurations should be
documented with the actual hardware and software versions used.

## 13. Interactive research workspace

The uploaded HTML prototype contains 12 navigable modules:

1.  Research Overview
2.  Problem & Motivation
3.  Explore the Plant
4.  Disease Intelligence
5.  Dataset Explorer
6.  AI Architecture
7.  Training Laboratory
8.  Climate & Domain Shift
9.  Domain Adaptation
10. Prediction & Explainability
11. Research & Novelty
12. Roadmap & Resources

It includes interactive navigation, light/dark themes, a presentation
mode, expandable explanations, clickable plant anatomy, schematic
disease illustrations, architecture/training visualisations, a
dataset-leakage demonstration, and a progress-tracking roadmap.

### Prototype limitations

-   Disease illustrations are generated schematics, not real dataset
    samples.
-   Training curves and example prediction values are conceptual or
    hypothetical.
-   The image-upload interaction performs browser-side image-quality
    checks; it does not run a trained disease classifier.
-   No validated model performance is claimed.
-   Some disease classes require labelled data and taxonomy checks
    before inclusion.
-   The workspace's saved progress uses browser local storage.

## 14. Planned development stages

  -----------------------------------------------------------------------
  Version                             Scope
  ----------------------------------- -----------------------------------
  V1 --- Proposal workspace           Interactive plant and disease
                                      explorer, research explanation,
                                      architecture, roadmap

  V2 --- Research workspace           Audited dataset statistics, trained
                                      baseline models, experiment logs
                                      and real training charts

  V3 --- Demonstration application    Real model inference, calibrated
                                      outputs, explainability and domain
                                      warnings
  -----------------------------------------------------------------------

## 15. Risks and mitigation

  -----------------------------------------------------------------------
  Risk                                Mitigation
  ----------------------------------- -----------------------------------
  Different dataset labels            Define and document a defensible
                                      shared-label protocol

  Data leakage                        Group-aware splitting and duplicate
                                      checks

  Limited GPU memory                  Start with compact models, small
                                      batches, mixed precision, cloud
                                      compute if needed

  Insufficient novelty                Systematic literature review before
                                      finalising the method

  Poor field generalisation           Independent target-domain and,
                                      where possible, field validation

  Incorrect labels                    Dataset audit and agricultural
                                      expert verification

  Unstable TTA                        Confidence filtering, safeguards,
                                      monitoring, and ablations

  Excessive model complexity          Establish simple baselines first
  -----------------------------------------------------------------------

## 16. Repository structure

A suggested repository layout:

``` text
SoybeanGuard-AI/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── index.html
│   ├── research-proposal.md
│   ├── methodology.md
│   └── figures/
├── notebooks/
│   ├── 01_dataset_audit.ipynb
│   ├── 02_preprocessing.ipynb
│   └── 03_baseline_experiments.ipynb
├── src/
│   ├── data/
│   ├── models/
│   ├── adaptation/
│   ├── evaluation/
│   └── explainability/
├── configs/
├── experiments/
│   ├── logs/
│   └── results/
├── tests/
└── requirements.txt
```

Do not commit large raw datasets, private credentials, or model
checkpoints unless there is a clear reason and the repository's
storage/licensing constraints permit it. Provide dataset download
instructions and keep experiment outputs reproducible.

## 17. Running the interactive HTML

The proposal workspace is a standalone HTML page.

1.  Open `docs/index.html` in a modern browser, or use GitHub Pages to
    publish the `docs/` folder.
2.  The page uses browser JavaScript and CSS, with Google Fonts loaded
    externally.
3.  Some progress information is saved in that browser's local storage.
4.  No Python backend or trained model is required for the current
    proposal workspace.

For GitHub Pages, configure the repository's Pages source to the `main`
branch and `/docs` folder, then visit the published Pages URL.

## 18. Current status

-   [x] Interactive research proposal workspace created
-   [x] Research problem and candidate hypothesis documented
-   [x] Candidate datasets and model families identified
-   [x] Initial experimental plan and roadmap documented
-   [ ] Complete systematic literature review
-   [ ] Download and audit datasets
-   [ ] Finalise label mapping and group-aware splits
-   [ ] Train reproducible CNN baselines
-   [ ] Train and evaluate ViT baselines
-   [ ] Run controlled domain-shift experiments
-   [ ] Evaluate UDA and TTA
-   [ ] Complete reliability, ablation, and statistical evaluation
-   [ ] Build real model inference into the application
-   [ ] Prepare and submit the research manuscript

## 19. Responsible-use note

SoybeanGuard AI is a research project. The current interactive workspace
is not a validated agricultural diagnostic system. Do not use its
schematic illustrations, placeholder predictions, or conceptual
confidence values to make crop-treatment decisions. Any future
diagnostic claims require rigorous independent validation, appropriate
domain coverage, and agricultural expert assessment.

------------------------------------------------------------------------

**Project direction:** From soybean leaf classification toward reliable,
explainable, and domain-aware agricultural AI.

