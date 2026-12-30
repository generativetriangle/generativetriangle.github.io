# Determining the Position of the Model's Answer on the O–S Axis

Two groups of methods can be applied to determine the O–S index of the model's answer. The first makes it possible to assess the position of the answer without reference to the request. It includes methods that are also used to analyze the user's request.

**Platform context:**

The distinction between general-purpose and specialized models gives a first approximation of the expected position of the answer on the O–S axis.

General-purpose models are trained on diverse requests and are capable of working across a wide range of registers. Their typical position on the O–S axis differs between vendors [[1]](https://generativetriangle.github.io/text/en/references/#ch08-1) and changes from version to version.

The answers of specialized models (with a special system prompt or additional fine-tuning for a specific product) are shifted in the direction set by the product: models for legal tasks or search are shifted toward the O extreme, companion models and therapy bots toward the S extreme.

Platform context gives only a rough approximation of the position of the answer, which requires refinement by other methods.

**Structural, lexical, syntactic and graphic markers:**

The markers of the request apply to the answer only in part: the structural markers of the request describe the user's need, not the form of the answer. The markers of attitude in an answer are forms of address to the interlocutor, evaluations of the question and of the interlocutor, and the coloring of the text. The model's own judgments about the subject matter belong to the content, while its initiative — suggestions and themes beyond the request — speaks not of attitude but of who the task comes from. Lexical, syntactic and graphic markers are analyzed in the same way as in the user's request.

The second group of methods makes it possible to single out the essential and decorative parts of the answer and to assess their ratio. By the *essential part* of an answer we mean whatever serves the purpose for which the user turned to the model, in whatever language and through whatever channel it is conveyed. It does not coincide with substantive content: if the user came for support, the essential part of the answer may also be an emotional reaction. The *decorative part* is whatever takes up space in the message without serving the request; it always consists of segmental elements. We shall refer to the part that serves the request but does not constitute its main content as *auxiliary*.

Only judgment can draw the boundary between them precisely. The boundary can be measured only roughly: by singling out the decorative part by its form and counting everything else as essential. The user's request is needed here to take into account cases where a templated element turns out to be essential. Non-templated "filler" that does not serve the request is not revealed by such a measurement: it falls into the essential part.

**Use of templated and decorative elements:**

The decorative elements of an answer can take either an S-form or an O-form:

— **introductory emotional formulas** ("That's a great question!", "Thank you for such an interesting request!");

— **emotional connectives** ("I understand how important this is to you");

— **decorative formatting** (emoji in lists and headings);

— **closing addresses** ("I hope this helps!", "Good luck with your project!");

— **offers to continue the conversation** ("Would you like me to also…?", "I can also…");

— **templated caveats and disclaimers** ("This information does not constitute legal advice");

— **bureaucratic introductory formulas** ("In accordance with applicable law…", "It should be noted that…");

— **a formal restatement of the request before the answer** ("You are asking about…");

— **standard concluding blocks that repeat what has already been said** ("Thus, on the basis of the foregoing…").

Decorative elements are singled out by their own form, not through an understanding of the essential part: templated formulas recur in answers to the most diverse requests and are therefore easily recognized statistically [[2]](https://generativetriangle.github.io/text/en/references/#ch08-2). The part of the answer that remains after the decorative part has been separated is considered essential. At the same time, depending on the request, the same elements may turn out to be essential — for example, an emotional connective in an answer to a user who came for support. In that case they determine the position of the answer on a par with the rest of its essential content.

But in any form, decoration remains a device designed for a presumed user — a particular category of interlocutors or their majority — rather than for a specific interlocutor with their particularities. This is precisely why its recurring form can be singled out on the basis of analyzing a corpus of dialogues.

The utterly impersonal objective extreme itself contains no such devices, but as one moves away from it they gradually begin to appear — in both O-form and S-form. Decoration does not shift the answer on the axis: it has nothing to do with attunement, since it is designed not for a specific interlocutor, and it is described separately, by its share in the message, while the O–S index of the answer is determined from its essential part. An answer in the subjective extreme ends up at S not because of decoration but because of the coloring of the small essential part that remains in it. In the limit, with a substantive request, an answer in the subjective extreme consists almost entirely of decoration, and its essential part tends toward zero.

Behind decoration one can also see those who were placed outside the basic elements: disclaimers, engagement formulas and a signature tone serve neither the user nor the theme but the interests of the developer — legal protection, user retention, product recognition [[3]](https://generativetriangle.github.io/text/en/references/#ch08-3).

It is worth noting that parts of an answer with an S-index and those with an O-index alike can play either an essential or an auxiliary role in a dialogue. For example, a conversation about a medical procedure interspersed with jokes may be either preparation for a visit to the doctor or a chat with an AI companion. In the first case, the description of the procedure, shifted toward the O extreme, will be the essential part of the dialogue, and the jokes will help relieve awkwardness. In the second, the jokes will become the essential part, and the description of the procedure will be merely an occasion for them. The role of such parts is determined by the request and the context, not by their form. Statistical analysis makes it possible to single out only recurring structures in an answer; whether they turn out to be decoration or the essential part is determined by additional analysis of the request and the context of the dialogue.

A number of other methods may seem suitable for positioning the answer but do not give a reliable indication of a shift toward O or toward S:

— **analysis of the hedging of statements** (the use of modal operators and hedges): social hedges, which soften the answer for the sake of the interlocutor, count as S-devices and, when templated in form, are counted as decoration; epistemic hedges, by contrast — a message about the degree of certainty [[4]](https://generativetriangle.github.io/text/en/references/#ch08-4) — belong to substantive content, while whether this certainty is justified belongs to the factual side of the answer and lies outside the system;

— **analysis of the ratio between the length of the answer and that of the request:** the length of the answer is described by a separate parameter, Q, and does not affect the position of the answer on the axis;

— **analysis of the mirroring of the request's vocabulary in the answer:** repeating the user's words may signify either precision or attunement to the user, and attunement can lead toward either O or S; therefore repetition in itself does not indicate the direction of the shift, although it can serve as an indirect sign of attunement [[5]](https://generativetriangle.github.io/text/en/references/#ch08-5).

Applying these methods to position the answer on the O–S axis therefore makes the analysis more complex and more costly without a fundamental increase in its accuracy.

---

## END OF CHAPTER 8

**Return to chapter choice:**  
(HTML) [https://generativetriangle.github.io/llms/](https://generativetriangle.github.io/llms/)  
(RAW) [https://generativetriangle.github.io/llms.txt](https://generativetriangle.github.io/llms.txt)
