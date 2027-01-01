# TP 04 — Intégration d'une infrastructure réseau virtuelle

> **Formation :** TSSR — Technicien supérieur systèmes et réseaux  
> **Rôle :** Technicien d'intégration réseau  
> **Environnement :** Cisco Packet Tracer, exclusivement virtuel  
> **Durée indicative :** 5 à 8 heures  
> **Mode :** Mise en situation professionnelle, sans corrigé

## 1. Contexte professionnel

Tu interviens pour **NetSys Solutions**, prestataire informatique chargé de déployer le réseau de la PME fictive **NOVATECH**. Cette entreprise de 30 collaborateurs souhaite disposer d'un réseau segmenté, de services internes et d'un accès simulé à un réseau externe.

Ton responsable te confie la conception, l'intégration, la sécurisation, la recette et la documentation de cette infrastructure **dans Cisco Packet Tracer**.

**Périmètre :** aucun équipement ni câblage physique. Les liaisons dessinées et configurées dans Packet Tracer sont uniquement simulées. VMware n'est pas nécessaire pour ce TP.

## 2. Objectifs

À l'issue du TP, tu dois pouvoir :

- Analyser un cahier des charges et proposer une architecture logique.
- Définir un plan d'adressage et segmenter le réseau en VLAN.
- Configurer les commutateurs, les trunks et le routage inter-VLAN.
- Déployer les services DHCP, DNS et HTTP simulés.
- Mettre en place des restrictions d'accès et une administration sécurisée.
- Réaliser une recette, diagnostiquer les anomalies et documenter la livraison.

## 3. Ressources virtuelles disponibles

| Équipement simulé | Quantité | Usage |
| --- | ---: | --- |
| Routeurs Cisco compatibles Packet Tracer | 2 | Réseau interne et réseau externe simulé |
| Commutateurs Cisco 2960 | 3 | Accès aux différents services |
| Serveurs Packet Tracer | 2 | DNS, HTTP et autres services selon conception |
| PC Packet Tracer | 8 | Postes de validation répartis entre services |
| Point d'accès Wi-Fi simulé | 1 | Réseau invité, si compatible avec les fonctions requises |

> Les 8 PC sont des postes de test représentatifs des 30 collaborateurs. Le choix précis des modèles et interfaces doit être compatible avec la version de Packet Tracer utilisée.

## 4. Cahier des charges

### 4.1 Segmentation imposée

| Service | VLAN | Effectif | Réseau |
| --- | ---: | ---: | --- |
| Direction | 10 | 3 | `192.168.10.0/24` |
| Administration | 20 | 7 | `192.168.20.0/24` |
| Technique | 30 | 12 | `192.168.30.0/24` |
| Commercial | 40 | 8 | `192.168.40.0/24` |
| Serveurs | 50 | 2 | `192.168.50.0/24` |
| Management | 99 | Équipements réseau | `192.168.99.0/24` |

Le réseau invité doit utiliser un **VLAN et un sous-réseau distincts**, à choisir et à justifier.

### 4.2 Exigences fonctionnelles

1. Les postes obtiennent automatiquement leurs paramètres IP, sauf exceptions justifiées.
2. Les serveurs disposent d'adresses fixes.
3. Les utilisateurs autorisés accèdent à un intranet via le nom `intranet.novatech.local`.
4. Les VLAN communiquent uniquement selon les règles définies.
5. Le réseau invité ne peut pas accéder aux réseaux internes.
6. Les équipements réseau sont administrables en SSH depuis le VLAN Management uniquement.
7. Un second routeur représente un réseau externe fictif ; son plan IP est à concevoir.
8. Les configurations et les résultats des tests doivent être sauvegardés.

### 4.3 Politique d'accès minimale

- **Commercial → Direction :** interdit.
- **Invités → réseaux internes :** interdit.
- **Management → équipements réseau en SSH :** autorisé.
- **Autres VLAN → administration des équipements :** interdit.
- **Services internes → intranet :** autorisé pour les services métiers, sauf restriction motivée.

Toutes les autres communications doivent être explicitées dans une matrice de flux avant configuration. Les règles de filtrage ne doivent pas empêcher les services nécessaires au fonctionnement du réseau.

## 5. Missions

### Mission 1 — Étude et conception

- [ ] Dessiner la topologie logique dans Packet Tracer.
- [ ] Répartir les 8 postes de test entre les services.
- [ ] Choisir les interfaces et les connexions simulées.
- [ ] Définir les passerelles, adresses fixes et plages DHCP.
- [ ] Choisir la méthode de routage inter-VLAN et la justifier.
- [ ] Définir le VLAN invité et le réseau externe.
- [ ] Préparer une matrice des flux autorisés/interdits.

**Livrables :** capture de la topologie, plan IP et matrice de flux.

**Point de contrôle :** faire valider la conception avant de commencer les configurations.

### Mission 2 — Intégration des équipements

- [ ] Nommer les équipements de façon cohérente.
- [ ] Créer les VLAN nécessaires sur les commutateurs concernés.
- [ ] Affecter les ports d'accès aux VLAN.
- [ ] Configurer les liaisons trunk nécessaires.
- [ ] Configurer les interfaces et passerelles retenues.
- [ ] Vérifier l'état des interfaces et la présence des VLAN.

**Livrable :** infrastructure logique fonctionnelle, avec preuves de configuration.

### Mission 3 — Déploiement des services

