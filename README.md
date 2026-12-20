# kOA — Ecosystem Map

**A system of systems for turning distributed human knowledge, expertise and effort into collective capacity.**

> **Know → Choose → Act → Remember → Know better.**  
> *Connaître → Choisir → Agir → Se souvenir → Mieux connaître.*

This profile is the public atlas of the kOA initiative, not a personal portfolio and not a monolithic application. Its purpose is to help people find the right system, understand why it exists, follow the flows between systems and identify who owns each decision, state or artifact.

**Map revision: 16 December 2026.** The architecture baseline is the C0 final-system design (55 repository roles, 24 functional chains, 26 target boundaries). Separately, this atlas links **all 105 other public repositories observed under this account** at the time of revision (including those 55, excluding this profile). Public availability is not a membership, integration, readiness or production verdict.

## Explore the system

| Start with | What you will find |
|---|---|
| **[kOA Graph — interactive map](https://rejean-mccormick.github.io/kOA-Digital-Ecosystem-GitHub-Audit/#cartographie)** | Five focused pathways with systems, contracts, documents and dated evidence; French and English. |
| **[Application directory](https://rejean-mccormick.github.io/kOA-Digital-Ecosystem-GitHub-Audit/#apps)** · [Dated publications](https://rejean-mccormick.github.io/kOA-Digital-Ecosystem-GitHub-Audit/publications/) | Public engineering documentation and frozen observations. |
| **[C0 final-system architecture](https://github.com/Rejean-McCormick/kOA-Digital-Ecosystem/blob/main/docs/target/README.md)** · [55 owner roles](https://github.com/Rejean-McCormick/kOA-Digital-Ecosystem/blob/main/docs/target/PORTFOLIO.md) | The intended architecture, responsibilities and ownership boundaries. |
| **[24 functional chains](https://github.com/Rejean-McCormick/kOA-Digital-Ecosystem/blob/main/docs/target/functional-chains/README.md)** · [26 boundaries](https://github.com/Rejean-McCormick/kOA-Digital-Ecosystem/blob/main/docs/target/BOUNDARIES.md) | End-to-end journeys and owner-to-owner interfaces. |
| **[Repository inventory](https://github.com/Rejean-McCormick/kOA-Digital-Ecosystem/blob/main/docs/inventory/README.md)** · [Maturity and evidence](https://github.com/Rejean-McCormick/kOA-Digital-Ecosystem/blob/main/docs/status/current.md) | Registry and scoped evidence; distinct from this public directory. |
| **[initkoa.org](https://initkoa.org)** · [Konnaxion](https://konnaxion.com) · [UCKK](https://uckk.org) | Initiative, civic coordination and the Univers-Cité King Klown learning project. |
| **[Koali Scenario Mosaic](https://koaliscenariomosaic.netlify.app/en/uses/)** · [initkoa-docs](https://github.com/Rejean-McCormick/initkoa-docs) | Explanatory scenarios and documentation. |
| **[Reference corpus](reference-corpus/README.md)** | Earlier conceptual and narrative reading map (October 2026); use current owner documentation for technical details. |

## 1. The initiative: from understanding to collective action

```mermaid
flowchart TD
    KOA["kOA initiative<br/>Collective organizational capacity"]
    DIGITAL["Digital Ecosystem<br/>Knowledge, decisions, operations, memory"]
    UCKK["UCKK<br/>Learning, civic education, transmission"]
    FARMS["Kristal Farms<br/>Physical infrastructure research"]
    CULTURE["King Klown<br/>Narrative, culture, mobilisation"]
    RESEARCH["Independent research<br/>Institutions, science, art"]
    KOA --> DIGITAL
    KOA --> UCKK
    KOA --> FARMS
    KOA --> CULTURE
    KOA --> RESEARCH
    DIGITAL -.->|authorized learning resources| UCKK
    CULTURE -.->|transmission| UCKK
    DIGITAL -.->|infrastructure horizon| FARMS
```

The same loop can be read as **need → knowledge → choices → governed work → evidence → reusable memory**. Different systems serve different stages. A component that helps reason, display information or transport a request does not inherit the authority to decide, execute or publish it.

## 2. The digital ecosystem: ownership before integration

```mermaid
flowchart TD
    C0["C0 · architecture / coordination"]
    K["Knowledge<br/>Skope · Médiathèque · Kristal"]
    C["Civic decisions<br/>Konnaxion"]
    O["Operational work<br/>Orgo"]
    L["Learning<br/>Ekole · UCKK-facing tools"]
    P["Language and publishing<br/>SemantiK · Spek"]
    V["Read / human interaction<br/>Konstellation · Kompiler · Kor"]
    H["Platform & presentation<br/>Koali · Spaces"]
    T["Trust & contracts<br/>Konfid · Interaction Kernel · Daat"]
    D["Independent evidence<br/>Diagnostics · Doc Server · GitHub Audit"]
    C0 -.->|maps ownership| K
    C0 -.-> C
    C0 -.-> O
    K -->|authorized read views| V
    K -->|selected resources| L
    K -->|reviewed content| P
    C -->|decision request| O
    O -->|impact / receipt| C
    H -.->|admission and presentation| V
    T -.->|scoped contracts and policy| C
    T -.->|scoped contracts and policy| O
    D -.->|observes, does not govern| K
    D -.-> O
```

*Conceptual map of target responsibilities and selected adjacent applications, not a live deployment diagram. Arrows denote relationships to understand or qualify, not automatic integration.*

- **C0** coordinates architecture and evidence. It owns no product business state.
- **Konnaxion** owns civic decisions and accountability. **Orgo** owns operational Cases, Tasks and terminal effects.
- **Kristal Framework** defines canonical semantic identity and epistemic rules. Source custody, lexical mapping, authoring, independent qualification, authorized publication, activation and presentation are distinct owner-governed transitions.
- **Interaction Kernel** is the internal opt-in typed contract boundary, not a central data owner. **Daat** is for explicitly adopted external interoperability. C0 records no active Daat connection as of 12 December 2026.
- **Konfid** supports scoped authorization; each product enforces its own effect-point policy. **Koali** governs the host/runtime lifecycle; **Koali Spaces** composes optional interfaces without taking over product state.
- **Language, diagnostics and read views** preserve their independent responsibilities. A rendered sentence, context pack, dashboard, successful test or accepted message is not itself canonical truth or authority to act.

## 3. Follow a journey

The public graph is the interactive entry point. Its source and dated releases are preserved in [kOA-Digital-Ecosystem-GitHub-Audit](https://github.com/Rejean-McCormick/kOA-Digital-Ecosystem-GitHub-Audit). The graph's knowledge route includes historical EncyKlopedia/Da’at relationships; the updated owner model below is the current orientation. A dated release records its own scope and must not be silently rewritten into a current runtime claim.

| Graph pathway | How to read it against the current architecture |
|---|---|
| **[Decision → Work → Return](https://rejean-mccormick.github.io/kOA-Digital-Ecosystem-GitHub-Audit/?parcours=decision#cartographie)** | Konnaxion finalizes a DecisionRecord; Orgo receives an authorized intent, owns work and returns an outcome; Konnaxion records accountability. |
| **[Sources → Kristal → Reading](https://rejean-mccormick.github.io/kOA-Digital-Ecosystem-GitHub-Audit/?parcours=knowledge#cartographie)** | Skope / integrated EncyK acquires candidates; Médiathèque preserves sources; reviewed mapping/authoring and owner-controlled Kristal release precede derived reading. |
| **[Knowledge → Publication](https://rejean-mccormick.github.io/kOA-Digital-Ecosystem-GitHub-Audit/?parcours=publication#cartographie)** | Approved knowledge is consumed through read views; SemantiK can realize meaning and Spek can compose editorial artifacts. Editorial approval and publication remain separate. |
| **[Koali → Ecosystem → UCKK](https://rejean-mccormick.github.io/kOA-Digital-Ecosystem-GitHub-Audit/?parcours=koali#cartographie)** | Host admission and presentation are distinct from the transfer of reviewed, rights-scoped learning resources to the institutional owner. |
| **[Ekole → Learning → Review](https://rejean-mccormick.github.io/kOA-Digital-Ecosystem-GitHub-Audit/?parcours=ekole#cartographie)** | Independent content powers the neutral learning engine; learning plans, simulations, assessments and real work retain separate authority. |

### Decision and operational accountability

```mermaid
flowchart LR
    A["Konnaxion<br/>Finalized decision"] -->|"IK: decision.execute"| B["Orgo<br/>Signal / Case / Task"]
    B --> C["Orgo<br/>Reconciled result"]
    C -->|"IK: impact.publish"| D["Konnaxion<br/>Accountability"]
    D -.->|review| A
```

The [C0 evidence map](https://github.com/Rejean-McCormick/kOA-Digital-Ecosystem/blob/main/docs/status/current.md) records a scoped local qualification for the two v1.0.0 decision-execution and impact-publication contracts. It does not establish whole-system production qualification. Worlds own their respective context/release definitions; Kor is a personal projection client, not a replacement for either domain.

### Knowledge and memory

```mermaid
flowchart TD
    S["Skope / integrated EncyK<br/>Reviewed research candidates"]
    M["Médiathèque<br/>Source custody"]
    A["diK / Kristalizer<br/>Reviewed lexical and mapping proposals"]
    F["Framework + Authoring Kit<br/>Canonical identity and local builds"]
    G["Independent qualification<br/>and owner authorization"]
    PUB["Optional immutable release<br/>kristal-public"]
    R["Read views<br/>Integration Pack"]
    X["Konstellation · Kompiler<br/>EncyKlopedia · learning consumers"]
    S --> M
    M -->|"where mapping is needed"| A
    M -->|"approved source reference"| F
    A --> F
    F --> G
    G --> PUB
    F -.->|"authorized local read view"| R
    PUB --> R
    R --> X
```

- **Framework v11** is the current identity-model draft: namespace-scoped KQ/KP/KA/KS, lexical dictionaries separate from canonical identity, external Q/P references in reviewed crosswalks. Earlier standards remain historical/versioned profiles.
- **Skope** now has a unified local research and EncyK code candidate. **EncyKlopedia** is the read-only multilingual encyclopedia in the current final-system model, rather than the acquisition authority.
- **Kristal-Manager** coordinates instance inventory; **Konstellation** explores concepts and approved knowledge/fleet views; **Kompiler** derives scoped context packs; **Arketype** provides design material. None becomes the canonical owner by reading or designing.
- **diK** supplies multilingual lexical bindings. **SemantiK Architect** plans faithful realization of supplied meaning; the **Runtime Orchestrator** coordinates eligible language runtime releases. Authoritative content, translations and grammatical runtime versions are not interchangeable.

### Learning and creation

```mermaid
flowchart TD
    CONTENT["Independent learning packs"] --> E["Ekole<br/>Neutral learning engine"]
    CONTEXT["Kontexte"] --> COMPOSE["Kompose"]
    COMPOSE --> AKOR["Akor<br/>Supervised missions"]
    AKOR -.->|separately authorized real work| ORGO["Orgo"]
    E -.-> INK["Inkuisite<br/>Assessment and feedback"]
    E -.-> U["UCKK<br/>Institutional learning"]
    VIS["Iconik · Karacter · Kolor<br/>Reviewed creative assets"] -.-> CONTENT
    U --> REVIEW["Learning review"]
    INK --> REVIEW
```

These are intended or proposed compositions; consult each owner for adopted interfaces and actual qualification. Learning traces, evidence of mastery, institutional decisions and real operational effects are separate.

## 4. C0 architecture — 55 registered repositories

The following families are a navigation grouping of all 55 roles in the [public C0 design metadata](https://github.com/Rejean-McCormick/kOA-Digital-Ecosystem/blob/main/docs/target/public-architecture.v1.json). The classification describes the target role, not a claim that all applications are deployed.

### Coordination, trust & platform

| Area | Responsibility | Repositories |
|---|---|---|
| System of systems | C0 architecture, inventory and cross-owner traceability | [kOA-Digital-Ecosystem](https://github.com/Rejean-McCormick/kOA-Digital-Ecosystem) |
| Platform & operator tools | Host policies, admission, release sets, lifecycle and developer/operator workflows | [kOA-Linux-Koali](https://github.com/Rejean-McCormick/kOA-Linux-Koali) · [Koali-Control-Panel](https://github.com/Rejean-McCormick/Koali-Control-Panel) |
| Presentation | Optional shared app surface, navigation and Space lifecycle | [Koali-Spaces](https://github.com/Rejean-McCormick/Koali-Spaces) |
| Interoperability & authorization | Internal typed exchanges; external mappings/adapters; scoped identity and policy decisions enforced by each owner | [Interaction-Kernel](https://github.com/Rejean-McCormick/Interaction-Kernel) · [Daat](https://github.com/Rejean-McCormick/Daat) · [Konfid](https://github.com/Rejean-McCormick/Konfid) |
| Agentic work | Bounded agent jobs, checkpoints and approved owner effects | [Konductor](https://github.com/Rejean-McCormick/Konductor) |

### Civic coordination & operational work

| Area | Responsibility | Repositories |
|---|---|---|
| Civic domain | Participation, deliberation, expertise, finalized decisions and accountability; independent civic Worlds | [Konnaxion](https://github.com/Rejean-McCormick/Konnaxion) · [Konnaxion-Worlds](https://github.com/Rejean-McCormick/Konnaxion-Worlds) |
| Operational domain | Signals, Workflows, Cases, Tasks, durable effects and reconciliation; independent operational Worlds | [Orgo](https://github.com/Rejean-McCormick/Orgo) · [Orgo-Worlds](https://github.com/Rejean-McCormick/Orgo-Worlds) |
| Governed lifecycle | Capsule deployment orchestration, admission and privileged handoff | [Konnaxion-Capsule-Manager](https://github.com/Rejean-McCormick/Konnaxion-Capsule-Manager) |

### Knowledge, sources & semantics

| Area | Responsibility | Repositories |
|---|---|---|
| Research & intake | Bounded discovery and noncanonical candidates through integrated EncyK; experimental semantic extraction | [Skope](https://github.com/Rejean-McCormick/Skope) · [SenTient](https://github.com/Rejean-McCormick/SenTient) |
| Source custody | Durable source records, snapshots and representations; independently governed library instances | [Mediatheque](https://github.com/Rejean-McCormick/Mediatheque) · [Mediatheque-blank](https://github.com/Rejean-McCormick/Mediatheque-blank) |
| Canonical semantics | Kristal identity and epistemic conformance; local authoring and candidate builds | [Kristal-Framework](https://github.com/Rejean-McCormick/Kristal-Framework) · [Kristal-Authoring-Kit](https://github.com/Rejean-McCormick/Kristal-Authoring-Kit) |
| Mapping & lexical preparation | Versioned lexical bindings and reviewed mapping/import proposals; non-normative design templates | [diK](https://github.com/Rejean-McCormick/diK) · [Kristalizer](https://github.com/Rejean-McCormick/Kristalizer) · [Arketype](https://github.com/Rejean-McCormick/Arketype) |
| Instance management & publication | Inventory and eligible synchronization; authorized immutable knowledge releases and separate packaging/publication tooling | [Kristal-Manager](https://github.com/Rejean-McCormick/Kristal-Manager) · [kristal-public](https://github.com/Rejean-McCormick/kristal-public) · [Konstellation-Publisher](https://github.com/Rejean-McCormick/Konstellation-Publisher) |
| Read & explore | Versioned consumer adapters; conceptual and fleet exploration, offline views, encyclopedia and context packs | [Kristal-Integration-Pack](https://github.com/Rejean-McCormick/Kristal-Integration-Pack) · [Konstellation](https://github.com/Rejean-McCormick/Konstellation) · [Konstellation-Light](https://github.com/Rejean-McCormick/Konstellation-Light) · [EncyKlopedia](https://github.com/Rejean-McCormick/EncyKlopedia) · [Kompiler](https://github.com/Rejean-McCormick/Kompiler) |
| Portability | Integrity-checked knowledge and artifact containers | [Kontainer](https://github.com/Rejean-McCormick/Kontainer) |

### Language, learning, creative work & public delivery

| Area | Responsibility | Repositories |
|---|---|---|
| Language engineering | Faithful semantic-to-language realization and versioned RuntimeSet qualification, promotion and rollback | [SemantiK-Architect](https://github.com/Rejean-McCormick/SemantiK-Architect) · [SemantiK_Runtime_Orchestrator](https://github.com/Rejean-McCormick/SemantiK_Runtime_Orchestrator) |
| Editorial production | Reviewed document composition and multilingual publication | [Spek](https://github.com/Rejean-McCormick/Spek) |
| Learning engine & content | Neutral Ekole engine with independent Québec and pastoral corpus packs | [Ekole](https://github.com/Rejean-McCormick/Ekole) · [Ekole-Quebec](https://github.com/Rejean-McCormick/Ekole-Quebec) · [Ekole-Pastorale](https://github.com/Rejean-McCormick/Ekole-Pastorale) |
| Learning design & simulation | Contextual situations, educational composition and supervised collaborative missions | [Kontexte](https://github.com/Rejean-McCormick/Kontexte) · [Kompose](https://github.com/Rejean-McCormick/Kompose) · [Akor](https://github.com/Rejean-McCormick/Akor) |
| Institutional learning | Independent media/learning assets and Moodle operations with local authorization | [UCKK-Assets](https://github.com/Rejean-McCormick/UCKK-Assets) · [UCKK-Ops-Console](https://github.com/Rejean-McCormick/UCKK-Ops-Console) |
| Creative assets | Visual asset studio, character design, palettes and educational artwork; rights and publication remain separately governed | [Iconik](https://github.com/Rejean-McCormick/Iconik) · [Karacter](https://github.com/Rejean-McCormick/Karacter) · [Kolor](https://github.com/Rejean-McCormick/Kolor) |
| Medical engineering | Clinical-reasoning engineering prototype with private overlays; no clinical validation or patient-care authorization | [Klinik](https://github.com/Rejean-McCormick/Klinik) |
| Public discovery | Initiative website, documentation portal and explanatory scenario explorer | [HomePage-initkoa.org](https://github.com/Rejean-McCormick/HomePage-initkoa.org) · [initkoa-docs](https://github.com/Rejean-McCormick/initkoa-docs) · [Koali-Scenario-Mosaic](https://github.com/Rejean-McCormick/Koali-Scenario-Mosaic) |

### Independent owner diagnostics

| Area | Responsibility | Repositories |
|---|---|---|
| Civic & operational | Separately scoped qualification of civic/capsule and operational workflows | [KonnaxionDiag](https://github.com/Rejean-McCormick/KonnaxionDiag) · [LevelUpDiag-Orgo](https://github.com/Rejean-McCormick/LevelUpDiag-Orgo) |
| Knowledge, platform & language | Independent semantic, platform and language-runtime verification | [KristalDiag](https://github.com/Rejean-McCormick/KristalDiag) · [LevelUpDiag-kOA-Linux](https://github.com/Rejean-McCormick/LevelUpDiag-kOA-Linux) · [LevelUpDiag_SemantiK-Architect](https://github.com/Rejean-McCormick/LevelUpDiag_SemantiK-Architect) |
| Legacy medical engineering | Independent verification of legacy MediKristal; not approval of Klinik or clinical use | [MediKristal-LevelUpDiag-](https://github.com/Rejean-McCormick/MediKristal-LevelUpDiag-) |


## 5. Companion tools: documentation, diagnostics and audit

These independently maintained tools observe and document the portfolio; they do not take ownership of the systems they inspect.

| Tool | Role |
|---|---|
| [kOA-Doc-Server](https://github.com/Rejean-McCormick/kOA-Doc-Server) | Local documentation, wiki navigation and controlled AI-readable export; read surface, not publication or qualification authority. |
| [kOADiag](https://github.com/Rejean-McCormick/kOADiag) | Cross-system diagnostic campaigns, static boundaries, typed contract checks and scoped evidence. |
| [kOA-Digital-Ecosystem-GitHub-Audit](https://github.com/Rejean-McCormick/kOA-Digital-Ecosystem-GitHub-Audit) | Independent observation, public-safe directory, graph and dated publications; no product authority. |

**Evidence lifecycle:** owner source and tests → scoped diagnostic observations → reviewed evidence → public-safe aggregate/documentary publication. Every observation is dated and tied to its scope. A snapshot is not a Git HEAD assertion, and a diagnostic PASS is not a deployment authorization.

## 6. Adjacent applications, specialized projects and the broader initiative

These are additional public repositories, independent initiatives, research collections or historical references. They are not silently added to the 55-role C0 architecture. Some are registered additional candidates in C0; others sit outside that design.

### Human-facing applications & extensions

| Area | Responsibility | Repositories |
|---|---|---|
| Personal interaction | Mobile projection of authorized Konnaxion and Orgo Worlds, with separate diagnostics | [Kor](https://github.com/Rejean-McCormick/Kor) · [KorDiag](https://github.com/Rejean-McCormick/KorDiag) |
| Forms | Declarative multilingual blueprints and local preview; independent diagnostic tool | [KeyFlow](https://github.com/Rejean-McCormick/KeyFlow) · [KeyFlow-Diag](https://github.com/Rejean-McCormick/KeyFlow-Diag) |
| Specialized collaborative work | Recursive research, engineering and innovation workbench; Keen Konnect remains the collaborative core | [Katalyse](https://github.com/Rejean-McCormick/Katalyse) |
| Assessment | Exam composition, attempts, grading and feedback; independent owner of assessment instruments and results | [Inkuisite](https://github.com/Rejean-McCormick/Inkuisite) |
| Vocal practice | Local-first singing, pitch/rhythm practice and repertoire prototype | [Khorus](https://github.com/Rejean-McCormick/Khorus) |
| School & family calendar | Standalone private printable calendar companion to Ekole | [Ekole-Kalendar](https://github.com/Rejean-McCormick/Ekole-Kalendar) |
| Immersive learning | Spatial exploration and educational world experiments | [Kin-City](https://github.com/Rejean-McCormick/Kin-City) |
| Visual design | Selected Facet design reference and shared UI implementation guidance, not universal adoption evidence | [kOA-UI_Design-Definition](https://github.com/Rejean-McCormick/kOA-UI_Design-Definition) |
| Institutional learning | Univers-Cité King Klown public learning and civic initiative; distinct from Ekole and Kristal | [UCKK](https://github.com/Rejean-McCormick/UCKK) |

### Knowledge extensions, reference collections & research tools

| Area | Responsibility | Repositories |
|---|---|---|
| Recursive navigation | Proposed multilevel maps and strategic acquisition; derived, not canonical | [LattiK](https://github.com/Rejean-McCormick/LattiK) |
| Portable reading | Knowledge-book distribution and consultation prototype | [BoKristal](https://github.com/Rejean-McCormick/BoKristal) |
| Knowledge collections & standards | Collection work, older v10 standard baseline and proposed thematic charter; use the Framework for current identity rules | [Kristal-Kollection](https://github.com/Rejean-McCormick/Kristal-Kollection) · [KristalV10](https://github.com/Rejean-McCormick/KristalV10) · [Kristal_Thematic_Charter](https://github.com/Rejean-McCormick/Kristal_Thematic_Charter) |
| Source corpus | Independent Catholic source acquisition staging and thematic indexing for a media-library instance | [Mediatheque-Catho](https://github.com/Rejean-McCormick/Mediatheque-Catho) |
| Medical-domain history | Independent predecessor/related medical engineering; Klinik has its own scope | [MediKristal](https://github.com/Rejean-McCormick/MediKristal) |
| Knowledge presentation | Wiki experiments and independent knowledge exploration | [Omni-Wiki](https://github.com/Rejean-McCormick/Omni-Wiki) |
| Language tools | GF resource engineering and audit; external grammatical resources are not semantic authority | [Grammatical-Framework-audit](https://github.com/Rejean-McCormick/Grammatical-Framework-audit) · [Grammatical-Framework-Albanian](https://github.com/Rejean-McCormick/Grammatical-Framework-Albanian) |
| Diagnostic tools | Independent diagnostic repositories, including the LevelUpDiag framework/adaptations; inspect each target configuration | [LevelUpDiag](https://github.com/Rejean-McCormick/LevelUpDiag) · [LevelUpDiag-Kristal](https://github.com/Rejean-McCormick/LevelUpDiag-Kristal) |

### Research, civic institutions & infrastructure

| Area | Responsibility | Repositories |
|---|---|---|
| Physical infrastructure | Energy, compute, fibre, useful heat and territorial resilience research | [Kristal-Farms](https://github.com/Rejean-McCormick/Kristal-Farms) |
| Institutional effectiveness | Québec collective-resource and institutional reform research; public-contract/subsidy accountability investigations | [Construire-Efficacite-Quebec](https://github.com/Rejean-McCormick/Construire-Efficacite-Quebec) · [public-contracts-subsidies-accountability](https://github.com/Rejean-McCormick/public-contracts-subsidies-accountability) |
| Civic systems & governance | Power and counterpower, voting research, peace/reconstruction framework | [Power-Dynamics](https://github.com/Rejean-McCormick/Power-Dynamics) · [VotingMachine](https://github.com/Rejean-McCormick/VotingMachine) · [Freeze-Vote-Rebuild-Operational-Peace-Framework](https://github.com/Rejean-McCormick/Freeze-Vote-Rebuild-Operational-Peace-Framework) |
| Scientific & applied programs | Mathematical speculation, scientific diffusion and applied learning/rehabilitation research; not clinical claims | [Pi-Theory](https://github.com/Rejean-McCormick/Pi-Theory) · [Science-Silk-Road-Koali](https://github.com/Rejean-McCormick/Science-Silk-Road-Koali) · [Projet-ORPHEE-Walk-Straight](https://github.com/Rejean-McCormick/Projet-ORPHEE-Walk-Straight) |
| AI & identity research | Experimental AI and identity research outside the authoritative owner architecture | [OurAI](https://github.com/Rejean-McCormick/OurAI) · [Ame-Artificielle](https://github.com/Rejean-McCormick/Ame-Artificielle) |
| Institutional dossiers | Independent fit, pressure-test and briefing material; no affiliation or endorsement implied | [Konnaxion-Ashoka-Systems-Change-Dossier](https://github.com/Rejean-McCormick/Konnaxion-Ashoka-Systems-Change-Dossier) · [Partners-for-Public-Good-Pressure-Test-Koali](https://github.com/Rejean-McCormick/Partners-for-Public-Good-Pressure-Test-Koali) · [kOA-Obama-Foundation-Briefing](https://github.com/Rejean-McCormick/kOA-Obama-Foundation-Briefing) |

### Culture, literature & transmission

| Area | Responsibility | Repositories |
|---|---|---|
| King Klown | Narrative canon, cultural mobilisation and supporting wiki | [King-Klown-Canon](https://github.com/Rejean-McCormick/King-Klown-Canon) · [HELLO-WORLD-Autopsie-d-un-Clown-Royal](https://github.com/Rejean-McCormick/HELLO-WORLD-Autopsie-d-un-Clown-Royal) · [Omni-Wiki-Rejean-King-Klown](https://github.com/Rejean-McCormick/Omni-Wiki-Rejean-King-Klown) |
| Books & fiction | Civilizational coherence, Colin Row and Conclave des Sept writing and research | [Book-Civilizational-Coherence](https://github.com/Rejean-McCormick/Book-Civilizational-Coherence) · [Book-Colin-Row](https://github.com/Rejean-McCormick/Book-Colin-Row) · [Conclave_des_Sept](https://github.com/Rejean-McCormick/Conclave_des_Sept) |
| Art | Conceptual artistic project exploring authorship, language and signature | [Profondeur_Dossier_Artistique](https://github.com/Rejean-McCormick/Profondeur_Dossier_Artistique) |

### Archived predecessors & references

| Area | Responsibility | Repositories |
|---|---|---|
| Archived references | Historical navigation only; not substitutes for the current owner and verifier repositories | [Kristal-Reference](https://github.com/Rejean-McCormick/Kristal-Reference) · [Konnaxion-LevelUpDiag](https://github.com/Rejean-McCormick/Konnaxion-LevelUpDiag) · [Konnaxion-SecurityDiag](https://github.com/Rejean-McCormick/Konnaxion-SecurityDiag) |


## 7. Independent supporting ecosystems

**MA-Gustave / GF language engineering** is a distinct supporting ecosystem, not part of the C0 owner portfolio. Its engineering resources may support language workflows without transferring semantic truth or runtime authority.

- [Ars-Magna-Defluens](https://github.com/MA-Gustave/Ars-Magna-Defluens)
- [GF Observatory](https://github.com/MA-Gustave/GF_Observatory)
- [GF RGL AI Compendium](https://github.com/MA-Gustave/GF_RGL_AI_Compendium)
- [GF Wordbench](https://github.com/MA-Gustave/GF_Wordbench)
- [MA-Gustave public project directory](https://github.com/MA-Gustave)

Other external standards, providers, corpora and open-source components are cited by their consuming owners. A dependency is not ecosystem membership. The earlier profile map also described local-only research/workbenches (including the MathChallenges stack, distinct from Pi Theory); their public repository mappings are not established by this directory. Use the C0 registry and owner documents for non-public or unresolved entries rather than infer a GitHub URL.

---

## How to use and maintain this map

- **For technical contracts:** follow the owner repository and its applicable version, then the C0 boundary register.
- **For architecture:** use the 24 functional chains and public design export. A proposed relationship is not a deployed service.
- **For engineering evidence:** consult the dated Audit/Graph publications and scoped owner qualification records. Specified, implemented, qualified, integrated and production-proven are separate dimensions.
- **For historical material:** consult archived repositories and the earlier reference corpus with their original dates. Iconik supersedes the retired Ekole-Atelier-Images identity; the active civic diagnostics entry is KonnaxionDiag, while archived diagnostic repositories remain historical links.
- **For your next update:** reconcile the current public repository list against the C0 baseline/additional and companion registries, then check owner responsibilities before changing arrows or classifications. Do not expose private checkout paths, private evidence or unpublished data here.

> **The map connects authorities; it does not create them.**
