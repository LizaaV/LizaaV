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
set — upstream of the adaptor itself. The project was pair-programmed throughout.

`Rust` · constraint programming · external process invocation

---

## Emotion recognition — Inspirit AI

Compared four approaches to five-class facial emotion recognition across two feature
representations: KNN and logistic regression on facial-landmark distances, MLP and CNN on
raw pixels. The CNN reached 66% accuracy, 18 points above the MLP on identical input.
Presented the methodology and results to the cohort.

`Python` · supervised learning · CNNs

---

## Other work

Data science at Southampton FC's Analysis Unit, applying machine learning to league and
player-tracking data. Leading a small game development team building published maps for various major game platforms. 
Most of this work is private — commercial or confidential.

Contact for more information: liza.vasiljevic@gmail.com

---

[LinkedIn](https://www.linkedin.com/in/jelisavetavasiljevic)
