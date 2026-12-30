# Glossary

Terms a newcomer is likely to meet, with where each comes up. Definitions are short, general explanations; the bracket says where the term appears in the initiative. State as of 29.12.2026, 19:54 Romania time.

Jump to: [Two numberings](#two-numberings-for-the-work-easy-to-mix-up) · [Names](#names) · [Sources](#sources-named-in-brackets) · [How the work is organised](#how-the-work-is-organised) · [Building a model](#building-a-model) · [Data](#data) · [Testing](#testing) · [Compute](#compute) · [Projects mentioned](#projects-mentioned) · [Law, licences, governance](#law-licences-governance)

## Two numberings for the work (easy to mix up)

The **framework groups G1 to G7** are used by the roles document, the organizer's framework and the Discord forums `#g1` to `#g7`. The **sheet departments 01 to 08** are used by the roles sheet. They do not match one to one, and members sometimes mix them. (chat, 28.12; roles sheet) <!-- Q143 T85 PR34 -->

| Group | Covers | Sprint 01 deliverable (by 4 Jan) |
| --- | --- | --- |
| G1 | Model and pre-training | Technical proposal on the architecture |
| G2 | Data and tokenizer | Data and tokenization strategy |
| G3 | Compute and infrastructure | Infrastructure inventory and cost estimate |
| G4 | Evaluation and benchmarks | Evaluation method and first benchmarks |
| G5 | Platform, security, applications | Software infrastructure and first demonstrator |
| G6 | Language, licences, AI Act | Linguistic method, licensing, pilot SFT corpus |
| G7 | Partnerships, funding, communication | Funding and partnership strategy |

(roles document, 27.12; chat, 28.12) <!-- R37 P122 T89 T90 T91 T92 T93 T94 T95 -->

| Sheet department | Name in the sheet |
| --- | --- |
| 01 | Strategy & Leadership |
| 02 | Foundation Model Research |
| 03 | Data, NLP & Tokenizer |
| 04 | HPC & Distributed Training |
| 05 | Evaluation & Benchmarking |
| 06 | Inference & AI Applications |
| 07 | Governance, Legal & Security |
| 08 | Fundraising & Partnerships |

(roles sheet) <!-- R58 -->

## Names

- **RAI**: Romanian AI Initiative, the community. In formation; no legal form yet. Also used as a model prefix (RAI-100M, RAI-1B and so on). Comes up: everywhere. The project's name is not settled: the main group was briefly renamed "ARION" on 29.12, then "RAI", and the organizer said the name would be agreed on Discord. Members raised neutral against patriotic names, use abroad and trademark conflicts (for example the Italian broadcaster RAI); a member offered a trademark availability search. (chat, 27 to 29.12; roles document, 27.12) <!-- P164 Q232 PR79 T212 -->
- **CRAI**: a light suggestion to name the chat or agent app CRAI (short for "ChatRAI"). No reaction. (chat, 28.12) <!-- P178 -->
- **ARION**: the main group's name for a short while on 29.12, also a name and brand proposal on Discord. The project's name is not settled. (chat, 29.12) <!-- Q232 T213 -->
- **DACIC AI**: the name in a member's funding pitch; members reacted against it. (chat, 29.12; funding pitch) <!-- R197 -->
- **WhatsApp community**: the main group sits inside a WhatsApp community; opening more groups there (one per working group) was suggested, and so was a Discord server instead. (chat, 27.12 and 28.12) <!-- Q58 Q155 -->

## Sources named in brackets

- **Framework**: the organizer's organising plan posted on 28.12 (self-chosen roles in the sheet, interim coordinators, one Discord, one GitHub organisation, a decision register, a fast calendar). A proposal.
- **Roles document**: the organizer's PDF of 27.12 (Roluri și structura echipei): seven groups, proposed roles, who decides what, a plan to February. A proposal. <!-- R37 -->
- **Committee document**: the interim technical committee's proposal in the shared folder: its role, how it decides, what happens after 1 March, the members who signed up (a list, not elected). <!-- R126 -->
- **Roles sheet**: the shared online sheet of members, roles and resources, in Romanian, with departments 01 to 08. <!-- R58 -->
- **(chat, 28.12)**: said in the main WhatsApp group on 28 December 2026. Other brackets name the document or page and the date (day.month).

## How the work is organised

- **Organizer**: in this map, one of the two people who started the initiative, who posted the framework and the vision statements; on 29.12 they said they had only lit the spark and asked for someone to lead further. (chat, 29.12) <!-- P222 -->
- **Admin**: a member who manages the main WhatsApp group; since 29.12 only admins can send messages there. (chat, 29.12) <!-- T231 -->
- **Recap ("mini guide")**: an admin's note for new members: what RAI is, ground rules, the roles sheet, the Discord, the 4 January meeting, Leads and the GitHub organisation. Posted three times, on 28 and 29.12, and again on 30.12 with a [sign-up form](where.md#main-whatsapp-group) in place of the roles sheet. (chat, 28 to 30.12) <!-- T192 T276 -->
- **Lead (per area)**: in an admin's recap, each development area and fundraising has a Lead, to be voted on merit; none is confirmed (an admin, 29.12). Names listed as Lead are self-proposed. (chat, 28 and 29.12) <!-- P213 Q242 -->
- **Town hall**: a meeting open to the whole community. The first is on 4 January; the Discord by working group (invite kBUnDrbmE9) has a voice channel with this name. (chat, 28.12) <!-- R153 -->
- **Sprint**: a short, fixed period with a goal. Sprint 01, "Foundation Week", runs 28 December to 4 January. (chat, 28.12) <!-- P122 -->
- **Deliverable**: a concrete result a person or group hands in. Comes up: the sprint and the sheet. (chat, 28.12) <!-- T88 T114 -->
- **Interim technical committee**: a self-formed list, not elected (five signed up, committee document), proposed for criteria, comparing solutions and first experiments, until 1 March; still accepts new members (said in the chat). Members asked for its discussions to be visible to all. (committee document; chat, 28.12) <!-- R126 P167 Q187 Q190 PR43 -->
- **Interim coordinator**: a temporary facilitator for one group, to be chosen by the group; not a sole decision maker. None chosen as of 29.12. (framework, 28.12; chat, 29.12) <!-- T116 P147 -->
- **Maintainer**: the person who manages and merges contributions on GitHub. Also proposed on 27.12: three interim maintainers until 1 March (outdated: replaced by the interim technical committee proposal). (framework, 28.12; chat, 27.12) <!-- T65 P79 P149 -->
- **Role types in the framework**: project manager, group lead, technical lead, task owner, contributor, reviewer, maintainer. One person may hold several. (framework, 28.12) <!-- T114 -->
- **Status words**: the framework lists Nealocat (unassigned), Propus (proposed), Interimar (interim), Validat (validated), Necesită clarificare (needs clarifying). The sheet's own list is Propus, De confirmat, Confirmat, Încheiat, Refuzat. The two do not match yet. (framework, 28.12; roles sheet) <!-- T117 -->
- **Lead, co-lead, contributor, consultant**: the levels in the draft sheet's allocations (self-claimed; nobody is appointed). (roles sheet) <!-- R58 -->
- **RACI**: a table saying who is Responsible, Accountable, Consulted, Informed for each decision. In the roles document; questioned in the chat. (roles document, 27.12) <!-- R37 T66 -->
- **Decision register**: a public list of decisions and who made them. Proposed in the framework and supported in the chat; nobody has started it yet. (framework, 28.12; chat, 28.12) <!-- T121 P153 -->
- **Brief**: a short note each interested person would write before the first call; proposed by a member, and a shared folder was set up for it. (chat, 27.12) <!-- T70 -->
- **Welcome text and ground rules**: a welcome text posted on the evening of 28.12 by the creator of the Discord by working group carried three rules (substance rather than individuals, technical talk in the open group channels, no advertising). An admin's recap then posted them as basic rules, the third widened to spam, ads, self-promotion outside the project and own or hidden interests. Not voted. (chat, 28 and 29.12) <!-- T168 P191 T192 -->

## Building a model

- **LLM**: large language model, a program trained on text to read and write language.
- **Parameters (M, B)**: the size of a model, in millions or billions of adjustable numbers. Sizes mentioned: 100M, 1B, 2B, 3B, 8B, 10B. (chat, 27.12 and 28.12) <!-- T82 P164 -->
- **Token**: a piece of text (a word or part of one) that a model reads. Training size is counted in tokens. <!-- R48 -->
- **Tokenizer**: the tool that splits text into tokens. A Romanian-aware one needs fewer tokens for the same text, often compared as tokens per word. Comes up: G2. (chat, 27 and 29.12) <!-- R48 Q124 T26 T145 AS416 -->
- **BPE / SuperBPE**: ways to build a tokenizer by merging frequent pieces; SuperBPE also merges across words. (chat, 27.12) <!-- R118 Q124 -->
- **Pretraining**: the first and largest training, on huge amounts of plain text. Comes up: G1. (chat, 28.12) <!-- T7 -->
- **Checkpoint**: a saved copy of a model during or after training. Comes up: a member's published 300M base checkpoint. (chat, 29.12) <!-- R212 -->
- **Proof of concept (POC)**: a small first build that shows an idea can work. An admin asked for many of them; whether to build them before agreeing an architecture is contested. (chat, 29.12) <!-- T206 PR77 -->
- **From scratch**: pretraining a model from random starting values, not from an existing model. (chat, 27.12) <!-- P28 Q75 -->
- **Continued pretraining**: more pretraining on top of an existing open model, here with Romanian text. (chat, 27.12) <!-- T21 Q20 -->
- **Fine-tuning**: adapting a trained model to a task or style. (chat, 27.12) <!-- Q3 -->
- **SFT** (supervised fine-tuning): training on example conversations so the model answers well. A hand-written Romanian set is proposed. (chat, 27.12) <!-- R121 T73 Q129 Q137 -->
- **RL** (reinforcement learning): training that rewards better answers. Usually comes after SFT. (chat, 28.12) <!-- AS327 -->
- **DPO** (direct preference optimisation): training on pairs of better and worse answers. (chat, 28.12) <!-- AS327 -->
- **LoRA / GRPO**: a cheap way to adapt a model by training small add-ons / a reward-based training method. Comes up: members' skills. (chat, 27.12) <!-- Q75 -->
- **Annealing**: the last phase of pretraining, with a lower learning rate; a proposal is to put a small, highly relevant Romanian dataset there (national anthem, civil and penal code, basic geography, history), heavily oversampled. (chat, 28.12) <!-- T154 AS331 -->
- **Architecture**: the design of the model. Components named: SwiGLU, RoPE and PoPE, YaRN, cache compression, delta attention. (chat, 28.12) <!-- R127 Q140 -->
- **Transformer**: the usual architecture of LLMs. **Looped transformers** reuse the same layers several times. (chat, 27.12) <!-- R85 R90 -->
- **Dense / MoE** (mixture of experts): a dense model uses all its parameters for every token; a MoE uses only a part, which is cheaper at large sizes. A name such as 24A3B usually means about 24B parameters with 3B active. (chat, 27.12 and 28.12) <!-- Q88 Q78 AS359 -->
- **Ablation study**: changing one component at a time in small trials to see what helps. Proposed for choosing the architecture. (chat, 28.12) <!-- T86 Q189 -->
- **Chinchilla-optimal**: a rule for how much training data suits a model size. A member reports Romanian may follow a different curve. (chat, 27.12 and 28.12) <!-- R59 -->
- **Scaling laws**: rules of thumb linking model size, amount of data and compute. Came up about how much data a 2B or 10B model needs. (chat, 28.12) <!-- Q217 AS358 -->
- **Teacher model**: an existing model used to help train another, for example by generating or translating training data. gpt-oss-120B, Gemma and Muse Glimmer 1.5 30B were discussed; which writes Romanian best is contested. (chat, 28.12) <!-- Q219 AS363 R179 -->
- **Monolingual pretraining**: pretraining on one language only. Whether Romanian-only works is contested. (chat, 28.12) <!-- Q222 AS366 -->
- **FLOP, zettaFLOP**: a count of calculations; a zettaFLOP is 10^21. Used to size training and for the AI Act threshold. (chat, 27.12) <!-- Q92 Q93 Q95 -->
- **Inference**: running a trained model to get answers. (roles sheet) <!-- R58 -->
- **RAG** (retrieval-augmented generation): the model looks up documents before answering. Comes up: members' skills and apps. (chat, 27.12 and 28.12) <!-- R97 -->
- **Embedding model**: a model that turns text into numbers for search and RAG. Neurograf has two (160M and 560M), per its pipeline diagram; a member called them important for Romanian documents. (chat, 28.12) <!-- AS349 T179 -->
- **Demonstrator**: a small working app to show and compare models. Proposed for G5. (chat, 28.12) <!-- R129 T93 -->

## Data

- **Corpus**: a large collection of text used for training. (chat, 27.12) <!-- R54 -->
- **Diacritics**: ă, â, î, ș, ț. A member said about 70% of Romanian web text lacks them, and that some official pages use look-alike letters with a cedilla (a member's claim). On 28.12 it was said that Neurograf's cleaning corrects the cedilla letters but does not restore missing diacritics; whether that matters is contested. (chat, 27.12 and 28.12) <!-- T40 Q52 Q226 AS370 -->
- **FineWeb-EDU, FineWeb-2, FineMath**: large open datasets; Neurograf's pipeline diagram shows a stage translating FineWeb-Edu into Romanian (in progress, first 35 GB released). (chat, 27.12 and 28.12) <!-- R46 R47 R60 T35 R177 AS349 -->
- **HPLT, FuLG, Common Crawl**: other public text sources named for Romanian. (chat, 27.12) <!-- R61 R62 R66 -->
- **RoSfera**: a Romanian corpus linked to the Neurograf project; its licence for use here is an open question. (chat, 27.12) <!-- R54 Q94 -->
- **Opt-out / robots.txt**: a website's way to say its pages should not be collected. (chat, 27.12) <!-- R82 Q66 -->
- **Raw web dumps**: web text taken in bulk with little selection. A member, citing the Neurograf paper, said most of its corpus is of this kind. (chat, 28.12) <!-- AS366 -->
- **OCR**: turning scanned pages into text. Comes up: book and course donations. (chat, 28.12) <!-- Q211 PR66 -->

## Testing

- **Benchmark**: a fixed set of questions or tasks used to compare models. Comes up: G4. (chat, 27.12) <!-- T58 T92 -->
- **Test set**: questions kept aside for testing. **Contamination** means they leaked into training, so scores look better than they are. Raised on 28.12 about Neurograf's benchmark; not answered. (chat, 27.12 and 28.12) <!-- R95 T72 Q224 -->
- **Evaluation harness**: software that runs benchmarks on a model. OpenLLM-Ro publishes a Romanian one. (chat, 28.12) <!-- R133 Q79 -->
- **"Who wants to be a millionaire" (WWTBM) set**: a Romanian quiz question set named in the chat as a possible starting test. (chat, 27.12) <!-- R99 -->
- **Artificial Analysis**: a public site that ranks models on general benchmarks. Came up about the community bot's model. (chat, 28.12) <!-- R165 -->

## Compute

- **GPU**: the processor used to train models. **H100, B200, B300, Vera Rubin, V100** are NVIDIA types; **Gaudi2** is Intel's. (chat, 27.12 and 28.12) <!-- R9 R92 R165 -->
- **HPC**: high-performance computing, large clusters. **SLURM** is software that queues jobs on them. (chat, 27.12) <!-- R93 -->
- **GPUaaS / neocloud**: renting GPUs as a service / newer cloud firms that specialise in it. (chat, 27.12) <!-- R28 -->
- **EuroHPC**: the EU's joint supercomputing programme. Its **AI Factories** give compute through calls (Playground, Fast Lane, Large Scale, AI for Science); applying needs an institution or an eligible company. A representative of ICI Bucharest said there are HPC and AI Factory access calls and that an entity must apply. (chat, 27 and 29.12) <!-- R19 Q63 T22 AS414 Q254 -->
- **RO AI Factory**: a Romanian consortium in the AI Factories programme; a member noted large training there only from the end of 2027. (chat, 27.12) <!-- R15 -->
- **AIRi@UTCN**: an AI research institute in Cluj with GPUs (capacity is a member's claim). On 29.12 members spoke of Orange B200 servers there and of the group likely being able to use them; no access is agreed. (chat, 27 and 29.12) <!-- R9 R52 AS391 AS392 -->
- **ELI-NP / IFIN-HH (Măgurele)**: physics institutes with computing used to train Neurograf. (chat, 27.12) <!-- R31 -->
- **UTCN, UPB, ICI**: universities in Cluj and Bucharest and a Bucharest informatics institute, mentioned as possible partners. **RACAI**: the Romanian Academy's AI research institute; it publishes RoWordNet, a Romanian lexical database, shared on 28.12. (chat, 27.12 and 28.12) <!-- R5 R11 R16 R164 R173 -->

## Projects mentioned

- **Neurograf**: Romanian models trained from scratch: base models of 160M, 560M, 1.5B, 3.2B and 6B, the largest 6B. (chat, 27.12 and 28.12; public Hugging Face page; its pipeline diagram) <!-- R29 AS349 -->
- **OpenLLM-Ro / RoLlama**: a university project adapting open models to Romanian. (chat, 27.12) <!-- R22 R30 -->
- **LLMic**: a 3B Romanian-English model from scratch, Politehnica Bucharest. (chat, 27.12) <!-- R23 -->
- **BgGPT / INSAIT**: a Bulgarian model built on Google's Gemma, and the institute behind it; cited as an example. (chat, 27.12 and 28.12) <!-- R24 R139 -->
- **Olmo, Soofi, EuroLLM**: open models from abroad cited as examples (Olmo and Soofi publish code and data too). (chat, 27.12) <!-- R108 R109 R110 -->
- **Mistral, Llama, Gemma**: well-known open-weight model families. (chat, 27.12) <!-- R8 R25 R107 -->
- **nanochat**: small open training code, used by Neurograf with changes. (chat, 27.12) <!-- R103 -->
- **ROAI**: a national AI competition in Romania; its organisers were offered as a contact (nitro-ai.org, as named in the chat). (chat, 28.12) <!-- R174 T177 -->

## Law, licences, governance

- **Open weights vs open source**: open weights means you can download the model; fully open also publishes code and data. (chat, 27.12 and 28.12) <!-- R108 R109 AS320 -->
- **AI Act**: the EU law on AI. Article 53 covers general-purpose models: even open ones need a copyright policy and a public summary of training data. A member cited an indicative threshold of 10^23 FLOP and possible fines from August 2026. (chat, 27.12) <!-- R80 Q21 -->
- **GDPR**: the EU personal data law; applies to training data. (proposed agenda, 27.12) <!-- R111 -->
- **Licence**: the terms for using code, data or a model (for example Apache 2.0, CC BY 4.0, CC0). Not yet chosen by the community. (chat, 27.12 and 28.12) <!-- Q180 T78 -->
- **CLA** (contributor licence agreement): a signed agreement on rights to what you contribute. Named in the [`Romanian-AI-Initiative/contributors`](https://github.com/Romanian-AI-Initiative/contributors) repository, whose README says a licence and a contributor agreement (CLA) will be decided in the first sprint; not decided by the community. (public GitHub page, 28.12; chat, 28.12) <!-- Q180 A19 -->
- **Legal form**: association, SRL (Romanian limited company), university partnership or consortium. To be decided. (chat, 28.12; roles document) <!-- T12 T156 -->
- **Pull request, merge, fork, repository**: GitHub words for proposing a change, accepting it, your own copy, and a project folder. (chat, 28.12) <!-- R155 R157 -->
