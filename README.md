# Lumbar fusion complication calculators

Research calculators for three complications after lumbar fusion:

- Cage subsidence
- Pedicle screw loosening
- Adjacent segment degeneration

**Research use only. Not for clinical decision-making.**

## What the page does

- Starts from the pooled event rate in a meta-analysis.
- Updates it with the pooled likelihood ratio for each value entered: patient factors, bone quality measures and, where pooled, operative and muscle measures.
- Shows the estimate with a 95% range, the result for each entry on its own, the pooled evidence and every included study.

The estimates summarise group-level evidence. They are not a validated prediction model.

## Sources

Patel S, et al. Predicting cage subsidence after lumbar interbody fusion: a meta-analysis of opportunistic bone quality metrics. The Spine Journal. 2026;26(11):2094-2117. https://doi.org/10.1016/j.spinee.2026.06.004

Patel S, et al. Pedicle screw loosening after degenerative lumbar fusion: a systematic review and meta-analysis of preoperative imaging-derived bone quality and paraspinal muscle metrics. Acta Neurochirurgica. 2026;168:249. https://doi.org/10.1007/s00701-026-06984-3

Patel S, et al. Predictive radiographic risk factors for adjacent segment degeneration following degenerative lumbar spine fusion: a systematic review and meta-analysis. Neurosurgical Review. 2026;49:699. https://doi.org/10.1007/s10143-026-04552-y

Literature searched to 29 December 2026 (PubMed, OpenAlex).

## Files

- `index.html`: the whole site in one file. There is no build step.
- `README.md`: this file.

All calculation happens in the browser. The page stores nothing and sends nothing. Its only outside request is for typefaces from Google Fonts, with system fonts as the fallback.

## Publish with GitHub Pages

1. Create a new public repository on GitHub.
2. On the repository page, choose "uploading an existing file" (or Add file, then Upload files). Drag in `index.html` and `README.md` themselves, not the folder that holds them. Commit.
3. Open Settings, then Pages.
4. Under Build and deployment, set Source to "Deploy from a branch". Choose the `main` branch and the `/ (root)` folder. Save.
5. After a few minutes the Pages screen shows the address of the site: `https://<username>.github.io/<repository>/`.

To update the site, upload a new `index.html` over the old one.
