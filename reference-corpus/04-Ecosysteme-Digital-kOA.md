[← Corpus](README.md) · [Table of contents](CONTENTS.md) · [Profile](../README.md)

<!-- Synchronisé avec Kristal-kOA-Ecosystem v0.4.0 — 2026-10-02. Ce wiki reste une projection de lecture; les dépôts propriétaires conservent leur autorité. -->

# Le kOA Digital Ecosystem

Le kOA Digital Ecosystem est une infrastructure sociotechnique organisée autour d’un cycle de capacité collective :

**sources → connaissance → délibération → décision → exécution → résultats → apprentissage → mémoire**

Il n’est pas conçu comme une application monolithique. Il relie plusieurs systèmes qui gardent leurs états, autorités et contrats propres.

## Les grandes autorités

| Système | Autorité principale |
|---|---|
| **Koali / kOA-Linux** | hôte, identité/confiance, politique locale, ressources, admission, Release Sets, lifecycle et continuité locale |
| **Koali Spaces** | composition de présentation, shell, routage et lifecycle des Spaces; pas d’autorité métier |
| **Konnaxion** | état civique/public, coordination, consultation, délibération, DecisionRecords et accountability |
| **Orgo** | exécution opérationnelle : Signals, Cases, WorkflowVersions, Tasks, IntegrationOperations, résultats et preuve d’exécution |
| **Skope** | recherche et acquisition de candidats; accès structuré aux ressources |
| **EncyKlopedia** | garde des ressources source/index de l’encyclopédie et consultation multilingue en lecture |
| **Médiathèque** | garde durable des sources, snapshots et représentations |
| **SenTient** | extraction, résolution et réconciliation candidates; pas d’autorité de reconnaissance |
| **Da’at** | interopérabilité externe explicitement adoptée; aucune connexion active déclarée au 12 décembre |
| **diK / Kristalizer** | identités lexicales et propositions de mapping/import revues, sans admission canonique automatique |
| **Kristal** | référents, Kristal State, valuations, applicability, provenance, validation/reconnaissance, lineage et actionability |
| **Interaction Kernel** | enveloppes/profils versionnés, commandes, requêtes, événements, receipts, échange d’artefacts; aucun état métier des participants |
| **SemantiK Architect** | planification/réalisation sémantique-vers-humain et articulation multilingue |
| **SemantiK Runtime Orchestrator** | séquençage, promotion/rollback et activation ordonnée des RuntimeSets SemantiK |
| **kristal_runtime** | vérification/compatibilité Runtime Pack, état actif et receipts activation/rollback |
| **kOA Node Agent** | transitions locales privilégiées, étroites et autorisées |

UCKK, King Klown, Kristal Farms et les écosystèmes de soutien ne deviennent pas membres du Digital Ecosystem simplement parce qu’ils sont reliés à lui.

## Quatre flux représentatifs

### Flux civique

**Konnaxion DecisionRecord → contrat de décision → Orgo → impact/accountability → Konnaxion**

La décision publique/collaborative et son exécution restent séparées.

### Flux de connaissance

**source → Skope / Médiathèque → mapping et authoring revus → Framework + propriétaire → qualification → projection autorisée**

Acquisition, mapping, validation et projection ne sont pas une seule autorité.

### Flux runtime

**Runtime Pack → admission/release Koali → kristal_runtime → Node Agent si privilège requis**

L’activation runtime n’est pas la même chose que l’activation d’une surface de présentation.

### Flux de présentation

**application admise → Koali Spaces → Space manifest/runtime → activation/routage**

Koali Spaces compose l’expérience mais ne devient pas propriétaire de l’état métier de l’application.

## Pourquoi séparer les autorités

La séparation permet :

- audit et traçabilité;
- remplacement d’un composant sans absorption de son domaine;
- fonctionnement dégradé et offline;
- autonomie des instances;
- limitation du blast radius;
- projections reconstruisibles;
- compréhension claire de qui peut décider, modifier, publier, activer ou exécuter.

