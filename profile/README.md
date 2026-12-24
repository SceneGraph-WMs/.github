# SceneGraph WMs

**Evaluating How Graph-Based Video World Models Use External Knowledge About Object Properties**

[Interactive Figure 1 ↗](https://scenegraph-wms.github.io/fact-edits/#framework) · [Research repository](https://github.com/SceneGraph-WMs/fact-edits) · [Evaluation guide](https://github.com/SceneGraph-WMs/fact-edits/blob/main/METHODS.md) · [Reported results](https://github.com/SceneGraph-WMs/fact-edits/blob/main/docs/results.json)

[![Scene graph and video regions feeding a world model for forward prediction and inverse inference, with separate real-video tests](https://scenegraph-wms.github.io/fact-edits/overview.svg)](https://scenegraph-wms.github.io/fact-edits/#framework)

We study how video world models connect external knowledge to individual objects. A record can describe mass or an attachment, but its value for forecasting also depends on which object receives that information. The same forecasts let us compare candidate properties against the motion we observe.

### Explore the study

| | Experiment | What to look for |
|:--|:--|:--|
| RQ1 | [Revise a property](https://scenegraph-wms.github.io/fact-edits/#experiment) | Compare a direct record, a category default, an override, and an irrelevant edit. |
| RQ2 | [Withhold records](https://scenegraph-wms.github.io/fact-edits/#study) | Vary how often a record is missing and compare four training conditions. |
| RQ3 | [Match properties to objects](https://scenegraph-wms.github.io/fact-edits/#objects) | See what happens when the same graph features reach different image regions. |
| RQ4 | [Infer mass from motion](https://scenegraph-wms.github.io/fact-edits/#inverse) | Compare predictions for light and heavy objects using one to eight observed pushes. |
| RQ5 | [Evaluate real video](https://scenegraph-wms.github.io/fact-edits/#real) | Examine semantic relations on Action Genome and material descriptions on Physics 101. |

The [research companion](https://github.com/SceneGraph-WMs/fact-edits) includes a [scoring guide](https://github.com/SceneGraph-WMs/fact-edits/blob/main/METHODS.md), [reference metrics](https://github.com/SceneGraph-WMs/fact-edits/blob/main/docs/metrics.mjs), aggregate results, and runnable examples. The graphic is schematic. The quantitative comparisons come from the manuscript.

**Madhur Thareja¹ · Anushka Pawar¹ · Amit Sheth¹ · Kaushik Roy²**  
¹ Indian AI Research Organisation (IAIRO), India  
² The University of Alabama, USA
