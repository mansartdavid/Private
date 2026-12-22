# TP Cisco Packet Tracer n°01 — Services réseau d'une PME

**Niveau :** Intermédiaire (TSSR)  
**Durée indicative :** 2 à 3 heures  
**Thèmes :** VLAN, routage inter-VLAN, DHCP, relais DHCP, DNS, HTTP  
**Mode :** Énoncé uniquement, sans corrigé

## 1. Mise en situation

Tu es technicien systèmes et réseaux chez **Tyria Informatique**, une PME disposant de deux services :

- **Administration** : postes administratifs ;
- **Technique** : postes des techniciens.

L'entreprise souhaite centraliser ses services réseau sur un serveur unique et héberger une page intranet accessible par son nom DNS.

**Mission :** déployer l'infrastructure dans Cisco Packet Tracer, configurer les services et démontrer leur fonctionnement.

## 2. Topologie à reproduire

```text
                         +----------------+
                         |   R1 (2911)    |
                         |     G0/0       |
                         +-------+--------+
                                 |
                            Trunk 802.1Q
                                 |
                              G0/1
                         +-------+--------+
                         |   SW1 (2960)   |
                         +--+-----+-----+-+
                            |     |     |
                         Fa0/1  Fa0/2  Fa0/3
                            |     |     |
                         PC-ADM PC-TECH SRV-01
                         VLAN10 VLAN20  VLAN30
```

### Matériel

| Quantité | Équipement | Nom |
|---:|---|---|
| 1 | Routeur Cisco 2911 | R1 |
| 1 | Switch Cisco 2960 | SW1 |
| 2 | PC-PT | PC-ADM, PC-TECH |
| 1 | Server-PT | SRV-01 |

Utiliser des **câbles cuivre droits**.

| Liaison | Interfaces |
|---|---|
| R1 → SW1 | G0/0 → G0/1 |
| PC-ADM → SW1 | Fa0 → Fa0/1 |
| PC-TECH → SW1 | Fa0 → Fa0/2 |
| SRV-01 → SW1 | Fa0 → Fa0/3 |

## 3. Plan d'adressage imposé

| VLAN | Service | Réseau | Passerelle |
|---:|---|---|---|
| 10 | Administration | `192.168.10.0/24` | `192.168.10.1` |
| 20 | Technique | `192.168.20.0/24` | `192.168.20.1` |
| 30 | Serveurs | `192.168.30.0/24` | `192.168.30.1` |

### Serveur central SRV-01

| Paramètre | Valeur |
|---|---|
| IPv4 statique | `192.168.30.10` |
| Masque | `255.255.255.0` |
| Passerelle | `192.168.30.1` |
| DNS | `192.168.30.10` |

Les **deux PC clients** doivent recevoir leur configuration IPv4 automatiquement par DHCP.

## 4. Travail demandé

### Mission 1 — Infrastructure réseau

- [ ] Nommer les équipements R1, SW1 et SRV-01.
- [ ] Créer les VLAN 10, 20 et 30.
- [ ] Affecter les ports du switch aux VLAN correspondants.
- [ ] Configurer la liaison trunk entre R1 et SW1.
- [ ] Assurer le routage inter-VLAN.

### Mission 2 — Service DHCP

- [ ] Activer le service DHCP **sur SRV-01**, pas sur le routeur.
- [ ] Créer le pool **ADMIN** : `192.168.10.100` à `192.168.10.149` (50 adresses).
- [ ] Créer le pool **TECH** : `192.168.20.100` à `192.168.20.149` (50 adresses).
- [ ] Distribuer à chaque client le bon masque, la bonne passerelle et le serveur DNS `192.168.30.10`.
- [ ] Permettre aux requêtes DHCP des VLAN clients d'atteindre le serveur du VLAN 30.

### Mission 3 — Service DNS

- [ ] Activer le service DNS sur SRV-01.
- [ ] Créer l'enregistrement **A** `intranet.tyria.test` → `192.168.30.10`.
- [ ] Créer l'enregistrement **A** `serveur.tyria.test` → `192.168.30.10`.
- [ ] Vérifier la résolution des deux noms depuis les deux PC.

### Mission 4 — Service HTTP

- [ ] Activer HTTP sur SRV-01.
- [ ] Personnaliser la page d'accueil avec le texte : **Bienvenue sur l'intranet de Tyria Informatique**.
- [ ] Rendre la page accessible depuis les deux VLAN clients par son nom DNS.

### Mission 5 — Validation

- [ ] Contrôler l'adressage automatique des deux PC.
- [ ] Tester les passerelles et la connectivité inter-VLAN.
- [ ] Tester les deux noms DNS.
- [ ] Ouvrir la page intranet depuis les deux PC.
- [ ] Enregistrer la configuration des équipements et le projet Packet Tracer.

## 5. Tests de recette

| Test | Résultat attendu |
|---|---|
| `ipconfig /all` sur PC-ADM | IPv4 entre `192.168.10.100` et `192.168.10.149`, masque `/24`, passerelle `192.168.10.1`, DNS `192.168.30.10` |
| `ipconfig /all` sur PC-TECH | IPv4 entre `192.168.20.100` et `192.168.20.149`, masque `/24`, passerelle `192.168.20.1`, DNS `192.168.30.10` |
| `ping 192.168.30.10` depuis les deux PC | Réponses reçues |
| `ping 192.168.20.1` depuis PC-ADM | Réponses reçues |
| `nslookup intranet.tyria.test` | Résolution vers `192.168.30.10` |
| `nslookup serveur.tyria.test` | Résolution vers `192.168.30.10` |
| Navigateur : `http://intranet.tyria.test` | Page personnalisée visible depuis les deux PC |

> **Observation :** utiliser le mode **Simulation** de Packet Tracer pour observer les échanges DHCP (DORA), les requêtes DNS et le trafic HTTP.

### Tableau de résultats à compléter

| Test | Réussi / Échoué | Observation ou capture |
|---|---|---|
| DHCP PC-ADM | | |
| DHCP PC-TECH | | |
| Ping serveur depuis PC-ADM | | |
| Ping serveur depuis PC-TECH | | |
| Ping inter-VLAN | | |
| DNS intranet | | |
| DNS serveur | | |
| HTTP PC-ADM | | |
| HTTP PC-TECH | | |

## 6. Bonus facultatif — Dépannage

Une fois le réseau opérationnel, provoquer volontairement **un incident à la fois**, puis revenir à l'état fonctionnel avant le suivant :

1. Configurer une mauvaise passerelle dans le pool DHCP TECH.
2. Configurer une mauvaise adresse IPv4 pour `intranet.tyria.test`.
3. Désactiver le service HTTP sur SRV-01.

Pour chaque incident, documenter :

- le symptôme observé ;
- la cause identifiée ;
- le test de diagnostic ;
- la correction appliquée.

## 7. Livrables attendus

- **`TP01_Tyria_Services_Reseau.pkt`** : projet Cisco Packet Tracer fonctionnel.
- **`TP01_Compte_Rendu.md`** : captures, résultats, difficultés rencontrées et solutions trouvées.

**Rangement suggéré :** `T:\01 - Cours\CISCO TP\TP01_DHCP_DNS_HTTP\`

## 8. Critère de réussite

Les deux PC doivent obtenir automatiquement leur configuration réseau, communiquer avec le serveur et ouvrir l'intranet par son **nom DNS**.

**Aucun corrigé ni commande de configuration n'est fourni dans cet énoncé.**
