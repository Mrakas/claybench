# ClayBench

**ClayBench: Evaluating Text-to-Clay-to-Video Generation**

This is the official repository for ClayBench. It hosts the project page and will host the evaluation code and dataset links.

## Links

[🍎 Project Page](https://mrakas.github.io/claybench/) [📖 Paper](https://arxiv.org/abs/2611.40848) [🏆 Leaderboard](#-leaderboard) [📊 Data](https://huggingface.co/datasets/marcuskwan/ClayBench)

<p align="center">
  <img src="img/fig1_teaser.jpg" alt="ClayBench overview" width="100%">
</p>

A coding agent builds an untextured 3D clay video from a video instruction (Text-to-Clay), and a video generation model renders it into the final video (Clay-to-Video). ClayBench scores both videos with one three-level checklist, so each failure traces to its stage.

## 🌟 News

- **[2026-12]** The [benchmark data](https://huggingface.co/datasets/marcuskwan/ClayBench) is on Hugging Face.
- **[2026-12]** The [paper](https://arxiv.org/abs/2611.40848) is on arXiv.
- **[2026-11]** The [project page](https://mrakas.github.io/claybench/) is live.

## 💡 Findings

1. **Clay beats image-to-video at every difficulty level.** Clay leads I2V in all 45 combinations of model, clay type, and *k*.
2. **Rendering loses much of what the clay gets right.** Video generation models lose 29 to 45% of the checks the clay passes.
3. **A better clay does not guarantee a better video.** Depth-Semantic clay scores lowest as clay but gives the highest Overall.

## 🏆 Leaderboard

Final-video scores (%) with Claude Opus 5.5 clays. L3 scores the case-specific checks, and Overall averages L1 to L3.

| Video generation model | I2V<br>L3 / Overall | Coarse clay<br>L3 / Overall | Detailed clay<br>L3 / Overall | Depth-Semantic clay<br>L3 / Overall |
|---|:---:|:---:|:---:|:---:|
| Seedance 2.0 | 66.7 / 78.1 | 79.8 / 83.8 | **80.8** / 84.6 | 78.8 / **85.1** |
| Kling 4.0 | 69.2 / 79.7 | 77.2 / 81.9 | **77.9** / 82.2 | 77.1 / **82.8** |
| MiniMax-H3 | 66.3 / 77.2 | 70.8 / 78.0 | 70.9 / 78.4 | **71.0** / **79.0** |

## 🧩 Benchmark

<p align="center">
  <img src="img/fig2_pipeline.jpg" alt="ClayBench construction and evaluation pipeline" width="100%">
</p>

- 200 cases from real shots across four video types: first-person, third-person, multi-shot, and 2D animation
- Difficulty knobs *k* ∈ {0, 1, 2, 4, 6}
- Three clay representations: Coarse, Detailed, and Depth-Semantic
- Checklist levels: L1 Universal, L2 Categorical, and L3 Instance

## ✅ Release TODO

- ✅ [Project page](https://mrakas.github.io/claybench/)
- ✅ [arXiv paper](https://arxiv.org/abs/2611.40848)
- ✅ [Benchmark data on Hugging Face](https://huggingface.co/datasets/marcuskwan/ClayBench)
- ☐ Evaluation code: coming soon

## Citation

If you find this project useful, please cite:

```bibtex
@article{kwan2026claybench,
  title   = {ClayBench: Evaluating Text-to-Clay-to-Video Generation},
  author  = {Kwan, Hohin and Kong, Xianghao and Yang, Songlin and Yang, Xuyi
             and Zhang, Zeyu and Zhang, Lvmin and Rao, Anyi},
  journal = {arXiv preprint arXiv:2611.40848},
  year    = {2026}
}
```

## Contact

For questions about ClayBench, please email [marcuskwan2000@gmail.com](mailto:marcuskwan2000@gmail.com).
