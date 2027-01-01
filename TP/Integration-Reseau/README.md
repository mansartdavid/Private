# NOVATECH — Projet d'intégration réseau

**Mise en situation professionnelle | Formation TSSR | Environnement 100 % virtuel**

## Présentation de l'entreprise

**NOVATECH** est une PME fictive de **30 collaborateurs** qui vient d'emménager dans de nouveaux locaux. Ses équipes sont réparties entre quatre services : **Direction, Administration, Technique et Commercial**.

Pour accompagner son activité, l'entreprise confie à **NetSys Solutions**, prestataire informatique fictif, la conception et le déploiement d'une nouvelle infrastructure réseau. Le projet doit permettre aux collaborateurs d'accéder aux ressources nécessaires tout en séparant les différents services et en contrôlant les communications.

Dans ce scénario, j'interviens en tant que **technicien d'intégration réseau**. Je suis chargé de préparer l'architecture, de configurer les équipements, de mettre en service les services réseau, de vérifier la sécurité et de documenter la livraison.

> **Périmètre du laboratoire :** toutes les opérations sont réalisées dans **Cisco Packet Tracer**. Les équipements, postes et connexions sont simulés. Aucun câblage ni matériel physique n'est nécessaire.

## Cahier des charges général

Le document de référence présente les besoins de NOVATECH, les contraintes techniques, les équipements virtuels disponibles, les réseaux à prévoir et les critères de réussite.

**[Consulter le cahier des charges global](https://github.com/mansartdavid/Private/blob/main/TP/Integration-Reseau/Cahier%20des%20Charges.md))**

Ce document est à consulter avant de commencer les cinq chapitres.

## Parcours du projet : les 5 chapitres

### 01 — Étude et conception

**[Ouvrir le chapitre 01 : Étude et conception](https://github.com/mansartdavid/Private/blob/main/TP/Integration-Reseau/TP%2004%20%E2%80%94%20Partie%2001%20%E2%80%94%20%C3%89tude%20et%20conception.md)**

Cette première phase consiste à analyser les besoins du client et à préparer une solution avant toute configuration.

- Étudier l'organisation des services de la PME.
- Concevoir la topologie logique du réseau.
- Élaborer le plan d'adressage IPv4 et la répartition des VLAN.
- Identifier les liaisons inter-équipements et les besoins de routage.
- Préparer la matrice des flux autorisés et interdits.

**Livrables attendus :** schéma réseau, plan d'adressage et justification des choix techniques.

### 02 — Intégration des équipements

**[Ouvrir le chapitre 02 : Intégration des équipements](https://github.com/mansartdavid/Private/blob/main/TP/Integration-Reseau/TP%2004%20%E2%80%94%20Partie%2002%20%E2%80%94%20Int%C3%A9gration%20des%20%C3%A9quipements.md)**

Cette phase transforme l'architecture conçue en une infrastructure fonctionnelle dans le simulateur.

- Déployer les équipements virtuels et organiser les connexions simulées.
- Appliquer une convention de nommage cohérente.
- Créer et répartir les VLAN sur les commutateurs.
- Configurer les ports d'accès et les liaisons trunk.
- Contrôler la segmentation et sauvegarder les premières configurations.

**Livrables attendus :** projet Packet Tracer et preuves de configuration des VLAN.

### 03 — Routage et services réseau

**[Ouvrir le chapitre 03 : Routage et services réseau](https://github.com/mansartdavid/Private/blob/main/TP/Integration-Reseau/TP%2004%20%E2%80%94%20Partie%2003%20%E2%80%94%20Routage%20et%20services%20r%C3%A9seau.md)**

L'objectif est de rendre les ressources de NOVATECH accessibles aux utilisateurs autorisés.

- Mettre en œuvre le routage inter-VLAN.
- Déployer l'adressage automatique DHCP.
- Configurer les adresses fixes des serveurs.
- Mettre en place le DNS interne et l'intranet HTTP.
- Tester les communications et l'accès à un réseau externe fictif.

**Livrables attendus :** services fonctionnels, tests de connectivité et captures de validation.

### 04 — Sécurisation et administration

**[Ouvrir le chapitre 04 : Sécurisation et administration]([TP04-04-Securisation-et-Administration.md](https://github.com/mansartdavid/Private/blob/main/TP/Integration-Reseau/TP%2004%20%E2%80%94%20Partie%2004%20%E2%80%94%20S%C3%A9curisation%20et%20administration.md))**

Cette étape vise à contrôler les accès sans interrompre les services légitimes.

- Définir et appliquer les règles de filtrage réseau.
- Restreindre les communications entre certains VLAN.
- Isoler le réseau invité des ressources internes.
- Configurer l'administration distante en SSH.
- Tester les accès autorisés et les accès refusés.

**Livrables attendus :** matrice de sécurité vérifiée et preuves des restrictions appliquées.

### 05 — Recette, diagnostic et livraison

**[Ouvrir le chapitre 05 : Recette, diagnostic et livraison](https://github.com/mansartdavid/Private/blob/main/TP/Integration-Reseau/TP%2004%20%E2%80%94%20Partie%2005%20%E2%80%94%20Recette%2C%20diagnostic%20et%20livraison.md)**

La dernière phase consiste à valider l'ensemble de l'infrastructure et à préparer sa remise au client.

- Réaliser les tests de recette fonctionnelle et de sécurité.
- Comparer les résultats observés au cahier des charges.
- Mener un diagnostic sur un incident simulé.
- Sauvegarder les configurations et le projet Packet Tracer.
- Constituer le dossier technique de livraison.

**Livrables attendus :** tableau de recette, compte rendu d'intervention, dossier de preuves et projet final.

## Organisation des documents

```text
Integration-Reseau/
├── README.md
├── TP04-00-Cahier-des-Charges-Global.md
├── TP04-01-Etude-et-Conception.md
├── TP04-02-Integration-des-Equipements.md
├── TP04-03-Routage-et-Services-Reseau.md
├── TP04-04-Securisation-et-Administration.md
└── TP04-05-Recette-Diagnostic-et-Livraison.md
```

Les liens ci-dessus sont **relatifs** : ils fonctionnent directement dans GitHub lorsque les fichiers portent ces noms et sont placés dans le même dossier que ce README.

## Finalité pédagogique

Ce projet me permet de mettre en pratique les compétences d'un technicien d'intégration réseau : **analyser, concevoir, déployer, sécuriser, tester et documenter** une infrastructure répondant à un besoin client.
