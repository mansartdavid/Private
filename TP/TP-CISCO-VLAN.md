# TP Cisco Packet Tracer n°02 — Services réseau d'une PME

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
- [ ] SCREEN TP-01 INFRA
- [ ] Créer les VLAN 10, 20 et 30.
- [ ] Affecter les ports du switch aux VLAN correspondants.
- [ ] Configurer la liaison trunk entre R1 et SW1.
- [ ] Assurer le routage inter-VLAN.
- [ ] SCREEN TP-01 VLAN TRUNK ROUTAGE

### Mission 2 — Service DHCP

- [ ] Activer le service DHCP **sur SRV-01**, pas sur le routeur.
- [ ] Créer le pool **ADMIN** : `192.168.10.100` à `192.168.10.149` (50 adresses).
- [ ] Créer le pool **TECH** : `192.168.20.100` à `192.168.20.149` (50 adresses).
- [ ] SCREEN POOL CONFIG
- [ ] Distribuer à chaque client le bon masque, la bonne passerelle et le serveur DNS `192.168.30.10`.
- [ ] Permettre aux requêtes DHCP des VLAN clients d'atteindre le serveur du VLAN 30.
- [ ] SCREEN DISTRI 

### Mission 3 — Service DNS

- [ ] Activer le service DNS sur SRV-01.
- [ ] Créer l'enregistrement **A** `intranet.tyria.test` → `192.168.30.10`.
- [ ] Créer l'enregistrement **A** `serveur.tyria.test` → `192.168.30.10`.
- [ ] Vérifier la résolution des deux noms depuis les deux PC.
- [ ] SCREEN NSLOOKUP

### Mission 4 — Service HTTP

- [ ] Activer HTTP sur SRV-01.
- [ ] Personnaliser la page d'accueil avec le texte : **Bienvenue sur l'intranet de Tyria Informatique**.
- [ ] Rendre la page accessible depuis les deux VLAN clients par son nom DNS.
- [ ] SCREEN DEUX PC, DEUX ADRESSES

### Mission 5 — Validation

- [ ] Contrôler l'adressage automatique des deux PC.
- [ ] Tester les passerelles et la connectivité inter-VLAN.
- [ ] SCREEN CONNECT
- [ ] Tester les deux noms DNS.
- [ ] Ouvrir la page intranet depuis les deux PC.
- [ ] Enregistrer la configuration des équipements et le projet Packet Tracer.



### Tableau de résultats à compléter

| Test | Réussi  |  Échoué |
|---|---|---|
| DHCP PC-ADM | X | |
| DHCP PC-TECH | X | |
| Ping serveur depuis PC-ADM | X | |
| Ping serveur depuis PC-TECH | X | |
| Ping inter-VLAN | X | |
| DNS intranet | X | |
| DNS serveur | X | |
| HTTP PC-ADM | X | |
| HTTP PC-TECH | X | |  
  
  
[RESULTAT OBTENU EN .pkt](https://github.com/mansartdavid/Private/blob/main/TP/TP-CISCO-VLAN.pkt)
