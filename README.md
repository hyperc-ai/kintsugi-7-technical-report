# Kintsugi 7 Technical Report

HyperC, 29 December 2026

**[Read the paper (PDF, 16 pages)](Kintsugi-7-Technical-Report.pdf)**

**The model is open:** [code](https://github.com/hyperc-ai/kintsugi-7) and [weights](https://huggingface.co/hyperc/kintsugi-7), under Apache 2.0.

Kintsugi 7 is a pretrained model for one business decision: which of today's offers to order, and how much of each, when the record of past deals is incomplete and partly wrong. It reads a business's history together with today's menu of offers and returns order sizes. It is not trained or tuned on that business.

## Main results

Three tests on 1,980 new simulated markets, of kinds that were not in the training. The score is the true profit as a percentage of the best possible profit, averaged per market.

| Approach | Score | Markets with a loss |
| --- | ---: | ---: |
| Kintsugi 7 | 13.1% | 13.5% |
| Pipeline A (earlier HyperC system) | 9.1% | 15.0% |
| Boosted trees with a 20% safety margin | 8.8% | 20.2% |
| Pipeline B (earlier HyperC system) | 8.1% | 15.9% |
| Boosted trees | 3.3% | 35.0% |

- With only 50 known deals Kintsugi 7 still earned 4.7%, while both forms of the boosted trees lost money.
- The model improves with more known deals, and on the kinds of market that its training covers.

## Limits

- All results are simulated. An advantage in profit on real business records has not been shown.
- On kinds of market that the training does not cover, wider training and a larger model have not helped so far. The paper does not claim a scaling law.
- The results are not a forecast of what a business will earn, and they are not financial advice.

The paper describes the problem, the inputs and outputs, the tests, the results and the limitations. It gives no details of the architecture or the training. The architecture can be read in the [code of the model](https://github.com/hyperc-ai/kintsugi-7).

## Citation

```bibtex
@techreport{hyperc2026kintsugi7,
  title       = {Kintsugi 7 Technical Report},
  author      = {{HyperC}},
  institution = {HyperC},
  year        = {2026},
  month       = dec,
  url         = {https://github.com/hyperc-ai/kintsugi-7-technical-report}
}
```
