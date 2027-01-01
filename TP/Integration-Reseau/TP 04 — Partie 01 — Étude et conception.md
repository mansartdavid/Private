# TP 04 — Partie 01 — Étude et conception

> **Formation :** TSSR  
> **Projet :** NOVATECH, PME fictive de 30 collaborateurs  
> **Rôle :** Technicien d’intégration réseau chez NetSys Solutions  
> **Environnement :** Cisco Packet Tracer, 100 % virtuel  
> **Consigne :** aucune solution ni commande de correction fournie à l’avance.

**Règle de progression :** réalise cette partie, conserve tes preuves et fais valider tes résultats avant de passer à la suivante. Aucune intervention ni aucun câblage physique.

## Situation
Le client demande un réseau segmenté pour ses services. Avant toute configuration, tu dois produire une proposition d’architecture logique exploitable par un autre technicien.

## Cahier des charges
| Service | VLAN | Effectif | Sous-réseau |
| --- | ---: | ---: | --- |
| Direction | 10 | 3 | `192.168.10.0/24` |
| Administration | 20 | 7 | `192.168.20.0/24` |
| Technique | 30 | 12 | `192.168.30.0/24` |
| Commercial | 40 | 8 | `192.168.40.0/24` |
| Serveurs | 50 | 2 | `192.168.50.0/24` |
| Management | 99 | Équipements réseau | `192.168.99.0/24` |

Prévoir un VLAN invité distinct et un réseau externe fictif.

## Ressources simulées
- 2 routeurs Cisco, 3 commutateurs 2960, 2 serveurs, 8 PC de test et éventuellement 1 point d’accès Wi-Fi simulé.
- Les 8 PC représentent les services, pas chacun des 30 salariés.

## Travail demandé
- [ ] Dessiner la topologie logique dans Packet Tracer.
- [ ] Identifier le rôle de chaque équipement et répartir les PC de test.
- [ ] Choisir les modèles et interfaces compatibles avec ta version de Packet Tracer.
- [ ] Préparer le plan IP : passerelles, adresses fixes, plages DHCP, exclusions.
- [ ] Définir le VLAN et le sous-réseau invités.
- [ ] Choisir et justifier la méthode de routage inter-VLAN.
- [ ] Identifier les liens qui devront transporter plusieurs VLAN.
- [ ] Concevoir une matrice des flux : Commercial → Direction interdit ; Invités → réseau interne interdit ; administration SSH réservée au Management ; accès à l’intranet pour les services autorisés.

## Livrables
1. Schéma de topologie annoté.
2. Tableau d’adressage complet.
3. Matrice des communications autorisées/interdites.
4. Court paragraphe justifiant les choix techniques.

## Capture conseillée
`01-topologie.png` : vue globale annotée, une fois la conception terminée.

## Validation avant la partie 02
- [ ] Chaque VLAN possède son sous-réseau.
- [ ] Le plan IP ne présente pas de chevauchement.
- [ ] Les services et les liaisons sont identifiables.
- [ ] Les besoins de sécurité sont explicités.
