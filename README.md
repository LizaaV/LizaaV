# Liza Vasiljevic

Third-year Computer Science student at the University of St Andrews.
Interested in systems programming, constraint solving, data science, AI and machine learning.

---

## Conjure Oxide — Savile Row solver adaptor

Undergraduate research project (VIP) supervised by Prof. Özgür Akgün on
[Conjure Oxide](https://github.com/conjure-cp/conjure-oxide), a Rust
reimplementation of the Conjure constraint modelling toolchain.

With [Alex Faquet](https://github.com/AlexFaquet), I added Savile Row as a
selectable solver backend ([PR #1654](https://github.com/conjure-cp/conjure-oxide/pull/1654)).
The adaptor covers the full pipeline — models are serialised to a temporary
Essence′ file, passed to Savile Row as an external process, and solutions
parsed back into Conjure Oxide's internal format.

I also built a 27-model integration test suite validated against Minion, and
traced the remaining failures to Minion-specific rewrites in the shared rule
set — upstream of the adaptor itself. 

The project was pair-programmed throughout.

`Rust` · constraint programming · external process invocation

---

## Nature-inspired reasoning in LLMs

Ongoing research with Prof. Ljubiša Bojić, investigating how nature-inspired
reasoning strategies affect LLM performance across diverse tasks and models.
Currently working on experimental design — identifying confounds and refining
controls for evaluation.

No public output yet.

---

## Data science — Southampton FC

Internship with Southampton FC's Analysis Unit, applying machine learning to league
and player-tracking data to identify team strengths and weaknesses and the factors
influencing match outcomes. Processed tracking data into match representations
supporting recruitment, injury-risk analysis and tactical pattern detection.
Delivered analytical reports adopted internally, and was invited to return.

The work is confidential, so nothing here is public.

`Python` · machine learning · data analysis

---

## Emotion recognition — Inspirit AI

I compared four approaches to five-class facial emotion recognition across two feature
representations: KNN and logistic regression on facial-landmark distances, MLP and CNN on
raw pixels. The CNN reached 66% accuracy, 18 points above the MLP on identical input.
Presented the methodology and results to the cohort.

`Python` · supervised learning · CNNs

---

## AI-driven game studio

Founded and lead an AI-driven game development studio, built on in-house AI
systems covering Research, Development, Marketing and Community. The systems are
platform-agnostic and designed to compound — outcomes feed back into future
decisions rather than resetting with each project. They share a set of invariants
covering ownership of state, provider independence, reproducibility and
verification, enforced in the schema where they can be.

The work is commercial and therefore confidential, so none of it is public.

`TypeScript` · `PostgreSQL` · system architecture · LLM pipelines

---

[LinkedIn](https://www.linkedin.com/in/jelisavetavasiljevic) · liza.vasiljevic@gmail.com
