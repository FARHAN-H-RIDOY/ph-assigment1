### Thesis Proposal Document

#### Title
Design and Implementation of an AI Agent to Enhance User Experience in eCommerce Websites

#### Abstract (approx. 200–250 words)
The exponential growth of online shopping has elevated user experience to a critical driver of sales and customer retention. Yet most eCommerce platforms still require users to manually search, compare, and analyze products across vast catalogs, creating friction, decision fatigue, and abandoned carts. This thesis proposes the design and implementation of a plug‑and‑play AI Agent that integrates into existing eCommerce websites to guide users throughout the shopping journey via natural language interaction.

The agent will support key tasks including product search, multi‑item comparison, review summarization via sentiment analysis, add‑to‑cart, and order placement. Leveraging natural language processing, conversational AI, and recommender systems, the agent offers an intuitive chat or voice interface resembling a human shopping assistant. We will evaluate the system through user studies comparing traditional versus AI‑assisted experiences on metrics such as task completion, time‑to‑checkout, engagement, and satisfaction. The project emphasizes platform independence and ease of integration to facilitate adoption across heterogeneous retail stacks.

The contribution is a reusable AI component and reference architecture demonstrating how conversational assistance can streamline product discovery and decision‑making while positively impacting conversion‑related outcomes. Findings will inform design guidelines for integrating AI assistants into eCommerce contexts and quantify the UX improvements relative to conventional interactions.

---

#### 1. Background and Motivation
Online retail catalogs continue to expand, increasing the cognitive effort required for effective product discovery and comparison. Users must translate goals into keyword queries, navigate filtering interfaces, synthesize dispersed reviews, and manage carts—all while balancing price, quality, and personal constraints. Conversational interfaces can reduce this friction by allowing users to express goals in natural language, while modern NLP and recommender systems can translate intent into actionable steps (search, compare, select) that accelerate decision‑making. An embeddable, platform‑agnostic AI Agent can deliver these benefits without requiring full site redesigns, offering a pragmatic path to user experience improvements and potential conversion gains.

#### 2. Problem Statement
Despite advanced search and filtering tools, many eCommerce experiences still impose high interaction costs on users. The absence of intelligent, context‑aware assistance contributes to decision fatigue, abandoned carts, and lower satisfaction. This research addresses the problem by introducing an AI‑powered guide that provides interactive, personalized assistance across the shopping journey, with the goal of improving efficiency, engagement, satisfaction, and conversion‑proximate behaviors.

#### 3. Research Questions
- RQ1: Does an AI Agent improve task efficiency for common shopping activities (e.g., product discovery, comparison, and checkout) compared to traditional UIs?
- RQ2: How does an AI Agent affect user satisfaction, perceived workload, and engagement during the shopping journey?
- RQ3: Which design and integration patterns enable platform‑independent, low‑friction deployment of AI Agents on heterogeneous eCommerce stacks?

#### 4. Objectives
- Design an AI Agent that guides users through key eCommerce tasks.
- Implement core functionalities: product search, product comparison, review summarization, add‑to‑cart, and order placement.
- Ensure platform independence and easy integration into existing websites.
- Evaluate user experience improvements via real‑world or simulated user studies.

#### 5. Significance and Expected Contributions
- A reusable, embeddable AI assistant component for eCommerce.
- Evidence on UX outcomes (efficiency, satisfaction, engagement) of conversational shopping.
- Design and integration guidelines for platform‑agnostic deployment.
- An evaluation framework and metrics package for future studies.

#### 6. Literature Review (thematic synthesis)
Note: Insert program‑required citations for each subsection.
- AI in Retail: Personalization, recommendation strategies, conversion impact, and automation trade‑offs.
- Conversational AI in Customer Support and Digital Assistance: Task‑oriented dialogue systems, intent detection, slot filling, dialog management, error recovery, and human handoff.
- NLP for Product Search: Query understanding, semantic retrieval (e.g., embeddings), learning‑to‑rank, vector search, and hybrid lexical‑semantic retrieval.
- Sentiment Analysis and Summarization of Reviews: Aspect‑based sentiment, opinion summarization, reliability and bias in crowd reviews.
- Recommender Systems: Content‑based, collaborative, and hybrid recommenders; cold‑start and diversity/serendipity considerations.
- Trust, Transparency, and UX: Explanations for recommendations, uncertainty communication, and user control.

#### 7. Methodology
Design and Approach
- System design and implementation of a web‑embeddable AI Agent with a chat/voice interface.
- Comparative user evaluation: traditional UI versus AI‑assisted experience.

Participants and Setting
- Participants: prospective online shoppers recruited from student/staff pools or online panels (final N determined by power considerations and availability).
- Setting: a demo eCommerce site with realistic product data (synthetic or anonymized), or a sandbox environment mirroring production APIs.

Tasks
- Representative shopping tasks (e.g., find X under budget Y with feature Z; compare top three options; add selected item to cart; complete checkout steps).