Voir aussi : [Modèle d’autorité et frontières](05-Modele-autorite-et-frontieres.md), [Artefacts, contrats et lifecycles](28-Artefacts-contrats-lifecycles.md) et [Applications adjacentes et outillage](29-Applications-adjacentes-et-outillage.md).

## Documents de référence

- [kOA Digital Ecosystem](https://github.com/Rejean-McCormick/kOA-Digital-Ecosystem)
- [Koali / kOA-Linux](https://github.com/Rejean-McCormick/kOA-Linux-Koali)
- [Konnaxion](https://github.com/Rejean-McCormick/Konnaxion)
- [Orgo](https://github.com/Rejean-McCormick/Orgo)
- [Kristal Framework](https://github.com/Rejean-McCormick/Kristal-Framework)
- [Interaction Kernel](https://github.com/Rejean-McCormick/Interaction-Kernel)
- [SemantiK Architect](https://github.com/Rejean-McCormick/SemantiK-Architect)

## Observation documentaire — 2026-11-02 (historique; liens migrés vers kOA-Graph le 23 décembre)

La [surface documentaire publique, désormais kOA-Graph](https://rejean-mccormick.github.io/kOA-Graph/index.html#apps) réunit les fiches et les liens de documentation. Le [graphe interactif](https://rejean-mccormick.github.io/kOA-Graph/index.html#cartographie) propose cinq parcours de lecture (les trois parcours archivés du registre et les chemins additionnels Koali/eKole actuellement visibles côté interface). Les [publications datées](https://rejean-mccormick.github.io/kOA-Graph/publications/) conservent la provenance documentaire sans remplacer l’autorité des dépôts propriétaires.

Une campagne historique portant sur 49 dépôts et une liste documentaire plus étendue ne sont pas contradictoires : ce sont des **périmètres et dates différents**, pas un jugement sur l’appartenance des applications. Les chemins additionnels et les liens documentés ne sont pas une qualification globale des intégrations.

### Composants désormais référencés dans la carte publique

- [eKole](https://github.com/Rejean-McCormick/Ekole) : moteur neutre d’apprentissage, contenu distinct et revue enseignante; [parcours eKole](https://rejean-mccormick.github.io/kOA-Graph/index.html?parcours=ekole#cartographie). Les compositions [Kontexte](https://github.com/Rejean-McCormick/Kontexte), [Kompose](https://github.com/Rejean-McCormick/Kompose), [Akor](https://github.com/Rejean-McCormick/Akor) et Orgo restent sous leurs propres responsabilités.
- [Koali / UCKK](https://rejean-mccormick.github.io/kOA-Graph/index.html?parcours=koali#cartographie) : vue de composition et frontière de publication explicite; UCKK ne devient pas une base partagée avec la Médiathèque kOA.
- [Kompiler](https://github.com/Rejean-McCormick/Kompiler) : Context Packs en lecture, sans nouvelle autorité sur Kristal; [Spek](https://github.com/Rejean-McCormick/Spek) : composition éditoriale, indépendante des réalisations SemantiK.
- [Kolor](https://github.com/Rejean-McCormick/Kolor) et [Karacter](https://github.com/Rejean-McCormick/Karacter) : outils créatifs publics, à distinguer des diagnostics et des garanties runtime.
- [Mediatheque](https://github.com/Rejean-McCormick/Mediatheque), [Kristal-Authoring-Kit](https://github.com/Rejean-McCormick/Kristal-Authoring-Kit) et [KristalDiag](https://github.com/Rejean-McCormick/KristalDiag) : dépôts publics identifiables dont les responsabilités sont séparées.

## Actualisation — 2026-12-23

Voir [les frontières et l’état documentaire du 23 décembre](30-Actualisation-2026-12-23.md). C0 conserve 55 rôles de conception historiques, dont 54 sélectionnables, 24 chaînes et 26 frontières cibles. kOA-Audit orchestre les campagnes contrôlées; kOA-Graph projette la documentation publique approuvée. Les données publiques ne sont pas une attestation de qualification.
