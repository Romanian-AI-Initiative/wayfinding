# Resources

Draft for review. Resources named or shared in the community, by kind. State as of 29.12.2026, 19:54 Romania time.

- **Why** is the reason members gave. Figures and claims about a resource are members' claims, not checked.
- **Looked at** means whoever compiled this draft opened it. **Not opened** means only the description from the chat is known.
- Being listed is not an endorsement or a partnership. No partnership or compute allocation is confirmed.
- Personal profiles, personal sites and individuals' own repositories are left out on purpose. Members' companies and commercial offers are described without a link.

Contents:

- [Community spaces](#community-spaces)
- [Romanian models and teams](#romanian-models-and-teams)
- [Institutions, companies and possible partners](#institutions-companies-and-possible-partners)
- [Datasets and corpora](#datasets-and-corpora)
- [Evaluation and benchmarks](#evaluation-and-benchmarks)
- [Papers, reports and reading](#papers-reports-and-reading)
- [Code and tools](#code-and-tools)
- [Compute and funding programmes](#compute-and-funding-programmes)
- [Legal and policy](#legal-and-policy)
- [Comparable projects and models abroad](#comparable-projects-and-models-abroad)
- [The community's own documents](#the-communitys-own-documents)

Ideas about these resources: [ideas.md](ideas.md). Open choices between them: [decisions.md](decisions.md).

## Community spaces

No group vote has decided which of these is the project's home. An admin's recap for new members (posted on 28.12 and twice on 29.12) names the Discord server by working group for targeted communication and the GitHub organisation for all code, documentation and repositories; the organizer reposted the GitHub point twice. (chat, 28 and 29.12) <!-- T192 P214 -->

- **[GitHub `Romanian-AI-Initiative`](https://github.com/Romanian-AI-Initiative)**: set up 28.12; described by its creator as RAI's organisation (initiative in formation), a collaborative space open to all: add yourself, then create repositories. State: in use; named in an admin's recap; no group vote. About 25 members; its owners are its creator and the two people who started the initiative; its repositories are `contributors` and `wayfinding` (public page, checked 29.12). Looked at. (chat, 28 and 29.12; public page) <!-- R154 P176 P214 -->
- **[`contributors` repository](https://github.com/Romanian-AI-Initiative/contributors)**: in `Romanian-AI-Initiative`; anyone adds `contributors/<username>.md` by pull request, and a pull request that changes only your own file merges itself. Close to 30 files on 29.12. Looked at. (chat, 28.12; GitHub, 29.12) <!-- R155 -->
- **[Discord by working group](https://discord.gg/kBUnDrbmE9)**: described by its creator as open to everyone, with announcements, general channels, a channel per group G1 to G7, a town hall and voice rooms; opened 28.12 and pinned in the main group that day. The organizer counted about 50 members that evening, and about 95 of about 300 on 29.12; its general channel was named as the main one, and one member said the channel link did not work. State: in use; named in an admin's recap; an admin said it was chosen by discussion, in effect voted; no vote is seen in the chat. Not opened. (chat, 28 and 29.12) <!-- R153 R185 Q223 AS387 AS400 -->
- **Discord thread on model and pre-training (G1)**: a member proposed on 28.12 moving the architecture talk there and posted its link; open it from inside the server by working group. Not opened. (chat, 28.12) <!-- R160 -->
- **Discord threads opened or pointed to on 29.12**: available GPU resources, in `#g3-compute-si-infrastructura`, started by an admin for members to list what they can contribute; and Governance, Legal & Security, where a self-proposed lead asked Legal, Governance, Safety and Linguistics members to answer by 30.12, 14:00. Open them from inside the server. Not opened. (chat, 29.12) <!-- R207 T222 T211 -->
- **Hugging Face space for the group**: on 28.12 a member took on setting one up and said they would give others access; later that day the same member said the group has GitHub and Hugging Face; no link to a space described as the group's was posted in the main group. State: in progress; not settled as the community's space. A tokenizer demo Space under `rai-llm` was posted on 29.12 (see [Code and tools](#code-and-tools)); the chat does not say whether it is this one. (chat, 28 and 29.12) <!-- R55 T142 R191 -->
- **WhatsApp group "RAI"** [link in the pinned message]: the main group, named "ARION" for about an hour on 29.12. Since 29.12, 18:10 only admins can send messages; the admin who set it said this keeps the group to what concerns the whole community, with other discussion on the Discord. (chat, 27 and 29.12) <!-- R1 T231 P244 -->

## Romanian models and teams

- **[OpenLLM-Ro](https://huggingface.co/OpenLLM-Ro)**: university and research project (UPB, University of Bucharest, ILDS) making open Romanian models since 2024. Why: build on it and invite the team rather than compete. Some models have non-commercial licences (claim). Not opened. (chat, 27.12) <!-- R22 -->
- **[RoLlama](https://huggingface.co/OpenLLM-Ro/RoLlama3.1-8b-Instruct)**: Llama-based Romanian models from OpenLLM-Ro. Why: the baseline a new model must beat or add to. Not opened. (chat, 27.12) <!-- R30 -->
- **LLMic (UPB)**: 3B Romanian-English model trained from scratch at Politehnica Bucharest. Why: an existing from-scratch Romanian model and a team to contact. Apache 2.0 and about 1T tokens (claim). Not opened. (chat, 27.12) <!-- R23 -->
- **[Neurograf](https://huggingface.co/Neurograf)**: Romanian models trained from scratch: base models of 160M, 560M, 1.5B, 3.2B and 6B, two embedding models (160M and 560M), assistant (SFT) models of 1.5B, 3.2B and 6B, and a 6B Translate model (Hugging Face page, checked 28.12; a pipeline diagram of the project, shared on 28.12). The Hugging Face model list showed the base models, a 6B instruct model and the Translate model; the embedding models and the 1.5B and 3.2B assistant models are from the diagram. The diagram also gives pretraining on 131B tokens, SFT on about 500k synthetic instructions and about 10 ZettaFLOP over 3 months on two servers with 4 and 8 H100 GPUs. Why: named as a starting point, baseline and reference. The agenda document describes v1 as an experimental demonstrator (claim). Looked at. (chat, 27.12 and 28.12) <!-- R29 R156 AS268 AS349 R171 --> Challenged and defended in the chat on the evening of 28.12 (raw web share, training on Romanian only, benchmark contamination, missing diacritics); nothing was checked. (chat, 28.12) <!-- AS362 AS366 AS367 Q224 -->
- **Older Romanian 360M models**: earlier small models. Why: to judge what small sizes can do. No link given. Not opened. (chat, 28.12) <!-- R132 -->
- **RoBERT**: described as the first BERT made for Romanian. Not opened. (chat, 27.12) <!-- R51 -->
- **A member's own architecture experiment**, still in training. Not opened. (chat, 27.12) <!-- R90 -->
- **Faur-AI**: a private Romanian AI project. Why: possible project to join or work with. Not discussed further. Not opened. (chat, 27.12) <!-- R114 -->
- **Routes to the teams**: a member knows someone behind the OpenLLM-Ro models; no introduction offered yet. (chat, 27.12) <!-- R106 -->

## Institutions, companies and possible partners

All potential. None confirmed.

Universities, institutes, public bodies:

- **UTCN (Technical University of Cluj-Napoca)**: partner in RO AI Factory. Why: possible coordinating institution. No formal commitment. Not opened. (chat, 27.12) <!-- R11 -->
- **ICI Bucharest**: research institute in the RO AI Factory consortium. Why: infrastructure collaboration proposed. A representative was added to the group on 29.12, said ICI takes part in EuroCC3, BSC AI Factory and RO AI Factory, and that an entity must apply to the access calls (claim). Not opened. (chat, 27 and 29.12) <!-- R16 R216 R217 AS414 -->
- **[RACAI](https://www.racai.ro/)**: AI research institute. Why: a member suggested contacting it for structured Romanian data. Not opened. (chat, 28.12) <!-- R164 -->
- **Institute of Research for Artificial Intelligence**: named by the organizer among the RO AI Factory consortium members. Not opened. (chat, 27.12) <!-- R17 -->
- **Romanian government**: possible partner. Why: a member says a national effort needs it; the organizer prefers to avoid bureaucracy. No state support today. (chat, 27.12) <!-- R12 -->
- **Just.AI public consultation**: proposed in a member's strategy plan as a first talk with a user; said to close on 21 January (claim). No link. Not opened. (strategy plan, 28.12) <!-- R193 -->

Companies and networks:

- Companies offering compute, hosting or infrastructure help: two named by members of their own companies, one through a comment the organizer relayed into the chat; capacity as said, unconfirmed. Not opened. (chat, 27.12; roles sheet) <!-- R20 R4 R13 -->
- **HRIA**: named as a possible source of infrastructure; what it offers was never answered. Not opened. (chat, 27.12) <!-- R10 -->
- **Transilvania IT Cluster**: in the RO AI Factory consortium. Why: industry partnerships. Not opened. (chat, 27.12; roles sheet) <!-- R18 -->
- Members' companies and a technical community, listed in the roles sheet as potential partners for AI engineering, security and red-teaming, open source and mentoring, a technical community, or training and MLOps; none confirmed. Not opened. (chat, 27.12; roles sheet) <!-- R42 R145 R143 R147 R144 -->
- Communication and visibility help was offered by a member. Not opened. (chat, 27.12) <!-- R81 -->
- A member offered to share the initiative in their own network. Not opened. (chat, 27.12) <!-- R56 T43 -->
- **[nitro-ai.org](https://nitro-ai.org/)**: named in the chat as the organisation behind ROAI, a national AI competition, and AI education (two members). Why: data contacts; a member offered to contact the person responsible. Not opened. (chat, 28.12) <!-- R174 T177 -->
- **Orange**: named by a member as an NVIDIA partner with B200 servers at AIRi in Cluj (claim). Not opened. (chat, 29.12) <!-- AS392 -->
- **NVIDIA and Intel**: a member offered direct contacts; talks need a legal entity, such as an NGO (as said). Not opened. (chat, 29.12) <!-- R215 -->
- **Perplexity**: a member thinks talks could start about taking the model; no reply. Not opened. (chat, 29.12) <!-- R194 -->
- A hardware company a member named, as possibly offering hardware support. No link. Not opened. (chat, 29.12) <!-- R208 -->

## Datasets and corpora

Licence and origin of these are not checked; nothing here is cleared for use.

- **RoSfera**: a large Romanian corpus linked to the Neurograf project, about 630 GB per the project's pipeline diagram, with diacritics repaired and curriculum weighting. A page of the paper narrows the repair to converting cedilla letters; missing diacritics are not restored. Why: called the largest Romanian set. Licence for use here: asked, not answered. Not opened. (chat, 27.12 and 28.12) <!-- R54 AS349 AS370 -->
- **FineWeb-Edu, Romanian translation**: an English educational web dataset. Neurograf's pipeline diagram (posted 28.12) shows a stage 2 that translates it into Romanian with the 6B model, for 350 to 400B more tokens for RoSfera 2 (in progress, first 35 GB released). Why: original Romanian text is too little for larger models, and educational text is said to be scarce. Licence: partly answered (opt-out handling not verified); translator-model terms: not answered. No link. Not opened. (chat, 27.12 and 28.12) <!-- R46 Q66 R177 AS349 -->
- **FineMath, Romanian translation effort**: maths data being translated. Why: material Romanian lacks. Not opened. (chat, 27.12) <!-- R47 -->
- **Sources named as used for Neurograf data**: FineWeb-2, HPLT, FuLG, Wikipedia, parliament texts, law texts. Why: part of its Romanian pre-training mix. Exact sources and licences of parliament and law texts not stated. Not opened. (chat, 27.12) <!-- R60 R61 R62 R63 R64 R65 -->
- **Common Crawl**: web crawl, named as a possible source of extra Romanian text. Not opened. (chat, 27.12) <!-- R66 -->
- **Up-to-date Romanian web crawl data**: said to be needed for pretraining; which datasets is open. No link. (chat, 28.12) <!-- R169 Q205 -->
- **[ReaderBench datasets](https://huggingface.co/readerbench/datasets)**: from a UPB language team. Why: good datasets, said to underlie some Romanian models. Not opened. (chat, 28.12) <!-- R135 -->
- **[RoWordNet](https://www.racai.ro/tools/text/rowordnet/)**: the Romanian Academy's (RACAI) lexical database. Why: data and language quality. Not opened. (chat, 28.12) <!-- R173 -->
- **[Portal Legislativ: the Romanian Civil Code, base form](https://legislatie.just.ro/Public/DetaliiDocument/1)**: official legal texts, shared in a discussion of data weighting. An old form uses pre-modern spelling, so it would need checking before use. Reuse terms not checked. Not opened. (chat, 28.12) <!-- R186 AS371 -->
- **Organic Romanian instruction set (not built yet)**: proposed human-written user and assistant examples, about 20,000. Why: said to be the biggest gap, and said not to exist yet (claim). A further proposal (28.12): each member writes about 100 examples from their own field. See [ideas.md](ideas.md). (chat, 27.12 and 28.12) <!-- R121 T169 P193 -->
- **Open register of data sources (proposed, not built)**: for each source its origin, licence, personal data, right of use and who checked; an AI drafts the entry and a person approves; first 10 sources by 4 January (target). Its author asked for one data person and one legal person. (chat, 29.12) <!-- R190 P218 -->

Translation tools for data:

- **Google's translation Gemma**: suggested for translating training data accurately; terms for training use not checked. Not opened. (chat, 27.12) <!-- R49 -->
- **Google Translate**: priced as a cost benchmark (about 5 million EUR to translate FineWeb-EDU, claim). Not opened. (chat, 27.12) <!-- R57 -->

## Evaluation and benchmarks

- **[OpenLLM-Ro evaluation harness](https://github.com/OpenLLM-Ro/lm-evaluation-harness)**: Romanian community's evaluation harness. Why: see what exists before starting a new one. Not opened. (chat, 28.12) <!-- R133 -->
- **Proposed Romanian test set and benchmark runs**: a member offered to propose a shared test set; some benchmarks started. Why: compare models on the same questions. Not delivered yet. (chat, 27.12) <!-- R95 -->
- **"Who wants to be a millionaire" question set**: a Romanian quiz-show question set, named in the chat as a possible starting test. Size, licence and contamination unknown. Not opened. (chat, 27.12) <!-- R99 -->
- Evaluation tooling examples were offered by members. No link. Not opened. (chat, 28.12) <!-- R167 T164 -->
- **A member's note on Romanian number and date format errors**: Why: errors worth testing. Link held back (personal site). Not opened. (chat, 27.12) <!-- R96 -->
- **A member's Romanian evaluation and AI-safety suite**, posted in the group: Apache 2.0, with 100 probes x 3 runs and 108 diacritics pairs, a leaderboard on a Hugging Face Space, tokenizer and from-scratch pretraining experiments and a 300M base checkpoint on Hugging Face (claims). No link here. Not opened. (chat, 29.12) <!-- R212 R213 AS410 -->
- **SFT dataset quality toolkit (prototype v0.1.1)**: checks structure, exact duplicates, Unicode and diacritics and train/eval overlap; 46 automated tests (claim). No link; its author said they are preparing a repository for it, `sft-quality-toolkit`, meant for the organisation. (chat, 29.12) <!-- R201 T214 AS399 -->
- **A local inference, testing and evaluation environment**: model-independent, being prepared; a member said they intend to open it to the community after an audit; real inference and model performance are not yet validated (their roadmap). No link. (chat; technical roadmap, 29.12) <!-- T203 AS388 -->

## Papers, reports and reading

- **[Neurograf v1 paper](https://arxiv.org/pdf/2610.13134)**: a public paper on how the models were built. Why: proof a Romanian chain was built locally; reference for cost estimates; named on 28.12 as reading before design. One page, shared as an image, gives about 9% institutional and 2% literary and encyclopedic text, and says cedilla letters are converted while missing diacritics are not restored. Not opened beyond that page. (chat, 27.12 and 28.12) <!-- R68 AS364 AS370 -->
- **Learning resources a member listed** for students and newcomers: NB-Data, the Diamant AI newsletter, The Neural Maze, and a tutorial from The Hyperplane on building a local on-device assistant. Links not listed here. Not opened. (chat, 28.12) <!-- R181 R182 R183 R184 T184 -->
- **[arXiv 2501.07124](https://arxiv.org/abs/2501.07124)**: recommended for its method and part of its curated data; title not stated. Not opened. (chat, 27.12) <!-- R101 -->
- **[arXiv 2611.21885](https://arxiv.org/abs/2611.21885)**: shared during an exchange on whether frontier models can edit a model's weights; title not given. Not opened. (chat, 28.12) <!-- R170 -->
- **LIMA study (2023)**: good results with about 1,000 well-chosen instruction examples. Why: quality over volume; another member holds it applies only to strong base models. Not opened. (chat, 28.12) <!-- R125 -->
- **SuperBPE**: tokenization with multi-word tokens. Why: said to help scaling and make the vocabulary more compact. Not opened. (chat, 27.12) <!-- R118 -->
- **[BigScience BLOOM organisation paper](https://openreview.net/references/pdf?id=xZiOhDnVqP)**: working groups and documented decisions (section 2). Why: model for open governance. Not opened. (chat, 27.12) <!-- R112 -->
- **Debian governance**: meritocratic open-source project with ways to contest decisions. Why: template for voting and appeals. Not opened. (chat, 27.12) <!-- R115 -->
- **LLM architecture gallery**: an overview of model architectures by a public author. Why: help choose components. Link held back (personal site). Not opened. (chat, 28.12) <!-- R130 -->
- **Looped transformers**: a Hugging Face Space (link held back, personal account) and a [video](https://youtu.be/Au3czL4O4vA). Why: possible architecture to consider. Not opened. (chat, 27.12) <!-- R85 R86 -->
- **Candidate architecture parts** (SwiGLU, PoPE or RoPE, YaRN, cache compression, delta attention): known components to choose between by small ablations. (chat, 28.12) <!-- R127 -->
- **Romanian scaling curves (image)**: a member's figure saying Romanian needs a different tokens-per-parameter ratio than English (claim). Not in this repo. (chat, 27.12) <!-- R59 -->
- **[European AI model releases of 2026](https://dailyaibrief.com/lists/european-ai-model-releases-of-2026)**: a web list shared by a member. Not opened. (chat, 29.12) <!-- R220 -->

## Code and tools

Training and data:

- **Neurograf data pipelines**: ingestion, cleaning, filtering, classification, said to be published as open source. Why: pre-training data is called the key factor. Not opened. (chat, 27.12) <!-- R45 -->
- **A member's tokenizer research**: its author plans to publish the code later; not published yet. Why: tokenizer work for Romanian. (chat, 27.12) <!-- R89 -->
- **Neurograf tokenizer**: Romanian-optimised. Why: fewer tokens for the same text (sample counts claimed). Not opened. (chat, 27.12) <!-- R48 -->
- **nanochat, as modified by Neurograf**: training code with small changes. Why: reusable. Not opened. (chat, 27.12) <!-- R103 -->
- **A member's simulator and deterministic Romanian corpus generator**: for experiments with very small models on CPU (tokenization, memory, generalisation tests). Offered as experience; no link, sharing not discussed. (chat, 28.12) <!-- R178 T180 AS353 -->
- **A member's repository, posted in the group**: its description calls it a Romanian LLM data pipeline, tokenizer, training and evaluation; it has a strategy document and pretraining experiments, and it began as a collection of discussion and open decisions. The member said they had trained a BPE tokenizer from scratch. Not an agreed project repository. No link here. Not opened. (chat, 27 to 29.12) <!-- R116 R117 R204 -->
- **[RAI tokenizer comparison](https://huggingface.co/spaces/rai-llm/rai-tokenizer-demo)**: a Hugging Face Space a member posted, to compare Romanian tokenizers and see token counts. Not opened. (chat, 29.12) <!-- R191 -->
- **NVIDIA Nemotron**: training pipeline and a small mixture-of-experts model. Why: source of speed figures for compute planning (claims). Not opened. (chat, 27.12) <!-- R91 -->
- **Neurograf opt-out check**: a server to see whether a web page was used as training material. Why: answers licence concerns about web text. Not opened. (chat, 27.12) <!-- R82 -->

Applications and agents:

- **Model-agnostic demonstrator (proposed, not built)**: web app and API to compare models on Romanian scenarios, offered by a member for 4 January. Why: a test harness from baselines to future checkpoints. (chat, 28.12) <!-- R129 -->
- **A member's retrieval and data tools**: Why: evaluation and retrieval experience in the group. Links held back (personal repositories). Not opened. (chat, 27.12) <!-- R97 R98 -->
- **[Mistral 5 Flash](https://docs.mistral.ai/models/mistral-5-flash)**: a member runs it on their own hardware as a community bot on Discord, available to all. Why: a shared AI helper for the community. Not opened. (chat, 28.12) <!-- R165 -->
- **A website pointed to as similar** during the discussion on a hand-written Romanian instruction set; what it does and who runs it were not said; not linked here. (chat, 27.12) <!-- R122 -->

Working tools:

- **GitHub**: proposed place for public proposals, decisions and merges. (chat, 27.12) <!-- R113 -->
- **Chat platforms named**: Discord, [Zulip](https://zulip.com/), Slack, Mattermost, Matrix with Jitsi. Where to work: see [decisions.md](decisions.md). (chat, 27.12) <!-- R71 R72 R73 R74 R75 -->
- **Knowledge notes**: Notion and Obsidian were named. (chat, 27.12) <!-- R26 R27 -->
- **AI assistants**: Claude and Codex were used to draft material. (chat, 27.12) <!-- R38 R39 -->
- **Chat translation**: Google Lens and Meta AI in WhatsApp let non-Romanian readers follow. (chat, 27.12) <!-- R120 -->
- **Video with AI**: a [YouTube video](https://youtu.be/7V48PAr27j4) on making presentation videos, also in Romanian. Not opened. (chat, 27.12) <!-- R87 -->
- **Omarchy**: an open-source project suggested as a model for running this one. What to copy was not said. Not opened. (chat, 27.12) <!-- R21 -->

## Compute and funding programmes

Nothing below is allocated to the project. See also [skills-and-gaps.md](skills-and-gaps.md).

- **EuroHPC AI Factories access** ([access calls](https://www.eurohpc-ju.europa.eu/supercomputers/supercomputers-access-calls_en), [Fast Lane](https://eurohpc-ju.europa.eu/fast-lane-access-ai-factories_en)): EU calls for GPU time (Playground, Fast Lane up to 50,000 hours, Large Scale, AI for Science). Why: access can be free for eligible AI SMEs and, through dedicated mechanisms, for certain research projects; applying needs an institution. Not opened. (chat, 27.12) <!-- R19 -->
- **[RO AI Factory](https://ro-aifactory.eu/#about)**: Romanian consortium (ICI, UPB, UTCN and others). Why: a stage for scaling; large training said to be from end of 2027. Not opened. (chat, 27.12) <!-- R15 -->
- **AIRi@UTCN**: Cluj research institute and AI Factory cluster, 32 NVIDIA B200 said to be running, for academics, startups and SMEs (claim). A member offered to ask about interest. On 29.12 the organizer said the project would have B200s there, and a member said Orange has 4 servers of 8 B200 there, with 16 planned (claims); no access is agreed. Not opened. (chat, 27 and 29.12) <!-- R9 R52 AS391 AS392 -->
- **ELI-NP / IFIN-HH (Magurele)**: national lab where Neurograf was trained. Why: possible HPC route; access terms unknown; a member has old contacts. Not opened. (chat, 27.12) <!-- R31 R102 -->
- **Politehnica Bucharest GPU cluster (SLURM)**: about 3 H100 for students, more with a collaboration (claim). Why: compute through a university tie. On 29.12 another member mentioned H100s there. Not opened. (chat, 27 and 29.12) <!-- R93 -->
- **Commercial GPUs**: a member offered commercial compute, not available yet (claim). Unconfirmed. Not opened. (chat, 27.12) <!-- R28 -->
- **Offers and plans posted on 28.12, around 18:00 Romania time**: a member offered access to a GPU cluster for tests (size and type not confirmed); a member offered GPU brokerage and capital commercially. None is allocated to the project. (chat, 28.12) <!-- T165 T166 T167 AS336 PR61 -->
- **An EU-funded data centre under construction**: mentioned in passing, unnamed. (chat, 27.12) <!-- R100 -->
- **[Gaudi2 server listing](https://www.theserverstore.com/supermicro-ai-training-superserver-sys-820gh-tnr2-8x-gaudi-2-gpu-accelerator-8u-nvme-server)**: an 8x Gaudi2 server type, linked in the chat during the compute discussion. Not opened. (chat, 27.12) <!-- R94 -->
- **Google for Startups**: suggested by a member as a possible way to get more hardware, with hosting in the EU; eligibility not checked. Not opened. (chat, 27.12) <!-- R78 -->
- **NVIDIA Inception**: vendor programme; benefits not checked. A member offered to help with the application once things are set up. Not opened. (chat, 27 and 29.12) <!-- R79 T223 -->
- **[hostman.com initiative grant](https://hostman.com)**: EU host said to offer 10,000 EUR to initiatives (claim, not checked). Not opened. (chat, 28.12) <!-- R136 -->
- **NVIDIA research grant**: said by a member to offer resources to universities and others. No link. Not opened. (chat, 29.12) <!-- R209 -->
- **AWS and Azure start-up programmes**: named by a member. No link. Not opened. (chat, 29.12) <!-- R210 -->
- **Commercial offers from members, 29.12**: brokerage of rented GPU clusters and of H100 or B300 servers, and a B300 server for sale. None is taken up or allocated. No links. (chat, 29.12) <!-- R203 R205 AS403 AS404 -->
- **Routes through China (proposed)**: a member said they sent a request for GPU access through a Romania-China chamber of commerce, and another offered to ask a vendor of Chinese origin; others raised EU-level concerns. (chat, 29.12) <!-- R214 R211 AS411 -->
- **National and EU funding sources** (MCID, ADR, PNRR, Digital Europe, Horizon Europe, EuroHPC): listed in a member's funding pitch as sources to explore; none confirmed. (funding pitch, 29.12) <!-- R198 -->

## Legal and policy

- **[AI Act article 53 and the Commission's guidance on general-purpose models](https://digital-strategy.ec.europa.eu/en/faqs/guidelines-obligations-gpai-providers)**: duties for general-purpose models. Why: a copyright policy and a public training-data summary are needed even for open source. Not opened. (chat, 27.12) <!-- R80 -->
- Methods linking regulation to evidence were mentioned as relevant to AI Act work. (chat, 28.12) <!-- R162 -->

## Comparable projects and models abroad

- **BgGPT and INSAIT (Bulgaria)**: a model continued from Google's Gemma on Bulgarian text, built and maintained by the INSAIT institute. The model is said to be used by the tax agency, and INSAIT is said to have received tens of millions of EUR from government and companies (claims). Why: the model of the adapt-an-open-model route. A member offered an introduction; no go-ahead yet. Not opened. (chat, 27.12 and 28.12) <!-- R24 R138 R139 -->
- **Soofi (Germany)** ([code](https://github.com/soofi-project/Soofi-Pretraining), [models](https://huggingface.co/Soofi-Project)): dense 30B model described as truly open source, not only the weights; its pretraining code was linked. Why: example of full openness. Not opened. (chat, 27.12) <!-- R109 -->
- **[EuroLLM](https://huggingface.co/blog/eurollm-team/eurollm-22b)**: European multilingual models. Why: said to cover all EU languages; Romanian quality untested. Not opened. (chat, 27.12) <!-- R110 -->
- **[Olmo (Ai2)](https://allenai.org/olmo)**: fully open model. Why: comparison candidate; suitability for Romanian untested. Not opened. (chat, 27.12) <!-- R108 -->
- **Mistral (France)**: cited as built from scratch and open to fine-tuning. Why: EU-made base option and proof Europe can compete. Not opened. (chat, 27.12) <!-- R8 -->
- **A map of 17 European language models (December 2026)**: shows Romania as OpenLLM-Ro; a member noted that RoBERT, LLMic and Neurograf are not on it. Link not listed (one person's post). (chat, 28.12) <!-- R175 AS347 -->
- **PLLuM and Bielik (Poland), Meltemi (Greece)**: national-language models, named in a member's funding pitch as proof that Europe already does this. No link. Not opened. (funding pitch, 29.12) <!-- R199 -->

Open-weight base models named:

- **Gemma (Google)**: base of BgGPT and some OpenLLM-Ro models; errors reported on some Romanian translation. (chat, 27.12) <!-- R25 -->
- **Llama (Meta)**: base of RoLlama; its tokenizer used for comparison. (chat, 27.12) <!-- R107 -->
- **gpt-oss (20B, 120B)**: mentioned for translation and as a small mixture-of-experts model; translation errors reported. (chat, 27.12) <!-- R50 -->
- **Muse Glimmer 1.5 30B**: named by a member as a very good open model, Apache 2.0 (as said); licence and Romanian quality not checked. No link. (chat, 28.12) <!-- R179 -->
- **[salamandra-2b](https://huggingface.co/BSC-LT/salamandra-2b)** (BSC-LT, Barcelona Supercomputing Center): suggested by a member for its tokenizer; another member compared it with tokenizers trained for this effort (claim). Not opened. (chat, 29.12) <!-- R218 AS416 -->
- **Qwen**: named next to Mistral as a possible open base in a member's funding pitch. No link. (funding pitch, 29.12) <!-- R199 -->
- On 28.12 a member reported gpt-oss-120B testing best at writing Romanian and Gemma 4 27B making systematic errors; others said a newer Gemma is much better. Claims, not checked. (chat, 28.12) <!-- AS363 Q219 -->

## The community's own documents

Drafts and working documents. None is ratified. Parts were written with AI help from the chat and may contain errors.

Not linked here: several of these documents list people. See [where.md](where.md#shared-folder-and-documents).

- **Central sheet: members, roles, GPU resources** [link in the pinned message]: the shared record where people register, which an admin's recap calls the current member register. The organizer proposed on 28.12 making it the only official record of members and roles, with PDFs only generated from it; not decided. Looked at. (roles sheet; chat, 28 and 29.12) <!-- R58 P150 T117 -->
- **Shared folder for briefs and proposals**: where briefs are collected before the 4 January call; link posted in the main group on 27.12. Looked at. (chat, 27.12) <!-- R119 -->
- **Interim technical committee proposal**: role, decision rules, a self-formed list of members (not elected); no vote held. Looked at. (committee document) <!-- R126 -->
- **Roles and team structure** (PDF): proposed roles, seven groups, decision matrix, plan and risks. (chat, 27.12) <!-- R37 -->
- **Member and resources overview** (PDF, several versions): AI-compiled, unverified. (chat, 27.12) <!-- R36 -->
- **Proposed agenda for 4 January** (PDF): five decisions, facts on GPUs and the AI Act; not accepted. (chat, 27.12) <!-- R111 -->
- **Members and roles spreadsheet** (XLSX): registry with allocations, dashboard and partners; "confirmed" there is self-claimed and not ratified; nobody is appointed. (chat, 28.12) <!-- R134 -->
- **A member's working repository of discussion and open decisions**: not an agreed project repository; not linked (personal repository). (chat, 27.12) <!-- R116 R117 -->
- **An admin's recap for new members, called a "mini guide"** (main group, 28.12 evening, posted again twice on 29.12): what RAI is; three basic rules (not voted); the roles sheet; the Discord; a 2-hour meeting on 4 January; a Lead for each area and for fundraising, to be voted; code and documents in the GitHub organisation. Read. (chat, 28 and 29.12) <!-- R168 T168 P191 T192 -->
- **"Casa strategiei"** strategy plan (PDF, posted in the chat, not public): 4 January to 1 March, four pillars mapped to G1 to G7, each with a person to be chosen, a deadline and a stop rule; says nothing is voted. Read. (strategy plan, 28.12; posted in the chat, 29.12) <!-- R192 T197 -->
- **"RAI: de la viziune la execuție"** technical roadmap (PDF, posted in the chat, not public): six stages and two parallel streams; a discussion document with no approved decisions. Read. (chat, 29.12) <!-- R202 T204 -->
- **"DACIC AI"** funding pitch (slides, posted in the chat, not public): asks 10 million EUR over 2 to 3 years for a sovereign model for institutions, hosted in Romania; posted as a first draft that could go to the Government and the Presidential Administration; the chat shows no sending. Read. (chat, 29.12) <!-- R197 T209 -->
- **A public page about the initiative**: a member made it from information gathered in the group; it was not set up by the group. No link here. Not opened. (chat, 29.12) <!-- R219 T233 -->
- **Sign-up for the first call, Monday 4 January 2027, 19:00 to 21:00 Romania time** [link in the pinned message]. (chat, 27.12) <!-- R77 -->
