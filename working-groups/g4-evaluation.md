# G4 Evaluation

> [!NOTE]
> Roles on this page are not an official appointment: self-determined, a proposal for further review, temporary, and to be clarified later based on contribution.

[All groups](README.md) · [Status](#status) · [Deliverables](#deliverables) · [Open questions](#open-questions) · [Options](#options-on-the-table) · [Resources](#resources) · [Where to talk](#where-to-talk)

G4 sets how progress is measured, independently of those who train (roles document, 27.12). <!-- P160 P34 --> In the roles sheet this is department 05 Evaluation & Benchmarking (roles sheet). The self-formed interim technical committee (a list, not elected) has its own task of setting evaluation criteria and comparing technical solutions (committee document). <!-- T125 P167 -->

**New here?** [Where to talk](#where-to-talk) · [How to join a group](README.md)

Draft, as of 29.12.2026, 19:54 Romania time, with a few later items dated where they appear. Everything here is provisional. RAI is in formation. Sources are in brackets.

## Status

- **People:** sheet department 05 lists about 15 people; 2 are marked "confirmed" in the draft sheet (self-claimed; nobody is appointed) (roles sheet, 29.12).
- **Coordinator:** nobody appointed. The draft roles sheet lists a self-proposed lead and co-lead for department 05 (roles sheet, 29.12). On 29.12 a member asked who approves an allocation; an admin replied that a member had self-proposed as evaluation lead and suggested asking them about their repository (chat). The 27.12 roles document proposed a coordinator, to be confirmed (roles document, 27.12). <!-- T116 T193 Q242 -->
- **Interim coordinators and leads:** the framework of 28.12 proposed choosing interim coordinators on 29.12, and none was chosen in the chat by then. An admin's recap says each development area and fundraising needs a Lead, to be voted on merit, and that own initiative often wins; on 29.12 an admin said no leads are confirmed yet. A later agenda proposal lists coordinators for 4 January (framework, 28.12; chat, 28 and 29.12). <!-- P147 T116 T124 P181 T147 P213 Q242 AS375 T193 -->
- **Who decides (proposed):** in the roles document, G4 answers for and carries out the validation of results; G1, G2 and G6 are consulted. State: proposed; the decision table as a whole is contested (roles document, 27.12). <!-- R37 P158 -->
- **Roles in the sheet:** AI evaluation engineer, benchmark specialist, and a new one, human evaluation and alignment specialist; the department also lists an academic researcher and an NLP specialist who appear in other departments too; mostly marked "proposed", all self-claimed drafts (roles sheet, 29.12).
- **Open roles:** none in the sheet. It counts 1 needed place for every role, as a placeholder (roles sheet, 29.12).
- **First benchmarks:** a member reported running first benchmarks and offered a short test set proposal for 4 January (chat, 27.12). <!-- T58 AS201 R95 -->
- **Tests reported, 28.12 evening:** a member reported exploratory tests of Neurograf: interesting but needs work, rather rigid in expression; results and test configuration documented, to be shared. The same member reported methodology issues in the benchmarks of an OpenLLM-Ro fork, to be clarified before relying on its scores. State: results not shared yet (chat, 28.12). <!-- T170 Q209 Q210 AS348 -->
- **A published suite (29.12):** a member published, and posted in the group, an evaluation and AI-safety suite for Romanian (Apache 2.0) with 100 probes run 3 times each plus 108 diacritics pairs, and a leaderboard on Hugging Face; not linked here. State: published by one member, not adopted by the group; not checked by us (chat, 29.12). <!-- R212 R213 AS410 T227 -->
- **An environment being prepared (29.12):** a member said they have been building a local, model-independent environment for inference, testing and evaluation, and intend to open it to the community after an audit; their roadmap says real inference and model performance are not yet validated (chat and document, 29.12). <!-- R129 AS388 P227 T203 -->
- **A repository in the organisation (29.12):** [`evaluation`](https://github.com/Romanian-AI-Initiative/evaluation), posted in the G4 forum, for reproducible evaluation and native Romanian benchmarks; its project board is not public and is for organisation members (Discord, 29 and 30.12; public GitHub page, checked 30.12).

## Deliverables

- By 4 January (Sprint 01): an evaluation method and first benchmarks. State: set by the organizer for Sprint 01, not voted (chat, 28.12). <!-- T92 -->
- In a member's strategy plan (a proposal, nothing voted; not public): a public set of Romanian questions with a checkable answer and source, starting with legal Romanian and first comparing existing models; a pilot of 20 questions on 3 models by 31 January and, if it works, 100 checked questions by 1 March; a lawyer, a linguist and an evaluation engineer, and no pilot without an active lawyer by 18 January; whoever writes a question does not check it, and whoever trains a model does not evaluate it; the person responsible is "to be chosen" (strategy plan, 28.12). <!-- P219 AS379 AS381 R192 T197 -->
- In a member's technical roadmap (a discussion document): first evaluation tasks reviewed by G4 among the targets for 4 January, with no model or score promised by then (chat, 29.12). <!-- P239 T204 R202 -->

**Later**

- By 20 January: evaluation criteria, as part of the technical strategy with G1 and G2 (roles document, 27.12; proposed). <!-- T132 AS286 -->
- By 31 January: a list of Romanian benchmarks and reference results on existing models (roles document, 27.12; proposed). <!-- AS288 -->

These dates come from the roles document of 27.12. That plan is outdated as a calendar; the organizer's framework of 28.12 proposes a faster sprint calendar (framework, 28.12; proposed). See [decisions, item 14](../decisions.md#14-pace-and-calendar). <!-- P164 -->

## Open questions

Open or partly answered first.

- **Partly.** What is the goal, and what is out of scope? On 29.12 the organizer stated a generalist, multilingual model able to reason, program and work as agents, competitive internationally, reached in stages (see [G1](g1-model.md)); success for a first version and what is out of scope are not answered (chat, 28 and 29.12). <!-- Q197 AS333 Q236 Q237 P230 -->
- **Open.** Is there a list of 3 to 5 concrete tasks the model must do very well at launch? Proposals only: following instructions, reasoning, knowledge about Romania, language accuracy, and saying when it lacks information (chat, 29.12). <!-- Q238 P228 T202 -->
- **Partly.** What would a RAI model add over existing ones, and is the problem still unsolved? Partial answers given: a capability made in Romania, independent evaluation, clean data; no comparison with existing models yet (chat, 27 and 28.12). <!-- Q38 Q150 -->
- **Open.** Is Neurograf's published Romanian benchmark valid? A member questioned its older baselines, possible contamination and the lack of a reasoning test; no answer on contamination (chat, 28.12). <!-- Q224 AS367 -->
- **Open.** Has anyone tested EuroLLM 22B or 9B, or Olmo, on Romanian? (chat, 27.12) <!-- Q100 Q99 -->
- **Open.** Should checking and monitoring be built in from the start, as regulated industries need? (chat, 28.12) <!-- Q183 -->
- Answered, as members' claims: is there a Romanian test set? At first only a quiz-show question set; later the OpenLLM-Ro test harness was pointed to, and on 29.12 a member published a suite of their own (chat, 27 to 29.12). <!-- Q79 R212 -->
- Answered, as claims: how to know which model is better? Small-scale ablations, plus tests and evaluations judged by a model (chat, 28.12). <!-- Q189 -->
- Answered: what else belongs in the comparison criteria? A member added architecture components: activations, positional encoding, cache compression (chat, 27.12). <!-- Q140 -->
- Answered by one member, not decided: agree variants and criteria on 4 January, compare, then choose (chat, 27.12). <!-- Q135 Q142 Q144 -->
- Answered, as a member's claim: how did Neurograf do in a member's tests? Interesting but needs work; rather rigid in expression; exploratory tests, results to be shared (chat, 28.12). <!-- Q209 Q210 -->

## Options on the table

**Test sets**

- **A published Romanian evaluation and safety suite** with a leaderboard (see [Status](#status)). State: published by a member, not adopted (chat, 29.12). <!-- R212 R213 -->
- **A pilot starting with legal Romanian,** from a member's strategy plan (see [Deliverables](#deliverables)). State: proposed, nothing voted (strategy plan, 28.12). <!-- P219 AS379 -->
- **Start from the OpenLLM-Ro evaluation harness.** State: proposed, no objection. For: the Romanian community already built it. Against: nothing said (chat, 28.12). <!-- AS241 T87 -->
- **Related, 28.12 evening:** a member reported methodology issues in the benchmarks of an OpenLLM-Ro fork, to be clarified before relying on its scores. State: claim; results not shared yet (chat, 28.12). <!-- AS348 T170 -->
- **Points raised against a published benchmark:** compare with current models, check overlap between test and training data, and test reasoning. State: one member's critique; not discussed as a rule (chat, 28.12). <!-- AS367 Q224 -->
- **Agree a shared Romanian test set early.** State: proposed, listed for Sprint 01. For: compares existing models, a new model and Neurograf on the same questions. Against: nothing said (chat, 27.12). <!-- P70 T58 AS151 -->
- **Keep part of the data unpublished as a clean test set.** State: proposed, no reaction. For: protects against models having trained on the test. Against: nothing said (chat, 27.12). <!-- P104 -->

**Criteria and method**

- **Evaluation first:** start with criteria and benchmarks, see how existing models do and where they are weak; a member's strategy plan puts it as measure first, then build. State: proposed; others argue for building proofs of concept now (chat, 29.12; strategy plan, 28.12). <!-- P231 P220 AS380 T205 Q248 -->
- **Risk-based evaluation:** acceptance criteria fixed before testing and regressions tracked between versions, since two models with the same score can have very different risk profiles. State: proposed, no reaction (chat, 29.12). <!-- P232 AS417 T208 -->
- **Verifiable results against existing alternatives** as the measure of a first stage, not only a model release. State: proposed by a member; no direct reply (chat, 29.12). <!-- P229 -->
- **Criteria before results, same data and test set, results published, then decide;** a vote if there is still no agreement, open to appeal. State: supported; the organizer says size and architecture will be set by experiments (chat, 27 and 28.12). <!-- P93 P94 T68 AS198 AS270 AS217 -->
- **Candidate criteria** proposed by a member: quality in Romanian on a shared test set, tokenizer, cost in GPU hours, openness (code and data, not only weights), data needed, path to grow. Added by another member: a reasonably current architecture that scales reliably. State: proposed, partly supported; no written criteria yet (chat, 27 and 28.12). <!-- AS223 P99 P108 Q140 AS321 -->
- **Judging by a model.** State: mentioned as a method, alongside tests, in answer to how to know which model is better (chat, 28.12). <!-- Q189 -->
- **Set the metrics, then define and measure what capable means.** State: a member's stance, no reaction (chat, 28.12). <!-- AS333 -->
- **A head-to-head arena between two models.** State: a passing idea (chat, 28.12). <!-- P186 -->
- **A demonstrator that shows several models side by side and saves results.** State: taken up in G5's Sprint 01. It can feed G4 (chat, 28.12). <!-- P117 AS238 AS239 -->
- **Validation built in from development** (evaluation, verification, monitoring), for regulated fields. State: proposed, no reaction (chat, 28.12). <!-- P172 R162 -->
- **An evaluation pipeline, with its own Discord channel.** State: proposed, no direct reaction (chat, 28.12). <!-- P196 T172 -->
- **Evaluate base models and SFT models separately,** each with a clear method, to measure progress rather than compare impressions. State: proposed, no reaction (chat, 28.12). <!-- P195 -->
- **A common format, quality criteria and a reproducible evaluation method for a human-written SFT set.** State: proposed, no reaction; the SFT pilot sits with [G6](g6-language-legal.md) (chat, 28.12). <!-- P195 T169 -->

**Independence**

- **Evaluation is set independently of those who train.** State: in the roles document; supported in the chat (roles document, 27.12; chat, 27.12). <!-- P160 P97 -->
- **Whoever writes a question does not check it, and whoever trains a model does not evaluate it.** State: in a member's strategy plan, proposed, nothing voted (strategy plan, 28.12). <!-- P219 -->

## Assumptions to check

- gpt-oss-120B tested best at writing Romanian and Gemma 4 27B makes systematic errors, per a member's test. Contested: newer open models are said to be good (chat, 28.12). <!-- AS363 -->
- A shared Romanian test set is needed early (chat, 27.12). <!-- AS151 -->
- Current open models make clear errors in Romanian. Contested: a member said enough open-weight models already speak Romanian (chat, 27 and 28.12). <!-- AS80 AS88 AS244 -->
- Models lack Romanian context, for example answering a Romanian legal question with Anglo-Saxon law (a member's claim, unchallenged) (chat, 27.12). <!-- AS107 AS60 -->
- Local AI agents get Romanian number and date formats wrong (a member's claim, unchallenged) (chat, 27.12). <!-- AS152 -->
- A small from-zero model and one built on an existing base can be compared fairly (chat, 27.12). <!-- AS218 -->
- A ranking seen at small size holds at larger size. Contested: a member said 100M is too small; supported by others (chat, 27 and 28.12). <!-- AS227 -->
- EuroLLM is said to cover all EU languages; Romanian quality untested (a member's claim) (chat, 27.12). <!-- AS178 -->
- The benchmarks in an OpenLLM-Ro fork have methodology issues to clarify before relying on the scores (a member's claim, unchallenged; results not shared yet) (chat, 28.12). <!-- AS348 -->
- Outdated: at first only a quiz-show question set was named for testing; later the OpenLLM-Ro evaluation harness was pointed to (chat, 27 and 28.12). <!-- AS153 -->

## Known problems

- No agreed shared Romanian test set to compare models fairly. Being addressed: the method and first benchmarks are G4's Sprint 01 deliverable; on 29.12 a member published a suite and another proposed a pilot, none agreed by the group (chat, 27 to 29.12). <!-- PR29 -->
- A base or architecture could be picked without a fair comparison. Being addressed: the organizer said size and architecture will be set by comparative experiments (chat, 27 and 28.12). <!-- PR38 -->
- No agreed goal or use case; newcomers ask what the goal is and what is out of scope (chat, 27 and 28.12). <!-- PR12 PR55 PR33 -->
- Testing itself is a problem: no shared evaluation pipeline, impressions instead of measurement. Being addressed: proposals above (chat, 28.12). <!-- PR64 -->
- A dispute over Neurograf's results on 28.12 had no agreed test to settle it (chat, 28.12). <!-- PR71 -->

## Resources

- A member's Romanian evaluation and safety suite with a leaderboard, posted in the group; not linked here (chat, 29.12). <!-- R212 R213 -->
- OpenLLM-Ro evaluation harness: https://github.com/OpenLLM-Ro/lm-evaluation-harness (chat, 28.12). <!-- R133 -->
- OpenLLM-Ro models and benchmarks, including baselines such as RoLlama 3.1 8B: https://huggingface.co/OpenLLM-Ro (chat, 27.12). <!-- R22 R30 -->
- Neurograf checkpoints as possible baselines: https://huggingface.co/Neurograf ; its pipeline diagram (posted in the chat, 28.12) shows base models 160M to 6B and assistant (SFT) models of 1.5B, 3.2B and 6B (chat, 27.12 and 28.12). <!-- R29 AS349 -->
- EuroLLM: https://huggingface.co/blog/eurollm-team/eurollm-22b ; Olmo: https://allenai.org/olmo (chat, 27.12). <!-- R110 R108 -->
- A quiz-show question set (size and licence unknown) (chat, 27.12; no link shared). <!-- R99 -->
- A member's note on Romanian number and date format errors (chat, 27.12; personal link not listed). <!-- R96 -->
- [Neurograf v1 paper](https://arxiv.org/pdf/2610.13134), whose benchmark was questioned (chat, 28.12). <!-- R68 -->
- Methods linking regulation to evidence were mentioned as relevant to AI Act work. (chat, 28.12) <!-- R162 -->
- Evaluation tooling examples were offered by members (chat, 28.12). <!-- R167 T164 -->

## Skills wanted

- Role descriptions in the sheet: metrics, observability, model testing (AI evaluation engineer); Romanian test sets and benchmarks (benchmark specialist). The sheet marks AI evaluation skills as covered, with no free places in these roles (roles sheet).
- Offered: legal evaluation of model answers in Romanian, and medical-domain data and evaluation (chat, 27 and 28.12). <!-- T156 R43 AS67 -->
- Offered on 29.12: model safety and evaluation experience, and help with G4, by members (chat). <!-- T199 T227 T201 -->

## Where to talk

- Discord by working group: https://discord.gg/kBUnDrbmE9, channel #g4 (`g4-evaluare-si-benchmark-uri`). For the whole community, by working group, as its creator said; pinned in the main group. State: in use; not chosen by a group vote. An admin's recap names it for targeted communication, and the main group has been admins-only since 29.12, with other discussion pointed to Discord. (chat, 28 and 29.12) <!-- R153 T192 T231 -->
- Evaluation criteria: also the self-formed interim technical committee (committee document); a member on its list said it still accepts new members (chat, 28.12). <!-- T125 -->
- How to join a group at all: [index](README.md).
