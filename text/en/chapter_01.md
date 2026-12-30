# Introduction

As generative models develop rapidly, the task of evaluating both the models themselves and the results of their work becomes ever more pressing.

Judging by test results, today's generative models look outstanding, yet the tests themselves inspire less and less trust. Contamination of training data undermines the validity of the evaluation methods in use (the model reproduces the answer rather than solving the task) [[1]](https://generativetriangle.github.io/text/en/references/#ch01-1); optimization for leaderboards shifts incentives from quality to ranking [[2]](https://generativetriangle.github.io/text/en/references/#ch01-2); inconsistency across rephrasing of requests exposes the instability of the measurement itself [[3]](https://generativetriangle.github.io/text/en/references/#ch01-3).

The methods of model evaluation and alignment applied today — for quality, consistency, satisfaction and other aspects — remain partial and fragmented: the approaches listed below allow one to see neither the model itself nor the results of its work as a whole. Moreover, each of these methods fragments this picture in its own way:

— Model benchmarks (MMLU [[4]](https://generativetriangle.github.io/text/en/references/#ch01-4), BIG-Bench [[5]](https://generativetriangle.github.io/text/en/references/#ch01-5)) make it possible only to evaluate models' ability to cope with certain types of tasks, and even multidimensional approaches to evaluation (HELM [[6]](https://generativetriangle.github.io/text/en/references/#ch01-6)) remain an evaluation of the model itself.

— Preference data in RLHF are built on pairwise comparison of answers rather than on evaluation of the session as a whole [[7]](https://generativetriangle.github.io/text/en/references/#ch01-7).

— In Constitutional AI, the model's behavior is aligned with a given set of principles [[8]](https://generativetriangle.github.io/text/en/references/#ch01-8).

— User satisfaction metrics (thumbs up/down) record feedback on a specific answer [[9]](https://generativetriangle.github.io/text/en/references/#ch01-9).

— The Helpfulness/Harmlessness/Honesty criteria set a framework for evaluating the model's behavior, but the user is present in them only as the addressee of its answers, not as a participant in the interaction [[10]](https://generativetriangle.github.io/text/en/references/#ch01-10).

Nor do red teaming [[11]](https://generativetriangle.github.io/text/en/references/#ch01-11), agentic benchmarks (SWE-bench [[12]](https://generativetriangle.github.io/text/en/references/#ch01-12), GAIA [[13]](https://generativetriangle.github.io/text/en/references/#ch01-13)) and product metrics (session length) [[14]](https://generativetriangle.github.io/text/en/references/#ch01-14) provide an overall picture. And even if individual metrics are improved, it will still be impossible to connect them with one another without a unified system that describes the interaction between user and model itself.

But the main problem of today's metrics and benchmarks is not even their fragmentation and incompleteness. In practice, their results come down to a search for a set of parameters on the basis of which one can "determine the winner" and use the result in marketing. A telling example is Arena (formerly LMArena) \[[15](https://generativetriangle.github.io/text/en/references/#ch01-15), [16](https://generativetriangle.github.io/text/en/references/#ch01-16)\]: even where models are evaluated by users themselves in live interaction with them, this interaction is reduced to choosing the better of two answers, and its outcome is yet another leaderboard [[2]](https://generativetriangle.github.io/text/en/references/#ch01-2). In solving the task of ranking, the metrics and benchmarks listed above offer no ways to describe the very process of interaction between a user and a generative model.

Figuratively speaking, the various metrics offer a choice between a stopwatch and a rangefinder, which allow one to judge in different ways who has advanced further and, on that basis, to conclude who is better. But neither the stopwatch nor the rangefinder, by itself, makes it possible either to understand in which direction the movement is going or to determine one's own position. This requires entirely different approaches and instruments — a compass and an orientation system.

A unified system of description, without replacing existing evaluation methods and without solving the problems of their validity, will make it possible to consider them within a common coordinate system, describing the interaction rather than evaluating it. At the same time, by describing the act of interaction between user and model as such, it will separate that act from the evaluation of the capabilities of generative models and of the correctness of the answers they give.

In this study, we will try to find what such an orientation system may be built on.

---

## END OF CHAPTER 1

**Return to chapter choice:**  
(HTML) [https://generativetriangle.github.io/llms/](https://generativetriangle.github.io/llms/)  
(RAW) [https://generativetriangle.github.io/llms.txt](https://generativetriangle.github.io/llms.txt)
