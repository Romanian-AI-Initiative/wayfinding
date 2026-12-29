# Ideas and proposals

Draft for review. The pool of ideas members have put forward, by topic. State as of 29.12.2026, 19:54 Romania time. Nothing here has been voted.

The big open choices and tensions are not repeated here: see [decisions.md](decisions.md) and [tensions.md](tensions.md).

**State**

- **taken up**: the organizer backed it or people acted on it. Not a group decision.
- **supported**: others agreed.
- **contested**: others disagreed.
- **no reaction**: nobody answered.
- **proposed**: put forward, no clear state.
- **done**: carried out, by the role named. Not a group decision.
- **outdated**: replaced by something later.

**Group** uses the framework's numbering: G1 Model; G2 Data and tokenizer; G3 Compute; G4 Evaluation; G5 Platform, security, applications; G6 Language, licences, AI Act; G7 Partners, funding, communication. **All** means not tied to one group. The roles sheet numbers its departments differently (01 to 08).

Every role mentioned here is a self-proposed draft: nobody is appointed, elected or confirmed in a role. The interim technical committee is a self-formed list, not elected.

**Contents**

- [Why, and for whom](#why-and-for-whom)
- [Model and architecture](#model-and-architecture)
- [Data and tokenizer](#data-and-tokenizer)
- [Compute](#compute)
- [Evaluation](#evaluation)
- [Platform, security and applications](#platform-security-and-applications)
- [Language, law and AI Act](#language-law-and-ai-act)
- [Partners, funding and communication](#partners-funding-and-communication)
- [Where we talk and keep things](#where-we-talk-and-keep-things)
- [Meetings and delivery](#meetings-and-delivery)
- [Roles, structure and how decisions are made](#roles-structure-and-how-decisions-are-made)
  - [Groups and sheet](#groups-and-sheet)
  - [Roles and coordinators](#roles-and-coordinators)
  - [Committee and decisions](#committee-and-decisions)
- [Community and values](#community-and-values)

## Why, and for whom

| Idea | State | Group | Source |
| --- | --- | --- | --- |
| Build Romania's own ability to build, train and improve AI models across the whole chain, so it creates AI and does not only buy it. Success is the chain, not the first model's size. <!-- P47 P87 P107 P109 P110 P111 P112 P136 P137 --> | contested: some say an existing Romanian project already did this | All | (chat, 27.12 and 28.12) |
| The model is not only for Romanians or only in Romanian; it should be built in Romania and be useful beyond it. <!-- P40 P86 P113 --> | taken up (repeated in the organizer's posts) | All | (chat, 27.12 and 28.12) |
| A Romanian model is a cultural need, so people do not all think in the nuances of foreign models. <!-- P33 --> | supported | All | (chat, 27.12) |
| The community grows from an idea into a force for Romanian innovation; a critical mass exists; results may come sooner than expected; dream big. <!-- P20 P46 P72 P115 --> | no reaction | All | (chat, 27.12) |
| We can skip stages now; there are already valuable people in the group. <!-- P17 --> | contested: others want a natural pace | All | (chat, 27.12) |
| First build one model of our own end to end, even a small one, as a first success. <!-- P19 P27 --> | contested: some say very small models are too weak | G1 | (chat, 27.12 and 28.12) |
| Aim at a real, useful use case rather than marketing. <!-- P15 --> | supported | G5 | (chat, 27.12) |
| Define the problem first and check it is still unsolved (a proposed "G0"), since open models already speak Romanian. <!-- P124 T97 --> | no reaction | All | (chat, 28.12) |
| Settle what the model is for, and for whom, before its size and architecture. <!-- P209 Q218 --> | asked again on 29.12; the organizer stated a vision for the model (below); not voted. A thread on architecture by purpose was started on Discord | All, G1 | (chat, 28 and 29.12) |
| Before assuming, read what Romanian AI teams have done since about 2020, so the same mistakes are not repeated. <!-- P205 AS364 --> | contested: the paper offered is too long for some, and its results are disputed | All | (chat, 28.12) |
| Find niches where something works badly in the country (bureaucracy, audits, health) in a brainstorm. <!-- P185 --> | no reaction | G5, G7 | (chat, 28.12) |
| Go niche: small, specialised models where competition is thin. <!-- P23 T14 --> | no reaction; kept as an option in the proposed agenda | G1 | (chat, 27.12) |
| Start with five paying clients, then build the model. <!-- P170 --> | contested | G7 | (chat, 28.12) |
| A broad national AI lab: a main English-first model plus Romanian specialised models, APIs, agents and infrastructure. <!-- P171 --> | no reaction | All | (chat, 28.12) |
| Built-in validation for regulated industries: evaluation, verification and monitoring included from development. <!-- P172 --> | no reaction | G4, G6 | (chat, 28.12) |
| A slogan playing on the word "rai" (heaven). <!-- P37 --> | no reaction | G7 | (chat, 27.12) |
| A generalist, high-performing, multilingual model capable of complex reasoning, programming and agentic systems, competitive internationally, under its builders' own technological control, reached in stages: start small, experiment with existing models, build infrastructure step by step. Strategy, architecture, data, compute and evaluation are for the teams to set on arguments and experimental results. <!-- P230 AS389 --> | put forward by the organizer; supported by members; a member asked to go slower, as it is not yet known what and why; not voted | All | (chat, 29.12) |
| Write one shared document of objectives and success criteria before going far in separate technical directions. <!-- P228 --> | no reply on the document itself; the organizer thanked the two members for their questions | All | (chat, 29.12) |
| Count non-Romanian speakers who use the model to communicate with Romanians as a use case. <!-- AS418 --> | no direct reply | G5, All | (chat, 29.12) |

Which direction to take (from scratch, adapting an open model, building on an existing Romanian one, both tracks): see [decisions.md](decisions.md). <!-- P2 P13 P28 P60 P63 P182 T21 T31 T123 -->

## Model and architecture

| Idea | State | Group | Source |
| --- | --- | --- | --- |
| A core team first learns the full training process on a tiny model, checks what it costs, then grows. <!-- P7 T7 --> | supported; some call 100M too small | G1 | (chat, 27.12 and 28.12) |
| Choose the architecture by small ablation studies on components. <!-- T86 Q189 AS327 --> | supported: another member also named small-scale ablations; the same member added that the model's intended use decides which ablations to run | G1, G4 | (chat, 28.12) |
| Keep the architecture reasonably current and sure to scale, without heavy research risk. <!-- P108 --> | no reaction | G1 | (chat, 27.12) |
| Set the technical strategy (base model, architecture, tokenizer, evaluation criteria) by 20 January. <!-- T132 --> | proposed; the order was questioned, since resources are not yet known; outdated as a calendar (see [decisions, item 14](decisions.md#14-pace-and-calendar)) | G1 | (roles document) |
| Begin with a guiding project document: architecture, goals, papers, revisable later. <!-- P24 T15 --> | no reaction; the sprint asks for a technical architecture proposal instead | G1 | (chat, 27.12) |
| Public roadmap with a prototype in June 2027 (a later chart puts launch in December); the roles document suggests reconciling them as 1B public in June, 3B in summer, 10B only if funded. <!-- P165 T137 --> | no reaction; the date of the first public model is not settled | G1, G7 | (roles document) |
| January to February plan: team by 10 January, GitHub and data rule by 15, strategy by 20, resources by 31, a 100M model trained end to end in February. <!-- P164 --> | outdated: replaced by the accelerated calendar of 28.12; before that, questioned for fixing the architecture before resources are known | All | (roles document) |
| Two models could be better than one, then compared side by side. <!-- P186 AS322 AS323 --> | contested: a member said several models make no financial sense and all resources should go into one good model; the question came back on 29.12 as many proofs of concept against one agreed architecture (below) | G1, G4 | (chat, 28 and 29.12) |
| Run many proofs of concept, each free to choose an architecture, and sort them out when the work starts. <!-- P237 AS402 --> | supported by an admin and members; contested | G1, All | (chat, 29.12) |
| The model and pre-training group agrees on one architecture, knows the resources, then designs it as a team. <!-- P238 --> | contested | G1 | (chat, 29.12) |
| Define the target hardware of 2027 to 2030 first, study architectures, test small, scale what works; judge intelligence against cost, energy, memory and compute time. <!-- P245 --> | no direct reply | G1, G3 | (chat, 29.12) |
| A roadmap in six stages without dates (objectives, baseline, common infrastructure, experiments, a model that can be evaluated, extension), with teams linked by deliverables. <!-- P239 --> | proposed: a discussion document, no approved decisions | All | (technical roadmap, 29.12) |

Size (about 8B was floated): see [decisions.md](decisions.md). <!-- P106 T82 -->

## Data and tokenizer

| Idea | State | Group | Source |
| --- | --- | --- | --- |
| Members hand-write an original Romanian instruction set (about 20,000 exchanges), seen as the community's most important contribution. <!-- P98 T73 --> | taken up (a pilot is in the G6 sprint); no examples yet | G6, G2 | (chat, 27.12 and 28.12) |
| Start with a pilot: 20 examples per person with a short writing guide, check quality, then scale to 200. Put it on the 4 January agenda. <!-- P100 T79 --> | taken up (pilot in the G6 sprint); putting it on the 4 January agenda got no reply; contested: small models may need far more examples | G6 | (chat, 27.12) |
| Rules for those examples: no text copied from other AIs, no personal data, no copyrighted text; someone else checks each; experts check legal, medical and financial ones; part is kept back as a clean test set. <!-- P101 P102 P104 --> | no reaction | G6, G4 | (chat, 27.12) |
| Open licence from the start (CC BY 4.0 or CC0) with each author's consent, checked by a lawyer. <!-- P103 T78 T80 T156 --> | supported; a member offered to write the rules and licence agreement (27.12); a member offered legal help, including drafting the licence (28.12) | G6 | (chat, 27.12 and 28.12) |
| No source enters the corpus without a recorded licence; write down which sources are accepted and the model licence. <!-- P163 T135 --> | supported; no draft yet | G6, G2 | (roles document; chat, 27.12) |
| Inventory data sources with their licences, build a first pipeline and test the Romanian tokenizer by 31 January. <!-- T133 --> | proposed; outdated as a calendar (see [decisions, item 14](decisions.md#14-pace-and-calendar)) | G2 | (roles document) |
| Check origin and licence of every dataset, including translated ones and the translation model's terms. <!-- P64 T51 --> | supported | G2, G6 | (chat, 27.12) |
| Respect robots.txt opt-outs for every page and let owners check. <!-- P65 --> | no reaction | G2 | (chat, 27.12) |
| Use correct Romanian diacritics in training data. <!-- T40 --> | proposed; not yet a written rule | G2 | (chat, 27.12) |
| Build a small, highly relevant Romanian "identity" set (anthem, civil and penal code, geography, history) for the last phase of pre-training. <!-- P184 T154 --> | no reaction | G2, G1 | (chat, 28.12) |
| Start from an existing Romanian project's corpus, tokenizer and base models; add what is missing: independent evaluation, curated institutional and literary data, longer context, checked domain instructions. <!-- P97 T72 --> | supported | All | (chat, 27.12) |
| Ask RACAI for structured data. <!-- T155 --> | proposed | G2, G7 | (chat, 28.12) |
| Crowdsource a native Romanian SFT corpus: each member writes about 100 user/assistant examples from their own field. <!-- T169 P193 AS338 P195 P194 --> | supported in part: a member called a human-written Romanian set a very good idea but asked first for a common format, quality criteria and a reproducible evaluation; another asked that it be licensed and each contribution attributed from the start | G2, G6 | (chat, 28.12) |
| Find up-to-date Romanian web crawl data for pretraining. <!-- R169 Q205 --> | proposed | G2 | (chat, 28.12) |
| Ask university professors to donate Romanian courses and books. <!-- P198 T174 Q211 --> | supported with caveats: size (a book is about 0.5 Mb of text (unit as written)), copyright, scans needing OCR; the offer is slower over the holidays | G2, G6 | (chat, 28.12) |
| Contact all existing Romanian groups to see what data each has collected. <!-- P197 T176 --> | no reaction | G2, G7 | (chat, 28.12) |
| An open register of data sources: origin, licence, personal data, right of use, who checked; an AI drafts each entry and a person approves it; 10 sources by 4 January. <!-- P218 --> | proposed: a member offered to take it; nobody else signed up in the chat | G2, G6 | (chat, 29.12) |
| A toolkit that checks SFT datasets (structure, duplicates, diacritics, train/eval overlap), to have its own repository in the organisation. <!-- T214 --> | done as a prototype by a member; not published | G2, G4, G6 | (chat, 29.12) |
| Train Romanian BPE tokenizers from scratch and compare them in a public demo. <!-- R191 AS416 --> | done by a member, as they said; another member asked whether training one from scratch is worth it | G2 | (chat, 29.12) |

## Compute

| Idea | State | Group | Source |
| --- | --- | --- | --- |
| Inventory the compute reachable now and who can give it. <!-- P6 T6 T222 --> | taken up (in the sheet and the G3 sprint); on 29.12 an admin opened a Discord thread for the GPU resources available now; nothing confirmed | G3 | (chat, 27 to 29.12) |
| Use Romanian resources first. <!-- P59 --> | no reaction | G3 | (chat, 27.12) |
| GPUs are the solvable part (money); concentrate on the foundations of the project. <!-- P69 --> | contested: others say compute is what matters for training from scratch | G3 | (chat, 27.12) |
| Keep at least one node for tests, outside the large training runs. <!-- T75 --> | raised again on 29.12: a node for tests, rather than spending cloud credits | G3 | (chat, 27 and 29.12) |
| No training plan without written confirmation of GPU type, hours, period and cost. <!-- P161 T134 --> | no reaction | G3 | (roles document) |
| A partner who also sells compute can inform but does not alone choose the supplier. <!-- P162 T139 --> | no reaction | G3, G7 | (roles document) |
| Whoever applies for GPU time (company and principal investigator) answers for it, not the central coordination. <!-- P91 --> | no reaction | G3, G7 | (chat, 27.12) |
| Apply to EuroHPC AI Factories through an eligible firm or host institution. <!-- T22 --> | proposed; applicant not chosen | G3, G7 | (chat, 27.12) |
| Look into Google for Startups and NVIDIA Inception. <!-- T48 T223 --> | proposed; on 29.12 a member offered to help with the Inception application, and another member suggested an NVIDIA research grant and AWS and Azure start-up programmes | G3, G7 | (chat, 27 and 29.12) |
| Use a 10,000 EUR grant for initiatives, offered by an EU hosting provider, for the kick-off. <!-- T101 --> | no reaction | G7 | (chat, 28.12) |
| Seek GPUs or help through routes in China: one member sent a request through a Romania-China chamber of commerce; another offered to ask a vendor of Chinese origin. <!-- P248 AS411 --> | contested: EU-level concerns raised | G3, G7 | (chat, 29.12) |

## Evaluation

| Idea | State | Group | Source |
| --- | --- | --- | --- |
| Agree a Romanian test set early, so existing and new models are compared fairly. <!-- P70 --> | taken up (G4 sprint) | G4 | (chat, 27.12 and 28.12) |
| Set the criteria before choosing; on disagreement run a small experiment on the same data and tests, publish, then decide. <!-- P93 T68 --> | taken up for choosing size and architecture | G4, G1 | (chat, 27.12 and 28.12) |
| Evaluation is set independently of those who train the models. <!-- P160 --> | supported | G4 | (roles document) |
| An evaluation pipeline, with its own Discord channel. <!-- P196 T172 --> | no direct reaction | G4 | (chat, 28.12) |
| Evaluate base models and SFT models separately, each with a clear method; give the human-written SFT set a common format, quality criteria and a reproducible evaluation. <!-- P195 --> | no reaction | G4, G6 | (chat, 28.12) |
| Start with evaluation criteria and benchmarks, to see where existing models are weak. <!-- P231 --> | no direct reply | G4 | (chat, 29.12) |
| Measure first, then build: agree not to train before a shared test exists. <!-- P220 --> | proposed; no reaction on content | G4, G1 | (strategy plan, 28.12) |
| Risk-based evaluation: fix acceptance criteria before testing and track regressions between versions. <!-- P232 --> | no reaction | G4 | (chat, 29.12) |
| Publish a Romanian evaluation and safety suite with a leaderboard. <!-- T227 AS410 --> | done by a member on 29.12 | G4, G5 | (chat, 29.12) |

## Platform, security and applications

| Idea | State | Group | Source |
| --- | --- | --- | --- |
| A simple, model-independent demonstrator with real Romanian scenarios, built alongside the model. <!-- P117 --> | taken up (G5 sprint) | G5 | (chat, 28.12) |
| Call the chat or agent app "CRAI". <!-- P178 --> | no reaction | G5 | (chat, 28.12) |
| A repository summarising discussion and open decisions, later moved under an organisation, with issues, projects and access rules. <!-- P129 P128 T103 T104 --> | supported; a GitHub organisation with issues and projects taken up | G5 | (chat, 28.12) |
| The organisation is an open space: add yourself, create the repositories you need; whoever commits is a contributor, whoever wants to administer steps forward. <!-- P176 --> | support seen on a related message | All | (chat, 28.12) |
| A group or channel where members find collaborators for side projects. <!-- P174 --> | taken up (channel opened 28.12) | All | (chat, 28.12) |
| A member-management tool or org chart from the sheet, settled on 4 January. <!-- P215 --> | proposed; an admin said no leads are confirmed yet and not everyone is on Discord, so setting up a member tool is not a priority for now | All | (chat, 29.12) |
| For that tool: use a member's own task-management app (not open source), or build an open-source one from scratch. <!-- P216 P217 --> | contested | All, G5 | (chat, 29.12) |
| A local, model-independent environment for inference, testing and evaluation, opened to the community after an audit. <!-- T203 --> | being prepared by a member | G5, G4 | (chat; technical roadmap, 29.12) |
| Two tracks: the model (G1, G2, G4), and a testing and use environment that does not wait for the model. <!-- P227 --> | proposed; no direct reply | G1, G5 | (chat, 29.12) |

## Language, law and AI Act

| Idea | State | Group | Source |
| --- | --- | --- | --- |
| AI Act work in pairs: a lawyer interprets, a technical member turns it into steps for the team. <!-- P38 --> | supported | G6 | (chat, 27.12) |
| Compare legal forms (association, SRL, university partnership), draft a contributor agreement and corpus licence, and set rules on voting, mandates and decisions. <!-- P200 T156 --> | offered by a member with legal training; no reaction seen | G6 | (chat, 28.12) |
| Make legal a separate function serving all departments, led by safety and risk. <!-- P208 T181 --> | no reaction on 28.12; the question came back on 29.12 and was contested (below) | G6 | (chat, 28 and 29.12) |
| Keep a dataset inventory and traceability, model documentation, the training-data summary, risk and evaluation records and a pre-release checklist. <!-- P39 --> | supported | G6 | (chat, 27.12) |
| Meet AI Act article 53: even an open model needs a copyright policy and a public summary of training data. <!-- P62 --> | supported | G6 | (chat, 27.12) |
| European sovereignty: legal entity and control in the EU, training and hosting on EU servers. <!-- P61 --> | supported | G6, G7 | (chat, 27.12) |
| Adopt EU credibility rules together: EU entity and servers, from scratch, licences, open release. <!-- T50 --> | proposed; the from-scratch part is contested | G6 | (chat, 27.12) |
| License the data and all technology open source from the start; record and attribute every contribution; keep IP compliant with law and ethics. <!-- P194 T171 --> | no reaction; said by a member of the interim technical committee | G6 | (chat, 28.12) |
| Keep legal apart from governance; governance, safety and risk are often confused. <!-- P242 --> | contested: another member sees legal within governance | G6 | (chat, 29.12) |
| Set up a legal entity (an NGO was suggested) for talks with vendors and to apply for EuroHPC access; the organizer had written, in a message about the name, that it is probably best to stay an informal group. <!-- P223 T224 AS414 --> | contested | G6, G7 | (chat, 29.12) |

## Partners, funding and communication

| Idea | State | Group | Source |
| --- | --- | --- | --- |
| Do not compete with existing Romanian initiatives: build on them, learn from them and invite them in. <!-- P31 T25 --> | taken up; no contact with the OpenLLM-Ro or LLMic teams reported | G7, All | (chat, 27.12 and 28.12) |
| A mix of universities, research institutes and private partners; partner with Politehnica Bucharest and ICI. <!-- P67 T53 --> | supported | G7 | (chat, 27.12) |
| Do not just build: make it fundable and sustainable; find funding, draft a strategy, form consortia. <!-- P107 T83 --> | proposed | G7 | (chat, 27.12) |
| Recruit the missing skills (pre-training, NLP, linguists, licences and AI Act, fundraising) and invite people you know. <!-- P29 --> | taken up | All | (chat, 27.12 and 28.12) |
| A short video by the initiators on the project and how to join, then one for the public; initiators take public ownership in it. <!-- P42 T52 --> | supported (the organizer posted two videos on 27.12; a member asked for one made by the initiators themselves) | G7 | (chat, 27.12) |
| Build in public with regular progress posts. <!-- P56 --> | no reaction | G7 | (chat, 27.12) |
| A presentation page for the initiative by 31 January. <!-- T136 T233 --> | proposed; outdated as a calendar (see [decisions, item 14](decisions.md#14-pace-and-calendar)); on 29.12 a member made a public page about the initiative, not set up by the group | G7 | (roles document; chat, 29.12) |
| Ask the Government and the Presidential Administration for 10 million EUR over 2 to 3 years, paid in tranches on measurable results (a first draft). <!-- P233 --> | contested: the name was criticised and a member said to wait before approaching the state; no sending seen | G7 | (funding pitch, 29.12) |
| Name a lead for relations with the government before approaching the state. <!-- P242 AS398 --> | no reply | G7 | (chat, 29.12) |
| A separate channel for money talks with executives, investors and institutions. <!-- P246 --> | an admin pointed to separate places | G7 | (chat, 29.12) |
| Start talking to users, with the Just.AI public consultation as a first step. <!-- AS382 --> | proposed; no reaction | G7 | (strategy plan, 28.12) |
| Ask Perplexity whether it would take the model. <!-- T198 --> | no reaction | G7 | (chat, 29.12) |
| Collect name proposals with their reasons, vote, and buy a domain; check 2 or 3 names in trademark databases (a member offered); a neutral name rather than a patriotic one was argued for. <!-- P234 T212 --> | supported in part; the organizer: agree on Discord, then decide | G7, All | (chat, 29.12) |
| Leave branding for later and first settle data sovereignty and a mature strategy with AI governance, apart from politics. <!-- P235 --> | no reaction on content | G7 | (chat, 29.12) |

## Where we talk and keep things

The choice of platform: see [decisions.md](decisions.md). <!-- P48 P50 P51 P52 P53 T44 T119 T120 T146 P175 -->

| Idea | State | Group | Source |
| --- | --- | --- | --- |
| A dedicated channel for each working group; agree who creates and runs each. <!-- P126 P127 T100 --> | taken up (channels); one member took on organising the G5 channel, nobody named for the other groups | All, G5 | (chat, 28.12) |
| Server layout: announcements, rules, calendar; general; strategy and decisions; a channel and voice room per group; resources; funding; minutes and decision register. <!-- P130 T105 --> | supported | G5 | (chat, 28.12) |
| Technical subgroups; keep the main group for strategic decisions. Move technical threads to Discord so 150 people are not flooded. <!-- P43 P183 --> | taken up and supported; on 29.12 an admin set the main group to admins-only, so other discussion goes to Discord | All | (chat, 27 to 29.12) |
| Admins find a way to stop a few very active members from flooding the main group and pulling it off topic. <!-- P45 --> | supported | All | (chat, 27.12) |
| Never hold one discussion in two places: work on Discord, WhatsApp only for announcements and links; keep general channels for intros, decisions in announcements. <!-- P55 P58 P236 --> | partly done: since 29.12, 18:10 only admins can post in the main group, and the admins point discussion to Discord | All | (chat, 27 and 29.12) |
| A private channel for the committee, readable by all, inside one open server. <!-- P179 Q187 --> | open; a committee member said channels could work and suggested a vote | All | (chat, 28.12) |
| One Discord with all members that gathers all discussions, rather than servers and chats per group. <!-- P187 --> | supported by a member; on 29.12 the admins pointed all discussion to one Discord | All | (chat, 28 and 29.12) |
| Post on all channels for a while, until a clear structure settles. <!-- T157 P201 --> | outdated: since 29.12 only admins can post in the main group | All | (chat, 28 and 29.12) |
| One joined community, technical and business, collaborating openly. <!-- P207 --> | no reaction yet | All | (chat, 28.12) |
| A short markdown list of resources (links, tutorials, repositories) for the technical team and newcomers. <!-- P204 T184 --> | partly: a paper and a few links were pointed to; no list yet | All | (chat, 28.12) |
| Mostly Romanian in the group; share important and action items in English too. <!-- P16 P73 T62 --> | supported | All | (chat, 27.12) |
| Keep the chat in English for non-Romanian members and future helpers. <!-- P26 T18 --> | contested; the group stayed mostly Romanian | All | (chat, 27.12) |
| Coordination and decisions in Romanian, technical documentation in English; or all documentation in both. <!-- P138 P141 T110 --> | contested; open | All | (chat, 28.12) |
| A knowledge space with introduction and documents so questions are not repeated. <!-- P21 T13 --> | taken up in part (shared folder, then a repository) | All, G5 | (chat, 27.12) |
| A linked document answering the main questions and stages. <!-- T46 --> | proposed; not written | All | (chat, 27.12) |
| One common document, then one shared sheet as the only official record of members and roles, with statuses; PDFs only generated from it. <!-- P30 P41 P150 T117 --> | taken up (the sheet); a single record supported | All | (chat, 27.12; framework, 28.12) |
| A shared Drive folder for ideas, proposals and briefs. <!-- P68 --> | taken up | All | (chat, 27.12) |
| Keep a transparent register of decisions. <!-- P153 T121 --> | supported; not started | All, G5 | (framework, 28.12) |
| Anyone may note ideas and complaints in a personal file and share it later. <!-- P135 T109 --> | no reaction | All | (chat, 28.12) |
| Only admins post in the main WhatsApp group, which keeps to what concerns the whole community. <!-- P244 T231 --> | done by an admin on 29.12, 18:10, after that day's feedback | All | (chat, 29.12) |
| A WhatsApp subgroup per working group or interest, with the main group for announcements, decisions and a short summary. <!-- P241 P243 --> | contested: an admin answered that the Discord serves this | All | (chat, 29.12) |
| Keep all code, documentation and repositories in the GitHub organisation Romanian-AI-Initiative. <!-- P214 --> | proposed in an admin's recap, posted three times; the organizer reposted this point twice; not voted | All | (chat, 28 and 29.12) |
| An operating model: work and proposals on GitHub and Discord, WhatsApp for announcements, one lead per domain, short alignment calls. <!-- P236 --> | partly done (WhatsApp); leads and calls open | All | (chat, 29.12) |
| Keep documentation in two parts, public and internal, both searchable by agents. <!-- P224 --> | no reaction | All | (chat, 29.12) |
| Tidy the Discord channel structure, looking at how other organisations do it. <!-- P249 --> | proposed; an admin asked for examples | All | (chat, 29.12) |

## Meetings and delivery

| Idea | State | Group | Source |
| --- | --- | --- | --- |
| Meet first on Monday 4 January 2027, 19:00 Romania time; discuss on chat until then. <!-- P11 T20 --> | taken up: set by the organizers (27.12), not a group decision | All | (chat, 27.12) |
| Keep minutes for those who cannot attend; name a chair and minute-taker. <!-- P10 T10 T61 --> | supported; nobody named | All | (chat, 27.12) |
| The call takes five decisions, each with an owner and a deadline. <!-- P169 --> | supported; agenda not accepted | All | (proposed agenda) |
| Each interested person writes a short brief to read before the call. <!-- P95 T70 --> | taken up (folder ready) | All | (chat, 27.12) |
| For 4 January: internal infrastructure run by one or two people; the committee consolidated with the sheet roles and a capabilities presentation; group coordinators. <!-- P181 T147 --> | supported | All | (chat, 28.12) |
| Weekly calls through January and a calendar at least three months ahead. <!-- P49 T45 --> | no reaction | All | (chat, 27.12) |
| Stages: open chat with answers in a shared folder, then video calls, then teams and tools. <!-- P57 --> | no reaction | All | (chat, 27.12) |
| Sprint 01 (28 December to 4 January): each group prepares one first deliverable; each member takes at least one concrete task. <!-- P122 P123 --> | taken up: the organizer's own proposal, taken up by members at once; some call the pace fast | All | (chat, 28.12) |
| Agree responsibilities and acceptance criteria for each deliverable. <!-- P125 --> | no reaction | All | (chat, 28.12) |
| An accelerated calendar: roles 28 December, coordinators 29, tasks 30, gaps 31, results 3 January, validation 4, review 1 March. <!-- P152 --> | no reaction | All | (framework, 28.12) |
| Get to deliverables soon and work in parallel. <!-- P142 --> | supported; conflicts with the wish for a natural pace | All | (chat, 28.12) |
| The 4 January call should look at work done rather than plans. <!-- P121 --> | no reaction | All | (chat, 28.12) |
| Two weeks of introductions and brainstorming only, to see what team there is. <!-- P22 --> | outdated: replaced by the sprint | All | (chat, 27.12) |
| Hold a physical meeting early in the year, with online participation. <!-- P247 --> | contested: members are in different cities and countries; an admin noted it for later | All | (chat, 29.12) |
| Four pillars (evaluation; data and language; model and compute; use and partners), each with one owner, a substitute, a target for 1 March and a stop rule; four things to decide on 4 January. <!-- P219 --> | proposed; no reaction on content | All | (strategy plan, 28.12) |
| Ways of working: written decisions, work checked by someone else, no personal data, figures with a source, no unconfirmed money or partners announced, speak for the group only with its consent. <!-- P221 --> | no reaction | All | (strategy plan, 28.12) |
| For every technical contribution: an owner, documented decisions, steps to reproduce, verifiable tests, risks and limits, review before merging. <!-- P240 --> | no reaction | All | (technical roadmap, 29.12) |
| Judge the first stage by verifiable results against existing alternatives, not only by releasing a model. <!-- P229 --> | no direct reply | All, G4 | (chat, 29.12) |

How fast to go: see [tensions.md](tensions.md). <!-- P44 P89 T41 -->

## Roles, structure and how decisions are made

The main questions (who governs, rules before roles, how coordinators are chosen, the committee's openness, G1 to G7 versus departments): see [decisions.md](decisions.md). The ideas on the table:

### Groups and sheet

| Idea | State | Group | Source |
| --- | --- | --- | --- |
| Define infrastructure, use case, scale and architecture first, then split into departments with tasks. <!-- P25 T17 --> | supported; groups since proposed | All | (chat, 27.12) |
| Seven working groups G1 to G7. <!-- P34 --> | taken up; some said the chart came before the rules | All | (chat, 27.12 and 28.12) |
| Keep groups as open areas of interest: join several, propose new ones. <!-- P78 --> | supported | All | (chat, 27.12) |
| Wait until the group stops growing before consolidating groups and accounts; let people get to know each other first. <!-- P199 AS329 --> | no direct reaction | All | (chat, 28.12) |
| The department structure is only an umbrella; each domain has its own specialised working groups. <!-- P203 AS354 --> | contested: seen as too much overhead | All | (chat, 28.12) |
| The technical part is the core of the project; keep bureaucracy as small as possible. <!-- P206 AS355 --> | supported | All | (chat, 28.12) |
| One main group and at most one secondary group per person. <!-- P54 --> | supported | All | (chat, 27.12; framework, 28.12) |
| Make the seven groups and the eight departments one structure. <!-- P116 T85 P166 --> | supported: the organizer's later texts (28.12) use G1 to G7 only; the question itself was not answered, and the roles sheet still has eight departments; on 29.12 a self-proposed lead noted that the sheet's Governance department and the Discord channel g6 do not match | All | (chat, 28 and 29.12) |
| Each person states role, group, hours, one result and resources before the call. <!-- P35 T27 --> | outdated: replaced on 28.12 by own rows in the roles sheet and first deliverables by 4 January | All | (chat, 27.12) |
| State your hours and take a defined area, leaving pre-training to the experienced. <!-- P105 --> | supported | All | (chat, 27.12) |
| Members assign themselves in the sheet; placement checked within 24 hours; start work without waiting; role confirmed or adjusted by results. <!-- P145 P146 T115 Q207 --> | proposed; no reaction to the framework text itself; later on 28.12, when a newcomer asked who updates the roles sheet, a member answered that each person updates it and picks their own role | All | (framework, 28.12; chat, 28.12) |
| A sign-up deadline of two or three days, then someone decides. <!-- P180 --> | no reaction | All | (chat, 28.12) |
| Each working group agrees first on what is being built and has a clear plan. <!-- P143 --> | no reaction | All | (chat, 28.12) |

### Roles and coordinators

| Idea | State | Group | Source |
| --- | --- | --- | --- |
| Make clear who allocates roles, on what criteria, and who confirms coordinators. <!-- P144 --> | supported; answered by the organizer's framework (28.12), itself a proposal with no reaction; on 29.12 a member asked who approves an allocation and an admin replied that a member had self-proposed as evaluation lead and suggested asking them about their repository, and later said no leads are confirmed | All | (chat, 28 and 29.12) |
| Separate roles: project manager, group lead, technical lead, task owner, contributor, reviewer, maintainer; one person may hold several. <!-- P149 --> | no reaction | All | (framework, 28.12) |
| A project manager whose only job is that. <!-- P139 P168 T111 --> | supported; the draft roles sheet marks one project manager co-lead entry 'confirmed' (self-claimed; nobody is appointed) and lists a second person as proposed | All | (chat, 28.12; roles sheet) |
| Every role and coordinator has a named person, a substitute and weekly hours. <!-- P159 T131 --> | no reaction | All | (roles document) |
| One onboarding and member administration person plus a substitute; requests settled within 24 hours. Give newcomers a tutorial in a server open to all. <!-- P140 P151 T118 --> | supported (tutorial); nobody named | All | (framework, 28.12; chat, 28.12) |
| Everyone posts a short CV, then admins route people to subgroups. <!-- P189 Q203 --> | contested | All | (chat, 28.12) |
| A clear org chart with roles, and one pinned message of member intros in a fixed format (name, company, role, offer, seek), or a form. <!-- P190 PR60 --> | answered in part: a reply said the organisation is in progress and pointed to the open Discord; the intro format was not taken up | All | (chat, 28.12) |
| Roles exist; members are still to be confirmed in them; the 4 January call covers roles. <!-- P192 --> | an admin's recap lists roles among the topics of the 4 January call | All | (chat, 28 and 29.12) |
| Quickly make clear who is responsible for what, what exists and what to build. Split the roles inside the applications group. <!-- T113 T96 --> | proposed | All, G5 | (chat, 28.12) |
| Coordinators meet weekly and settle disagreements between groups. <!-- T130 --> | proposed in the roles document as part of the central coordination that the 28.12 framework replaced; not discussed since | All | (roles document) |
| Each group picks an interim coordinator by open candidacy, then consensus or a quick vote, until 1 March. <!-- P147 T124 P213 --> | supported: members asked for such a process before it was posted; no reply to the 28.12 text itself; no group's choice seen up to 29.12, 19:54; an admin's recap speaks of a voted Lead per area | All | (framework, 28.12; chat, 27 to 29.12) |
| Self-organising groups, minimal central coordination, validation by results; coordinators enable the work, and technical choices are not theirs alone. <!-- P148 P155 --> | no reaction | All | (framework, 28.12) |
| Do not name departments or coordinators before agreeing how people are chosen and with what authority; write down how one becomes maintainer, is replaced, or contests a decision. <!-- P75 P82 --> | supported; one member answered not to get stuck on problems that do not exist yet | All | (chat, 27.12) |
| Start with a few interim coordinators plus contribution and review rules; reassess after two or three months by real contributions. <!-- P76 --> | taken up (interim until 1 March) | All | (chat, 27.12) |
| Central coordination with group coordinators meeting weekly. <!-- P157 --> | outdated | All | (roles document) |
| Each development area, and fundraising, has a Lead, voted on merit; own initiative often wins. <!-- P213 AS375 --> | proposed in an admin's recap; no vote seen; some members put themselves forward (drafts) | All | (chat, 28 and 29.12) |
| Find the right person, with traction, to lead the effort further (the organizer, who said they had only lit the spark). <!-- P222 --> | no answer seen | All | (chat, 29.12) |

### Committee and decisions

| Idea | State | Group | Source |
| --- | --- | --- | --- |
| Meritocratic open-source governance, as in BigScience and Debian, not top-down. <!-- P74 --> | taken up | All | (chat, 27.12) |
| Omarchy (an open-source project) as the model for running the project. <!-- P9 T9 --> | no reaction | All | (chat, 27.12) |
| Three interim maintainers with merge rights until 1 March. <!-- P79 T65 --> | outdated: replaced in practice by the self-formed interim committee (a list, not elected) | All | (chat, 27.12) |
| On 1 March elect maintainers and coordinators for six months; voting needs a documented contribution confirmed by two others. <!-- P80 --> | supported | All | (chat, 27.12; committee document) |
| An interim technical committee of 3 or 5 that sets criteria, compares solutions and coordinates first experiments; active contributors elect a new one after 1 March. <!-- P92 P167 T67 T125 T126 --> | supported; self-formed by sign-up, a list, not elected | All, G4 | (chat, 27.12; committee document) |
| Technical experts decide. <!-- P83 --> | contested: who names experts, what if they disagree | All | (chat, 27.12) |
| Discuss pros and cons in public, then vote; keep proposals and decisions public on GitHub. <!-- P77 P84 --> | supported | All, G5 | (chat, 27.12) |
| A merge needs an independent review and refusals are explained publicly. <!-- P81 --> | supported | G5 | (chat, 27.12) |
| If no agreement the odd-numbered committee votes; members can contest any decision by a two-thirds majority. <!-- P94 --> | supported | All | (chat, 27.12) |
| A matrix saying who is accountable for each of eight decisions. <!-- P158 --> | contested | All | (roles document) |
| Do not get stuck on problems that do not exist yet. <!-- P85 --> | contested | All | (chat, 27.12) |

## Community and values

| Idea | State | Group | Source |
| --- | --- | --- | --- |
| Put the work and shared results ahead of personal standing; no single person owns the initiative. <!-- P88 P90 --> | proposed by the organizer; no reaction; restated on 28.12 | All | (chat, 27.12) |
| Roles are about duties, not status. <!-- P154 --> | no reaction | All | (framework, 28.12) |
| Start from something concrete; bring concrete proposals. <!-- P3 --> | supported | All | (chat, 27.12) |
| Proposed roles are not accepted commitments; an offer to collaborate is not a GPU allocation; mark what comes from the chat as unverified. <!-- P8 P156 --> | taken up | All | (roles document; member list) |
| People matter most; everyone can contribute; record each one's expertise correctly; put the right person in the right place. <!-- P12 P18 P96 P118 --> | supported | All | (chat, 27.12 and 28.12) |
| Judge the project by what members deliver; visible progress first, polish later. <!-- P119 P120 --> | supported (progress first) | All | (chat, 28.12) |
| Pool members' skills; begin modestly and grow through experiments. <!-- P114 --> | no reaction | All | (chat, 27.12) |
| Building AI in Romania also needs language, culture, law and strategy skills, beyond engineering. <!-- P32 --> | supported | All | (chat, 27.12) |
| A core team should combine humility with drive. <!-- P66 --> | no reaction | All | (chat, 27.12) |
| Members can commit time if the project is firm, serious and durable. <!-- P36 --> | supported | All | (chat, 27.12) |
| Be professional and courteous; do not disparage; do not duplicate or ignore others' work. <!-- P71 P131 P133 --> | supported in part | All | (chat, 27.12 and 28.12) |
| Working spaces are open to all from the start; no closed parallel groups. <!-- P134 --> | supported | All | (chat, 28.12) |
| Open for real: publish code, data and documentation, not only weights. <!-- P99 --> | supported | All | (chat, 27.12) |
| Everything is open and provisional; each contributes what they can, value shows over time, the project's success comes first. <!-- P173 --> | support seen on a related message | All | (chat, 28.12) |
| Keep discussion on substance rather than individuals, hold technical talk in the open group channels, and no advertising. <!-- P191 T168 T192 --> | included in an admin's recap, posted three times, as basic rules (ideas and decisions, not people; technical talk in the groups' public channels; no spam, ads, self-promotion outside the project or own or hidden interests); not voted | All | (chat, 28 and 29.12) |
| Organise the project under a company, association or host institution, not as loose individual tasks. <!-- P14 T12 --> | supported; the form is open, see [decisions.md](decisions.md) | G7, All | (chat, 27.12) |
| Each member shares a short description, code profile or CV so teams can be formed. <!-- P1 --> | taken up | All | (chat, 27.12) |
| Record a community guideline, starting with ineligibility criteria such as an own agenda or personal projects (proposed by a member of the interim technical committee). <!-- P211 --> | no reply | All | (chat, 28.12) |

Government or private money: see [decisions.md](decisions.md). <!-- P4 P5 T4 -->
