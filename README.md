# kOA Ecosystem Map

**Systems, repositories, authority boundaries, public surfaces and current implementation roots.**

This repository is a navigation map of the **kOA ecosystem**. It is intentionally organized around systems and repositories rather than around a person. The authoritative implementation details remain in the repositories that own them; this page connects those sources without collapsing their authority boundaries.

## Start here

- **Canonical machine-readable system map:** [kOA-Digital-Ecosystem](https://github.com/Rejean-McCormick/kOA-Digital-Ecosystem)
- **Architecture/reference corpus:** [kOA Reference Corpus](reference-corpus/README.md)
- **Public hub:** [initkoa.org](https://initkoa.org)
- **Public coordination:** [konnaxion.com](https://konnaxion.com)
- **Learning / diffusion:** [uckk.org](https://uckk.org)
- **Scenario map:** [Koali Scenario Mosaic](https://koaliscenariomosaic.netlify.app/en/uses/)
- **Public engineering audit / application directory:** [kOA GitHub Audit](https://rejean-mccormick.github.io/kOA-Digital-Ecosystem-GitHub-Audit/#apps)
- **kOA Graph — five focused paths:** [Open graph](https://rejean-mccormick.github.io/kOA-Digital-Ecosystem-GitHub-Audit/#cartographie)
- **Frozen documentary publications:** [Releases](https://rejean-mccormick.github.io/kOA-Digital-Ecosystem-GitHub-Audit/publications/)
- **Audit source and evidence collection:** [GitHub Audit repository](https://github.com/Rejean-McCormick/kOA-Digital-Ecosystem-GitHub-Audit)

> **Map rule:** repository presence does not automatically imply architectural authority, runtime activation, or membership in the kOA Digital Ecosystem. Support, research, content, diagnostics and external dependencies remain explicitly separated.

---

## Engineering audit, documentation and focused graph

The [kOA GitHub Audit](https://rejean-mccormick.github.io/kOA-Digital-Ecosystem-GitHub-Audit/#apps) is the **public evidence and documentation directory**, not a replacement for the implementation authorities of each application. The [Graph](https://rejean-mccormick.github.io/kOA-Digital-Ecosystem-GitHub-Audit/#cartographie) lets visitors follow one interaction and expand its adjacent systems, contracts and status-limited evidence. [Frozen releases](https://rejean-mccormick.github.io/kOA-Digital-Ecosystem-GitHub-Audit/publications/) preserve dated documents; the [Audit source repository](https://github.com/Rejean-McCormick/kOA-Digital-Ecosystem-GitHub-Audit) defines the collection/publishing process.

**Five navigation paths in the dashboard:**

- [Decision → Work → Return](https://rejean-mccormick.github.io/kOA-Digital-Ecosystem-GitHub-Audit/?parcours=decision#cartographie)
- [Sources → Kristal → Reading](https://rejean-mccormick.github.io/kOA-Digital-Ecosystem-GitHub-Audit/?parcours=knowledge#cartographie)
- [Knowledge → Publication](https://rejean-mccormick.github.io/kOA-Digital-Ecosystem-GitHub-Audit/?parcours=publication#cartographie)
- [Koali → Ecosystem → UCKK](https://rejean-mccormick.github.io/kOA-Digital-Ecosystem-GitHub-Audit/?parcours=koali#cartographie)
- [eKole → Learning → Review](https://rejean-mccormick.github.io/kOA-Digital-Ecosystem-GitHub-Audit/?parcours=ekole#cartographie)

The decision, source/knowledge and editorial paths are supplied by the pinned architectural registry. **Koali and eKole are currently displayed as additional graph paths** until collected in that same frozen source registry. A displayed relationship or candidate integration is not a blanket runtime qualification.

The audit's latest documentary application listing and an earlier **49-repository campaign** have different scopes. A dated 49-repository campaign remains 49 even when the directory contains more applications; neither the campaign nor its count alone defines ecosystem membership or technical maturity.

## Ecosystem at a glance

```mermaid
flowchart TD
    KOA["kOA initiative"]
    DIGITAL["kOA Digital Ecosystem"]
    UCKK["UCKK · learning / media / diffusion"]
    FARMS["Kristal Farms · physical infrastructure"]
    CULTURE["King Klown · narrative / mobilisation"]
    RESEARCH["Research / experimental systems"]

    KOA --> DIGITAL
    KOA --> UCKK
    KOA --> FARMS
    KOA --> CULTURE
    KOA --> RESEARCH

    DIGITAL --> KOALI["Koali / kOA-Linux · host authority"]
    DIGITAL --> SPACES["Koali Spaces · experience composition"]
    DIGITAL --> KONN["Konnaxion · civic coordination"]
    DIGITAL --> ORGO["Orgo · execution"]
    DIGITAL --> KRISTAL["Kristal + Da'at · knowledge authority"]
    DIGITAL --> IK["Interaction Kernel · interoperability"]
    DIGITAL --> SEM["SemantiK + SenTient · language / semantics"]

    KONN --> WORLD["Worlds / capsules / diagnostics"]
    KRISTAL --> KOL["Kollection / Reference / EncyKlopedia"]
    KRISTAL --> KONS["Konstellation / Kompiler"]
    UCKK --> MED["Médiathèque / Moodle / publishing"]
    DIGITAL --> EKOLE["eKole · learning engine"]
    EKOLE --> EDU["Kontexte · Kompose · Akor"]
    DIGITAL --> ARTS["Kolor · Karacter · creative tools"]
    DIGITAL --> SPEK["Spek · semantic publishing"]
    DIGITAL --> KOMP["Kompiler · context packs"]
    DIGITAL -.->|evidence / graph| AUDIT["kOA GitHub Audit · public read-only observatory"]
```

---

## Core digital architecture

| System | Function | Repositories |
|---|---|---|
| **kOA Digital Ecosystem** | Canonical ecosystem map and authority-aware system model | [kOA-Digital-Ecosystem](https://github.com/Rejean-McCormick/kOA-Digital-Ecosystem) |
| **Koali / kOA-Linux** | Host authority, identity/trust, policy, privileges, lifecycle, resilience and local continuity | [kOA-Linux-Koali](https://github.com/Rejean-McCormick/kOA-Linux-Koali) · [Koali-Spaces](https://github.com/Rejean-McCormick/Koali-Spaces) · [Koali-Control-Panel](https://github.com/Rejean-McCormick/Koali-Control-Panel) · [LevelUpDiag-kOA-Linux](https://github.com/Rejean-McCormick/LevelUpDiag-kOA-Linux) |
| **Interaction Kernel** | Distributed interoperability: commands, queries, events, receipts, artifacts and reconciliation | [Interaction-Kernel](https://github.com/Rejean-McCormick/Interaction-Kernel) |
| **Konfid** | Security/control-plane functions | [Konfid](https://github.com/Rejean-McCormick/Konfid) |
| **Konductor** | Orchestration / development tooling | [Konductor](https://github.com/Rejean-McCormick/Konductor) |
| **kOA GitHub Audit / Graph** | Evidence-aware application directory, frozen documentation and focused-path visualizations; no authority over application state | [GitHub Audit](https://github.com/Rejean-McCormick/kOA-Digital-Ecosystem-GitHub-Audit) · [Public graph](https://rejean-mccormick.github.io/kOA-Digital-Ecosystem-GitHub-Audit/#cartographie) |

## Civic coordination and execution

| System | Function | Repositories |
|---|---|---|
| **Konnaxion** | Consultation, deliberation, expertise, coordination, collective knowledge and civic surfaces | [Konnaxion](https://github.com/Rejean-McCormick/Konnaxion) · [Konnaxion-Worlds](https://github.com/Rejean-McCormick/Konnaxion-Worlds) · [Konnaxion-Capsule-Manager](https://github.com/Rejean-McCormick/Konnaxion-Capsule-Manager) |
| **Konnaxion assurance** | Security, qualification and diagnostic evidence | [Konnaxion-SecurityDiag](https://github.com/Rejean-McCormick/Konnaxion-SecurityDiag) · [Konnaxion-LevelUpDiag](https://github.com/Rejean-McCormick/Konnaxion-LevelUpDiag) |
| **Orgo** | Signal → case → workflow → task → result → evidence | [Orgo](https://github.com/Rejean-McCormick/Orgo) · [Orgo-Worlds](https://github.com/Rejean-McCormick/Orgo-Worlds) · [LevelUpDiag-Orgo](https://github.com/Rejean-McCormick/LevelUpDiag-Orgo) |
| **Voting / decision research** | Deterministic vote-result artifacts and decision-system experiments | [VotingMachine](https://github.com/Rejean-McCormick/VotingMachine) |

## Knowledge, Kristal and semantic infrastructure

| System | Function | Repositories |
|---|---|---|
| **Kristal** | Structured claims, provenance, uncertainty, validation state, identity and portable knowledge | [Kristal-Framework](https://github.com/Rejean-McCormick/Kristal-Framework) · [Kristal-Kollection](https://github.com/Rejean-McCormick/Kristal-Kollection) · [Kristal-Reference](https://github.com/Rejean-McCormick/Kristal-Reference) |
| **EncyKlopedia** | Source discovery, acquisition, extraction and evidence handoff | [EncyKlopedia](https://github.com/Rejean-McCormick/EncyKlopedia) |
| **Konstellation** | Kristal-oriented navigation / presentation layer | [Konstellation](https://github.com/Rejean-McCormick/Konstellation) |
| **MediKristal** | Domain/application layer around Kristal | [MediKristal](https://github.com/Rejean-McCormick/MediKristal) · [MediKristal-LevelUpDiag-](https://github.com/Rejean-McCormick/MediKristal-LevelUpDiag-) |
| **Omni-Wiki** | Wiki / knowledge presentation experiments | [Omni-Wiki](https://github.com/Rejean-McCormick/Omni-Wiki) |
| **SemantiK Architect** | Structured multilingual generation and language engineering | [SemantiK-Architect](https://github.com/Rejean-McCormick/SemantiK-Architect) · [SemantiK_Runtime_Orchestrator](https://github.com/Rejean-McCormick/SemantiK_Runtime_Orchestrator) · [LevelUpDiag_SemantiK_Architect](https://github.com/Rejean-McCormick/LevelUpDiag_SemantiK-Architect) |
| **SenTient** | Semantic interpretation and relation resolution | [SenTient](https://github.com/Rejean-McCormick/SenTient) |
| **Kompiler** | Read-only, provenance-preserving Context Packs from bounded Kristal queries; not a semantic truth authority | [Kompiler](https://github.com/Rejean-McCormick/Kompiler) |
| **Spek** | Structured multilingual publication composition with independent/manual inputs and optional semantic connectors | [Spek](https://github.com/Rejean-McCormick/Spek) |
| **Kristal Authoring / Diagnostics** | Authoring and independent conformance checks, separate from canonical knowledge and deployment authority | [Kristal-Authoring-Kit](https://github.com/Rejean-McCormick/Kristal-Authoring-Kit) · [KristalDiag](https://github.com/Rejean-McCormick/KristalDiag) |

## Learning, media and public diffusion

| System | Function | Repositories / surfaces |
|---|---|---|
| **UCKK** | Learning, challenges, assemblies, archives, reporting and public diffusion | [UCKK](https://github.com/Rejean-McCormick/UCKK) · [UCKK-Assets](https://github.com/Rejean-McCormick/UCKK-Assets) · [UCKK-Ops-Console](https://github.com/Rejean-McCormick/UCKK-Ops-Console) · [uckk.org](https://uckk.org) |
| **Médiathèque kOA** | Source records, snapshots, representations, provenance, access controls and instance-separated content; not the Kristal identity authority | [Mediatheque](https://github.com/Rejean-McCormick/Mediatheque) |
| **eKole** | Neutral educational engine; content sources and teacher review remain separate from its runtime | [Ekole](https://github.com/Rejean-McCormick/Ekole) · [Focused eKole path](https://rejean-mccormick.github.io/kOA-Digital-Ecosystem-GitHub-Audit/?parcours=ekole#cartographie) |
| **Learning compositions** | Culturally localized challenges, adaptive experiences and shared missions; ownership and E2E readiness remain specific to each system | [Kontexte](https://github.com/Rejean-McCormick/Kontexte) · [Kompose](https://github.com/Rejean-McCormick/Kompose) · [Akor](https://github.com/Rejean-McCormick/Akor) |

## Narrative, culture and communication

| System | Function | Repositories |
|---|---|---|
| **King Klown** | Narrative / cultural mobilisation; not an implementation authority | [King-Klown-Canon](https://github.com/Rejean-McCormick/King-Klown-Canon) · [HELLO-WORLD-Autopsie-d-un-Clown-Royal](https://github.com/Rejean-McCormick/HELLO-WORLD-Autopsie-d-un-Clown-Royal) · [Omni-Wiki-Rejean-King-Klown](https://github.com/Rejean-McCormick/Omni-Wiki-Rejean-King-Klown) |
| **Books / documentary corpus** | Long-form research and narrative material | [Book-Civilizational-Coherence](https://github.com/Rejean-McCormick/Book-Civilizational-Coherence) · [Book-Colin-Row](https://github.com/Rejean-McCormick/Book-Colin-Row) |

## Creative and character tooling

| System | Function | Repositories |
|---|---|---|
| **Kolor** | Bilingual coloring/pose studio and character artwork export; application link does not imply qualification by the audit | [Kolor](https://github.com/Rejean-McCormick/Kolor) |
| **Karacter** | Character/personality design and locally saved profiles for scenarios and creative works | [Karacter](https://github.com/Rejean-McCormick/Karacter) |

## Physical infrastructure and deployment research

| System | Function | Repositories |
|---|---|---|
| **Kristal Farms** | Energy, compute, fibre, useful heat and resilient local infrastructure | [Kristal-Farms](https://github.com/Rejean-McCormick/Kristal-Farms) |
| **Koali Scenario Mosaic** | Scenario atlas / system-use mapping | [Koali-Scenario-Mosaic](https://github.com/Rejean-McCormick/Koali-Scenario-Mosaic) |

## Research, pressure-tests and experimental branches

| Repository / family | Scope |
|---|---|
| [Power-Dynamics](https://github.com/Rejean-McCormick/Power-Dynamics) | Power, counterpower, routing, conversion and governance analysis. |
| [Science-Silk-Road-Koali](https://github.com/Rejean-McCormick/Science-Silk-Road-Koali) | Research/diffusion bridge across scientific and institutional contexts. |
| [Pi-Theory](https://github.com/Rejean-McCormick/Pi-Theory) | Independent speculative/research program; explicitly separate from MathChallenges. |
| [Ame-Artificielle](https://github.com/Rejean-McCormick/Ame-Artificielle) | Experimental identity / soul-graph research with explicit safety separation. |
| [Projet-ORPHEE-Walk-Straight](https://github.com/Rejean-McCormick/Projet-ORPHEE-Walk-Straight) | Applied learning / rehabilitation program research. |
| [Partners-for-Public-Good-Pressure-Test-Koali](https://github.com/Rejean-McCormick/Partners-for-Public-Good-Pressure-Test-Koali) | Adversarial pressure-test and evidence discipline. |
| [Konnaxion-Ashoka-Systems-Change-Dossier](https://github.com/Rejean-McCormick/Konnaxion-Ashoka-Systems-Change-Dossier) | Systems-change fit dossier; support evidence, not runtime authority. |
| [Freeze-Vote-Rebuild-Operational-Peace-Framework](https://github.com/Rejean-McCormick/Freeze-Vote-Rebuild-Operational-Peace-Framework) | Verification-first peace/reconstruction framework. |
| [OurAI](https://github.com/Rejean-McCormick/OurAI) | AI-oriented experimental/support work. |

### MathChallenges stack

MathChallenges is **not Pi Theory**. The current local stack contains:

- **Formulator** — research/calculation/validation/proof-generation engine around MathKristal.
- **Kristal Grand Challenges** — persistent workbench and per-challenge Kristal research state.
- **Kristal Math** — global mathematical corpus boundary; promotion is explicit rather than automatic.

Their current local roots are registered in the Kristal ecosystem package; public remotes are not yet indexed there.

---

## Supporting language-engineering ecosystem

The MA-Gustave / GF engineering repositories are **supporting systems, not members of the kOA Digital Ecosystem**. Integration does not transfer authority.

- [Ars-Magna-Lulli](https://github.com/MA-Gustave/Ars-Magna-Lulli) — repository
- [GF_Observatory](https://github.com/MA-Gustave/GF_Observatory) — evidence observatory
- [GF_RGL_AI_Compendium](https://github.com/MA-Gustave/GF_RGL_AI_Compendium) — language engineering compendium
- [GF_Wordbench](https://github.com/MA-Gustave/GF_Wordbench) — repository
- [Grammatical-Framework-audit](https://github.com/Rejean-McCormick/Grammatical-Framework-audit) — audit/tooling bridge
- [Grammatical-Framework-Albanian](https://github.com/Rejean-McCormick/Grammatical-Framework-Albanian) — language resource

---

## Public repository directory

This is the linked public repository inventory currently recorded by the ecosystem registry. For local-only implementations and historical observations, use the canonical `repositories.json` in the kOA Digital Ecosystem package.

| Repository | Boundary | Role |
|---|---|---|
| [Ame-Artificielle](https://github.com/Rejean-McCormick/Ame-Artificielle) | research-adjacent | primary |
| [Book-Civilizational-Coherence](https://github.com/Rejean-McCormick/Book-Civilizational-Coherence) | kOA mapped | research book specification |
| [Book-Colin-Row](https://github.com/Rejean-McCormick/Book-Colin-Row) | kOA mapped | narrative book repository |
| [EncyKlopedia](https://github.com/Rejean-McCormick/EncyKlopedia) | kOA mapped | primary |
| [Ekole](https://github.com/Rejean-McCormick/Ekole) | learning application | neutral learning engine and teacher review |
| [Freeze-Vote-Rebuild-Operational-Peace-Framework](https://github.com/Rejean-McCormick/Freeze-Vote-Rebuild-Operational-Peace-Framework) | kOA mapped | peace framework |
| [Grammatical-Framework-audit](https://github.com/Rejean-McCormick/Grammatical-Framework-audit) | kOA mapped | repository |
| [Grammatical_Framework-Albanian](https://github.com/Rejean-McCormick/Grammatical-Framework-Albanian) | language support | language resource |
| [HELLO-WORLD-Autopsie-d-un-Clown-Royal](https://github.com/Rejean-McCormick/HELLO-WORLD-Autopsie-d-un-Clown-Royal) | kOA mapped | narrative content project |
| [HomePage-initkoa.org](https://github.com/Rejean-McCormick/HomePage-initkoa.org) | kOA mapped | repository |
| [initkoa-docs](https://github.com/Rejean-McCormick/initkoa-docs) | kOA mapped | repository |
| [interaction_kernel](https://github.com/Rejean-McCormick/Interaction-Kernel) | kOA mapped | primary reference implementation |
| [Karacter](https://github.com/Rejean-McCormick/Karacter) | creative application | character and personality designer |
| [King-Klown-Canon](https://github.com/Rejean-McCormick/King-Klown-Canon) | kOA mapped | narrative canon |
| [Kolor](https://github.com/Rejean-McCormick/Kolor) | creative application | bilingual coloring and character-art tool |
| [koa-linux](https://github.com/Rejean-McCormick/kOA-Linux-Koali) | kOA mapped | primary platform |
| [kOA_Digital_Ecosystem](https://github.com/Rejean-McCormick/kOA-Digital-Ecosystem) | kOA mapped | canonical system map |
| [Koali-Control-Panel](https://github.com/Rejean-McCormick/Koali-Control-Panel) | kOA mapped | development orchestration |
| [koali-spaces](https://github.com/Rejean-McCormick/Koali-Spaces) | kOA mapped | presentation composition |
| [Koali_Scenario_Mosaic](https://github.com/Rejean-McCormick/Koali-Scenario-Mosaic) | kOA mapped | scenario atlas |
| [Konductor](https://github.com/Rejean-McCormick/Konductor) | kOA mapped | repository |
| [konfid](https://github.com/Rejean-McCormick/Konfid) | kOA mapped | security control plane |
| [Konnaxion](https://github.com/Rejean-McCormick/Konnaxion) | kOA mapped | primary |
| [Konnaxion-Ashoka-Systems-Change-Dossier](https://github.com/Rejean-McCormick/Konnaxion-Ashoka-Systems-Change-Dossier) | kOA support | systems change dossier |
| [Konnaxion-LevelUpDiag](https://github.com/Rejean-McCormick/Konnaxion-LevelUpDiag) | kOA mapped | repository |
| [Konnaxion-SecurityDiag](https://github.com/Rejean-McCormick/Konnaxion-SecurityDiag) | kOA mapped | repository |
| [Konnaxion_Capsule_Manager](https://github.com/Rejean-McCormick/Konnaxion-Capsule-Manager) | kOA mapped | deployment lifecycle manager |
| [Konnaxion_Worlds](https://github.com/Rejean-McCormick/Konnaxion-Worlds) | kOA mapped | world control plane |
| [Kompiler](https://github.com/Rejean-McCormick/Kompiler) | kOA mapped | read-only Kristal context compiler |
| [Kompose](https://github.com/Rejean-McCormick/Kompose) | learning composition | interactive educational experience orchestration |
| [Kontexte](https://github.com/Rejean-McCormick/Kontexte) | learning composition | role-based and localized learning content |
| [Akor](https://github.com/Rejean-McCormick/Akor) | learning composition | collaborative learning missions |
| [Konstellation](https://github.com/Rejean-McCormick/Konstellation) | kOA mapped | primary 1 0 rc |
| [Kristal-Farms](https://github.com/Rejean-McCormick/Kristal-Farms) | kOA mapped | primary |
| [Kristal-Authoring-Kit](https://github.com/Rejean-McCormick/Kristal-Authoring-Kit) | kOA mapped | authoring and local validation |
| [KristalDiag](https://github.com/Rejean-McCormick/KristalDiag) | kOA mapped | independent Kristal diagnostics |
| [Kristal-Framework](https://github.com/Rejean-McCormick/Kristal-Framework) | kOA mapped | repository |
| [Kristal-Kollection](https://github.com/Rejean-McCormick/Kristal-Kollection) | kOA mapped | collection |
| [Kristal-Reference](https://github.com/Rejean-McCormick/Kristal-Reference) | kOA mapped | repository |
| [LevelUpDiag-Koali](https://github.com/Rejean-McCormick/LevelUpDiag-kOA-Linux) | kOA mapped | platform qualification |
| [LevelUpDiag-Kristal](https://github.com/Rejean-McCormick/LevelUpDiag-Kristal) | kOA mapped | repository |
| [LevelUpDiag-Orgo](https://github.com/Rejean-McCormick/LevelUpDiag-Orgo) | kOA mapped | orgo qualification |
| [LevelUpDiag_SemantiK_Architect](https://github.com/Rejean-McCormick/LevelUpDiag_SemantiK-Architect) | kOA mapped | semantik qualification |
| [Mediatheque](https://github.com/Rejean-McCormick/Mediatheque) | kOA mapped | source and media preservation engine |
| [MediKristal](https://github.com/Rejean-McCormick/MediKristal) | kOA mapped | repository |
| [MediKristal-LevelUpDiag-](https://github.com/Rejean-McCormick/MediKristal-LevelUpDiag-) | kOA mapped | repository |
| [Omni-Wiki](https://github.com/Rejean-McCormick/Omni-Wiki) | kOA mapped | repository |
| [Omni-Wiki-Rejean-King-Klown](https://github.com/Rejean-McCormick/Omni-Wiki-Rejean-King-Klown) | kOA mapped | repository |
| [Orgo](https://github.com/Rejean-McCormick/Orgo) | kOA mapped | primary |
| [Orgo-Worlds](https://github.com/Rejean-McCormick/Orgo-Worlds) | kOA mapped | repository |
| [OurAI](https://github.com/Rejean-McCormick/OurAI) | kOA mapped | repository |
| [Partners-for-Public-Good-Pressure-Test-Koali](https://github.com/Rejean-McCormick/Partners-for-Public-Good-Pressure-Test-Koali) | kOA support | pressure test |
| [Pi-Theory](https://github.com/Rejean-McCormick/Pi-Theory) | research-adjacent | primary |
| [Power-Dynamics](https://github.com/Rejean-McCormick/Power-Dynamics) | research | analytical framework |
| [Projet-ORPHEE-Walk-Straight](https://github.com/Rejean-McCormick/Projet-ORPHEE-Walk-Straight) | research | applied learning program |
| [Science-Silk-Road-Koali](https://github.com/Rejean-McCormick/Science-Silk-Road-Koali) | research | research dossier |
| [Spek](https://github.com/Rejean-McCormick/Spek) | publication | multilingual semantic publishing engine |
| [kOA-Digital-Ecosystem-GitHub-Audit](https://github.com/Rejean-McCormick/kOA-Digital-Ecosystem-GitHub-Audit) | documentary observatory | public applications, graph and dated releases |
| [SemantiK_Architect](https://github.com/Rejean-McCormick/SemantiK-Architect) | kOA mapped | primary |
| [SemantiK_Runtime_Orchestrator](https://github.com/Rejean-McCormick/SemantiK_Runtime_Orchestrator) | kOA mapped | runtime release orchestrator |
| [SenTient](https://github.com/Rejean-McCormick/SenTient) | kOA mapped | semantic resolution |
| [UCKK](https://github.com/Rejean-McCormick/UCKK) | kOA mapped | repository |
| [UCKK_Assets](https://github.com/Rejean-McCormick/UCKK-Assets) | kOA mapped | course assets |
| [UCKK_ops_console](https://github.com/Rejean-McCormick/UCKK-Ops-Console) | kOA mapped | operations console |
| [VotingMachine](https://github.com/Rejean-McCormick/VotingMachine) | research | primary |

---

## Current implementations without an indexed public remote

These entries have unresolved **specific local-to-public repository mappings in the older registry snapshot**. Where an independently verified public repository exists (for example, Mediatheque, Kompiler and KristalDiag), it is linked in the tables above. Do not infer that similar local folders represent exactly the same implementation or version.

| Repository / project root | Boundary | Role |
|---|---|---|
| `-koa_mediatheque` | kOA mapped | parallel mediatheque implementation |
| `Ariane` | kOA mapped | primary reference implementation |
| `Ariane_Diagnostics` | kOA mapped | diagnostic suite |
| `astro_app` | research-adjacent | quantitative astrology application |
| `Business-plan` | kOA support | business strategy repository |
| `Commons` | kOA support | partner fit dossier |
| `editorial-figure-engine` | kOA mapped | deterministic figure tool |
| `Formulator` | research | formal research orchestrator |
| `International-Strategy` | kOA support | international strategy repository |
| `Kamel` | kOA mapped | primary |
| `KeyFlow(formulaires)` | kOA mapped | forms intake |
| `Konnaxion-Universe-Worlds-Manager` | kOA mapped | world seed manager |
| `KonnaxionDiag` | kOA mapped | consolidated assurance suite |
| `Konstellation_Publisher` | kOA mapped | deployment publisher |
| `kor` | kOA mapped | mobile projection client |
| `kristal-7` | kOA mapped | canonical standard repository |
| `Kristal-Grand-Challenges` | research | math challenge research workbench |
| `LevelUpDiag` | kOA mapped | neutral diagnostics frame |
| `levelupdiag_ariane` | kOA mapped | conformance diagnostic |
| `RepoDiagSimdjson` | kOA support | generic repository diagnostics |
| `SemantiK_Architect_GF_Source` | kOA support | language source |
| `SemantiK_Phrase_Ops_Console` | kOA mapped | multilingual ops console |
| `uckk-moodle` | kOA mapped | learning platform |
| `UCKK_Publisher` | kOA mapped | deployment publisher |
| `UCKK_SecurityDiag` | kOA mapped | security qualification |
| `Voxtral_Audiobook_Studio` | adjacent | audiobook production tool |

---

## Public documentation and entry points

- [initkoa-docs](https://github.com/Rejean-McCormick/initkoa-docs) — public documentation
- [HomePage-initkoa.org](https://github.com/Rejean-McCormick/HomePage-initkoa.org) — website source
- [initkoa.org](https://initkoa.org) — main public hub
- [konnaxion.com](https://konnaxion.com) — Konnaxion public surface
- [uckk.org](https://uckk.org) — UCKK public surface
- [Koali Scenario Mosaic](https://koaliscenariomosaic.netlify.app/en/uses/) — scenario explorer
- [kOA Reference Corpus](reference-corpus/README.md) — narrative architecture and authority guide

---

## Reading the map

- **Mapped** means represented in the ecosystem map; it does not automatically mean production-active.
- **Research / research-adjacent** means the repository informs experiments or models without being silently promoted to core authority.
- **Supporting ecosystem** means useful and integrated where appropriate, but outside kOA membership and authority.
- **Diagnostics / qualification** produce evidence about a system; they do not become the system they inspect.
- **Repository identity does not transfer domain authority.** The repository that owns a claim, format or runtime boundary remains authoritative for that scope.

> **Know → Choose → Act → Remember → Know better.**
