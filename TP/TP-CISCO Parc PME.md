# TP n°01 — Création d'un parc informatique de PME

**Cisco Packet Tracer | Formation TSSR | Niveau débutant progressif → intermédiaire**  
**Durée indicative :** 2 à 3 heures  
**Thèmes :** topologie, IPv4, masque, passerelle, DHCP, DNS, HTTP, tests et dépannage  
**Corrigé :** non inclus. Le TP donne les consignes et les points de contrôle, pas une configuration prête à copier.

## 1. Contexte professionnel

Tu es technicien systèmes et réseaux chez **Tyria Informatique**. L'entreprise vient d'ouvrir un petit bureau. Tu dois mettre en service un réseau local pour quatre employés, une imprimante et un serveur central.

L'entreprise demande :

- un réseau local fonctionnel, avec des équipements correctement nommés ;
- une configuration IPv4 cohérente ;
- des postes clients configurés automatiquement par DHCP ;
- une résolution de noms DNS interne ;
- une page intranet accessible depuis tous les postes ;
- une documentation et des tests de recette.

> **Périmètre :** un seul réseau IPv4, **sans VLAN** et **sans connexion Internet simulée**. Le routeur représente la passerelle du LAN. Le routage vers Internet n'est pas demandé.

## 2. Matériel à placer

| Quantité | Type Packet Tracer | Nom |
|---:|---|---|
| 1 | Router 2911 | R1 |
| 2 | Switch 2960-24TT | SW1, SW2 |
| 4 | PC-PT | PC-ADM1, PC-ADM2, PC-TECH1, PC-TECH2 |
| 1 | Server-PT | SRV-01 |
| 1 | Printer-PT | IMP-01 |

### Topologie logique

```text
                  [R1 - 2911]
                       |
                  [SW1 - 2960] -------- [SW2 - 2960]
                   /    |    \           /    |    \
             SRV-01  ADM1   ADM2      TECH1 TECH2 IMP-01
```


**Remarque :** le dessin est schématique. Chaque équipement terminal est relié individuellement à un port du switch, jamais à un autre terminal.

### Câblage imposé

| Depuis | Interface | Vers | Interface |
|---|---|---|---|
| R1 | G0/0 | SW1 | G0/1 |
| SW1 | G0/2 | SW2 | G0/1 |
| SRV-01 | Fa0 | SW1 | Fa0/1 |
| PC-ADM1 | Fa0 | SW1 | Fa0/2 |
| PC-ADM2 | Fa0 | SW1 | Fa0/3 |
| PC-TECH1 | Fa0 | SW2 | Fa0/1 |
| PC-TECH2 | Fa0 | SW2 | Fa0/2 |
| IMP-01 | Fa0 | SW2 | Fa0/3 |

Utilise des câbles cuivre adaptés. Si un lien reste rouge, vérifie le câblage, l'alimentation et l'état administratif des interfaces avant de poursuivre.

## 3. Plan d'adressage

**Réseau :** `192.168.50.0/24`  
**Masque :** `255.255.255.0`  
**Passerelle :** `192.168.50.1`  
**Serveur DNS :** `192.168.50.10`

| Équipement | Mode | Adresse IPv4 | Passerelle | DNS |
|---|---|---|---|---|
| R1 / G0/0 | Statique | `192.168.50.1/24` | — | — |
| SRV-01 | Statique | `192.168.50.10/24` | `192.168.50.1` | `192.168.50.10` |
| IMP-01 | Statique | `192.168.50.20/24` | `192.168.50.1` | `192.168.50.10` |
| PC-ADM1 | DHCP | Automatique | DHCP | DHCP |
| PC-ADM2 | DHCP | Automatique | DHCP | DHCP |
| PC-TECH1 | DHCP | Automatique | DHCP | DHCP |
| PC-TECH2 | DHCP | Automatique | DHCP | DHCP |

**Plage DHCP imposée :** `192.168.50.100` à `192.168.50.149` (50 adresses maximum). Les adresses fixes `.1`, `.10` et `.20` sont hors de cette plage.

### Questions avant de commencer

1. Quelle est l'adresse réseau ?
2. Quelle est l'adresse de diffusion (broadcast) ?
3. Combien d'hôtes utilisables offre ce masque ?
4. Pourquoi le serveur et l'imprimante utilisent-ils des adresses fixes ?
5. Quelle différence existe entre la passerelle et le serveur DNS ?

## 4. Missions à réaliser

### Mission A — Construire le réseau

- [ ] Placer les huit équipements dans Packet Tracer.
- [ ] Renommer chaque équipement conformément au tableau.
- [ ] Effectuer le câblage selon les ports imposés.
- [ ] Vérifier que les connexions physiques sont actives.
- [ ] Enregistrer une première version du fichier `.pkt`.

**Point de contrôle A :** tous les liens doivent être opérationnels avant de passer à l'adressage.

### Mission B — Configurer les adresses fixes

- [ ] Configurer l'interface G0/0 du routeur avec l'adresse prévue.
- [ ] Vérifier que cette interface est activée.
- [ ] Configurer l'adresse statique de SRV-01.
- [ ] Configurer l'adresse statique de IMP-01.
- [ ] Vérifier le masque et la passerelle des équipements fixes.

**Point de contrôle B :** depuis SRV-01, tester `ping 192.168.50.1` et `ping 192.168.50.20`.

### Mission C — Déployer DHCP sur SRV-01

