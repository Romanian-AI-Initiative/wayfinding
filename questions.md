# Questions the community has asked

Draft for review. RAI (Romanian AI Initiative) is **in formation**: no legal form yet, everything is provisional.
This page collects questions from the community chat and documents, up to 29.12.2026, 19:54 Romania time. It does not decide anything.

Every role mentioned here is a self-proposed draft: nobody is appointed, elected or confirmed in a role. The interim technical committee is a self-formed list, not elected.

- **open**: no real answer yet. **partly**: something was said, nothing is settled. **contested**: the answers conflict. **answered**: someone answered.
- Answers are what people said. **They are claims and have not been checked.**
- Dates are 2026 unless a year is given.
- Dates in source brackets follow the chat export, which is an hour behind Romania time, so messages sent just after midnight Romania time can show the previous day.

**Contents**

- [Newcomer FAQ](#newcomer-faq)
- [Open and partly answered](#open-and-partly-answered): [direction and goal](#direction-and-goal), [model, architecture, evaluation](#model-architecture-evaluation), [data, tokenizer, fine-tuning data](#data-tokenizer-fine-tuning-data), [compute](#compute), [how decisions are made](#how-decisions-are-made), [roles and people](#roles-and-people), [where we talk and language](#where-we-talk-and-language), [legal, licences, entity](#legal-licences-entity), [money and partners](#money-and-partners), [calls and meetings](#calls-and-meetings)
- [Questions the documents leave open](#questions-the-documents-leave-open)
- [Answered](#answered): [direction](#direction-answered), [model and evaluation](#model-and-evaluation-answered), [data and tokenizer](#data-and-tokenizer-answered), [compute](#compute-answered), [governance, roles, committee](#governance-roles-committee-answered), [where we talk, tools, meetings](#where-we-talk-tools-meetings-answered)

## Newcomer FAQ

### What is the goal?

On 29.12 the organizer stated the vision: a generalist, high-performing, multilingual model capable of complex reasoning, programming and agentic systems, competitive internationally, under its builders' own technological control, reached in stages (start small, experiment with existing models, build infrastructure progressively), with strategy, architecture, data, compute and evaluation to be set by the teams. Later, in the discussion of the name, an admin said that patriotism started it and the direction is global. The day before, the organizer's summary named two directions in parallel: continue training an open model for quick results, and build a model of our own from zero. The group has not confirmed a written goal. State: partly. (chat, 27 to 29.12) <!-- Q197 Q105 Q150 Q23 Q20 Q236 P230 AS389 -->

### What is out of scope?

Asked, not answered yet. State: open. (chat, 28.12) <!-- Q197 -->

### How do I join the community?

The invite to the Discord by working group is a public link: https://discord.gg/kBUnDrbmE9. It is for the whole community: a forum per working group (#g1 to #g7), announcements, open roles, a town hall voice room. It was posted on 28.12, pinned in the main group, and named in an admin's recap for new members, which says you pick your departments when you enter; no group vote on it is seen. The main WhatsApp group is joined through an invite link: [link in the pinned message]; only admins can send messages there since 29.12. How newcomers are routed to the right group was raised on 28.12 and is not settled. (chat, 28 and 29.12) <!-- Q196 PR60 Q159 Q162 Q164 Q166 Q195 T192 -->

Asked which channel is the main one, the creator of the Discord by working group pointed to its general channel. (chat, 28.12) <!-- Q223 -->

### Can I write in the main group?

No. Since 29.12, 18:10 Romania time, only admins can send messages. The admin who changed it said that, after the day's feedback, the chat is for posting what concerns the whole community, and the other discussion happens on the Discord. State: answered. (chat, 29.12) <!-- Q255 P244 T231 -->

### Where are the roles sheet, the call sign-up, the shared folder and the invites?

Roles sheet: [link in the pinned message]. Call sign-up: [link in the pinned message]. Shared folder for briefs: the link was posted in the main group on 27.12; newcomers cannot see older messages (see [where things are](where.md#shared-folder-and-documents)). WhatsApp invite: [link in the pinned message]. The roles sheet link was also posted in a welcome text in the main group on the evening of 28.12, and in an admin's recap, posted again on 29.12, with the Discord invite. (chat, 27 to 29.12) <!-- Q246 Q25 Q122 Q123 Q46 Q67 Q76 Q120 Q206 -->

### Is there a GitHub organisation?

| Organisation | Described by its creator as | Repositories | How to join |
| --- | --- | --- | --- |
| https://github.com/Romanian-AI-Initiative | RAI's organisation (initiative in formation), a collaborative space open to all | `contributors`, `wayfinding` | A pull request adding `contributors/<username>.md` |

An admin's recap says all code, documentation and repositories are centralised there (the organizer reposted that line twice); no vote is seen. Owners: its creator and the two people who started the initiative; about 25 members. Rules, licences and more joining details: [Romanian-AI-Initiative](where.md#github-romanian-ai-initiative). (chat, 28 and 29.12; public GitHub page, checked 29.12) <!-- R154 R155 T141 P214 -->

### Is there a Hugging Face space?

On 28.12 a member offered to set up a Hugging Face space for the group and to give others access. Just after midnight on 29.12 a member posted a tokenizer comparison demo, [rai-llm/rai-tokenizer-demo](https://huggingface.co/spaces/rai-llm/rai-tokenizer-demo). Whether that account is or becomes the community's space is not said: see [where things are](where.md#a-space-for-the-group). Existing projects, such as OpenLLM-Ro and Neurograf, have their own pages on Hugging Face. (chat, 28 and 29.12) <!-- Q184 T142 R191 -->

### How do I join a working group?

As proposed in the organizer's framework (28.12): fill your own rows in the roles sheet (main group, role, skills, hours a week, whether you can coordinate, first deliverable; the framework's calendar puts this on 28 December), and take a first task. The framework proposes a single Discord server for all members without naming one. Separately, a member opened the Discord by working group (https://discord.gg/kBUnDrbmE9, pinned in the main group), with a forum per group; you pick your departments when you enter. Each group has a [group page](working-groups/README.md). State: proposed. (framework, 28.12; chat, 28.12) <!-- Q33 Q46 Q106 Q149 Q158 T27 P35 R153 -->

### Who updates the roles sheet?

Each member updates it themselves and picks their own role; next steps are discussed at the 4 January call (answered on 28.12 by the creator of the Discord by working group). A newcomer asked again that evening, and the answer was to fill in the pinned sheet, and that each group also has a place on Discord. The organizer's framework also asks each member to fill in their own row, and an admin's recap calls the sheet the current member register for now. On 29.12 a member who had filled it in asked who approves the allocation; an admin pointed to a self-proposed lead for evaluation. State: answered. (framework, 28.12; chat, 28 and 29.12) <!-- Q207 Q220 T114 T192 -->

### Two numberings are in use. Which is my group?

Two numberings are in use. The framework's groups: G1 Model, G2 Data and tokenizer, G3 Compute, G4 Evaluation, G5 Platform, security, applications, G6 Language, licences, AI Act, G7 Partners, funding, communication (Discord forums #g1 to #g7). The roles sheet's departments: 01 Strategy & Leadership, 02 Foundation Model Research, 03 Data, NLP & Tokenizer, 04 HPC & Distributed Training, 05 Evaluation & Benchmarking, 06 Inference & AI Applications, 07 Governance, Legal & Security, 08 Fundraising & Partnerships. A member asked whether they will be harmonised; no answer. Members already mix them. See [working groups](working-groups/README.md#three-lists-that-dont-fully-match). (roles document, 27.12; roles sheet; chat, 28.12) <!-- Q143 Q194 -->

### I just joined and cannot see old messages. What should I do?

Asked several times on 28.12. The organizer, an admin and others shared the group's message history with newcomers in the main group several times during the evening of 28.12 and on 29.12, using WhatsApp's history-sharing feature; its content is not in the export. A recap for new members (what RAI is, ground rules, the roles sheet and Discord links, the 4 January call) was posted on 28.12 and again on 29.12; on 29.12 a newcomer who could not open a reference to it got it reposted. State: partly; the question recurs. (chat, 28 and 29.12) <!-- Q196 Q212 Q246 T168 T178 T192 PR68 A21 -->

### When is the first call?

Monday 4 January 2027, 19:00 to 21:00 Romania time (18:00 to 20:00 CET). Set by the organizer. Sprint 01 runs until then; the organizer proposed that each group bring a first deliverable. A calendar invite with RSVP was posted on 27.12. The Discord by working group lists the first meeting in its town-hall voice room (a member's post, 28.12). (chat, 27.12 and 28.12) <!-- Q13 Q14 Q16 Q148 R153 -->

### What should I do before 4 January?

Fill your own rows in the roles sheet and take a first task (proposed, framework 28.12). The framework put the choice of an interim coordinator per group on 29.12; none is seen in the chat that day. An admin's recap speaks of a voted Lead per area, and an admin said on 29.12 that no leads are confirmed yet. A later member proposal puts choosing coordinators on the 4 January call. State: proposed. (framework, 28.12; chat, 28 and 29.12) <!-- T116 T122 P181 T147 P213 -->

### Is it paid or voluntary?

The project is open source, at an early stage and voluntary (answered on 28.12 by the creator of the Discord by working group). Earlier the same day a member mentioned possibly paying for effort if grants come; nothing is decided. State: answered. (chat, 28.12) <!-- Q208 AS351 AS320 -->

### Who decides things?

Not settled. There is a self-formed interim technical committee (a list, not elected): five signed up (committee document); provisional until 1 March 2027 and still accepts new members. Its two named tasks: evaluation criteria and comparing solutions, and coordinating first experiments. An admin's recap says each area and fundraising needs a Lead, voted on merit; no leads are confirmed (an admin, 29.12). See [How decisions are made](#how-decisions-are-made). (committee document; chat, 28 and 29.12) <!-- Q119 Q190 P213 Q242 -->

### Which language?

The chat is mostly Romanian. Translation inside WhatsApp (Meta AI) or Google Lens was reported to work. There is no rule for documents yet. (chat, 27.12 and 28.12) <!-- Q24 Q127 Q174 -->

## Open and partly answered

### Direction and goal

| Question | State | What was said | Source |
| --- | --- | --- | --- |
| What problem are we solving, and is it still unsolved if open-weight models already speak Romanian? | partly | The organizer's summary of 28.12 states the objective: a strong Romanian model and the capability to build it; the organizer's vision statement of 29.12 adds a generalist model that competes internationally. A member proposed a "G0" group to define the problem. A question on what concrete problem, for whom, and how success over existing Romanian models would be known has no direct answer. | (chat, 28 and 29.12) <!-- Q150 P230 --> |
| What does RAI add over existing models such as RoLlama 3.1 8B? | partly | Not only Romanian; sovereign capability; independent evaluation and clean data. No side-by-side comparison yet. | (chat, 27.12) <!-- Q38 --> |
| What would people pay a Romanian model to do that current models do not do well? | partly | Speech to text; traceable, auditable output for regulated industry; another member sees this as an academic effort. | (chat, 28.12) <!-- Q181 --> |
| Should built-in evaluation and monitoring for regulated industries be a direction? | open | No reply. | (chat, 28.12) <!-- Q183 --> |
| Should we join one of the existing Romanian AI projects? | partly | Suggested: start from Neurograf. The organizer: collaborate with existing teams. No decision. | (chat, 27.12 and 28.12) <!-- Q110 --> |
| Have the existing Romanian teams (OpenLLM-Ro, LLMic) been contacted, and is anyone from them here? | partly | The plan is to build on their work and invite them. No contact reported. | (chat, 27.12) <!-- Q18 Q97 --> |
| Should we open talks with the BgGPT team in Bulgaria? | partly | A member with contacts offered to; others support learning from them; no go-ahead. | (chat, 28.12) <!-- Q165 --> |
| Does Neurograf's vision and way of working match the organizer's proposal? | open | No direct reply. | (chat, 27.12) <!-- Q68 --> |
| What is the model for: code in Romanian, translation, cultural meaning, popular or academic writing? | open | Asked by a member on the evening of 28.12, with no direct reply. A member said a discussion of architecture options by purpose had been started on Discord. | (chat, 28.12) <!-- Q218 T182 P209 --> |
| What counts as success for a first version: a small local model (7B to 14B) that beats foreign models on Romanian, or complex reasoning and agents? | partly | The organizer: complex reasoning and agents are the destination, not necessarily the first version. A member: success is showing, with verifiable results, where it beats the alternatives. | (chat, 29.12) <!-- Q237 --> |
| Is there a list of 3 to 5 concrete tasks the model must do very well at launch? | open | Proposals only: following instructions, reasoning, knowledge of Romania, language accuracy, saying when it lacks information; start with criteria and benchmarks on existing models. | (chat, 29.12) <!-- Q238 T202 T205 --> |
| What keeps the initiative from dying in three months: how do about 300 people work together, toward what, and what value does it add beyond national pride? | partly | Asked by an admin. One answer: an operating model with a lead per area and short calls; the admin's own: many proofs of concept and action over planning. The value question has no direct answer. | (chat, 29.12) <!-- Q240 --> |

### Model, architecture, evaluation

| Question | State | What was said | Source |
| --- | --- | --- | --- |
| Is 8B the final target size? | open | A member proposed noting 8B as the final goal. The organizer's plan images describe a 10B model; their 27.12 direction names a small from-scratch model of 100M to 1B to 3B. No size is approved. | (chat, 27.12; plan images) <!-- Q141 AS296 AS51 AS226 --> |
| Decisions on data, tokenizer and architecture are still to be taken. | open | Flagged by a member; no answer. | (chat, 28.12) <!-- Q161 --> |
| Has anyone tried Olmo, and does it suit Romanian? | open | No reply. | (chat, 27.12) <!-- Q99 --> |
| Has anyone tested EuroLLM 22B or 9B on Romanian? | open | No reply. | (chat, 27.12) <!-- Q100 --> |
| Is the teacher model used by Neurograf out of date, and would a newer open model do better? | contested | One member said gpt-oss-120B (permissive licence) was tested as the best at writing Romanian and that Gemma 4 27B makes systematic errors. Another said newer open models (a Gemma, Muse Glimmer 1.5 30B) are very good and that the weak point is data quality. Not checked. | (chat, 28.12) <!-- Q219 AS362 AS363 R179 --> |
| Does training on Romanian text only (monolingual) work? | contested | A member said it does not and that other researchers have shown it; another pointed to Neurograf as a Romanian model built end to end and useful. | (chat, 28.12) <!-- Q222 AS366 --> |
| Is the benchmark in Neurograf's paper a fair test (a Romanian quiz-show set)? | open | A member said contamination is not ruled out, the comparison is with older architectures and no reasoning is shown. No direct reply on contamination. | (chat, 28.12) <!-- Q224 AS367 --> |
| Should the model department agree on an architecture before anyone builds, or each build proofs of concept and choose later? | contested | See [tensions](tensions.md#15-build-now-or-agree-an-architecture-first). | (chat, 29.12) <!-- Q248 --> |
| Is training a tokenizer from scratch worth it? | partly | One member trained one starting from an existing one; another trained one from scratch; a third suggested an existing model's tokenizer, and a member's quick test of tokens per word favoured the own tokenizers. Not checked. | (chat, 29.12) <!-- Q249 AS416 --> |

### Data, tokenizer, fine-tuning data

| Question | State | What was said | Source |
| --- | --- | --- | --- |
| Shall we build a human-written Romanian conversation dataset (SFT)? | partly | Supported, with a pilot (20 examples per person first) and quality rules. Put forward for the 4 January agenda, not confirmed. On the evening of 28.12 a member proposed that each member write about 100 examples from their own field. | (chat, 27.12 and 28.12) <!-- Q129 Q132 T169 --> |
| Should the SFT pilot, its rules and licence be on the 4 January agenda? | open | No reply; a lawyer would need to check the licence agreement. | (chat, 27.12) <!-- Q137 --> |
| Are Neurograf's datasets useful, and what lessons were learned? | open | No answer. Asked separately about OpenLLM-Ro, a member said their datasets may help. | (chat, 27.12) <!-- Q96 Q98 --> |
| Is the translated FineWeb-EDU corpus legally usable? | partly | Opt-out handling not verified. The translator model's terms are not answered. | (chat, 27.12) <!-- Q66 --> |
| What licence does the RoSfera corpus have, and could RAI use it? | open | Open. | (chat, 27.12) <!-- Q94 --> |
| Is the pretraining data already there? | open | Asked when a member said tokenizer work was under way; no answer yet. Up-to-date Romanian web crawl data was said to be needed. | (chat, 28.12) <!-- Q205 R169 --> |
| Are the public Romanian corpora enough to train from scratch? | contested | One member: FineWeb-2 is enough for a 2B model, and with FuLG and dedicated SFT data for 10B; asked again, they meant scaling laws, not that a 2B model would be good. Another member: these sources are not enough, as Neurograf shows. Not checked. | (chat, 28.12) <!-- Q217 AS358 AS361 --> |
| Is it a problem that much training text has no diacritics? | contested | A member: it means billions of words. Another: in Neurograf, cedilla letters were converted to the correct Romanian ones and text without diacritics was left as it was; most Romanian web text has none (a member's figure, about 70%), which adds ambiguity. | (chat, 28.12) <!-- Q226 AS370 --> |
| Who takes the data and the legal side of an open register of data sources, and is anyone already on it? | open | Asked with the proposal of the register; no taker seen. | (chat, 29.12) <!-- Q233 T196 --> |

### Compute

| Question | State | What was said | Source |
| --- | --- | --- | --- |
| What compute can the group actually use, and how much? | partly | Offers from members' companies, a university cluster, AIRi@UTCN and EuroHPC access modes were mentioned. **Nothing is confirmed or allocated, and there is no total.** On 29.12 B200 GPUs at an institute in Cluj were said to be likely usable (an Orange lab: 4 servers of 8 B200, more planned by spring), and offers of GPU brokerage and B300 servers came in. | (chat, 27 to 29.12) <!-- Q2 Q10 Q40 Q60 Q71 T165 T166 T167 AS391 AS392 AS403 --> |
| What system, how many accelerators? | open | No reply. | (chat, 27.12) <!-- Q64 --> |
| Should there be at least one dedicated test node besides burst training compute? | partly | No reply on 27.12; on 29.12 a member said there should be a test node, to avoid spending cloud credits on tests. No decision. | (chat, 27 and 29.12) <!-- Q130 --> |
| Will anyone ask AIRi@UTCN about compute and interest? | open | A member offered to sound them out; no result reported. On 29.12 members spoke of B200 access there as likely; no terms are seen. | (chat, 27 and 29.12) <!-- Q83 AS392 --> |
| How did the Neurograf work get ELI-NP access, was it free, and is it a route for RAI? | open | Open. | (chat, 27.12) <!-- Q86 Q91 --> |
| For what model size were Neurograf's reported 9 billion tokens a day measured, and do its reported 10 zettaFLOPs cover all models and tests? | partly | A pipeline diagram of the project, shared on 28.12, lists about 10 ZettaFLOP of compute used, a project time of 3 months and two servers with 4 and 8 H100 GPUs. The model size behind the tokens-a-day figure is not stated. Figures as stated, unverified. | (chat, 27.12 and 28.12) <!-- Q92 Q93 Q95 AS349 --> |
| Who can give access to GPUs for experiments now? | partly | A member experimenting on one H100 asked; an admin recalled someone with two B200 and opened a Discord thread to list resources. No access is reported. | (chat, 29.12) <!-- Q247 T221 T222 --> |
| What must the group do to be eligible for EuroHPC grants? | partly | A representative of ICI Bucharest: an entity must apply, with not many strict criteria; more information was said to follow. | (chat, 29.12) <!-- Q254 T229 --> |
| Should the group apply for an NVIDIA research grant or other programmes? | partly | A member offered help with the Inception application once things are set up; AWS and Azure start-up programmes were mentioned; a member offered NVIDIA and Intel contacts, needing a legal entity. | (chat, 29.12) <!-- Q250 --> |
| Should a vendor of Chinese origin be asked for help? | partly | A member offered to inquire; others raised EU-level concerns, or said it fits open projects only. Not settled. | (chat, 29.12) <!-- Q251 --> |

### How decisions are made

| Question | State | What was said | Source |
| --- | --- | --- | --- |
| How are coordinators chosen, and what authority do they have? | partly | Proposed: open candidacies per group, consensus or a quick vote, interim until 1 March, reconfirmed 4 January; a coordinator has no monopoly on technical decisions. | (framework, 28.12) <!-- Q108 --> |
| How does someone become a maintainer, how is a coordinator replaced, how is a decision contested? | partly | Proposed: votes based on contributions; contesting by a two-thirds majority; coordinators re-evaluated on 1 March. | (chat, 27.12; framework, 28.12) <!-- Q113 --> |
| Who decides who the technical experts are? | partly | Proposal: self-nomination with evidence of work, confirmed by a group vote. | (chat, 27.12) <!-- Q114 --> |
| What happens when the experts disagree? | partly | Proposed: criteria first, a small experiment, then a committee vote. | (chat, 27.12; committee document) <!-- Q115 --> |
| Why does the Model group (G1) not have final responsibility for architecture in the responsibility matrix? | open | No reply. | (chat, 27.12) <!-- Q116 --> |
| Why is there an org chart and a responsibility matrix before the rules? Should roles wait? | open | No reply. The question followed a member's remark that these were operational details. | (chat, 27.12) <!-- Q118 --> |
| Should committee discussions be visible to all members? | partly | Members asked for transparency; a member answered that the talk so far was on WhatsApp. Whether the committee works in the open is still contested. | (chat, 28.12) <!-- Q187 --> |
| Do only the committee's members (five signed up) work on the technical side? | open | No direct reply. The committee is said to be provisional and open to applications. | (chat, 28.12) <!-- Q191 --> |
| Is anything already decided about where the work happens? | partly | On 28.12 a member: nothing is decided, these are proposals. On 29.12 an admin's recap named the Discord and the GitHub organisation, and an admin made the main group admins-only. No group vote is seen. | (chat, 28 and 29.12) <!-- Q192 Q193 --> |
| Who takes a Lead role, and when can there be a first short call of leads? | partly | A member self-proposed for Governance, Legal & Security; no call is set; an admin said no leads are confirmed yet. | (chat, 29.12) <!-- Q242 --> |

### Roles and people

| Question | State | What was said | Source |
| --- | --- | --- | --- |
| Who knows someone who has trained from scratch, a Romanian linguist, or a lawyer for licences and the AI Act? | partly | A member offered to cover Romanian language work (27.12). A member offered legal help (28.12) and invited others with legal training. From-scratch experience was declared by members, not checked; another member offered help on intellectual property (28.12). | (chat, 27.12 and 28.12) <!-- Q34 T156 T162 --> |
| Will every member state role, group, hours, a result by 31 January and resources? | partly | Asked by the organizer on 27.12; some members answered in part. On 28.12 the framework asks members to fill their own rows in the roles sheet (main group, role, skills, hours a week, whether they can coordinate, first deliverable), and Sprint 01 asks each group for a first deliverable by 4 January. See the [timeline](timeline.md). | (chat, 27.12; framework, 28.12) <!-- Q33 --> |
| Who leads each group? | open | No interim coordinators are seen chosen for G1 to G7, and an admin said on 29.12 that no leads are confirmed yet. Nobody is appointed. The draft roles sheet has a self-claimed or proposed lead or co-lead entry for 5 of its 8 departments (01, 05, 06, 07, 08) and none for 02, 03 and 04. | (framework, 28.12; roles sheet; chat, 29.12) <!-- Q157 T116 Q242 --> |
| Who validates role and coordinator proposals? | partly | Group members confirm their coordinator. Who does the 24-hour role check is not named. | (framework, 28.12) <!-- Q179 --> |
| Is there room for profiles that are not developers (search and visibility, translation, research, data entry)? | open | No direct reply. | (chat, 27.12 and 28.12) <!-- Q65 Q146 --> |
| Seven groups or eight departments: two structures, or to be harmonised? | partly | The organizer's later texts use seven groups; the roles sheet keeps eight departments. | (framework, 28.12) <!-- Q143 --> |
| Does a chat app for the model belong to the applications group, or to another team? | partly | A member wants to prototype one and was encouraged to go ahead; ownership is not settled. | (chat, 28.12) <!-- Q194 --> |
| Should everyone post a short CV here, then admins route people to subgroups? | contested | Turned down by a member (too many CVs). Separately, another member proposed one pinned message of intros in a fixed format (name, company, role, offer, seek), or a form. | (chat, 28.12) <!-- Q203 P189 P190 --> |
| Who has the traction to lead the effort as a whole? | open | Asked by the organizer, who said they had only lit the spark; nobody was put forward in the chat. | (chat, 29.12) <!-- Q231 PR80 P222 --> |
| Does the group need an internal tool or organisation chart showing who is in which team? | partly | A member offered an own task app; another would rather build an open one from zero; an admin: not a priority now, stays open. | (chat, 29.12) <!-- Q230 P215 --> |
| Have tasks been chosen for G5 (security), and where can they be seen or proposed? | open | No reply in the chat. | (chat, 29.12) <!-- Q235 --> |

### Where we talk and language

| Question | State | What was said | Source |
| --- | --- | --- | --- |
| Can the main group stop being flooded and drifting off topic? | answered | Since 29.12, 18:10 Romania time, only admins can send messages; an admin directs discussion to the Discord. | (chat, 28 and 29.12) <!-- Q53 Q255 --> |
| Can important things also be shared in English? | partly | No reply from the organizers; translation tools were suggested and used. | (chat, 27.12) <!-- Q104 --> |
| What language are documents written in: Romanian, English, or both? | partly | The asker named three options: Romanian, English, or mixed (Romanian for coordination and decisions, English for technical documents and APIs). Another member answered that all documentation should be bilingual. No decision. | (chat, 28.12) <!-- Q174 --> |
| Are there locally run models that could help with moderation and technical information? | open | No reply. | (chat, 28.12) <!-- Q221 --> |
| Is the Discord clear enough for people coming from WhatsApp? | partly | One member: yes; another: the server looks bloated (an admin asked for concrete points, none given); another: it takes a day or two. | (chat, 29.12) <!-- Q256 --> |

### Legal, licences, entity

| Question | State | What was said | Source |
| --- | --- | --- | --- |
| Who handles licences, text rights and the AI Act? | partly | Members offered the technical AI Act side and research; a member offered legal help on 28.12; another offered help on intellectual property; on 29.12 a member self-proposed as lead for Governance, Legal & Security. No one is appointed. | (chat, 27 to 29.12) <!-- Q21 T156 T162 T210 --> |
| Should the work be done under a company or organisation, for protection? | partly | An association, a company (SRL) or a university partnership are on the table. The organizer, in a message about the name: probably best to stay an informal group; members on 29.12: chip vendors and HPC access calls need an entity. No decision. | (chat, 28 and 29.12) <!-- Q22 AS377 AS412 AS414 --> |
| Which institution would coordinate a EuroHPC application? | partly | A partner university was suggested until an entity exists; none chosen. A representative of ICI Bucharest said an entity must apply. | (chat, 27 and 29.12) <!-- Q63 AS414 --> |
| Which licence for code, data and models, and how do contributors agree to it? | open | Not asked as such in the group. On its public page, Romanian-AI-Initiative says a licence and a CLA (contributor agreement) will be set in the first sprint. A member offered legal help, including drafting the CLA and the SFT corpus licence. | (public GitHub page, checked 28.12; chat, 28.12) <!-- Q180 T156 --> |

### Money and partners

| Question | State | What was said | Source |
| --- | --- | --- | --- |
| Is there private capital available right away? | partly | Private money was preferred by the organizer; none is confirmed. | (chat, 27.12) <!-- Q9 --> |
| What is the financial model? | open | No model agreed. A member's draft funding request proposes state funding in tranches and pay-per-use for institutions; not agreed. | (chat, 27 and 29.12; funding draft) <!-- Q69 AS395 AS397 --> |
| Should the draft request for state funding (10 million EUR) be sent to the Government and the Presidential Administration? | open | Replies were about the name and where to discuss it. Nothing reported sent. Separately, in the governance and legal discussion, a member advised waiting before approaching the state and having a lead for government relations. | (chat, 29.12) <!-- Q239 AS398 --> |

### Calls and meetings

| Question | State | What was said | Source |
| --- | --- | --- | --- |
| Should there be several call dates announced in advance? | open | No reply. | (chat, 27.12) <!-- Q57 --> |
| Who chairs the 4 January call and who writes the minutes? | open | Nobody proposed. | (chat, 27.12) <!-- Q101 --> |
| Can five things be decided on 4 January (direction, GPU access, roles, place of work, data), each with an owner and a deadline? | open | Proposed as the agenda; to be taken on the call. Other member proposals for the call came on 29.12. | (agenda document) <!-- Q102 --> |
| Should there be a meeting in person early in the year? | partly | Members are in different cities and countries and hybrid meetings were said to work badly; Cluj with online access was suggested; an admin noted it for later. | (chat, 29.12) <!-- Q252 --> |

## Questions the documents leave open

- The committee document does not say how a decision is contested. For after 1 March it says active contributors elect a new committee, based on documented contributions validated by peer review. (committee document) <!-- Q113 -->
- The organizer's plan fixes the architecture by 20 January; the comparison of 2 to 3 models and the inventory of resources are due by 31 January. A member pointed out on 27.12 that this fixes the architecture before the resources are known. (roles document; chat, 27.12) <!-- AS189 AS286 AS288 -->
- When is the first public model: June 2027 (one roadmap) or December 2027 (another chart)? (roles document and plan images) <!-- AS290 AS295 -->
- Two roles are listed as still to fill (inference engineer, security specialist). See [skills and gaps](skills-and-gaps.md#roles-still-empty). (roles sheet) <!-- AS314 -->
- A member's strategy plan asks for 4 January: confirm or rewrite a vision and mission; agree not to train before a common test exists; accept stop rules (18 January for people, 1 March for results). It also sets a January priority: decide whether to send a joint contribution to a public consultation it says closes on 21 January (not checked). (strategy plan, 28.12) <!-- Q257 Q258 Q259 Q260 -->
- A member's technical roadmap asks what "technological control" means at each stage, and who validates the method and the results. (roadmap) <!-- Q261 Q262 -->

## Answered

Answers as given, not checked. "Organizer" and "member" are roles.

### Direction (answered)

| Question | Short answer as given | By | Source |
| --- | --- | --- | --- |
| Why train from scratch instead of fine-tuning? | Mistral was built from scratch; do both tracks; sovereignty and own capability. A member still disagrees in part. | organizer, members | (chat, 27.12) <!-- Q3 --> |
| What technical route, for example adapting an open model as BgGPT did? | Two tracks in parallel: continued pretraining and a small from-scratch model. | organizer | (chat, 27.12 and 28.12) <!-- Q20 --> |
| Will RAI join the existing teams or start separately? | Not compete; collaborate and build on existing work. | organizer | (chat, 27.12 and 28.12) <!-- Q19 --> |
| Should infrastructure, use case, scale, architecture and groups be defined? | A two-track direction and seven working groups were proposed. | organizer | (chat, 27.12) <!-- Q27 --> |
| With GPUs, is that all that is missing? | No: data and practical training experience are needed too. | members | (chat, 27.12) <!-- Q73 --> |
| Should the first meeting focus on the position towards the Government? | Other AI companies did not go to the government first. | organizer | (chat, 27.12) <!-- Q8 --> |
| Is this not something the state should sponsor? | Not currently; possible with critical mass; a private route avoids bureaucracy. | organizer | (chat, 27.12) <!-- Q7 --> |
| What if someone takes our ideas? | Ideas are cheap, execution counts; pick niches. | several members | (chat, 28.12) <!-- Q182 --> |
| A generalist model or a specialised, modular one? | Generalist, high-performing, multilingual, with reasoning, programming and agents. A statement, not a vote. | organizer | (chat, 29.12) <!-- Q236 --> |

### Model and evaluation (answered)

| Question | Short answer as given | By | Source |
| --- | --- | --- | --- |
| Why bother with dense models if mixture-of-experts wins? | It depends on scale; on small models a dense one can be better. | members | (chat, 27.12) <!-- Q88 --> |
| How fast can we have a working 2B model, and with what architecture? | First compare architectures; then the duration is known. Some components were suggested. | members | (chat, 27.12) <!-- Q133 Q134 --> |
| Fix variants and criteria on 4 January and compare before deciding? | A member said yes. | a member | (chat, 27.12) <!-- Q135 --> |
| What else belongs in the comparison criteria? | Components such as activations, positional encoding, cache compression. | members | (chat, 27.12) <!-- Q140 --> |
| Start from the smallest Neurograf checkpoint as first reference and put all variants in the criteria? | Pushback: 100M is too small; ablations are straightforward. | members | (chat, 28.12) <!-- Q142 --> |
| How do we know a base is the best one without a comparison? | Components are known from literature; small ablations; try existing models. Not everyone agrees. | members | (chat, 28.12) <!-- Q144 --> |
| How do you know which model is better? | Ablations at small scale; tests and evaluation by stronger models. | members | (chat, 28.12) <!-- Q189 --> |
| Is there a Romanian test set to start from? | Only a quiz-show question set; later, the OpenLLM-Ro evaluation harness was pointed to; on 29.12 a member published a Romanian evaluation and safety suite. No shared set is agreed. | members | (chat, 27 to 29.12) <!-- Q79 AS410 --> |
| Do we need a simple demonstrator with real Romanian scenarios? | Yes; build it independent of any one model. | several members | (chat, 28.12) <!-- Q145 --> |
| How did Neurograf do in a member's tests? | Interesting but needs work; rather rigid in expression. The tests were exploratory; results and test configuration are documented, to be shared. Another member said pretraining gives knowledge and SFT gives the user interface. | members | (chat, 28.12) <!-- Q209 Q210 T170 --> |

### Data and tokenizer (answered)

| Question | Short answer as given | By | Source |
| --- | --- | --- | --- |
| Who can build the tokenizer? | Several members offered help; Neurograf shows a Romanian-optimised tokenizer. | members | (chat, 27.12) <!-- Q5 --> |
| Why translate content into Romanian? | There is not enough factual Romanian text for a larger model. | a member | (chat, 27.12) <!-- Q49 --> |
| Did Neurograf use everything publicly available? | Several public corpora are named; the full mix is not public. | open | (chat, 27.12) <!-- Q50 --> |
| Were diacritics used? | Yes; they change meaning. | a member | (chat, 27.12) <!-- Q52 --> |
| Has anyone tried SuperBPE on Romanian? | Yes; far fewer tokens on sample text. | a member | (chat, 27.12) <!-- Q124 --> |
| Is Neurograf's source code available, and what changed from nanochat? | Its Hugging Face page says it builds on a modified nanochat; the changes are not listed there. | public page | (Hugging Face page) <!-- Q125 Q128 --> |
| Could university professors donate Romanian course materials or books for training? | Welcomed, with caveats: a book is about 0.5 Mb of text (unit as written) while pretraining needs terabytes; copyright; many books are scanned and need OCR; any extra Romanian data is valuable. A member said books by authors who died before 1957 are free under international copyright, to be confirmed by someone with legal training. | members | (chat, 28.12) <!-- Q211 AS345 AS346 P198 --> |

### Compute (answered)

| Question | Short answer as given | By | Source |
| --- | --- | --- | --- |
| Where are the AI factories, and can UTCN or HRIA offer infrastructure? | RO AI Factory consortium (UTCN is a partner), large training from late 2027; AIRi@UTCN has 32 B200 GPUs running. | organizer, members | (chat, 27.12) <!-- Q4 Q6 Q41 Q61 Q80 --> |
| Should Romanian resources be used first? | Yes in principle; EuroHPC needs an institution; Politehnica and ICI were named. | members | (chat, 27.12) <!-- Q62 --> |
| Is there a shared list of available compute? | A shared sheet has a GPU resources tab; it needs updates. | a member | (chat, 27.12) <!-- Q17 --> |
| How much compute did Neurograf use, and at what speed? | About 5,700 H100 hours for the first tested models (6B only); about 9 billion tokens a day on 8 H100 with a modern pipeline. As claimed, unverified. Its pipeline diagram (posted 28.12) lists about 10 ZettaFLOP over 3 months, on two servers with 4 and 8 H100 GPUs. | in the chat | (chat, 27.12 and 28.12) <!-- Q84 Q85 AS349 --> |
| How many H100s? | A member offered access to a GPU cluster for tests (size and type not confirmed). Not confirmed. | members | (chat, 28.12) <!-- Q204 AS336 --> |

### Governance, roles, committee (answered)

| Question | Short answer as given | By | Source |
| --- | --- | --- | --- |
| Can someone make a concrete organisation proposal? | Three interim maintainers, review rules, public decisions, a vote on 1 March. An interim technical committee was proposed later the same evening. | a member | (chat, 27.12) <!-- Q109 --> |
| How does someone get into a deciding position, and on what criteria is coordination accountable? | Technical experts decide; a voted interim committee was proposed; GPU accountability should sit with the applicant. | organizer, members | (chat, 27.12) <!-- Q111 Q112 --> |
| Can we hear pros and cons before deciding? | Yes: public discussion with pros and cons, then a vote. | a member | (chat, 27.12) <!-- Q117 --> |
| Shall we set up a 3 to 5 person interim technical committee? | Several said yes; five signed up (committee document): a self-formed list, not elected. No vote was held. | members | (committee document) <!-- Q119 --> |
| If the committee is fixed now, what about the next 200 members? | It is provisional until March and still accepts new members. | members | (chat, 28.12) <!-- Q190 --> |
| Should Legal be separate from Governance and Safety? | Not settled. An admin: let there be so much initiative that a split is needed; another member puts legal inside governance. | admin, members | (chat, 29.12) <!-- Q244 --> |
| Who has NLP and pre-training skills, and can anyone here build an LLM? | Several members declare NLP, ML and from-scratch experience; LLMic was built at Politehnica. | organizer, members | (chat, 27.12) <!-- Q11 Q12 --> |
| Which document gives my role? | An editable central sheet; the online sheet is the only record and PDFs are made from it. | a member, then the organizer (proposal) | (framework, 28.12) <!-- Q42 --> |
| Who allocates roles, how, and do I change my own status? | Self-assign in the sheet; a check within 24 hours; start work; the result is reviewed and the role confirmed. A proposal. | organizer | (framework, 28.12) <!-- Q106 Q177 Q178 --> |
| Shall each group prepare a first deliverable by 4 January? | Yes, proposed by the organizer as Sprint 01 (28.12 to 4 January); each member is encouraged to take at least one task. | organizer | (chat, 28.12) <!-- Q148 --> |
| Why the haste? | Little time before 4 January; organise clearly to avoid doubled work. | members | (chat, 28.12) <!-- Q175 --> |

### Where we talk, tools, meetings (answered)

| Question | Short answer as given | By | Source |
| --- | --- | --- | --- |
| Romanian or English in the chat? | Mostly Romanian; translate if needed. | organizer, members | (chat, 27.12) <!-- Q24 Q28 Q29 Q32 --> |
| Can WhatsApp show messages in English? | Use Meta AI in WhatsApp or Google Lens; it worked. | members | (chat, 27.12) <!-- Q127 --> |
| Should there be a group or channel per working group, and where? | Yes; WhatsApp groups, Slack and Discord were proposed; the organizer asked for it to be done; Discord forums per group were opened on 28.12. A member asked for one Discord with all members rather than servers per group. | organizer, members | (chat, 27.12 and 28.12) <!-- Q56 Q58 Q59 Q153 Q154 Q155 Q156 Q171 Q173 Q176 Q200 P187 T160 --> |
| Can there be a channel for side collaborations, offers and requests? | Yes, one was created on the Discord by working group. | a member | (chat, 28.12) <!-- Q185 --> |
| Can the roles sheet be put in the docs, with a link? | A welcome text posted on the evening of 28.12 gives the sheet link and the 4 January call; the same member posted the Discord by working group just before it. | a member | (chat, 28.12) <!-- Q206 T168 --> |
| Who sets up the Hugging Face space? | A member offered to. | a member | (chat, 28.12) <!-- Q184 --> |
| Can there be a short video presenting the initiative? | Videos were posted; one from the founders would build more trust. | organizer, members | (chat, 27.12) <!-- Q51 --> |
| Where will the groups for platform, infrastructure and applications (G5) be? | On the Discord by working group; the organizer posted its invite. | organizer | (chat, 28.12) <!-- Q214 --> |
| Why move to Discord when WhatsApp has channels too? | Threads and one subject at a time; the group grew with no tools, so a server was made, chosen through discussion (a claim; no vote seen); two platforms make no sense. | admin, a member | (chat, 29.12) <!-- Q243 --> |
| Should WhatsApp carry only the admins' updates? | Done on 29.12: only admins can send messages. | admin | (chat, 29.12) <!-- Q255 --> |
| Where should a working prototype go for review? | The project's GitHub organisation; add repositories freely, to be sorted when the work starts. | organizer, an admin | (chat, 29.12) <!-- Q241 T214 --> |
| Should everyone be moved to a technical structure? | No, but the technical part is the core of the project, with as little bureaucracy as possible (another member said the same). The departments are specialised working groups. A committee member pointed to the department structure for the whole community, as an umbrella over specialised groups; another member found this far too much overhead. | members | (chat, 28.12) <!-- Q216 AS354 AS355 Q215 --> |
| Which Discord channel is the main one? | The general channel of the Discord by working group. One member said the link did not work; another said they had joined. | a member | (chat, 28.12) <!-- Q223 R185 --> |
| When should the first call be? | After New Year, in the evening: 4 January, 19:00 Romania time. | organizer, members | (chat, 27.12) <!-- Q13 Q14 Q15 Q16 --> |
| Should each person write a brief before the call? | Yes: in a Google doc (organizer); a shared folder link was posted (a member). | organizer, a member | (chat, 27.12) <!-- Q121 Q122 Q123 --> |
