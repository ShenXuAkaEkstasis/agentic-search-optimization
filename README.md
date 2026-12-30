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

- **December 28, 2026 | Vyara Stefcheva / Egorithms** — [Will Websites Survive If AI Agents Shop for Us? What the Experts Think](https://stefcheva.com/en/will-websites-matter-ai-agents/) · [Egorithms English explainer](https://egorithms.com/will-websites-matter-ai-agents-explained/). Shen Xu is featured by name as an independent AI visibility researcher, with a LinkedIn backlink in both English articles. His HARO contribution distinguishes search-driven shopping, where personal AI agents may become the primary shopping interface, from discovery-driven shopping, where consumers may continue to browse directly. See the [attributed passage](https://stefcheva.com/en/will-websites-matter-ai-agents/#dissent) and [expert listing](https://stefcheva.com/en/will-websites-matter-ai-agents/#experts). Original English pages verified December 29, 2026; this is third-party expert commentary from one editorial project, not a peer-reviewed publication or independent validation of ASO or A2A Commerce.

- **November 26, 2026 | South China Morning Post (SCMP)** — [As US and China battle for AI dominance, small fry figure out what works](https://www.scmp.com/news/us/economy-trade-business/article/3375810/us-and-china-battle-ai-dominance-small-fry-figure-out-what-works). In Focus feature by Mark Magnier quoting Shen Xu as an independent AI strategist on US and Chinese AI models, platform integration, information-source differences and operating costs. Independent editorial coverage; not a validation of his research frameworks.


## Award recognition — press release coverage

- **Business Insider (Markets Insider)** — [Shen Xu Receives a 2026 Global Recognition Award for Advancing AI-Mediated Decision Systems and Economic Coordination Frameworks](https://markets.businessinsider.com/news/stocks/shen-xu-receives-a-2026-global-recognition-award-for-advancing-ai-mediated-decision-systems-and-economic-coordination-frameworks-1036283725). Award announcement distributed as a press release; distinct from independent editorial interviews, and not independent validation of the research frameworks. [Official award recipient profile](https://globalrecognitionawards.org/winners/2026/shen-xu-recognized-with-a-2026-global-recognition-award/).

## Citation

Xu, Shen. *ASO Framework — Agentic Search Optimization Evaluator*, v1.0 Research Preview, 2026.

## Technical community publications

Authored technical community articles by Shen Xu. Community publication does not imply institutional endorsement or formal peer review.

- **SAP Community:** [Decision Authority in SAP AI Agents: A Procurement Perspective](https://community.sap.com/t5/technology-blog-posts-by-members/decision-authority-in-sap-ai-agents-a-procurement-perspective/ba-p/14503526) — explores decision authority boundaries in enterprise procurement agents.
- **AWS Builder Center:** [How AI Agents Evaluate Information Beyond Retrieval and RAG](https://builder.aws.com/content/3KU5U9dnB1123XlsH04tyxPiqnp/how-ai-agents-evaluate-information-beyond-retrieval-and-rag) — applies the six-stage ASO framework to agent evaluation beyond retrieval and RAG.
- **Databricks Community:** [Beyond Chat History: Designing Portable Memory and Decision Boundaries for Enterprise AI Agents](https://community.databricks.com/t5/community-articles/beyond-chat-history-designing-portable-memory-and-decision/td-p/172381) — memory, portability and decision boundaries.
- **IBM TechXchange Community (October 13, 2026):** [Decision Authority in AI Agents: Why Context Matters More Than Automation](https://community.ibm.com/community/user/blogs/shen-xu/2026/10/13/decision-authority-in-ai-agents) — distinguishes automation from delegated decision authority, contextual judgment from permission, and agent memory from binding instructions.
- **DEV Community:** [Portable AI Agent Memory: What Should Move When Users Switch Agents?](https://dev.to/shen_xu/portable-ai-agent-memory-what-should-move-when-users-switch-agents-900) — implementation and design considerations.

### Chinese-language community articles · November–December 2026

- 2026-12-30 · Alibaba Cloud · [从ACO、AAIO到B2A与A2A：AI智能体时代的商业模式正在发生什么变化？](https://developer.aliyun.com/article/1808802)
- 2026-12-20 · Alibaba Cloud · [从智能体搜索到智能体商业：ASO、DAE 与 A2A Commerce 的整合理论框架](https://developer.aliyun.com/article/1802229)
- 2026-12-20 · Alibaba Cloud · [从 ChatGPT for Marketing 看营销行业的价值重构：判断力、匹配能力与专业溢价](https://developer.aliyun.com/article/1802219)
- 2026-12-18 (updated 2026-12-19) · Tencent Cloud · [AI 获客能比客户的第一封询价邮件早多久？](https://cloud.tencent.com/developer/article/2815353)
- 2026-12-16 · Tencent Cloud · [AI Agent时代的商业竞争：从产品功能广度到需求匹配精度](https://cloud.tencent.com/developer/article/2813176)
- 2026-11-19 · Tencent Cloud · [ChatGPT既能投广告，又允许商家入驻：GEO和数字营销将发生什么变化？](https://cloud.tencent.com/developer/article/2788867)

[Publication index with English summaries](https://github.com/ShenXuAkaEkstasis/a2a-market-architecture/blob/main/publications.md#chinese-language-articles)

## Related book — bibliographic and retail listings

**Shen Xu.** *From Search to Agentic Commerce: Attribution Collapse, Agentic Search, Decision Authority, and A2A Markets*. Eliva Press, 2026. ISBN 9789999353236.

[Publisher](https://www.elivapress.com/en/book/book-7580878807) · [Readings (Australia) — bookseller listing](https://www.readings.com.au/product/9789999353236/from-search-to-agentic-commerce--shen-xu--2026--9789999353236) · [Orell Füssli (Switzerland) — bookseller listing](https://www.orellfuessli.ch/shop/home/artikeldetails/A1082392009) · [ThriftBooks (United States) — bookseller listing](https://www.thriftbooks.com/w/from-search-to-agentic-commerce-attribution-collapse-agentic-search-decision-authority-and-a2a-markets_shen-xu/60822373/) · [Fishpond (Australia) — bookseller listing](https://www.fishpond.com.au/Books/From-Search-to-Agentic-Commerce-Shen-Xu/9789999353236)

These retail listings document bibliographic discoverability and distribution channels, not sales figures, independent reviews, or academic endorsement.

## Editorial publications and contributed articles

- **December 2026 | The European Business Review — Shen Xu.** [How AI Agents Could Shift Competition From Product Breadth to Demand Precision](https://www.europeanbusinessreview.com/how-ai-agents-could-shift-competition-from-product-breadth-to-demand-precision/). Editorially accepted, author-contributed business strategy article exploring how AI-mediated demand matching may shift competition from product breadth toward demand precision, with implications for product strategy, segmentation, positioning and business models. Publication confirmed by the commissioning editor on December 14, 2026 (London time); not a media interview or academic peer-reviewed paper.