Measures and Instruments
- Efficiency: task completion rate; time‑to‑task; number of steps/turns.
- Quality: success on predefined task criteria; error rate; selection satisfaction.
- Experience: standardized questionnaires (e.g., SUS or UMUX‑Lite), perceived workload (e.g., NASA‑TLX short form), post‑task satisfaction.
- Engagement: session duration, return intent, number of voluntary interactions.

Procedure
- Study design: within‑subjects where feasible (counterbalanced order: traditional UI ↔ AI‑assisted), or between‑subjects when carryover is a concern.
- Data collection: screen capture or logs, chat transcripts, event telemetry, questionnaires, and optional short interviews.

Analysis Plan
- Quantitative: check normality; paired or independent t‑tests (or Wilcoxon/Mann‑Whitney as nonparametric alternatives); compute effect sizes (Cohen’s d or r) and confidence intervals; adjust for multiple comparisons if needed.
- Qualitative: thematic analysis of interview responses and open‑ended feedback; triangulate with behavioral logs.
- Power and Sensitivity: plan or report observed power; justify sample size based on detectable effect sizes for primary outcomes.

Validity, Reliability, and Rigor
- Counterbalancing; practice tasks; consistent task scripts; pre‑registration optional.
- Logging for reproducibility; clear operationalization of metrics; pilot testing.

Ethics
- Consent, privacy, and data minimization; anonymization of logs; compliance with institutional review processes (IRB/ethics approval as required).

Feasibility and Resources
- Tools: LLM/NLP stack (e.g., OpenAI, Rasa, or LangChain‑based orchestration), vector/keyword search, eCommerce API sandbox, analytics/telemetry.
- Risks and mitigations: API rate limits (caching, batching); model errors (guardrails, fallbacks); privacy concerns (client‑side redaction, data retention policies).

#### 8. System Architecture (prototype overview)
Layers and Responsibilities
- AI Agent Interface: chatbox widget or optional voice UI; embeddable JavaScript snippet for plug‑and‑play integration.
- Intent Recognition Layer: classify intents (search, compare, add‑to‑cart, checkout, help) and extract entities (brand, budget, features).
- Task Modules:
  - Product Search: hybrid lexical/semantic retrieval over product catalog.
  - Product Comparison: attribute extraction/normalization (price, ratings, specs).
  - Review Summarizer: aspect‑based sentiment and concise summaries.
- Integration Services: cart and order placement via eCommerce REST APIs.
- Admin/Analytics: usage monitoring, error logs, and experiment flags.

Suggested Technologies (to be finalized)
- UI Widget: lightweight React component or plain JS snippet.
- NLP/LLM: OpenAI, Rasa, or LangChain orchestration.
- Search: ElasticSearch and/or vector database.
- Data: MongoDB/Firebase or existing store databases; Whisper/Web Speech API for voice.
- Analytics: server logs plus client instrumentation; privacy‑aware telemetry.

#### 9. Evaluation Plan and Metrics
Primary Outcomes and Operationalization
- Task Completion Rate: proportion of tasks completed successfully.
- Time to Completion: elapsed time per task and across session.
- User Satisfaction: SUS or UMUX‑Lite scores; post‑task ratings.
- Engagement: session duration, number of voluntary interactions, return intent.

Secondary/Process Metrics
- Query reformulations; number of dialog turns; help requests; abandonment rate.

Success Criteria
- Predefine thresholds, e.g., ≥10–20% reduction in time‑to‑task and statistically significant improvements in SUS/UMUX‑Lite versus baseline, subject to study context.

#### 10. Mapping: Objectives → Research Questions → Metrics
| Objective | Research Question(s) | Primary Metrics |
|---|---|---|
| Design an AI Agent for shopping tasks | RQ1, RQ3 | Task coverage, error rate, integration time |
| Implement search, compare, summarize, cart/checkout | RQ1 | Completion rate, time‑to‑task, steps/turns |
| Ensure platform independence and easy integration | RQ3 | Lines of integration code, setup time, portability checks |
| Evaluate UX improvements in studies | RQ1, RQ2 | SUS/UMUX‑Lite, NASA‑TLX, engagement, effect sizes |

#### 11. Timeline (5 months)
| Month | Milestones |
|---|---|
| 1 | Literature review; finalize requirements and study design; architecture design |
| 2 | Implement core agent modules (intent, search, compare, summarization) |
| 3 | Integrate with demo site; implement cart/checkout; analytics instrumentation |
| 4 | Pilot; conduct user study; analyze quantitative and qualitative data |
| 5 | Write thesis; finalize results; prepare presentation and artifacts |

#### 12. Expected Deliverables
- A working AI Agent demo integrated into a sample eCommerce website.
- Integration documentation and codebase suitable for multiple platforms.
- Thesis report with performance analysis, user study findings, and design guidelines.

#### 13. References
Use the required citation style (e.g., APA/MLA/Chicago). Insert 25–60 high‑quality, recent sources covering conversational AI, recommender systems, semantic search, sentiment analysis, and eCommerce UX.

