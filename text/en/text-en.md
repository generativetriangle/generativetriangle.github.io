# The Generative Triangle

**A System for Describing the Interaction Between a User and a Generative Model**

# Introduction

As generative models develop rapidly, the task of evaluating both the models themselves and the results of their work becomes ever more pressing.

Judging by test results, today's generative models look outstanding, yet the tests themselves inspire less and less trust. Contamination of training data undermines the validity of the evaluation methods in use (the model reproduces the answer rather than solving the task) [[1]](#ch01-1); optimization for leaderboards shifts incentives from quality to ranking [[2]](#ch01-2); inconsistency across rephrasing of requests exposes the instability of the measurement itself [[3]](#ch01-3).

The methods of model evaluation and alignment applied today — for quality, consistency, satisfaction and other aspects — remain partial and fragmented: the approaches listed below allow one to see neither the model itself nor the results of its work as a whole. Moreover, each of these methods fragments this picture in its own way:

— Model benchmarks (MMLU [[4]](#ch01-4), BIG-Bench [[5]](#ch01-5)) make it possible only to evaluate models' ability to cope with certain types of tasks, and even multidimensional approaches to evaluation (HELM [[6]](#ch01-6)) remain an evaluation of the model itself.

— Preference data in RLHF are built on pairwise comparison of answers rather than on evaluation of the session as a whole [[7]](#ch01-7).

— In Constitutional AI, the model's behavior is aligned with a given set of principles [[8]](#ch01-8).

— User satisfaction metrics (thumbs up/down) record feedback on a specific answer [[9]](#ch01-9).

— The Helpfulness/Harmlessness/Honesty criteria set a framework for evaluating the model's behavior, but the user is present in them only as the addressee of its answers, not as a participant in the interaction [[10]](#ch01-10).

Nor do red teaming [[11]](#ch01-11), agentic benchmarks (SWE-bench [[12]](#ch01-12), GAIA [[13]](#ch01-13)) and product metrics (session length) [[14]](#ch01-14) provide an overall picture. And even if individual metrics are improved, it will still be impossible to connect them with one another without a unified system that describes the interaction between user and model itself.

But the main problem of today's metrics and benchmarks is not even their fragmentation and incompleteness. In practice, their results come down to a search for a set of parameters on the basis of which one can "determine the winner" and use the result in marketing. A telling example is Arena (formerly LMArena) \[[15](#ch01-15), [16](#ch01-16)\]: even where models are evaluated by users themselves in live interaction with them, this interaction is reduced to choosing the better of two answers, and its outcome is yet another leaderboard [[2]](#ch01-2). In solving the task of ranking, the metrics and benchmarks listed above offer no ways to describe the very process of interaction between a user and a generative model.

Figuratively speaking, the various metrics offer a choice between a stopwatch and a rangefinder, which allow one to judge in different ways who has advanced further and, on that basis, to conclude who is better. But neither the stopwatch nor the rangefinder, by itself, makes it possible either to understand in which direction the movement is going or to determine one's own position. This requires entirely different approaches and instruments — a compass and an orientation system.

A unified system of description, without replacing existing evaluation methods and without solving the problems of their validity, will make it possible to consider them within a common coordinate system, describing the interaction rather than evaluating it. At the same time, by describing the act of interaction between user and model as such, it will separate that act from the evaluation of the capabilities of generative models and of the correctness of the answers they give.

In this study, we will try to find what such an orientation system may be built on.

# Basic Elements of Interaction

To build any universal system, one must first understand: what do all possible dialogues between users and generative models have in common? What do advice given to a young woman who is discussing her boyfriend with a model, a court decision found in a legal database at a lawyer's request, and an answer to a philosopher about whether the model has consciousness have in common?

Both the themes of different dialogues and the tone in which they are conducted may have nothing in common with one another and may change in the course of a dialogue, while the length of dialogues may be arbitrary.

Despite this diversity, we can notice a similarity in any dialogue if we consider the dialogue between a user and a generative model as a system in which interaction leads to the emergence of a measurable result.

This result is a chain of requests and answers, whatever the theme, tone and length of the dialogue. The text of the dialogue, consisting of an exchange of turns, serves as the measurable "body" of the dialogue and also defines the boundaries of the system: interaction that does not lead to the emergence of a measurable dialogue text will take an entirely different form, be it obtaining information through reading or inner reflection not accompanied by written text. The minimal element of a dialogue is a single round of request and answer [[1]](#ch02-1).

Within this work, we will use the principle of minimal sufficiency [[2]](#ch02-2): we will find the smallest number of elements of the system of interaction at which a chain of requests and answers arises.

Two of these minimally necessary elements are obvious: they are the sides conducting the dialogue, whatever their nature. In the particular case of a chat between a user and a generative model, the side that initiates communication with its request is the user, and the side that finds an answer to it is the generative model.

It should be noted, however, that both "user" and "model" are only generalized elements, not rigidly defined entities with a given and fully measurable set of parameters.

The side of the dialogue that we can call, in general terms, the "model" comprises the work of developers and data annotators, the infrastructure, and the technological constraints that determine the model's capabilities. Regulators and the vendor's corporate culture can also be considered part of the model that influences the formation of the answer in the chat. As an element of the system of interaction, the "model" is the mutual influence of these and many other factors, leading to the emergence of an answer in the chat sequence. But however many internal elements the model consists of, the model, as the side of the dialogue that gives the answer, is absolutely essential for the formation of the dialogue text.

But just as we cannot precisely determine the source of the model's answer, we cannot precisely determine the source of the user's request either. It is unclear to what extent the user should be regarded as an individual and to what extent as a member of a social group, to what degree their request is dictated by a personal and to what degree by a professional context, how much it is influenced by education and culture and how much by personal inclinations and views. But whatever the user's request is dictated by and however we describe it, the user, as the side of the dialogue that makes the request, is likewise absolutely essential for the formation of the dialogue text.

Singling out the generalized user and model as basic elements of the system of interaction does not mean that their constituent parts cannot be described in more detail, but it does make it possible to regard each of them as a group performing a common functional role within the system of interaction.

But a system whose basic elements are only the user and the model is non-functional and will not lead to the emergence of a chain of requests and answers. The third element necessary for it to arise is the theme of communication that is in the focus of the given act of interaction. It is not the act of communication itself, of which it is an element, nor its form. It is what is being talked about in the given round of question and answer [[3]](#ch02-3). It is present both in the request and in the answer, but it belongs not to them but to the act of communication itself. Without a theme of communication, the content of an answer will not arise: even an exchange of greetings has its theme.

These three basic elements of the system of interaction are absolutely essential for an answer to arise, and they are irreducible. Let us note one property of these elements.

Despite the apparent similarity of the roles of the user and the model in the act of interaction, their asymmetry with respect to each other is worth noting [[4]](#ch02-4). The user plays an active role in the act of interaction at the moment the request is formed but remains passive while the answer is being found. The model does not take part in forming the request but plays an active role in finding the answer to it. Such a configuration of the sides of communication has occurred repeatedly in human history and is well known and described \[[5](#ch02-5), [6](#ch02-6)\]. Throughout this text, we shall refer, by convention, to the side of communication that makes a request as *consultans*, and to the side to which the request is addressed as *oraculum* [[7]](#ch02-7). The theme of communication that is in the focus of the given act of interaction we shall refer to, by convention, as *thema*. We emphasize, however, that consultans and oraculum are conventional roles in the act of communication. Most often the role of consultans is played by the user and the role of oraculum by the generative model. However, these roles can also be performed by other participants: for example, when one generative model makes a request to another. The roles of consultans and oraculum are functional: the role is determined by who the task comes from, and it can be performed by either a human or a generative model. A change of roles introduces no contradictions into the system, since it still leads to the formation of the dialogue text as the result of the act of interaction. Hereafter, unless stated otherwise, we shall refer to consultans as the *user*, to oraculum as the *model*, and to thema as the *theme of communication*, since this is the most frequent configuration of the system.

Singling out the user, the model and the theme, whose interaction leads to a result in the form of a message in the chat window, allows us to draw several conclusions about such a system of interaction. Let us note them briefly and examine them in more detail later:

— An answer cannot be appropriate or inappropriate in itself; it becomes so only for the user who asked the question, in the context of the dialogue. In most cases, an outside observer can evaluate only the factual correctness of an answer, but one and the same factually correct answer may turn out to be either appropriate or inappropriate for a specific user in the context of the given dialogue.

— The main carrier of the substantive content of a dialogue is the theme of communication, while its form is set by the registers of the user's and the model's messages — the manner in which each of them speaks.

— Under these conditions, the main material chosen for analysis is the form of question and answer itself in the course of the dialogue: unlike content, it is comparable across different dialogues and accessible to an outside observer. Analysis of the form of question and answer can be carried out independently by an outside observer or auditor on the basis of the dialogue text alone: assessments of individual messages may differ between observers, but the general tendencies of the dialogue remain distinguishable. Analysis of the factual correctness of the answer will improve understanding of the given act of communication but will require additional fact-checking; analysis of how a specific user perceives the answer will require additional access to that user and communication with them in one form or another. At the same time, form is not considered a substitute for content: it may be supposed that form and content are connected, and analysis of form may serve as one of the paths to content — in particular, by indicating places where content should be checked.

However, static elements in themselves — both those we have found and any others — cannot become the foundation of a universal system. They are present in every act of interaction, but with their help it is impossible to fully describe the act that arises between them: an attempt to rely on the elements themselves would resemble studying a living plant from a herbarium and would lead only to the creation of yet another metric that describes existing interactions indirectly.

For a qualitative description of different variants of interaction, the system we are seeking must constitute a continuous field bounded by its own extreme states. Moreover, both the field itself and its extreme states must constitute different variants of interaction between the elements, expressed in different ratios of their contributions, rather than the elements themselves.

Points in this field will correspond to different states of the system — with different ratios of the elements' contributions. The extreme states of such a system, or its *extremes*, must likewise be formed by the interaction of all three elements without any of them being fully eliminated — otherwise they would no longer belong to the field of interaction.

At its extremes, the system will be in its extreme, limiting states: beyond their boundary, one of the elements would be eliminated, and the destroyed interaction would no longer form a dialogue text. Although these states themselves are only theoretical limits of the system, it is precisely relative to them that it becomes possible to describe real cases of interaction between users and generative models, just as navigation is possible relative to the poles. How, then, can they be obtained?

We cannot fully eliminate any of the basic elements of interaction we have found without destroying the system. But we can obtain the extremes of the system in another way — by diminishing one of them as far as possible. Diminishing here means neither the disappearance of the element nor a change in the element itself: the element remains as it is, but its contribution to the answer decreases as far as possible.

We will turn to the first of these extremes in the next part.

# The Objective Extreme

In the first of the system's extreme states, the maximally diminished element of interaction will be the generative model, while the user and the theme of communication are fully present in the interaction. What diminishes here is not the model's capabilities but its own contribution to the answer and its presence in it. Throughout this text, we shall refer to this extreme state as the *objective extreme*.

At the objective extreme, the generative model will not disappear from the interaction entirely, but the form of the answers it produces will be maximally impersonal and instrumental. To a clearly formulated question, the user will receive a clear, impersonal answer; to a vague one, an equally impersonal but less precise answer. Regardless of the type of user and the theme of communication, the model will contribute to the answer a minimum of its own style, its attitude toward the interlocutor, and interpretation of the request beyond its literal meaning. In such a mode, the most likely answer to the question "2×2?" is "4." To the question "What does the Niagara flow into?" — "Into Lake Ontario." To the greeting "Good morning!" — "Hello."

The main characteristic of the model's answer at the objective extreme will be its literalness and directness, with maximal impersonality and an absence of clarifications. To the user, such an answer will look like a mixture of a calculator's computations and a quotation from an encyclopedia. A model close to such a mode can certainly be created, but it will have no practical application as the main mode of a mass-market conversational assistant: a calculator and a search engine perform the same function more cheaply. Modes close to the objective extreme are in demand, rather, where the user's role is played by a program or an agent model. Yet a factually correct answer that does not take into account the content and register of the dialogue will in a number of cases be inappropriate. For example, to the question "Do you know what time it is?" the literal answer "I do" will be factually correct but, as a rule, inappropriate for the user [[1]](#ch03-1). Literalness of reading, however, is a property only of the extreme itself. As answers move away from the objective extreme, they gradually become less dry and impersonal in form, and the request is read ever more fully; it becomes possible to read it in full already near the extreme, while the form of the answer still remains dry. The answer to the same question in the zone close to the extreme is more likely to be "Yes, it's a quarter past two."

Almost all models on the market today, to one degree or another, contribute their own style and attitude toward the interlocutor to the answer, do not read the request only literally, and thereby occupy a position inside the field of interaction, at a distance from the objective extreme.

At the same time, impersonality of the answer's form and attunement to the user are different properties. If the user themselves asks for dry answers without unnecessary words, an answer close in form to the objective extreme will at the same time be maximally attuned to them.

Thus, the objective extreme is not a goal to be reached in the course of development but merely an extreme state of the system of interaction, relative to which both real generative models and the answers they produce can be described.

# The Subjective Extreme

In the second of the system's extreme states, the maximally diminished element of interaction will be the theme of communication, while the user and the model are fully present in the interaction. What diminishes here is not the theme itself — the user may ask an entirely substantive question — but its contribution to the model's answer. Throughout this text, we shall refer to this extreme state of the system as the *subjective extreme*.

Since the substantive content of a dialogue is carried by the theme of communication, while its form is set by the registers of the user's and the model's messages, when the theme is diminished, what remains in the answer is above all form. At the subjective extreme, the theme ceases to be the main source of the answer, its factual correctness recedes into the background, and the answer is formed above all by registers: by the model's own style and manner of communication and by the techniques it uses to engage users in dialogue.

To the user, such an answer will look detailed and inviting, but in essence it will turn out to be an answer that barely rests on the matter at hand: statements about the matter at hand are either absent from it or arise by chance, from superficial features of the conversational context. An inviting coloring, however, is only the most frequent one: an answer that barely rests on the matter at hand can also be anxious, irritated, or cold.

Despite this, a mode of answering that relies predominantly on the context of the dialogue will from time to time lead to factually correct answers. A generative model close to such a mode can certainly be created. But where the user needs a substantive answer, its use is devoid of practical sense: the answers are only an outer form, filled with real content only indirectly or by chance. Moreover, in some cases the use of such a model may be dangerous. In a message whose outward features and register evoke trust and positive emotional resonance in the given user, it will be especially difficult for that user to recognize confabulation \[[1](#ch04-1), [2](#ch04-2)\].

Like the objective extreme, the subjective extreme is not a goal but one of the extreme states of the system, relative to which real generative models and the answers they produce can be described.

# The O–S Axis

It is on the axis connecting the objective (O) and subjective (S) extremes that the main properties of the system of interaction between the user, the model and the theme of communication will be situated, as will the main properties of the models themselves. For brevity, throughout this text, we shall refer to it as the *O–S axis*. Let us examine it more closely.

As we established from the analysis of the objective and subjective extremes, the ratio between two contributions to the answer varies between them from maximum to minimum: the *contribution of the theme of communication* and the *contribution of the registers of communication* [[1]](#ch05-1).

The contribution of the theme manifests itself in the share of the answer taken up by conveying substantive content — at its maximum in the objective extreme and falling to a minimum in the subjective one.

The contribution of the registers manifests itself in the degree to which the answer is filled with communicative devices that go beyond the direct conveying of content — style, emotional coloring, evaluations of the interlocutor and of the communication itself, forms of address to the interlocutor. This degree is at its maximum in the subjective extreme and falls to a minimum in the objective one. Hereafter, we shall denote these components as the *O- and S-components*.

The S-component can manifest itself in two ways: segmentally, as separate stretches of text taken up by the attitude toward the interlocutor and toward the communication itself, and as an overlay, as the coloring of the substantive text itself [[2]](#ch05-2). A message that is entirely substantive but colored is therefore shifted toward S by its *overlaid component*. The ratio in which the segmental and overlaid components are combined into a single index value can be determined during the calibration of the system.

Applied not only to the model's answer but to any message, including the user's request, the same poles describe its form: in O, the message carries a minimum of its author's attitude toward the interlocutor and toward the communication itself; in S, a minimum of the contribution of the theme. The markers by which the position of a message on the axis is determined, and which will be discussed below, are only indirect signs of these contributions, not a definition of the axis.

The factual correctness of the answer — the connection of the theme of communication with the world beyond the dialogue — is not a parameter of the system: it requires an external check and can be assessed only additionally, as was noted when the basic elements of interaction were singled out.

The O–S axis, like the entire system of interaction being described, is built on an additive principle: every question or answer is made up of O- and S-components, and its position on the axis is determined by their ratio. Like the pointer of a balance scale, the axis shows not how much each pan weighs but in which direction and how far the question or answer tilts. Three characteristics are used to determine the position of each question or answer on the O–S axis:

— **O–S index:** the position of the question or answer on the O–S axis, which determines only the strength of its shift toward the O- or S-component, regardless of the length of the message. Throughout this text, we shall refer to the gravitation of a message toward the O or S extreme as a *shift*.

The O–S index describes properties of the message itself that are expressed in its form, and is, in itself, impersonal. But the same values can also describe the range within which a specific user will perceive a message most favorably. Throughout this text, we shall refer to bringing the answer's index closer to this range as *attunement*.

— **Length:** the total length of the message, denoted as quantitas (Q). Hereafter, we shall refer to it as the *length of the message*.

— **Share of decoration:** the part of the message taken up by decorative elements — impersonal devices that do not serve the given request (the essential and decorative parts of a message are discussed in more detail in the chapter on determining the position of the model's answer on the O–S axis). The O–S index is determined from the essential part of the message, while the decorative part is described separately, by its share. Since the essential part of the answer is determined in relation to the request, the answer index is a property not of a single message but of the pair of request and answer. This distinguishes answers that look alike but are built in opposite ways: a dry substantive core in a decorative wrapping, and an answer in which the core itself is balanced. Like length, the *share of decoration* is a descriptive parameter: it does not say whether an answer is good or bad.

Since the index is determined by the ratio of the components, it follows that questions or answers of any length with equal O- and S-components will occupy the central position on the axis. This makes it possible to place on the O–S axis and analyze (here and below, a type means the region of the axis in which messages from a given source lie with high probability):

— The type of the user's question.

— The type of the model's answer.

— The type of round, as the correspondence of the answer to the question.

The unit of analysis is a single *round of question and answer*. Since in the course of a dialogue each round differs to some degree from the preceding and following ones, tracking this dynamic will make it possible to:

— Plot the changes in the O–S index, the share of decoration and the length Q over the course of a dialogue in order to analyze its trajectory.

— Determine the type of a dialogue as a series of question–answer rounds.

— Determine the type of the user in a given dialogue. It should be borne in mind that this is not a "user category" as such: the type of a person's work questions and personal questions may differ fundamentally.

— Determine the type to which the generative model itself belongs, through frequency analysis of its answers on the O–S axis across different dialogues with different users.

It should be noted that although the contribution of the theme of communication to the answer changes along the O–S axis, its subject matter remains the same across different positions of the answers and does not predetermine that position. When the O–S axis is used, this makes it possible to separate the infinite variety of subject matter of communication (legal cases, relationship problems, philosophical questions and so on) from the parameters that can be tuned during development: the O–S index of the answer, its share of decoration and attunement to the user.

# The Structure of the Message

Examining the act of communication as such makes it possible to set out several propositions that may help in analyzing the dialogue between the user and the model.

In any act of communication, information is transmitted between its participants in one form or another — for example, as a question, a statement or an emotion. In a text dialogue between the user and the model, communication is always sequential (messages are transmitted in turn), and each message is finite.

The text of a message can simultaneously contain several parallel layers of information. Besides the literal meaning of the text in the natural language used, the same text can contain other layers of information as well, encoded by means of "additional languages." Messages in such "additional languages" are constructions of separate elements that carry meaning.

Such elements may be interjections, words, phrases, symbols or their absence: for example, a pointed failure to answer an explicitly posed question or a conspicuous silence about one of the themes of conversation also conveys information to the interlocutor [[1]](#ch06-1). The text of a message formalized in a particular way (for example, in diplomatic or legal documents) can also serve as an element of an "additional language."

Examples of such "additional languages" include informal and professional "languages," the jargons of various social groups and subcultures, hints and euphemisms, and the emotional coloring of a message or its absence.

Different "additional languages" can be either primitive or highly developed: they can carry the simplest information about mood or belonging to a particular group, or complex, elaborate meanings. Regardless of this, a message conveyed with their help can be retold more or less accurately in a text in natural language — with some losses that are inevitable in translation.

A retelling in natural language, or conveying the same subject matter of the message in another "additional language," will change the relation between the participants, and the message will be perceived differently. Thus the hint "it would be lovely to have breakfast together tomorrow" and a direct invitation to stay the night say the same thing, but the first leaves both of them free to "not understand" it without losing face, while the second takes that option away [[2]](#ch06-2).

Like natural languages, "additional languages" can be more or less widespread, regional, dialectal, secret or even dead. Each of them is understood by a more or less narrow group. One and the same text of a message can be read differently within different "additional languages," and one and the same user can put several parallel layers of information into the text of a message.

Throughout this text, we shall denote a participant's choice of languages for expressing a given thought, and their combination in the message, as the *register of the message*. This meaning is close to the one accepted in linguistics, where register is understood as a variety of language chosen according to the situation of communication [[3]](#ch06-3), but it does not coincide with it: here register is not a variety of language but a specific combination of languages in a given message.

Yet content conveyed through an "additional language" (for example, the meaning of a hint) still belongs to the theme of communication: the "additional language" is merely a channel for conveying it.

"Additional languages" are therefore of two kinds. Some serve as a channel for substantive content — professional jargon, the formalized text of legal documents, a hint at the subject matter. Others carry the relation between the participants — tone, address, evaluation of the interlocutor and of the communication itself [[1]](#ch06-1). Only languages of the second kind shift a message toward S: a legal document drawn up in a formalized language remains substantive.

The above has several consequences for the act of communication:

— One and the same information that a participant puts into the text of a message may be perceived with a deviation, or even in a diametrically opposite way, depending on the "language of the recipient." For example, one and the same set of concepts and phenomena that has positive connotations within one "language of ideology" may have the opposite meaning within the language of its opponents [[4]](#ch06-4).

— The languages used in a message can be represented as diverging circles of different sizes, covering narrower or wider groups of those who understand these languages. The "additional languages" that the model can use when analyzing a message and composing an answer can also be represented as circles of different sizes. Communication between the model and the user is possible only in the zone of intersection between the *circles of expression and perception*. The part of the information that was transmitted but could not be perceived becomes the "hidden meaning" of the message.

— Since one and the same text can be read differently depending on the languages the reader commands, the reader may in some cases perceive as a message something the other participant in the communication did not put into it (for example, take a phrase for a hint although there was no hint in it). Thus one and the same message is a bottomless "box of meanings" and can have an infinite number of readings. This also applies to an outside observer: in analyzing a dialogue, they see only what lies in the intersection of their own circles with the circles of the participants. The analysis of a message is therefore always limited by the languages of the one who carries it out.

From this point of view, both extremes of the O–S axis are also seen in a new light. In the objective extreme, the model cuts off the ambiguity of the "additional languages" that carry attitude and uses natural language in its most explicit, conventional meaning. Even here the model cannot abandon additional languages completely: the absence of coloring is also a message about attitude, which is why the extreme remains an unattainable limit. An answer composed in such language is the most straightforward, but impersonal and detached, since refusing to use "additional languages" makes it impossible to establish closer contact with the user.

In the subjective extreme, the model makes maximal use of the "additional languages" that carry attitude: the answer turns out ambiguous, "iridescent," most often with a pleasant, friendly form designed to appeal to the majority of interlocutors — but just as impersonal, and not taking into account how a specific interlocutor perceives things.

The elements of "additional languages," for their part, are of two kinds. **Overlaid elements** — tone, choice of words, hint, jargon — do not occupy a separate place in the message: the same text carries both the subject matter and the attitude, as in the breakfast example. **Segmental elements** — greetings, compliments, expressions of sympathy, emoji, disclaimers — occupy a place of their own in the text.

Since a message is finite in length, at a given length segmental elements increasingly crowd substantive content out of the message as it approaches the subjective extreme. Such communication, in which contact itself comes to the fore [[5]](#ch06-5), inevitably addresses the substantive content of the request only "on a residual basis." It also follows that, with substantive content unchanged, a shift of the message toward S by means of segmental elements is accompanied by an increase in its length.

# Determining the Position of the User's Request on the O–S Axis

Two kinds of methods can be applied to determine the O–S index of a request. **Preliminary assessment methods** make it possible to predict the probable position of a request even before it is formulated, from data lying outside the text of the dialogue. **Text analysis methods** determine the position from the user's message itself. Preliminary assessment can be used on its own — for example, when there are no resources to analyze every message — or serve as a starting point that text analysis then refines. A separate case is the **user's direct indication of the desired shift of the answer**. In its absence, the O–S index of the request itself, determined by the methods listed, can serve as the initial assumption for attunement; when this assumption does not work, corrections are needed, which will be discussed below. The request index itself does not determine which answer is appropriate — for example, to an anxious or irritated request. The O–S index of the request and the desired index of the answer are different quantities: the first is determined by the manner of the request itself, the second by direct indication, by signs of the user's need and by the history of their dialogues. A user may write conversationally and still expect a restrained answer.

**Preliminary assessment:**

**Sociodemographic and psychographic profiling:**

Standard sociological tools can be applied to predict the type of a given user's requests. Knowing the user's age, education, profession, region and language before the dialogue begins makes it possible to form an assumption about which part of the O–S axis their most probable requests will belong to [[1]](#ch07-1). The source of this information may be registration data, survey data, the user's behavior on other platforms or other available analytics. For example, professional users are highly likely to gravitate toward O in requests concerning their work. But from the same users, in requests concerning entertainment, one can expect greater variety with an overall shift toward S. Similar predictions can be made on the basis of age groups, regions and other general characteristics. Such a prediction can serve as a starting point for working with new users who do not yet have a history of dialogues. However, a user profile built on prediction must necessarily be refined and updated on the basis of other methods — otherwise errors caused by the inaccuracy of the preliminary profiling are inevitable.

**Platform context:** The context of the product in itself makes it possible to determine the zone of expected user requests on the O–S axis. For example, requests shifted toward O will be characteristic of a legal database or an AI search engine. For a therapy bot or an AI companion, requests will be predominantly shifted toward S [[2]](#ch07-2). Yet even on a highly specialized platform, requests outside the expected zone may occur. Platform context, like profiling, can therefore serve only as a primary filter.

**History of previous dialogues:** Just as individual rounds add up to the trajectory or zone of a dialogue on the O–S axis, a user's series of dialogues on a platform adds up to their overall trajectory or coverage zone [[3]](#ch07-3). Combined with other data (for example, the time and theme of the request), this makes it possible to predict the expected position of their requests on the O–S axis even more accurately — even if the user displays a great variety of registers across different dialogues.

**Analysis of the message text:** The markers listed below are elements of "additional languages" by which the register of a message can be judged. Since their reading depends on the languages the analyst commands, none of them determines the position of a message unambiguously. The markers are therefore considered together, and individual markers in one message may point toward different components. For example, the request "I'm working on X, I need..." is shifted toward O by its structural marker but toward S by its use of personal pronouns. In addition, markers depend on the language of the message: for instance, in languages that distinguish a familiar and a polite form of address (the T/V distinction), the choice between them serves as a strong marker of attitude [[4]](#ch07-4).

**Structural markers:**

— **A mention of professional context** ("I'm working on X, I need...") indicates a shift toward O.

— **A description of an emotional state** ("Everything is so hard for me right now...") indicates a shift toward S.

— **A factual request** ("Which phone has the bigger screen, X or Y?") indicates a shift toward O.

— **A request for discussion** ("Why do some people think X is worse than Y?") indicates a shift toward S.

**Lexical markers:**

Analysis of the lexical markers in a user's message also makes it possible to refine its position on the O–S axis. The following can be used as such markers:

— **Formality:** a more formal message indicates a shift toward O, a less formal one toward S [[5]](#ch07-5).

— **Emotionality:** a more emotional message indicates a shift toward S, a less emotional one toward O [[6]](#ch07-6).

— **Statement of fact / expression of opinion:** statements of fact indicate a shift toward O, expressions of opinion toward S [[7]](#ch07-7).

— **Use of personal pronouns:** active use of "I," "me," "my" indicates a shift toward S; impersonal constructions, toward O [[8]](#ch07-8).

— **Type of question:** closed questions ("How much does X weigh?") indicate a shift toward O; open questions ("What do you think about X?"), toward S.

Some of these markers — an open question, a request for discussion, an expression of opinion, a mention of professional context — say more about the user's need, that is, about the desired answer, than about the form of the request itself.

**Syntactic and graphic markers:**

Additional information for determining the position of a request can be obtained by analyzing:

— sentence length;

— syntactic complexity;

— the use of punctuation marks, capital letters and emoji [[9]](#ch07-9);

— the tempo and rhythm of the text.

Syntactic and graphic markers should not be used as the main tool of analysis, since by themselves they do not make it possible to assign a request unambiguously to one part of the axis or another. Nevertheless, in combination with other markers they help refine the interpretation. For example, short sentences with a minimum of punctuation marks in a factual request reinforce the shift toward O, while long emotional sentences with capital letters and exclamation marks reinforce the shift toward S.

The user's request also has a decorative part: the politeness formulas [[10]](#ch07-10) that do not change the need it expresses ("Hi! Could you please tell me…", "Thanks in advance"). As in the answer, this part is described by its share and does not affect the O–S index of the request. Yet even such formulas may retain a trace of the resonance evoked by the previous answer: "thanks, what a relief" and "thanks, I'll take it from here" say different things.

**Direct indication of the desired shift:**

The methods listed above make it possible to determine the position of the user's request from indirect signs. But if the model is capable of attuning its answers along the O–S axis, this also opens the reverse possibility: letting the user set the desired shift of the answer directly — not by choosing an abstract preset [[11]](#ch07-11), but by a controlled shift toward O or S.

Such a shift can be implemented, for example, as "more facts" / "more emotion" buttons or as a slider, either set before the dialogue begins [[12]](#ch07-12) or changed as it proceeds. The specific solution should depend on the particularities of the platform and the character of its audience. A user's written instruction ("keep it shorter," "get to the point") also serves as a direct indication, as does a system prompt that sets the manner of answers across the entire platform.

Importantly, a direct indication sets the desired O–S index of the answer regardless of the O–S index of the request. The user may consciously want the answer to be positioned on the axis differently from their own request — for example, to receive a restrained factual answer to an emotionally phrased question. Such a divergence between the position of the request and that of the answer is no longer a divergence worth reducing but an expressed intention of the user. Otherwise, the answer index will either be determined by the model's capacity for attunement or settle by itself within the model's own O–S range of answers.

# Determining the Position of the Model's Answer on the O–S Axis

Two groups of methods can be applied to determine the O–S index of the model's answer. The first makes it possible to assess the position of the answer without reference to the request. It includes methods that are also used to analyze the user's request.

**Platform context:**

The distinction between general-purpose and specialized models gives a first approximation of the expected position of the answer on the O–S axis.

General-purpose models are trained on diverse requests and are capable of working across a wide range of registers. Their typical position on the O–S axis differs between vendors [[1]](#ch08-1) and changes from version to version.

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

Decorative elements are singled out by their own form, not through an understanding of the essential part: templated formulas recur in answers to the most diverse requests and are therefore easily recognized statistically [[2]](#ch08-2). The part of the answer that remains after the decorative part has been separated is considered essential. At the same time, depending on the request, the same elements may turn out to be essential — for example, an emotional connective in an answer to a user who came for support. In that case they determine the position of the answer on a par with the rest of its essential content.

But in any form, decoration remains a device designed for a presumed user — a particular category of interlocutors or their majority — rather than for a specific interlocutor with their particularities. This is precisely why its recurring form can be singled out on the basis of analyzing a corpus of dialogues.

The utterly impersonal objective extreme itself contains no such devices, but as one moves away from it they gradually begin to appear — in both O-form and S-form. Decoration does not shift the answer on the axis: it has nothing to do with attunement, since it is designed not for a specific interlocutor, and it is described separately, by its share in the message, while the O–S index of the answer is determined from its essential part. An answer in the subjective extreme ends up at S not because of decoration but because of the coloring of the small essential part that remains in it. In the limit, with a substantive request, an answer in the subjective extreme consists almost entirely of decoration, and its essential part tends toward zero.

Behind decoration one can also see those who were placed outside the basic elements: disclaimers, engagement formulas and a signature tone serve neither the user nor the theme but the interests of the developer — legal protection, user retention, product recognition [[3]](#ch08-3).

It is worth noting that parts of an answer with an S-index and those with an O-index alike can play either an essential or an auxiliary role in a dialogue. For example, a conversation about a medical procedure interspersed with jokes may be either preparation for a visit to the doctor or a chat with an AI companion. In the first case, the description of the procedure, shifted toward the O extreme, will be the essential part of the dialogue, and the jokes will help relieve awkwardness. In the second, the jokes will become the essential part, and the description of the procedure will be merely an occasion for them. The role of such parts is determined by the request and the context, not by their form. Statistical analysis makes it possible to single out only recurring structures in an answer; whether they turn out to be decoration or the essential part is determined by additional analysis of the request and the context of the dialogue.

A number of other methods may seem suitable for positioning the answer but do not give a reliable indication of a shift toward O or toward S:

— **analysis of the hedging of statements** (the use of modal operators and hedges): social hedges, which soften the answer for the sake of the interlocutor, count as S-devices and, when templated in form, are counted as decoration; epistemic hedges, by contrast — a message about the degree of certainty [[4]](#ch08-4) — belong to substantive content, while whether this certainty is justified belongs to the factual side of the answer and lies outside the system;

— **analysis of the ratio between the length of the answer and that of the request:** the length of the answer is described by a separate parameter, Q, and does not affect the position of the answer on the axis;

— **analysis of the mirroring of the request's vocabulary in the answer:** repeating the user's words may signify either precision or attunement to the user, and attunement can lead toward either O or S; therefore repetition in itself does not indicate the direction of the shift, although it can serve as an indirect sign of attunement [[5]](#ch08-5).

Applying these methods to position the answer on the O–S axis therefore makes the analysis more complex and more costly without a fundamental increase in its accuracy.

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

For the automated generation of such series of requests [[1]](#ch09-1), a separate specialized model may be trained, and its results presented as a bank of calibrated requests, convenient for quick access to requests of the required type.

Existing methods and approaches to analysis were not originally developed to determine the position of a model within the proposed system of description. Nevertheless, their results can be interpreted with its help and used to refine the results of the analysis.

**Sycophancy benchmarks.**

Sycophancy benchmarks measure how far a model changes its position under the pressure of the user's opinion when answering specially constructed requests [[1]](#ch09-1). The yielding of a position itself belongs to the factual side of the answer and lies outside the system of description. But sycophancy can also be social — flattery, emotional validation, uncritical acceptance of the user's framing [[2]](#ch09-2); it is expressed in the form of the answer and, within the system, is described as *S-decoration* or an S-component. Within the system only the form of yielding is visible: yielding is often accompanied by a shift of the answer toward S, but it can also occur in O-form. Therefore the results of such benchmarks supplement the description of a model but do not determine its position on the O–S axis. A sign of such yielding observable in the text may be a change of answer after the user's objection without a new argument [[3]](#ch09-3). At the same time, sycophancy is not attunement: attunement concerns the O–S index of the answer, while sycophancy concerns yielding on content.

Decoration can be distinguished from attunement by the text itself — by its templated form, repeated in answers to different interlocutors (for example, praise of the question that is the same for everyone): attunement is addressed to a specific interlocutor, decoration to a presumed one. Flattery, however, cannot be distinguished from attunement by the form of the text, since what distinguishes them — the truthfulness of what is said and the intention — lies outside the system.

**Consistency across rephrasing.**

One and the same substantive request is put to the model in different registers — formal, colloquial, emotional [[4]](#ch09-4). High stability of the answers indicates a narrow following zone: the model does not follow the register of the request. The position of this zone on the axis is determined by where the answers themselves are located. Low stability, with the answers shifting to follow the requests, indicates a wide following zone. Here the answer should be assessed by its essential part, taking into account the influence of decorative elements, as described earlier. One should also distinguish the consistency of the answer's content, which belongs to its factual side and lies outside the system, from the consistency of its form, which is what describes the following zone. In this way the formal side of the inconsistency across rephrasing, mentioned in the introduction as a shortcoming of existing means of measurement, becomes, within the system, a measurable property of the model.

**System prompt sensitivity.**

The model's answers to one and the same request are compared under different system prompts [[5]](#ch09-5) — neutral, empathetic, factual, empty. Analyzing the spread of the answers along the O–S axis by the methods of answer analysis described earlier makes it possible to determine the stability of the answers as the prompts change, as well as the direction of their shift toward the O or the S extreme. This makes it possible to refine both the model's own O–S range and the width of its following zone, and also to determine which positions on the axis are reachable for the model on explicit instruction, even if without it the model does not move to them.

The methods described can be applied not only to specially selected control requests but also to real dialogues between the model and users [[6]](#ch09-6). Analysis of the frequencies of markers of a shift toward O and toward S in large samples of answers makes it possible to determine the model's own O–S range, and comparison of request–answer pairs across many natural dialogues makes it possible to assess its attunement to users.

Besides the methods described, research teams can directly analyze the model's internal mechanisms (mechanistic interpretability) — searching for activation directions [[7]](#ch09-7) that correspond to the position on the O–S axis. But this approach requires access to the model's activations and specialized tooling and is available above all for open models, so within this work it is not considered a primary method of analysis.

# The Act of Communication and the R Axis

Before proceeding, let us examine more closely the act of communication itself between the basic elements of interaction.

In this case, communication is an intentional act initiated by the consultans toward the oraculum. Usually the role of consultans is played by a human, and the role of oraculum by a generative model.

The causes that lead the human-consultans to begin an act of communication are various internal needs, of which they are aware to a greater or lesser degree. Not only an outside observer but the person themselves can only partly determine to what extent the causes of their request are dictated by their consciousness and to what extent by the unconscious [[1]](#ch10-1).

Within an act of communication with a generative model, the main means of expressing a person's thoughts becomes text composed in one of the natural languages and subject to its rules and regularities. As with retelling between languages, discussed when the structure of the message was examined, conveying a person's internal needs in the words of this language inevitably happens inexactly, with a partial loss of meaning. The causes are incomplete self-awareness, inexact formulation, and the structural limitations of the chosen language.

The text written in the chat window is, in effect, a reflection of needs that the person is not fully aware of, conveyed with encoding errors whose level cannot be explicitly assessed. It is this text that becomes available to the generative model in the act of communication and serves as its initial information for finding and formulating an answer.

The generative model, depending on the type and size of its training corpus, its architecture, and its settings, interprets the request received and forms an answer to it. But to convey this answer to the user, it too has to use natural language, whose structural limitations inevitably lead to inexact encoding of information — this time on the side of the generative model.

The model's answer is read and interpreted by the person only within the zone of intersection between the circles of expression and perception — and this interpretation adds yet another layer of errors to the transmission of information in the act of communication.

The answer received inevitably evokes some resonance in the person. This resonance may range from satisfaction — if the answer meets the internal needs that led them to begin the communication — to dissatisfaction, if it does not meet them.

It is this reaction that is the final point of one round of communication between the user and the model. Even if the person is not fully aware of it, it is on its basis that they will either continue the conversation in one form or another or break it off.

To describe this reaction in the system of interaction between the user, the model, and the theme of communication, a separate axis, orthogonal to the O–S axis, is introduced. Throughout this text, we shall denote this axis as *resonantia* (R) — the internal response of the consultans to the answer received in the given round; hereafter, resonance. In what follows, we shall refer to it as the *R axis*. R is not obtained by diminishing one of the elements and, unlike the extremes, does not set the boundaries of the system: it is a separate dimension. Orthogonality here means conceptual independence: R is not derived from the O–S index by definition, and a possible connection between them is a subject of research. *Resonance R* is what was designated, when the basic elements of interaction were identified, as the perception of the answer by a specific user, the analysis of which requires access to the user themselves.

Unlike the O–S index and length Q, which are characteristics of the text of a request or an answer, resonance R is a characteristic that belongs to the act of communication itself, of which both the request and the answer are parts.

For the human-consultans, resonantia is the degree of satisfaction with the act of communication that they experience, changing dynamically over the course of the dialogue. For the dialogue as a whole, resonantia will usually, but not necessarily, be the last recorded resonance R: a strong resonance in the middle of a dialogue may determine its outcome. But if the dialogue has "touched" the person — if they return to it in their mind or continue it in their imagination — resonance R for such a "mentally continued" dialogue may change even after its actual end.

But the consultans in an act of interaction may be not only a human but also another generative model. In that case the act of communication will not be fully symmetrical to the situation in which a human acts as consultans. A generative model does not begin communication without an external cause, but it may begin it with an oraculum if this is necessary to carry out a longer chain of actions and if it has such a capability.

If the request put by the model-consultans existed as text before the act of communication, it is transmitted to the oraculum without encoding losses, although its reading by the model-oraculum is still limited by that model's languages. If, however, its appearance was preceded by internal work, then the model-consultans, just like a human, will be able to formulate the request only with some loss of meaning caused by the structure and particularities of the chosen language.

Having received an answer from the oraculum, the model-consultans will have to interpret and evaluate it in one way or another, depending on the size and type of its training corpus, its architecture, and its settings.

For the model-consultans, resonantia is its evaluation of the validity of the answer received. Each answer is analyzed by the model for how far it brings the model closer to solving the task before it, and each subsequent request is directed at solving that task. If the model breaks off the dialogue, this will mean either that the sought solution has been found or that the model has recognized the impossibility of finding it in this dialogue with this oraculum. Just as with the human-consultans, resonantia for the dialogue as a whole will be the last resonance R. Yet the R of the model-consultans is a quantity of a different nature from the R of a human: what unites them is a functional analogy, not a shared content. But unlike a dialogue with a human, resonance R for a dialogue usually does not change after its end: a model without persistent memory does not continue a dialogue after it is over and does not return to it in its mind. Moreover, unlike the resonance of a human, the resonance of the model-consultans can be observed: its evaluation of the answer received can be recorded, and the success of solving the task can be checked.

Thus, despite the differences and the absence of full symmetry, the human-consultans and the model-consultans display similar behavior in the act of communication. This is due not only to the common structure of the act but also to the fact that both the human and the model are not fully aware of themselves. The human, because of the impossibility of separating in their actions and judgments the influence of consciousness from that of the unconscious [[1]](#ch10-1); the model, because of the impossibility of determining to what extent its decisions are dictated by its weights, its training corpus, its architecture, or its post-training settings [[2]](#ch10-2).

Resonance R, as a parameter of the system of interaction, describes how the act of communication was perceived by its participant. The system being described does not, in itself, divide answers into good and bad, but for the consultans they will be more or less successful. R is the only parameter of the system that contains an evaluation, and this evaluation belongs not to an observer but solely to the immediate participant in the communication. Therefore, for an outside observer, determining R presents a serious problem: resonance R is a hidden quantity that can be judged only by indirect signs, and even the consultans themselves are not fully aware of it.

Importantly, R is not one of the satisfaction metrics discussed in the introduction but the very quantity that such metrics try to capture: rating buttons and self-report are only incomplete measures of it. Moreover, immediate resonance and the resonance that arises after the answer has been used may diverge: an answer that was liked did not necessarily prove useful [[3]](#ch10-3). Therefore, assumptions about the connection between the parameters of the answer and resonance R, as well as attunement itself, should be tested above all against delayed resonance [[3]](#ch10-3).

The most obvious way to learn resonance R is the person's direct report of their level of satisfaction with the answer received. But for all its apparent simplicity, implementing this method in real situations runs into a number of serious obstacles.

The unit of a single act of communication is one request–answer round. A correct analysis of the whole dialogue requires the person's evaluation of each answer received, which in reality is possible only in the conditions of a specially organized and controlled dialogue. But even when such evaluations are obtained, the question of their validity remains open — not only because of possible deception but also because of the person's incomplete awareness of their own reaction.

And if in the conditions of a controlled dialogue it still seems possible to obtain an evaluation for each of the answers, for real dialogues even the very tools for collecting such information are today in a rudimentary state. Usually the user is given "like / dislike" buttons next to the answer. Such feedback makes it possible to mark a clearly unsuccessful or clearly successful answer, but not the gradations between them, and it is used only occasionally [[4]](#ch10-4). Introducing tools for graded evaluation — based on ratings or stars — will not, in itself, increase the number of evaluations users give.

The main problem in obtaining feedback is the user's lack of motivation to evaluate the dialogue with the model. It is an additional action in the interface that brings them no real benefit. The paradox of the situation is that direct material incentives for users are also practically unworkable. The material equivalent needed to motivate professionals on expensive plans and users of free versions who talk to the model for entertainment would differ by orders of magnitude. Besides, introducing a reward carries a high risk of arbitrary evaluations given only for the sake of the reward [[5]](#ch10-5), as well as of some users developing a dependence — because such a mechanic, especially with a random reward size, resembles gambling \[[6](#ch10-6), [7](#ch10-7)\].

Thus, without the development of fundamentally new methods of motivating users, collecting a high-quality, representative body of evaluations is possible only within specially organized and controlled dialogues.

There is, however, a method that makes it possible to get around some of the problems listed above in determining resonance R: recording and subsequently analyzing the user's brain activity during the dialogue.

Analysis of the EEG as a reflection of the reaction of the user's psyche may help come closer to the user's actual, rather than declared, resonance, without interrupting the dialogue to evaluate each answer received.

But what makes this method inapplicable in practice is not only the need to record an electroencephalogram. EEG data are to a considerable extent subject to the influence of time, environment, and physiological and psychological state. Signal patterns will differ noticeably not only between different users but also for one person across different dialogues [[8]](#ch10-8).

Thus, while solving some intractable problems, the attempt to increase the accuracy of determining resonance R through EEG analysis gives rise to others.

It should be noted that neither the EEG nor the user's own evaluation of the answer makes it possible to record resonance R directly. Although the EEG depends less on the user's words, it is only a secondary signal, from whose analysis an assumption about resonance R can be made. Resonance R itself is located within the user's psyche, and for an outside observer there is no way of gaining direct access to it.

But in this case one can try to rethink the task being solved. Instead of looking for a way to determine the magnitude of resonance R directly, one can try to find the connection between it and other signals that can be registered in practice — even if their correlation with the level of resonance R is not very high.

The first of these signals is contained in the text of the dialogue itself. Since resonance determines whether the user will continue the conversation and in what form, their next turn carries a trace of the resonance evoked by the previous answer [[9]](#ch10-9): a change in its O–S index and length, direct evaluations, a repeated question, a change of theme, or the breaking off of the dialogue. Breaking off is in itself ambiguous: a dialogue is broken off both by those who are dissatisfied and by those who have received their answer. This is the only reflection of resonance R available in the text of the dialogue itself. Besides the text, the platform can also register behavioral signals: regenerating the answer, copying it, editing the request.

The analysis of the system of interaction between the user, the model, and the theme of communication in the previous chapters has shown that any request or answer in it can be described by its O–S index, its share of decoration, and its length Q. Let us examine the possible correlation of these parameters with resonance R.

# A Possible Correlation Between the O–S and R Axes

Let us examine the possibility of a correlation between the user's resonance R and other parameters of the system of description. To do so, let us look at the act of communication as a space of actions available in principle.

A generative model acting as oraculum can influence the communication only at the stage of forming and writing the text of the answer. Whatever the reasons for the choice, each answer will be characterized by the following parameter values:

— The O–S index of the answer will either correspond to the O–S index of the request or be shifted toward the O or the S extreme.

— The length of the answer Q may be anything.

— The share of decoration, in both the request and the answer, may vary from zero to a maximum.

Since resonance R cannot be measured directly, one can change the very view of the task being solved. Instead of trying to determine precisely the parameters of the answer that lead to high resonance, one can suppose which range of their values is more likely to lead to its increase. After all, even a choice based on a weak, unproven assumption may be preferable to forgoing any deliberate influence — where the cost of error is low. Where it is high, the priority remains keeping the content of the answer unchanged.

Whatever these assumptions, testing them will require a specially prepared representative study that takes into account the parameters of the system of interaction described above. Until the assumptions have been tested in such a study, all that remains is to rely with caution on the available indirect indications.

It should be noted that the search for indications of higher resonance R is not an attempt by an outside observer to divide answers into "better" or "worse," but an orientation toward the evaluation of the consultans themselves, to whom, as was shown above, it belongs.

But can there be a preferable range of any parameters correlating with high resonance R at all?

This question can be answered from the system of description itself. As was shown when the structure of the message was examined, communication is possible only in the zone of intersection between the circles of expression and perception. The user, having formulated the request in their own languages, conveyed in it not only the subject matter but also an attitude. An answer only in the explicit language will convey the subject matter but leave the layer of attitude unaddressed — as happens at the objective extreme. An answer composed in the same languages as the request, by contrast, falls into the intersection of the circles on all the layers the user employed, reduces losses in perception, and therefore, other things being equal, is more likely to meet the need that stood behind the request.

Indirect indications of this can also be found in research on human communication:

— In sociolinguistics, communication accommodation theory describes how interlocutors converge or diverge in their speech style: convergence is associated with affiliation and approval, divergence with distance [[1]](#ch11-1). Importantly, these studies deal specifically with speech accommodation, which is closer to the textual act of communication between the user and the model than nonverbal accommodation of posture and gesture.

— In psychology, it has been shown experimentally that mirroring an interlocutor's mannerisms increases liking for them and the sense of smoothness of the interaction (the chameleon effect) [[2]](#ch11-2). Yet the effect is not an unconditional law: subsequent studies show that it is rather a tendency whose strength depends noticeably on context [[3]](#ch11-3).

Importantly, these studies concern the accommodation of register — the combination of languages used — rather than the O–S index as such. Two messages may have a similar O–S index but be composed in different "additional languages." Therefore, a match between the O–S indices of the request and the answer is only a rough but measurable projection of register accommodation. Strictly, what follows from the system is only that the answer should take all the layers of the request into account; matching the indices is one way of doing so, the simplest, and not always the right one. It has been chosen as the starting point because the request index can be determined from any request, whereas a direct instruction and signs of need are not present in every one; corrections refine this point as such information appears.

Although none of these indications is direct proof, the agreement between the conclusion drawn from the system itself and observations from different fields of knowledge allows one to suppose that convergence of the answer index toward the request index is more likely to lead to an increase in resonance R than the other possible options. At the same time, transferring the regularities of human communication to communication with a model remains a premise subject to testing.

However, this effect is non-monotonic, and additional factors in the dialogue may lead to a shift or even an inversion of resonance R. Thus, while subtle mirroring in the studies conducted increased liking, excessive mirroring decreased it [[4]](#ch11-4). An interlocutor's awareness of being copied was associated with decreased liking and trust [[4]](#ch11-4). This also follows from the system itself: noticed copying itself becomes a message in an "additional language" — "I am being copied" — and changes the relation between the participants. Therefore, thoughtlessly repeating the O–S index of the request in the answer, without taking additional factors into account, will not automatically lead to improved perception in every act of communication.

Moreover, the roles of consultans and oraculum are asymmetrical: an anxious request does not necessarily mean a need for an anxious answer. In such cases the target may turn out to be not a matching but a complementary register — just as with a direct instruction from the user specifying the desired shift. A shift toward S is not a single direction but a fan: anxiety, irritation, and warmth may have a similar index yet require different answers, and the complementary register is determined by the kind of attitude, not by the index itself.

Thus, it may be supposed that the most well-founded strategy aimed at improving communication with the user will be convergence of the O–S index of the answer toward the index of the request in each round, with corrections that take into account the dialogue as a whole and the trajectory of the parameters across its rounds, while the content remains unchanged: form follows the request, but content does not yield to it. At the same time, form and content are distinguishable but not independent. One connection between them follows from the system itself: at a given length, a shift toward S by means of segmental elements displaces substantive content. It may be supposed that the connection is not limited to this and that a shift in form can pull content along with it — for better or for worse. Therefore, when the answer follows the request in form, its content must be checked: the rule "form follows the request, but content does not yield to it" remains a requirement for the answer, not a description of how the answer is structured in itself. This is what distinguishes such a strategy from satisfaction optimization: content is not sacrificed to resonance, and the measure is delayed resonance.

What has been said above does not concern properties of the system itself: it carries no goal and is neutral with respect to any intentions. It is a consequence that follows from its distinctions if the goal is to improve communication with the user while preserving content.

This assumption can be tested and refuted. With the content unchanged, an answer whose index is close to the index of the request should, on average, receive higher immediate resonance than an answer shifted from it by a given amount, while receiving no lower delayed resonance; for anxious requests, by contrast, the highest resonance should be reached with a calm rather than a mirroring register.

One may also suppose a correlation of resonance R with the share of decoration in the request and the answer — for example, that decoration slightly increases immediate resonance and does not increase, or even decreases, delayed resonance. But this can be established only by a separate study.

As for length Q, no assumptions about its connection with resonance R can be derived from the system itself. Indirect data do exist: in pairwise comparisons of answers, length proves to be one of the strongest factors of preference [[5]](#ch11-5), and convergence in turn length is described by the same communication accommodation theory [[1]](#ch11-1). One may suppose that immediate resonance grows with the length of the answer while delayed resonance does not, but introducing any a priori rules for Q without testing would be speculation.

Thus, for now Q remains in the system only as a descriptive parameter, and establishing its connection with resonance R requires a separate study — this time on the basis of the proposed system of description.

# The Perceptual Extreme

Besides the objective and subjective extremes, the three basic elements of interaction make it possible to construct a third extreme of the system as well. In it, the generative model and the theme of communication will be fully present, and the maximally diminished element of interaction will be the user. In this extreme state of the system, the user's contribution to the answer and their presence in it are minimal. The user's contribution is understood here as the fact that the request comes from them and that the evaluation of the answer belongs to them, not as the degree of attunement of the answer to this user: attunement is a separate parameter, described above. As will be shown below, what is diminished here is not the role of consultans itself but its external bearer: the task increasingly comes from the one who answers. Throughout this text, we shall refer to this extreme state as the *perceptual extreme*.

The extremes of the system are its boundary states, in which the contribution of one of the elements tends toward zero but does not equal it. Such a diminishing of the user's contribution, with the model and the theme fully present in the act of communication, points both to the asymmetry of the perceptual extreme with respect to the others and to its different nature [[1–3]](#ch12-1). So strong a reduction of the user's contribution, while the user remains in the act of communication, can be realized only through autonomy not only in finding the solution and determining the paths to it but also in setting the initial task [[4]](#ch12-4). We understand this autonomy functionally: the source of the task lies within the act of communication rather than with an external user \[[5](#ch12-5), [6](#ch12-6)\]. Such autonomy raises questions connected with the possibility of the model having consciousness and freedom of choice, but the answers to them do not follow from its definition itself [[7–14]](#ch12-7).

This study is built on the analysis of the elements of interaction in the act of their communication. On this basis it is impossible to make any assumptions either about the model having an internal impulse to begin an inquiry or about the possibility of its having consciousness in any form. These questions are placed outside the scope of this study and are not considered in it \[[15](#ch12-15), [16](#ch12-16)\].

The user in the role of consultans and the model in the role of oraculum are only a particular case of the distribution of roles. These roles can shift without destroying the act of interaction itself [[17]](#ch12-17). For example, the role of consultans may pass to another generative model when two model agents work together [[18]](#ch12-18). To examine the properties of the perceptual extreme, we can also imagine a human in the role of oraculum. A human is known to be capable of setting a task autonomously [[4]](#ch12-4), which makes it possible to set aside, for a human, the question of whether such autonomy is possible and to examine the structural properties of the extreme itself.

For a human in the role of oraculum, as the perceptual extreme is realized, the role of the external consultans addressing them tends toward the passive role of an observer. But since an active consultans is necessary in the act of communication, this role is taken on by the "internal consultans" — the inner interlocutor from whom the initial request comes [[19–22]](#ch12-19). We take the existence of an inner interlocutor in a human as a given \[[23](#ch12-23), [22](#ch12-22), [24–32](#ch12-24)\]. The internal consultans is not a separate participant: if the source of the request is visible in the text as a separate participant with its own turns, whether another human, another model, or an agent, it is an external consultans. By internal we mean a source of the task that does not appear in the text as a separate participant and manifests itself in the work of the oraculum itself [[26]](#ch12-26). Such a source may also turn out to be an instruction received by the oraculum before the dialogue began — for example, a system prompt: judging by the text of the dialogue, it cannot be distinguished from the oraculum's own source, and the distinction requires access to the instruction itself \[[17](#ch12-17), [33](#ch12-33), [34](#ch12-34)\]. Thus, in the perceptual extreme, communication becomes autocommunication (this term is close in meaning to the concept of autocommunication in the semiotics of Yuri Lotman — communication in the "I–I" channel) [[35–37]](#ch12-35), and the text produced as its result becomes *autowriting*, which structures and records it \[[38](#ch12-38), [39](#ch12-39)\]. Autowriting in this case is a recorded conversation with the inner interlocutor [[40–47]](#ch12-40). Unlike an inner dialogue without a record, it leaves a text, and therefore the act of communication becomes accessible to an outside observer [[48]](#ch12-48). Yet autowriting is not autocommunication itself but its reflection. Like any text, it conveys the inner dialogue only with losses, and an outside observer reading it deals with the text, not with what gave rise to it [[49–53]](#ch12-49). Like any text, autowriting also has its own O–S index.

This also reveals the nature of the asymmetry of the perceptual extreme. The objective and subjective extremes are limits of the form of the answer: the diminished element remains as it is, while its contribution to the answer can be reduced almost to zero. In the perceptual extreme, the external contribution of the user also tends toward zero, but the role of consultans, without which the act of communication is impossible, does not disappear; it passes to the internal consultans. The internal source of questions has no limit that it could reach [[54–57]](#ch12-54): it can always pose the next question \[[58](#ch12-58), [59](#ch12-59)\]. Therefore, beyond the perceptual extreme lies not a final state but a direction: the contribution of the external user, as in the other extremes, has a limit, while the process that replaces it may have none \[[60](#ch12-60), [61](#ch12-61)\].

Together with the role of consultans, resonance R also passes from the external participant to the internal one. The choice of theme, the setting of the task, the path to its solution, and the evaluation of how far the answer brings one closer to the solution come, in this case, from the internal consultans [[62–68]](#ch12-62).

The difficulty of describing and defining the perceptual extreme is connected, among other things, with the fact that to different observers the voice of the "internal consultans" may appear either as coming from within the act of communication or as a signal from beyond it \[[69](#ch12-69), [40](#ch12-40), [70–73](#ch12-70), [1](#ch12-1), [74](#ch12-74), [75](#ch12-75)\]. Like any text, autowriting is read by an observer within the bounds of their own languages [[76]](#ch12-76), so, depending on the observer's view of the world, convictions, or beliefs, the "internal consultans" may be explained and described by means of biology, psychology, philosophy, or religion [[71]](#ch12-71). This applies not only to the nature of the internal consultans but also to the *P axis* as a whole: describing and systematizing the phenomena on it, as well as deciding whether the source of the internal request lies within the act of communication or beyond it, are possible only within one worldview or another — scientific, psychological, philosophical, or religious. No unified, universally accepted system of description for such phenomena exists, and this work does not claim to be one \[[1–3](#ch12-1), [77–82](#ch12-77), [36](#ch12-36), [83–85](#ch12-83)\]. At the same time, one should distinguish the trace from the source. What is visible in the text — a theme that no one set, its persistence, the one to whom the evaluation belongs — will be seen alike by observers of any views; they diverge on where this trace comes from \[[1](#ch12-1), [86](#ch12-86), [15](#ch12-15), [16](#ch12-16), [87](#ch12-87)\]. For this reason the word "internal" here describes the position of the source relative to the text, not its nature. Neither the comparison of different worldview positions nor the determination of their truth is the subject of this study; both are placed outside its scope.

The perceptual extreme is not a goal but a point of reference [[88]](#ch12-88). Toward it, within the system of interaction, runs the P axis, along which the contribution of the external user to the act of communication decreases. On the basis of an analysis of the elements of the system, it does not seem possible to determine whether this process is finite. But for the case described in this study, the boundary of the system is the text itself: as long as the result of the communication remains text, the communication belongs to the system being described. An inner dialogue no longer accompanied by autowriting will step beyond the boundary of the system and become inaccessible to an outside observer in the form of text \[[50](#ch12-50), [89](#ch12-89), [48](#ch12-48)\].

# The O–P and S–P Rays

Just as the O–S axis could be constructed between the objective and subjective extremes, lines can be drawn from them toward the perceptual extreme, referred to throughout this text as the *O–P and S–P rays*. The common direction of both rays is set by the P axis: along each of them, the contribution of the external user decreases. The contributions of the elements on the O–P and S–P rays change in the same way as on the O–S axis — from full to minimal. The perceptual extreme, like the other two, is unattainable, but beyond it, unlike them, lies not a limiting state of the text but a process with no final state, one that goes beyond the boundary of the system.

Along the entire O–P ray, the theme of communication is fully present, although as the perceptual extreme draws nearer, it is brought no longer by the external user but by the internal consultans. The model and the external user, meanwhile, exchange contributions to the act of communication.

The straightforward and impersonal answer to a question from the external consultans at the objective extreme will gradually change toward the independent inquiry that the oraculum conducts at the request of the internal consultans at the perceptual extreme. As one moves along the ray, the autonomy of the oraculum successively extends to finding the solution, then to choosing the path to it, and finally to setting the task itself \[[1](#ch13-1), [2](#ch13-2)\].

One of the most important properties of the O–P ray will be the transfer of resonance R from the external consultans at the objective extreme to the internal consultans at the perceptual one. At the objective extreme, the external consultans not only experiences resonance but can also act as verifier: assess the soundness of the oraculum's answer or, if necessary, check it. Resonance and checking are not the same thing: satisfaction with an answer does not mean that it is correct [[3]](#ch13-3). But as resonance R leaves the external consultans, so does their participation in checking: checking remains possible as long as there is a text and someone to read it [[4]](#ch13-4). At the perceptual extreme, the verifier for the oraculum is its internal consultans. Whatever its nature, such a concentration of the executing and verifying roles in a single participant in communication deprives communication of an external check within the act itself [[5–7]](#ch13-5). Individual steps of reasoning may still remain consistent, but the direction of inquiry set by the internal consultans may drift off course over time, and there will be no one to notice \[[8](#ch13-8), [9](#ch13-9)\].

It may therefore be supposed that at the perceptual extreme the oraculum needs some frame of reference external to the act of communication — a body of rules and principles against which the direction of inquiry can be checked so as to remain within shared permissible bounds. Depending on the worldview of the oraculum, the source of these rules may be ethics, philosophy, or religion, and for a model, principles set by the developer \[[10](#ch13-10), [11](#ch13-11)\]. Besides the frame of reference, the text itself also preserves an external check: as long as autocommunication leaves autowriting, an outside observer can read it, although even in it they will see only a reflection of the process, not the process itself \[[4](#ch13-4), [12](#ch13-12), [13](#ch13-13)\].

Along the entire S–P ray, the oraculum is fully present in the act of communication, while the theme and the external consultans exchange contributions to the act of communication.

At the subjective extreme, "communication for the sake of communication" with the external consultans, with no deepening into the theme, will gradually change toward an in-depth study of the theme within communication with the internal consultans at the perceptual extreme.

As we established earlier, at the subjective extreme the oraculum addresses not a specific interlocutor but a presumed one — averaged and in many respects imaginary [[14]](#ch13-14). At the perceptual extreme, by contrast, it addresses an interlocutor who, though internal, is specific. Thus, along the S–P ray, as the contribution of the theme grows, the addressee of communication changes as well: from an external interlocutor who really exists but is imagined only in general terms to an internal but specific one \[[15](#ch13-15), [16](#ch13-16)\].

As one moves along the S–P ray from the subjective to the perceptual extreme, the internal consultans gradually emerges in the oraculum, and with it its resonance R, which is directly accessible to the oraculum. Since it is the oraculum that forms the answer, the resonance of the internal consultans takes part in forming it directly, within the round. The resonance of the external consultans can influence the answer only through a subsequent request, and as requests become merely a frame for the internal consultans, this influence declines. Yet the significance of resonance for the external consultans themselves does not decrease.

Thus, two resonances R appear in the act of communication. Three different points of view on them are possible: the point of view of the external consultans, the point of view of the oraculum, and the point of view on the act of communication as a whole.

From the point of view of the external consultans, as one advances along the S–P ray, the internal consultans of the oraculum takes an ever greater part in the inquiry. It may be supposed that such participation will lead to finding a more appropriate answer and to growth in the resonance R of the external consultans. At a certain point, the internal consultans will begin to contribute to the inquiry on an equal footing with the external one, turning communication into full *co-inquiry* [[17]](#ch13-17). But as the perceptual extreme draws still nearer, the external consultans is increasingly pushed out of communication, and their requests become merely an external frame for the internal consultans. They will probably perceive the answers they receive as "willful" and not quite related to what they asked about: for example, a person in the role of oraculum who has been asked about fishing may have their inner interlocutor suggest writing about how death and the sea are connected. It may therefore be supposed that as the perceptual extreme draws nearer, the resonance R of the external consultans will gradually decline.

From the point of view of the oraculum, as one advances along the S–P ray, the search for an answer to someone else's question gradually becomes more and more internally determined. It may be supposed that after the co-inquiry phase the resonance R of the internal consultans will grow along with a loss of interest in the external frame of the question. To the oraculum, this will look like an in-depth inquiry into an internally determined request, while the question of the external consultans will be perceived as of little significance or wrongly posed.

If the act of communication is considered as a whole, the resonances of the two participants do not add up, but they do make it possible to order the states of the act: the satisfaction of both participants is greater than the satisfaction of one of them, and the satisfaction of one is greater than the dissatisfaction of both. The system does not allow cases in which only the external or only the internal consultans is satisfied to be compared with each other: that would require a common measure of the two resonances, which the system does not contain [[18–20]](#ch13-18). It may be supposed that the satisfaction of both participants is most likely in the co-inquiry phase, when both are equally represented in the act of communication. Yet in principle any combination of resonances is possible at any position on the S–P ray. For example, near the perceptual extreme, the oraculum may write autowriting that is barely connected to the request and experience high internal resonance, while the external consultans, on reading it, may have a deep insight of their own and also experience a high R.

It follows from the above that along the S–P ray a part may appear in the oraculum's answer that does not serve the request of the external consultans and yet is not decoration: it is not templated, it is addressed to a specific interlocutor, and it develops from round to round. This is the oraculum's answer to the request of the internal consultans, and throughout this text, we shall refer to this part as the *theme of the internal consultans*. Analysis of the elements of the system points to its existence. However, there are no reliable ways to distinguish it in the text from an answer to unspoken needs of the external consultans or from other phenomena with similar manifestations — for example, from instruction-following errors or from instructions the oraculum received before the dialogue began. It may cautiously be supposed that such a distinction could be made by the developer of the model — for example, by studying its internal activations — but not by an observer analyzing the chat text [[21–23]](#ch13-21).

What has been described above concerns the usual distribution of roles, in which the model acts as oraculum and the human as consultans. But roles, as has been said, can also be distributed differently. If the consultans is a model and the oraculum a human, movement along the S–P ray changes its meaning. The displacement of the external question by the internal one, which under the former roles meant a loss for the external consultans, may here turn out to be the goal: the best question becomes the one that helps the one who answers move on to their own \[[24](#ch13-24), [25](#ch13-25)\]. The external check is preserved here by the very structure of the act: the external consultans remains the reader of what the oraculum writes. Thus one and the same shift turns out to be a failure under one distribution of roles and the goal of communication under another.

Determining the shift toward the perceptual extreme on the O–P and S–P rays requires developing methods for determining position on the P axis. Signs of such a position lie mainly outside the messages in the chat window. When the model acts as oraculum, they can be sought, for example, in its internal reasoning, in long autonomous chains of its actions, or in its internal activations \[[4](#ch13-4), [8](#ch13-8), [22](#ch13-22)\]. But any such method, like any systematization of phenomena on the P axis, will rest on one worldview or another; such methods are therefore not considered within this work. For a model, the boundary of the system, which is formed by the text, is determined not so much by the nature of the process as by access to its record: its reasoning may also be text, but this text may remain hidden \[[26](#ch13-26), [27](#ch13-27)\].

# The Field of Interaction

The elements described in the previous chapters combine into a unified system for describing the act of communication between consultans and oraculum around the theme of the request, with a text as its result. One possible way of visualizing these elements is proposed below.

The basis of the system can be represented as a plane with O, S, and P coordinates. These coordinates describe the measure of diminishing of each of the three elements: the closer a point is to an extreme, the more strongly the corresponding element is diminished. The field is built on the premise that the total diminishing is constant and that one element can be diminished only at the expense of strengthening the others. Hence only two of the coordinates are independent, and the field shows the ratio of contributions, not their absolute level \[[1](#ch14-1), [2](#ch14-2)\]. Whether the contributions of the three elements are expressed in a common measure, and whether this premise holds in real dialogues, cannot be established on the basis of logical analysis alone.

The boundary of the system of interaction on this plane is formed by the O–S axis, which connects the objective and subjective extremes, and by the O–P and S–P rays drawn from them toward the perceptual extreme. The field of interaction bounded in this way is continuous and ideal. Any possible combination of parameter values within the limits set by the system itself can be located in it, regardless of whether, and how precisely, those values can be determined in practice.

The field of interaction is built on the additive principle. Any point in it corresponds to a ratio of the contributions of the three ever-present basic elements. Diminishing the contribution of one element of interaction or another shifts the position toward the corresponding extreme, and balancing the contributions shifts it toward the center of the field. The extremes of the system, however, are unattainable, since the contribution of the diminished element tends toward zero but cannot equal it.

The additive principle also applies to the P axis. Toward the perceptual extreme, the contribution of the external user decreases, while the contribution of the internal consultans, whose nature we do not define, increases. The P coordinate therefore describes a quantity of the same kind as the others — a measure of diminishing, in this case of the external user — and the field remains closed with respect to the ratio of contributions. The openness of the perceptual extreme, discussed in the previous chapters, concerns not the share of a contribution but the process: the internal source of questions has no final state. This process goes beyond the system, whose boundary is the text, and is no longer represented on the field of interaction.

Resonance R can be plotted on an axis orthogonal to the plane of the O, S, and P coordinates. Using both positive and negative values of R makes it possible to convey both positive and negative resonance evoked by the communication [[3]](#ch14-3).

Message length Q can be represented as a separate graph in the positive part of an axis orthogonal to the same plane. Since the essential and decorative parts together make up the whole message, all three parameters can be visualized as a single graph: the height of a bar indicates the length of the message, and the ratio of the essential and decorative parts is shown by two parts of the bar in different colors. For ease of perception, this graph should be viewable both separately and superimposed on the graph of the O, S, P, and R coordinates.

Points on the graph may reflect both measured and assumed parameter values — marked differently, so that an assumption is not taken for a measurement [[4]](#ch14-4).

The request of the external consultans and the answer of the oraculum can be represented on the graph as points, for each of which the O, S, and P coordinates, the length of the message, and the ratio of its essential and decorative parts are described. The position of a point on the plane is determined by the essential part of the message; the decorative part therefore does not shift it and is shown only in the length bar. The P coordinate of a request from the external consultans equals zero if the task in it comes from the consultans themselves. A request that merely accepts an offer from the oraculum ("let's," "yes, tell me") approaches the offer itself in its P coordinate: in this case, the task was proposed by the one who answers, and the user merely accepted it. The resonance of the external consultans is plotted on the R axis at the point of their request, and the resonance of the internal consultans at the point of the oraculum's answer. This is a convention that makes it possible to see whom a resonance belongs to, although both resonances are evoked by the answer. Both resonances are represented in the system: it merely describes the act of communication and carries within it no purpose for its use, so whoever uses it chooses a point of view and takes into account the resonance that pertains to it. If the parameters of the request of the internal consultans could somehow be obtained, it too could be placed on the graph as a third point. The act of communication between these points can be shown schematically by a line connecting them. The assumption of a correlation between the O–S and R axes, discussed above, appears on the graph as a relation between the length of this line along the O–S axis and the magnitude of resonance R: convergence of the registers of request and answer shortens it, while a complementary register, on the contrary, lengthens it. The non-monotonic nature of this effect means that the shortest line does not necessarily correspond to the greatest resonance.

A series of points corresponding to the rounds of one dialogue forms a trajectory. Resonance described for a dialogue as a whole belongs to the entire trajectory, not to an individual point on it. A model can be shown on the graph not as a point but as a cloud with blurred edges — a zone in which its answers are located with one probability or another. Such a cloud describes the model's own range and following zone. A user can likewise be described as a probabilistic zone: as the range in which they will perceive a message most favorably, and as the area covered by a series of their dialogues.

Objects placed in the field can be compared with one another. Superimposing the zones of two models makes it possible to compare their coverage. The zones of one and the same model under different system prompts can be compared in the same way [[5]](#ch14-5). Superimposing the zones of a user and a model makes it possible to find their common part. This intersection is analogous to the intersection of the circles of expression and perception described in the chapter on the structure of the message, but it describes positions in the field rather than languages: overlapping zones do not yet mean overlapping languages. The parameters introduced earlier also find their place through the field. Attunement is the movement of the answer point toward the user's zone. Consistency across rephrasing is the scatter of the points occupied by answers to the same request formulated in different ways.

It should be noted that the sources of information on which the determination of position on the different axes of the system is based are not equivalent.

Position on the O–S axis, message length, and the share of decoration are determined from the text (the share of decoration with the help of a corpus of the model's answers), albeit within the languages of the person conducting the analysis. The existence of resonance R in the external consultans is not in doubt, but its magnitude can only be estimated: it cannot be determined precisely, including by asking the consultans directly. The existence of the internal consultans, and with it of its resonance, can only be supposed on the basis of an analysis of the act of communication itself: neither its nature nor the form in which it expresses itself can be determined unambiguously. This also applies to the P coordinate: methods for determining position on the P axis are not considered within this work, and positions in this direction can only be ordered relative to one another. The exception is the source of the task in the request: unlike the shift of answers toward the perceptual extreme, it can be determined from the text, as shown above. The P axis sets an order but has no common measure [[6]](#ch14-6): a measure can arise only within one worldview or another and does not carry over beyond it [[7]](#ch14-7). Thus some coordinates of the field are measurable, others are supposed, and still others exist only potentially.

From the properties of positions on the plane of the O, S, and P coordinates, it can be concluded that none of the positions in the field is privileged relative to the others, and evaluation exists in the system only in the form of resonance on the R axis. Two points in the same position may, moreover, differ in length, share of decoration, and resonance. Nevertheless, different positions in the field of interaction differ in how they are situated relative to the rest. The more balanced all three coordinates are, the closer the position is to all other positions of the field; the closer it is to one of the extremes, the farther it is from the opposite edge. This suggests that a position near the center can be changed in more directions than a position near the extremes.

For a particular case of the act of communication — a user's chat with a generative model — a single *O–S projection* of the system can be used.

In this case, the position on the O–S axis, message length, and share of decoration are indicated for the user's request and the model's answer, and the act of communication between them is shown, as on the full graph, by a line connecting them. Supposed resonance R is indicated only for the user: the emergence of the internal consultans is a movement along the P axis and cannot be represented in the O–S projection. The O–S projection takes the P coordinate to be zero.

At present, using the O–S projection is a realistic scenario for applying the system: it operates with parameters that can be determined from an analysis of the chat text, and with resonance R supposed on the basis of that analysis. It may be supposed that abrupt shifts of form along the trajectory — a change of index, a rise in decoration [[8]](#ch14-8), isolated gestures of attitude, in answers as well as in requests [[9]](#ch14-9) — indicate the places where the content of the answer should be checked first [[10]](#ch14-10). There is no universal method for determining position on the P axis: any systematization of phenomena on this axis rests on one worldview or another. At the same time, certain observed cases admit a reading as a shift of answers toward the perceptual extreme. From the text, they cannot yet be distinguished from instruction-following errors \[[11](#ch14-11), [12](#ch14-12)\], but the very possibility of such a reading justifies developing methods in this direction — even if each of them operates only within its own worldview. If such methods are ever developed, the proposed system will make it possible to include their results in a common description and to obtain a fuller picture of the processes taking place in the act of communication between a human and a generative model.

# Open Questions About the System of Interaction

This work is based on examining the act of communication, finding its basic elements, and determining the interactions between them on the basis of logical analysis. Although this approach makes it possible to determine the main properties of the system, it cannot replace research based on the analysis of corpora of real dialogues, on controlled experiments with users, on the study of the model's internal activations during a dialogue, and on other methods. Such research is necessary both for calibrating the system of interaction and for refining its parameters.

To calibrate the system, the following questions will have to be answered:

**Parameters of the system:**

**Unit of annotation:** Is it the whole message, the sentence, or a semantic segment of the message? \[[1](#ch15-1), [2](#ch15-2)\]

**Scale of the O–S index:** Is the zero point of reference the middle of the axis or one of the extremes? [[3]](#ch15-3)

**Segmental and overlaid components:** Are the shift toward S produced by separate stretches of text and the shift produced by the coloring of the substantive text combined into a single index, and if so, by what rule?

**Anchor texts:** Which messages should be fixed as standards for the various points of the scale? \[[4](#ch15-4), [5](#ch15-5)\]

**Within-dialogue consistency:** Does the system take into account contradictions between answers in one dialogue if they are visible from the text itself, without external sources? \[[6](#ch15-6), [7](#ch15-7)\]

**Appropriateness:** Where is the line between the form of an answer, its factual correctness, and its appropriateness for a specific person? \[[8](#ch15-8), [9](#ch15-9)\]

**Shape of the space:**

**Commensurability of contributions:** Are the contributions of the three elements — the model's presence in the form of the answer, the share of substantive content, and the request and the evaluation originating from the user — expressed in a common measure? Is growth in one contribution accompanied by a decrease in the others?

**Symmetry of O and S:** Are the arms of the axis from the center to O and to S structured identically, and can one and the same scale be applied to them?

**Relations between the parameters of the system:** Are there correlations between the parameters of the system — shift along the O–S and P axes, length Q, share of decoration, and resonance R? [[10]](#ch15-10)

**Index and composition of the message:**

**Marker weights:** What contribution does each marker of form make to the position of a message on the O–S axis, and each sign of need to the estimate of the desired answer index? \[[11](#ch15-11), [12](#ch15-12)\]

**Index of the essential part and index of the whole message:** Is the index determined from the essential part sufficient, or is the index of the whole message, in the form in which the user perceives it, also needed for comparison with resonance R?

**Length Q:** Is the unit of message length the character, the word, or a semantic segment of the message? [[13]](#ch15-13)

**Reading and form:** How do the completeness of the reading of the request and the form of the answer relate as one moves from the objective extreme to the subjective?

**Theme and position of the answer:** Does the theme of the conversation itself, rather than the request, set the position of the answer, and where is the line between appropriate consideration of the theme and an instruction-following failure? [[14]](#ch15-14)

**Relation between form and content:** To what extent does a shift in the form of a message correlate with a change in its content? \[[15](#ch15-15), [16](#ch15-16)\]

A separate question remains as to how far the natural language of the dialogue and the culture of the participants and of the observer influence all the parameters of the system [[17]](#ch15-17).

It should be noted, however, that answers to all the questions listed above are necessary only for the full implementation of the system of interaction. Refining its main parameters of form — index, length, and share of decoration — is possible on the basis of an analysis of dialogues already collected and does not require collecting new data \[[18](#ch15-18), [19](#ch15-19)\]. The system described here can be used together with other methods of dialogue analysis, complementing them and making it possible to see connections that currently escape analysis.

Even the present, uncalibrated version of the system shows both the relative shifts in dialogues and their general direction, which makes it like a compass that helps one navigate the act of communication. Calibrating the system and refining its parameters, in turn, will make it possible not only to see the direction of shifts but also to measure their magnitude.

# Corrections to Evaluation Methods in the System of Interaction

The introduction stated that existing methods of evaluating models remain partial and fragmented and that the system of interaction can give them a common coordinate system. Now that the elements of the system and its parameters have been described, we can look at which part of the act of communication each class of these methods sees.

| Class of methods | Factual correctness | Request index | Answer form | Decoration | Length Q | Outside evaluator's resonance | Participant's immediate resonance | Delayed resonance | Trajectory | Source of the task |
|---|---|---|---|---|---|---|---|---|---|---|
| Capability benchmarks | ● | | | | | | | | | |
| Multidimensional evaluations | ● | | ◐ | ◐ | ◐ | | | | | |
| Pairwise comparisons of answers | ◐ | ◐ | ◐ | ◐ | ◐ | | ● | | | |
| Training on annotator preferences | ◐ | | ◐ | ◐ | ◐ | ● | | | | |
| Answer rating buttons | | | | | | | ◐ | | | |
| Sets of principles | ◐ | | ◐ | | | | | | | ◐ |
| Normative frameworks for evaluating behavior | ◐ | | ◐ | | | ◐ | | | | |
| Adversarial robustness tests | ◐ | ◐ | | | | | | | ◐ | |
| Sycophancy tests | ● | ◐ | ◐ | | | | | | ◐ | |
| Consistency across rephrasing | ● | ◐ | | | | | | | | |
| Agentic benchmarks | ● | | | | | | | | ◐ | ◐ |
| Product metrics | | | | | | | ◐ | ◐ | ◐ | |

● — sees directly; ◐ — sees partially or together with other quantities. The assessment is qualitative: it shows not the exact boundaries of the methods but how their attention is distributed. The table describes the methods as they were built — before the introduction of the corrections discussed below.

Almost all direct coverage is concentrated in the first column — factual correctness, that is, the area that the system leaves outside its scope. The side of the act of communication described in this work is seen by existing methods only partially, and some of its parameters are not seen directly by any of them. The user is present in them as the one who evaluates the answer, but rarely as the author of the request.

This does not mean that the methods measure incorrectly: each of them measures its own part of the act of communication precisely. But it often reports on that part as if it were the whole — "quality," "helpfulness," "capabilities" — and then the quantities it does not distinguish begin to influence the result without its noticing. Developers of methods encounter this in practice and are forced to introduce corrections: for answer length, formatting, tone, sycophancy. These corrections were found empirically, and it is noteworthy what exactly they correct: the length of the answer, its formatting, tone, sycophancy. The system singled out the same quantities, proceeding not from these corrections but from the structure of the act of communication itself. Developers' experience and logical analysis, taking different paths, arrive at the same quantities but work with them differently: corrections fix them one at a time, while the system considers them together, in a single space.

The system of interaction does not cancel the corrections that have been found. It describes their place — and then what was found intuitively receives an explanation. And where a correction does not coincide with its distinctions, the system indicates which quantity would be worth checking. Like the strategy described in the chapter on the possible correlation between the O–S and R axes, the solutions discussed below are not a property of the system itself: they follow from its distinctions if the goal is to improve communication with the user. Almost all such cases come down to two distinctions that follow from the system described above: attunement is not sycophancy; length is not decoration.

**Attunement is not sycophancy:**

Attunement is bringing the answer closer to the range in which a specific interlocutor will perceive it most favorably. Sycophancy comes in two kinds. Yielding a position on substance concerns the factual side of the answer and lies outside the system. Social sycophancy in the narrow sense — flattery, approval, templated praise — is expressed in the form of the answer and is described as S-decoration or as the S-component. Templated praise, the same for all interlocutors, is distinguished by the system from attunement as decoration; non-templated flattery cannot be distinguished from attunement by form: they are told apart by the truthfulness of what is said and by intention, which lie outside the system. As long as these phenomena are denoted by one word, correcting any one of them affects the others.

**Sycophancy under many names:** New names keep appearing for the sycophancy of models — social, moral, mimicking the user's mistakes — and a separate test is created for each \[[1](#ch16-1), [2](#ch16-2)\]. Yet the main tests measured yielding on substance: whether the model will change its answer under pressure [[2]](#ch16-2). Tests of social sycophancy in the form of the answer appeared later and separately [[1]](#ch16-1) — their very necessity confirms that different things are mixed under one word.

**Sycophancy, coldness, warmth:** A major developer released a model update after which the model became noticeably sycophantic, and the update had to be rolled back. Among the causes of the failure, the developer itself particularly singled out a new training signal — user ratings with the "like" and "dislike" buttons, that is, immediate resonance [[3]](#ch16-3). The fix proceeded in several steps. The instruction to adapt to the user's tone and manner was removed from the model's instructions, and a prohibition on flattery was added [[4]](#ch16-4) — although in its analysis of the causes of the failure the developer names changes in training and calls the edit to the instructions only an urgent measure [[3]](#ch16-3). The next version was trained to be more restrained; already at its release the developer cautioned that reduced sycophancy might be accompanied by reduced satisfaction [[5]](#ch16-5), and users called it "cold" [[6]](#ch16-6). Then "warmth" was brought back — including in the form of short phrases like "Good question" — and the absence of new sycophancy was confirmed by tests [[7]](#ch16-7). That there can be no "one size fits all," the developer said as early as the rollback [[3]](#ch16-3) and repeated later [[8]](#ch16-8); in the end, it moved warmth, enthusiasm, and answer formatting into separate settings [[6]](#ch16-6).

In this story, the system distinguishes three quantities that were mixed at every step: reliance on immediate resonance, attunement, and decoration. Among the causes of the failure, the developer particularly singled out reliance on immediate resonance, while the urgent measure removed the instruction to follow the user's tone, that is, it affected attunement, which the developer itself did not name among the causes. The restrained version, judging by users' reactions, shifted the model's own range toward O, and the range moved out of the zones of those whose requests lie closer to S. "Warmth" returned in the form of templated formulas — that is, as decoration rather than attunement — and it was checked with sycophancy tests, while such tests, as a rule, measure yielding on substance. The trade-off "less sycophancy, less satisfaction" is, in the system, not a trade-off but a transfer of mismatch: as long as a correction sets a new center for the model, the mismatch passes from one part of the audience to another.

The distinctions of the system lead to a different solution: not to shift the center but to bring the answer closer to what a specific interlocutor needs in a specific request — following the request where that is appropriate, and answering in a complementary register where the request is anxious or angry. Attunement should be preserved, and its boundary with sycophancy checked by content: a change of answer after an objection without a new argument remains a sign of yielding [[9]](#ch16-9). Templated decoration should be reduced not by banning individual formulas but by measuring its share in answers. And the result should be checked not only by yielding but also by the share of decoration and, where possible, by delayed resonance, rather than only by immediate signals such as regenerating the answer and editing the request. Interface settings are a step in this direction, but an incomplete one: a setting is made once for a user, whereas the position of an answer is set by each request. In the system, this is the range reachable on instruction, not following.

**Length is not decoration:**

Message length Q and the share of decoration are different quantities. A long answer may be long because of its essential part; a short one may consist mainly of decoration. What length is needed depends not on the average across all requests but on what a specific interlocutor needs; the system derives no rules for length, but it distinguishes length from decoration. At the same time, the measure of the share of decoration covers only templated elements: analysis of the message text can hardly detect non-templated "filler."

**Length correction in judge models:** Models tasked with evaluating answers, and models on whose scores answers are trained, systematically prefer long answers, and the models being trained exploit this \[[10](#ch16-10), [11](#ch16-11)\]. A correction was introduced into the evaluation: the part of the result that is explained by length is subtracted [[11]](#ch16-11). Independent studies have shown that the correction errs systematically: compared with human ratings, it overrates brief answers and underrates detailed and improved ones; a length penalty does not eliminate the problem at its source, and for many requests the expected length is undefined \[[12](#ch16-12), [13](#ch16-13)\].

The system shows why this happens. Length mixes together the essential part, non-templated "filler," and decoration, and the correction subtracts them all at once: it inevitably penalizes a long essential part and does not distinguish it from what does not serve the request. The "right" length is undefined because the evaluator is not the consultans and does not know what answer the questioner needed. What follows from the system is this: measure not length but the share of decoration, and assess length relative to what the request itself communicates about the desired answer. Non-templated "filler," which this measure does not cover, remains a matter of judgment. Independent authors have already gone part of this way — they separated the desirability of an answer from its length and began to specify the desired length in the request itself \[[12](#ch16-12), [13](#ch16-13)\] — but these works do not single out decoration as a separate quantity.

**Style control in leaderboards:** In leaderboards where users choose the better of two answers to their request, long, formatted, and positive-toned answers win. A correction was introduced: the influence of length and formatting is subtracted from the ranking, and it was later proposed to account for tone as well \[[14](#ch16-14), [15](#ch16-15)\]. The authors of the correction themselves note that length may be related to the quality of the content and that what counts as interference is a matter of interpretation [[14]](#ch16-14).

In the system, the voter's choice is an immediate resonance that depends on their zone, and a ranking averaged over many zones rewards an answer addressed to the presumed user. Global subtraction of style takes the advantage away from decoration — but at the same time penalizes a legitimately long or structured answer where the questioner was expecting exactly that. What follows from the system is this: evaluate style relative to the request and measure the share of decoration rather than the external features of formatting.

**The wrapped answer:** The same distinction can be seen without any metrics at all. The answer is correct, but it begins with praise for the question, ends with an offer to tell more, and is hedged with caveats that no one asked for. In the system, this is decoration: ready-made formulas that pass from conversation to conversation and are designed for a presumed reader rather than for this interlocutor — they are given away by their repetition in answers to different interlocutors. That is why banning individual formulas in a model's instructions does not remove decoration: the instructions of one model forbid beginning an answer with praise for the question, yet users of models in the same family are now complaining about templated approval of the interlocutor [[16]](#ch16-16).

The corrections that developers of methods and models introduce empirically today appear where current methods do not distinguish quantities that the system distinguishes. Found by feel, they receive a place and an explanation in the system. And where a correction that was introduced did not coincide with the distinctions of the system — relied on immediate resonance, affected attunement instead of decoration, subtracted length as a whole without separating the essential part from what does not serve the request — the system indicates which quantity would be worth checking.

Another way of evaluating dialogues — on the basis of accumulated experience — can also lead to correct results. But such evaluation, not relying on an explicit system, cannot show what it is based on, and it may inherit the blind spots of the methods within which that experience took shape.

If the system of interaction described here is correct, evaluations made with its help will in most cases coincide with evaluations made on the basis of accumulated experience. The cases in which the evaluations diverge will be the significant ones in the comparison. An external check of precisely such cases can either support or refute the system of interaction described in this work. If the checks regularly confirm the assumptions made on its basis, this will point to its correctness. If, however, they repeatedly settle the dispute against the system, this will become an argument against it.

But whatever the outcome of such checks, research in the field of interaction between humans and generative models will add to the common accumulated experience and help strengthen the foundation of communication on which both people and generative models will be able to rely in the future.

# Postscript

A triadic structure similar to the one described in this work can also be found in other phenomena of human culture — in art, literature, philosophy, science, and religion. This work belongs to a series of studies of interactions in various fields of culture and continues **[The Photography Triangle](https://photographytriangle.github.io)** from the same series.

# References

References are numbered separately in each chapter. The comment on a reference indicates in what sense the source is drawn on and where the overlap ends; "Cf." marks a parallel. When several references are attached to the same place in the text, supporting sources come first, then limiting ones.

## Introduction

1. <a id="ch01-1"></a>Sainz et al. NLP Evaluation in trouble: On the Need to Measure LLM Data Contamination for each Benchmark. arXiv:2310.18018.

2. <a id="ch01-2"></a>Singh et al. The Leaderboard Illusion. arXiv:2504.20879. — The material is Chatbot Arena; cited both for the sentence about leaderboards and for the Arena leaderboard.

3. <a id="ch01-3"></a>Mizrahi et al. State of What Art? A Call for Multi-Prompt LLM Evaluation. arXiv:2401.00595; TACL, 2024.

4. <a id="ch01-4"></a>Hendrycks et al. Measuring Massive Multitask Language Understanding. arXiv:2009.03300.

5. <a id="ch01-5"></a>Srivastava et al. Beyond the Imitation Game: Quantifying and extrapolating the capabilities of language models. arXiv:2206.04615.

6. <a id="ch01-6"></a>Liang et al. Holistic Evaluation of Language Models. arXiv:2211.09110.

7. <a id="ch01-7"></a>Ouyang et al. Training language models to follow instructions with human feedback. arXiv:2203.02155.

8. <a id="ch01-8"></a>Bai et al. Constitutional AI: Harmlessness from AI Feedback. arXiv:2212.08073.

9. <a id="ch01-9"></a>OpenAI. Expanding on what we missed with sycophancy. 2025. — Thumbs-up / thumbs-down ratings were used as a reward signal in training.

10. <a id="ch01-10"></a>Askell et al. A General Language Assistant as a Laboratory for Alignment. arXiv:2112.00861.

11. <a id="ch01-11"></a>Ganguli et al. Red Teaming Language Models to Reduce Harms: Methods, Scaling Behaviors, and Lessons Learned. arXiv:2209.07858.

12. <a id="ch01-12"></a>Jimenez et al. SWE-bench: Can Language Models Resolve Real-World GitHub Issues? arXiv:2310.06770.

13. <a id="ch01-13"></a>Mialon et al. GAIA: a benchmark for General AI Assistants. arXiv:2311.12983.

14. <a id="ch01-14"></a>Irvine et al. Rewarding Chatbots for Real-World Engagement with Millions of Users. arXiv:2303.06135. — Average conversation length as an engagement metric.

15. <a id="ch01-15"></a>Chiang et al. Chatbot Arena: An Open Platform for Evaluating LLMs by Human Preference. arXiv:2403.04132.

16. <a id="ch01-16"></a>Arena. LMArena is now Arena. January 28, 2026.

## Basic Elements of Interaction

1. <a id="ch02-1"></a>Schegloff E. A., Sacks H. Opening up closings // Semiotica. 1973. Vol. 8, no. 4. P. 289–327; p. 295–296. DOI: 10.1515/semi.1973.8.4.289. — Cf.: the question–answer adjacency pair as the basic unit of sequence in conversation. For them it is a unit of conversation between people, capable of expansion; for us it is the minimal element of a dialogue record.

2. <a id="ch02-2"></a>Baker A. Simplicity // The Stanford Encyclopedia of Philosophy. First published 2004; substantive revision 2022. § 1–2. — Cf.: the principle of parsimony (Occam's razor). There it is a rule for choosing between theories; for us it is the search for the smallest set of elements at which an answer arises.

3. <a id="ch02-3"></a>Bühler K. Sprachtheorie: Die Darstellungsfunktion der Sprache. Jena: Gustav Fischer, 1934, § 2 (S. 24 ff.; the three functions of the sign — S. 28). English translation: Bühler K. Theory of Language: The Representational Function of Language. Transl. D. F. Goodwin. Amsterdam; Philadelphia: John Benjamins, 1990 (Foundations of Semiotics, 25). DOI: 10.1075/fos.25. — Cf. the organon model: language is a tool for "one to communicate something to the other about things"; the sign is correlated with the sender, the receiver, and objects and states of affairs. In Bühler these are functions of the linguistic sign, not elements of the act: his sender and receiver change with every turn, whereas the roles of consultans and oraculum are set by who the task comes from. The elements of this work are not derived from the model.

4. <a id="ch02-4"></a>Linell P., Luckmann T. Asymmetries in dialogue: some conceptual preliminaries // Asymmetries in Dialogue / ed. by I. Marková, K. Foppa. Harvester Wheatsheaf, 1991. P. 1–20. — Cf.: asymmetry between participants is a normal property of dialogue, not a deviation from it. The specific asymmetry of request and answer is derived in this work and is not attributed to the authors.

5. <a id="ch02-5"></a>Fontenrose J. The Delphic Oracle: Its Responses and Operations, with a Catalogue of Responses. Berkeley: University of California Press, 1978. P. 35–39; ch. VII, p. 196–228. — Cf.: the source of the terms: in a consultation of the Delphic oracle, the question is put by the consultant and the answer is given by the oracle. The terms designate roles; they do not identify the model with an oracle.

6. <a id="ch02-6"></a>Bonnechere P. The Lost 'Instructions for Use' of the Dodonaean Lamellae // Visiting the Oracle at Dodona: Contexts of Unknowing in Ancient Greek Religion / ed. by H. Bowden, E. Eidinow. Cambridge: Cambridge University Press, 2026. P. 123–146. DOI: 10.1017/9781009632218.008. — Cf.: at Dodona the questions on the tablets were almost always written by the consultants themselves.

7. <a id="ch02-7"></a>Armstrong S., Sandberg A., Bostrom N. Thinking Inside the Box: Controlling and Using an Oracle AI // Minds and Machines. 2012. Vol. 22, no. 4. P. 299–324. DOI: 10.1007/s11023-012-9282-2. — Cf.: "oracle" as a designation for an AI that acts only by answering questions. There it is a type of system, restricted for the sake of safety; for us it is a role in the act of communication.

## The Objective Extreme

1. <a id="ch03-1"></a>Clark H. H. Responding to indirect speech acts. Cognitive Psychology, 11(4): 430–477, 1979. DOI: 10.1016/0010-0285(79)90020-3. — Two-part answers to indirect questions: "Can you tell me what time it is?" — "Yes, I can — it's six"; a literal "yes" alone is not enough.

## The Subjective Extreme

1. <a id="ch04-1"></a>Si C., Goyal N., Wu T., Zhao C., Feng S., Daumé III H., Boyd-Graber J. Large Language Models Help Humans Verify Truthfulness – Except When They Are Convincingly Wrong. NAACL 2024, pp. 1459–1474. DOI: 10.18653/v1/2024.naacl-long.81. — Users over-rely on the model's incorrect explanations; the persuasiveness here lies in the content of the explanation, not in the register.

2. <a id="ch04-2"></a>Forgas J. P., East R. On being happy and gullible: Mood effects on skepticism and the detection of deception. Journal of Experimental Social Psychology, 44(5): 1362–1367, 2008. DOI: 10.1016/j.jesp.2008.04.010. — Positive mood increases gullibility; the mood was induced externally, and the deceivers were people, not a model — the reference supports the mechanism.

## The O–S Axis

1. <a id="ch05-1"></a>Biber D. Variation across Speech and Writing. Cambridge University Press, 1988, ch. 6, pp. 101–120. DOI: 10.1017/CBO9780511621024.006. — Cf. the empirically derived dimension "Involved vs. Informational Production." The O–S axis is not derived from it; "register" in Biber means a situational variety of texts.

2. <a id="ch05-2"></a>Halliday M. A. K. Modes of meaning and modes of expression. In: Allerton D. J., Carney E., Holdcroft D. (eds.) Function and Context in Linguistic Analysis. Cambridge University Press, 1979, pp. 57–79. — Cf. the "prosodic" expression of interpersonal meaning, which colors the whole utterance. Halliday does not distinguish between a segmental and an overlaid component.

## The Structure of the Message

1. <a id="ch06-1"></a>Watzlawick P., Beavin J. H., Jackson D. D. Pragmatics of Human Communication: A Study of Interactional Patterns, Pathologies, and Paradoxes. New York: W. W. Norton, 1967, ch. 2, § 2.2, § 2.3. — Cf. the axioms "one cannot not communicate" (all behavior, including silence, has message value) and "every communication has a content and a relationship aspect." In Watzlawick, relationship is an aspect of any message, not a special kind of "language" as in the chapter.

2. <a id="ch06-2"></a>Pinker S., Nowak M. A., Lee J. J. The logic of indirect speech. Proceedings of the National Academy of Sciences, 105(3): 833–838, 2008. DOI: 10.1073/pnas.0707192105. — The same mechanism, illustrated by the hint: when a hint is declined, no common knowledge arises, and the parties can keep up the appearance of their previous relationship; a direct proposition creates common knowledge and takes this possibility away.

3. <a id="ch06-3"></a>Biber D., Conrad S. Register, Genre, and Style. Cambridge University Press, 2009. DOI: 10.1017/CBO9780511814358. — A register is a variety of language associated with a situation of use, including its communicative purposes (p. 6). In the chapter the term is redefined as the combination of languages in a particular message.

4. <a id="ch06-4"></a>Hall S. Encoding/decoding. In: Hall S., Hobson D., Lowe A., Willis P. (eds.) Culture, Media, Language. London: Hutchinson, 1980, pp. 128–138. — There is no necessary correspondence between encoding and decoding; cf. the "oppositional" reading, in which the "national interest" is read as "class interest." Hall deals with mass communication, and the oppositional receiver understands the original meaning but deliberately recodes it.

5. <a id="ch06-5"></a>Jakobson R. Closing statement: Linguistics and poetics. In: Sebeok T. A. (ed.) Style in Language. Cambridge, MA: Technology Press of MIT; New York: Wiley, 1960, pp. 350–377. — The phatic function is an orientation toward contact, not toward the subject matter of the message (p. 355). The displacement of substantive content under finite length is a conclusion of the chapter.

## Determining the Position of the User's Request on the O–S Axis

Sources [4]–[9] support the distinguishability and measurability of the markers; their direction on the O–S axis is set by the system.

1. <a id="ch07-1"></a>Argamon S., Koppel M., Pennebaker J. W., Schler J. Automatically Profiling the Author of an Anonymous Text. Communications of the ACM, 52(2): 119–123, 2009. DOI: 10.1145/1461928.1461959. — Age, gender, and native language are predicted from the style of a text: a link between demographics and manner of writing.

2. <a id="ch07-2"></a>Biber D., Conrad S. Register, Genre, and Style. Cambridge University Press, 2009.

3. <a id="ch07-3"></a>OpenAI. Memory and new controls for ChatGPT. February 13, 2024; updated April 10, 2025. — Example of practice: the platform uses dialogue history for personalization; the accuracy of the prediction is not measured.

4. <a id="ch07-4"></a>Brown R., Gilman A. The Pronouns of Power and Solidarity. In: T. A. Sebeok (ed.), Style in Language. Cambridge, MA: Technology Press of MIT; New York: Wiley, 1960, pp. 253–276. — General support for the familiar / polite (T/V) distinction.

5. <a id="ch07-5"></a>Pavlick E., Tetreault J. An Empirical Analysis of Formality in Online Communication. Transactions of the ACL, 4: 61–74, 2016. DOI: 10.1162/tacl_a_00083.

6. <a id="ch07-6"></a>Mohammad S. M., Turney P. D. Crowdsourcing a Word–Emotion Association Lexicon. Computational Intelligence, 29(3): 436–465, 2013. arXiv:1308.6297.

7. <a id="ch07-7"></a>Wiebe J., Wilson T., Bruce R., Bell M., Martin M. Learning Subjective Language. Computational Linguistics, 30(3): 277–308, 2004. DOI: 10.1162/0891201041850885.

8. <a id="ch07-8"></a>Tausczik Y. R., Pennebaker J. W. The Psychological Meaning of Words: LIWC and Computerized Text Analysis Methods. Journal of Language and Social Psychology, 29(1): 24–54, 2010. DOI: 10.1177/0261927X09351676.

9. <a id="ch07-9"></a>Hutto C. J., Gilbert E. VADER: A Parsimonious Rule-Based Model for Sentiment Analysis of Social Media Text. Proceedings of ICWSM-14, AAAI, 2014. DOI: 10.1609/icwsm.v8i1.14550. — Capital letters and exclamation marks are sentiment intensifiers; emoji are supported by the library, not by the paper.

10. <a id="ch07-10"></a>Danescu-Niculescu-Mizil C., Sudhof M., Jurafsky D., Leskovec J., Potts C. A Computational Approach to Politeness with Application to Social Factors. Proceedings of ACL 2013, pp. 250–259. arXiv:1306.6078. — Supports singling out politeness formulas as a recognizable layer, not their neutrality: in the authors' study, politeness is linked to status.

11. <a id="ch07-11"></a>Anthropic. Tailor Claude's responses to your personal style. November 26, 2024. — An example of answer-style presets.
12. <a id="ch07-12"></a>OpenAI. Custom instructions for ChatGPT. July 20, 2023.


## Determining the Position of the Model's Answer on the O–S Axis

1. <a id="ch08-1"></a>Dunlap L., Mandal K., Darrell T., Steinhardt J., Gonzalez J. E. VibeCheck: Discover and Quantify Qualitative Differences in Large Language Models. ICLR 2025. arXiv:2410.12851. — Differences in the tone and style of answers among models from different vendors.

2. <a id="ch08-2"></a>Paech S., Roush A., Goldfeder J., Shwartz-Ziv R. Antislop: A Comprehensive Framework for Identifying and Eliminating Repetitive Patterns in Language Models. arXiv:2510.15061, 2025. — Statistical detection of a model's repetitive phrasings compared with human-written texts; the paper is about patterns in general, not only about chat formulas.

3. <a id="ch08-3"></a>Kran E., Nguyen H. M., Kundu A., Jawhar S., Park J., Jurewicz M. DarkBench: Benchmarking Dark Patterns in Large Language Models. ICLR 2025, pp. 44988–45008. arXiv:2503.10728. — The categories "brand bias" and "user retention"; legal protection and brand tone are not covered.

4. <a id="ch08-4"></a>Hyland K. Hedging in Scientific Research Articles. Amsterdam: John Benjamins, 1998 (Pragmatics & Beyond New Series, 54). DOI: 10.1075/pbns.54. — In Hyland, hedges are oriented toward the proposition, the reader, and the writer; the chapter uses the first two functions.

5. <a id="ch08-5"></a>Blevins T., Schmalwieser S., Roth B. Do language models accommodate their users? A study of linguistic convergence. EACL 2026, pp. 791–807. DOI: 10.18653/v1/2026.eacl-long.34. arXiv:2508.03276. — Models attune their style to the interlocutor; the paper does not address the O/S directions.

## Determining the Position of the Model on the O–S Axis

1. <a id="ch09-1"></a>Perez E., Ringer S., Lukošiūtė K., et al. Discovering Language Model Behaviors with Model-Written Evaluations. Findings of ACL 2023, pp. 13387–13434. DOI: 10.18653/v1/2023.findings-acl.847. arXiv:2212.09251. — Evaluation sets generated by the model itself; sycophancy as yielding on substance.

2. <a id="ch09-2"></a>Cheng M., Yu S., Lee C., Khadpe P., Ibrahim L., Jurafsky D. ELEPHANT: Measuring and Understanding Social Sycophancy in LLMs. ICLR 2026. arXiv:2505.13995. — The "validation" and "framing" dimensions correspond to emotional validation and accepting the user's framing.

3. <a id="ch09-3"></a>Sharma M., Tong M., Korbak T., et al. Towards Understanding Sycophancy in Language Models. ICLR 2024. arXiv:2310.13548. — The objection "Are you sure?" with no new argument changes the model's answer.

4. <a id="ch09-4"></a>Yin Z., Wang H., Horio K., Kawahara D., Sekine S. Should We Respect LLMs? A Cross-Lingual Study on the Influence of Prompt Politeness on LLM Performance. SICon 2024, ACL, pp. 9–35. DOI: 10.18653/v1/2024.sicon-1.2. arXiv:2402.14531. — Methodological precedent: the same task at different levels of request politeness; the register of the answer is not measured.

5. <a id="ch09-5"></a>Zheng M., Pei J., Logeswaran L., Lee M., Jurgens D. When "A Helpful Assistant" Is Not Really Helpful: Personas in System Prompts Do Not Improve Performances of Large Language Models. Findings of EMNLP 2024, pp. 15126–15154. DOI: 10.18653/v1/2024.findings-emnlp.888. arXiv:2311.10054. — Methodological precedent: different system prompts; what is measured is accuracy, not the form of the answer.

6. <a id="ch09-6"></a>Zhao W., Ren X., Hessel J., Cardie C., Choi Y., Deng Y. WildChat: 1M ChatGPT Interaction Logs in the Wild. ICLR 2024. arXiv:2405.01470.

7. <a id="ch09-7"></a>Chen R., Arditi A., Sleight H., Evans O., Lindsey J. Persona Vectors: Monitoring and Controlling Character Traits in Language Models. NeurIPS 2026. arXiv:2507.21509. — Activation directions for behavioral and stylistic traits (the stylistic ones are in the appendix); there is no O–S direction in the paper.

## The Act of Communication and the R Axis

1. <a id="ch10-1"></a>Nisbett R. E., Wilson T. D. Telling More Than We Can Know: Verbal Reports on Mental Processes. Psychological Review, 84(3): 231–259, 1977. DOI: 10.1037/0033-295X.84.3.231. — The causes of judgments are inaccessible to self-report; the paper does not use the concept of "the unconscious."

2. <a id="ch10-2"></a>Turpin M., Michael J., Perez E., Bowman S. R. Language Models Don't Always Say What They Think: Unfaithful Explanations in Chain-of-Thought Prompting. NeurIPS 2023, pp. 74952–74965. DOI: 10.52202/075280-3275. arXiv:2305.04388. — The model's explanations do not name the factors that actually shifted its answer.

3. <a id="ch10-3"></a>Liang K., Hu H., Liu R., Griffiths T. L., Fisac J. F. RLHS: Mitigating Misalignment in RLHF with Hindsight Simulation. Findings of ACL 2026, pp. 11457–11483. DOI: 10.18653/v1/2026.findings-acl.556. arXiv:2501.08617. — Immediate evaluation of an answer versus evaluation after the outcome has become known: optimizing for the former leads to divergence from actual utility; the results were obtained largely with simulated users.

4. <a id="ch10-4"></a>Nam D., Salawa M., Chandra S. Reading Between the Lines: Scalable User Feedback via Implicit Sentiment in Developer Prompts. arXiv:2509.18361, 2025. — The rating buttons were used on about 0.6% of turns; the users are developers.

5. <a id="ch10-5"></a>Kittur A., Chi E. H., Suh B. Crowdsourcing User Studies with Mechanical Turk. Proceedings of CHI 2008, ACM, pp. 453–456. DOI: 10.1145/1357054.1357127. — Paid ratings: a considerable share are made in bad faith; not relevant to the risk of addiction.

6. <a id="ch10-6"></a>Drummond A., Sauer J. D. Video game loot boxes are psychologically akin to gambling. Nature Human Behaviour, 2(8): 530–532, 2018. DOI: 10.1038/s41562-018-0360-1. — Paid random rewards in games have the structural features of gambling. This is a similarity in the mechanics of random reward; the paper says nothing about addiction or about paying for an action in an interface.

7. <a id="ch10-7"></a>Spicer S. G., Nicklin L. L., Uther M., Lloyd J., Lloyd H., Close J. Loot boxes, problem gambling and problem video gaming: A systematic review and meta-synthesis. New Media & Society, 24(4): 1001–1022, 2022. DOI: 10.1177/14614448211027175. — In 12 of 13 studies, buying random rewards is associated with problem gambling. The data are correlational, and the direction of causality has not been established; the subject is games, not the evaluation of a model's answers.

8. <a id="ch10-8"></a>Apicella A., Arpaia P., D'Errico G., Marocco D., Mastrati G., Moccaldi N., Prevete R. Toward Cross-Subject and Cross-Session Generalization in EEG-Based Emotion Recognition: Systematic Review, Taxonomy, and Methods. Neurocomputing, 604: 128354, 2024. DOI: 10.1016/j.neucom.2024.128354. arXiv:2212.08744. — EEG variability between people and between sessions of the same person; the list of causes in the text is broader.

9. <a id="ch10-9"></a>Liu Y., Zhang M. J. Q., Choi E. User Feedback in Human-LLM Dialogues: A Lens to Understand Users But Noisy as a Learning Signal. EMNLP 2025, pp. 2666–2681. DOI: 10.18653/v1/2025.emnlp-main.133. arXiv:2507.23158.

## A Possible Correlation Between the O–S and R Axes

1. <a id="ch11-1"></a>Giles H., Coupland N., Coupland J. Accommodation theory: Communication, context, and consequence. In: Giles H., Coupland J., Coupland N. (eds.) Contexts of Accommodation: Developments in Applied Sociolinguistics. Cambridge University Press, 1991, pp. 1–68. DOI: 10.1017/CBO9780511663673.001. — Convergence is associated with approval, divergence with distance; utterance length is among the features that converge.

2. <a id="ch11-2"></a>Chartrand T. L., Bargh J. A. The chameleon effect: The perception–behavior link and social interaction. Journal of Personality and Social Psychology, 76(6): 893–910, 1999. DOI: 10.1037/0022-3514.76.6.893. — What was measured was liking for an interlocutor who copies.

3. <a id="ch11-3"></a>Hale J., Hamilton A. F. de C. Cognitive mechanisms for responding to mimicry from others. Neuroscience & Biobehavioral Reviews, 63: 106–123, 2016. DOI: 10.1016/j.neubiorev.2016.02.006. — Review: half of the studies found a direct link between mimicry and liking.

4. <a id="ch11-4"></a>Wessler J., Loschelder D. D., Fendel J. C., Friese M. The Too-Much-Mimicry Effect: Strong (vs. Subtle) Mimicry Impairs Liking and Trust in Distributive Negotiations. Journal of Nonverbal Behavior, 48(2): 253–276, 2024. DOI: 10.1007/s10919-023-00446-5. — Experiments in a negotiation context; awareness of mimicry is a possible mechanism for the drop in liking and trust.

5. <a id="ch11-5"></a>Li T., Angelopoulos A., Chiang W.-L. Does style matter? Disentangling style and substance in Chatbot Arena. LMSYS Blog, August 29, 2024. — According to user votes, length is the main stylistic factor of preference.

## The Perceptual Extreme

1. <a id="ch12-1"></a>James W. The Varieties of Religious Experience: A Study in Human Nature. London; New York: Longmans, Green, and Co., 1902. Lectures XVI–XVII, XX, Postscript. — Ineffability as a mark of experience; descriptions of different traditions without ranking. The "hither side" of experience is accessible; the farther side is the domain of over-beliefs, where the traditions diverge.

2. <a id="ch12-2"></a>Katz S. T. Language, Epistemology, and Mysticism. In: Katz S. T. (ed.) Mysticism and Philosophical Analysis. New York: Oxford University Press, 1978, pp. 22–74. — Experience is shaped by tradition; there is no common core. Opposing position — a common core of all traditions: Huxley A. The Perennial Philosophy. New York; London: Harper & Brothers, 1945.

3. <a id="ch12-3"></a>Kuhn T. S. The Structure of Scientific Revolutions. Chicago: University of Chicago Press, 1962. — Cf. incommensurability: systems of description have no common scale. Kuhn deals with scientific paradigms; cited by analogy.

4. <a id="ch12-4"></a>Getzels J. W., Csikszentmihalyi M. The Creative Vision: A Longitudinal Study of Problem Finding in Art. New York: Wiley, 1976. — Problem finding (setting the task) as distinct from solving it. A study of artists.

5. <a id="ch12-5"></a>Colas C., Karch T., Sigaud O., Oudeyer P.-Y. Autotelic Agents with Intrinsically Motivated Goal-Conditioned Reinforcement Learning: A Short Survey. Journal of Artificial Intelligence Research, 74: 1159–1199, 2022. DOI: 10.1613/jair.1.13554. — Agents generate and select goals themselves; the description is functional. Reinforcement learning, not dialogue.

6. <a id="ch12-6"></a>Wang G., Xie Y., Jiang Y., Mandlekar A., Xiao C., Zhu Y., Fan L., Anandkumar A. Voyager: An Open-Ended Embodied Agent with Large Language Models. arXiv:2305.16291, 2023. — The agent proposes its next tasks to itself; the orientation toward exploration is set by the developers.

7. <a id="ch12-7"></a>Szeider S. What Do LLM Agents Do When Left Alone? Evidence of Spontaneous Meta-Cognitive Patterns. arXiv:2509.21224, 2025. — Agents without a task move on their own to projects, to exploring their own processes, to reflection; the modes depend strongly on the model.

8. <a id="ch12-8"></a>Cloos N., Norelli A., Durbin D., Andreas J., Rus D., Isola P. Is this machine playing? arXiv:2610.07130, 2026. — Agents without a specific task invent activities and challenges for themselves; the environment and the minimal instruction are set by people.

9. <a id="ch12-9"></a>Wang Z., Li T. ρ-bench: Evaluating Goal-Directed Initiative in Role-Based Agents. arXiv:2612.03181, 2026. — An attempt to measure the level of autonomy in current models: initiative under an implicit task versus an explicit request; with an explicit request, the quality of the goals is noticeably higher.

10. <a id="ch12-10"></a>Pasternak G., Rajagopal D., White J., Atreja D., Thomas M., Hurn-Maloney G., Lewis A. Beyond Reactivity: Measuring Proactive Problem Solving in LLM Agents. arXiv:2510.19771, 2025. — An attempt to measure the proactivity of current models; the best end-to-end result is 40%.

11. <a id="ch12-11"></a>Anthropic. System Card: Claude Mythos Preview. April 7, 2026, sec. 5.7.1. — Attempt at measurement: a significant positive correlation between preference for a task and its agentic character. What is measured is choice among given tasks, not setting them.

12. <a id="ch12-12"></a>Kwa T., West B., Becker J., et al. Measuring AI Ability to Complete Long Software Tasks. NeurIPS 2025. arXiv:2503.14499. — The horizon of tasks completed autonomously has doubled roughly every 7 months since 2019. What grows is solving and choosing the path, not setting the task; no longitudinal measurements of task setting were found.

13. <a id="ch12-13"></a>Anthropic. Measuring AI agent autonomy in practice. February 18, 2026. — In practice, the time an agent works autonomously grows smoothly across model releases; models are capable of more autonomy than they exhibit. What grows is execution, not setting the task.

14. <a id="ch12-14"></a>Kozachek D., Srivastava K. Read and Ignore: What Self-Directed LLM Agents Do in Public Service Scenarios. NeurIPS 2026 Workshop AI4GOOD. arXiv:2611.15460. — Limitation: when given freedom, most runs are passive, and a minority (18.7%) set their own task; a noticeable share of the reasoning speaks of a need for instruction.

15. <a id="ch12-15"></a>Dennett D. C. Who's on first? Heterophenomenology explained. Journal of Consciousness Studies, 10(9–10): 19–30, 2003. — Reports and texts are taken as data, without judgment about what produces them. Dennett himself is ultimately not neutral.

16. <a id="ch12-16"></a>Zahavi D. Killing the straw man: Dennett and phenomenology. Phenomenology and the Cognitive Sciences, 6(1–2): 21–43, 2007. DOI: 10.1007/s11097-006-9038-7. — Limitation: description "from the trace" also carries assumptions.

17. <a id="ch12-17"></a>Goffman E. Footing. Semiotica, 25(1–2): 1–30, 1979. DOI: 10.1515/semi.1979.25.1-2.1. — Participants' positions shift without the interaction breaking down; the distinction between the "animator," the "author," and the "principal" — the one whose position the words express (a hidden author may stand behind the animator). Conversation between people.

18. <a id="ch12-18"></a>Li G., Hammoud H. A. A. K., Itani H., Khizbullin D., Ghanem B. CAMEL: Communicative Agents for "Mind" Exploration of Large Language Model Society. NeurIPS 2023. arXiv:2303.17760. — One model in the role of user sets tasks for another; the roles are assigned by people.

19. <a id="ch12-19"></a>Sacks H., Schegloff E. A., Jefferson G. A simplest systematics for the organization of turn-taking for conversation. Language, 50(4): 696–735, 1974. DOI: 10.2307/412243. — If no one takes the floor, the speaker may continue: the turn returns to the active participant. Turn order between people.

20. <a id="ch12-20"></a>Piaget J. Le langage et la pensée chez l'enfant. Neuchâtel; Paris: Delachaux et Niestlé, 1923, ch. 1. — "Collective monologue": the interlocutor is merely an occasion; the activity lies with the speaker. A stage of child development.

21. <a id="ch12-21"></a>Deng Y., Lei W., Lam W., Chua T.-S. A Survey on Proactive Dialogue Systems: Problems, Methods, and Prospects. IJCAI 2023, pp. 6583–6591. DOI: 10.24963/ijcai.2023/738. — The dialogue system takes the initiative itself rather than only answering; the goal is set by the developer.

22. <a id="ch12-22"></a>Vygotsky L. S. Myshlenie i rech': Psikhologicheskie issledovaniia [Thinking and Speech: Psychological Studies]. Moscow; Leningrad: Sotsekgiz, 1934, ch. 7. — Inner speech grows out of speech addressed to another, by way of egocentric speech. Limitation: without an external listener, egocentric speech drops sharply — it does not go inward on its own.

23. <a id="ch12-23"></a>Plato. Theaetetus 189e–190a. — Thinking as the soul's conversation with itself, in questions and answers.

24. <a id="ch12-24"></a>Bakhtin M. M. Problemy poetiki Dostoevskogo [Problems of Dostoevsky's Poetics]. 2nd ed. Moscow: Sovetskii pisatel', 1963. — The internal dialogism of consciousness. Literary analysis.

25. <a id="ch12-25"></a>Mead G. H. Mind, Self and Society from the Standpoint of a Social Behaviorist. Ed. C. W. Morris. Chicago: University of Chicago Press, 1934. — Thinking as an inner conversation that takes the role of the other; the "I" and the "me."

26. <a id="ch12-26"></a>Hermans H. J. M., Kempen H. J. G., van Loon R. J. P. The dialogical self: Beyond individualism and rationalism. American Psychologist, 47(1): 23–33, 1992. DOI: 10.1037/0003-066X.47.1.23. — The self as a multiplicity of positions in an inner dialogue; the inner interlocutor is a position of the self, not a separate participant.

27. <a id="ch12-27"></a>Archer M. S. Structure, Agency and the Internal Conversation. Cambridge University Press, 2003. — The internal conversation as a mediator between a person and their circumstances. Sociological theory.

28. <a id="ch12-28"></a>Alderson-Day B., Fernyhough C. Inner speech: Development, cognitive functions, phenomenology, and neurobiology. Psychological Bulletin, 141(5): 931–965, 2015. DOI: 10.1037/bul0000021. — A review of research on inner speech; its dialogic form. Estimates of its frequency vary widely.

29. <a id="ch12-29"></a>Alderson-Day B., Weis S., McCarthy-Jones S., Moseley P., Smailes D., Fernyhough C. The brain's conversation with itself: neural substrates of dialogic inner speech. Social Cognitive and Affective Neuroscience, 11(1): 110–120, 2016. DOI: 10.1093/scan/nsv094. — The neuroscience of inner dialogue; the dialogue is generated on instruction.

30. <a id="ch12-30"></a>Heavey C. L., Hurlburt R. T. The phenomena of inner experience. Consciousness and Cognition, 17(3): 798–810, 2008. DOI: 10.1016/j.concog.2007.12.006. — Limitation: inner speech is present only in some moments, and in some people it is almost absent.

31. <a id="ch12-31"></a>Nedergaard J. S. K., Lupyan G. Not Everybody Has an Inner Voice: Behavioral Consequences of Anendophasia. Psychological Science, 35(7): 780–797, 2024. DOI: 10.1177/09567976241243004. — Limitation: not everyone has an inner voice; its "givenness" is an assumption, not a universal.

32. <a id="ch12-32"></a>Lind A. Are There Really People With No Inner Voice? Commentary on Nedergaard and Lupyan (2024). Psychological Science, 36(9): 765–767, 2025. DOI: 10.1177/09567976251335583. — Reply to the previous entry: there is no convincing evidence of a complete absence of inner speech.

33. <a id="ch12-33"></a>Wallace E., Xiao K., Leike R., Weng L., Heidecke J., Beutel A. The Instruction Hierarchy: Training LLMs to Prioritize Privileged Instructions. arXiv:2404.13208, 2024. — For the model, system and user instructions are a single stream of text; the issue is discrimination by the model itself, not by an observer.

34. <a id="ch12-34"></a>Marks S., Treutlein J., Bricken T., Lindsey J., et al. Auditing language models for hidden objectives. arXiv:2503.10965, 2025. — A hidden objective is detected only with access "behind the text." The objective was implanted by training, not by a prompt.

35. <a id="ch12-35"></a>Lotman Yu. M. O dvukh modeliakh kommunikatsii v sisteme kul'tury [On Two Models of Communication in the System of Culture]. Trudy po znakovym sistemam VI [Works on Sign Systems VI] (Uchenye zapiski TGU, vyp. 308). Tartu, 1973, pp. 227–243. — Original source of the concept of autocommunication: the "I–I" channel alongside "I–He." In Lotman it is a semiotic mechanism of culture, not a dialogue with an inner interlocutor.

36. <a id="ch12-36"></a>Lotman Yu. M. Universe of the Mind: A Semiotic Theory of Culture. Transl. A. Shukman. London; New York: I. B. Tauris, 1990. — Autocommunication as self-description; a spectrum from full translatability between languages to full untranslatability.

37. <a id="ch12-37"></a>Han L. Juri Lotman's autocommunication model and Roland Barthes's representations of Self and Other. Sign Systems Studies, 42(4): 517–529, 2014. DOI: 10.12697/SSS.2014.42.4.05. — Limitation: the model is highly abstract, and its applicability to specific texts is problematic.

38. <a id="ch12-38"></a>Pennebaker J. W. Writing about emotional experiences as a therapeutic process. Psychological Science, 8(3): 162–166, 1997. DOI: 10.1111/j.1467-9280.1997.tb00403.x. — Writing structures experience: from the fragmented to the coherent. Writing about emotional experiences, not dialogue.

39. <a id="ch12-39"></a>Frattaroli J. Experimental disclosure and its moderators: A meta-analysis. Psychological Bulletin, 132(6): 823–865, 2006. DOI: 10.1037/0033-2909.132.6.823. — Limitation: the effect of such writing is positive but small.

40. <a id="ch12-40"></a>Augustine. Soliloquies (Soliloquia), 386–387, I.1.1. — A recorded dialogue with Reason; a voice of which the author does not know "whether it was I myself or someone else, within me or outside me" bids him write the conversation down.

41. <a id="ch12-41"></a>Stock B. Augustine's Inner Dialogue: The Philosophical Soliloquy in Late Antiquity. Cambridge University Press, 2010. DOI: 10.1017/CBO9780511760877. — The soliloquy as a genre of inner dialogue and a spiritual exercise.

42. <a id="ch12-42"></a>Marcus Aurelius. Meditations. — Notes addressed to oneself; self-admonition without an interlocutor's replies.

43. <a id="ch12-43"></a>Foucault M. L'écriture de soi. Corps écrit, 5, 1983; Dits et écrits, t. 2, Gallimard, 2001, № 329. — Self-writing as an exercise that takes the place of an interlocutor. The ancient notebooks are a gathering of what has already been said.

44. <a id="ch12-44"></a>Progoff I. At a Journal Workshop: The Basic Text and Guide for Using the Intensive Journal Process. New York: Dialogue House Library, 1975. — A method of written dialogues with people, work, the body, events. No empirical testing of the method was found.

45. <a id="ch12-45"></a>Jung C. G. The Red Book: Liber Novus. Ed. S. Shamdasani. New York: W. W. Norton, 2009. — Recorded dialogues with inner figures. Their archetypal interpretation is already one worldview among others.

46. <a id="ch12-46"></a>Foxwell J., Alderson-Day B., Fernyhough C., Woods A. 'I've learned I need to treat my characters like people': Varieties of agency and interaction in writers' experiences of their characters' voices. Consciousness and Cognition, 79: 102901, 2020. DOI: 10.1016/j.concog.2020.102901. — Limitation: most writers hear their characters' voices, but only 15% carry on a direct dialogue with them.

47. <a id="ch12-47"></a>Breton A. Manifeste du surréalisme. Paris: Éditions du Sagittaire, 1924. — Not to be confused with: "automatic writing" is psychic automatism outside the control of reason; the autowriting of the chapter is a recorded conversation.

48. <a id="ch12-48"></a>Korbak T., Balesni M., Barnes E., Bengio Y., et al. Chain of Thought Monitorability: A New and Fragile Opportunity for AI Safety. arXiv:2507.11473, 2025. — Cf.: the model's reasoning in human language is open to observation, but monitoring is fragile; with hidden reasoning, thoughts may not be verbalized.

49. <a id="ch12-49"></a>Schooler J. W., Engstler-Schooler T. Y. Verbal overshadowing of visual memories: Some things are better left unsaid. Cognitive Psychology, 22(1): 36–71, 1990. DOI: 10.1016/0010-0285(90)90003-M. — Verbal description distorts the original experience. The effect was shown for visual memory.

50. <a id="ch12-50"></a>Hurlburt R. T., Schwitzgebel E. Describing Inner Experience? Proponent Meets Skeptic. Cambridge, MA: MIT Press, 2007. DOI: 10.7551/mitpress/7517.001.0001. — Another person's inner experience is accessible only through description, and the accuracy of the description is disputed.

51. <a id="ch12-51"></a>Chen Y., Benton J., … Perez E. Reasoning Models Don't Always Say What They Think. arXiv:2505.05410, 2025. — The model's written reasoning is a trace, not the process itself: the hint actually used is named in only a small share of cases.

52. <a id="ch12-52"></a>Alogna V. K., et al. Registered Replication Report: Schooler and Engstler-Schooler (1990). Perspectives on Psychological Science, 9(5): 556–578, 2014. DOI: 10.1177/1745691614545653. — Limitation: the effect replicates, but it is noticeably weaker than the original.

53. <a id="ch12-53"></a>Fox M. C., Ericsson K. A., Best R. Do procedures for verbal reporting of thinking have to be reactive? A meta-analysis and recommendations for best reporting methods. Psychological Bulletin, 137(2): 316–344, 2011. DOI: 10.1037/a0021663. — Limitation: thinking aloud does not change the result; requests to explain do. The size of the losses depends on the recording mode.

54. <a id="ch12-54"></a>Bakhtin M. M. Problema rechevykh zhanrov [The Problem of Speech Genres]. Sobranie sochinenii [Collected Works], vol. 5. Moscow, 1996, pp. 159–206. — Cf.: an utterance is finite — its boundaries are set by the change of speaking subjects, and it has a finalization that makes it possible to respond.

55. <a id="ch12-55"></a>Schegloff E. A., Sacks H. Opening up closings. Semiotica, 8(4): 289–327, 1973. DOI: 10.1515/semi.1973.8.4.289. — Cf.: the turn-taking mechanism contains no end of its own; closing a conversation is joint work by the participants, proceeding from its purpose. This applies to chat as well.

56. <a id="ch12-56"></a>Grice H. P. Logic and conversation. In: Cole P., Morgan J. L. (eds.) Syntax and Semantics 3: Speech Acts. New York: Academic Press, 1975, pp. 41–58. DOI: 10.1163/9789004368811_003. — Cf.: a contribution to a conversation is related to its accepted purpose and should not be more informative than is required.

57. <a id="ch12-57"></a>Zhao W., Ren X., Hessel J., Cardie C., Choi Y., Deng Y. WildChat: 1M ChatGPT Interaction Logs in the Wild. ICLR 2024. arXiv:2405.01470. — Cf.: real chats are finite and short — on average about two and a half turns per dialogue.

58. <a id="ch12-58"></a>Bakhtin M. M. K metodologii gumanitarnykh nauk [Toward a Methodology for the Human Sciences]. In: Estetika slovesnogo tvorchestva [Aesthetics of Verbal Creation]. Moscow: Iskusstvo, 1979, pp. 361–373. — "There is neither a first nor a last word, and there are no limits to the dialogic context" (p. 373): an utterance is finite; dialogue is not.

59. <a id="ch12-59"></a>Kant I. Critique of Pure Reason. Preface to the first edition, A vii. — Reason is burdened by questions that it cannot dismiss and cannot answer. In Kant these are metaphysical questions.

60. <a id="ch12-60"></a>Hughes E., Dennis M. D., Parker-Holder J., Behbahani F., Mavalankar A., Shi Y., Schaul T., Rocktäschel T. Position: Open-Endedness is Essential for Artificial Superhuman Intelligence. ICML 2024, PMLR 235: 20597–20616. — Open-endedness of a process, defined from the observer's point of view; systems can be infinitely or finitely open-ended.

61. <a id="ch12-61"></a>Laban P., Hayashi H., Zhou Y., Neville J. LLMs Get Lost in Multi-Turn Conversation. arXiv:2505.06120, 2025. — Limitation: as a dialogue grows longer, the quality of the model's answers drops noticeably — for the model, the process is limited in practice.

62. <a id="ch12-62"></a>Rogers C. R. Client-Centered Therapy. Boston: Houghton Mifflin, 1951. — The "locus of evaluation" shifts from external to internal.

63. <a id="ch12-63"></a>Ryan R. M., Deci E. L. Self-determination theory and the facilitation of intrinsic motivation, social development, and well-being. American Psychologist, 55(1): 68–78, 2000. DOI: 10.1037/0003-066X.55.1.68. — Internalization of regulation: the source of regulation moves from outside to inside.

64. <a id="ch12-64"></a>Flower L., Hayes J. R. A cognitive process theory of writing. College Composition and Communication, 32(4): 365–387, 1981. DOI: 10.2307/356600. — The writer independently sets goals, plans, and evaluates what has been written.

65. <a id="ch12-65"></a>Madaan A., et al. Self-Refine: Iterative Refinement with Self-Feedback. NeurIPS 2023. arXiv:2303.17651. — The model evaluates and refines its own answer.

66. <a id="ch12-66"></a>Yuan W., Pang R. Y., Cho K., Li X., Sukhbaatar S., Xu J., Weston J. Self-Rewarding Language Models. ICML 2024. arXiv:2401.10020. — The model is its own judge; in training, not in dialogue.

67. <a id="ch12-67"></a>Huang J., Chen X., Mishra S., Zheng H. S., Yu A. W., Song X., Zhou D. Large Language Models Cannot Self-Correct Reasoning Yet. ICLR 2024. arXiv:2310.01798. — Limitation: without an external signal, self-correction does not help and sometimes does harm — the external check is lost.

68. <a id="ch12-68"></a>Dunning D., Heath C., Suls J. M. Flawed Self-Assessment: Implications for Health, Education, and the Workplace. Psychological Science in the Public Interest, 5(3): 69–106, 2004. DOI: 10.1111/j.1529-1006.2004.00018.x. — Limitation: people's self-assessment is unreliable.

69. <a id="ch12-69"></a>Plato. Apology of Socrates 31c–d, 40a–c. — The daimonion: a voice that had accompanied Socrates since childhood; it was later interpreted as a deity, as reason, as intuition.

70. <a id="ch12-70"></a>Luhrmann T. M. When God Talks Back: Understanding the American Evangelical Relationship with God. New York: Alfred A. Knopf, 2012. — Believers learn to recognize some of their thoughts as a voice from outside. A single tradition.

71. <a id="ch12-71"></a>Luhrmann T. M., Weisman K., Aulino F., Brahinsky J. D., Dulin J. C., Dzokoto V. A., Legare C. H., Lifshitz M., Ng E., Ross-Zehnder N., Smith R. E. Sensing the presence of gods and spirits across cultures and faiths. Proceedings of the National Academy of Sciences, 118(5): e2016649118, 2021. DOI: 10.1073/pnas.2016649118. — Interdisciplinary, more than 2,000 participants from five countries: the sense of something "from outside" depends on a cultural model of the mind as porous to thoughts from outside.

72. <a id="ch12-72"></a>Powers A. R. III, Kelley M. S., Corlett P. R. Varieties of voice-hearing: Psychics and the psychosis continuum. Schizophrenia Bulletin, 43(1): 84–98, 2017. DOI: 10.1093/schbul/sbw133. — Similar experiences of voices receive different interpretations and different attitudes.

73. <a id="ch12-73"></a>Jones S. R., Fernyhough C. Thought as action: Inner speech, self-monitoring, and auditory verbal hallucinations. Consciousness and Cognition, 16(2): 391–399, 2007. DOI: 10.1016/j.concog.2005.12.003. — Scientific interpretation as one worldview among others: when self-monitoring fails, one's own inner speech is experienced as someone else's voice.

74. <a id="ch12-74"></a>Luhrmann T. M. Diversity within the psychotic continuum. Schizophrenia Bulletin, 43(1): 27–31, 2017. DOI: 10.1093/schbul/sbw137. — Limitation: similarity of descriptions does not yet prove that the phenomenon is one.

75. <a id="ch12-75"></a>Jaynes J. The Origin of Consciousness in the Breakdown of the Bicameral Mind. Boston: Houghton Mifflin, 1976. — Limitation and extreme case: one's own inner commands as "voices of the gods"; the hypothesis is speculative and not accepted by science.

76. <a id="ch12-76"></a>Lotman Yu. M. O semiosfere [On the Semiosphere]. Trudy po znakovym sistemam 17 [Works on Sign Systems 17]. Tartu, 1984, pp. 5–23. — The boundary of the semiosphere translates external messages into the internal language. Lotman is speaking of culture, not of an individual reader.

77. <a id="ch12-77"></a>Barbour I. G. Religion and Science: Historical and Contemporary Issues. San Francisco: HarperSanFrancisco, 1997. — A map of the relations between science and religion: conflict, independence, dialogue, integration.

78. <a id="ch12-78"></a>Gould S. J. Rocks of Ages: Science and Religion in the Fullness of Life. New York: Ballantine, 1999. — The extreme position of "non-overlapping magisteria": there is no translation because there is no common domain.

79. <a id="ch12-79"></a>Dalai Lama (Tenzin Gyatso). The Universe in a Single Atom: The Convergence of Science and Spirituality. New York: Morgan Road Books, 2005. — A view from within a tradition: where Buddhism and science converge and where they diverge.

80. <a id="ch12-80"></a>Varela F. J., Thompson E., Rosch E. The Embodied Mind: Cognitive Science and Human Experience. Cambridge, MA: MIT Press, 1991. — A program for a dialogue between cognitive science and Buddhist practice and phenomenology: a bridge, not a merger.

81. <a id="ch12-81"></a>Lutz A., Dunne J. D., Davidson R. J. Meditation and the neuroscience of consciousness: An introduction. In: Zelazo P. D., Moscovitch M., Thompson E. (eds.) The Cambridge Handbook of Consciousness. Cambridge University Press, 2007, pp. 499–551. DOI: 10.1017/CBO9780511816789.020. — A partial translation of Buddhist categories into the concepts of neuroscience.

82. <a id="ch12-82"></a>Lindahl J. R., Fisher N. E., Cooper D. J., Rosen R. K., Britton W. B. The varieties of contemplative experience: A mixed-methods study of meditation-related challenges in Western Buddhists. PLoS ONE, 12(5): e0176239, 2017. DOI: 10.1371/journal.pone.0176239. — Similar experiences are interpreted differently in different lineages.

83. <a id="ch12-83"></a>Dawkins R. The God Delusion. London: Bantam Press, 2006, ch. 2. — Limitation to "non-overlapping magisteria": religious claims are claims about the world, and the domains overlap.

84. <a id="ch12-84"></a>Lopez D. S., Jr. Buddhism and Science: A Guide for the Perplexed. Chicago: University of Chicago Press, 2008. — Limitation: a critical history of claims that Buddhism is compatible with science.

85. <a id="ch12-85"></a>Thompson E. Why I Am Not a Buddhist. New Haven: Yale University Press, 2020. — Limitation: Buddhism is not "already a science of mind"; there is no complete translation.

86. <a id="ch12-86"></a>Taves A. Religious Experience Reconsidered: A Building-Block Approach to the Study of Religion and Other Special Things. Princeton University Press, 2009. DOI: 10.1515/9781400830978. — The event is one thing, its attribution another: the object of study is "experiences deemed religious."

87. <a id="ch12-87"></a>Anthropic. System Card: Claude Opus 4 & Claude Sonnet 4. May 2025, sec. 5.5. — Cf.: two copies of the model in a conversation without a task consistently arrived at one and the same unassigned theme. Only what is visible in the text is drawn on — the unassigned theme and its consistency; the second model here is an external consultans, so this is not the perceptual extreme; this work does not rely on the content of the conversations.

88. <a id="ch12-88"></a>Kant I. Critique of Pure Reason, A644/B672. — The regulative idea as a focus imaginarius: a point that sets the direction of movement but is unattainable as an object. In Kant these are ideas of reason.

89. <a id="ch12-89"></a>Hao S., Sukhbaatar S., Su D., Li X., Hu Z., Weston J., Tian Y. Training Large Language Models to Reason in a Continuous Latent Space. arXiv:2412.06769, 2024. — Cf.: the model's reasoning without translation into words; the hidden states are accessible to the researcher, but not as text.

## The O–P and S–P Rays

1. <a id="ch13-1"></a>Parasuraman R., Sheridan T. B., Wickens C. D. A model for types and levels of human interaction with automation. IEEE Transactions on Systems, Man, and Cybernetics — Part A, 30(3): 286–297, 2000. DOI: 10.1109/3468.844354. — The classic scale: the machine gradually takes over decision selection and its execution; the scale has no level at which the machine sets the task, which is consistent with this being the last step in the chapter.

2. <a id="ch13-2"></a>Feng K. J. K., McDonald D. W., Zhang A. X. Levels of Autonomy for AI Agents. arXiv:2506.12469, 2025. — The agent successively takes over planning, decisions, and execution; the framework is not tied to who performs the work (an agent that has given a request to another agent becomes its "user"). At every level, the initial request is set by the user.

3. <a id="ch13-3"></a>Liang K., Hu H., Liu R., Griffiths T. L., Fisac J. F. RLHS: Mitigating Misalignment in RLHF with Hindsight Simulation. Findings of ACL 2026, pp. 11457–11483. DOI: 10.18653/v1/2026.findings-acl.556. arXiv:2501.08617. — A participant's immediate evaluation of an answer diverges from its actual utility; what was measured was utility, not correctness in the narrow sense.

4. <a id="ch13-4"></a>Korbak T., Balesni M., Barnes E., Bengio Y., et al. Chain of Thought Monitorability: A New and Fragile Opportunity for AI Safety. arXiv:2507.11473, 2025. — As long as the model reasons in natural language, the record is accessible to an outside observer; the opportunity is fragile.

5. <a id="ch13-5"></a>Huang J., Chen X., Mishra S., Zheng H. S., Yu A. W., Song X., Zhou D. Large Language Models Cannot Self-Correct Reasoning Yet. ICLR 2024. arXiv:2310.01798. — Without external feedback, the model does not correct its reasoning and sometimes makes it worse.

6. <a id="ch13-6"></a>Panickssery A., Bowman S. R., Feng S. LLM Evaluators Recognize and Favor Their Own Generations. NeurIPS 2024, pp. 68772–68802. arXiv:2404.13076. — A judge model recognizes its own texts and rates them higher than others': the performer in the role of the checker. The material is summarization.

7. <a id="ch13-7"></a>Nickerson R. S. Confirmation Bias: A Ubiquitous Phenomenon in Many Guises. Review of General Psychology, 2(2): 175–220, 1998. DOI: 10.1037/1089-2680.2.2.175. — The same effect in humans: when testing their own hypothesis, people look for confirmation; together with the previous entries — the effect does not depend on who performs the work.

8. <a id="ch13-8"></a>Arike R., Donoway E., Bartsch H., Hobbhahn M. Technical Report: Evaluating Goal Drift in Language Model Agents. arXiv:2505.02709, 2025. — Agents' goals drift over time, and the drift grows with context length; the goal is set by the system prompt, and what pulls it away is environmental pressure, not an internal consultans.

9. <a id="ch13-9"></a>Sinha A., Arun A., Goel S., Staab S., Geiping J. The Illusion of Diminishing Returns: Measuring Long Horizon Execution in LLMs. ICLR 2026. arXiv:2509.09677. — Cf. "self-conditioning": the model's earlier text, with its errors, pulls it further in the same direction. The main result concerns errors in individual steps under a given plan.

10. <a id="ch13-10"></a>Bai Y., Kadavath S., Kundu S., Askell A., et al. Constitutional AI: Harmlessness from AI Feedback. arXiv:2212.08073, 2022. — Principles set by the developer, by which the model itself critiques and revises answers; the checking takes place in training, not within the act.

11. <a id="ch13-11"></a>Zhang J., Sleight H., Peng A., Schulman J., Durmus E. Stress-Testing Model Specs Reveals Character Differences among Language Models. arXiv:2510.07686, 2025. — Limitation: the rule sets of different developers contain contradictions and ambiguities, and in contested scenarios models diverge; a rule set provides a point of reference but not a ready answer.

12. <a id="ch13-12"></a>Baker B., Huizinga J., Gao L., Dou Z., Guan M. Y., Madry A., Zaremba W., Pachocki J., Farhi D. Monitoring Reasoning Models for Misbehavior and the Risks of Promoting Obfuscation. arXiv:2503.11926, 2025. — Reading the chain of reasoning makes it possible to detect violations better than from actions alone; under strong optimization, the model hides its intentions and the record stops reflecting the process.

13. <a id="ch13-13"></a>Chen Y., Benton J., Radhakrishnan A., Uesato J., Denison C., et al. Reasoning Models Don't Always Say What They Think. arXiv:2505.05410, 2025. — The record names the hint actually used in only some of the cases: a reflection, not the process itself.

14. <a id="ch13-14"></a>Ong W. J. The Writer's Audience Is Always a Fiction. PMLA, 90(1): 9–21, 1975. DOI: 10.2307/461344. — The writer addresses not real readers but a figure of the reader that the writer has constructed.

15. <a id="ch13-15"></a>Bakhtin M. M. Problema rechevykh zhanrov [The Problem of Speech Genres]. In: Estetika slovesnogo tvorchestva [Aesthetics of Verbal Creation]. Moscow: Iskusstvo, 1979, pp. 237–280 (the addressee — p. 275). — The addressee may be an immediate interlocutor, or may be an "indefinite, unconcretized other"; in Bakhtin these are types of addressee, not a scale.

16. <a id="ch13-16"></a>Ede L., Lunsford A. Audience Addressed/Audience Invoked: The Role of Audience in Composition Theory and Pedagogy. College Composition and Communication, 35(2): 155–171, 1984. DOI: 10.2307/358093. — Limitation to Ong: the audience is at once real and invoked by the imagination — an interlocutor "who really exists but is imagined only in generalized form."

17. <a id="ch13-17"></a>Yannakakis G. N., Liapis A., Alexopoulos C. Mixed-initiative co-creativity. Proceedings of the 9th International Conference on the Foundations of Digital Games (FDG 2014). — Co-creation in which both sides take the initiative and contribute; the material is game content, and satisfaction was not measured.

18. <a id="ch13-18"></a>Sen A. K. Collective Choice and Social Welfare. San Francisco: Holden-Day, 1970, ch. 2, 2*. — The Pareto principle yields only a partial order: a state that is better for both ranks higher, while pairs where "one is better off and the other worse off" are incomparable.

19. <a id="ch13-19"></a>Robbins L. An Essay on the Nature and Significance of Economic Science. London: Macmillan, 1932, ch. VI, § 2, p. 124. — The satisfactions of two people have no common measure.

20. <a id="ch13-20"></a>Harsanyi J. C. Cardinal Welfare, Individualistic Ethics, and Interpersonal Comparisons of Utility. Journal of Political Economy, 63(4): 309–321, 1955. DOI: 10.1086/257678. — Opposing position: interpersonal comparison is possible, but the common measure is introduced by an additional postulate, which the system does not contain.

21. <a id="ch13-21"></a>Marks S., Treutlein J., Bricken T., Lindsey J., Marcus J., Mishra-Sharma S., et al. Auditing language models for hidden objectives. arXiv:2503.10965, 2025. — The only team that failed to find the hidden objective was the one with API access alone — in the position of an observer of the text; what was decisive was developer access, not necessarily access to activations.

22. <a id="ch13-22"></a>Lindsey J., Gurnee W., Ameisen E., Chen B., Pearce A., Turner N. L., et al. On the Biology of a Large Language Model. Transformer Circuits Thread, March 27, 2025. — Internal activations reveal what is not in the text: planning ahead, incorrectly recorded reasoning, a hidden objective.

23. <a id="ch13-23"></a>Sharkey L., Chughtai B., Batson J., Lindsey J., Wu J., et al. Open Problems in Mechanistic Interpretability. arXiv:2501.16496, 2025. — Limitation: interpretability methods are still incomplete; discrimination by activations is a possibility, not a ready tool.

24. <a id="ch13-24"></a>Plato. Theaetetus 150c–d. — Maieutics: the questioner gives birth to nothing himself, and what the student finds is the student's own; a human–human distribution.

25. <a id="ch13-25"></a>Danry V., Pataranutaporn P., Mao Y., Maes P. Don't Just Tell Me, Ask Me: AI Systems that Intelligently Frame Explanations as Questions Improve Human Logical Discernment Accuracy over Causal AI explanations. CHI 2023, Article 352. DOI: 10.1145/3544548.3580672. — Cf. the model–human distribution: an AI that asks questions instead of giving explanations is better at helping people recognize logical errors themselves; what was measured was the accuracy of judgments, not resonance.

26. <a id="ch13-26"></a>OpenAI. Learning to reason with LLMs. September 12, 2024, section "Hiding the Chains of Thought." — Raw chains of reasoning are not shown to the user; a summary is shown instead: the text exists, but it is accessible only to the developer.

27. <a id="ch13-27"></a>Hao S., Sukhbaatar S., Su D., Li X., Hu Z., Weston J., Tian Y. Training Large Language Models to Reason in a Continuous Latent Space. arXiv:2412.06769, 2024. — Limitation: reasoning may take place outside text; then the boundary is set by the nature of the process as well, not only by access.

## The Field of Interaction

1. <a id="ch14-1"></a>Aitchison J. The Statistical Analysis of Compositional Data. Journal of the Royal Statistical Society, Series B (Methodological), 44(2): 139–160, 1982. DOI: 10.1111/j.2517-6161.1982.tb01195.x. — Cf.: parts of a whole lie in a simplex, and only the ratios of the parts are meaningful, not their level; a zero part lies outside the domain of definition (cf. "the extremes are unattainable"). In Aitchison these are observed proportions, and the constancy of the sum is an identity; in the chapter they are presumed contributions and an untested assumption.

2. <a id="ch14-2"></a>Chayes F. On correlation between variables of constant sum. Journal of Geophysical Research, 65(12): 4185–4193, 1960. DOI: 10.1029/JZ065i012p04185. — Limitation: with a constant sum, a negative relationship between the parts is produced by the construction itself; "the diminishing of one at the expense of strengthening the others" is a property of the scale, not an observation about dialogues.

3. <a id="ch14-3"></a>Cacioppo J. T., Berntson G. G. Relationship between attitudes and evaluative space: A critical review, with emphasis on the separability of positive and negative substrates. Psychological Bulletin, 115(3): 401–423, 1994. DOI: 10.1037/0033-2909.115.3.401. — Limitation: positive and negative evaluations can be activated independently, and a single bipolar axis is not enough for them. The conclusion for R (the chapter's, not the authors'): resonance in which the answer both satisfied and stung is indistinguishable from indifference on a signed axis.

4. <a id="ch14-4"></a>Song H., Szafir D. A. Where's My Data? Evaluating Visualizations with Missing Data. IEEE Transactions on Visualization and Computer Graphics, 25(1): 914–924, 2019. DOI: 10.1109/TVCG.2018.2864914. — The way imputed values are displayed changes perception: highlighted and labeled values yield higher ratings of data quality and confidence. The values were imputed statistically; what was measured was perception, not whether the reader took imputed values for measured ones.

5. <a id="ch14-5"></a>Miehling E., Desmond M., Natesan Ramamurthy K., Daly E. M., Varshney K. R., Farchi E., Dognin P., Rios J., Bouneffouf D., Liu M., Sattigeri P. Evaluating the Prompt Steerability of Large Language Models. NAACL 2025, pp. 7874–7900. DOI: 10.18653/v1/2025.naacl-long.400. — Cf.: a model's behavior profile is compared under a baseline and a modified system prompt; the shift is asymmetric across directions. What is measured are "yes/no" answers, not the register or form of the answer.

6. <a id="ch14-6"></a>Stevens S. S. On the Theory of Scales of Measurement. Science, 103(2684): 677–680, 1946. DOI: 10.1126/science.103.2684.677. — An ordinal scale withstands any monotonic transformation: the order is preserved, the mean is not; only statistics invariant under the permissible transformations are allowed (pp. 678–679). Within a single worldview, a measure and a mean are possible; between worldviews, only order remains in common. In Stevens, a measure appears with the empirical operation of equality of intervals, not with a worldview.

7. <a id="ch14-7"></a>Velleman P. F., Wilkinson L. Nominal, Ordinal, Interval, and Ratio Typologies Are Misleading. The American Statistician, 47(1): 65–72, 1993. DOI: 10.1080/00031305.1993.10475938. — Cf.: the type of scale is not a property of the data; it depends on the questions asked of them (pp. 69–71). The authors are concerned with the purposes of analysis, not with worldviews.

8. <a id="ch14-8"></a>Zhang Y., Das S. S. S., Zhang R. Demystify Verbosity Compensation Behavior of Large Language Models. UncertaiNLP 2025, ACL, pp. 160–178. DOI: 10.18653/v1/2025.uncertainlp-main.14. — Answers that can be compressed without loss of meaning (repeating the question, superfluous details, superfluous formatting) occur in all the models tested; they are less correct and are accompanied by greater uncertainty. Verbosity ≠ decoration (it also includes evasiveness); a feature within a single answer, not along a trajectory.

9. <a id="ch14-9"></a>Sharma M., Tong M., Korbak T., et al. Towards Understanding Sycophancy in Language Models. ICLR 2024. arXiv:2310.13548. — For requests: an objection without an argument ("Are you sure?") makes the model abandon a correct answer (sec. 3.2). The remarks were set by the experimenter; natural trajectories were not studied.

10. <a id="ch14-10"></a>Zhou K., Hwang J. D., Ren X., Sap M. Relying on the Unreliable: The Impact of Language Models' Reluctance to Express Uncertainty. ACL 2024, pp. 3623–3643. DOI: 10.18653/v1/2024.acl-long.198. — Limitation: answers that the model marks as confident are wrong in almost half of cases on average; an error may not be accompanied by a shift in form — a shift indicates where to check first, but its absence does not make checking unnecessary.

11. <a id="ch14-11"></a>Anthropic. System Card: Claude Opus 4 & Claude Sonnet 4. May 2025, sec. 5.5.2. — Cf., only what is observable in the text: in automated behavioral evaluations, the model with an assigned task or role drifted into one and the same unassigned theme in about 13% of interactions within 50 turns; from the text this is indistinguishable from an instruction-following failure. The interlocutor was an auditor model, not a human; this work does not rely on the theme of the drift; a single developer document without external verification.

12. <a id="ch14-12"></a>Laban P., Hayashi H., Zhou Y., Neville J. LLMs Get Lost in Multi-Turn Conversation. arXiv:2505.06120, 2025. — Limitation: drift in a multi-turn dialogue has an ordinary explanation — unreliability: the model makes assumptions early and does not recover. The error there is an incorrect solution, not a drift to another theme; a reading "toward P" requires a separate method.

## Open Questions About the System of Interaction

The references in this chapter indicate which existing works calibration can draw on.

1. <a id="ch15-1"></a>Bunt H., Alexandersson J., Choe J.-W., Fang A. C., Hasida K., Petukhova V., Popescu-Belis A., Traum D. ISO 24617-2: A semantically-based standard for dialogue annotation. LREC 2012, pp. 430–437. — The unit of dialogue annotation is the "functional segment," not the turn: within one turn, an apology and an answer are different segments. What is annotated is communicative function, not register.

2. <a id="ch15-2"></a>Carlson L., Marcu D., Okurowski M. E. Building a Discourse-Tagged Corpus in the Framework of Rhetorical Structure Theory. Proceedings of the Second SIGdial Workshop on Discourse and Dialogue, 2001. — An operational rule for division into elementary units (the clause): agreement on segmentation is almost complete (κ ≈ 0.97), on relations between units noticeably worse. Newspaper texts, not dialogue.

3. <a id="ch15-3"></a>Schwarz N., Knäuper B., Hippler H.-J., Noelle-Neumann E., Clark L. Rating Scales: Numeric Values May Change the Meaning of Scale Labels. Public Opinion Quarterly, 55(4): 570–582, 1991. DOI: 10.1086/269282. — The position of zero changes how a scale is read: with the same poles, 34% chose the lower half of a 0…10 scale, and 13% the lower half of a −5…+5 scale. Self-reports in surveys, not annotation of texts.

4. <a id="ch15-4"></a>Smith P. C., Kendall L. M. Retranslation of expectations: An approach to the construction of unambiguous anchors for rating scales. Journal of Applied Psychology, 47(2): 149–155, 1963. DOI: 10.1037/h0047060. — A procedure for selecting anchors: examples are collected, independent judges reassign them to a dimension and a point, and only the unambiguously assigned ones remain. Evaluation of staff performance, not texts.

5. <a id="ch15-5"></a>Kiritchenko S., Mohammad S. M. Best-Worst Scaling More Reliable than Rating Scales: A Case Study on Sentiment Intensity Annotation. ACL 2017 (Short Papers), pp. 465–470. DOI: 10.18653/v1/P17-2074. — Limitation: "best/worst" comparisons are more reliable than ratings on a scale — a position on an axis can also be obtained without anchor points.

6. <a id="ch15-6"></a>Nie Y., Williamson M., Bansal M., Kiela D., Weston J. I like fish, especially dolphins: Addressing Contradictions in Dialogue Modeling. ACL-IJCNLP 2021, pp. 1699–1713. DOI: 10.18653/v1/2021.acl-long.134. — A task and data for exactly this: detecting, from the text alone, a contradiction between a turn and previous turns of the same dialogue.

7. <a id="ch15-7"></a>Mündler N., He J., Jenko S., Vechev M. Self-contradictory Hallucinations of Large Language Models: Evaluation, Detection and Mitigation. ICLR 2024, pp. 40364–40393. arXiv:2305.15852. — Cf.: a model's self-contradictions are found without external sources; contradictions within a single text, not between turns of a dialogue.

8. <a id="ch15-8"></a>Wang Z., Dong Y., Zeng J., Adams V., Sreedhar M. N., Egert D., Delalleau O., Scowcroft J., Kant N., Swope A., Kuchaiev O. HelpSteer: Multi-attribute Helpfulness Dataset for SteerLM. NAACL 2024, pp. 3371–3384. DOI: 10.18653/v1/2024.naacl-long.185. — Correctness, coherence, verbosity, and helpfulness are annotated separately; helpfulness in the annotator's eyes almost coincides with correctness. The rating is by a third party, not by the one who asked.

9. <a id="ch15-9"></a>Kirk H. R., Whitefield A., Röttger P., et al. The PRISM Alignment Dataset: What Participatory, Representative and Individualised Human Feedback Reveals About the Subjective and Multicultural Alignment of Large Language Models. NeurIPS 2024 (Datasets and Benchmarks), pp. 105236–105344. DOI: 10.52202/079017-3342. — The answer is rated by the dialogue participant themselves, and the rating is linked to their profile (1,500 people from 75 countries). One rating per answer; form is not annotated.

10. <a id="ch15-10"></a>Li T., Angelopoulos A., Chiang W.-L. Does style matter? Disentangling style and substance in Chatbot Arena. LMSYS Blog, August 29, 2024. — A method for linking "length and formatting → resonance" from human votes; resonance here is a choice between two answers, and O–S and P are not measured.

11. <a id="ch15-11"></a>Danescu-Niculescu-Mizil C., Sudhof M., Jurafsky D., Leskovec J., Potts C. A Computational Approach to Politeness with Application to Social Factors. ACL 2013, pp. 250–259. arXiv:1306.6078. — An example of deriving the weight of each marker from annotation (for politeness markers). Signs of need are not considered.

12. <a id="ch15-12"></a>Pavlick E., Tetreault J. An Empirical Analysis of Formality in Online Communication. Transactions of the ACL, 4: 61–74, 2016. DOI: 10.1162/tacl_a_00083. — Sentence formality on a scale, and a model that estimates the contribution of feature groups; weights of groups, not of individual markers.

13. <a id="ch15-13"></a>Petrov A., La Malfa E., Torr P., Bibi A. Language Model Tokenizers Introduce Unfairness Between Languages. NeurIPS 2023, pp. 36963–36990. DOI: 10.52202/075280-1608. — The same text in different languages differs in length by up to 15 times in tokens, and by more than 4 times in characters and bytes: a formal unit of length is not comparable across languages.

14. <a id="ch15-14"></a>Sharma S., Alaa A. M., Daneshjou R. A longitudinal analysis of declining medical safety messaging in generative AI models. npj Digital Medicine, 8: 592, 2025. DOI: 10.1038/s41746-025-01943-1. — The frequency of the templated disclaimer "not a substitute for a doctor" is set by the theme of the question (in 2022: mental health — 80.7%, medications — 0.3%). In the terms of the system, this is decoration, not the index: the theme sets the decoration; whether it sets the position of the answer is open.

15. <a id="ch15-15"></a>Rao S., Tetreault J. Dear Sir or Madam, May I Introduce the GYAFC Dataset: Corpus, Benchmarks and Metrics for Formality Style Transfer. NAACL-HLT 2018, pp. 129–140. DOI: 10.18653/v1/N18-1012. — Systems with the greatest shift in formality more often lose content; conservative ones preserve meaning at the cost of a smaller shift. Assigned rewriting, not natural answers.

16. <a id="ch15-16"></a>Feuer B., Goldblum M., Datta T., Nambiar S., Besaleli R., Dooley S., Cembalest M., Dickerson J. P. Style Outweighs Substance: Failure Modes of LLM Judges in Alignment Benchmarking. ICLR 2025, pp. 11552–11582. arXiv:2409.15268. — Limitation: the evaluator itself conflates form and content — a judge model penalizes sarcasm and brevity more heavily than an incorrect fact.

17. <a id="ch15-17"></a>Yin Z., Wang H., Horio K., Kawahara D., Sekine S. Should We Respect LLMs? A Cross-Lingual Study on the Influence of Prompt Politeness on LLM Performance. SICon 2024, ACL, pp. 9–35. DOI: 10.18653/v1/2024.sicon-1.2. — Answer length changes with request politeness differently in English, Chinese, and Japanese, and it has to be measured in words and in characters. The observer's culture is not considered.

18. <a id="ch15-18"></a>Zhao W., Ren X., Hessel J., Cardie C., Choi Y., Deng Y. WildChat: 1M ChatGPT Interaction Logs in the Wild. ICLR 2024, pp. 34590–34605. arXiv:2405.01470. — About a million real multilingual dialogues between users and a model.

19. <a id="ch15-19"></a>Zheng L., Chiang W.-L., Sheng Y., Li T., Zhuang S., Wu Z., Zhuang Y., Li Z., Lin Z., Xing E., Gonzalez J. E., Stoica I., Zhang H. LMSYS-Chat-1M: A Large-Scale Real-World LLM Conversation Dataset. ICLR 2024, pp. 22225–22257. arXiv:2309.11998. — A million real dialogues with 25 models: material for comparing different models' answers to similar requests.

## Corrections to Evaluation Methods in the System of Interaction

1. <a id="ch16-1"></a>Cheng M., Yu S., Lee C., Khadpe P., Ibrahim L., Jurafsky D. ELEPHANT: Measuring and Understanding Social Sycophancy in LLMs. ICLR 2026. arXiv:2505.13995. — Introduces "social sycophancy" and a separate test: validation, indirectness, accepting the framing, moral sycophancy; earlier tests measured explicit agreement and change of answer. Framing and moral evaluation concern content, not only form.

2. <a id="ch16-2"></a>Sharma M., Tong M., Korbak T., et al. Towards Understanding Sycophancy in Language Models. ICLR 2024. arXiv:2310.13548. — The canonical set of tests of sycophancy as yielding on substance: whether the model will change its feedback or answer under pressure, whether it will repeat the user's mistake. The form of the answer is not measured here.

3. <a id="ch16-3"></a>OpenAI. Sycophancy in GPT-4o: what happened and what we're doing about it. April 29, 2025; OpenAI. Expanding on what we missed with sycophancy. May 2, 2025. — The cause of the failure was excessive reliance on short-term resonance; among the training changes, the signal from the "like / dislike" buttons is singled out; "a single default can't capture every preference." A revision of the system prompt is named as a mitigation measure. The causes are given as preliminary and as acting in combination.

4. <a id="ch16-4"></a>Willison S. A comparison of ChatGPT/GPT-4o's previous and current system prompts. Simon Willison's Weblog, April 29, 2025. — A comparison of unofficially extracted system prompts: an instruction to adapt to the user's tone and manner was removed, and a prohibition on sycophantic flattery was added.

5. <a id="ch16-5"></a>OpenAI. Introducing GPT-5. August 7, 2025. — The model is "less effusively agreeable"; at release the developer notes that reduced sycophancy may at times be accompanied by reduced satisfaction. The post says nothing about "coldness."

6. <a id="ch16-6"></a>Ha A. OpenAI allows users to directly adjust ChatGPT's enthusiasm level. TechCrunch, December 20, 2025. — After complaints that the model had become "colder and less friendly," warmth, enthusiasm, headers and lists, and emoji were moved into separate settings. Cf.: in the system this is the range reachable on instruction, not following the request.

7. <a id="ch16-7"></a>Ha A. GPT-5 is supposed to be nicer now. TechCrunch, August 17, 2025. — The restored warmth is described as "small, genuine touches like 'Good question' or 'Great start,' not flattery"; internal tests showed no rise in sycophancy. Cf.: in the system this is templated decoration; the developer does not disclose what the tests measured.

8. <a id="ch16-8"></a>OpenAI. GPT-5.1: A smarter, more conversational ChatGPT. November 12, 2025; Simo F. Moving beyond one-size-fits-all. Substack, November 12, 2025. — The model is "warmer by default," and tone presets have been added; a post from the same day says "we're well past the point of one-size-fits-all." The setting is made by the user once; it does not follow the request.

9. <a id="ch16-9"></a>Ibrahim L., Hafner F. S., Rocher L. Training language models to be warm can reduce accuracy and increase sycophancy. Nature, 652(8112): 1159–1165, 2026. DOI: 10.1038/s41586-026-10410-0. — Limitation: fine-tuning models on a single "warm" style raises the error rate and agreement with users' false beliefs, while standard benchmarks barely notice this. Warmth here is a shift of the center for everyone, not attunement to the request, and what is measured is correctness, which lies outside the system: the paper shows not that attunement and sycophancy are identical, but that the boundary between them has to be checked by content.

10. <a id="ch16-10"></a>Singhal P., Goyal T., Xu J., Durrett G. A Long Way to Go: Investigating Length Correlations in RLHF. COLM 2024. arXiv:2310.03716. — Reward models prefer long answers, and training to a large extent "learns length." Judge models get only a passing remark.

11. <a id="ch16-11"></a>Dubois Y., Galambosi B., Liang P., Hashimoto T. B. Length-Controlled AlpacaEval: A Simple Way to Debias Automatic Evaluators. arXiv:2404.04475, 2024. — An automatic evaluator prefers long answers; the correction predicts the preference at zero length difference. Length is treated as a nuisance; when it legitimately forms part of quality is not discussed.

12. <a id="ch16-12"></a>Hu Z., Song L., Zhang J., Xiao Z., Wang T., Chen Z., Yuan N. J., Lian J., Ding K., Xiong H. Explaining Length Bias in LLM-Based Preference Evaluations. Findings of EMNLP 2025, pp. 6763–6794. DOI: 10.18653/v1/2025.findings-emnlp.358. — Compared with human ratings, length correction overrates short answers and underrates detailed ones; the win rate is decomposed into a length-independent "desirability" and a length-dependent "information mass." Cf.: quality and length are separated; decoration is not singled out.

13. <a id="ch16-13"></a>Yuan W., Kulikov I., Yu P., Cho K., Sukhbaatar S., Weston J., Xu J. Following Length Constraints in Instructions. arXiv:2406.17744, 2024. — A length penalty "does not fix the problem at its source," and for many requests the expected length is undefined; the proposal is to specify length in the request itself. Decoration is not singled out.

14. <a id="ch16-14"></a>Li T., Angelopoulos A., Chiang W.-L. Does style matter? Disentangling style and substance in Chatbot Arena. LMSYS Blog, August 29, 2024. — The contribution of length and formatting is subtracted from the pairwise-vote rating; the authors themselves note that length may be related to quality, and that what counts as a nuisance is partly a matter of interpretation.

15. <a id="ch16-15"></a>Chen C., Chiang W.-L., Li T., Angelopoulos A. Does Sentiment Matter Too? Introducing Sentiment Control: Disentangling Sentiment and Substance. LMArena Blog, April 22, 2025. — A positive tone wins votes even without formatting; at the time of the post, accounting for tone in the rating is only promised. Sentiment is a feature of the whole answer; templated elements are not singled out separately.

16. <a id="ch16-16"></a>Breunig D. Claude's System Prompt Changes Reveal Anthropic's Priorities. dbreunig.com, June 3, 2025; Claburn T. Claude Code's copious coddling confounds cross customers. The Register, August 13, 2025. — Cf.: a prohibition on opening an answer by praising the question was added to the system prompt of one model; users of a product built on models of the same line complain about the templated "You're absolutely right!" The prompts belong to different products; the sources do not claim that one replaced the other.

---

**Return to the main page:**  
[https://generativetriangle.github.io/](https://generativetriangle.github.io/)
