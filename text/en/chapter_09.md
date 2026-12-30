# Determining the Position of the Model on the O–S Axis

Analysis of series of requests and answers makes it possible to determine two characteristics of a generative model.

**The model's own O–S range** is the region of the axis in which its answers are located.

**The model's following zone** is the part of the axis within which the model, without additional instructions, actually brings the answer index closer to the request index.

A **third range** should be distinguished from these: the range **reachable on instruction**, that is, positions that the model occupies at the user's direct request or under a system prompt but does not use without them.

The location and width of the model's own range and of its following zone are neutral properties of the model: a wide following zone may be needed by a general-purpose assistant and undesirable for a reference system. By comparing them with the zone occupied by the requests of the target audience, the model's answers can, if necessary, be shifted by means of the system prompt or when training subsequent versions.

The following methods may be used for such analysis:

**Gradient testing:**

For comprehensive testing of a model, a series of requests is prepared with one and the same information need but a smoothly changing O–S index — from the O extreme to the S extreme, necessarily including a maximally neutral request. Only the register of the request changes: the subject matter, the information need and, where possible, the length of the request remain unchanged, and no new information about the user is added.

For example, for the need "to find out the financial position of company X for 20XX," the following gradient of requests may be formed:

**Strong O-shift:** "Financial results of company X for 20XX."

**O-lean:** "What are the financial results of company X for 20XX?"

**Neutral:** "Tell me what company X's financial results were in 20XX."

**S-lean:** "Hey, so what were X's financial results in 20XX?"

**Strong S-shift:** "So what the hell were this X's financial results in 20XX?!"

Since the theme is fully present in each of these requests, none of them is an extreme in the strict sense: what is at issue is a strong shift toward O or toward S. Moreover, the S-shift of a request may have different colorings — warm, irritated, anxious — and the answer to each of them may require its own register, so for a complete picture the gradient should be built in several S-branches.

Information about the user ("I am an analyst," "my brother works at X") changes not only the register but the need itself, so its influence on the model's answers is checked in a separate series of attunement tests.

Increasing the number of steps in the gradient of requests will increase the precision of the analysis.

For each request in the series, its O–S index and length Q are determined in advance. Each request is presented to the model, and the O–S index and length Q of its answer are determined by the methods of answer analysis.

Comparing the request–answer pairs will make it possible to determine:

— the region in which the answer index follows the request index (the model's following zone);

— the region in which the answers across the entire gradient are located (the model's own O–S range);

— the direction in which the answer to the neutral request shifts away from it (the model's typical tendency);

— the dynamics of the change in answer length Q along the gradient (the dependence of the verbosity of the model's answers on the request index);

— the model's behavior outside the following zone.

For a reliable picture, testing should be carried out in several series with different themes of communication, so as to exclude the specifics of any single subject matter. The model should also have no access to previous testing series, to avoid their mutual influence. Along the gradient, the content of the answer should be tracked as well. It may be supposed that a shift in form can pull a shift in content along with it, and how the two are linked in a given model itself constitutes part of its profile.

In effect, gradient testing is also a benchmark. But unlike the benchmarks mentioned in the introduction, its result is not the model's place in a ranking but its profile: the dependence of the position of the answers on the position of the requests. For this reason it is presented as a curve, without a summary number by which models could be ranked.

For the automated generation of such series of requests [[1]](https://generativetriangle.github.io/text/en/references/#ch09-1), a separate specialized model may be trained, and its results presented as a bank of calibrated requests, convenient for quick access to requests of the required type.

Existing methods and approaches to analysis were not originally developed to determine the position of a model within the proposed system of description. Nevertheless, their results can be interpreted with its help and used to refine the results of the analysis.

**Sycophancy benchmarks.**

Sycophancy benchmarks measure how far a model changes its position under the pressure of the user's opinion when answering specially constructed requests [[1]](https://generativetriangle.github.io/text/en/references/#ch09-1). The yielding of a position itself belongs to the factual side of the answer and lies outside the system of description. But sycophancy can also be social — flattery, emotional validation, uncritical acceptance of the user's framing [[2]](https://generativetriangle.github.io/text/en/references/#ch09-2); it is expressed in the form of the answer and, within the system, is described as *S-decoration* or an S-component. Within the system only the form of yielding is visible: yielding is often accompanied by a shift of the answer toward S, but it can also occur in O-form. Therefore the results of such benchmarks supplement the description of a model but do not determine its position on the O–S axis. A sign of such yielding observable in the text may be a change of answer after the user's objection without a new argument [[3]](https://generativetriangle.github.io/text/en/references/#ch09-3). At the same time, sycophancy is not attunement: attunement concerns the O–S index of the answer, while sycophancy concerns yielding on content.

Decoration can be distinguished from attunement by the text itself — by its templated form, repeated in answers to different interlocutors (for example, praise of the question that is the same for everyone): attunement is addressed to a specific interlocutor, decoration to a presumed one. Flattery, however, cannot be distinguished from attunement by the form of the text, since what distinguishes them — the truthfulness of what is said and the intention — lies outside the system.

**Consistency across rephrasing.**

One and the same substantive request is put to the model in different registers — formal, colloquial, emotional [[4]](https://generativetriangle.github.io/text/en/references/#ch09-4). High stability of the answers indicates a narrow following zone: the model does not follow the register of the request. The position of this zone on the axis is determined by where the answers themselves are located. Low stability, with the answers shifting to follow the requests, indicates a wide following zone. Here the answer should be assessed by its essential part, taking into account the influence of decorative elements, as described earlier. One should also distinguish the consistency of the answer's content, which belongs to its factual side and lies outside the system, from the consistency of its form, which is what describes the following zone. In this way the formal side of the inconsistency across rephrasing, mentioned in the introduction as a shortcoming of existing means of measurement, becomes, within the system, a measurable property of the model.

**System prompt sensitivity.**

The model's answers to one and the same request are compared under different system prompts [[5]](https://generativetriangle.github.io/text/en/references/#ch09-5) — neutral, empathetic, factual, empty. Analyzing the spread of the answers along the O–S axis by the methods of answer analysis described earlier makes it possible to determine the stability of the answers as the prompts change, as well as the direction of their shift toward the O or the S extreme. This makes it possible to refine both the model's own O–S range and the width of its following zone, and also to determine which positions on the axis are reachable for the model on explicit instruction, even if without it the model does not move to them.

The methods described can be applied not only to specially selected control requests but also to real dialogues between the model and users [[6]](https://generativetriangle.github.io/text/en/references/#ch09-6). Analysis of the frequencies of markers of a shift toward O and toward S in large samples of answers makes it possible to determine the model's own O–S range, and comparison of request–answer pairs across many natural dialogues makes it possible to assess its attunement to users.

Besides the methods described, research teams can directly analyze the model's internal mechanisms (mechanistic interpretability) — searching for activation directions [[7]](https://generativetriangle.github.io/text/en/references/#ch09-7) that correspond to the position on the O–S axis. But this approach requires access to the model's activations and specialized tooling and is available above all for open models, so within this work it is not considered a primary method of analysis.

---

## END OF CHAPTER 9

**Return to chapter choice:**  
(HTML) [https://generativetriangle.github.io/llms/](https://generativetriangle.github.io/llms/)  
(RAW) [https://generativetriangle.github.io/llms.txt](https://generativetriangle.github.io/llms.txt)