- [ ] Mettre en œuvre le routage inter-VLAN.
- [ ] Configurer le DHCP et les exclusions nécessaires.
- [ ] Configurer les adresses fixes des serveurs.
- [ ] Configurer le service DNS.
- [ ] Publier une page HTTP d'accueil NOVATECH.
- [ ] Vérifier l'accès à l'intranet par nom DNS depuis les postes autorisés.
- [ ] Tester l'accès au réseau externe fictif selon la conception retenue.

**Livrable :** tableau des services et tests de fonctionnement.

### Mission 4 — Sécurisation et administration

- [ ] Mettre en place les règles de filtrage prévues.
- [ ] Bloquer Commercial → Direction sans perturber les flux autorisés.
- [ ] Isoler le VLAN invité des réseaux internes.
- [ ] Configurer SSH sur les équipements compatibles.
- [ ] Restreindre les accès d'administration au VLAN 99.
- [ ] Désactiver les ports inutilisés.
- [ ] Vérifier les refus d'accès aussi bien que les accès autorisés.

**Livrable :** matrice de tests de sécurité renseignée.

> Si une fonctionnalité Wi-Fi ou de sécurité n'est pas correctement simulée par la version de Packet Tracer, documenter la limite et démontrer la segmentation sur un poste invité filaire **simulé** dans le VLAN invité. Aucun matériel réel n'est requis.

### Mission 5 — Recette, diagnostic et livraison

- [ ] Vérifier l'adressage de chaque poste de test.
- [ ] Tester les communications intra-VLAN et inter-VLAN autorisées.
- [ ] Tester les communications interdites.
- [ ] Tester DNS, HTTP, DHCP et SSH.
- [ ] Vérifier la connectivité au réseau externe simulé.
- [ ] Enregistrer les configurations des équipements.
- [ ] Sauvegarder le projet `.pkt`.
- [ ] Rédiger un compte rendu d'intervention.

**Livrables :** fichier `.pkt`, dossier de recette, captures et bilan.

## 6. Tableau de recette à compléter

| ID | Test | Résultat attendu | Résultat obtenu | Statut |
| --- | --- | --- | --- | --- |
| T01 | Attribution DHCP sur un PC Administration | Adresse du bon sous-réseau | À renseigner | ☐ |
| T02 | Résolution de `intranet.novatech.local` | Résolution correcte | À renseigner | ☐ |
| T03 | Accès HTTP à l'intranet depuis Technique | Autorisé | À renseigner | ☐ |
| T04 | Accès Commercial → Direction | Refusé | À renseigner | ☐ |
| T05 | Accès Invité → Serveurs | Refusé | À renseigner | ☐ |
| T06 | SSH depuis Management | Autorisé | À renseigner | ☐ |
| T07 | SSH depuis Commercial | Refusé | À renseigner | ☐ |
| T08 | Accès au réseau externe fictif | Selon matrice de flux | À renseigner | ☐ |

## 7. Captures d'écran recommandées

Prendre les captures **après validation de chaque étape**, plutôt qu'à chaque commande.

1. **Topologie finale annotée** : équipements, VLAN et liaisons simulées.
2. **Segmentation** : vue des VLAN et des affectations de ports.
3. **Routage** : preuve du fonctionnement inter-VLAN.
4. **DHCP et DNS** : configuration IP d'un poste et résolution de nom.
5. **Intranet** : page HTTP ouverte depuis un poste autorisé.
6. **Sécurité** : tests d'accès autorisé et refusé.

Nommer les images de manière cohérente, par exemple `01-topologie.png`, `02-vlan.png`, etc.

## 8. Incident de maintenance (à traiter après la recette)

Le support reçoit un ticket :

> « Un poste du service Technique n'accède plus à l'intranet, alors que les autres postes y accèdent. »

**Travail demandé :**

- [ ] Recueillir les symptômes.
- [ ] Proposer un ordre de diagnostic logique.
- [ ] Vérifier successivement les couches et services pertinents.
- [ ] Identifier la cause **si une panne a été introduite**.
- [ ] Corriger sans perturber les autres utilisateurs.
- [ ] Rédiger un mini-rapport d'incident.

**Note :** ce ticket est un scénario de diagnostic. Pour le rendre réellement reproductible, ton formateur ou ton responsable devra introduire une panne dans une copie du projet, sans t'en révéler la cause.

## 9. Dossier de livraison GitHub

Organisation suggérée :

```text
TP04-Integration-Reseau/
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

Ne pas publier de vrais mots de passe ni de données personnelles. Utiliser uniquement des identifiants fictifs pour ce laboratoire.

## 10. Critères d'évaluation

| Domaine | Points |
| --- | ---: |
| Analyse, topologie et adressage | 20 |
| VLAN et intégration logique | 20 |
| Routage et services réseau | 25 |
| Sécurisation et administration | 15 |
| Recette, diagnostic et documentation | 20 |
| **Total** | **100** |

## 11. Règles du TP

- **Aucun corrigé fourni à l'avance.** Tu dois chercher, tester et justifier tes choix.
- Travail entièrement réalisé **dans un environnement simulé**.
- Chaque mission doit être validée avant la suivante.
- En cas d'échec d'un test, noter l'observation et la correction apportée.
- Le dossier final doit permettre à un autre technicien de comprendre et reprendre ton travail.

**Première étape :** réalise la **Mission 1**, puis présente ta topologie et ton plan IP pour validation.
