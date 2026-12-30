# G2 Data and tokenizer

> [!NOTE]
> Roles on this page are not an official appointment: self-determined, a proposal for further review, temporary, and to be clarified later based on contribution.

[All groups](README.md) · [Status](#status) · [Deliverables](#deliverables) · [Open questions](#open-questions) · [Options](#options-on-the-table) · [Resources](#resources) · [Where to talk](#where-to-talk) · **[How to help now](#how-to-help-now)**

G2 collects, cleans and deduplicates Romanian text and builds the tokenizer (roles document, 27.12). <!-- P34 --> In the roles sheet the closest department is 03 Data, NLP & Tokenizer (roles sheet). The organizer's Sprint 01 list puts the pilot of the hand-written conversation corpus for post-training (called SFT) under G6 (chat, 28.12). <!-- T90 T94 --> The written data rule and licences sit with G6 (roles document, 27.12).

**New here?** [How to help now](#how-to-help-now) · [Where to talk](#where-to-talk)

Draft, as of 29.12.2026, 19:54 Romania time, with a few later items dated where they appear. Everything here is provisional. RAI is in formation. Sources are in brackets.

## Status

- **People:** sheet department 03 lists about 7 people; 1 allocation is marked "confirmed" in the draft sheet (self-claimed; nobody is appointed) (roles sheet, 29.12).
- **Coordinator:** no lead listed in the draft sheet (roles sheet, 29.12). The 27.12 roles document proposed one, to be confirmed (roles document, 27.12). No candidacy seen in the chat or the sheet up to 29.12, 19:54. <!-- T116 -->
- **Interim coordinators and leads:** the framework of 28.12 proposed choosing interim coordinators on 29.12, and none was chosen in the chat by then. An admin's recap says each development area and fundraising needs a Lead, to be voted on merit, and that own initiative often wins; on 29.12 an admin said no leads are confirmed yet. A later agenda proposal lists coordinators for 4 January (framework, 28.12; chat, 28 and 29.12). <!-- P147 T116 T124 P181 T147 P213 Q242 AS375 T193 -->
- **Who decides (proposed):** in the roles document, G2 answers for and carries out accepting a dataset; G1, G4 and G6 are consulted. State: proposed; the decision table as a whole is contested (roles document, 27.12). <!-- R37 P158 -->
- **Roles in the sheet:** data and tokenizer engineer, NLP specialist (also under department 05), language specialist, computational linguist. Most active allocations are marked "proposed", with one "confirmed" and one "to be confirmed" (all self-claimed drafts) (roles sheet, 29.12).
- **Work members reported or published (29 and 30.12),** claims, not checked by us: <!-- T145 -->
  - a [tokenizer comparison demo](https://huggingface.co/spaces/rai-llm/rai-tokenizer-demo) on Hugging Face, which compares Romanian tokenizers and shows token counts; <!-- R191 -->
  - a member's repository, posted in the group, whose description calls it a Romanian LLM data pipeline, tokenizer, training and evaluation; the member said they had trained a BPE tokenizer from scratch; <!-- R116 Q249 -->
  - tokenizer experiments another member posted in the group; <!-- R212 AS410 -->
  - a SuperBPE tokenizer a member trained on an RTX 3090, starting from an existing one; <!-- R206 -->
  - a prototype SFT dataset quality toolkit (v0.1.1, 46 automated tests passing, a separate technical check still to come, per its author), which checks structure, exact duplicates, Unicode and diacritics, and overlap between training and evaluation data; its author said they intended to prepare a dedicated repository in the organisation, and it is now public there: [`sft-quality-toolkit`](https://github.com/Romanian-AI-Initiative/sft-quality-toolkit) (created 29.12, posted in the G2 forum), described as a collaborative preview, not an adopted standard, with licence terms pending and an open issue proposing a schema and review criteria (Discord, 29 and 30.12; public GitHub page, checked 30.12); <!-- R201 AS399 T214 Q241 -->
  - a shared test corpus and harness to compare tokenizers, [`tokenizer-bakeoff`](https://github.com/Romanian-AI-Initiative/tokenizer-bakeoff) (Apache 2.0, created 30.12), posted in the G2 forum as scaffolding in progress; no results yet (Discord, 30.12; public GitHub page, checked 30.12);
  - [Rai-150M-Base](https://huggingface.co/rai-llm/rai-150m-base) (Apache 2.0), a base model a member trained on 3B tokens, with a [browser preview](https://huggingface.co/spaces/rai-llm/rai-chat); a member explained it is an experiment model to test the tokenizer, not the final product (Discord, 30.12; Hugging Face, checked 30.12).
- **Open roles:** none among this department's four roles in the sheet. The sheet counts 1 needed place for every role, as a placeholder, so this does not mean the group is full (roles sheet, 29.12).

## Deliverables

- By 4 January (Sprint 01): a data and tokenization strategy (chat, 28.12). <!-- T90 -->

**Later**

- By 15 January: the inventory of sources has started (roles document, 27.12; proposed). <!-- AS285 -->
- By 20 January, with G1 and G4: the technical strategy (base model, architecture, tokenizer, evaluation criteria) (roles document, 27.12; proposed). <!-- T132 -->
- By 31 January: a list of sources with the licence of each, a first pipeline, and a test of the tokenizer on Romanian (roles document, 27.12; proposed). <!-- T133 AS288 -->
- In a member's strategy plan, the data and language pillar shared with [G6](g6-language-legal.md) (a proposal, nothing voted; not public): by 1 March, 10 sources in a register, each with its licence, origin and who checked it; without a person responsible for rights and data by 18 January, nothing is collected; no personal data, and no source without a clear licence; the person is "to be chosen" (strategy plan, 28.12). <!-- P219 AS379 AS381 R192 T197 -->

These dates come from the roles document of 27.12 and are outdated as a calendar; see [decisions, item 14](../decisions.md#14-pace-and-calendar). <!-- P164 -->

## Open questions

Open or partly answered first.

- **Open.** Who takes the data side and the legal side of a proposed open register of data sources? No one signed up in the chat (chat, 29.12). <!-- Q233 -->
- **Partly.** Is it worth training a tokenizer from scratch? One member trained a SuperBPE tokenizer starting from an existing one, another trained a BPE tokenizer from scratch, and a third suggested looking at the tokenizer of salamandra-2b (Barcelona Supercomputing Center) (chat, 29.12). <!-- Q249 T232 -->
- **Open.** What licence does the RoSfera corpus have, and could RAI use it? (chat, 27.12) <!-- Q94 -->
- **Open.** Are the Neurograf experiment's datasets useful, and what lessons came out of it? (chat, 27.12) <!-- Q96 -->
- **Open.** Which licence, and which contributor agreement (CLA)? Said to be set in the first sprint. Shared with G6 (chat, 28.12). <!-- Q180 -->
- **Open.** Will the SFT pilot, its rules and licence be on the 4 January agenda? (chat, 28.12) <!-- Q137 T79 -->
- **Open.** Data and tokenizer decisions were flagged as still to be made (chat, 28.12). <!-- Q161 -->
- **Open.** Is the pretraining data already there? Asked when tokenizer work was reported under way; no direct answer yet. Up-to-date Romanian web crawl data was said to be needed, and later that evening members said good data, and much of it, is missing (chat, 28.12). <!-- Q205 R169 AS356 -->
- **Open.** Are the public corpora enough to train from scratch? Contested: FineWeb-2 (35B tokens) was said to be enough for 2B and, with FuLG, for 10B; another member holds the sources are not enough; the first then meant only what scaling laws need (chat, 28.12). <!-- Q217 AS358 AS361 -->
- **Open.** Is it a problem that so much training text has no diacritics? Contested (chat, 28.12). <!-- Q226 AS370 -->
- **Partly.** Shall members build a hand-written Romanian SFT dataset? Supported, starting with a pilot and rules (chat, 27.12 and 28.12). <!-- Q129 -->
- **Partly.** Is the translated FineWeb-EDU corpus legally usable? Opt-out handling not verified; the translation model's terms were not answered (chat, 27.12). <!-- Q66 -->
- Answered, as one member's claim: diacritics are essential because they change meaning (chat, 27.12). <!-- Q52 -->
- Answered, as claims: translation is used because there is not enough factual Romanian text for a larger model (chat, 27.12). <!-- Q49 -->
- Answered, as claims: Neurograf used several public corpora plus its own filtering of Common Crawl (chat, 27.12). <!-- Q50 AS97 -->
- Answered, as claims: SuperBPE, a tokenizer method, needed far fewer tokens on a Romanian sample (chat, 27.12). <!-- Q124 -->
- Answered: volunteers have offered to help with the tokenizer (chat, 27.12). <!-- Q5 T26 -->
- Answered, as a proposal: run a pilot of 20 examples per person before asking 100 people for 200 each; another member replied that small models need far more examples (chat, 28.12). <!-- Q132 -->
- Answered, as claims: could university professors donate Romanian course materials or books? Welcomed with caveats: a book is about 0.5 Mb of text (unit as written) while pretraining needs terabytes; copyright; many are scanned and need OCR; any extra Romanian data is valuable (chat, 28.12). <!-- Q211 AS345 -->

## Options on the table

**Sources**

- **An open register of data sources** in the community's GitHub: for each source, its origin, licence, personal data, right of use and who checked it; an AI drafts the entry and a person approves it; the first 10 sources by 4 January. Its proposer is looking for one person for data and one for legal matters. State: proposed by a member; no one signed up in the chat (chat, 29.12). <!-- P218 T196 R190 AS378 Q233 -->
- **Translate large English corpora** (FineWeb-EDU, FineMath) into Romanian. State: contested as a RAI route. Neurograf's pipeline diagram (posted in the chat, 28.12) shows a stage 2 that translates FineWeb-Edu into Romanian with its 6B model, for 350 to 400B more tokens (in progress, first 35 GB released). For: organic Romanian text is too little. Against: translation errors spread into the corpus, paid translation is very costly (one estimate is about 5 million EUR for FineWeb-EDU), and some providers forbid training on their output (chat, 27.12). <!-- T35 AS77 AS89 AS91 AS90 AS125 P64 AS349 R177 -->
- **Which translator.** An own Romanian model (one existing project used its own), an open translation model, or a paid service. State: open. Against open models: they made edge-case errors in Romanian, per one member. Against paid services: too costly, and some providers' terms forbid training on their output (chat, 27.12). Later: gpt-oss-120B was reported as tested best at Romanian, with a permissive licence, and Gemma 4 27B as making systematic errors; another member holds newer open models are much better. State: contested (chat, 28.12). <!-- AS81 AS78 R49 R57 AS363 Q219 R179 -->
- **Reuse Neurograf's corpus, pipelines and tokenizer,** or build our own. State: proposed, supported by one member; contested (the organizer said the aim is real model-building skill, not repackaging an existing model). For: saves building them. Against: licences need to be checked; one member said there is no choice without a comparison (chat, 27.12 and 28.12). <!-- P97 AS74 AS205 -->
- **Up-to-date Romanian web crawl data.** State: said to be needed for pretraining; which datasets is open (chat, 28.12). <!-- R169 -->
- **University course and book donations:** a member offered to ask university professors to donate Romanian courses or books, slower over the holidays. State: welcomed, with caveats: a book is about 0.5 Mb of text (unit as written) while pretraining needs terabytes; copyright; many books are scanned and need OCR. A member said books by authors who died before 1957 are free under international copyright, to be confirmed by someone with legal training (chat, 28.12). <!-- P198 T174 Q211 AS345 AS346 PR66 -->
- **Contacts offered:** someone at a university with datasets, and the organisers of ROAI, the national AI competition (nitro-ai.org, as named in the chat). State: open (chat, 28.12). <!-- T176 T177 R174 -->
- **Contact all existing Romanian groups** to see what data each has collected. State: proposed, no reaction (chat, 28.12). <!-- P197 -->
- **Any extra Romanian data** was asked for by a member (chat, 28.12). <!-- T179 -->
- A member said they have an idea for getting data; not described yet (chat, 28.12). <!-- T183 -->
- **Weight legal texts above blogs.** State: a member's view after a quick look, by which about 90% of the data is blogosphere text; unchecked. Old legal texts carry pre-modern spelling (chat, 28.12). <!-- AS371 R186 -->

**Tokenizer**

- **A quick tokenizer comparison by a member** (tokens per word, same Romanian corpus, without converting ş/ţ to ș/ț): salamandra-2b 1.623, against 1.345 for bpe-64k-ro70 and 1.281 for bpe-96k-ro70; the member read it as about 20% better compression for the latter two, with a vocabulary 3 to 4 times smaller. State: a quick test, not checked by us (chat, 29.12). <!-- AS416 T232 R218 -->
- **Own BPE tokenizer** tuned for Romanian, 64k to 128k vocabulary. State: in the organizer's AI-drafted planning images; contested, as SuperBPE needed fewer tokens on a sample (chat, 27.12). <!-- AS298 -->
- **SuperBPE** (tokens can span several words). State: supported by two members. For: fewer tokens and a more compact vocabulary, helps scaling. Against: nothing said (chat, 27.12). <!-- AS204 AS207 -->

**SFT corpus**

- **A dataset quality toolkit** for the SFT pilot (prototype, see [Status](#status)); its author offered to adapt it to the pilot's requirements and asked where to put it for review; an admin said to open repositories as needed (chat, 29.12). <!-- R201 T214 Q241 P237 -->
- **Members write conversations by hand:** pilot of 20 examples per person with a short writing guide, quality check, then towards 200. State: supported; the organizer listed an SFT pilot in Sprint 01 (under G6). For: no organic Romanian set is known to exist, and it is seen as the biggest bottleneck. Against: smaller models need far more examples; Neurograf's SFT used about 500k synthetic instructions (its pipeline diagram, 28.12) (chat, 27.12 and 28.12). <!-- P98 P100 T73 AS209 AS213 AS349 -->
- **Crowdsourced native corpus:** each member writes about 100 user/assistant examples from their own field. State: proposed; one member welcomed it and asked first for a common format, quality criteria and a reproducible evaluation method. For: a large native set across many fields (one member's estimate). Against: nothing said yet (chat, 28.12). <!-- T169 P193 AS338 P195 -->
- **How many examples.** For few, good ones: a 2023 study had good results with 1,000. Against: that works on very large base models; Neurograf's SFT used about 500k synthetic instructions (its pipeline diagram, 28.12) (chat, 28.12). <!-- AS219 AS224 AS210 R125 AS349 -->
- **Rules proposed for examples:** no AI-written text, no personal data, no copyrighted text; each one checked by someone else, legal, medical and financial ones by a domain expert; open licence (CC BY 4.0 or CC0) with the author's consent, checked by a lawyer; part kept unpublished as a test set. State: proposed; the lawyer check was seconded (chat, 28.12). <!-- P101 P102 P103 P104 T80 AS220 AS221 -->

**Data rules and identity**

- **No source enters the corpus without a recorded licence** (roles document, 27.12). State: supported (chat, 28.12). <!-- P163 -->
- **Keep a dataset inventory** (source, licence, personal data, right to use) and record which data went into each model version; the EU AI Act asks for a public summary of training data. State: proposed, supported (chat, 27.12). <!-- P39 P62 T32 -->
- **Honour robots.txt opt-outs** and let site owners check whether their page was used. State: no reaction (chat, 27.12). <!-- P65 AS126 R82 -->
- **A small "identity" dataset** (about 100 MB of highly relevant Romanian text: anthem, civil and penal code, geography, history), heavily repeated in the last training phase. State: proposed, no reaction. For: gives the model a Romanian identity. Against: nothing said yet (chat, 28.12). <!-- P184 T154 AS331 -->
- **A text-quality formula for Romanian,** shared as an image: a fidelity index (diacritics per letter) and a lexical surplus index, said to separate high from low quality text; its source was not given. State: shared, no discussion (chat, 28.12). <!-- R172 -->

## Assumptions to check

- How much Romanian text there is: members gave about 200 GB of organic, deduplicated web text, about 630 GB in the largest assembled set, and about 300 billion Romanian tokens used by LLMic; the 200 GB figure was contested (chat, 27.12). <!-- AS76 AS87 AS183 AS95 AS272 -->
- Data, not compute, is the main limit. Contested (chat, 27.12). On 28.12 a member said the need now is curated Romanian base datasets (chat, 28.12). <!-- AS73 AS328 AS143 AS142 -->
- About 70% of Romanian web text has no diacritics, and some official pages use the wrong (cedilla) characters; the 70% was restated on 28.12 (chat, 27.12 and 28.12). <!-- AS86 AS99 AS98 -->
- Neurograf converts cedilla letters and does not restore missing diacritics, per a page of its paper; a substantial part of its corpus has none (chat, 28.12). <!-- AS370 -->
- About 89% of the Neurograf corpus is raw web dumps, a member read from the paper (chat, 28.12). <!-- AS366 -->
- Neurograf's weak point is data quality, and its datasets are partly a black box. Contested: the sources are named (chat, 28.12). <!-- AS362 -->
- A better tokenizer matters: one sample took 106 tokens with Llama 3's tokenizer, 64 with Neurograf v1's and 41 with SuperBPE (chat, 27.12). <!-- AS204 -->
- Romanian is harder for models than English (claimed up to 20% more ambiguity) (chat, 27.12). <!-- AS96 AS85 R67 -->
- 100 volunteers can each write 200 examples. Contested (chat, 28.12). <!-- AS212 -->
- Training can start before data and tokenizer are finished, in the organizer's AI-drafted planning images (chat, 27.12). <!-- AS294 -->
- In the organizer's AI-drafted planning images, the first target is 1 trillion tokens of a multilingual corpus with Romanian well represented (chat, 27.12). <!-- AS311 AS79 P40 -->
- Little educational, factual or STEM text in Romanian is online (a member's claim, unchallenged) (chat, 28.12). <!-- AS343 -->
- A book as plain text is about 0.5 Mb (unit as written), while pretraining needs terabytes (a member's estimate, unchallenged) (chat, 28.12). <!-- AS345 -->

## Known problems

- Too little clean Romanian text, much of it without correct diacritics (chat, 27.12 and 28.12). <!-- PR18 -->
- Translating to fill the gap adds errors, costs a lot and can break a provider's terms (chat, 27.12). <!-- PR20 -->
- Licence and origin of existing and translated corpora are not established (chat, 27.12). <!-- PR28 -->
- No hand-written Romanian conversation data yet (chat, 27.12 and 28.12). <!-- PR37 -->
- Licences and text rights had no lawyer to own them; a member offered legal help on 28.12, and on 29.12 a member proposed themselves as lead of Governance, Legal & Security (self-proposed) (chat, 28 and 29.12). <!-- PR10 T156 T210 -->
- SFT is described as the hard part: the SFT data of existing Romanian models is synthetic or translated, which a member says spoils expression; native, human-written Romanian SFT data is missing. State: recurring (chat, 28.12). <!-- PR63 AS339 -->
- Little Romanian STEM or educational text online (a member's claim). State: raised (chat, 28.12). <!-- PR65 -->
- Books and courses raise copyright questions and need OCR. State: raised (chat, 28.12). <!-- PR66 -->

## Resources

Members' descriptions; licences mostly unchecked.

- [Tokenizer comparison demo](https://huggingface.co/spaces/rai-llm/rai-tokenizer-demo) (chat, 29.12). <!-- R191 -->
- Two members' repositories with tokenizer work, posted in the group; not linked here (chat, 29.12). <!-- R116 R212 -->
- [salamandra-2b](https://huggingface.co/BSC-LT/salamandra-2b), a Barcelona Supercomputing Center model, suggested for its tokenizer; licence not checked (chat, 29.12). <!-- R218 -->
- Datasets of the NLP team at UPB (ReaderBench): https://huggingface.co/readerbench/datasets#repos (chat, 28.12). <!-- R135 AS246 -->
- OpenLLM-Ro on Hugging Face (its models, datasets and benchmarks): https://huggingface.co/OpenLLM-Ro (chat, 27.12). <!-- R22 AS174 -->
- Neurograf on Hugging Face (its models and artefacts): https://huggingface.co/Neurograf ; a pipeline diagram of the project, shared on 28.12, shows an 80k BPE tokenizer and the RoSfera corpus (about 630 GB, diacritics repaired, which its paper narrows to converting cedilla letters, curriculum weighting) (chat, 27.12 and 28.12). <!-- R29 R45 R48 R68 AS349 R171 AS370 -->
- [Neurograf v1 paper](https://arxiv.org/pdf/2610.13134), with its data mix and diacritics handling (chat, 28.12). <!-- R68 -->
- [Romanian Civil Code, base form, on Portal Legislativ](https://legislatie.just.ro/Public/DetaliiDocument/1); reuse terms not checked (chat, 28.12). <!-- R186 -->
- RoSfera, a Romanian corpus of about 630 GB per Neurograf's pipeline diagram (licence question open) (chat, 27.12 and 28.12; no link shared). <!-- R54 AS349 -->
- Web corpora named: FineWeb-2, HPLT, FuLG, Wikipedia, parliament and law texts, Common Crawl (chat, 27.12; no links shared). <!-- R60 R61 R62 R63 R64 R65 R66 -->
- English sets for translation: FineWeb-EDU (being translated in Neurograf's stage 2, see above), FineMath (chat, 27.12 and 28.12; no links shared). <!-- R46 R47 R177 -->
- RACAI, the Romanian Academy's AI research institute, suggested as a source of structured data; contacting them was proposed, no follow-up seen: https://www.racai.ro/ (chat, 28.12). <!-- R164 T155 -->
- A paper recommended for its method and part of its curation data: https://arxiv.org/abs/2501.07124 (chat, 27.12). <!-- R101 AS169 -->
- SuperBPE; a member's tokenizer research (its author plans to publish the code later; not published yet) (chat, 27.12). <!-- R118 R89 T54 Q70 AS133 -->
- Proposed hand-written SFT corpus (not built yet) (chat, 27.12). <!-- R121 -->
- [RoWordNet](https://www.racai.ro/tools/text/rowordnet/), the Romanian Academy's (RACAI) lexical database, shared for data and language quality (chat, 28.12). <!-- R173 -->
- Text-quality maps and formula for Romanian (an image; source not given) (chat, 28.12). <!-- R172 -->

## Skills wanted

- Advanced computational linguistics (marked to be consolidated in the roles sheet; the sheet's keyword search finds no member, while its computational linguist role has one proposed allocation) (roles sheet). <!-- T28 -->
- People to write conversation examples (pilot supported; the organizer listed an SFT pilot under G6 in Sprint 01) and to review them, with domain experts for law, medicine and finance (review rule proposed, no reaction) (chat, 28.12). <!-- P100 P102 -->
- Data licensing, together with G6 (roles document, 27.12). <!-- P163 -->

## Where to talk

- Discord, [channel #g2, server by working group](https://discord.gg/kBUnDrbmE9) (`g2-date-si-tokenizer`), pinned in the main group. State: in use; not chosen by a group vote. An admin's recap names it for targeted communication, and the main group has been admins-only since 29.12, with other discussion pointed to Discord (chat, 28 and 29.12). <!-- R153 T192 T231 -->
- The data rule and licences sit with G6 (roles document, 27.12): also channel #g6 (chat, 28.12). <!-- T135 -->
- How to join a group at all: [index](README.md).

## How to help now

- Inventory data sources, with the licence of each (roles document, 27.12; proposed). <!-- T133 -->
- Take part in the SFT pilot if it goes ahead: a short writing guide first, then 20 hand-written examples per person, with no text copied from AI (chat, 28.12; proposed; the organizer listed the SFT pilot under G6 in Sprint 01). <!-- P100 P101 T78 -->
- Test a tokenizer on Romanian (roles document, 27.12; proposed). <!-- T133 -->
- The proposed open register of data sources is looking for one person for data and one for legal matters (chat, 29.12). <!-- Q233 T196 -->
- The organizer's posts of 30.12: write "vreau sa ajut" (I want to help) in the department on Discord, after which, the post says, a lead (self-proposed) gives a small task of 1 to 2 hours; and, in a first contribution challenge until 4 January for things under an hour, add a Romanian text source with its licence or write 3 question-answer pairs for the SFT set, then reply in the thread (Discord, 30.12).
