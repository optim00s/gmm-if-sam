# Learning from Limited Labels

An interactive slide deck on learning when labels are scarce or missing: how a Gaussian mixture model finds operating regimes, how Isolation Forest flags what broke away from normal, how a Gaussian process gives a value together with its uncertainty, and how Segment Anything turns an image plus one prompt into a mask.

**Live deck:** https://gmm-if-sam.feyzullayevsharaf.cv
**PDF version:** [learning_from_limited_labels_slides.pdf](learning_from_limited_labels_slides.pdf)

This is the second deck in a series of junior projects that cover a broad range of topics. The first one, on protein folding and physics-informed networks, is at [alpha-fold-pinn](https://github.com/optim00s/alpha-fold-pinn).

## Contents (52 slides)

| Part | Topic | What it covers |
|---|---|---|
| I | Gaussian mixture model | Clustering vs density estimation, the generative model, K-means vs GMM, choosing K with BIC, expectation–maximization step by step, failure modes |
| II | Isolation Forest | Why random cuts isolate anomalies fast, isolation trees, path length to anomaly score, engineering use, failure modes, regime-aware screening with GMM + IF |
| III | Gaussian process regression | Distributions over functions, the kernel, predictive mean and variance, fitting hyperparameters by marginal likelihood, cost and failure modes |
| IV | Segment Anything | Segmentation types, the promptable task, SAM's architecture and SA-1B data engine, ViT and MAE recaps, IoU, SAM 2 and SAM 3 |

The cover computes the whole talk in one animation: a single field of points is fitted by EM, cut until its outlier is alone, re-formed into a Gaussian process prediction, then into an image that two clicks segment.

Most figures are live and interactive: run EM one step at a time, grow an isolation tree, move the probe on an anomaly map, add points to a Gaussian process, click objects to get a mask. Five checkpoint slides ask a question first and reveal the answer on the next step.

## How to use

Open `index.html` in any modern browser (no server or internet connection needed; fonts, maths and figures are all embedded).

| Key | Action |
|---|---|
| `→` / `←` | Next / previous step or slide |
| `N` | Speaker notes |
| `G` | Slide overview |
| `F` | Fullscreen |
| `Home` / `End` | First / last slide |

Animated figures restart when a slide opens. If your system asks for reduced motion, they show a still frame instead.

**On a phone:** swipe or use Back / Next. In portrait, each slide sits above a readable "About this slide" panel; turn the phone sideways (or tap the full-screen button) for the full slide. The grid button opens an overview of all slides.

## Notes

- Figures marked *illustrative* or *generated* use synthetic data to explain an idea; they are not results on a real dataset. Reported numbers (SA-1B size, SAM timings, SAM 2 and SAM 3 figures) come from the papers listed on the references slide.
- The street scene used in the segmentation slides is drawn in code; masks and IoU values on it are illustrative.
- Slides marked *backup* (prompt encoder, mask decoder, SAM 2, SAM 3) go deeper than the main storyline.

## Key references

- Dempster AP, Laird NM, Rubin DB (1977) Maximum likelihood from incomplete data via the EM algorithm. *J R Stat Soc B* 39:1.
- Liu FT, Ting KM, Zhou ZH (2008) Isolation Forest. *Proc IEEE ICDM*, 413–422.
- Rasmussen CE, Williams CKI (2006) *Gaussian Processes for Machine Learning*. MIT Press.
- Kirillov A et al. (2023) Segment Anything. *ICCV*.

The full list is on the deck's references slide.

## Author

Sharaf Feyzullayev
