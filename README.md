# LLM Usage Budget Estimator | AI FinOps

GOVIND AI LABS — Govind Singh Kushwah. Independent AI-assisted offline estimate of model token usage costs from explicitly supplied USD prices per million tokens. No provider calls, credentials or live pricing. Uses Decimal, treats cached tokens as a subset of input tokens, aggregates by model, and flags estimated budget overruns before rounding to six decimal places.

## Run
Python 3.10+; standard library only.

```sh
python usage_budget.py examples/usage.json
python -m unittest discover -s tests -v
```
The fictional example uses $2 per million uncached input, $0.50 per million cached input and $6 per million output tokens. The estimate is $4.625 against a $5 budget. Decimal strings use plain notation (no exponent). Reports are estimates, not invoices or enforcement. Taxes, storage, audio, image units, subscriptions, discounts and provider-specific billing rules are excluded. Do not send private usage records. No live pricing or model inference verified.

## Evidence
Python 3.13.5 on Linux: 15 unit tests passed, CLI demo executed. See TEST_REPORT.txt and examples/result.json.

## Research and attribution
High-level research references: [Ollama](https://github.com/ollama/ollama) (MIT; root LICENSE blob 8e3dc978a7ca8c53f56bbedc5b558116140fc02e) and [CrewAI](https://github.com/crewAIInc/crewAI) (MIT; root LICENSE blob a6ee25527ec07201e4373fcbf89f128f304a6f2e). This is an adjacent cost-planning utility, not a modification of these runtimes. No upstream code, models, pricing or data copied. Original implementation MIT; see LICENSE. No affiliation claimed.

Maintained by GOVIND AI LABS (Govind Singh Kushwah), with AI-assisted development.


## Discoverability

Estimate model token usage costs with caller-supplied hypothetical rates, cached-input accounting, decimal arithmetic and per-model budget reporting.

Topics: llm, finops, cost-estimation, python, ai-finops, token-usage, llm-cost, budget-management, govind-ai-labs, open-source.
