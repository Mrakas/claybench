# ClayBench: Evaluating Text-to-Clay-to-Video Generation

[Project page](https://mrakas.github.io/claybench/) · [Paper](https://arxiv.org/abs/2611.40848) · Data (coming soon)

A coding agent builds an untextured 3D clay video from a video instruction (Text-to-Clay), and a video generation model renders it into the final video (Clay-to-Video). ClayBench scores both videos with one three-level checklist, so each failure traces to its stage.

- 200 cases from real shots across four video types
- Difficulty knobs k ∈ {0, 1, 2, 4, 6}
- Three clay representations: Coarse, Detailed, Depth-Semantic
- Checklist levels: L1 Universal, L2 Categorical, L3 Instance

Code will be released here. This repository also hosts the project page.

## Citation
```bibtex
@article{kwan2026claybench,
  title   = {ClayBench: Evaluating Text-to-Clay-to-Video Generation},
  author  = {Kwan, Hohin and Kong, Xianghao and Yang, Songlin and Yang, Xuyi
             and Zhang, Zeyu and Zhang, Lvmin and Rao, Anyi},
  journal = {arXiv preprint arXiv:2611.40848},
  year    = {2026}
}
```
