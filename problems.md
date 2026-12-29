# Problems and thoughts

Draft for review. RAI (Romanian AI Initiative) is **in formation**: no legal form, everything is provisional. This page collects the problems, risks, gaps, frictions and thoughts raised up to 29.12.2026, 19:54 Romania time. It does not decide anything and does not judge anyone.

Every role mentioned here is a self-proposed draft: nobody is appointed, elected or confirmed in a role. The interim technical committee is a self-formed list, not elected.

- **State**: raised, recurring (came back), acknowledged, addressing (something is being done or proposed), solved, dropped, outdated.
- "Addressing it" often means a **proposal**, not a decision.
- Figures and claims are members' own and unverified. Dates are 2026 unless a year is given.

**Contents**

- [By area](#by-area)
  - [Direction and purpose](#direction-and-purpose)
  - [Governance and roles](#governance-and-roles)
  - [Openness and trust](#openness-and-trust)
  - [Communication and channels](#communication-and-channels)
  - [Spaces and tools](#spaces-and-tools)
  - [Newcomers](#newcomers)
  - [People, energy and culture](#people-energy-and-culture)
  - [Pace and time](#pace-and-time)
  - [Technical](#technical)
  - [Data](#data)
  - [Compute](#compute)
  - [Money and business model](#money-and-business-model)
  - [Legal and ownership](#legal-and-ownership)
  - [Partners and visibility](#partners-and-visibility)

## By area

### Direction and purpose

| Problem or thought | Kind and state | What is addressing it | Source |
| --- | --- | --- | --- |
| The basic route is contested: train from zero, fine-tune an open model, or build on an existing Romanian one. | friction, recurring | Two directions proposed; comparison proposed to settle it. | (chat, 28.12) <!-- PR2 --> |
| No agreed use case or problem the model should solve. | gap, recurring | Proposals: a demonstrator with real scenarios, a "G0" to define the problem, asking would-be users. Asked again on 28 and 29.12 (what is it for, and for whom); on 29.12 the organizer stated a broad vision (generalist, multilingual, international), and a member proposed a shared document of objectives and success criteria. | (chat, 28 and 29.12) <!-- PR12 Q218 P209 P230 P228 --> |
| A model built from zero may still make no difference. | thought, raised | Not answered as such. | (chat, 28.12) <!-- PR14 --> |
| Local models are said to make obvious errors in Romanian and to take longer to answer in it. One member asks whether that is still unsolved, since several open models speak Romanian. | thought, raised | No direct reply to the question. | (chat, 27.12 and 28.12) <!-- PR21 --> |
| Members do not share one view of the goal and plan. | gap, recurring | The organizer's vision statement (29.12, not voted); member drafts of a strategy and a roadmap; the 4 January call. | (chat, 28 and 29.12; documents) <!-- PR33 P230 P219 P239 --> |
| Newcomers ask what the goal is and what is out of scope; there is no short answer to point to. | gap, raised | The organizer's vision statement of 29.12 and an admin's recap give a short description; neither is voted. Out of scope is unanswered. | (chat, 28 and 29.12) <!-- PR55 P230 T192 --> |
| AI work has paid little attention to practical industries, which are most of Romania's. | thought, raised | No reply. | (chat, 28.12) <!-- PR48 --> |

### Governance and roles

| Problem or thought | Kind and state | What is addressing it | Source |
| --- | --- | --- | --- |
| The 4 January call has no chair and no minute-taker. | gap, raised | Nothing yet. | (chat, 27.12) <!-- PR32 --> |
| Departments, coordinators and a plan came before rules for choosing people and their authority. | friction, addressing | The organizer's framework (self-assigned roles, validated by results); no reaction yet. | (framework, 28.12) <!-- PR34 --> |
| Who decides technical matters, who counts as an expert and how a dispute ends is not settled. | gap, addressing | The committee document (criteria, experiment, vote). How the committee relates to group coordinators is not said. | (committee document) <!-- PR36 --> |
| People are ready to start but had no group space, list of teammates or coordinator. | gap, addressing | Discord forums per group (28.12); no coordinator or lead is confirmed (29.12). Where the platform, infrastructure and applications groups are was asked again on the evening of 28.12; answered with the Discord invite. | (chat, 28 and 29.12) <!-- PR42 Q214 Q242 --> |
| No agreement on how much organisation is needed, and no one clearly runs it. | friction, recurring | A project manager role and moderators were suggested. On the evening of 28.12 the department structure was called corporate overhead; the answer was that it is only an umbrella over specialised groups. | (chat, 28.12) <!-- PR44 P203 P206 --> |
| The committee is a self-formed list (not elected), put together on day one by those present; its standing with newcomers is questioned. | friction, addressing | It is provisional until 1 March 2027 and open to applications; a capabilities presentation on 4 January is proposed. | (chat, 28.12) <!-- PR51 --> |
| How a coordinator is replaced was not written down. | gap, addressing | A proposal (27.12) to write down how a contributor becomes maintainer, how a coordinator is replaced and how a decision is contested; supported in the chat. The organizer's framework (28.12) proposes interim coordinators with a mandate until 1 March 2027, reconfirmed on 4 January and re-evaluated on 1 March. | (chat, 27.12 and 28.12) <!-- PR36 P82 --> |
| Proposed roles and offers of help can read as commitments. | risk, addressing | Statuses such as proposed, interim, validated. | (framework, 28.12) <!-- PR7 --> |
| Three of the draft sheet's eight departments list no self-claimed or proposed lead: foundation model research; data and tokenizer; HPC and distributed training. | gap, raised | An admin asked for proposals and initiative to lead. | (roles sheet, 29.12; chat, 29.12) <!-- PR73 AS352 T193 --> |
| Who leads the effort as a whole is open: the organizer said they only lit the spark and asked for someone with traction to lead it on. | gap, raised | Nobody put forward in the chat. | (chat, 29.12) <!-- PR80 P222 Q231 --> |
| Much talk and few doers: roles, names and tools are argued before there is code. | friction, recurring | An admin asked for proofs of concept and concrete work; some members have published experiments. | (chat, 29.12) <!-- PR76 AS401 T206 --> |

### Openness and trust

| Problem or thought | Kind and state | What is addressing it | Source |
| --- | --- | --- | --- |
| AI-written introductions and documents blur what people really said or supported. | friction, addressing | The organizer's framework: each member fills in their own profile in the sheet, and roles are no longer assigned only from chat introductions. | (framework, 28.12) <!-- PR17 --> |
| Some members felt decisions could be taken apart. | friction, raised | Whether the committee works in the open is still contested. | (chat, 28.12) <!-- PR43 --> |

### Communication and channels

| Problem or thought | Kind and state | What is addressing it | Source |
| --- | --- | --- | --- |
| Romanian or English: some members cannot follow the Romanian chat. | friction, recurring | Translation tools work; no rule. | (chat, 28.12) <!-- PR13 --> |
| No single home for documents and links, so they are asked for again. | gap, recurring | Sheet, shared folder, Discord and GitHub exist; still asked. | (chat, 28.12) <!-- PR15 --> |
| The main chat floods and drifts; messages get lost and people may stop reading (a member estimated about 300 messages an hour on 28.12). | problem, addressing | Since 29.12, 18:10 Romania time, only admins can send messages in the main group; an admin directs discussion to the Discord. | (chat, 28 and 29.12) <!-- PR23 AS334 PR59 P183 T188 P244 --> |
| A space for side collaborations could turn into job hunting and clutter the main talk. | risk, solved | A dedicated Discord channel was created. | (chat, 28.12) <!-- PR50 --> |
| Pinned messages get replaced. | friction, acknowledged | A member answered that one Discord for all members is needed (28.12). | (chat, 28.12) <!-- PR58 T160 Q200 --> |
| The Discord server reads as bloated, complex or noisy to some of those sent there. | friction, raised | An admin asked for concrete points and examples; other members found it light or easy to get used to. | (chat, 29.12) <!-- PR75 Q256 --> |

### Spaces and tools

| Problem or thought | Kind and state | What is addressing it | Source |
| --- | --- | --- | --- |
| Member lists, role documents and group structures disagree with each other; two numberings (G1 to G7, departments 01 to 08) are mixed. | problem, recurring | One sheet as the record; numbering still mixed. On 28 and 29.12 members pointed out that the sheet's departments and the Discord channels do not match; a self-proposed lead asked for the sub-divisions to be clarified. | (framework, 28.12; chat, 28 and 29.12) <!-- PR19 AS376 Q244 --> |
| WhatsApp does not fit the work, and many tools were proposed instead. | problem, addressing | Discord; the main group became admins-only on 29.12. | (chat, 28 and 29.12) <!-- PR25 P244 --> |
| Parallel spaces split the work: extra repositories. | problem, recurring | Voting was suggested; some see duplication as normal at this stage. Open. | (chat, 28.12) <!-- PR26 --> |
| Members joke that spaces and model projects keep multiplying. | thought, recurring | Some welcome several models. | (chat, 28.12) <!-- PR56 --> |

### Newcomers

| Problem or thought | Kind and state | What is addressing it | Source |
| --- | --- | --- | --- |
| Newcomers cannot see earlier messages and have no "start here". | gap, recurring | A recap for new members with ground rules and links was posted on 28.12 and again on 29.12; the group's message history was shared several times on both days; on 29.12 a newcomer could not open a reference to the guide and it was reposted. | (chat, 28 and 29.12) <!-- PR16 T168 PR68 Q212 T178 T192 Q246 --> |
| People who are not developers do not know whether there is room for them. | gap, raised | No direct answer. | (chat, 28.12) <!-- PR27 --> |
| Some newcomers were unsure whether the group fits non-technical work such as translation or data entry. | friction, raised | No direct reply; a welcome text saying what RAI is was posted on the evening of 28.12. | (chat, 28.12) <!-- PR41 T168 --> |
| No way to route hundreds of newcomers to the right group. | gap, raised | Proposed: posting CVs for admin routing (contested); one pinned intro format (name, company, role, offer, seek) or a form (a reply said the organisation is in progress and pointed to the Discord, which has a separate introductions channel; the format itself was not taken up). | (chat, 28.12) <!-- PR60 P189 P190 --> |

### People, energy and culture

| Problem or thought | Kind and state | What is addressing it | Source |
| --- | --- | --- | --- |
| Interest may fade unless something concrete starts. | risk, addressing | Sprint 01; an admin asked on 29.12 what keeps the initiative from dying in three months, and pressed for proofs of concept. | (chat, 28 and 29.12) <!-- PR4 Q240 --> |
| Few members are known to have trained a model end to end; research, linguist and legal skills were missing. | gap, recurring | Recruiting; members offered language and legal help. | (chat, 28.12) <!-- PR5 --> |
| Some exchanges have turned sharp; members have asked for courtesy and professionalism. | friction, recurring | | (chat, 28.12) <!-- PR30 --> |
| Even without a model, those who stay may gain collaborators and friends. | thought, raised | | (chat, 28.12) <!-- PR47 --> |
| Friction and duplication are normal at this speed; not everything was designed from the start. | thought, raised | Two members said the same. | (chat, 28.12) <!-- PR53 --> |
| Volunteers' work on spaces, code and sites can feel dismissed; some remarks about it were sharp. | friction, raised | Members asked for gentler words and a focus on the shared goal. | (chat, 28.12) <!-- PR70 --> |
| A technical disagreement about an existing Romanian model's data and benchmark turned sharp, with no agreed test to settle it. | friction, raised | Calmer words followed; moving the discussion of the paper to Discord was asked. | (chat, 28.12) <!-- PR71 T188 --> |

### Pace and time

| Problem or thought | Kind and state | What is addressing it | Source |
| --- | --- | --- | --- |
| A meeting between the holidays was a poor time. | problem, solved | Moved to 4 January. | (chat, 27.12) <!-- PR6 --> |
| Organising and deadlines move faster than volunteers can follow; others want to get going. | friction, recurring | Unsettled. Asked again on 29.12 to take things in order. | (chat, 28 and 29.12) <!-- PR22 --> |
| The plan fixes the architecture before the available resources are known. | risk, raised | The organizer's summary (28.12) says model size, architecture and training strategy will be set from experiments, resources and comparative evaluations. | (chat, 27.12 and 28.12) <!-- PR35 --> |
| Independent proofs of concept or an agreed architecture first: some say separate work wastes time and compute, others that waiting does. | friction, recurring | The organizer asked to move the discussion to Discord. | (chat, 29.12) <!-- PR77 Q248 --> |

### Technical

| Problem or thought | Kind and state | What is addressing it | Source |
| --- | --- | --- | --- |
| No shared Romanian test set to compare models fairly. | gap, addressing | The evaluation group's deliverable; the OpenLLM-Ro harness was pointed to. On 28.12 members questioned existing Romanian benchmarks. On 29.12 a member published an evaluation and safety suite with a leaderboard, and risk-based acceptance criteria were proposed; no shared set is agreed. | (chat, 28 and 29.12) <!-- PR29 AS348 T170 Q224 AS367 AS410 P232 --> |
| The published compute and data figures of an existing Romanian model were questioned as inconsistent; they have not been checked independently. | risk, raised | A pipeline diagram of the project, shared on 28.12, restated its figures (131B tokens, about 10 ZettaFLOP); not checked independently. | (chat, 27.12 and 28.12) <!-- PR31 AS349 --> |
| A base model or architecture could be picked without a fair comparison. | risk, addressing | The organizer's summary says size and architecture follow experiments. | (chat, 28.12) <!-- PR38 --> |
| No agreement on model size, starting with whether 100M is worth training. | friction, recurring | Small ablations are proposed. | (chat, 28.12) <!-- PR40 --> |
| People argue without having read what Romanian teams already did, and there is no short reading list for it. | gap, addressing | A few learning links were posted; a short list was asked for. | (chat, 28.12) <!-- PR72 P204 P205 --> |
| Testing itself is a problem: no shared evaluation pipeline; impressions instead of measurement. | gap, addressing | Proposed, no reaction: an evaluation pipeline with its own Discord channel; evaluating base and SFT models separately. | (chat, 28.12) <!-- PR64 P196 P195 T172 --> |

### Data

| Problem or thought | Kind and state | What is addressing it | Source |
| --- | --- | --- | --- |
| Too little clean Romanian text, much of it without correct diacritics. | problem, recurring | Data strategy as a Sprint 01 deliverable. On the evening of 28.12 it was disputed whether public corpora are enough to train from scratch, and a member's figure put Romanian web text without diacritics at about 70% (not checked). | (chat, 28.12) <!-- PR18 Q217 Q226 AS361 AS370 --> |
| Translating to fill the gap adds errors, costs a lot and can break a provider's terms. | risk, raised | The terms question is unanswered. | (chat, 27.12) <!-- PR20 --> |
| Licence and origin of existing and translated corpora are not established. | risk, raised | Opt-out handling not verified; licences are not answered. | (chat, 27.12) <!-- PR28 --> |
| No human-written Romanian conversation data for fine-tuning. | gap, addressing | A pilot with rules and a licence is proposed, and listed as a Sprint 01 deliverable. On 28.12 a crowdsourced corpus was proposed: each member writes about 100 examples from their own field; a member welcomed it and asked first for a common format, quality criteria and a reproducible evaluation method. | (chat, 27.12 and 28.12) <!-- PR37 T169 P193 P195 --> |
| The SFT data of existing Romanian models is synthetic or translated, which a member says spoils expression; native, human-written SFT data is missing. | problem, recurring | The crowdsourced corpus proposal above. | (chat, 28.12) <!-- PR63 AS339 --> |
| Little educational, factual or STEM text in Romanian online (a member's claim). | gap, raised | A member offered to ask university professors for courses and books; Neurograf's pipeline diagram shows a FineWeb-Edu translation stage. | (chat, 28.12) <!-- PR65 AS343 P198 R177 --> |
| Books and courses raise copyright questions and need OCR. | risk, raised | A member said books by authors who died before 1957 are free, to be confirmed by someone with legal training. | (chat, 28.12) <!-- PR66 AS346 --> |

### Compute

| Problem or thought | Kind and state | What is addressing it | Source |
| --- | --- | --- | --- |
| Nobody knows what compute the group can actually use. | gap, recurring | Inventory and costs as the compute group's deliverable; a Discord thread to list GPUs (29.12). B200 access in Cluj was spoken of as likely and more commercial offers came in; nothing confirmed. | (chat, 28 and 29.12) <!-- PR1 T165 T166 T167 AS356 AS357 AS392 T222 --> |
| Public compute programmes come late or need applications with deadlines. | risk, raised | No call date or applicant is named. | (chat, 28.12) <!-- PR8 --> |
| People already building have no shared GPU or test node; they work on members' own hardware. | problem, addressing | A Discord thread to list resources; no access confirmed. | (chat, 29.12) <!-- PR83 Q247 --> |
| Help from Chinese suppliers or partners may be a problem at EU level. | risk, raised | Not settled. | (chat, 29.12) <!-- PR82 Q251 --> |

### Money and business model

| Problem or thought | Kind and state | What is addressing it | Source |
| --- | --- | --- | --- |
| A complex, expensive effort with no sponsor or funding model. | risk, recurring | The partners and funding group has a strategy due 4 January. A member drafted a request for state funding (29.12); not agreed. | (chat, 28 and 29.12) <!-- PR3 P233 --> |
| A Romanian-only model may not find clients to carry long-term costs; business or academic effort is unsettled. | risk, raised | No decision. | (chat, 28.12) <!-- PR45 --> |

### Legal and ownership

| Problem or thought | Kind and state | What is addressing it | Source |
| --- | --- | --- | --- |
| Nobody is assigned to licences, text rights and the AI Act. | gap, acknowledged | A member offered legal help on 28.12 (legal form, contributor agreement, data licence, voting rules, AI Act); another offered help on intellectual property; on 29.12 a member self-proposed as lead for Governance, Legal & Security and asked members to answer on Discord by 30.12, 14:00. Licensing is on G6's Sprint 01 list. On its public GitHub page, `Romanian-AI-Initiative` states that its licence and CLA (contributor agreement) are to be set in its first sprint; this was not voted. | (chat, 28 and 29.12; public GitHub page) <!-- PR10 T156 T162 R155 T210 T211 --> |
| No legal entity: no protection for contributors and no applicant for public compute. | gap, acknowledged | "In formation". An association, a company (SRL) or a university partnership are on the table; the organizer wrote, in a message about the name, that staying an informal group is probably best; on 29.12 members said chip vendors and HPC access calls need an entity. | (chat, 28 and 29.12) <!-- PR11 P223 AS412 AS414 --> |
| Ideas shared openly could be taken by others. | risk, dropped | Members said execution matters more. | (chat, 28.12) <!-- PR46 --> |

### Partners and visibility

| Problem or thought | Kind and state | What is addressing it | Source |
| --- | --- | --- | --- |
| Contact with the OpenLLM-Ro and LLMic teams is not reported, so work may be done twice. | risk, acknowledged | The organizer wants to collaborate; no contact reported. | (chat, 28.12) <!-- PR9 --> |
| Outsiders cannot yet tell whether the initiative is coherent and who stands behind it. | risk, raised | Videos were posted; a founders' video was suggested. | (chat, 27.12) <!-- PR24 --> |
| The name is not settled and may collide: RAI is Italy's public broadcaster, trademarks are unchecked, and patriotic or political overtones are feared. | risk, recurring | A member offered a trademark search; to be agreed on Discord. | (chat, 29.12) <!-- PR79 Q232 AS408 --> |
