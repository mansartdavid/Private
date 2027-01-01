# Intégration réseau — Laboratoire virtuel TSSR

![Statut](https://img.shields.io/badge/Statut-En%20cours-blue) ![Environnement](https://img.shields.io/badge/Environnement-Virtuel-informational)

## Présentation

Ce dossier regroupe mes travaux pratiques consacrés au **métier de technicien d'intégration réseau**, dans le cadre de ma formation **TSSR (Technicien supérieur systèmes et réseaux)**.

L'objectif est de reproduire des situations professionnelles : analyser un besoin client, concevoir une architecture, déployer les services, sécuriser les communications, réaliser les tests de recette et documenter la livraison.

> **100 % virtuel :** aucune manipulation ni aucun câblage physique. Les équipements et les connexions sont simulés dans Cisco Packet Tracer. Les éventuelles machines virtuelles VMware seront indiquées explicitement dans les TP concernés.

## Objectifs pédagogiques

- Analyser un cahier des charges et traduire les besoins en choix techniques.
- Concevoir une topologie logique et un plan d'adressage IPv4.
- Mettre en œuvre des VLAN, des trunks et du routage inter-VLAN.
- Déployer et vérifier les services DHCP, DNS et HTTP.
- Configurer l'administration distante et les règles de filtrage.
- Diagnostiquer les incidents avec une méthode reproductible.
- Produire des livrables exploitables par un autre technicien.

## Environnement de laboratoire

| Outil | Utilisation |
| --- | --- |
| Cisco Packet Tracer | Simulation des équipements réseau, postes et services |
| VMware (facultatif selon le TP) | Virtualisation de systèmes et de serveurs |
| GitHub | Versionnement, documentation et conservation des preuves |
| Markdown | Comptes rendus, procédures et tableaux de recette |

## Travaux pratiques

| TP | Sujet | Statut |
| --- | --- | --- |
| [TP 04](TP04-Integration-Reseau-Virtuelle.md) | Intégration d'une infrastructure réseau NOVATECH | À réaliser |

Les statuts sont mis à jour au fil de la progression : **À réaliser**, **En cours**, **Validé**, ou **À corriger**.

## Projet fil rouge : NOVATECH

**Contexte fictif :** NetSys Solutions doit intégrer le réseau d'une PME de 30 collaborateurs, répartis en plusieurs services.

**Périmètre du TP 04 :**

1. Étude du besoin et conception de la topologie.
2. Configuration des VLAN et des liaisons logiques.
3. Routage inter-VLAN et déploiement des services réseau.
4. Sécurisation des accès et administration SSH.
5. Recette, diagnostic, sauvegarde et livraison.

Le cahier des charges détaillé, les sous-réseaux et les critères d'évaluation figurent dans l'[énoncé du TP 04](TP04-Integration-Reseau-Virtuelle.md).

## Organisation du dossier

Structure cible, à compléter progressivement :

```text
Integration-Reseau/
├── README.md
├── TP04-Integration-Reseau-Virtuelle.md
├── projet/
│   └── NOVATECH.pkt
├── documentation/
│   ├── plan-adressage.md
│   ├── matrice-flux.md
│   ├── recette.md
│   └── compte-rendu.md
└── captures/
    ├── 01-topologie.png
    ├── 02-vlan.png
    ├── 03-routage.png
    ├── 04-services.png
    ├── 05-intranet.png
    └── 06-securite.png
```

> Cette arborescence décrit les livrables prévus. Les fichiers ne sont pas nécessairement tous présents dès le début du TP.

## Méthode de travail

Pour chaque mission :

1. **Analyser** les attentes et contraintes.
2. **Préparer** un schéma ou un tableau avant configuration.
3. **Configurer** dans le simulateur, sans corrigé immédiat.
4. **Vérifier** le résultat avec des tests pertinents.
5. **Documenter** les choix, les commandes utiles et les anomalies.
6. **Sauvegarder** le projet et les preuves après validation.

### Suivi du TP 04

- [ ] Mission 1 : étude et conception
- [ ] Mission 2 : intégration des équipements
- [ ] Mission 3 : services réseau
- [ ] Mission 4 : sécurité et administration
- [ ] Mission 5 : recette et livraison
- [ ] Diagnostic d'incident
- [ ] Documentation finale relue

## Preuves et dossier professionnel

Les captures d'écran servent à démontrer le travail réalisé, sans multiplier les images inutiles. Pour chaque preuve, préciser :

- Le **contexte** du test ou de la configuration.
- Le **résultat attendu**.
- Le **résultat observé**.
- La **conclusion** et, si nécessaire, la correction apportée.

Ces éléments pourront être sélectionnés et reformulés pour illustrer les compétences mobilisées dans mon **dossier professionnel TSSR**. Le dépôt GitHub est un support de travail et ne remplace pas les exigences officielles de ce dossier.

## Bonnes pratiques

- Utiliser des noms cohérents pour les équipements et fichiers.
- Conserver les configurations et versions importantes du projet.
- Ne jamais publier de mots de passe réels, de données personnelles ou d'informations d'entreprise confidentielles.
- Distinguer les résultats **simulés** des tests réalisés sur du matériel réel.
- Signaler les limites du simulateur et les éventuels écarts au cahier des charges.

## État d'avancement

**Statut actuel :** à réaliser.  
**Prochaine étape :** concevoir la topologie logique de NOVATECH et préparer le plan d'adressage.

---

*Laboratoire personnel d'apprentissage et de mise en pratique des compétences TSSR.*
