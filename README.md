# Geometry-Aware Policy Learning for Continuous Guidewire Navigation

> **Repository status — pre-release.** This repository currently contains manuscript-aligned documentation, aggregate results, hyperparameter configurations, and independently written reference utilities. The **original experimental training/rollout code, model checkpoints, and approved demonstration data are not yet available here**.


## Overview

Autonomous navigation of a vascular guidewire calls for fine-grained control while remaining close to the intended vessel route. Learning such behavior from a **fixed dataset of robotic demonstrations**, without online exploration, is challenging because the meaning and effect of a global action depend on local vessel orientation and branching geometry.

This work investigates whether **geometry-aware observations, actions, and rewards** can support **continuous guidewire navigation using model-free offline reinforcement learning (ORL)**. Five established ORL algorithms are benchmarked in **closed-loop, image-based *in silico* rollouts** toward two iliac-artery targets in a vascular phantom.

**Main finding:** The **local tangent–normal action representation** is especially influential for route-aligned policy learning. In the principal three-channel evaluation, **IQL achieves a Navigation Success Rate (NSR) of 98.33 ± 2.89% for both targets**. This is a graded, post-rollout navigation metric—not the proportion of successful physical interventions.

## Method at a glance

```text
Robotic guidewire demonstrations (60 trials; 8,956 frames)
                         |
                         v
         Guidewire and vessel segmentation masks
                         |
                         v
              Geometry-aware formulation
    +--------------------+--------------------------+
    | Observation        | Guidewire + vessel masks  |
    |                    | + Dijkstra-derived map    |
    | Action             | Local tangent / normal    |
    | Reward             | Route adherence, progress |
    |                    | and target attainment     |
    +--------------------+--------------------------+
                         |
                         v
          Model-free offline RL policy learning
              CRR | TD3+BC | IQL | CQL | ReBRAC
                         |
                         v
       Closed-loop image-based navigation rollouts
             REA and RIA target evaluation
```

The **three-channel observation** contains (1) a guidewire mask, (2) a vessel mask, and (3) a Dijkstra-derived path-distance/route map. Recorded tip displacements are decomposed into a **centerline-aligned tangent–normal frame**, and route-aware rewards encourage path adherence and goal-directed navigation. The learned local actions are transformed back into global image coordinates during evaluation.

The principal experiments use a **2D image-mask rollout**, not a biomechanical simulator or fully autonomous physical robotic control. See [`docs/METHODS.md`](docs/METHODS.md) for conventions and definitions.

## Demonstration dataset

| Property | Description |
|---|---|
| Collection | 60 robotic demonstrations in a vascular phantom |
| Total frames | **8,956** |
| REA / Target 1 | **5,164** frames; 30 demonstration trials |
| RIA / Target 2 | **3,792** frames; 30 demonstration trials |
| Demonstration split | 27 training and 3 held-out trials per target, split by trial |
| Input frames | 640 × 480 camera images |
| Policy preprocessing | 160 × 120 image-space masks and geometric maps |
| Instrument | Standard guidewire manipulated using a leader–follower endovascular robotic system |

**Data availability:** The original dataset is **not included** in this initial repository. A curated subset and implementation resources are being prepared for release subject to applicable sharing restrictions. See [`docs/DATA_SCHEMA.md`](docs/DATA_SCHEMA.md) and [`docs/RELEASE_CHECKLIST.md`](docs/RELEASE_CHECKLIST.md).


## Repository contents

```text
geometry-aware-guidewire-navigation/
├── README.md
├── CITATION.cff
├── .gitignore
├── assets/                   # Graphical abstract
├── configs/                  # Reported hyperparameters and training protocol
├── docs/                     # Methods, data schema, release checklist, roadmap
├── examples/                 # Illustrative inputs (not study demonstrations)
├── results/                  # Published-table aggregate metrics
├── scripts/                  # Aggregate-results consistency checker
├── src/gapl/                 # Independently written reference utilities
└── tests/                    # Unit tests for those reference utilities
```

## Limitations and responsible interpretation

- The primary closed-loop evaluation is **two-dimensional, image-based**, updating segmented guidewire masks rather than simulating full contact mechanics.
- The evaluation does not model **depth, vessel-wall mechanics, friction, or contact forces**.
- Preliminary physical robotic-phantom demonstrations **required manual assistance** at the aneurysmal region and RIA bifurcation. They do not establish fully autonomous 3D physical navigation.
- Branch-transfer experiments demonstrate **limited within-phantom generalization**, not patient-level clinical generalization.
- The system is a **research feasibility study** and **is not validated for clinical use**.

## Release roadmap

The following materials are **planned**, not currently available:

1. Approved subset of robotic demonstration data and preprocessing metadata.
2. Original image preprocessing, route-map, and local action construction code.
3. Original reward, ORL training, checkpoint-selection, and closed-loop rollout implementations.
4. Selected model checkpoints and reproducible evaluation configurations, where release is permitted.
5. Documented dependencies, exact execution commands, and optional supplementary video.

See [`docs/ROADMAP.md`](docs/ROADMAP.md) and [`docs/RELEASE_CHECKLIST.md`](docs/RELEASE_CHECKLIST.md) for release requirements.

## Citation

If this repository informs your work, cite the associated manuscript:

> Akinyemi, T. O., Omisore, O. M., Duan, W., et al. **Geometry-Aware Policy Learning for Continuous Guidewire Navigation from Offline Robotic Demonstrations.** *Manuscript under revision.*

Publication details and DOI will be added when available. Machine-readable citation metadata are in [`CITATION.cff`](CITATION.cff).

## License and contributions

**No open-source license has yet been assigned.** Do not assume that the code, demonstration data, trained weights, or video materials may be redistributed without permission. Release scope and an appropriate license will be decided with the authors and relevant institutions. For now, use this repository as a **private collaboration and documentation workspace**.

Contributions, issues, and external pull requests will be enabled once the release scope and maintenance policy are agreed.
