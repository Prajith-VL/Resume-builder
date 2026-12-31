# Decision log

All choices below are proposed for review in RB-202. Record the date, owner and rationale when accepting or replacing a decision.

| ID | Proposal | Reason and trade-off | Revisit when |
| --- | --- | --- | --- |
| D1 | One backend with separate modules | Easier tracing than independent services. Long jobs still need durable recovery. | Queues affect latency targets |
| D2 | Use a controlled template and extract only supported preferences | Predictable layout and safer compilation. Some visual differences remain. | Another layout has a tested use case |
| D3 | Start with a fake model response, then add one provider | Reproducible tests and no early API spend. Live quality still needs evaluation. | A validated second provider is needed |
| D4 | Estimate coverage with fixed weights | Reproducible explanations. Weights cannot predict employer decisions. | Evaluation examples expose misleading results |

Before live processing, agree on hosting region, provider retention settings, deletion policy and a separate infrastructure budget. The AI cap in DESIGN.md covers model expenditure only.
