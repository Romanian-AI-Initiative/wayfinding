# What the plans rest on

Draft for review. RAI is **in formation**: no legal form, plans are proposals. This page lists the assumptions, claims, estimates and targets that the plans and discussions lean on, up to 29.12.2026, 19:54 Romania time. **All numbers are as stated by their source and unverified.** Dates in source brackets follow the chat export, an hour behind Romania time, so messages sent just after midnight Romania time can show the previous day. The strategy plan, technical roadmap and funding pitch cited here were posted in the chat and are not public.

- **Kind.** claim: stated as fact and checkable. estimate: a number for cost, time or size. target: a goal stated as if fixed. premise: unstated or assumed, but a plan rests on it. stance: a position a member states.
- **State** is only what happened in the discussion. unchallenged: nobody objected. supported: someone agreed (**not** that it was checked). contested: someone disagreed. corrected. outdated.

**Contents**

- [Eleven assumptions in more detail](#eleven-assumptions-in-more-detail) (11)
- [All other assumptions, by topic](#all-other-assumptions-by-topic) (about 350)
  - [Why, and what RAI adds](#why-and-what-rai-adds) (about 30)
  - [Model, architecture, size](#model-architecture-size) (about 50)
  - [Evaluation](#evaluation) (about 20)
  - [Data and tokenizer](#data-and-tokenizer) (about 45)
  - [Compute](#compute) (about 55)
  - [Applications and demonstrator](#applications-and-demonstrator) (about 10)
  - [Decisions and governance](#decisions-and-governance) (about 30)
  - [People, roles, volunteers](#people-roles-volunteers) (about 35)
  - [Tools and channels](#tools-and-channels) (about 15)
  - [Legal, licences, entity](#legal-licences-entity) (about 20)
  - [Money, partners, business](#money-partners-business) (about 20)
  - [Dates and timeline](#dates-and-timeline) (about 20)

## Eleven assumptions in more detail

Picked while compiling this page; neither the choice nor the order is a group decision or a ranking.

### 1. GPU access will come; only who has it is open

- **Why it matters now:** Nothing is allocated; every plan needs it.
- **Kind and state:** premise; contested: nothing is allocated, and Romania is said to have too few GPUs. On 29.12 members reported B200 servers in Cluj and offered GPU brokerage and servers; no allocation was announced

(chat, 27.12 and 29.12) <!-- AS5 AS391 AS392 AS403 -->

### 2. EuroHPC gives free GPU hours (up to 50,000 on Fast Lane) to an AI SME or through a host university

- **Why it matters now:** No host or eligibility confirmed; no legal entity.
- **Kind and state:** premise; contested: needs a coordinating institution. On 29.12 an ICI Bucharest representative said an entity must apply, with not many strict criteria

(chat, 27.12 and 29.12) <!-- AS52 AS414 -->

### 3. A critical mass and a serious initiative will bring official support and money

- **Why it matters now:** No funder; one plan image budgets 450,000 EUR including a paid team (unverified), and a funding pitch of 29.12 asks for 10 million EUR over 2 to 3 years (the pitch's own estimate).
- **Kind and state:** premise; supported

(chat, 27.12; funding pitch, 29.12) <!-- AS12 AS395 -->

### 4. Romanian text is too scarce, so translation fills the gap

- **Why it matters now:** 200 Gb (unit as written, not confirmed), 630 Gb (RoSfera; 635 GB in the committee document) and about 300B tokens (LLMic) are not reconciled (all unverified); translation quality and licence unchecked.
- **Kind and state:** premise / estimate; supported, and contested: other data figures, and data said to be easy to find

(chat, 27.12) <!-- AS95 AS76 -->

### 5. Open models are not good enough in Romanian

- **Why it matters now:** No shared test run yet.
- **Kind and state:** claim; supported, and contested: another member says enough of them speak Romanian

(chat, 27.12) <!-- AS80 -->

### 6. LLMic, OpenLLM-Ro and Neurograf will join and allow reuse

- **Why it matters now:** Reuse of models, data and benchmarks depends on it.
- **Kind and state:** premise; supported in the chat

(chat, 27.12) <!-- AS48 -->

### 7. What works at 100M to 1B holds at 8B (except where scale changes results)

- **Why it matters now:** The comparison plan depends on it; untested.
- **Kind and state:** premise; contested: 100M is said to be too small; support also given

(chat, 27.12) <!-- AS227 -->

### 8. Volunteers will deliver over New Year week

- **Why it matters now:** The draft roles sheet shows about 10 of about 75 placements marked "confirmed" (self-claimed; nobody is appointed), 29.12 (earlier copies: about 10 of about 50 on 28.12 evening, about 5 of 40 on 28.12 morning). See [skills and gaps](skills-and-gaps.md#the-sheet-at-a-glance).
- **Kind and state:** premise; supported, and contested: few can commit, haste spoils the work

(chat, 28.12; roles sheet, 29.12) <!-- AS243 R58 -->

### 9. Members' firms can bring machines and pre-training experience

- **Why it matters now:** The organizer lists such firms among industrial partners that expressed availability, and lists pre-training experience as missing.
- **Kind and state:** claim; unchallenged; no capacity confirmed

(chat, 27.12) <!-- AS26 -->

### 10. Neurograf's figures are a sound basis for sizing RAI's compute

- **Why it matters now:** It would size any GPU application.
- **Kind and state:** premise; contested: Neurograf's published figures (compute, tokens implied, all Romanian material) were questioned in the chat as not adding up; a pipeline diagram of the project, shared on 28.12, restates them (131B tokens; about 10 ZettaFLOP over 3 months on two servers with 4 and 8 H100 GPUs); on 28.12 a member put the compute nearer 5 ZettaFLOP; not checked independently

(chat, 27.12 and 28.12) <!-- AS162 AS170 AS349 AS362 -->

### 11. Continued pretraining of an open model gives quick results useful to industry, education and administration

- **Why it matters now:** The first direction rests on it; no user has been asked.
- **Kind and state:** premise; contested: not adapting a model just to relabel it. A funding pitch of 29.12 names institutions, town halls and banks as first users; it names no letter or contact

(chat, 27.12; funding pitch, 29.12) <!-- AS49 AS397 -->

## All other assumptions, by topic

### Why, and what RAI adds

| Assumption and source | Kind and state |
| --- | --- |
| Fine-tuning a model from Mistral, which has the funding, would give an EU-made model. (chat, 27.12) <!-- AS9 --> | claim<br>contested: relabelling an adapted model is not the goal |
| Together the group can build something valuable that goes beyond fine-tuning existing models. (chat, 27.12) <!-- AS27 --> | premise<br>contested: open-weight models already speak Romanian |
| OpenLLM-Ro has gathered people making open Romanian models since 2024. (chat, 27.12) <!-- AS31 --> | claim<br>supported |
| A model built entirely in Romania could help publicity. (chat, 27.12) <!-- AS35 --> | premise<br>contested: aim at a real use case |
| A model trained from zero can still end up with no impact; it is at most the cherry on top. (chat, 27.12) <!-- AS38 --> | premise<br>unchallenged |
| One end-to-end success, even small, will make the effort snowball. (chat, 27.12) <!-- AS40 --> | premise<br>unchallenged |
| Size is not the aim; the aim is to complete one model of the group's own, start to finish. (chat, 27.12) <!-- AS54 --> | target<br>supported |
| Building AI in Romania also needs language, culture, law and strategy skills, beyond engineering. (chat, 27.12) <!-- AS58 --> | premise<br>supported |
| A Romanian model matters culturally; without local models, people may come to think through the framing of foreign ones. (chat, 27.12) <!-- AS60 --> | premise<br>supported |
| RoLlama 3.1 8B Instruct already exists, so RAI must show what it adds over it. (chat, 27.12) <!-- AS70 --> | premise<br>contested: a sovereign project is needed |
| RAI will not be only for Romanians or only a Romanian-language model, as Mistral is not only for the French. (chat, 27.12) <!-- AS79 --> | target<br>supported; restated by the organizer on 29.12 |
| A more ambitious goal may make it easier to rally people. (chat, 27.12) <!-- AS92 --> | premise<br>unchallenged |
| Romania ranks at the bottom in Europe on this (an image was shared), despite strong IT skills; the complexity of Romanian is one cause. (chat, 27.12) <!-- AS102 --> | claim<br>unchallenged |
| Romania needs a sovereign AI project able to build the whole chain and maintain its own models. (chat, 27.12) <!-- AS105 --> | premise<br>supported; contested: open-weight models already speak Romanian |
| German users can run a small specialised 4B model, while Romanian needs a very large one to be acceptable, so use costs much more. (chat, 27.12) <!-- AS106 --> | claim<br>unchallenged |
| A better architecture (more data and intelligence per GB) matters more than making the model know Romanian. (chat, 27.12) <!-- AS135 --> | premise<br>contested: Romanian context matters |
| Three Romanian AI projects are running: OpenLLM-Ro (institution), Faur-AI (private) and Neurograf (institution). (chat, 27.12) <!-- AS190 --> | claim<br>contested: another list of the three projects names LLMic, not Faur-AI |
| The aim is real model-building skill here, not repackaging an existing model. (chat, 27.12) <!-- AS231 --> | target<br>contested: the first direction still adapts existing models; restated by the organizer on 29.12; a funding pitch of 29.12 starts from an open model |
| As France showed with Mistral, Romania can create competitive AI technology. (chat, 27.12) <!-- AS232 --> | premise<br>contested: even BgGPT needed tens of millions; the organizer restated the ambition on 29.12 |
| Plenty of open-weight models already speak Romanian, so first define the problem and check it is unsolved. (chat, 28.12) <!-- AS244 --> | claim<br>contested: they make errors |
| What INSAIT did with BgGPT is exactly what this group and the organizer want, so it is a good target. (chat, 28.12) <!-- AS250 --> | premise<br>contested: the aim is not adapting an existing model |
| Mistral's selling point is local control (on-premise, data stays with the client) rather than French itself (chat, 28.12) <!-- AS317 --> | claim<br>unchallenged |
| Speech-to-text alone is a small market; open models already know Romanian (chat, 28.12) <!-- AS319 --> | claim<br>unchallenged |
| Nothing can be built without a foundation: a direction and vision all members understand and adopt (chat, 28.12) <!-- AS330 --> | stance<br>unchallenged |
| 'Capable' must be defined and measured once the metrics are set (chat, 28.12) <!-- AS333 --> | stance<br>unchallenged |
| Nobody has said what the model is for: code, a translation-like use, cultural meaning, or which users. (chat, 28.12) <!-- AS360 Q218 --> | premise (named as missing)<br>contested: one reply says the vision is good; a separate thread on architecture by purpose was started on Discord; on 29.12 the organizer stated a vision (the row on a generalist model below), not voted |
| Romanian AI teams have been researching since about 2020 and have written it up, so the group should read that work before assuming or redoing it. (chat, 28.12) <!-- AS364 --> | claim<br>supported |
| The goal is a generalist, multilingual model able to reason, program and work in agent systems, competitive internationally, under its builders' own technological control, reached in stages; not only a chatbot that speaks Romanian or an adapted foreign model (the organizer). (chat, 29.12) <!-- AS389 --> | target<br>supported by members; not voted |
| The ambition should not be sized by today's resources; the resources it needs should be mobilised (the organizer). (chat, 29.12) <!-- AS390 --> | premise<br>unchallenged directly; later that day a member said the resources are not yet known |

### Model, architecture, size

<details><summary>Show the table (about 50 rows)</summary>

| Assumption and source | Kind and state |
| --- | --- |
| Adapting an existing model is faster than training one from zero. (chat, 27.12) <!-- AS6 --> | premise<br>contested: Mistral was built from scratch; the aim is not just adapting a model |
| Mistral was built from scratch. (chat, 27.12) <!-- AS8 --> | claim<br>unchallenged |
| Begin with smaller specialised Romanian models or fine-tuning; the first project does not have to be a huge model trained from zero. (chat, 27.12) <!-- AS17 --> | premise<br>supported |
| LLMic, a 3B model, was trained from scratch at Politehnica Bucharest and is under Apache 2.0. (chat, 27.12) <!-- AS32 --> | claim<br>supported |
| Adapting an existing open model, as the Bulgarians did, is a realistic path for Romania too. (chat, 27.12) <!-- AS34 --> | premise<br>contested: not adapting a model to relabel it; a funding pitch of 29.12 again proposes continued pretraining of an open model |
| Standing out with a from-scratch model is hard; 16B-30B hyper-specialised niche models face little competition and are useful enough to be noticed. (chat, 27.12) <!-- AS42 --> | premise<br>unchallenged |
| A correct initial document on architecture and goals, informed by research papers, will keep later architecture changes few. (chat, 27.12) <!-- AS43 --> | premise<br>contested: keep it exploratory |
| With LLMic, OpenLLM-Ro (RoLlama and benchmarks) and Neurograf v1 (160M-6B, trained at ELI-NP), the group does not start from zero. (chat, 27.12) <!-- AS47 --> | claim<br>supported |
| Training small models from scratch proves the group can do the whole chain and builds its own know-how. (chat, 27.12) <!-- AS50 --> | premise<br>contested: 100M is too small |
| The from-scratch ladder is 100M, then 1B, then 3B. (chat, 27.12) <!-- AS51 --> | target<br>contested: skip 100M; 2B-size models too weak |
| Neurograf v1 (pre-trained and fine-tuned from scratch) already works end to end in Romanian and can be tried now. (chat, 27.12) <!-- AS72 --> | claim<br>supported |
| Earlier Romanian milestones cited in the chat: RoBERT (an early BERT), LLMic (a 3B base model), Neurograf v1 (an assistant). (chat, 27.12) <!-- AS82 --> | claim<br>unchallenged |
| Neurograf v1 is not competitive; a bigger model on much more pretraining data is needed. (chat, 27.12) <!-- AS83 --> | premise<br>supported |
| Romanian follows a different Chinchilla-type scaling rule from English (about 22 tokens per parameter). (chat, 27.12) <!-- AS94 --> | claim<br>contested: the numbers do not fit 22 tokens per parameter |
| Neurograf's public paper documents how its models were built. (chat, 27.12) <!-- AS100 --> | claim<br>supported |
| Looped transformers are a current architecture worth a look. (chat, 27.12) <!-- AS128 --> | claim<br>supported |
| Coding agents and many new tricks cut both training time and the number of tokens needed. (chat, 27.12) <!-- AS140 --> | claim<br>unchallenged |
| Mixture-of-experts is obviously the winning architecture over dense. (chat, 27.12) <!-- AS166 --> | claim<br>contested: not necessarily better on small models |
| MoE uses only part of its parameters per token, so it costs less to train and run at equal quality. (chat, 27.12) <!-- AS167 --> | claim<br>contested: depends on scale |
| On small models MoE is not necessarily better (an 8B dense can beat a 30B-A3B); it makes sense at large scale, usually above about 30B. (chat, 27.12) <!-- AS168 --> | claim<br>contested: MoE obviously wins, another member says |
| The OpenLLM-Ro models are only finetunes. (chat, 27.12) <!-- AS172 --> | claim<br>corrected: one model had continued pretraining |
| Even finetunes such as OpenLLM-Ro's contribute to the larger effort. (chat, 27.12) <!-- AS173 --> | premise<br>supported |
| German teams released a dense 30B model (Soofi) with its full training stack, not only weights. (chat, 27.12) <!-- AS177 --> | claim<br>supported |
| Neurograf v1 (October 2026, 160M to 6B, 131B tokens) is described in the chat as an experimental demonstrator, not a production system. (chat, 27.12) <!-- AS122 AS185 --> | claim<br>contested in the chat |
| A Romanian AI need not start from zero; it can start from what already exists. (chat, 27.12) <!-- AS200 --> | premise<br>contested: from scratch for credibility |
| All of Neurograf's source code is available. (chat, 27.12) <!-- AS202 --> | claim<br>unchallenged |
| Starting from Neurograf saves building the corpus, tokenizer and base models, leaving RAI to add evaluation, clean data, longer context and instructions. (chat, 27.12) <!-- AS205 --> | premise<br>contested: not merely adapting a model |
| Neurograf's code is described as staying close to nanochat, with a text data loader, gradient checkpointing and Romanian tests added. (chat, 27.12) <!-- AS206 --> | claim<br>unchallenged |
| 8B is realistically the sweet spot for a small, capable model. (chat, 27.12) <!-- AS225 --> | claim<br>supported |
| 8B is a good final target size. (chat, 27.12) <!-- AS226 --> | target<br>unchallenged |
| OLMo 1B is a completely open model of suitable size for a second reference. (chat, 27.12) <!-- AS228 --> | claim<br>unchallenged |
| Known components (SwiGLU, RoPE or PoPE, YaRN, some compression) are enough; no heavy research, just current and scalable. (chat, 27.12) <!-- AS230 --> | premise<br>supported |
| A 100M model has too little capacity to be worth training. (chat, 28.12) <!-- AS234 --> | premise<br>contested: without a comparison there is no choice |
| The components and their effects are known from the literature, so small ablations are enough to choose. (chat, 28.12) <!-- AS237 --> | premise<br>contested: a comparison is still needed |
| Even a state-of-the-art 2B model makes basic errors about Romania (it thinks Romania borders Bosnia), so so small a model should not be the aim. (chat, 28.12) <!-- AS240 --> | claim<br>unchallenged |
| Talking to LLMic, OpenLLM-Ro and Neurograf before fixing the architecture will avoid duplicating them. (roles document) <!-- AS282 --> | premise<br>supported |
| The top model is a 10B decoder-only transformer with GQA, RoPE, RMSNorm and SwiGLU, trained in BF16 with Megatron or TorchTitan and served with vLLM or llama.cpp. (plan images, 27.12) <!-- AS296 --> | target<br>contested: 8B also proposed; experiments proposed to pick |
| A dense design is the right choice at 10B. (plan images, 27.12) <!-- AS297 --> | premise<br>contested: MoE obviously wins; supported: MoE pays off only above about 30B |
| An 8K context that can later be extended to 32K is enough. (plan images, 27.12) <!-- AS299 --> | target<br>unchallenged |
| It is better not to start directly with 10B but to climb through smaller models. (plan images, 27.12) <!-- AS304 --> | premise<br>supported |
| Neurograf's published models could be the base, improved rather than rebuilt. (chat, 28.12) <!-- AS326 --> | claim<br>supported, if compared first; contested: the architecture is elementary and must be debated (an objection that 1B is too small was withdrawn after another member mentioned a sixth model up to 8B; the committee document, the Hugging Face page and the project's pipeline diagram of 28.12 show five base models, largest 6B) |
| Which matters more depends on the use; for simple agent tasks, reinforcement learning may count more than architecture. (chat, 28.12) <!-- AS327 --> | claim<br>contested: pretraining comes first |
| Neurograf's pipeline, per a pipeline diagram of the project, shared on 28.12: RoSfera corpus of 630 Gb (unit as written), an 80k BPE tokenizer, pretraining on 131B tokens, base models 160M, 560M, 1.5B, 3.2B and 6B, two embedding models, SFT on about 500k synthetic instructions, about 10 ZettaFLOP over 3 months on two servers with 4 and 8 H100 GPUs, and a stage 2 translating FineWeb-Edu into 350 to 400B more tokens (first 35 GB released). (chat, 28.12) <!-- AS349 --> | claim (diagram)<br>shows the largest size as 6B |
| Neurograf's 6B was trained on 131B tokens, about 20 tokens per parameter; large commercial models such as Llama 3 on 3T+. (chat, 28.12) <!-- AS342 --> | claim<br>supported by the diagram (131B) |
| All Neurograf base models are on Hugging Face, from 120M to 6B, trained on the same corpus in the same order. (chat, 28.12) <!-- AS344 --> | claim<br>corrected in part: the smallest is 160M (diagram) |
| A dense 3B model would need about 5 ZettaFLOP, followed by a 24A3B mixture-of-experts model for knowledge. (chat, 28.12) <!-- AS359 --> | estimate<br>unchallenged |
| The model will be trained from scratch anyway. (chat, 28.12) <!-- AS368 --> | premise<br>unchallenged in that exchange; adapting an open model is the other route |
| The project already has a working model (the organizer). (chat, 29.12) <!-- AS406 --> | claim<br>nobody disputed in the chat that it runs; a member said most of the model group does not know its architecture |
| The architecture should be designed for the hardware of 2027 to 2030, judged by intelligence against cost, energy, memory and compute time (a member). (chat, 29.12) <!-- AS407 --> | premise<br>no direct reply |

</details>

### Evaluation

| Assumption and source | Kind and state |
| --- | --- |
| Local models make obvious Romanian mistakes and are slower to answer in Romanian. (chat, 27.12) <!-- AS88 --> | claim<br>supported; contested: open-weight models speak Romanian well enough, another member says |
| English-centric models lack Romanian context: a local 8B may answer a Romanian question with Anglo-Saxon law. (chat, 27.12) <!-- AS107 --> | claim<br>unchallenged |
| A shared Romanian test set is needed early to compare Neurograf v1, large models and RAI. (chat, 27.12) <!-- AS151 --> | premise<br>supported |
| Local AI agents get Romanian number and date formats wrong. (chat, 27.12) <!-- AS152 --> | claim<br>unchallenged |
| One existing project had only a "Who wants to be a millionaire" question set for testing. (chat, 27.12) <!-- AS153 --> | claim<br>outdated |
| EuroLLM 22B and 9B are said to cover all EU languages; Romanian quality untested. (chat, 27.12) <!-- AS178 --> | claim<br>unchallenged |
| A member has already started running some benchmarks. (chat, 27.12) <!-- AS201 --> | claim<br>unchallenged |
| A small comparison on the same data and tests will show which variant to choose and how long a 2B would take. (chat, 27.12) <!-- AS217 --> | premise<br>supported |
| A small from-scratch model and one started from Neurograf or OLMo can be fairly compared on the same criteria. (chat, 27.12) <!-- AS218 --> | premise<br>unchallenged |
| The right criteria are Romanian quality on a shared test set, tokenizer, GPU-hour cost, openness, data needs and growth from 100M to 3B. (chat, 27.12) <!-- AS223 --> | premise<br>supported |
| Without a comparison nobody can know that a given base is the best choice. (chat, 28.12) <!-- AS236 --> | premise<br>contested: components are known from literature |
| The community already has a Romanian evaluation harness (OpenLLM-Ro) worth starting from. (chat, 28.12) <!-- AS241 --> | claim<br>unchallenged |
| The benchmarks in an OpenLLM-Ro fork have methodology issues to clarify before relying on the scores. (chat, 28.12) <!-- AS348 --> | claim<br>unchallenged; results not shared yet |
| gpt-oss-120B (permissive licence) was tested as the best model at writing Romanian, ahead of Gemma 4; Gemma 4 27B makes systematic Romanian errors. (chat, 28.12) <!-- AS363 --> | claim (a member's test)<br>contested: a newer Gemma and Muse Glimmer 1.5 30B are said to be good |
| Neurograf's benchmark evidence is weak: a Romanian quiz-show set, older baseline architectures, contamination not ruled out, no reasoning shown. (chat, 28.12) <!-- AS367 Q224 --> | claim<br>contested: the model was defended in general; no answer on contamination |
| A member published an Apache 2.0 Romanian evaluation and safety suite (100 probes x 3 runs and 108 diacritics pairs, with a leaderboard), and tokenizer and from-scratch pretraining experiments with a 300M base checkpoint. (chat, 29.12) <!-- AS410 R212 --> | claim<br>unchallenged; not opened |
| A 150M model trained on 3B tokens beats Neurograf-1.5B on English, code and maths, and is on target on Romanian (notes under a results table a member posted as an image; the metric is not named). (chat, 29.12) <!-- AS405 --> | claim<br>not challenged |
| A local, model-independent environment for inference, testing and evaluation is being built; its author said they intend to open it to the community after checks, and their roadmap says real inference and model performance are not yet validated. (chat; technical roadmap, 29.12) <!-- AS388 --> | claim<br>unchallenged; not published |
| Two models with the same score can have different risk profiles, so acceptance criteria are set before testing and regressions tracked between versions (a member). (chat, 29.12) <!-- AS417 --> | premise<br>no reaction |

### Data and tokenizer

<details><summary>Show the table (about 45 rows)</summary>

| Assumption and source | Kind and state |
| --- | --- |
| The main problem is the quantity and quality of Romanian training data; the pretraining dataset is the most important variable. (chat, 27.12) <!-- AS73 --> | premise<br>contested: data is easy to find; compute is what counts |
| Working pipelines for data ingestion, cleaning, filtering and classification already exist in an existing project (Neurograf). (chat, 27.12) <!-- AS74 --> | claim<br>supported |
| Translating terabytes of FineWeb-EDU and FineMath into Romanian will supply the missing training data. (chat, 27.12) <!-- AS77 --> | premise<br>contested: licence and translator terms unchecked |
| Google's Gemma translate, released this year, translates very accurately. (chat, 27.12) <!-- AS78 --> | claim<br>contested: still makes edge-case errors |
| Neurograf's pipeline diagram shows a stage that translates FineWeb-Edu into Romanian with its 6B model. (Neurograf pipeline diagram, 28.12) <!-- AS81 --> | claim<br>unchallenged |
| Romanian is morphologically very complex, which makes it hard for AI. (chat, 27.12) <!-- AS85 --> | claim<br>supported |
| 70% of Romanian internet text has no diacritics, and the text that has them is not always correct. (chat, 27.12) <!-- AS86 --> | claim<br>supported |
| RoSfera, 630 Gb (unit as written), is the largest Romanian dataset assembled and holds all that could be found on the internet. (chat, 27.12) <!-- AS87 --> | claim<br>contested: doubted; another figure says about 200 Gb (unit as written) |
| Models built mainly on English translate well overall but make small, consistent mistakes that degrade a training corpus. (chat, 27.12) <!-- AS89 --> | premise<br>unchallenged |
| Translating all of FineWeb-EDU with Google Translate would cost about EUR 5 million even with the batch discount. (chat, 27.12) <!-- AS91 --> | estimate<br>unchallenged |
| Romanian carries up to 20% more ambiguity than English, partly because modifiers can precede or follow the noun. (chat, 27.12) <!-- AS96 --> | claim<br>unchallenged |
| Public sources named for Romanian pretraining: FuLG, FineWeb-2, HPLT, Wikipedia, parliament and law texts, Common Crawl. (chat, 27.12) <!-- AS97 --> | claim<br>unchallenged |
| Diacritics are mandatory because they change word meaning in Romanian, unlike German or Polish special letters. (chat, 27.12) <!-- AS98 --> | claim<br>unchallenged |
| Official sites (the anthem on the presidential site) use Turkish cedilla ș/ț, different characters that confuse a model. (chat, 27.12) <!-- AS99 --> | claim<br>unchallenged |
| Training data is easy to get: an AI agent finds it on Hugging Face. (chat, 27.12) <!-- AS142 --> | premise<br>contested: needs terabytes of high-quality Romanian |
| Several terabytes of high-quality Romanian data are needed. (chat, 27.12) <!-- AS143 --> | estimate<br>contested: data is said to be easy to find; clashes with the 200 Gb figure (unit as written) |
| The methodology and part of the curation data in arXiv 2501.07124 are worth using. (chat, 27.12) <!-- AS169 --> | claim<br>unchallenged |
| OpenLLM-Ro probably built its own custom dataset. (chat, 27.12) <!-- AS174 --> | claim<br>unchallenged |
| LLMic was trained on about 1T tokens, about 300B of them Romanian. (chat, 27.12) <!-- AS183 --> | claim<br>unchallenged |
| On a sample text Llama 3 8B's tokenizer needs 106 tokens, Neurograf v1's 64 and SuperBPE 41; better tokenizers matter. (chat, 27.12) <!-- AS204 --> | claim<br>supported |
| Superword tokenization (SuperBPE) helps at scale and gives a more compact vocabulary. (chat, 27.12) <!-- AS207 --> | claim<br>supported |
| No organic, human-written Romanian SFT dataset exists, and that is now the biggest bottleneck. (chat, 27.12) <!-- AS209 --> | claim<br>supported |
| Just 20k human-written user/assistant examples could improve the model dramatically in post-training. (chat, 27.12) <!-- AS210 --> | estimate<br>contested: small models need far more |
| A hundred volunteers can each write 200 user/assistant examples. (chat, 27.12) <!-- AS212 --> | premise<br>contested: start with 20 each and check quality |
| Training data (translated or synthetic) and compute can be found; only an organic SFT corpus cannot be. (chat, 27.12) <!-- AS213 --> | premise<br>contested: factual Romanian text is short; compute gates |
| A 2023 study (LIMA) got good results from only 1,000 well-chosen examples, so quality beats volume. (chat, 27.12) <!-- AS219 --> | claim<br>contested: only true on very large base models |
| LIMA-style small sets work only on base models pretrained on vast data that already holds instructions; smaller models need more (Neurograf v1 used 500k). (chat, 27.12) <!-- AS224 --> | claim<br>contested: 1,000 good examples sufficed, another says |
| The readerbench team at Politehnica has good datasets and, a member believes, seeded some Romanian LLMs. (chat, 28.12) <!-- AS246 --> | claim<br>unchallenged |
| Training can start before data and tokenizer are finished: 100M in February with the tokenizer running February-March and data to May. (plan images, 27.12) <!-- AS294 --> | premise<br>unchallenged |
| An own BPE tokenizer optimised for Romanian with 64k-128k vocabulary is the right one. (plan images, 27.12) <!-- AS298 --> | premise<br>contested: SuperBPE needs fewer tokens |
| The first target is 1T tokens of a multilingual corpus with Romanian well represented. (plan images, 27.12) <!-- AS311 --> | target<br>unchallenged |
| The binding need now is curated Romanian base datasets, not RL (chat, 28.12) <!-- AS328 --> | claim<br>unchallenged |
| A small, highly relevant Romanian dataset (laws, basic geography, history), oversampled late in pretraining, could anchor the model in local facts. Without it, a model trained on web text may take on foreign defaults about its own name and everyday local facts. (chat, 28.12) <!-- AS331 --> | claim<br>unchallenged |
| About 100 examples each from about 200 members would make a valuable native SFT set. (chat, 28.12) <!-- AS338 --> | estimate<br>unchallenged |
| Existing Romanian models' SFT data is synthetic or translated, and SFT is what spoils expression. (chat, 28.12) <!-- AS339 --> | claim<br>synthetic SFT for Neurograf supported by its diagram |
| The Romanian internet holds little educational, factual or STEM material. (chat, 28.12) <!-- AS343 --> | claim<br>unchallenged |
| A book as plain text is about 0.5 Mb (unit as written); pretraining needs terabytes. (chat, 28.12) <!-- AS345 --> | estimate<br>unchallenged |
| For training from scratch, FineWeb-2 (35B tokens) is enough for a 2B model, and FineWeb-2 plus FuLG for 10B, with dedicated SFT data besides. (chat, 28.12) <!-- AS358 Q217 --> | estimate<br>contested: said not to be enough; then narrowed to what scaling laws need, not a good 2B model |
| The public Romanian sources (FineWeb-2, FuLG, HPLT and smaller ones) are not enough on their own, as Neurograf shows. (chat, 28.12) <!-- AS361 --> | claim<br>unchallenged |
| Neurograf's datasets are partly a black box, its teacher model is somewhat outdated, and its weak point is data quality. (chat, 28.12) <!-- AS362 Q219 --> | claim<br>contested: the sources are named, and the teacher was tested as the best |
| By the Neurograf paper about 89% of its corpus is raw web dumps; training on Romanian alone is said not to work, as other research shows. (chat, 28.12) <!-- AS366 Q222 --> | claim<br>contested on training on one language; the research meant was not named |
| Neurograf converts cedilla letters to the Romanian comma-below ones and leaves text without diacritics as it is. (chat, 28.12; a page of the paper shared as an image) <!-- AS370 Q226 --> | claim<br>supported by the paper page; narrows "diacritics repaired" |
| About 90% of the datasets come from the Romanian blogosphere, and legislation deserves a higher weight than a popular blog. (chat, 28.12) <!-- AS371 --> | estimate (a quick look)<br>unchallenged |
| In a quick test on one Romanian corpus, without ş/ţ to ș/ț normalisation, salamandra-2b gives 1.623 tokens a word, against 1.345 (bpe-64k-ro70) and 1.281 (bpe-96k-ro70): about 20% better compression with a vocabulary 3 to 4 times smaller, as said (a member). (chat, 29.12) <!-- AS416 --> | claim (a quick test)<br>unchallenged |
| A prototype toolkit (v0.1.1) checks SFT datasets for structure, exact duplicates, Unicode and diacritics and train/eval overlap, with 46 automated tests passing (its author). (chat, 29.12) <!-- AS399 --> | claim<br>unchallenged; not published, a separate technical check pending |
| The first 10 data sources can be entered in an open register, each with licence and checker, by 4 January (a member). (chat, 29.12) <!-- AS378 --> | target (proposed)<br>nobody joined in the chat |

</details>

### Compute

<details><summary>Show the table (about 55 rows)</summary>

| Assumption and source | Kind and state |
| --- | --- |
| A member's company runs its own inference GPUs. (chat, 27.12) <!-- AS2 --> | claim<br>unchallenged |
| A company whose message the organizer passed on offers help mostly with inference compute, and with acquiring and hosting training servers. (chat, 27.12) <!-- AS16 --> | claim<br>unchallenged |
| UTCN is already an official partner in the RO AI Factory consortium with ICI, Politehnica Bucharest, the AI research institute, Transilvania IT and others. (chat, 27.12) <!-- AS21 --> | claim<br>supported |
| RO AI Factory aims to give access to infrastructure for developing and training AI models. (chat, 27.12) <!-- AS22 --> | claim<br>supported |
| EuroHPC AI Factories offer Playground, Fast Lane up to 50,000 GPU hours, Large Scale above that and AI for Science; free for eligible AI SMEs and some research, after evaluation. (chat, 27.12) <!-- AS24 --> | claim<br>supported; contested: another reading: nothing before Q3 2028 |
| RO AI Factory will allow large-model training only from the end of 2027, if the deadline holds. (chat, 27.12) <!-- AS30 --> | claim<br>supported |
| A member's company expects to have capacity later. (chat, 27.12) <!-- AS44 --> | claim<br>supported |
| Model scale, and then tasks, should follow from the infrastructure actually available. (chat, 27.12) <!-- AS45 --> | premise<br>supported |
| The AI institute in Cluj and HRIA are places the group should get something from. (chat, 27.12) <!-- AS71 --> | premise<br>supported |
| Very large compute is needed for this. (chat, 27.12) <!-- AS93 --> | claim<br>contested: GPUs are mainly a funding question |
| Google for Startups and the NVIDIA Inception programme could provide EU-hosted resources. (chat, 27.12) <!-- AS115 --> | premise<br>unchallenged |
| Romanian compute resources should exist and be used before others. (chat, 27.12) <!-- AS116 --> | premise<br>contested: Romania lacks enough GPUs |
| A simulated 32B run did 8B tokens a day on 48 H100, so about 4 months for roughly 1T Romanian tokens. (chat, 27.12) <!-- AS136 --> | estimate<br>unchallenged |
| A member may have some GPUs available from February. (chat, 27.12) <!-- AS137 --> | claim<br>unchallenged |
| Using EuroHPC is simpler than delivering it, but nothing is available before Q3 2028 at best (which capacity is meant is unclear). (chat, 27.12) <!-- AS139 --> | claim<br>contested: access modes are listed as open to apply now |
| Politehnica Bucharest has a SLURM cluster: a student gets about 3 H100 per node, collaborations can unlock H200 nodes, some run 3 nodes. (chat, 27.12) <!-- AS144 --> | claim<br>contested: even research accounts get at most 8 GPUs |
| Even research accounts there appear to be capped at 8 GPUs. (chat, 27.12) <!-- AS145 --> | claim<br>contested: some run 3 nodes |
| GPUs are mainly a funding question, not the hard part of the project. (chat, 27.12) <!-- AS146 --> | premise<br>supported; contested: pretraining depends mainly on compute |
| Full fine-tuning of a 32B dense model needs very large compute. (chat, 27.12) <!-- AS147 --> | claim<br>unchallenged |
| Turning to downstream issues such as electricity right after GPUs would keep the project from laying its foundations. (chat, 27.12) <!-- AS148 --> | premise<br>unchallenged |
| Gaudi2 is an obscure architecture that needs much tuning to perform. (chat, 27.12) <!-- AS150 --> | claim<br>unchallenged |
| Truly from zero will be extremely hard: about 200k (currency not said) to train an 8B on cloud with a state-of-the-art design. (chat, 27.12) <!-- AS154 --> | estimate<br>contested: it is doable |
| A member reports that the Măgurele lab's GPU capacity is small even for fine-tuning work. (chat, 27.12) <!-- AS155 --> | claim<br>contested: the lab built the first end-to-end Romanian model |
| Training at scale needs at least 8 HPC nodes, or the EU-funded datacentre now being built. (chat, 27.12) <!-- AS156 --> | estimate<br>unchallenged |
| Măgurele is credited with early firsts in Romanian computing (CIFA-1) and in Romanian AI models. (chat, 27.12) <!-- AS157 --> | claim<br>unchallenged |
| ELI-NP / Magurele has only 2 good HPC nodes plus older ones in Brasov, not enough GPUs. (chat, 27.12) <!-- AS158 --> | claim<br>supported; contested: it is the best national lab |
| Romania as a whole does not have enough GPUs, though there are some. (chat, 27.12) <!-- AS159 --> | claim<br>contested: hundreds of zettaFLOPs are said to be available |
| Pretraining from zero depends mainly on compute. (chat, 27.12) <!-- AS160 --> | premise<br>supported; contested: GPUs are mainly a funding question |
| Compute in the range of hundreds of zettaFLOPs is available, so training from zero is doable. (chat, 27.12) <!-- AS161 --> | claim<br>contested: not enough GPUs |
| Neurograf v1 used only about 10 zettaFLOPs, and 6B was the largest size all Romanian material allowed at about 20 tokens per parameter. (chat, 27.12) <!-- AS163 --> | claim<br>contested: another member puts it at about 5 zettaFLOPs; the agenda document says about 9; Neurograf's pipeline diagram (28.12) gives about 10 |
| The 6B models tested first took about 5,700 H100 hours; the figure covers 6B only. (chat, 27.12) <!-- AS164 --> | estimate<br>contested: another member finds the numbers inconsistent; the agenda document applies the figure to all base models |
| A modern pipeline does about 9B tokens a day on 8 H100 and scales well to 48 H100 (54B a day). (chat, 27.12) <!-- AS165 --> | estimate<br>contested: the arithmetic was questioned in the chat; the model size behind the speed figure is not stated |
| AIRi@UTCN opened in November 2026; phase 1 with 32 B200 and about 340 TB storage has run since 15 November. (chat, 27.12) <!-- AS175 --> | claim<br>unchallenged; on 29.12 a member said Orange has 4 servers of 8 B200 at AIRi, with 16 planned |
| AIRi@UTCN is open to academics, startups, SMEs and industrial research projects. (chat, 27.12) <!-- AS176 --> | claim<br>unchallenged |
| The whole chain was done in Romania for a few thousand H100 hours, so GPU is not the biggest obstacle; Romanian data (volume, cleanliness, licence) is. (chat, 27.12) <!-- AS203 --> | premise<br>supported; contested: compute is all that counts |
| At least one dedicated node for tests is needed besides the burst training compute. (chat, 27.12) <!-- AS211 --> | premise<br>unchallenged |
| Neurograf v1's base models used about 5,700 H100 hours and it is presented as an experimental demonstrator. (agenda document) <!-- AS268 --> | claim<br>contested: in the chat the 5,700 hours cover the 6B models only |
| No training plan should exist without written GPU confirmation of type, hours, period and cost. (roles document) <!-- AS281 --> | premise<br>unchallenged; restated in a member's strategy plan (28.12) |
| Compute access will be secured between January and April, while training already starts in February. (plan images, 27.12) <!-- AS293 --> | premise<br>contested: nothing is allocated; EuroHPC capacity possibly not before Q3 2028 |
| RAI-100M needs 2B tokens and 0.83 H100 hours (EUR 2-4); 1B needs 30B and 125 h (EUR 250-500); 3B 150B and 1,875 h (EUR 3,750-7,500). (plan images, 27.12) <!-- AS302 --> | estimate<br>unchallenged |
| RAI-10B needs 1T tokens and 41,667 H100 hours, EUR 83,000-167,000 of GPU. (plan images, 27.12) <!-- AS303 --> | estimate<br>unchallenged |
| An H100 sustains an effective 400 TFLOPS in training a dense 10B. (plan images, 27.12) <!-- AS306 --> | premise<br>unchallenged |
| GPU time costs EUR 2-4 per H100 hour (RunPod lists USD 4.39). (plan images, 27.12) <!-- AS307 --> | estimate<br>unchallenged; on 29.12 a shared listing image showed an H100 at USD 1.80 an hour, and a EuroHPC summary image valued an hour at USD 3 |
| A 10B run takes 8,333 GPU hours for 200B tokens up to 416,667 for 10T, i.e. 5.4 to 271 days on 64 H100, excluding interruptions and reruns. (plan images, 27.12) <!-- AS308 --> | estimate<br>unchallenged |
| A member offered access to a GPU cluster for tests (size and type not confirmed). (chat, 28.12) <!-- AS336 --> | claim<br>unchallenged |
| The project has an org structure but no data, no compute and no budget. (chat, 28.12) <!-- AS356 --> | claim<br>contested in part: less compute is needed, another member says; the lack of data was echoed; on 29.12 members posted small models and repositories; no allocation or budget was announced |
| Training needs hundreds of GPUs. (chat, 28.12) <!-- AS357 --> | estimate<br>contested: not that much compute is needed |
| The project would have B200 GPUs at the AIRi institute in Cluj, 2.5 times better than H100 (the organizer). (chat, 29.12) <!-- AS391 --> | claim<br>that AIRi has B200s is supported by members; no access agreed; 2.5 times not checked |
| Orange, an NVIDIA partner, has 4 servers of 8 B200 at AIRi, plans 16 (the member thinks by spring), and the group will most likely be able to use them (a member). (chat, 29.12) <!-- AS392 --> | claim<br>unchallenged; no offer from the institute or the company seen in the chat |
| ICI takes part in EuroCC3, BSC AI Factory and RO AI Factory; there are several HPC access calls, some possibly faster; eligibility needs an applying entity and has few strict criteria (an ICI Bucharest representative). (chat, 29.12) <!-- AS414 --> | claim<br>unchallenged |
| EuroHPC access: Playground answers in 2 working days; Fast Lane (up to 50,000 GPU hours) in 4; Large Scale in 10; AI for Science in about a month; the first three mainly for SMEs and startups; 50,000 hours are worth about USD 150,000 at USD 3 an hour. (a summary shared as an image, 29.12) <!-- AS415 --> | estimate (a screenshot)<br>not checked |
| Rented clusters of a few hundred to about 2,000 GPUs can be online in 12 to 20 weeks, H100 or B300 servers bought within 4 weeks, and a larger cluster (200+) is available from early March (a member's commercial offer). (chat, 29.12) <!-- AS403 --> | estimate<br>unchallenged; no price given |
| A B300 server (2 TB, air cooled) is available in Europe at 520k, currency not said (a member's offer). (chat, 29.12) <!-- AS404 --> | estimate (price)<br>offered with the condition of a direction and paying pilot partners |
| An H100 SXM can be rented at about USD 1.80 an hour (a listing shared as an image; provider not named). (chat, 29.12) <!-- AS385 --> | estimate (price)<br>not discussed |
| A proposal for GPU access went to China through a Romania-China chamber of commerce, with follow-ups expected from January (a member). (chat, 29.12) <!-- AS411 --> | claim<br>contested as a route: EU-level concerns raised; another member: acceptable for open projects only |

</details>

### Applications and demonstrator

| Assumption and source | Kind and state |
| --- | --- |
| Bulgaria started from Google's Gemma, trained it on Bulgarian text, and BgGPT is now used by their tax authority. (chat, 27.12) <!-- AS33 --> | claim<br>supported |
| The effort should aim at a real, useful use case rather than at marketing. (chat, 27.12) <!-- AS37 --> | premise<br>supported |
| A simple demonstrator with real Romanian scenarios shows how a model behaves and where to improve. (chat, 28.12) <!-- AS238 --> | premise<br>supported |
| The demonstrator needs no dedicated checkpoint: an open multilingual model or Neurograf serves as reference. (chat, 28.12) <!-- AS239 --> | premise<br>supported |
| A model-agnostic demonstrator (web UI, API, side-by-side answers, logging) can be ready by 4 January. (chat, 28.12) <!-- AS245 --> | target<br>unchallenged |
| As of December 2026 BgGPT had 12M+ chat questions, 20M+ API requests and 450k+ downloads; BgGPT 4 got 100+ new API companies and 5,000 downloads in a day. (graphic posted in chat, 28.12) <!-- AS315 --> | claim<br>unchallenged |
| The model should match current open models rather than push research limits; the point is attention and reach, not business. (chat, 28.12) <!-- AS321 --> | stance<br>unchallenged |
| Many public institutions cannot send data to services hosted in the US, and global models cover Romanian language, law and procedures weakly. (funding pitch, 29.12) <!-- AS393 --> | premise (the pitch)<br>not discussed |
| A prototype already works: it answers in Romanian from uploaded documents, cites sources and can be shown live. (funding pitch, 29.12) <!-- AS394 --> | claim (the pitch)<br>no model or link named |
| Institutions, town halls and banks would be first users, paying per use, with 150 or more users per client; letters of intent are an aim. (funding pitch, 29.12) <!-- AS397 --> | premise (the pitch)<br>no letter or contact named |
| Non-Romanian speakers using the model to communicate with Romanians are an ignored use case (a member). (chat, 29.12) <!-- AS418 --> | premise<br>no reply |

### Decisions and governance

| Assumption and source | Kind and state |
| --- | --- |
| The whole initiative can be run on the Omarchy model. (chat, 27.12) <!-- AS28 --> | premise<br>unchallenged |
| The project needs universities, research institutes and private partners together, ideally building on something existing. (chat, 27.12) <!-- AS132 --> | premise<br>supported |
| BigScience (BLOOM) had open working groups and decided by documented consensus, an example to follow. (chat, 27.12) <!-- AS187 --> | claim<br>unchallenged |
| Departments and coordinators should not exist before it is settled how people are chosen and with what authority. (chat, 27.12) <!-- AS188 --> | premise<br>contested: these are problems that do not exist yet |
| It may be better to attach to one of the existing projects and collaborate with it. (chat, 27.12) <!-- AS191 --> | premise<br>contested: build our own capability |
| The RACI makes central coordination accountable for 5 of 8 decisions, including architecture and GPU allocation. (chat, 27.12) <!-- AS192 --> | claim<br>supported |
| Technical experts will decide, and disagreements can be handled when they appear. (chat, 27.12) <!-- AS193 --> | premise<br>contested: who picks the experts? |
| A volunteer project should be meritocratic rather than top-down, as Debian and other open-source projects are. (chat, 27.12) <!-- AS194 --> | premise<br>supported |
| Governance questions are operational details and problems that do not exist yet. (chat, 27.12) <!-- AS195 --> | premise<br>contested: then defer role titles too |
| The applying firm and the principal investigator answer to EuroHPC (final report, publication), so they should be accountable for GPU allocation. (chat, 27.12) <!-- AS196 --> | claim<br>unchallenged |
| Nobody has contributions in RAI yet, so meritocracy has nothing to start from. (chat, 27.12) <!-- AS197 --> | premise<br>supported |
| A criterion fixed in advance plus a small experiment can settle expert disputes, and a committee vote settles the rest. (chat, 27.12) <!-- AS198 --> | premise<br>supported |
| Model size, architecture and training strategy will be set by experiments, resources and comparative evaluation. (chat, 28.12) <!-- AS255 --> | premise<br>supported |
| Each group can choose an interim coordinator by Dec 29, by consensus or a quick vote (chat, 28.12) <!-- AS264 --> | target<br>unchallenged; no group's choice is seen in the chat up to 29.12, 19:54; an admin's recap speaks of a voted Lead per area |
| Decentralised self-organisation in groups with minimal administrative coordination, validated by results, will work for this group (chat, 28.12) <!-- AS265 --> | premise<br>unchallenged |
| Five decisions (direction, GPU applicant, coordinators, workplace, data rules), each with owner and deadline, can be taken in the two-hour 4 January call. (agenda document) <!-- AS267 --> | target<br>unchallenged |
| Public proposals, consensus, comparative experiments on disagreement and majority vote will settle technical disputes. (committee document) <!-- AS270 --> | premise<br>supported |
| By 1 March there will be enough documented, peer-checked contributions for active contributors to elect a new committee. (committee document) <!-- AS271 --> | premise<br>supported |
| Coordinators meet weekly and decide whenever the groups disagree. (roles document) <!-- AS279 --> | premise<br>contested: accountability without criteria |
| Sellers of compute may give data but must not alone decide which supplier is chosen. (roles document) <!-- AS280 --> | premise<br>unchallenged |
| Parallel efforts are normal when nobody steers from the top, as in open-source software; competing models can be compared and the strongest kept (chat, 28.12) <!-- AS322 --> | stance<br>contested: one core; one model makes financial sense |
| Several models make no financial sense: put all resources into one good one (chat, 28.12) <!-- AS323 --> | claim<br>contested: compare competing models and keep the strongest |
| Consolidation (groups, accounts) should wait until growth stops; now is overplanning (chat, 28.12) <!-- AS329 --> | stance<br>supported |
| The structure can be just an umbrella over specialised working groups, each domain with its own parts. (chat, 28.12) <!-- AS354 --> | stance<br>contested: too much overhead; as little bureaucracy as possible |
| The technical part is the core of the project, so the less bureaucracy the better. (chat, 28.12) <!-- AS355 --> | stance<br>supported |
| Each development area, and fundraising, needs a Lead, to be voted on merit; own initiative often wins (an admin's recap). (chat, 28 and 29.12) <!-- AS375 --> | premise<br>unchallenged; self-proposals followed (drafts); no vote seen |
| The department lists differ only slightly, and teams would come together on Discord within a day or two (a member). (chat, 28.12) <!-- AS376 --> | estimate<br>on 29.12 a self-proposed lead noted that the sheet's Governance department and the Discord channel g6 do not match |
| Acting, even without organisation, beats planning: many proofs of concept, sorted out later (an admin; members). (chat, 29.12) <!-- AS402 --> | premise<br>contested: others want an architecture agreed as a team and the resources known first |
| Measure first, then build: no training before a shared test exists; a small model from scratch and an open model trained further both stay open. (strategy plan, 28.12) <!-- AS380 --> | premise (proposed)<br>no reply to the plan; another member proposed starting with criteria and benchmarks (29.12) |

### People, roles, volunteers

| Assumption and source | Kind and state |
| --- | --- |
| The group already has a promising technical base; what is missing is NLP research and foundation-model pre-training. (chat, 27.12) <!-- AS18 --> | claim<br>contested: from-scratch experience has been declared |
| The listed roles are only proposals; an offer to collaborate confirmed no GPU allocation. (chat, 27.12) <!-- AS19 --> | claim<br>supported |
| Other roles depend on first having people who can deliver an initial model. (chat, 27.12) <!-- AS23 --> | premise<br>contested: the sprint proposal has all seven groups start at once |
| The people in universities and the group certainly have the competence to build an LLM. (chat, 27.12) <!-- AS25 --> | premise<br>supported |
| People matter most; with valuable people something valuable can be built. (chat, 27.12) <!-- AS29 --> | premise<br>supported |
| An AI reading of the chat is a good enough way to sort people and competences and give out roles. (chat, 27.12) <!-- AS41 --> | premise<br>contested: the document is AI-generated; data missing |
| Several pre-announced January calls on the same topic would let everyone join and catch up. (chat, 27.12) <!-- AS108 --> | premise<br>unchallenged |
| Posting constant public updates and a founders' video builds momentum and credibility. (chat, 27.12) <!-- AS114 --> | premise<br>unchallenged |
| The unexpectedly high interest means the project will succeed. (chat, 27.12) <!-- AS118 --> | premise<br>contested: will not be easy |
| GPUs are not the only gap: data and practical training experience are needed too. (chat, 27.12) <!-- AS141 --> | premise<br>contested: data is easy; experience has been declared |
| There is already a critical mass and an almost formed team to build something good. (chat, 27.12) <!-- AS179 --> | premise<br>unchallenged |
| The whole roles document was generated by AI. (chat, 27.12) <!-- AS186 --> | claim<br>unchallenged |
| The discussion is too chaotic; short written briefs read before the meeting would make it productive. (chat, 27.12) <!-- AS199 --> | premise<br>supported |
| The agenda speaks of groups G1-G7 while the register has 8 departments. (chat, 28.12) <!-- AS235 --> | claim<br>supported |
| Over 120 people joined within 24 hours, and competences and resources have been identified (also: over 100 in one day). (chat, 28.12) <!-- AS254 --> | claim<br>contested: other counts: about 70 active, 125 identities |
| Organising properly needs a project manager who does only that. (chat, 28.12) <!-- AS257 --> | premise<br>unchallenged |
| Most members volunteer with limited time, so early clear responsibilities avoid duplicated work. (chat, 28.12) <!-- AS261 --> | premise<br>supported |
| Members will self-assign in the sheet; the person responsible for organising provisionally confirms each placement within 24 hours, and the role is validated later, by contributions (chat, 28.12) <!-- AS263 --> | premise<br>unchallenged; on 29.12 a member asked who approves an allocation; an admin replied that a member had self-proposed as evaluation lead and suggested asking them about their repository, and later said no leads are confirmed |
| The group has about 130 members (chat, 28.12) <!-- AS266 --> | claim<br>outdated: about 200 later the same day, almost 300 on 29.12 |
| Software, GPU/HPC, distributed systems, NLP, tokenization, MLOps, evaluation, security and business development are covered, and from-scratch experience is declared. (member list) <!-- AS273 --> | claim<br>contested: distributed training and NLP research missing |
| The self-proposed group leads in the draft plan have the declared skills for it. (plan images, 27.12) <!-- AS291 --> | premise<br>contested: how people are chosen is not settled |
| The group critically lacks a pretraining lead, an NLP researcher, a tokenizer engineer and a distributed-training engineer who has trained a large model (also the roles document). (plan images, 27.12) <!-- AS301 --> | premise<br>contested: from-scratch and multi-node experience declared |
| An earlier copy of the dashboard showed about 70 active members and 35 identified profiles; the sheet on 28.12 (roles sheet, 28.12 evening) shows about 85 active and 50 identified profiles; on 29.12 about 100 active and about 70 identified profiles. (dashboard image, 28.12; roles sheet, 28 and 29.12) <!-- AS312 R58 --> | claim<br>earlier copy outdated; other counts in the chat: over 120, about 130, about 200 |
| An earlier copy of the dashboard showed only about 5 of 40 active allocations marked "confirmed" (about 75 h a week on placements) and 6 of 8 departments with no lead listed. The draft sheet on 28.12 (roles sheet, 28.12 evening) shows about 10 of 50 marked "confirmed" (self-claimed; nobody is appointed), about 230 h a week on placements and 3 of 8 departments with no lead listed. On 29.12: about 10 of about 75 marked "confirmed", about 300 h a week on placements, 3 of 8 departments with no lead listed. (dashboard image, 28.12; roles sheet, 28 and 29.12) <!-- AS313 R58 --> | claim<br>unchallenged |
| An earlier dashboard listed four roles unfilled (post-training and alignment, computational linguist, inference engineer, security specialist). The sheet of 28.12 (roles sheet, 28.12 evening) lists two empty roles, inference engineer and security specialist; the computational linguist and post-training and alignment roles have proposed names. The same two roles are unfilled on 29.12. (dashboard image, 28.12; roles sheet, 28 and 29.12) <!-- AS314 R58 --> | claim<br>outdated in part; contested: security and inference said to be covered |
| Of 200 newcomers about 10 will want to and can contribute technically (chat, 28.12) <!-- AS325 --> | estimate<br>unchallenged |
| Only 25 people are in the technical groups on the Discord by working group, the organizer said. (chat, 28.12) <!-- AS332 --> | claim<br>unchallenged; another measure on 29.12: about 95 of about 300 members on the Discord (the organizer's count) |
| The group is about 200 people. (chat, 28.12) <!-- AS337 --> | claim<br>outdated: almost 300 on 29.12 |
| The project is open source, at an early stage and voluntary. (chat, 28.12) <!-- AS351 --> | statement<br>unchallenged |
| The draft sheet's department table, posted by the organizer, lists no self-proposed lead for data and tokenizer, HPC and training, or governance, legal and security. (roles sheet; chat, 28.12) <!-- AS352 --> | claim<br>unchallenged; a snapshot; on 29.12 the sheet has a proposed lead entry for governance, legal and security, and none for departments 02, 03 and 04 |
| A new member reports experiments that train very small models from scratch on CPU, with an own simulator and Romanian corpus generator. (chat, 28.12) <!-- AS353 --> | claim (self-description)<br>unchallenged |
| The group has almost 300 members (an admin). The chat's own notices show around 340 joined and about 35 left, and more than 100 people have written (our count). (chat, 29.12) <!-- AS386 --> | count<br>unchallenged |
| Only about 95 of about 300 members are on the Discord by working group (the organizer's count). (chat, 29.12) <!-- AS387 --> | count<br>unchallenged |
| From about 300 people there are fewer than 5 initiatives, but a flood of ideas (an admin). (chat, 29.12) <!-- AS401 --> | claim<br>unchallenged |
| About 100 people are listed as active in the roles sheet; about 45 gave their hours, around 360 hours a week in total as members stated them; close to 50 list at least one self-claimed role, across about 75 placements, about 10 marked "confirmed" (self-claimed; nobody is appointed). (roles sheet, 29.12) <!-- R58 --> | claim (a draft sheet)<br>self-entered, not verified |
| The GitHub organisation has about 25 members and two repositories (`contributors`, `wayfinding`); the contributors list has close to 30 files. (public page; GitHub, 29.12) <!-- R154 R155 --> | count<br>as shown on 29.12 |

### Tools and channels

| Assumption and source | Kind and state |
| --- | --- |
| Some members do not speak Romanian and more foreigners may be invited, so the chat should be in English. (chat, 27.12) <!-- AS46 --> | premise<br>contested: mostly Romanian is fine |
| A few members posting hundreds of messages will take over the group and many will leave or stop reading. (chat, 27.12) <!-- AS103 --> | premise<br>supported; raised again on 29.12; since 29.12, 18:10 only admins can send messages in the main group |
| For now the group is only getting acquainted and brainstorming. (chat, 27.12) <!-- AS104 --> | claim<br>outdated |
| Slack handles threads badly, while Zulip is built on them and suits technical talk better. (chat, 27.12) <!-- AS109 --> | claim<br>unchallenged |
| WhatsApp is not practical for this work (no real threads; topics turn into a mess). (chat, 27.12) <!-- AS110 --> | premise<br>supported; contested: a new app adds friction |
| Staying on WhatsApp is acceptable for now because adding another app creates friction. (chat, 27.12) <!-- AS111 --> | premise<br>outdated: since 29.12, 18:10 only admins can send messages in the main group, and the admins point discussion to Discord |
| Slack's free plan limits how far back messages can be read. (chat, 27.12) <!-- AS112 --> | claim<br>contested: free Slack is enough to start |
| Self-hosted Slack-like options exist, and Matrix comes with a Jitsi server for calls. (chat, 27.12) <!-- AS113 --> | claim<br>unchallenged |
| Google Lens or Meta AI in WhatsApp translate the chat well enough for members who do not read Romanian. (chat, 27.12) <!-- AS208 --> | claim<br>supported |
| Slack's free plan is enough to organise the groups at no cost. (chat, 28.12) <!-- AS247 --> | claim<br>contested: Discord's free plan offers more |
| Discord costs nothing at this stage and offers more than Slack's free tier. (chat, 28.12) <!-- AS248 --> | claim<br>supported |
| Organisation is over-complicated; WhatsApp groups per team would be simpler than GitHub and Discord others do not know of. (chat, 28.12) <!-- AS256 --> | premise<br>contested: Discord has needed features; WhatsApp groups per department were proposed again on 29.12, and an admin pointed to Discord |
| All documentation has to be bilingual. (chat, 28.12) <!-- AS259 --> | premise<br>unchallenged |
| The main chat runs at about 300 messages an hour; nobody reads it all and information is lost. (chat, 28.12) <!-- AS334 --> | estimate<br>unchallenged; another member: volume keeps a community alive if channels are split; outdated for the main group: since 29.12 only admins can send messages there |
| WhatsApp groups have a member limit; the group is not there yet. (chat, 28.12) <!-- AS335 --> | claim<br>unchallenged |
| The Discord by working group had about 50 members, by the organizer's count. (chat, 28.12) <!-- AS365 --> | claim<br>outdated: about 95 on 29.12, by the organizer's count |
| Discord was chosen by discussion, in effect voted, and two platforms make no sense (an admin). (chat, 29.12) <!-- AS400 --> | claim<br>contested: a member asked why move; no vote is seen in the chat. In practice an admin set the main group to admins-only the same day |

### Legal, licences, entity

| Assumption and source | Kind and state |
| --- | --- |
| Work must sit under a company or organisation; solo tasks will fail and are not worth the unprotected risk. (chat, 27.12) <!-- AS36 --> | premise<br>supported; on 29.12 members said vendor talks and compute calls need an entity; against: on 29.12, in a message about the name, the organizer said it is probably best to stay an informal group |
| Claude cannot be used to translate the corpus: the API is too expensive and the terms do not allow it. (chat, 27.12) <!-- AS90 --> | claim<br>supported |
| Applying to EuroHPC requires an institution, so the project needs a coordinating institution. (chat, 27.12) <!-- AS117 --> | claim<br>contested: firms can apply directly; on 29.12 an ICI Bucharest representative said an entity must apply |
| To be credible in the EU, RAI needs an EU legal entity, EU training and hosting, from-scratch training rather than a US or Chinese base, licensed data and open code, weights and documentation. (chat, 27.12) <!-- AS119 --> | premise<br>supported; contested: the first direction adapts an open model |
| Under AI Act art. 53, fines for general-purpose models apply from 2 August 2026; open-source models skip technical documentation but not the copyright policy and training-data summary. (chat, 27.12) <!-- AS120 --> | claim<br>unchallenged |
| The indicative GPAI threshold is 10^23 FLOP (Commission guidance, not the regulation); a 7B model on about 2,400B tokens reaches it. (chat, 27.12) <!-- AS121 --> | estimate<br>supported |
| EuroHPC free access is for AI SMEs and startups or publicly funded researchers; until an entity exists a partner university is the realistic route. (chat, 27.12) <!-- AS124 --> | claim<br>supported |
| FineWeb-EDU comes from mass-collected web pages, so its licence and the translator's terms must be checked, as some providers forbid training on outputs. (chat, 27.12) <!-- AS125 --> | claim<br>supported |
| Opt-out handling (robots.txt) for the translated corpus is not verified. <!-- AS126 --> | open<br>not checked |
| Some OpenLLM-Ro models carry a non-commercial licence. (chat, 27.12) <!-- AS184 --> | claim<br>unchallenged |
| The SFT corpus must have no AI-written, personal or copyrighted text, be peer-checked and be released under CC BY 4.0 or CC0 with consent. (chat, 27.12) <!-- AS220 --> | premise<br>unchallenged |
| A lawyer is essential for the licence agreement and several other documents and decisions. (chat, 27.12) <!-- AS221 --> | premise<br>supported |
| Neurograf used about 9x10^21 FLOP, so a first small model would likely stay under the AI Act threshold. (agenda document) <!-- AS269 --> | claim<br>contested: other figures in the chat are about 5x10^21 and 10^22 |
| The model can be released under a permissive licence, to be fixed after the data analysis. (plan images, 27.12) <!-- AS300 --> | premise<br>unchallenged |
| Books by authors who died before 1957 are free to use under international copyright. (chat, 28.12) <!-- AS346 --> | claim<br>unchallenged; its author suggested having it confirmed by someone with legal training |
| It is probably best that the project stays an informal group (the organizer, in a message about the name). (chat, 28.12) <!-- AS377 --> | premise<br>no direct reply; on 29.12 others said a legal entity is needed (rows below and under compute) |
| Talks with chip vendors need a legal entity, such as an NGO (a member who offered contacts at NVIDIA and Intel). (chat, 29.12) <!-- AS412 --> | premise<br>unchallenged |
| EU frameworks in preparation, CADA among them, expect AI developed in, with resources from, and hosted in the EU (a member). (chat, 29.12) <!-- AS413 --> | claim<br>unchallenged; not checked |
| The name RAI clashes with Italy's public broadcaster, a brand risk for an international model; the name or acronym RAI may not be usable and should be checked with a lawyer (members; the second in an image of a message). (chat, 29.12) <!-- AS408 --> | claim<br>contested: others back RAI, or see the domains as different; the organizer: decide on Discord |

### Money, partners, business

| Assumption and source | Kind and state |
| --- | --- |
| An initiative like this is extraordinarily complex and expensive. (chat, 27.12) <!-- AS11 --> | premise<br>supported |
| A national-level initiative must work with the government. (chat, 27.12) <!-- AS13 --> | premise<br>contested: others did not go to government |
| Anthropic and other companies did not go to the government. (chat, 27.12) <!-- AS14 --> | claim<br>unchallenged |
| Private capital is the best route because it removes bureaucracy. (chat, 27.12) <!-- AS15 --> | premise<br>contested: INSAIT needed tens of millions, partly from government |
| Three firms have expressed availability as industrial compute partners, the organizer lists. (chat, 27.12) <!-- AS53 --> | claim<br>contested: offers are not allocations |
| Infrastructure work must involve Politehnica Bucharest and ICI, already partners with UT Cluj in RO AI Factory. (chat, 27.12) <!-- AS131 --> | premise<br>supported |
| Many neoclouds are keen to work on sovereign models, especially if the government is interested too. (chat, 27.12) <!-- AS138 --> | claim<br>unchallenged |
| Hostman (EU) offers a EUR 10k grant to initiatives, useful for kick-off. (chat, 28.12) <!-- AS249 --> | claim<br>unchallenged |
| A member reports contacts with INSAIT's leadership. (chat, 28.12) <!-- AS251 --> | claim<br>unchallenged |
| INSAIT received tens of millions of euros from government and companies, so matching it will not be easy. (chat, 28.12) <!-- AS252 --> | claim<br>unchallenged |
| Some twenty organisations are potential partners (compute firms, UTCN, AIRi, RO AI Factory, EuroHPC, research teams, clusters, members' companies), none confirmed. (member list) <!-- AS274 --> | premise<br>contested: offers are not allocations |
| At 10B, fine-tuning costs EUR 1,000-10,000, continued pretraining 10,000-100,000 and from-scratch 150,000 to over 3 million. (plan images, 27.12) <!-- AS305 --> | estimate<br>unchallenged |
| A full Romanian 10B costs EUR 450,000: data 30k, tokenizer 5k, experiments 25k, pretraining 150k, post-training 30k, benchmarks 15k, team 120k, infrastructure 15k, reserve 60k. (plan images, 27.12) <!-- AS309 --> | estimate<br>unchallenged; a funding pitch of 29.12 asks for 10 million EUR, with 4 to 5 million for a paid team |
| The budget includes a paid research and development team (EUR 120,000). (plan images, 27.12) <!-- AS310 --> | premise<br>unchallenged |
| A 100% Romanian LLM will struggle to find paying customers; start with 5 clients who say what they'd pay for, then the model (chat, 28.12) <!-- AS316 --> | claim<br>contested: it is an academic effort; no money intended |
| RAI stays fully open source and non-commercial; effort might be paid only if grants arrive (chat, 28.12) <!-- AS320 --> | stance<br>contested: start from clients who say what they would pay for |
| Applying to EuroHPC again would mean working to a fixed date. (chat, 28.12) <!-- AS324 --> | claim<br>unchallenged |
| 10 million EUR over 2 to 3 years: a team of 25 to 40 (4 to 5 million), compute for a 30B to 70B model (2 to 3 million, less with EuroHPC), data (1 to 1.5 million), hosting and security (1 million), evaluation and compliance (0.5 to 1 million); the ranges add to 8.5 to 11.5 million. (funding pitch, 29.12) <!-- AS395 --> | estimate (the pitch's own, called indicative)<br>a first draft, not voted; the name was criticised |
| Stages tied to payments: months 1 to 6 a corpus inventory and Romanian test set; 7 to 15 a v0.1 model by continued pretraining of an open model (such as Mistral or Qwen); 16 to 24 a v1.0 piloted at first institutions; 25 to 36 a production service and audit. (funding pitch, 29.12) <!-- AS396 --> | target (the pitch)<br>proposed |
| As a precaution, wait before approaching the state, and name a lead for relations with the government (a member). (chat, 29.12) <!-- AS398 --> | premise<br>no reply |

### Dates and timeline

| Assumption and source | Kind and state |
| --- | --- |
| With the people gathered, stages can now be skipped. (chat, 27.12) <!-- AS39 --> | premise<br>contested: too fast; haste spoils |
| Members are busy and few will commit to deadlines; open source works as an exploratory, hobby-paced effort. (chat, 27.12) <!-- AS101 --> | premise<br>contested: a sprint with deliverables is proposed |
| Results will come sooner than others expect. (chat, 27.12) <!-- AS180 --> | premise<br>contested: haste spoils |
| The roadmap fixes architecture on 20 January but learns the resources only on 31 January, which is the wrong order. (chat, 27.12) <!-- AS189 --> | claim<br>supported |
| A working 2B-parameter RAI could be had fairly quickly. (chat, 27.12) <!-- AS216 --> | premise<br>contested: choose architecture first; 2B too weak |
| The organizer proposes that by 4 January each group delivers a first result: architecture proposal, data strategy, compute inventory and costs, evaluation method with benchmarks, demonstrator, linguistic method with SFT pilot, funding strategy. (chat, 28.12) <!-- AS242 --> | stance<br>contested: haste spoils |
| With little time before 4 January and New Year in between, organising must start now. (chat, 28.12) <!-- AS260 --> | premise<br>supported; contested: haste spoils; nothing is lost in a few hours |
| By 10 January every role has a name, a substitute and weekly hours. (roles document) <!-- AS284 --> | target<br>contested: few can commit to deadlines |
| By 15 January GitHub works, a data rule exists and the source inventory has begun. (roles document) <!-- AS285 --> | target<br>unchallenged |
| By 20 January the base model, architecture, tokenizer and evaluation criteria are decided. (roles document) <!-- AS286 --> | target<br>contested: resources are known only on 31 January |
| By 31 January data, GPUs, funding and partners are inventoried with GPUs confirmed. (roles document) <!-- AS287 --> | target<br>unchallenged |
| By 31 January each group also delivers its item: 2-3 model comparison, RAI-100M config, tokenizer test, benchmark baselines, GitHub org, data rule and licence draft, partner contacts. (roles document) <!-- AS288 --> | target<br>unchallenged |
| RAI-100M is trained end to end in February as a test of the whole chain. (roles document) <!-- AS289 --> | target<br>contested: 100M is a waste of time |
| The first roadmap promises a public prototype in June 2027 while the later chart releases in December; RAI-1B could go public in June. (roles document) <!-- AS290 --> | target<br>contested: models that small are weak |
| The 2027 ladder is RAI-100M in February, 1B March-May, 3B May-July and 10B August-November. (plan images, 27.12) <!-- AS292 --> | target<br>contested: 8B as final; skip 100M |
| A public release happens in December 2027. (plan images, 27.12) <!-- AS295 --> | target<br>contested: the first roadmap says June 2027 |
| By 31 January a pilot of 20 questions on 3 models (Romanian legal first); by 1 March 100 checked questions, 10 data sources with verified licences, a written model plan with confirmed resources and one beneficiary confirming the need in writing. (strategy plan, 28.12) <!-- AS379 --> | target (proposed; the plan says nothing is voted)<br>no reaction |
| Stop rules: without an active lawyer by 18 January the pilot does not start; without someone for data rights nothing is collected; without written confirmation of GPU type, hours, period and cost nothing is trained. (strategy plan, 28.12) <!-- AS381 --> | premise (proposed)<br>no reaction |
| The Just.AI public consultation closes on 21 January and is a first place to talk to users. (strategy plan, 28.12) <!-- AS382 --> | claim<br>not checked |
| For the 4 January review: capabilities discussed, first evaluation tasks reviewed by G4, an inventory of tools and resources, a reproducible baseline if feasible, a shared backlog with volunteers and a progress report; no new model or score promised by then. (technical roadmap, 29.12) <!-- T204 R202 --> | target (proposed)<br>a discussion document, no approved decisions |
