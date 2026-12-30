# G5 Platform, security, applications

> [!NOTE]
> Roles on this page are not an official appointment: self-determined, a proposal for further review, temporary, and to be clarified later based on contribution.

[All groups](README.md) · [Status](#status) · [Deliverables](#deliverables) · [Open questions](#open-questions) · [Options](#options-on-the-table) · [Resources](#resources) · [Where to talk](#where-to-talk) · **[How to help now](#how-to-help-now)**

This group looks after the shared tools (GitHub, access), security, and the first demos and applications. In the framework it is **G5**.

**Numbering note:** the roles sheet has no department with the same shape as G5. G5 maps mostly to department **06 Inference & AI Applications**, plus the security role in **07 Governance, Legal & Security**. They don't match: no role or department in the sheet names GitHub or repository access, and 06 also holds work such as Physical AI and inference that the framework's G5 does not name. In one chat question, department 06 was called "G6"; in the framework, G6 is a different group (language, licences, AI Act).

**New here?** [How to help now](#how-to-help-now) · [Where to talk](#where-to-talk)

Draft, as of 29.12.2026, 19:54 Romania time, with a few later items dated where they appear. Everything here is provisional. RAI is in formation. Sources are in brackets.

## Status

- **People:** department 06 lists about 15 people, none marked "confirmed" in the draft sheet (roles sheet, 29.12). <!-- departamente tsv 06 -->
- **Coordinator:** A candidacy announced (for department 06, and for the demonstrator), nobody appointed; the draft sheet lists it as the department's self-proposed lead (roles sheet, 29.12; chat, 28.12) <!-- alocari tsv; Q152 T93 AS352 -->
- **Proposed coordinator:** the roles document of 27.12 also proposed a G5 coordinator. A draft proposal; nobody is appointed. (roles document, 27.12) <!-- P34 -->
- **Interim coordinators and leads:** the framework of 28.12 proposed choosing interim coordinators on 29.12, and none was chosen in the chat by then. An admin's recap says each development area and fundraising needs a Lead, to be voted on merit, and that own initiative often wins; on 29.12 an admin said no leads are confirmed yet. A later agenda proposal lists coordinators for 4 January (framework, 28.12; chat, 28 and 29.12). <!-- P147 T116 T124 P181 T147 P213 Q242 AS375 T193 -->
- **Roles open:** inference engineer; security specialist. Other roles have at least one name, mostly still "proposed" (all self-claimed drafts). "Seats needed" is 1 everywhere as a placeholder. (roles sheet, 29.12) <!-- roluri tsv; ghid tsv -->
- **Who decides (proposed):** in the roles document, G5 answers for and carries out decisions on access, security and repositories. State: proposed; its decision table as a whole is contested. (roles document, 27.12) <!-- R37 P158 AS192 -->
- **Work a member reported (29.12):** a local, model-independent environment for inference, testing and evaluation, which they said they have been building and intend to open to the community after an audit; their roadmap says real inference and model performance are not yet validated. Claim, not checked by us (chat and document, 29.12). <!-- R129 AS388 T203 -->
- **A prototype in the organisation (30.12):** [`rai-inference-lab`](https://github.com/Romanian-AI-Initiative/rai-inference-lab), posted in the G5 forum as a G5 prototype, in the thread that presented the prototype on 29.12: a local-first Romanian AI inference interface (MIT); integrating Rai-150M-Base is not done yet (Discord, 29 and 30.12; public GitHub page, checked 30.12).
- **Project board (30.12):** a backlog of 7 items for the 4 January demo, posted in the G5 forum, unconfirmed and unassigned when posted; it is not public and is for organisation members (Discord, 30.12).

## Deliverables

**Sprint 01, by Monday 4 January 2027**

- Software infrastructure and a first demonstrator. State: set by the organizer, 28.12 (not voted). (chat, 28.12) <!-- P122 Q148 T93 AS242 -->
- In a member's technical roadmap (a discussion document, not public): model development in parallel with evaluation and use (inference, benchmarks, integration, applications), and teams linked by what they deliver. (chat, 29.12) <!-- P227 P239 T204 R202 -->
- Demonstrator, as proposed by a member: a web interface, connections to existing models, the same question answered side by side, results saved for the evaluation group (G4), technical docs. A member offered to coordinate it. State: in the sprint plan; details and coordination not confirmed by the group. (chat, 28.12) <!-- P117 Q152 AS245 -->
- A first chat-app prototype by 4 January, planned by a member, who said any direction stays a proposal until it is discussed together. State: planned; who owns it is not settled. (chat, 28.12) <!-- T152 Q194 -->

**Later**

- By 15 January: GitHub working. State: outdated as a calendar (the organizer's accelerated calendar of 28.12 replaced the roles document's January-February plan). (roles document, 27.12; chat, 28.12) <!-- AS285 P164 -->
- By 31 January: a GitHub organisation, access rules, automated checks, and one pilot application proposed. State: proposed. (roles document, 27.12) <!-- AS288 T104 -->

These dates come from the roles document of 27.12. Its January-February plan, including GitHub working by 15 January, is outdated as a calendar since the organizer's accelerated calendar of 28.12; that calendar sets no date for the 31 January deliverables. See [decisions, item 14](../decisions.md#14-pace-and-calendar). <!-- P164 AS288 -->

## Open questions

Open or partly answered first.

- **Open.** Should evaluation, verification and monitoring be built in from the start of development, for regulated industries, as a direction? (chat, 28.12) <!-- Q183 -->
- **Open.** Can locally run models help with moderation and technical questions? (chat, 28.12) <!-- Q221 -->
- **Open.** Have security tasks been chosen for G5, and where can they be seen or proposed? No reply in the chat. (chat, 29.12) <!-- Q235 -->
- **Partly.** Does the project need an internal tool for managing members (who is who, in which team)? An admin said no leads are confirmed yet and not everyone is on Discord, so setting up a member tool is not a priority for now. See [Internal tools and documentation](#internal-tools-and-documentation). (chat, 29.12) <!-- Q230 -->
- **Partly.** Does the chat app, including model integration, belong to department 06, or does another team own it? One reply welcomed the work; ownership was not settled. (chat, 28.12) <!-- Q194 -->
- **Partly.** Should work start in one of the spaces already set up? The question did not make clear which. A member answered that nothing is decided and everything is still a proposal, with the 4 January call meant to bring clarity. (chat, 28.12) <!-- Q192 Q193 -->
- **Partly.** Who creates and runs each group's channels? The Discord by working group now has a channel per group. Its creator said they have taken on Discord (self-claimed, not an appointment). For G5, the demonstrator's proposer said on the morning of 28.12, before that Discord existed, that they would organise the G5 channel. For the other groups, who runs each channel is not named. (chat, 28.12) <!-- Q153 Q154 T98 T100 P127 T147 -->
- **Partly.** Should a member's own repository (collected discussion and open decisions) move under an organisation? On 28.12 its owner said they would move it under an organisation later. (chat, 28.12) <!-- Q160 T103 P129 R116 T142 -->
- **Partly.** Which language for documents? See options below. (chat, 28.12) <!-- Q174 T110 -->
- **Partly.** Should committee discussions be visible to everyone? (chat, 28.12) <!-- Q187 -->
- Answered: where are the G5, infrastructure and apps groups? The organizer pointed to the Discord by working group (chat, 28.12). <!-- Q214 -->
- Answered: which is the main Discord channel? A member named the general channel of the Discord by working group (chat, 28.12). <!-- Q223 -->
- Answered: can the demonstrator be independent of the model? Yes, per the replies: an open multilingual model or an existing Romanian one can be the reference. (chat, 28.12) <!-- Q145 -->
- Answered: is the community bot run locally? Yes, per the member who connected it. (chat, 28.12) <!-- Q198 -->
- **Answered.** Who sets up the Hugging Face space? A member took it on and said access would follow; a diagram posted on 28.12 showed a Hugging Face organisation. On 29.12 a member posted a [tokenizer demo Space](https://huggingface.co/spaces/rai-llm/rai-tokenizer-demo) under `rai-llm` in the main group; whether that becomes the community's space is not settled ([where](../where.md#a-space-for-the-group)) (chat, 28 and 29.12). <!-- Q184 T142 R191 -->

## Options on the table

### Where to work together

- Working spaces open to all from the start, with no closed parallel groups. State: supported. (chat, 28.12) <!-- P134 -->
- **A Discord open to all as the working place (proposal).** State: backed by the organizer; still on the 4 January agenda. For: channels per group, voice, free plan. Against: one more app. (chat, 28.12) <!-- P52 P126 T112 T119 Q155 AS248 AS111 -->
- **Alternatives raised:** WhatsApp groups (for: everyone is there; against: no threads, messages get lost), Slack (for: tracks tasks, free to start; against: history limits on the free plan), Zulip, Mattermost or Matrix (little or no discussion). State: mostly overtaken by a Discord open to all. On 29.12 members proposed WhatsApp groups per G or per department, and an admin answered that the Discord serves that. (chat, 27 to 29.12) <!-- P48 P50 P51 P53 T44 Q56 Q156 Q173 AS109 AS110 AS112 AS247 AS256 P241 P243 T216 -->
- **Main WhatsApp group admins-only.** State: done by an admin on 29.12 at 18:10; the stated reason: after the day's feedback, post there only what concerns the whole community, with other discussion on Discord, organised and easy to follow. (chat, 29.12) <!-- P244 T231 Q255 -->
- **An operating model:** code, documents and proposals only on GitHub and Discord, WhatsApp for announcements, one lead per area and short alignment calls. State: proposed by a member; the WhatsApp part is in practice since 29.12, leads and calls are open. (chat, 29.12) <!-- P236 T215 -->
- **Tidy the Discord channel structure,** which a member said looks bloated. State: an admin asked for concrete points and examples. (chat, 29.12) <!-- P249 T234 -->
- **A channel everyone can read but only the committee writes in.** (chat, 28.12) <!-- P179 -->
- **One Discord with all members**, not servers per group. State: asked by a member; a member agreed (chat, 28.12). <!-- P187 -->
- A member: parallel efforts are normal without central control; competing efforts can be compared and the strongest kept. State: contested (others: one core effort). (chat, 28.12) <!-- AS322 -->

### Ways of working on GitHub

- [`Romanian-AI-Initiative`](https://github.com/Romanian-AI-Initiative): created 28.12, 13:39 and announced 28.12, 14:41 (Romania time). Described by its creator as RAI's organisation (initiative in formation), a collaborative space open to all: add yourself, then create repositories. Public description: Romanian AI Initiative, in formation. It holds a [`contributors`](https://github.com/Romanian-AI-Initiative/contributors) repository (one file per person, added by pull request). State: in use; not chosen by a group vote. An admin's recap names it for all of the project's code, documentation and repositories, and the organizer reposted that point twice. By 30.12 it had 6 public repositories ([where](../where.md#github-romanian-ai-initiative)). (chat, 28 and 29.12; public GitHub page, checked 30.12) <!-- T120 T141 R154 R155 P176 P214 -->
- Keep technical proposals, discussions and decisions public on GitHub. State: supported. (committee document; chat, 27.12) <!-- P77 AS270 -->
- A merge needs an independent review; refusals are explained in public. State: supported. (chat, 27.12) <!-- P81 -->
- A transparent register of decisions. State: proposed by the organizer and supported; nobody has started it yet. (chat, 28.12) <!-- P153 T121 -->
- Use issues and projects for tasks and progress. State: supported. The organizer's framework asks for a single GitHub organisation (it calls it 'official'). (chat, 28.12) <!-- P128 -->
- Agree responsibilities and acceptance criteria for each deliverable. State: no reaction. (chat, 28.12) <!-- P125 -->
- 1 or 2 people look after internal infrastructure (Discord, GitHub, Hugging Face). State: proposed for 4 January. (chat, 28.12) <!-- P181 T147 -->
- Already in use in the `contributors` repository of `Romanian-AI-Initiative`: a pull request that changes only your own file merges itself; other changes get a review; an `AGENTS.md` file gives coding agents the context. Written by its creator, not voted. (GitHub, 28.12) <!-- A18 R155 -->
- Open as many repositories and proofs of concept as you like, to be sorted when work starts. State: said by an admin; contested by members who want an agreed architecture first. (chat, 29.12) <!-- P237 T206 Q241 -->
- A minimum for every technical contribution: an owner, documented decisions, steps to reproduce, verifiable tests, risks and limits, review before merging. State: in a member's technical roadmap, no reaction. (chat, 29.12) <!-- P240 R202 -->
- Three interim maintainers with merge rights. State: outdated (a self-formed interim committee list, not elected, came instead). (chat, 27.12) <!-- P79 T65 -->

### Internal tools and documentation

- An internal tool or organisation chart of members (who is who, in which team), built from the roles sheet and settled on 4 January. State: proposed; an admin said no leads are confirmed yet and not everyone is on Discord, so setting up a member tool is not a priority for now. (chat, 29.12) <!-- P215 T194 Q230 -->
- A member offered their own task-management application (not open source) for departments, leads and tasks. State: not taken up. (chat, 29.12) <!-- P216 T195 Q234 -->
- Build such a tool from zero, open source, with modules anyone can add. State: proposed, no reaction. (chat, 29.12) <!-- P217 -->
- Keep a public and an internal part of the project's material, both searchable by AI agents. State: proposed, no reaction. (chat, 29.12) <!-- P224 -->

### Demo and applications

- A member said on 29.12 they have been building such a local environment (see [Status](#status)); it is not yet open. (chat, 29.12) <!-- R129 T203 -->
- A model-independent test app with real Romanian scenarios. State: supported. For: shows how a model behaves and where to improve; needs no model of our own yet. Against: nothing said. (chat, 28.12) <!-- P117 AS238 AS239 -->
- Aim at a real, useful use case. State: supported; none chosen. (chat, 27.12) <!-- P15 AS37 -->
- Ideas for what to build: speech-to-text that also understands context; traceable, auditable answers for regulated fields; a brainstorm on what works badly in the country (bureaucracy, audits, health). State: ideas, little or no reaction. (chat, 28.12) <!-- Q181 AS319 P172 P185 -->

### Community helper bot

- A member connected a bot running Mistral 5 Flash on local hardware to Discord, available to all. State: running, per that member. (chat, 28.12) <!-- T158 R165 Q198 -->
- Moving new-arrival messages to another channel on the Discord by working group was asked for. State: in progress. (chat, 28.12) <!-- T187 -->

### Documentation language

- Romanian for coordination and decisions, English for technical docs and APIs. State: contested. (chat, 28.12) <!-- P138 -->
- Everything bilingual. State: no reaction. (chat, 28.12) <!-- P141 AS259 -->
- The `contributors` repository is in English. (GitHub, 28.12) <!-- A13 -->

## Assumptions to check

Members' claims or guesses, not checked by us.

- A simple demonstrator will show where a model needs to improve. State: supported. (chat, 28.12) <!-- AS238 -->
- The demonstrator needs no model of our own to start. State: supported. (chat, 28.12) <!-- AS239 -->
- A working first version can be ready by 4 January. State: unchallenged target. (chat, 28.12) <!-- AS245 -->
- Speech-to-text alone is a small market, since open models already know Romanian. State: unchallenged. (chat, 28.12) <!-- AS319 -->
- Duplicated spaces will sort themselves out. State: contested. (chat, 28.12) <!-- AS322 -->
- The security and inference roles are still uncovered. State: contested: the organizer's dashboard says unfilled, the compiled member list says covered. (organizer's dashboard, 28.12; member list, 27.12) <!-- AS314 -->

## Known problems

- Parallel spaces split the work (extra repositories). State: recurring. (chat, 27 to 28.12) <!-- PR26 P131 -->
- A member joked that the number of organisations and spaces keeps growing. State: recurring. (chat, 28.12) <!-- PR56 -->
- No single home for links and documents, so they get asked for again. State: recurring. (chat, 27 to 28.12) <!-- PR15 -->
- WhatsApp does not fit the work, and many tools were proposed in its place. State: being addressed (a Discord open to all; the main group admins-only since 29.12). (chat, 27 to 29.12) <!-- PR25 T231 -->
- Not everyone is on Discord: about 95 of about 300, by the organizer's count. (chat, 29.12) <!-- AS387 -->
- The Discord server reads as bloated to one member, and as complex or noisy to another, who added that one gets used to it in a day or two; a third said it is light. State: raised. (chat, 29.12) <!-- PR75 -->
- No agreed use case for what the model should do. State: recurring. (chat, 27 to 28.12) <!-- PR12 T123 -->

## Resources

Descriptions are as given; most links not checked by us.

- [`Romanian-AI-Initiative` on GitHub](https://github.com/Romanian-AI-Initiative) and its [`contributors`](https://github.com/Romanian-AI-Initiative/contributors) repository (chat, 28.12) <!-- R154 R155 -->
- A Hugging Face space for the group: offered by a member; [not settled](../where.md#a-space-for-the-group) (chat, 28.12). On 29.12 a member posted a [tokenizer demo Space](https://huggingface.co/spaces/rai-llm/rai-tokenizer-demo) under `rai-llm` (chat). <!-- R55 T142 R191 -->
- [Neurograf on Hugging Face](https://huggingface.co/Neurograf): existing Romanian models, a possible demo baseline (chat, 27 to 28.12) <!-- R29 R156 -->
- [OpenLLM-Ro evaluation harness](https://github.com/OpenLLM-Ro/lm-evaluation-harness): the Romanian community's existing evaluation harness (chat, 28.12) <!-- R133 -->
- [Mistral 5 Flash](https://docs.mistral.ai/models/mistral-5-flash): the open model behind the community bot (chat, 28.12) <!-- R165 -->

## Skills wanted

From the roles sheet:

- AI applications engineer: apps, agents, integration.
- Inference engineer: making models run fast and serving them (**open**).
- Security specialist: cybersecurity, protecting data and models (**open**).
- Product strategist: use cases and specialisation.
- Physical AI and robotics engineer.
- Fine-tuning engineer (listed under department 06).
- From the organizer's proposed role types: maintainers (who integrate contributions in GitHub) and reviewers (who check contributions). (chat, 28.12) <!-- P149 -->

Offered in the chat: self-hosting and security experience (chat, 28.12); cloud and GPU infrastructure, inference optimisation, training pipelines and AI security, with help on G5 (chat, 29.12). <!-- T164 T227 -->

## Where to talk

- Discord by working group: https://discord.gg/kBUnDrbmE9, channel `#g5` (`g5-platforma-securitate-aplicatii`). Announced 28.12; for the whole community, by working group, as its creator said; pinned in the main group. State: in use; not chosen by a group vote. An admin's recap names it for targeted communication, and the main group has been admins-only since 29.12, with other discussion pointed to Discord. (chat, 28 and 29.12) <!-- R153 T192 T231 -->
- GitHub: [`Romanian-AI-Initiative`](https://github.com/Romanian-AI-Initiative).
- WhatsApp group (admins-only since 29.12): [link in the pinned message]. Roles sheet: [link in the pinned message].
- First community call: Monday 4 January 2027, 19:00 to 21:00 Romania time (18:00 to 20:00 CET). Sign-up: [link in the pinned message].
- How to join a group at all: [index](README.md).

(chat, 27 to 29.12) <!-- R1 R58 R77 R153 R113 P174 -->

## How to help now

For Sprint 01 the organizer encouraged each member to take at least one concrete task, by expertise and availability (chat, 28.12). <!-- P122 Q148 --> The demonstrator's proposer asked to work with G4 on evaluation and with G1/G2 on future models and data sets (chat, 28.12). <!-- P117 Q152 -->

The organizer's posts of 30.12: write "vreau sa ajut" (I want to help) in the department on Discord, after which, the post says, a lead (self-proposed) gives a small task of 1 to 2 hours; and, in a first contribution challenge until 4 January (things under an hour), open to anyone: try [Rai-150M-Base in the browser](https://huggingface.co/spaces/rai-llm/rai-chat) and post an example where it errs, or post an idea, a bug or a question, then reply in the thread (Discord, 30.12).
