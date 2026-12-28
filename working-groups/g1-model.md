# G1 Model

> [!NOTE]
> Roles on this page are not an official appointment: self-determined, a proposal for further review, temporary, and to be clarified later based on contribution.

[All groups](README.md) · [Status](#status) · [Deliverables](#deliverables) · [Open questions](#open-questions) · [Options](#options-on-the-table) · [Resources](#resources) · [Where to talk](#where-to-talk) · **[How to help now](#how-to-help-now)**

In the roles document of 27.12, which is a proposal, G1 chooses the base model for continued pretraining and the architecture of the small model, and runs the trainings (roles document, 27.12). <!-- P34 --> In the roles sheet the closest department is 02 Foundation Model Research. Distributed training also touches sheet department 04, which this repo places under [G3](g3-compute.md) (roles sheet). Data and tokenizer belong to [G2](g2-data.md), measuring to [G4](g4-evaluation.md).

**New here?** [How to help now](#how-to-help-now) · [Where to talk](#where-to-talk)

Draft, as of 28.12.2026 (evening). Everything here is provisional. RAI is in formation. Sources are in brackets.

## Status

- **People:** sheet department 02 lists 6 people; 3 of their 8 allocations are marked "confirmed" in the draft sheet (self-claimed; nobody is appointed) (roles sheet, 28.12 evening).
- **Coordinator:** nobody appointed. The 27.12 roles document proposed one, to be confirmed (roles document, 27.12). The draft sheet now lists one self-proposed co-lead in department 02 (roles sheet, 28.12 evening). No candidacy for G1 coordinator was seen in the chat up to 28.12. <!-- T116 -->
- **Interim coordinators:** to be chosen on 29.12: open candidacies, then consensus or a quick vote (framework, 28.12; proposed). A later agenda proposal lists it for 4 January (chat, 28.12). <!-- P147 T116 T124 P181 T147 -->
- **Roles in the sheet that fit this group:** pre-training engineer, AI model researcher, academic researcher (also under department 05), fine-tuning engineer (under departments 02 and 06), post-training and alignment specialist; all except AI model researcher are marked "proposed"; all are self-claimed drafts (roles sheet, 28.12 evening).
- The sheet counts 1 needed place for every role, as a placeholder until the real need is entered (roles sheet, 28.12 evening).
- **Who decides (proposed):** in the roles document, central coordination answers for choosing the model and architecture; G1 does the work; G2, G3, G4 and G6 are consulted. State: proposed; the decision table as a whole is contested (roles document, 27.12). <!-- R37 P158 -->

## Deliverables

- By 4 January (Sprint 01): a technical proposal on the model architecture. No proposal was reported in the chat up to 28.12; a member said they had started an architecture discussion on Discord, and later on 28.12 a member started one on each decision and the options by model purpose (chat, 28.12). <!-- T89 AS242 T149 T182 -->

**Later**

- By 20 January, with G2 and G4: a technical strategy (base model, architecture, tokenizer, evaluation criteria). Proposed; the order is questioned, see below (roles document, 27.12). <!-- T132 AS286 -->
- By 31 January: a comparison of 2 to 3 open models, and the configuration of a first 100M-parameter model ("RAI-100M") (roles document, 27.12). <!-- AS288 -->
- February: RAI-100M trained end to end, as a test of the whole chain. Proposed; contested (roles document, 27.12). <!-- AS289 T7 P164 -->

These dates come from the roles document of 27.12. As a calendar they are outdated: the organizer's framework of 28.12 sets a calendar up to 4 January, plus 1 March, and does not include them; see [decisions, item 14](../decisions.md#14-pace-and-calendar). <!-- P164 -->

## Open questions

Open or partly answered first.

- **Open.** What is the model for (code in Romanian, translation, cultural meaning, which users)? Asked on 28.12 with no direct answer (chat, 28.12). <!-- Q218 AS360 -->
- **Open.** Are the public corpora enough to train from scratch? Contested: one member said so for 2B and 10B, another that they are not; the first then meant only what scaling laws need (chat, 28.12). <!-- Q217 AS358 AS361 -->
- **Open.** Does training on Romanian alone work? Contested (chat, 28.12). <!-- Q222 AS366 -->
- **Open.** Is Neurograf's teacher model outdated, and would a newer open model do better? Contested (chat, 28.12). <!-- Q219 AS362 AS363 -->
- **Open.** Is 8B parameters the final target size? A member proposed noting it; no size is approved (chat, 28.12). <!-- Q141 -->
- **Open.** Why is G1 not the one accountable for the architecture in the proposed decision table? (chat, 27.12) <!-- Q116 AS192 -->
- **Open.** When is the first public model: June or December 2027? The plans disagree (roles document, 27.12). <!-- T137 AS290 AS295 P165 -->
- **Open.** Is Olmo (a fully open model) suitable for Romanian? (chat, 27.12) <!-- Q99 -->
- **Open.** Has anyone tested EuroLLM 22B or 9B? (chat, 27.12) <!-- Q100 -->
- **Open.** What from-scratch training experience the group has is not yet documented (chat, 27.12). <!-- Q30 T24 -->
- **Open.** Data, tokenizer and architecture decisions were flagged as still to be made (chat, 28.12). <!-- Q161 -->
- **Partly.** What does RAI add over existing Romanian models, and is the problem still unsolved? Answered with the mission (our own capability); no model-by-model comparison yet (chat, 28.12). <!-- Q38 Q150 -->
- **Partly.** Should RAI attach to one of the existing Romanian projects? The organizer says collaborate and build on them; no decision (chat, 28.12). <!-- Q110 -->
- **Partly.** Have the OpenLLM-Ro and LLMic teams been contacted? The plan is to invite them; no contact reported (chat, 27.12). <!-- Q18 Q97 -->
- **Partly.** What would people pay a Romanian model to do? Ideas: speech-to-text, traceable output for regulated industries; others see an academic effort (chat, 28.12). <!-- Q181 -->
- Answered, as members' claims: why train from scratch at all (capability and sovereignty, alongside fine-tuning) (chat, 27.12). <!-- Q3 Q20 Q19 -->
- Answered, as claims: how fast a 2B model could work depends on the architecture, chosen after a comparison (chat, 28.12). <!-- Q133 Q134 -->
- Answered, as claims: mixture-of-experts (MoE) is cheaper at equal quality, but on small models dense can be better (chat, 27.12). <!-- Q88 -->
- Answered: Neurograf's code is on Hugging Face; its changes to the nanochat training code are small (chat, 27.12). <!-- Q125 Q128 -->
- Answered, as a member's claim: how did Neurograf do in a member's tests? Interesting but needs work; rather rigid in expression; exploratory tests, results documented, to be shared (chat, 28.12). See [G4](g4-evaluation.md). <!-- Q209 Q210 T170 -->

## Options on the table

### Direction

- **Two tracks in parallel:** continue training an open model for quick results, and train a small model of our own from zero (100M, then 1B, then 3B) (chat, 27.12 and 28.12). <!-- P28 P19 AS49 AS50 AS231 -->
  - State: proposed by the organizer and restated on 28.12; still argued.
  - For: useful results early, and own know-how.
  - Against: a member argued that credibility in the EU needs training from zero, not adapting an American or Chinese model.
- **Fine-tune existing models only** (chat, 27.12). <!-- P2 AS6 AS9 AS8 AS17 AS27 -->
  - State: contested.
  - For: training from zero takes much time and money; a fine-tuned European model is an EU option.
  - Against: it does not build the capability to make models.
- **From zero only** (chat, 27.12). <!-- P60 AS154 AS38 AS119 -->
  - State: contested.
  - For: credibility in the EU and clear provenance.
  - Against: very costly; existing work would be left unused.
- **Start from Neurograf** (a Romanian family trained from zero) (chat, 27.12 and 28.12). <!-- P63 P97 P182 AS200 AS205 AS326 AS47 T72 -->
  - State: contested.
  - For: models, tokenizer and corpus already exist, and RAI could add independent evaluation, cleaner data, longer context and checked instruction data.
  - Against: no choice without a comparison; the architecture should be debated; the licence and origin of its translated corpus were raised: opt-outs were said to be checked, the translation model's terms were not answered. <!-- Q66 -->
  - Tested (reported 28.12 evening): a member found it rather rigid in expression in exploratory tests (results to be shared); another member said pretraining gives knowledge and SFT gives the user interface, and described SFT as the hard part (see [G2](g2-data.md)). <!-- T170 Q210 PR63 -->
- **Continued pretraining as Bulgaria did with BgGPT** (from Gemma) (chat, 27.12 and 28.12). <!-- P13 AS33 AS34 AS250 AS315 R139 -->
  - State: supported as the quick track, contested as the main aim.
  - For: a working example with public use.
  - Against: it had large funding, and it is an adapted model.
- **Niche models** of 16B to 30B, very specialised (chat, 27.12). <!-- P23 AS42 T14 -->
  - State: no reaction.
  - For: less competition, more likely to be noticed.
  - Against: nothing said.
- **Clients first,** then a model with Romanian specialities (law, administration, tax) (chat, 28.12). <!-- P170 AS316 AS319 PR45 -->
  - State: contested.
  - For: someone has to carry the costs.
  - Against: this is an academic, open effort.

### Size

- **100M, 1B, 3B ladder** (chat, 27.12 and 28.12). <!-- P27 P7 AS23 AS51 AS234 AS240 AS304 AS216 -->
  - State: proposed by the organizer.
  - For: prove the group can do the whole chain end to end, and cost a very small model before scaling.
  - Against: 100M is too small to be useful; even 2B is weak.
- **A dense 3B first, then a 24A3B mixture-of-experts** for knowledge, with about 5 ZettaFLOP estimated for the dense one (chat, 28.12). <!-- AS359 -->
  - State: one member's estimate, no reaction.
- **8B as the goal** (chat, 28.12). <!-- P106 AS225 AS226 T82 -->
  - State: proposed, supported by a second member, not approved.
  - For: seen as the best size for a small but capable model.
- **10B dense model** ("RAI-10B"): own Romanian tokenizer, 8K context extendable to 32K, GQA, RoPE, RMSNorm and SwiGLU (plan images, 27.12). <!-- AS296 AS297 AS298 AS299 AS292 -->
  - State: a first proposal in the organizer's planning images (27.12); contested by the other sizes and by the line that experiments should decide.

### How to choose the architecture

- **Criteria first, then a small comparison on the same data and tests** (chat, 27.12 and 28.12). <!-- P93 AS217 AS228 AS236 AS255 Q135 Q142 Q144 -->
  - State: the organizer says size, architecture and training strategy will be set by experiments. A member proposed comparing a small Neurograf checkpoint, an Olmo 1B and own variants from 100M.
- **Small ablation studies of known components** (SwiGLU, RoPE or PoPE, YaRN, cache compression, delta attention), keeping it current and safe to scale rather than research-heavy (chat, 28.12). <!-- P108 AS230 AS237 T86 Q140 -->
  - State: proposed.
  - Against: a comparison of whole models is still needed; the use case should be picked before the ablations.
- **Order of training work:** raw pretraining first, then post-training (SFT) and reinforcement learning (RL). One view: for light agent tasks, RL matters more than architecture (chat, 28.12). <!-- AS327 -->
  - State: discussed, not decided.
- **Dense or MoE** (chat, 27.12). <!-- AS166 AS167 AS168 -->
  - State: contested.
  - For MoE: fewer active parameters per token.
  - For dense: can be better on small models; MoE pays off at large scale.
- **One model or several** (chat, 28.12). <!-- AS322 AS323 P186 -->
  - State: contested.
  - For one: several models make no financial sense; put all resources into one good one.
  - For several: duplication is normal in open source and the better one can be chosen.
- **Timing.** The plan fixes the architecture by 20 January but knows the resources only by 31 January; a member called this the wrong order (chat, 27.12). <!-- AS189 PR35 -->

## Assumptions to check

- What works at small scale (100M to 1B) largely holds on the way to 8B, except where scale changes the result (for example MoE versus dense). Contested: 100M was called too small (chat, 28.12). <!-- AS227 -->
- Current open models are not good enough in Romanian. Contested (chat, 27.12 and 28.12). <!-- AS80 AS88 AS244 AS70 -->
- Existing Romanian teams will join and allow reuse. No reply from the OpenLLM-Ro or LLMic teams is reported (chat, 27.12). <!-- AS48 -->
- Neurograf v1 is described as an experimental demonstrator, not a production system; this was disputed in the chat. Unverified (chat, 27.12). <!-- AS185 AS122 AS72 -->
- Neurograf's base models are 160M, 560M, 1.5B, 3.2B and 6B, the largest 6B, with Instruct and Translate versions (Hugging Face page, checked 28.12). A pipeline diagram of the project, shared on 28.12, shows the same five base models, pretrained on 131B tokens (about 20 tokens per parameter for the 6B, as a member noted), plus two embedding models (160M and 560M) and assistant models of 1.5B, 3.2B and 6B (chat, 28.12). <!-- AS326 AS202 R156 AS349 AS344 AS342 -->
- Neurograf v1 is not competitive yet and a bigger model on more data is needed (chat, 27.12). <!-- AS83 AS76 -->
- Romanian may follow a different scaling rule from English (about 22 tokens of data per parameter). Contested (chat, 27.12). <!-- AS94 R59 -->
- The group has the competence to build a model, as the organizer said (chat, 27.12). <!-- AS25 AS18 Q11 Q12 -->
- LLMic is a 3B model trained from zero, under Apache 2.0 (chat, 27.12). <!-- AS32 -->
- Some OpenLLM-Ro models carry a non-commercial licence (chat, 27.12). <!-- AS184 -->
- One small end-to-end success will build momentum (chat, 27.12). <!-- AS40 AS54 -->

## Known problems

- No short reading list on earlier Romanian work; one was asked for on 28.12 (chat, 28.12). <!-- PR72 T184 -->
- The basic route (from zero, fine-tune, or build on a Romanian model) is still argued (chat, 28.12). <!-- PR2 -->
- No agreement on model size, starting with whether 100M is worth training (chat, 28.12). <!-- PR40 -->
- No agreed use case or problem the model should solve (chat, 28.12). <!-- PR12 PR14 AS37 P15 P185 -->
- Few members are known to have trained a model end to end (chat, 28.12). <!-- PR5 -->
- A base or architecture could be picked without a fair comparison; the organizer has since said evidence will decide (chat, 28.12). <!-- PR38 -->
- Contact with the OpenLLM-Ro and LLMic teams is not reported, so work may be done twice (chat, 28.12). <!-- PR9 AS282 P31 -->

## Resources

- [Neurograf](https://huggingface.co/Neurograf): Romanian models trained from zero, tokenizer, pipelines. A pipeline diagram of the project, shared on 28.12: RoSfera corpus of about 630 GB; an 80k BPE tokenizer; pretraining on 131B tokens; base models of 160M, 560M, 1.5B, 3.2B and 6B; two embedding models (160M and 560M); SFT on about 500k synthetic instructions; about 10 ZettaFLOP over 3 months, on two servers with 4 and 8 H100 GPUs; a stage 2 that translates FineWeb-Edu into Romanian with the 6B model, for 350 to 400B more tokens (in progress, first 35 GB released) (chat, 27.12 and 28.12). <!-- R29 R68 R156 AS100 AS349 R171 -->
- LLMic (Politehnica Bucharest): 3B bilingual Romanian and English model (chat, 27.12; no link shared). <!-- R23 -->
- [OpenLLM-Ro](https://huggingface.co/OpenLLM-Ro): Romanian versions of open models, for example [RoLlama3.1-8b-Instruct](https://huggingface.co/OpenLLM-Ro/RoLlama3.1-8b-Instruct) (chat, 27.12). <!-- R22 R30 AS31 AS172 AS173 AS82 -->
- [Olmo](https://allenai.org/olmo), fully open (chat, 27.12). <!-- R108 -->
- [Soofi](https://huggingface.co/Soofi-Project), a German dense 30B released as open source, not only weights; [pretraining code](https://github.com/soofi-project/Soofi-Pretraining) (chat, 27.12). <!-- R109 AS177 -->
- [EuroLLM 22B and 9B](https://huggingface.co/blog/eurollm-team/eurollm-22b) (chat, 27.12). <!-- R110 -->
- Other base or reference models named: Mistral, Gemma, Llama, gpt-oss, BgGPT, RoBERT, older Romanian 360M models (chat, 27.12 and 28.12; links not listed here). <!-- R8 R25 R107 R50 R24 R51 R132 -->
- [Neurograf v1 paper](https://arxiv.org/pdf/2610.13134), named as reading before design (chat, 28.12). <!-- R68 AS364 -->
- nanochat, the training code Neurograf used with small changes (chat, 27.12; no link shared). <!-- R103 AS206 -->
- [A paper recommended for its methodology and some of its curated base data](https://arxiv.org/abs/2501.07124), arXiv 2501.07124 (chat, 27.12). <!-- R101 -->
- Also shared: a public online gallery of LLM architectures, material on looped transformers, and a member's own architecture experiment, still in training (chat, 27.12 and 28.12; personal links are not listed here). <!-- R130 R86 R85 R90 R127 AS128 -->

## Skills wanted

- Pre-training from zero, and someone who has taken part in distributed training of a large model (chat, 27.12). <!-- AS301 AS18 Q34 P29 T23 -->
- Post-training and alignment (SFT, DPO): a role to cover in the 27.12 roles document; in the draft sheet one person is now self-proposed for it (roles document, 27.12; roles sheet).
- Offered on 28.12 by a new member: help with architecture, data and evaluation, with experience from very small CPU-only experiments (chat, 28.12). <!-- T180 AS353 -->

## Where to talk

- Discord by working group: https://discord.gg/kBUnDrbmE9, forum #g1; on 28.12 its creator pointed the architecture discussion from the main chat to a G1 thread there. For the whole community, by working group, as its creator said; pinned in the main group. State: in use; not chosen by the group. (chat, 28.12) <!-- R153 R160 T149 -->
- Comparing technical solutions and coordinating first experiments are named tasks of the self-formed interim technical committee (a list, not elected), provisional until 1 March 2027 (committee document) and still accepts new members (chat, 28.12). <!-- T125 P167 Q190 -->
- How to join a group at all: [index](README.md).

## How to help now

- The Sprint 01 architecture proposal, due 4 January, has no owner yet (chat, 28.12). <!-- T89 -->
- A member asked everyone to read and try the existing Romanian work (LLMic, Neurograf, OpenLLM-Ro) before proposing (chat, 28.12). <!-- T87 -->
