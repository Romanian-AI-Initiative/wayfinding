# G3 Compute

> [!NOTE]
> Roles on this page are not an official appointment: self-determined, a proposal for further review, temporary, and to be clarified later based on contribution.

[All groups](README.md) · [Status](#status) · [Deliverables](#deliverables) · [Open questions](#open-questions) · [Options](#options-on-the-table) · [Resources](#resources) · [Where to talk](#where-to-talk) · **[How to help now](#how-to-help-now)**

G3 provides GPUs, storage and working environments and keeps track of costs (roles document, 27.12). <!-- P34 --> The roles sheet numbers its departments differently; its department 04 HPC & Distributed Training covers GPU clusters, distributed training and MLOps (roles sheet). Running the trainings themselves sits with [G1](g1-model.md).

**New here?** [How to help now](#how-to-help-now) · [Where to talk](#where-to-talk)

Draft, as of 29.12.2026, 19:54 Romania time. Everything here is provisional. RAI is in formation. Sources are in brackets. **No GPU allocation was confirmed in the sources** (chat, 27 to 29.12). <!-- AS5 AS19 -->

## Status

- **People:** sheet department 04 lists about 7 people; 1 allocation is marked "confirmed" in the draft sheet (self-claimed; nobody is appointed) (roles sheet, 29.12).
- **Coordinator:** no lead listed in the draft sheet. The 27.12 roles document proposed one, to be confirmed. No candidacy seen in the chat or the sheet up to 29.12, 19:54 (roles sheet, 29.12). <!-- T116 -->
- **Interim coordinators and leads:** the framework of 28.12 proposed choosing interim coordinators on 29.12, and none was chosen in the chat by then. An admin's recap says each development area and fundraising needs a Lead, to be voted on merit, and that own initiative often wins; on 29.12 an admin said no leads are confirmed yet. A later agenda proposal lists coordinators for 4 January (framework, 28.12; chat, 28 and 29.12). <!-- P147 T116 T124 P181 T147 P213 Q242 AS375 T193 -->
- **Who decides (proposed):** in the roles document, central coordination answers for allocating GPUs; G3 does the work; G1 and G7 are consulted (roles document, 27.12). State: proposed; the decision table as a whole is contested (chat, 27.12). <!-- R37 P158 -->
- **Roles in the sheet:** HPC and GPU engineer, MLOps and cloud engineer, distributed systems engineer, GPU resources coordinator; mostly marked "proposed", all self-claimed drafts (roles sheet, 29.12).
- **Open roles:** none in the sheet. It counts 1 needed place for every role, as a placeholder (roles sheet, 29.12).
- **Internal GPU list:** on 29.12 an admin started a thread in the Discord channel for G3 to list the GPU resources available now and who can contribute their own, until there are official partnerships (chat, 29.12). <!-- R207 T222 -->

## Deliverables

- By 4 January (Sprint 01): an inventory of the infrastructure and a cost estimate (chat, 28.12). <!-- T91 T6 -->

**Later**

- By 31 January: a table of resources confirmed in writing, and an application file for the EuroHPC AI Factories (roles document, 27.12). <!-- T134 AS287 AS288 -->

The 31 January deliverables come from the roles document of 27.12. That document's January-February plan is outdated as a calendar since the organizer's accelerated calendar of 28.12, which is itself an option with no reaction yet; see [decisions, item 14](../decisions.md#14-pace-and-calendar). <!-- P164 -->

## Open questions

Open or partly answered first.

- **Partly.** Who can give access to GPUs for experiments now? A member said on 29.12 that they experiment on a single H100, which is slow, and asked for anything better; no access was reported in the chat. <!-- Q247 T221 AS409 PR83 -->
- **Partly.** What must the project do to be eligible for EuroHPC grants? A representative of the HPC institute ICI Bucharest said an entity must apply, with not many strict criteria, and that they intend to send information (chat, 29.12). <!-- Q254 AS414 T229 -->
- **Open.** What system and how many accelerators can the project use? (chat, 27.12) <!-- Q64 -->
- **Open.** How much compute is needed? Hundreds of GPUs, said one member; not that much, said another (chat, 28.12). <!-- AS357 -->
- **Open.** Should there be at least one dedicated node for tests, besides bursts of training compute? A member said again on 29.12 that there should be a test node, since allocating cloud burst compute for this uses up credits (chat, 27 and 29.12). <!-- Q130 T75 AS211 -->
- **Open.** How was access to the national lab's machines (ELI-NP / IFIN-HH) obtained, was it free, and is it a route for RAI? (chat, 27.12) <!-- Q86 Q91 -->
- **Open.** Neurograf's compute figures: for which model size is the training speed, and do the totals cover all models and tests? (chat, 27.12) <!-- Q92 Q93 Q95 T59 -->
- **Open.** Will someone ask a university (UTCN) coordinator about compute at AIRi@UTCN? Offered, no result yet (chat, 27.12). <!-- Q83 T36 -->
- **Partly.** What hardware will be used and how much is there now? Candidates listed, no total (chat, 27.12). <!-- Q40 Q71 -->
- **Partly.** Who can provide compute? Some firms declare interest or future capacity; nothing allocated (chat, 27.12). <!-- Q10 -->
- **Partly.** Which institution would apply to EuroHPC? A partner university is suggested until there is a legal entity; none chosen (chat, 27.12). On 29.12 an HPC institute representative said an entity has to apply (chat). <!-- Q63 R11 -->
- Answered, as members' claims: possible sources are member firms, data centres, EuroHPC, RO AI Factory and a university cluster (chat, 27.12). <!-- Q2 Q4 Q6 Q17 Q41 Q60 Q61 Q62 Q80 -->
- Answered, as claims: Neurograf's first tested 6B models took about 5,700 H100 hours; unverified (chat, 27.12). <!-- Q84 Q85 -->
- A pipeline diagram of the project, shared on 28.12, lists two servers with 4 and 8 H100 GPUs, a project time of 3 months and about 10 ZettaFLOP of compute used. As stated, unverified (chat, 28.12). <!-- AS349 -->
- Answered, as claims: how many H100s? A member offered access to a GPU cluster for tests (size and type not confirmed) (chat, 28.12). <!-- Q204 AS336 -->

## Options on the table

**Where compute could come from** (none confirmed)

- **EuroHPC AI Factories.** State: to be applied for (roles sheet). For: free for eligible AI small firms and some research; one access mode offers up to 50,000 GPU hours. Against: needs an eligible applicant; one member expects nothing before Q3 2028 at best, unclear for which capacity (chat, 27.12). <!-- T22 AS24 AS52 AS139 AS124 T56 -->
  - On 29.12 a representative of ICI Bucharest, added to the group to help with EuroHPC grants, said ICI is involved in EuroCC3, BSC AI Factory and RO AI Factory, that there are several HPC access calls, some possibly faster, and that an entity must apply (chat). <!-- R216 R217 AS414 -->
- **RO AI Factory** (Romanian consortium). State: to be confirmed (roles sheet). For: national, and a partner university in it was named as a possible route. Against: large training only from the end of 2027 (chat, 27.12). <!-- AS21 AS22 AS30 R16 AS131 -->
- **AIRi@UTCN** (Cluj). State: to be confirmed (roles sheet). For: 32 B200 reported running, open to researchers, startups and small firms. Against: access terms not checked (chat, 27.12). <!-- AS175 AS176 AS71 AS84 -->
  - Claims of 29.12 (chat): the organizer said the project would have B200 GPUs at the AIRI institute, about 2.5 times better than H100; a member said Orange, an NVIDIA partner, has 4 servers of 8 B200 at AIRi in Cluj, plans 16 (by spring, they think), and that the group will most likely be able to benefit; another thought such a project is eligible. No offer from the institute and no access terms are in the chat. <!-- AS391 AS392 T207 -->
- **Politehnica Bucharest cluster.** State: a member offered to find out. For: usable through university ties. Against: low limits reported for students and research accounts (chat, 27.12). <!-- AS144 AS145 T57 -->
  - On 29.12 a member said Politehnica Bucharest has some H100s and may be interested in taking part (chat). <!-- R93 -->
- **ELI-NP (Măgurele).** State: no contact made. For: Neurograf trained there. Against: few good nodes reported (chat, 27.12). <!-- AS158 T60 -->
- **Members' companies with interest** listed in the sheet: own servers, data centres, GPU and MLOps help, and a member's commercial GPU offer. State: interest expressed for three, future availability for one; no confirmed capacity filled in (roles sheet). <!-- T5 T8 T16 AS2 AS16 AS26 AS44 AS137 AS53 -->
- **Offers and mentions on the evening of 28.12:** a member offered access to a GPU cluster for tests (size and type not confirmed); a member offered GPU brokerage and capital commercially. State: offers; none is confirmed in writing (chat, 28.12). <!-- T165 T166 T167 Q204 AS336 -->
- **Offers of 29.12** (chat): a member offered GPU brokerage (rented clusters from a few hundred to about 2,000 GPUs, online in an estimated 12 to 20 weeks, and H100 or B300 servers to buy), with nothing in smaller sizes to rent at the moment; another said they have a B300 server available in Europe, and that the direction and whether firms or institutions will fund a pilot need to be known first. State: offers; none taken up in the chat. <!-- AS403 AS404 R203 R205 T218 -->
- **A route through China** (chat, 29.12): a member said they had sent a proposal for GPU access to China through the Romania-China Chamber of Commerce, with follow-ups from January; another offered to ask Huawei. Others raised EU-level concerns, one saying such consortia are fine for open projects only. State: not settled. <!-- AS411 P248 Q251 PR82 T225 T228 -->
- **Vendor programmes** (Google for Startups, NVIDIA Inception; on 29.12 also an NVIDIA research grant and AWS and Azure start-up programmes). State: proposed; on 29.12 a member said they can help with the Inception application once things are set up. Against: eligibility not checked (chat, 27 and 29.12). <!-- T48 AS115 R78 R79 Q250 T223 R209 R210 -->

**How to decide**

- **Romanian resources first.** State: no reaction to the proposal; contested as a fact whether Romania has enough (chat, 27.12). <!-- P59 AS116 AS159 AS161 -->
- **Inventory first, then model size, then tasks.** State: supported (chat, 27.12). <!-- P6 P25 AS45 T17 Q27 -->
- **Compute first, or foundations first.** For compute first: from zero, compute decides what is possible. For foundations first: GPUs can be funded; data and method are harder. State: contested (chat, 27.12). <!-- P69 AS146 AS160 AS203 AS93 AS141 -->
- **No training plan without written confirmation** of GPU type, hours, period and cost. State: in the roles document, no reaction (roles document, 27.12). A member's strategy plan (a proposal) states the same for GPU type, hours, period and cost (strategy plan, 28.12). <!-- P161 AS281 AS381 P219 -->
- **A partner who also sells compute** gives information but does not alone choose the supplier. State: in the roles document, no reaction (roles document, 27.12). <!-- P162 AS280 T139 -->
- **Who answers for the GPU allocation:** the applying firm and lead investigator, or central coordination. State: the roles document gives it to central coordination; a member proposed the applying firm and lead investigator instead, since they answer to EuroHPC; no reaction to that (chat, 27.12). <!-- P91 AS196 -->

**Costs** (all estimates, unchecked)

- The organizer's planning images (27.12): 100M under 1 H100 hour, 1B about 125, 3B about 1,875, 10B about 41,667 (83,000 to 167,000 EUR of GPU time) (chat, 27.12). <!-- AS302 AS303 AS308 -->
- The same plan budgets 450,000 EUR for a full Romanian 10B, including data and a paid team; funding is a G7 topic (chat, 27.12). <!-- AS309 AS310 -->
- A member puts a dense 3B at about 5 ZettaFLOP (chat, 28.12). <!-- AS359 -->
- A member's funding draft puts compute for a 30 to 70B model at 2 to 3 million EUR, less with EuroHPC access; indicative figures (document posted in the chat, 29.12). <!-- AS395 R197 -->
- A member puts training an 8B from zero in the cloud at about 200,000 (currency not said) (chat, 27.12). <!-- AS154 -->
- The plan's ranges for reaching a 10B model: fine-tuning 1,000 to 10,000 EUR, continued pretraining 10,000 to 100,000 EUR, from zero 150,000 to over 3 million EUR (chat, 27.12). <!-- AS305 -->

## Assumptions to check

- GPU access will come; only who has it is open. Contested: nothing is allocated, and Romania is said to have too few GPUs (chat, 27.12). <!-- AS5 -->
- EuroHPC free hours are reachable through a firm or host university. No applicant or eligibility confirmed (chat, 27.12). <!-- AS52 AS117 -->
- The organizer's planning images assume an H100 sustains 400 TFLOPS in training, at 2 to 4 EUR per GPU hour (chat, 27.12). <!-- AS306 AS307 -->
- Neurograf's figures are a sound basis for sizing. Contested: Neurograf's published figures were questioned in the chat as not adding up; on 28.12 its pipeline diagram restated them (131B tokens, about 10 ZettaFLOP); on 28.12 a member put the compute nearer 5 ZettaFLOP; not checked independently (chat, 27.12 and 28.12). <!-- AS162 AS163 AS164 AS165 AS170 AS268 AS136 R91 AS349 AS362 -->
- Compute access will be secured between January and April while training starts in February. Contested: nothing is allocated, and one member expects no EuroHPC capacity before Q3 2028 at best, unclear for which capacity (chat, 27.12). <!-- AS293 -->
- Training at scale needs at least 8 nodes (chat, 27.12). <!-- AS156 -->
- A new EuroHPC application comes with a deadline (chat, 28.12). <!-- AS324 -->

## Known problems

- Nobody knows what compute the group can actually use; on the evening of 28.12 a member summed it up as no data, compute or budget yet (chat, 28.12). <!-- PR1 AS356 -->
- Public compute programmes come late or need applications with deadlines; no call date or applicant named (chat, 28.12). <!-- PR8 -->
- The main Romanian reference figures for compute are questioned and unchecked (chat, 27.12). <!-- PR31 -->
- No legal entity, so no applicant for some public compute (chat, 28 and 29.12). <!-- PR11 -->
- A member who is already experimenting said on 29.12 they are using their own resources (chat). <!-- PR83 -->
- No sponsor or funding model yet (chat, 28.12); a member's draft funding pitch proposes one, not agreed (funding pitch, 29.12). <!-- PR3 R197 -->

## Resources

- EuroHPC access calls: https://www.eurohpc-ju.europa.eu/supercomputers/supercomputers-access-calls_en (chat, 27.12); fast lane: https://eurohpc-ju.europa.eu/fast-lane-access-ai-factories_en (agenda proposal document, 27.12). <!-- R19 -->
- RO AI Factory: https://ro-aifactory.eu/#about (chat, 27.12). <!-- R15 -->
- AIRi@UTCN; a member offered to make the introduction (chat, 27.12; no link shared). <!-- R9 R52 -->
- ELI-NP / IFIN-HH computing (chat, 27.12; no link shared). <!-- R31 -->
- Politehnica Bucharest SLURM cluster (chat, 27.12; no link shared). <!-- R93 -->
- ICI Bucharest, the HPC institute: https://ici.ro (chat, 29.12). <!-- R16 R216 -->
- Members' companies: see the GPU resources and partners tabs of the roles sheet, [link in the pinned message] (roles sheet). <!-- R20 R13 R4 R28 -->
- Neurograf's public paper (findable from https://huggingface.co/Neurograf), with compute figures to verify (chat, 27.12). <!-- R68 -->

## Skills in the roles

The sheet's skills tab marks GPU & HPC, distributed systems and MLOps as covered, and none of these roles has a free place (roles sheet).

- HPC and GPU clusters, SLURM (roles sheet).
- MLOps and cloud, automation (roles sheet).
- Distributed systems: backend, data pipelines, distributed computing (roles sheet).
- The organizer's planning images list an engineer who has done distributed training of a large model as a critical gap. Contested: members declared from-scratch and multi-node experience (chat, 27.12). <!-- AS301 -->
- Access to GPU capacity and relations with providers (roles sheet).

## Where to talk

- Discord by working group: https://discord.gg/kBUnDrbmE9, channel #g3 (`g3-compute-si-infrastructura`), with a thread for internal GPU resources (29.12). For the whole community, by working group, as its creator said; pinned in the main group. State: in use; not chosen by a group vote. An admin's recap names it for targeted communication, and the main group has been admins-only since 29.12, with other discussion pointed to Discord. (chat, 28 and 29.12) <!-- R153 R207 T192 T231 -->
- The shared sheet has a GPU resources tab for offers, [link in the pinned message] (roles sheet). <!-- R58 -->
- How to join a group at all: [index](README.md).

## How to help now

- An admin asked members to list the GPU resources they can contribute in the G3 thread on the Discord (chat, 29.12). <!-- T222 -->
- Record compute options and needs in the shared sheet's GPU resources tab, [link in the pinned message] (chat, 27.12). <!-- T6 T49 -->
- Firms interested in EuroHPC Fast Lane check their eligibility before 4 January (agenda proposal document, 27.12). <!-- T22 -->
- Help with G3's first deliverable: an inventory of the infrastructure and a cost estimate, by 4 January (chat, 28.12). <!-- T91 -->
