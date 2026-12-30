# TP Cisco Packet Tracer n°03 — Tyria Informatique

## Extension et sécurisation d'un réseau de PME

**Niveau :** Intermédiaire + (TSSR)  
**Durée indicative :** 3 à 4 heures  
**Outil :** Cisco Packet Tracer  
**Mode :** Énoncé uniquement, sans corrigé ni commandes prêtes à copier.

## 1. Mise en situation

Tyria Informatique s'agrandit. L'entreprise dispose désormais de deux espaces de travail, d'un service Administration, d'un service Technique et d'une salle serveur.

La direction te confie la reconstruction de l'infrastructure depuis zéro, la centralisation des services et l'amélioration de la sécurité du réseau.

**Objectif :** livrer une infrastructure fonctionnelle, documentée et testée.

## 2. Matériel à installer

| Équipement | Quantité | Nommage |
| --- | ---: | --- |
| Routeur Cisco 2911 | 1 | R1 |
| Switch Cisco 2960 | 2 | SW1, SW2 |
| PC administratifs | 2 | PC-ADM1, PC-ADM2 |
| PC techniques | 2 | PC-TECH1, PC-TECH2 |
| Serveur | 1 | SRV-01 |
| Imprimante | 1 | IMP-01 |

### Topologie logique indicative

```text
                       +---------+
                       | SRV-01  |
                       +----+----+
                            |
+------+      +------+      |       +------+
|  R1  +------+ SW1  +------+-------+ SW2  |
+------+      +--+---+              +--+---+
                 |                     |
          PC-ADM1 / PC-ADM2     PC-TECH1 / PC-TECH2
                                       |
                                     IMP-01
```

Ce schéma indique les relations logiques, pas les ports physiques exacts. Tu dois choisir les ports, câbler les équipements et documenter tes choix. Répartis les postes entre les switches en respectant les VLAN.

## 3. Plan d'adressage imposé

| VLAN | Service | Réseau | Passerelle |
| ---: | --- | --- | --- |
| 10 | ADMIN | `192.168.10.0/24` | `192.168.10.1` |
| 20 | TECH | `192.168.20.0/24` | `192.168.20.1` |
| 30 | SERVEURS | `192.168.30.0/24` | `192.168.30.1` |
| 40 | IMPRESSION | `192.168.40.0/24` | `192.168.40.1` |

**Adresses fixes :**

- SRV-01 : `192.168.30.10/24`
- IMP-01 : `192.168.40.20/24`
- Serveur DNS : `192.168.30.10`

**Plages DHCP :**

- ADMIN : `192.168.10.100` à `192.168.10.149` (50 adresses)
- TECH : `192.168.20.100` à `192.168.20.149` (50 adresses)

Les équipements fixes ne doivent pas recevoir d'adresse par DHCP. Les postes clients doivent être configurés en DHCP.

## 4. Missions à réaliser

### Mission A — Infrastructure physique

- [ ] Placer et nommer tous les équipements.
- [ ] Réaliser le câblage entre R1, SW1, SW2 et les terminaux.
- [ ] Documenter les ports et les types de câbles utilisés.

### Mission B — VLAN et trunk

- [ ] Créer et nommer les quatre VLAN sur les switches concernés.
- [ ] Affecter chaque port d'accès au VLAN approprié.
- [ ] Configurer les liaisons trunk nécessaires.
- [ ] Vérifier les VLAN autorisés et actifs sur chaque trunk.

### Mission C — Routage inter-VLAN

- [ ] Configurer R1 en Router-on-a-Stick.
- [ ] Attribuer les quatre passerelles IPv4.
- [ ] Vérifier les interfaces et la communication entre réseaux.

### Mission D — DHCP centralisé

- [ ] Activer DHCP sur SRV-01 uniquement.
- [ ] Créer les pools ADMIN et TECH.
- [ ] Configurer les relais DHCP nécessaires.
- [ ] Vérifier les adresses, masques, passerelles et DNS reçus par les quatre PC.

### Mission E — DNS et HTTP

- [ ] Créer les enregistrements A `intranet.tyria.test` et `serveur.tyria.test` vers `192.168.30.10`.
- [ ] Activer HTTP et personnaliser la page d'accueil avec « Bienvenue sur l'intranet de Tyria Informatique. »
- [ ] Vérifier l'accès à l'intranet depuis les quatre PC.

### Mission F — Sécurisation et dépannage

- [ ] Désactiver les ports inutilisés des switches.
- [ ] Vérifier qu'aucun terminal n'est affecté au mauvais VLAN.
- [ ] Tester les communications autorisées.
- [ ] Simuler une erreur de configuration sur un port, la diagnostiquer et la corriger.
- [ ] Documenter l'erreur, sa cause et la solution.

## 5. Tests de recette obligatoires

| Test | Résultat attendu | Validation |
| --- | --- | --- |
| DHCP sur PC-ADM1 et PC-ADM2 | Adresse dans la plage du VLAN 10 | - [ ] |
| DHCP sur PC-TECH1 et PC-TECH2 | Adresse dans la plage du VLAN 20 | - [ ] |
| Ping vers les passerelles respectives | Réussi | - [ ] |
| Ping vers SRV-01 depuis les deux services | Réussi | - [ ] |
| Ping vers IMP-01 depuis les deux services | Réussi | - [ ] |
| Résolution de `intranet.tyria.test` | `192.168.30.10` | - [ ] |
| Accès HTTP depuis les quatre PC | Page intranet visible | - [ ] |
| Ports inutilisés | Désactivés | - [ ] |

## 6. Livrables

- [ ] Fichier Packet Tracer `.pkt` sauvegardé.
- [ ] Tableau de câblage complet.
- [ ] Tableau d'adressage IPv4.
- [ ] Résultats des tests de recette.
- [ ] Court compte rendu de dépannage : symptôme, diagnostic, correction, vérification.

## 7. Bonus facultatif — Contrôle d'accès

Après validation de toutes les missions, applique une restriction :

> Les postes TECH doivent pouvoir accéder au serveur et à l'imprimante, mais ne doivent plus pouvoir joindre les postes ADMIN.

Tu devras découvrir comment mettre en œuvre cette politique à l'aide d'une **ACL**, sans interrompre DHCP, DNS ou HTTP. Le bonus ne doit pas être commencé avant la validation du fonctionnement normal du réseau.

## 8. Règles du TP

1. Commencer dans un fichier Packet Tracer vierge.
2. Ne pas réutiliser les configurations du TP n°02.
3. Vérifier chaque mission avant de poursuivre.
4. Conserver des preuves de fonctionnement et de dépannage.
5. Ne pas consulter de corrigé avant d'avoir tenté le diagnostic.

**Fin du TP n°03 — Tyria Informatique**
