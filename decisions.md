# Decisions

**Draft.** RAI is **in formation**: no legal form yet, everything provisional. This page does not decide anything. State as of 29.12.2026, 19:54 Romania time (chat and roles sheet); GitHub public pages checked on 29.12. Figures and claims about compute, money or models are as members said them and are **not verified**.

Every role mentioned here is a self-proposed draft: nobody is appointed, elected or confirmed in a role. The interim technical committee is a self-formed list, not elected.

- [A. In place in practice](#a-in-place-in-practice-not-a-group-decision)
- [B. Widely supported, not voted](#b-widely-supported-not-voted)
- [C. Open decisions](#c-open-decisions)

The first community call (town hall) is on **Monday 4 January 2027, 19:00 to 21:00 Romania time (18:00 to 20:00 CET)**. An admin's recap describes it as a two-hour meeting: getting to know each other, vision, roles and next steps. Several items below may be decided there, but no detailed agenda is set: members have proposed agendas and drafts ([item 15](#15-running-the-4-january-call)), and none is accepted.

<a name="a-decided"></a><a name="a-decided-or-in-place"></a>

## A. In place in practice (not a group decision)

| What | State | Who | When |
|---|---|---|---|
| First online call: Monday 4 January 2027, 19:00 to 21:00 Romania time. Sign-up: [link in the pinned message]. (chat, 27.12) <!-- Q13 Q14 Q16 P11 --> | In practice (not a group decision) | The organizer, with the member who created the group | 27.12 |
| Sprint 01, until 4 January: each working group brings a first deliverable ([the seven](#sprint-01-deliverables)). (chat, 28.12) <!-- Q148 P122 P117 --> | Set by the organizer, taken up by members; not voted | The organizer (posted 28.12, 10:30 Romania time, worded as a proposal for the week; members acted on it at once and the calendar in the organizer's framework builds on it) | 28.12 |
| A channel for each working group. A forum per group now exists on the open-to-all Discord by working group, listed in [item 7](#7-which-spaces). (chat, 28.12) <!-- Q153 P126 --> | Asked for by a member; the organizer said yes and asked members to set it up; forums exist | A member, with a yes from the organizer | 28.12 |
| A self-formed interim technical committee (a list, not elected): five put their names down (committee document). It is provisional until 1 March 2027. Its standing has been questioned, see [tensions](tensions.md). (committee document; chat, 27 and 28.12) <!-- Q119 P92 P167 --> | Self-formed by sign-up, not a group decision; nobody is appointed; standing questioned | The members who signed up, with the organizer's support | 27 to 28.12, around midnight Romania time |
| The main WhatsApp group is admins-only. Reason given: after the day's feedback, post there only what concerns the whole community, and hold the other discussion on the Discord, organised and easy to follow. (chat, 29.12) <!-- Q255 P244 T231 --> | In place; done by an admin, not a group decision | An admin | 29.12, 18:10 Romania time |
| A recap for new members (also called the "mini guide"): what RAI is; three ground rules (talk about ideas and decisions, not people; technical talk in the departments' public channels; no spam, advertising, self-promotion outside the project, or own or hidden interests); the roles sheet as the current member register; the Discord for targeted communication. (chat, 28 and 29.12) <!-- T192 P191 R168 --> | Posted by an admin; not voted | An admin | 28.12, 22:32 Romania time; posted twice more on 29.12 |
| All code, documentation and repositories of the project are centralised at [github.com/Romanian-AI-Initiative](https://github.com/Romanian-AI-Initiative) (a line of the recap, which the organizer reposted twice). (chat, 28 and 29.12) <!-- P214 R154 --> | Stated in the recap; no vote seen | An admin | 28.12, repeated 29.12 |
| Each development area, and fundraising, needs a Lead, to be voted on merit; one's own initiative often wins (a line of the recap). On 29.12 an admin said no leads are confirmed yet. (chat, 28 and 29.12) <!-- P213 AS375 T193 Q242 --> | Stated in the recap; no vote seen, no lead confirmed | An admin | 28.12, repeated 29.12 |

On ground rules, a member of the interim technical committee also proposed recording a community guideline, starting with what makes someone ineligible (own agenda, personal projects). No reply seen. (chat, 28.12) <!-- P211 -->

### Sprint 01 deliverables

- **G1:** architecture proposal
- **G2:** data and tokenizer strategy
- **G3:** infrastructure inventory and cost estimate
- **G4:** evaluation method and first benchmarks
- **G5:** software infrastructure and a first demonstrator
- **G6:** language method, licensing and a pilot set of hand-written examples
- **G7:** funding and partnership strategy

<a name="b-close-to-decided"></a>

## B. Widely supported, not voted

Strong support and no clear objection seen. Not voted.

Two of these (build on existing Romanian work; compare before choosing) were restated by the organizer on 28.12 as the plan; like Sprint 01, nobody voted on them.

- **Build on the existing Romanian work** (LLMic, OpenLLM-Ro, Neurograf) and invite those teams. No invitation to these teams has been reported. Restated by the organizer on 28.12; not voted. (chat, 27.12 and 28.12) <!-- P31 T25 -->
- **Open code, data and documentation, not only weights.** Which licence is still open. (chat, 27.12 and 28.12) <!-- P99 -->
- **Compare before choosing** a base model, architecture or size: criteria first, the same data and tests, then decide. Evaluation is kept apart from those who train. On 29.12 members differed on whether to build separate proofs of concept before agreeing an architecture ([tensions](tensions.md#15-build-now-or-agree-an-architecture-first)). (chat, 27 to 29.12; roles document, 27.12) <!-- P93 P160 Q248 PR77 -->
- **Proposals and decisions are public**, with a register of decisions. Whether this covers the committee's own discussions is contested, see [item 6](#6-does-the-committee-work-in-the-open). (committee document; framework, 28.12) <!-- P77 P153 -->
- **One online sheet as the record** of members and roles; PDFs become only reports generated from it. (framework, 28.12) <!-- P150 P41 -->
- **Interim means interim:** interim coordinators are reassessed on 1 March 2027; after 1 March, active contributors elect a new committee. (committee document; framework, 28.12) <!-- P76 P80 P152 -->
- **Independent review before a merge**, with refusals explained. Practice differs so far: the `Romanian-AI-Initiative` GitHub organisation lets a contributor's own change merge without a second reviewer in some cases. (chat, 27.12; public GitHub page, checked 28.12) <!-- P81 R155 -->
- **A legal entity or a host institution is needed** before money or a EuroHPC application. Which form is open. On 29.12 a member said an entity (an NGO, as they see it) is needed for talks with chip vendors, and a representative of ICI Bucharest that an entity must apply to the HPC access calls. Just after midnight on 29.12, in a message about the name, the organizer had written that it is probably best to stay an informal group ([item 9](#9-legal-form)). (chat, 27 to 29.12) <!-- P14 P61 PR11 P223 AS412 AS414 -->
- **Anyone who wants to help can join** the working spaces; the recap says anyone can contribute or follow progress. Writing in the main WhatsApp group is limited to admins since 29.12. Whether the committee also has its own space is open. (chat, 28 and 29.12) <!-- P134 T192 -->

## C. Open decisions

"Expected" says where and when the group has said it may be decided. "No date" means nobody has said.

1. [Goal and scope](#1-goal-and-scope)
2. [Direction](#2-direction)
3. [Model size and ladder](#3-model-size-and-ladder)
4. [Who governs, with what authority](#4-who-governs-and-with-what-authority)
5. [How coordinators are chosen](#5-how-are-coordinators-chosen)
6. [Does the committee work in the open](#6-does-the-committee-work-in-the-open)
7. [Which spaces](#7-which-spaces)
8. [Which numbering](#8-which-numbering-g1-to-g7-or-01-to-08)
9. [Legal form](#9-legal-form)
10. [Licence and contributor agreement](#10-licence-and-contributor-agreement)
11. [Compute and funding](#11-compute-and-funding)
12. [Data sources and rules](#12-data-sources-and-rules)
13. [Language of documents](#13-language-of-documents)
14. [Pace and calendar](#14-pace-and-calendar)
15. [Running the 4 January call](#15-running-the-4-january-call)
16. [The name](#16-the-name)

### 1. Goal and scope

**Question:** What is RAI building, for what use, for whom, and what is out of scope?

| Option | For (as said) | Against (as said) |
|---|---|---|
| A Romanian language model good enough for real use, the bar set once metrics exist | A Romanian model is a cultural need | Open models already speak Romanian |
| The capability to build whole models here, useful beyond Romania | Skills, autonomy, not only a consumer of AI | A model built from zero may still make no difference |
| Define the problem first, and check it is unsolved (for example, brainstorm what does not work well in the country) | Avoids building what already exists | No argument recorded |
| Customers first: ask what people would pay for | A Romanian-only model may not carry long-term costs | It is an open, academic effort; no money intended |
| A wider product: English-first model plus Romanian specialised models and APIs | Not limited to the Romanian market | No argument recorded |
| A generalist, high-performing, multilingual model capable of complex reasoning, programming and agentic systems, competitive internationally, under its builders' own technological control (the organizer's vision statement, 29.12) | Reached in stages: start small, experiment with existing models, build infrastructure progressively; strategy, architecture, data, compute and evaluation to be set by the teams on solid arguments and experimental results | A member: it is not yet known what is being built, or why |
| A sovereign hosted service for institutions, in Romanian, built on an open model (a member's draft request for state funding, 29.12) | Many institutions cannot send their data to services hosted in the US, and global models cover Romanian law and procedures weakly (as the draft says) | No argument recorded on the substance |

- **Raised by:** the organizer, a member of the interim technical committee, and several members.
- **29.12:** members asked whether the aim is a generalist or a specialised model, and what counts as success for a first version. The organizer answered with the vision statement above. It is a statement, not a vote. What concrete problem the model solves, and for whom, was asked again and has no direct answer. <!-- Q236 Q237 P230 AS389 P209 -->
- **Expected:** a proposed agenda for 4 January asks what to build first and for whom; the recap puts vision on the meeting. No date for "out of scope". Out of scope was asked on the evening of 28.12; not answered.
- **Evening of 28.12:** a member asked what the model is for and for whom, and said this is being overlooked while size and architecture are discussed; no direct reply. A member said a discussion of architecture options by purpose had been started on Discord. <!-- Q218 P209 T182 -->
- (chat, 27 to 29.12) <!-- Q150 Q181 Q197 P136 P109 P124 P170 P171 AS316 AS320 AS333 PR12 PR14 PR55 T123 P185 -->

### 2. Direction

**Question:** Train from zero, adapt an open model, reuse an existing Romanian model, go niche, or more than one of these?

| Option | For (as said) | Against (as said) |
|---|---|---|
| **Two directions in parallel** (the organizer's summary) | Quick useful results and own skills and autonomy | Several models make no financial sense; put everything into one |
| **Adapt or continue-train an open model only** | Cheaper and faster; Bulgaria's BgGPT is an example | From zero matters for capability and EU credibility; the aim is not a relabelled model |
| **From zero only** | EU credibility, control of data and licences | Very hard and costly; may make no difference; existing Romanian work would be repeated |
| **Start from an existing Romanian model** (Neurograf is the one named) | Already exists and is open; saves building corpus, tokenizer and base models. RAI could add independent evaluation, clean data, longer context, verified instructions; fine-tuning its models is a low-cost option if the budget is small (one view) | Its architecture is basic for 2026 and should be debated (one view); no choice without a comparison |
| **Niche models** (small, highly specialised, about 16B to 30B) | Less competition; usefulness gets noticed | No argument recorded |
| **More than one model, keep the strongest** | Parallel efforts are normal without central control | One core effort is better; several models cost too much |

- A member suggested an order for defining things: infrastructure, use case, scale, architecture.
- A member asked that what Romanian teams have done since about 2020 be read before assuming or redoing (evening of 28.12). The paper offered for this was found long, and parts of it were disputed. <!-- P205 AS364 -->
- **29.12:** the organizer said small and existing models are stages, not the destination. A member's strategy plan keeps two routes open (a small model from scratch, or an open model trained further); a member's funding draft proposes continued pretraining of an open model; members published their own tokenizer and pretraining experiments. (chat and documents, 28 and 29.12) <!-- AS389 AS380 AS396 R212 -->
- **Raised by:** the organizer and several members.
- **Expected:** the proposed agenda for 4 January; G1's Sprint 01 proposal is due then. Comparisons would inform the choice.
- (chat, 27.12 and 28.12) <!-- P2 P13 P28 P60 P63 P97 P23 P182 P186 Q3 Q19 Q110 AS322 AS323 AS326 PR2 P25 -->

### 3. Model size and ladder

**Question:** Which sizes, in which order, and what is the first public model?

| Option | For (as said) | Against (as said) |
|---|---|---|
| Small first: 100M, then 1B, then 3B, starting with a tiny model taken through the whole chain | Learn the whole chain, see the cost, then scale | 100M is too small to be useful and wastes time; even 2B is weak; 1B would be only a symbol |
| Aim at about 8B as the goal of a small, capable model | A realistic sweet spot; possible as a goal after a small comparison | Depends on the budget; not agreed |
| Plan towards a 10B model (the organizer's early plan, with about 450,000 EUR for one scenario) | No argument recorded | The same plan advises against starting with 10B; funding not confirmed |

- Another question asked: how soon could a working 2B model be ready? The answer: it depends on the architecture, to be chosen after a comparison.
- **Evening of 28.12, as said and not checked:** public Romanian corpora are enough for a 2B model, and with more for 10B (another member: not enough); a dense 3B would take about 5 ZettaFLOP, to be followed by a mixture-of-experts model (one member's estimate). <!-- Q217 AS358 AS359 AS361 -->
- **29.12, as said:** a question asked whether a first version would be a small model (7B to 14B) or aim at complex reasoning and agents; the organizer's statement names the latter as the destination and allows starting small, with no size. A member's funding draft budgets for a model of 30 to 70B. Members report their own experiments, at 150M and with a 300M base checkpoint (not checked). <!-- Q237 AS395 AS405 AS410 -->
- **First public model:** June 2027 in one early plan, December 2027 in another.
- **Raised by:** the organizer and members, including members of the interim technical committee.
- **Expected:** no date. The organizer says size is to be set by experiments, resources and comparisons.
- (chat, 27.12 and 28.12; roles document and organizer's plan, 27.12) <!-- P7 P19 P106 P165 Q133 Q141 AS321 PR40 T82 -->

### 4. Who governs, and with what authority?

**Question:** Who has the last word, especially on technical choices? How do the committee, group coordinators, maintainers and departments relate?

| Option | For (as said) | Against (as said) |
|---|---|---|
| Central coordination, group coordinators and a responsibility matrix (early roles document) | Clear who is accountable | No rule for becoming, replacing or contesting; accountability for GPU grants belongs with the applicant and principal investigator |
| Open-source style: interim maintainers with merge rights, review, elections around 1 March | Contribution decides; public and contestable | No argument recorded. The maintainers part is outdated: the committee was formed instead |
| Interim technical committee: criteria, comparisons, first experiments; consensus, then experiment, then vote | Based on involvement and expertise; provisional; still accepts new members | Formed by sign-up, not by vote; newcomers may feel shut out |
| Group coordinators, self-organised groups, light central coordination; a coordinator does not decide technical matters alone (framework) | Decentralised; results validate | No reaction yet |
| A project manager and moderators to keep order | Volunteers need structure and clear management | Extra layers of management do not bring innovation |

- The later framework moves away from central coordination towards self-organised groups.
- **Evening of 28.12:** a committee member said the department structure is only an umbrella over specialised working groups; another said the technical part is the core, with as little bureaucracy as possible, and found the structure too much overhead (supported by one member). A member proposed legal as a separate function serving all departments, led by a safety and risk role; no reaction. <!-- P203 P206 P208 -->
- **Not settled:** who has the last word on technical matters. One member asked whether group coordinators would make up the technical committee.
- **29.12:** just after midnight the organizer asked for someone with traction to lead the effort further, saying they had only lit the spark; nobody was put forward in the chat. The organizer also said strategy and architecture are for the teams to set. The recap speaks of a Lead per development area and for fundraising, voted on merit; an admin said no leads are confirmed yet. (chat, 28 and 29.12) <!-- P222 PR80 Q231 P213 AS389 -->
- **Departments:** the draft sheet lists eight departments (01 to 08); five have a self-claimed or proposed lead or co-lead entry, three show none yet; nobody is appointed. How they relate to the groups is part of [item 8](#8-which-numbering-g1-to-g7-or-01-to-08).
- **Raised by:** the organizer and members of the interim technical committee.
- **Expected:** a member proposes consolidating the committee at the 4 January call, with a presentation of members' expertise.
- (chat, 27.12 and 28.12; committee document; framework, 28.12) <!-- P74 P76 P79 P83 P91 P92 P94 P139 P148 P155 P157 P158 P167 P181 Q111 Q112 Q115 Q116 PR36 PR44 PR51 -->

### 5. How are coordinators chosen?

**Question:** How are group coordinators chosen, and by whom?

| Option | For (as said) | Against (as said) |
|---|---|---|
| Open candidacies (experience, availability, plan for the first sprint); group consensus or quick vote; mandate to 1 March 2027, reconfirmed 4 January (framework). State: supported: members asked for such a process before it was posted (27.12, 28.12); no reply to the 28.12 text itself | Fast; groups can start | No argument recorded |
| Agree the rules first: how people are chosen, replaced and contested, and who may vote (for example, one public contribution confirmed by two others) | Legitimacy; roles do not come before rules | Problems that do not exist yet should not slow the work |
| Decide at the 4 January call, or post proposals in each group's channel first | No argument recorded | No argument recorded |
| A sign-up with a deadline of 2 or 3 days, then someone decides | First-comers do not take every role | No argument recorded |
| Roles exist; members are still to be confirmed in them; the 4 January call covers roles (a member, 28.12) | No argument recorded | No reaction yet |
| A Lead per development area and for fundraising, voted on merit; one's own initiative often wins (an admin's recap). State: posted; no vote seen | No argument recorded | No argument recorded |

- **Raised by:** the organizer; members of the interim technical committee; the member who set up the Discord by working group.
- **Expected:** 29 December (organizer's calendar), reconfirmed 4 January. No choice of coordinator is seen in the chat on 29.12; an admin said no leads are confirmed yet. A later proposal puts coordinators on the 4 January call. <!-- Q242 AS375 -->
- (framework, 28.12; chat, 27.12 and 28.12) <!-- P75 P80 P82 P85 P144 P147 P152 P180 P181 P192 Q108 Q113 Q179 T116 -->

### 6. Does the committee work in the open?

**Question:** Does the interim technical committee discuss in its own space, or where all members can read?

| Option | For (as said) | Against (as said) |
|---|---|---|
| A separate space for technical talk | Cuts noise; focus on building | Members asked that committee discussion be visible to all members, from the start, and said noise can be cut while staying transparent; a channel readable by all would give visibility without noise |
| A committee channel on a shared server, readable by all, only the committee writes | Visibility without noise | No argument recorded |
| Everything on GitHub in public (the committee document says decisions happen there) | A record anyone can follow | No argument recorded |

- **State:** a committee member said channels on one shared server would also work, asked for a vote, and said governance had been discussed openly in the main group.
- **Raised by:** members outside the committee (28.12).
- **Expected:** no date.
- (chat, 28.12; committee document) <!-- P77 P134 P179 Q187 Q188 PR43 PR51 AS253 -->

### 7. Which spaces?

**Question:** Which spaces does the group use? **None of these is officially decided, and no group vote is seen.** An admin's recap names the roles sheet, the Discord by working group and the GitHub organisation. They are listed by creation or announcement time.

**GitHub organisation**

| Organisation | Described by its creator as | Since | State |
|---|---|---|---|
| [`Romanian-AI-Initiative`](https://github.com/Romanian-AI-Initiative) (repos [`contributors`](https://github.com/Romanian-AI-Initiative/contributors) and [`wayfinding`](https://github.com/Romanian-AI-Initiative/wayfinding); [details](where.md#github-romanian-ai-initiative)) | RAI's organisation (initiative in formation), a collaborative space open to all: add yourself, then create repositories. Public description: Romanian AI Initiative, in formation. Owners: its creator and the two people who started the initiative; about 25 members; close to 30 files in the contributors list. (public GitHub page, checked 29.12) | Created 28.12 (about 13:39 Romania time), announced the same afternoon | In use; named in the recap as where code, documentation and repositories are centralised; no vote seen |

A member suggested one general organisation for the initiative.

**Discord server**

| Server | What it is for | Since | State |
|---|---|---|---|
| [discord.gg/kBUnDrbmE9](https://discord.gg/kBUnDrbmE9) | Open to all, one forum per working group G1 to G7, roles and coordinator candidacies, a town hall ([details](where.md#discord-by-working-group)) | Announced 28.12, 12:38 Romania time | In use; pinned in the main group on 28.12; named in the recap. About 95 of about 300 are on it (the organizer's count, 29.12). An admin said it was chosen through discussion; no vote is seen in the chat |

- A member of the interim technical committee suggested posting on all channels for a while, until a clear structure settles (28.12, before the main group became admins-only).
- A member asked for one Discord with all members rather than servers per group (28.12). A member of the interim technical committee replied that work must move to Discord or another platform, split by groups.
- **Later on the evening of 28.12** (up to 21:13): <!-- P207 T188 AS365 -->
  - The organizer posted the invite of the Discord by working group.
  - By the organizer's count, about 50 people were on the Discord by working group.
  - A member said one open community is needed.
  - The organizer and others asked that technical talk move to Discord.
- **29.12:** the organizer, an admin and several members asked again and again to move discussion to the Discord. WhatsApp subgroups per group were proposed; an admin answered that the Discord serves that. A member found the server's structure bloated, and an admin asked for concrete points. A member proposed an operating model: GitHub and Discord for work, WhatsApp for announcements, one lead per domain, short alignment calls. Another proposed a separate channel for money talks with executives and investors; an admin pointed to separate places for it. (chat, 29.12) <!-- Q243 Q256 P241 P243 P236 P246 -->

**Hugging Face:** on 28.12 a member offered to set up a Hugging Face space for the group and to give others access; a diagram posted that afternoon showed a planned organisation. Just after midnight on 29.12 a member posted a tokenizer comparison demo, [rai-llm/rai-tokenizer-demo](https://huggingface.co/spaces/rai-llm/rai-tokenizer-demo). Whether that account becomes the community's space is not said; see [where things are](where.md#a-space-for-the-group). Existing projects (Neurograf, OpenLLM-Ro) have their own spaces. <!-- R191 -->

**WhatsApp:** the main group [link in the pinned message], about 300 people (an admin's count, 29.12). Since 29.12, 18:10 Romania time, only admins can send messages. Before that it was busy, about 300 messages an hour (a member's estimate, 28.12), and one suggestion was WhatsApp only for announcements and links, work on Discord.

- **Raised by:** members, members of the interim technical committee, the organizer.
- **Expected:** no date. A member proposes for 4 January that one or two people look after internal infrastructure: its proposer, who set up the Discord by working group, would keep Discord; GitHub and Hugging Face could go to the committee. Proposal, not accepted.
- (chat, 28 and 29.12) <!-- Q186 Q184 Q192 Q195 P52 P58 P175 P176 P181 T146 T147 AS322 PR26 R159 T151 T142 R154 R155 T160 P187 AS334 PR58 P173 -->

### 8. Which numbering: G1 to G7 or 01 to 08?

**Question:** Two numberings are in use and members already mix them.

| Option | For (as said) | Against (as said) |
|---|---|---|
| Keep them as two separate structures | No argument recorded | No argument recorded |
| Harmonise them into one structure (asked 28.12; the organizer's later posts use only G1 to G7) | No argument recorded | No argument recorded |
| Add a "G0" to define the problem | Check what is unsolved before building | No reaction |
| Treat groups as open interest areas | Anyone joins several, proposes new ones | No argument recorded |

- **Today:** the organizer's framework, the Sprint 01 post and the Discord by working group use G1 to G7. The sheet, which the framework names as the only record of members and roles, uses 01 to 08 and holds members, leads and hours. (framework, 28.12; roles sheet; chat, 28.12)
- **28 and 29.12:** members pointed out that the departments in the sheet and the channels on the Discord do not match, for example Governance, Legal & Security and the G6 channel. A self-proposed lead for that department asked for the sub-divisions to be made clear, and asked Legal, Governance, Safety and Linguistics members to answer in a Discord thread by 30.12, 14:00 (time zone not said). <!-- AS376 Q244 T211 -->
- **Raised by:** a member (are these two structures or to be merged?).
- **Expected:** asked for the 4 January call; not answered.
- (framework, 28.12; roles sheet; chat, 28.12) <!-- Q143 P34 P78 P116 P124 P166 T85 -->

### 9. Legal form

**Question:** An association, a company (SRL), a university partnership or host, a consortium, or something else?

| Option | For (as said) | Against (as said) |
|---|---|---|
| Association | Among the options a member offered to analyse; on 29.12 a member suggested an NGO for talks with chip vendors | No argument recorded |
| Company (SRL) | Among the options a member offered to analyse; a company applying to EuroHPC carries the accountability for a grant | No argument recorded |
| University partnership or host institution | A realistic way to apply for compute before an entity exists | No host chosen |
| Consortium with institutes and companies | A mix of universities, institutes and private partners | No argument recorded |
| Stay an informal group (the organizer, in a message about the name: probably best, 29.12) | No argument recorded | Talks with chip vendors and HPC access calls are said to need an entity |

- **Why it matters (as said):** protection for contributors; EuroHPC needs a coordinating institution or an eligible company; an EU entity helps credibility. On 29.12 it was added that chip vendors would need a legal entity to talk to (a member) and that HPC access calls need an applying entity, with few strict criteria (a representative of ICI Bucharest).
- A member offered legal help, including analysing the options. Another member offered help on intellectual property.
- **Raised by:** several members.
- **Expected:** no date. An early plan says before the first money.
- (chat, 27 to 29.12; roles document, 27.12) <!-- P14 P61 P67 Q22 Q63 T12 T156 T162 PR11 P223 AS377 AS412 AS414 T224 -->

### 10. Licence and contributor agreement

**Question:** Which licence for code, data and models (they may differ), and how do contributors agree to it?

- **Licence options said:** fully open source; a permissive licence chosen after looking at the data (organizer's early plan); for hand-written data, CC BY 4.0 or CC0 with each author's consent, checked by a lawyer.
- **Contributor agreement:** a CLA (contributor licence agreement) was proposed. A member offered legal help, including drafting it and the data licence.
- **Said on 28.12 (evening):** a member of the interim technical committee said in the main group that the data and all technology should be licensed open source from the start, with every contribution recorded and attributed and IP compliant with law and ethics. State: proposed, no reaction.
- **29.12:** a member published an evaluation suite under Apache 2.0, and a member's funding draft proposes an Apache 2.0 model. The project's own licence is not set. (chat and document, 29.12) <!-- AS410 -->
- **Already written in the `Romanian-AI-Initiative` GitHub organisation (not voted by the community):** it states that a licence and a CLA are to be decided in the first sprint. (public GitHub page, checked 28.12)
- **Open concerns:** some existing Romanian models have non-commercial licences; some providers forbid training on their output; the licence of translated corpora is unchecked.
- **Raised by:** members, including a member of the interim technical committee.
- **Expected:** proposed for Sprint 01.

(chat, 27.12 and 28.12) <!-- Q21 Q180 P103 P163 P62 P64 AS184 AS320 A19 T80 T156 R155 P194 T171 -->

### 11. Compute and funding

**Question:** Where does compute come from, and who pays? **Nothing is confirmed.** All figures below are unverified.

| Route | For (as said) | Against (as said) |
|---|---|---|
| EuroHPC AI Factories, for example a fast lane said to give up to 50,000 free GPU hours to eligible AI companies | Free compute; on 29.12 a representative of ICI Bucharest, added to the group, said there are several HPC access calls (AI Factories and HPC), some possibly quicker | Needs an applying entity, an eligible company or institution; calls have deadlines; one member said nothing would be available before the third quarter of 2028 at best (what exactly was meant is unclear) |
| Romanian resources: university clusters, research institute hardware, the RO AI Factory | Use local resources first | Access and terms unclear; RO AI Factory large training said to start late 2027 |
| Offers from companies (several members mentioned hardware or services) | On the evening of 28.12: a member offered access to a GPU cluster for tests (size and type not confirmed); a member offered GPU brokerage and capital commercially. | Interest only; no allocation; a seller of compute should not choose the supplier alone |
| Rented cloud | No argument recorded | Cost |
| Private investors and capital | Less bureaucracy | No capital confirmed |
| Public money or a government position | An effort this large and costly may need state backing | Bureaucracy |
| EU and national research funding | Members offered help finding it | No argument recorded |
| B200 GPUs at the AIRi institute in Cluj, through an Orange lab (claims, 29.12: 4 servers of 8 B200, expansion planned by spring) | A member: most likely the group can benefit | No access terms or written offer seen |
| Programmes and other machines: an NVIDIA research grant or Inception, AWS and Azure start-up programmes, a university's H100s | A member offered help with the Inception application once things are set up | Eligibility not checked |
| GPU brokers: rental clusters or purchase; B300 servers (offers, 29.12) | Capacity on stated lead times | Commercial offers; nothing agreed |
| A dedicated test node rather than cloud bursts | Bursts spend credits on testing | No argument recorded |
| Contacts with a vendor of Chinese origin (proposed by members) | Existing partnerships can be used | Others raised EU-level concerns |
| A member's draft request to the Government and the Presidential Administration: 10 million EUR over 2 to 3 years | Tranches tied to measurable results | The name in the draft was objected to; nothing reported sent. Separately, in the governance and legal discussion, a member advised waiting before approaching the state and having a lead for government relations |

- **Raised by:** the organizer and many members.
- **29.12:** an admin opened a thread in the Discord's #g3-compute-si-infra to list GPUs available now; a member asked for GPUs (experimenting on one H100). No access is reported. <!-- Q247 T222 AS409 AS391 AS392 -->
- **Expected:** G3 (infrastructure and costs) and G7 (funding strategy) deliverables on 4 January. GPU access is on the proposed agenda.
- (chat, 27 to 29.12; roles sheet; roles document, 27.12; funding draft, 29.12) <!-- Q239 Q254 P233 AS398 AS414 Q2 Q10 Q69 P5 P4 P6 P59 P162 PR1 PR3 PR8 AS175 T22 T165 T166 T167 AS336 PR61 P191 -->

### 12. Data sources and rules

**Question:** Which data goes in, from where, and under which rules?

| Option | For (as said) | Against (as said) |
|---|---|---|
| Translate large English collections into Romanian | Fills a shortage of text | Errors in translation; costly; some terms forbid it; licence of sources unchecked |
| Curate Romanian web and institutional text | Real language and culture | Scarce; much lacks correct diacritics; little STEM or educational text online (a member's claim) |
| Hand-written conversation examples, starting with a small pilot | Missing most; open licence and review | Small models may need many more |
| A small, high-quality "identity" set (law codes, geography, history) | Gives the model its local identity (one member's claim) | No reaction |
| A crowdsourced native SFT corpus: each member writes about 100 user/assistant examples from their own field | A large native set across many fields (one member's estimate) | None said; a member asked first for a common format, quality criteria and a reproducible evaluation method |
| University course and book donations (a member offered to ask professors) | Romanian STEM and educational text, said to be scarce online | A book is about 0.5 Mb of text (unit as written) against terabytes needed; copyright; scans need OCR |

Said on the evening of 28.12, not checked: public corpora (FineWeb-2, FuLG) are enough for small models (one member) or not enough on their own (another); Neurograf converts cedilla letters but does not restore missing diacritics; one member's quick look suggests its data is mostly blog text, and legal texts deserve more weight than popular blogs. <!-- Q217 Q226 AS370 AS371 R186 -->

Asked on 28.12: is the pretraining data already there? Open. Up-to-date Romanian web crawl data was said to be needed. Contacting RACAI for structured data was proposed. On the evening of 28.12: contacting all existing Romanian groups about their data was proposed (no reaction); RoWordNet (RACAI) was shared; a contact at a university and the organisers of the national AI competition were offered as contacts.

- Proposed: every source carries a recorded licence, opt-outs are respected, and a dataset inventory with a public summary of training data is kept (an EU AI Act duty for general-purpose models, as members read it).
- **Proposed 29.12:** an open register of data sources for G2 and G6 (origin, licence, personal data, right of use, who checked), with the first 10 sources by 4 January; it asks for one data person and one legal person, and nobody signed up in the chat. A member reports a prototype toolkit that checks SFT datasets (v0.1.1). A member's strategy plan says a source without a clear licence is not used. (chat and document, 28 and 29.12) <!-- P218 Q233 T196 T214 R190 R201 -->
- **Raised by:** members and the organizer.
- **Expected:** the proposed agenda for 4 January; G2 and G6 deliverables that day.
- (chat, 27.12 and 28.12) <!-- P39 P62 P64 P65 P98 P100 P163 P184 PR18 PR20 PR28 PR37 AS328 T135 T169 P193 AS338 Q205 R169 T155 P195 P198 Q211 PR65 PR66 AS343 P197 R173 T176 T177 -->

### 13. Language of documents

**Question:** Romanian, English, or both?

| Option | For (as said) | Against (as said) |
|---|---|---|
| All documentation in both languages | No argument recorded | No argument recorded |
| Decisions and coordination in Romanian, technical documentation and APIs in English | No argument recorded | No argument recorded |
| English for important items | Members who do not read Romanian can follow | No argument recorded |

- **Today:** the main chat is mostly Romanian (the organizer said that is fine); a member pointed non-Romanian readers to translation tools. The `Romanian-AI-Initiative` GitHub organisation writes its public pages in English, as chosen by its creator; the community has not set a rule. (public GitHub page, checked 28.12) <!-- R155 -->
- **Raised by:** several members.
- **Expected:** no date.
- (chat, 27.12 and 28.12) <!-- P16 P26 P73 P138 P141 Q24 Q174 -->

### 14. Pace and calendar

**Question:** How fast should this go, and which dates hold?

| Option | For (as said) | Against (as said) |
|---|---|---|
| Accelerated calendar: coordinators 29.12, tasks 30.12, gaps 31.12, first results 3.01, validation 4.01, review 1.03 (framework) | Turn energy into results; volunteers' time is limited | No reaction to the calendar itself; a member said the deliverables asked for 4 January came at short notice |
| A slower volunteer pace: talk first, organise afterwards | Volunteers can keep up | Not much time until 4 January, with New Year in between; better to get to deliverables soon, organising in parallel |
| Wait until the group stops growing before consolidating | Avoids over-planning | No argument recorded |
| Recurring calls (weekly in January, then a three-month calendar) | Easier for people to attend and follow along | No reaction |
| Start many proofs of concept now and sort them when the work starts (an admin) | Action keeps momentum and teaches what is worth doing | Time and compute can be lost without a shared direction |
| Agree an architecture in the team first (several members) | Resources, research directions and evaluations are not yet known | Waiting loses time |

- Another timing factor mentioned: a possible EuroHPC application deadline.
- An earlier January and February plan (team by 10.01, technical strategy by 20.01, resource inventory by 31.01, a 100M model in February) is outdated as a calendar. One point from it stays open: it fixes the architecture before the resources are known. It was suggested that each group first agrees what it is building.
- **29.12:** a member's strategy plan runs from 4 January to 1 March, with stop rules (18 January for people, 1 March for results); a member's roadmap sets out six stages with no dates. Neither is voted. (strategy plan, 28.12; technical roadmap, 29.12) <!-- P219 P239 P237 P238 -->
- **Raised by:** the organizer, the member who created the group, and others.
- **Expected:** no one has said where this is decided.
- (chat, 27.12 and 28.12; framework, 28.12) <!-- P17 P44 P49 P89 P142 P143 P152 P164 AS324 AS329 PR22 PR35 -->

### 15. Running the 4 January call

**Question:** Who chairs, who writes the minutes, and which decisions are on the agenda?

- A member proposed five decisions (direction, GPU access, roles, place of work, data), each with an owner and a deadline. Another proposed internal infrastructure, committee consolidation and coordinators.
- **29.12:** the recap names getting to know each other, vision, roles and next steps. A member's strategy plan lists four things to decide (vision and mission; evaluation and data before the model; a person and a substitute for each pillar; stop rules); a member's roadmap lists six preparation targets and six questions; another member proposed settling an organisation chart by then. None of these agendas is accepted. <!-- P219 T197 T204 P215 -->
- No name has been proposed for chair or minutes.
- **Raised by:** members.
- **Expected:** asked for the 4 January call; nobody has said when it is settled.
- (chat, 27 to 29.12; documents) <!-- P169 P181 Q101 Q102 T61 T147 -->

### 16. The name

**Question:** What is the project, and what are its models, called?

| Option | For (as said) | Against (as said) |
|---|---|---|
| RAI (Romanian AI Initiative), the group's name again since 29.12 | Short, simple, memorable | RAI is Italy's public broadcaster: a possible brand and trademark conflict; one remark: check with a lawyer |
| RoAI | Perhaps safer | No argument recorded |
| ARION, the group's name for about an hour on 29.12; also a thread on the Discord | No argument recorded | No argument recorded |
| Model names from Romanian history, for example Mircea, Vlad or Mihai | Recognised abroad (said of Vlad, through Dracula) | No argument recorded |
| DACIC AI, the name in a member's funding draft | No argument recorded | Sounds dated; patriotic names put some members off |

- **Criteria said:** neutral and not open to attack; original and unique; usable and easy to say abroad; or Romanian first, since the model is Romanian.
- A member offered to check trademark availability for 2 or 3 names. A member suggested collecting proposals with their reasons, voting and buying a domain; another suggested leaving branding for later.
- **State:** not settled; the organizer said it would be agreed on Discord.
- **Raised by:** the organizer and many members.
- **Expected:** no date.
- (chat, 28 and 29.12) <!-- Q232 PR79 AS408 P222 P234 P235 T212 T213 R200 -->
