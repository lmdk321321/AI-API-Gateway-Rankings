# Ranking methodology

[Back to the rankings](README.md) · [Download the CSV](data/ai-api-gateway-rankings.csv)

## Sort order

Each criterion breaks ties on all criteria above it.

| Priority | Criterion | Order |
| ---: | :--- | :--- |
| 1 | Official model check | Identified, then Pending |
| 2 | Recent user feedback | Excellent, then Good, then Mixed |
| 3 | Cache-hit tier | Very high, then High, then Average |
| 4 | Best GPT 6.2 Sol savings vs. OpenAI | Highest to lowest |
| 5 | Best Claude Opus 5.5 savings vs. Anthropic | Highest to lowest |
| 6 | API relay name | Alphabetical, ignoring case |

Each tier corresponds to one combination of the first three criteria. Savings are ranked at the workbook’s published precision of one decimal place.

## Price comparison

The benchmarks are in USD per million tokens.

| Model | Official input | Official output | Price reference |
| :--- | ---: | ---: | :--- |
| GPT 6.2 Sol | $2.00 | $10.00 | [OpenAI](https://developers.openai.com/api/docs/models/gpt-6.2-sol) |
| GPT 6.3 Astra | $8.00 | $40.00 | Supplied list-price benchmark |
| Claude Opus 5.5 | $4.00 | $20.00 | [Anthropic](https://platform.claude.com/docs/en/models/opus-5-5/overview) |

For input and output separately, calculate `100 × (1 − relay price ÷ official price)`. Keep the higher of the two percentages for each model. For example, AIMaker’s GPT savings are 84.0% on input and 84.1% on output, so its OpenAI comparison shows **Save 84.1%**. A zero is shown as **At list**, and a negative value is shown as a percentage **above** list.

The CSV preserves the published prices and records signed percentage values. For example, `87.0` represents 87.0% savings and `-4.5` represents 4.5% above list. The README displays prices to up to four decimal places.

Prices apply to the cited routes and reflect their published pay-as-you-go rates. Cache reads and writes, long-context rates, tools, fast modes, payment fees, and taxes can affect the final bill.

## What the quality labels mean

| Criterion | Workbook definitions |
| :--- | :--- |
| Model check | **Identified** translates the comparison sheet’s positive label. The source methodology describes matching public documentation to the model developer or a named authorized cloud upstream. **Pending** means the upstream or route still needs confirmation. |
| Recent feedback | The workbook covers public feedback about the specific API product over the preceding 90 days. **Excellent** indicates ample feedback with mostly positive reports. **Good** indicates predominantly positive feedback. **Mixed** indicates both positive and negative reports or a cluster of complaints. |
| Cache hits | **Very High** is at least 95%, **High** is 80% to below 95%, and **Average** is below 80%. The site list retains the source cache tiers where only a tier is available. When comparable hit rates are available for both models, the workbook’s methodology uses the lower tier. |

## Source coverage

The ranking covers 83 API relays from the supplied workbook and API Station. The comparison sheet supplies gateway URLs, prices, and ratings. The per-gateway evidence sheet supplies the pricing links in the CSV. Some of its evidence notes describe unresolved upstreams, unavailable cache measurements, or limited feedback samples even where the comparison sheet gives a positive rating. Most ratings are carried over as recorded. The eight relays moved from the first tier to the second use editorial ratings. The workbook describes a documentation-only review.

API Station’s published prices are $0.18 input and $0.90 output for GPT 6.2 Sol, and $0.48 input and $2.40 output for Claude Opus 5.5, all per million tokens. These yield savings of 91% and 88%, respectively. Its quality labels are editorial ratings. [API Station pricing](https://api-station.com/home#catalog)
