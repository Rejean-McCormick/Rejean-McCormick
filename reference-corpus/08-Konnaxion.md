[← Corpus](README.md) · [Table of contents](CONTENTS.md) · [Profile](../README.md)

<!-- Synchronisé avec Kristal-kOA-Ecosystem v0.4.0 — 2026-10-02. Ce wiki reste une projection de lecture; les dépôts propriétaires conservent leur autorité. -->

# Konnaxion

Konnaxion est l’autorité civique, publique et collaborative du kOA Digital Ecosystem. Il possède l’état civique/public, la coordination, les consultations, la délibération, les **DecisionRecords**, les surfaces de contribution et le retour d’accountability.

Konnaxion n’est pas Orgo : il peut former et publier une décision, tandis qu’Orgo possède l’exécution opérationnelle qui en découle.

## Carte des composants

```text
Konnaxion
├── ethiKos
│   ├── Korum
│   ├── Konsultations
│   └── Konsensus
├── keenKonnect
│   ├── Konstruct
│   └── Stockage
├── KonnectED
│   ├── Knowledge
│   └── CertifiKation
├── Kreative
│   ├── Kontact
│   └── Konservation
├── EkoH
├── Smart Vote
├── Team Builder
├── Kontrol
├── Konnaxion Capsule Manager
└── Konnaxion Worlds
```

## Expériences principales

### ethiKos

Pipeline civique : **discovery → deliberation → drafting → decision → accountability**.

- **Korum** : débats structurés.
- **Konsultations** : consultations publiques, intake, feedback, ballots et snapshots.
- **Konsensus** : surface/étape de consensus dans le cycle ethiKos.

### keenKonnect

Espaces de projets, construction collective, collaboration, artefacts et travail partagé.

- **Konstruct** : espaces de collaboration de projets.
- **Stockage** : dépôt sécurisé et versionné associé aux projets.

### KonnectED

Apprentissage, connaissances, parcours et reconnaissance de compétences.

- **Knowledge** : bibliothèque collaborative d’apprentissage/connaissances.
- **CertifiKation** : parcours de certification, évaluations, validation par pairs, portfolio de compétences et interopérabilité LMS.

### Kreative

Création, collaboration culturelle, réseau et préservation.

- **Kontact** : collaboration et réseautage.
- **Konservation** : contenu créatif et préservation culturelle.

## Capacités partagées et surfaces

- **EkoH** : signaux d’expertise contextuelle, qualité de contribution, crédibilité éthique, historique et confidentialité.
- **Smart Vote** : lecture du vote/de la participation avec baseline public et lectures pondérées explicables.
- **Team Builder** : formation et coordination d’équipes.
- **Kontrol** : surface de contrôle/administration identifiée dans la documentation Konnaxion.

Ces éléments sont rattachés à Konnaxion mais ne doivent pas être forcés artificiellement sous une seule expérience comme ethiKos.

## Extensions de lifecycle et contexte

- **Konnaxion Capsule Manager** : packaging, installation et lifecycle reproductibles via capsules signées, profils réseau, gates, sauvegarde, restauration et rollback.
- **Konnaxion Worlds** : contextes civiques isolés avec identités/scopes, releases, snapshots, switching et garanties anti-contamination.

## Diagnostics associés, mais séparés

**Konnaxion SecurityDiag** et **Konnaxion LevelUpDiag** qualifient ou diagnostiquent Konnaxion. Ils ne sont pas des sous-modules métier de Konnaxion et ne deviennent pas propriétaires de son état.

## Relation avec Orgo

Le contrat conceptuel est bidirectionnel mais non fusionnel :

**DecisionRecord Konnaxion → exécution gouvernée Orgo → impact/accountability → Konnaxion**

Voir aussi : [EkoH et Smart Vote](09-EkoH-et-Smart-Vote.md), [Orgo](10-Orgo.md) et [Artefacts, contrats et lifecycles](28-Artefacts-contrats-lifecycles.md).

## Documents de référence

- [Konnaxion](https://github.com/Rejean-McCormick/Konnaxion)
- [Konnaxion Worlds](https://github.com/Rejean-McCormick/Konnaxion-Worlds)
- [Konnaxion Capsule Manager](https://github.com/Rejean-McCormick/Konnaxion-Capsule-Manager)
- [Konnaxion SecurityDiag](https://github.com/Rejean-McCormick/Konnaxion-SecurityDiag)
- [Konnaxion LevelUpDiag](https://github.com/Rejean-McCormick/Konnaxion-LevelUpDiag)

## État documentaire — 2026-12-23

Le retour d’impact et la décision/exécution sont gouvernés par les propriétaires respectifs, avec rejeu et réconciliation bornés. Une réception de transport n’est pas un effet métier. Les travaux EkoH/keenKonnect de décembre restent de l’ingénierie locale; pas de qualification globale de production.
