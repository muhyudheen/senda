# Senda

**Finding flooded roads in satellite images, and working out which routes still work.**

*Senda* means "path" or "trail" in Spanish.

> **Status: work in progress.** The dataset is built. No model has been trained yet, so there are no results here. Code and notebooks will be added after the first baseline.

## The problem

After a flood, rescue teams need to know which roads they can still use. Satellite images can cover the whole area quickly, but checking every road by eye is slow.

A map of flooded pixels doesn't fully answer the question either. One flooded bridge can cut off a whole neighbourhood, while a flooded side street may change nothing. To see that, you need the roads as a connected network.

Senda takes images from before and after a flood, together with the road network, and aims to answer two questions:

1. **Which road segments are flooded?**
2. **What does that break?** Which routes are lost, which areas are cut off, and how long are the detours?

## How it works

```mermaid
flowchart LR
    A[Before image] --> C[Compare both images<br/>along each road]
    B[After image] --> C
    R[Road network] --> C
    C --> D[Use neighbouring roads<br/>as extra evidence]
    D --> E[Flooded or dry,<br/>for each road segment]
    E --> F[Routing: lost routes,<br/>cut-off areas, detours]
```

The road network is treated as a graph: junctions and road ends are nodes, and the road segments between them are edges. Each edge gets a flooded or dry prediction.

Floods spread across connected areas, so a road's neighbours say something about the road itself. The main question of this project is whether a graph neural network (GNN) can use that to improve on looking at the images alone.

## Data

The project uses [SpaceNet 8](https://spacenet.ai/sn8-challenge/), a public dataset of high-resolution satellite images taken before and after two floods in 2021. Its road labels say whether each segment is flooded.

| | Germany (July 2021 floods) | Louisiana-East (Hurricane Ida) | Total |
|---|---:|---:|---:|
| Image tiles | 202 | 599 | 801 |
| Road segments | 5,695 | 10,817 | 16,512 |
| Flooded segments | 1,248 | 1,999 | 3,247 |
| Flooded share of road length | 21% | 19% | about 20% |

A road counts as flooded if it is visibly covered by water or rubble in the after image.

### What makes it hard

- **The two images don't line up exactly.** They were taken from different angles, and the after image can be shifted by several metres.
- **Floods look different.** Germany shows mostly mud and debris, Louisiana mostly standing water.
- **Flooding is clustered.** About 75% of the tiles that contain roads have no flooded road at all.
- **Some labels are uncertain.** Roads hidden by cloud were left unmarked, so "dry" can sometimes mean "not visible".

### Train and test split

Neighbouring tiles share the same roads and flood water, so splitting them at random would make the scores look better than they are. The tiles are grouped into 2 km blocks instead, and each whole block goes to train, validation or test.

| Area | Split | Tiles | Segments | Flooded |
|---|---|---:|---:|---:|
| Germany | Train | 131 | 4,079 | 22.7% |
| Germany | Validation | 31 | 822 | 21.4% |
| Germany | Test | 40 | 794 | 18.6% |
| Louisiana-East | Train | 426 | 7,690 | 18.6% |
| Louisiana-East | Validation | 109 | 1,593 | 16.4% |
| Louisiana-East | Test | 64 | 1,534 | 20.0% |

The test set is kept for the final evaluation only.

## Plan

Each model has to beat the one before it, so every added part has to prove it helps.

| Step | Model | Question it answers |
|---|---|---|
| B0 | LightGBM on simple colour features | How far do simple features get? |
| B1 | U-Net on the after image | Does deep learning help? |
| B2 | Siamese network on both images | Does the before image help? |
| B3 | B2 with a pretrained foundation model | Do stronger image features help? |
| B4 | B3 plus a GNN over the road network | Do neighbouring roads help? |

**Metrics:** F1 score for flooded segments, F1 weighted by road length, and area under the precision-recall curve (AUPRC).

### Progress

- [x] Check the data on one tile
- [x] Build the full dataset: aligned image grids, road table and split
- [ ] Measure the shift between the before and after images
- [ ] B0 and B1 baselines
- [ ] B2 to B4
- [ ] Repeat with a road network extracted from the images
- [ ] Routing analysis: lost routes, cut-off areas and detours

## Related work

- [SpaceNet 8 paper](https://openaccess.thecvf.com/content/CVPR2022W/EarthVision/papers/Hansch_SpaceNet_8_-_The_Detection_of_Flooded_Roads_and_Buildings_CVPRW_2022_paper.pdf) (Hänsch et al., CVPR Workshops 2022): the dataset and its official baseline, a Siamese U-Net. [Code](https://github.com/SpaceNetChallenge/SpaceNet8)
- [after-the-flood](https://github.com/AravindKSaravu/after-the-flood): ranks known roads by how likely they are to be flooded, using SpaceNet 8 and other events.
- [RoadTagger](https://arxiv.org/abs/1912.12408) (2019): uses a GNN to predict road attributes, such as lane count, from satellite images.

## Data licence

SpaceNet 8 is released under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The source images are from Maxar's Open Data Program, which has its own non-commercial terms. This repository does not contain the dataset.
