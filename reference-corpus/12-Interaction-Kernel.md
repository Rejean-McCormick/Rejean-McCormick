[← Corpus](README.md) · [Table of contents](CONTENTS.md) · [Profile](../README.md)

<!-- Synchronisé avec Kristal-kOA-Ecosystem v0.4.0 — 2026-10-02. Ce wiki reste une projection de lecture; les dépôts propriétaires conservent leur autorité. -->

# Interaction Kernel

L’Interaction Kernel est un protocole d’interopérabilité entre systèmes autonomes.

Il standardise des formes d’interaction comme :

- **Command**
- **Query**
- **Event**
- **Receipt**
- **QueryResult**
- échange d’artefacts
- profils et capacités
- livraison fiable
- réconciliation

## Pourquoi un protocole séparé

Sans protocole clair, l’intégration entre deux applications finit souvent par devenir un accès direct à la base de données de l’autre. Cela crée du couplage, brouille les responsabilités et rend le remplacement d’un composant difficile.

L’Interaction Kernel impose plutôt une relation explicite :

> **demander / signaler / recevoir / attester**, sans transfert implicite de propriété du domaine.

Une acceptation de commande ne signifie pas nécessairement que l’effet final est déjà réalisé. Les reçus, événements, idempotency et mécanismes de réconciliation permettent de représenter proprement cette différence.

## Frontière d’état

L’Interaction Kernel possède les **enveloppes, profils et garanties d’échange**, pas l’état métier des participants. Les Commands, Queries, Events, Receipts, résultats et échanges d’artefacts permettent à des systèmes autonomes de coopérer sans qu’IK devienne leur base de données partagée.

> **Transporter un état ≠ posséder cet état.**

## Documents de référence

- [Architecture](https://github.com/Rejean-McCormick/Interaction-Kernel/blob/main/docs/architecture.md)
- [Core protocol](https://github.com/Rejean-McCormick/Interaction-Kernel/blob/main/docs/core-protocol.md)
- [Envelope](https://github.com/Rejean-McCormick/Interaction-Kernel/blob/main/docs/envelope.md)
- [Reliability](https://github.com/Rejean-McCormick/Interaction-Kernel/blob/main/docs/reliability.md)
- [Security and authority](https://github.com/Rejean-McCormick/Interaction-Kernel/blob/main/docs/security-authority.md)
- [Artifact interchange](https://github.com/Rejean-McCormick/Interaction-Kernel/blob/main/docs/artifact-interchange.md)
- [Conformance](https://github.com/Rejean-McCormick/Interaction-Kernel/blob/main/docs/conformance.md)
- [Kristal / Da’at](https://github.com/Rejean-McCormick/Interaction-Kernel/blob/main/docs/kristal-daat.md)

## Précision au 2026-12-23

Interaction Kernel est la frontière interne typée et opt-in; Daat traite les échanges externes explicitement adoptés. Un receipt de transport ne prouve ni effet métier, ni décision, ni admission. Voir les [chaînes C0](https://github.com/Rejean-McCormick/kOA-Digital-Ecosystem/blob/main/docs/target/functional-chains/README.md).
