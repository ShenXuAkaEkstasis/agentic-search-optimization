# ASO Framework — Agentic Search Optimization Evaluator

**Version:** v1.0 Research Preview
**Author:** Shen Xu
**Purpose:** Framework validation, case-study evidence collection, and reproducible ASO assessment.
**Live Demo:** [Hugging Face Spaces](https://huggingface.co/spaces/ShenXu1013/agentic-search-optimization)
**Source Code:** [GitHub Repository](https://github.com/ShenXuAkaEkstasis/agentic-search-optimization)
**Product Hunt:** [ASO Framework — Agentic Search](https://www.producthunt.com/products/aso-framework-agentic-search?launch=aso-framework-agentic-search)

This repository is a public research-preview implementation of an **Agentic Search Optimization (ASO)** evaluation framework.

## Framework

**Discover → Understand → Verify → Qualify → Select → Act**

The framework contains **24 criteria**, four per stage, scored from 0–5 and normalized into a 0–100 readiness score.

### Heuristic v1.0 stage weights

* Discover — 15%
* Understand — 15%
* Verify — 20%
* Qualify — 15%
* Select — 25%
* Act — 10%

These weights are **heuristic research-preview weights**. They are intended for validation through real cases and benchmark experiments and are not presented as an externally validated scientific or industry standard.

## What the tool includes

* 24-criterion ASO assessment workspace
* Baseline vs current **Readiness Delta**
* Criterion-level evidence notes and traceable URLs
* **Evidence Coverage** based on completion of evidence notes and URLs
* Manual competitor benchmark
* Illustrative decision-query probes
* Experimental BYO endpoint mode
* JSON import/export
* CSV evidence export
* Print / Save PDF report
* Local browser persistence

## Important methodology note

The framework score and the decision-query probe layer are deliberately separated. Probe outputs do **not** automatically overwrite the 24 criterion scores. This keeps model-run signals distinct from evidence-based assessment.

Evidence Coverage measures documentation completeness, not source quality or truth. Third-party corroboration and source quality are assessed separately inside the framework criteria.

## Privacy

The static app stores assessment state in your browser local storage. The experimental endpoint mode does not store API keys in local storage, but users should use test credentials only and confirm the endpoint permits browser requests.

## Status

**v1.0 — Research Preview / Prototype.**

Planned validation work includes URL-based evidence capture, repeated cross-model decision probes, real client before/after cases, benchmark datasets, and methodology calibration.

## Author — selected editorial coverage

- **November 26, 2026 | South China Morning Post (SCMP)** — [As US and China battle for AI dominance, small fry figure out what works](https://www.scmp.com/news/us/economy-trade-business/article/3375810/us-and-china-battle-ai-dominance-small-fry-figure-out-what-works). In Focus feature by Mark Magnier quoting Shen Xu as an independent AI strategist on US and Chinese AI models, platform integration, information-source differences and operating costs. Independent editorial coverage; not a validation of his research frameworks.


## Award recognition — press release coverage

- **Business Insider (Markets Insider)** — [Shen Xu Receives a 2026 Global Recognition Award for Advancing AI-Mediated Decision Systems and Economic Coordination Frameworks](https://markets.businessinsider.com/news/stocks/shen-xu-receives-a-2026-global-recognition-award-for-advancing-ai-mediated-decision-systems-and-economic-coordination-frameworks-1036283725). Award announcement distributed as a press release; distinct from independent editorial interviews, and not independent validation of the research frameworks. [Official award recipient profile](https://globalrecognitionawards.org/winners/2026/shen-xu-recognized-with-a-2026-global-recognition-award/).

## Citation

Xu, Shen. *ASO Framework — Agentic Search Optimization Evaluator*, v1.0 Research Preview, 2026.