Le serveur **SRV-01** doit distribuer les paramètres IPv4. **Ne configure pas de pool DHCP sur R1** pour cet exercice.

- [ ] Activer le service DHCP sur SRV-01.
- [ ] Créer un pool nommé `LAN-TYRIA`.
- [ ] Renseigner l'adresse de début, le masque et le nombre maximal d'utilisateurs.
- [ ] Renseigner la passerelle `192.168.50.1`.
- [ ] Renseigner le serveur DNS `192.168.50.10`.
- [ ] Configurer les quatre PC en mode DHCP.
- [ ] Contrôler les baux reçus par les quatre PC.

**Point de contrôle C :** chaque PC doit obtenir une adresse différente dans la plage `.100` à `.149`, le bon masque, la bonne passerelle et le bon DNS.

### Mission D — Déployer DNS

- [ ] Activer DNS sur SRV-01.
- [ ] Créer un enregistrement **A** : `intranet.tyria.test` → `192.168.50.10`.
- [ ] Créer un enregistrement **A** : `serveur.tyria.test` → `192.168.50.10`.
- [ ] Tester la résolution des deux noms depuis PC-ADM1 et PC-TECH1.

**Point de contrôle D :** les deux noms doivent renvoyer l'adresse `192.168.50.10`.

### Mission E — Déployer HTTP

- [ ] Activer HTTP sur SRV-01.
- [ ] Modifier la page d'accueil pour afficher : **Bienvenue sur l'intranet de Tyria Informatique**.
- [ ] Ouvrir la page depuis un poste administratif.
- [ ] Ouvrir la même page depuis un poste technique.

**Point de contrôle E :** l'adresse `http://intranet.tyria.test` doit afficher la page personnalisée depuis les deux switchs.

### Mission F — Recette et documentation

- [ ] Tester le ping entre deux PC connectés à des switchs différents.
- [ ] Tester le ping vers R1, SRV-01 et IMP-01.
- [ ] Contrôler l'adressage et les options DHCP sur chaque PC.
- [ ] Vérifier les deux noms DNS.
- [ ] Vérifier l'intranet par nom DNS.
- [ ] Enregistrer les configurations et le fichier Packet Tracer.
- [ ] Compléter le tableau de recette ci-dessous.

## 5. Commandes utiles pour les tests (pas de corrigé)

Sur un PC Packet Tracer, via **Desktop → Command Prompt** :

```text
ipconfig
ipconfig /all
ping 192.168.50.1
ping 192.168.50.10
ping 192.168.50.20
nslookup intranet.tyria.test
nslookup serveur.tyria.test
```

Sur R1, dans l'onglet CLI :

```text
show ip interface brief
```

Utilise aussi le navigateur Web des PC pour tester `http://intranet.tyria.test`.

## 6. Tableau de recette à compléter

| Contrôle | Attendu | Résultat constaté | OK / KO |
|---|---|---|---|
| Lien R1–SW1 | Actif | | |
| Lien SW1–SW2 | Actif | | |
| SRV-01 → R1 | Ping réussi | | |
| IMP-01 → R1 | Ping réussi | | |
| PC-ADM1 DHCP | IP dans `.100`–`.149` | | |
| PC-ADM2 DHCP | IP dans `.100`–`.149` | | |
| PC-TECH1 DHCP | IP dans `.100`–`.149` | | |
| PC-TECH2 DHCP | IP dans `.100`–`.149` | | |
| PC-ADM1 → PC-TECH1 | Ping réussi | | |
| DNS `intranet.tyria.test` | `192.168.50.10` | | |
| DNS `serveur.tyria.test` | `192.168.50.10` | | |
| HTTP depuis PC-ADM1 | Page visible | | |
| HTTP depuis PC-TECH1 | Page visible | | |

## 7. Bonus dépannage

Après avoir enregistré une version **fonctionnelle** du TP, reproduis un incident à la fois, puis rétablis la configuration :

1. Désactive temporairement l'interface LAN de R1. Quel test échoue ? Quels échanges locaux continuent de fonctionner ?
2. Remplace volontairement l'adresse DNS distribuée par DHCP par une adresse erronée. Le ping par IP fonctionne-t-il encore ? Et l'accès à l'intranet par nom ?
3. Désactive HTTP sur SRV-01. Quelle différence observes-tu entre `ping` et l'ouverture du navigateur ?
4. Configure deux PC avec la même adresse statique. Quel problème peut apparaître ?

Pour chaque incident : **symptôme → hypothèse → test → cause → correction**.

## 8. Livrables

- `TP02_Parc_Tyria.pkt` : topologie et configuration fonctionnelles.
- `TP02_Compte_Rendu.md` : réponses aux questions, captures, tests, incidents et bilan personnel.

**Emplacement conseillé :** `T:\01 - Cours\CISCO TP\TP02_Parc_Tyria\`

## 9. Critères de réussite

Le TP est réussi lorsque :

1. Les équipements sont connectés et nommés correctement.
2. Les trois équipements fixes ont les adresses imposées.
3. Les quatre PC reçoivent leur configuration automatiquement.
4. Les communications locales fonctionnent entre les deux switchs.
5. Le DNS résout les deux noms internes.
6. L'intranet s'ouvre par nom DNS depuis les postes clients.
7. Tu peux expliquer **le rôle du switch, du routeur, du DHCP et du DNS**  
  
  
  
[RESULTAT OBTENU EN .pkt](https://github.com/mansartdavid/Private/blob/main/TP/TP-Cisco%20HOME.pkt) 

