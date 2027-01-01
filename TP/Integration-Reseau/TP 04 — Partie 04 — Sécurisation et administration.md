# TP 04 — Partie 04 — Sécurisation et administration

> **Formation :** TSSR  
> **Projet :** NOVATECH, PME fictive de 30 collaborateurs  
> **Rôle :** Technicien d’intégration réseau chez NetSys Solutions  
> **Environnement :** Cisco Packet Tracer, 100 % virtuel  
> **Consigne :** aucune solution ni commande de correction fournie à l’avance.

**Règle de progression :** réalise cette partie, conserve tes preuves et fais valider tes résultats avant de passer à la suivante. Aucune intervention ni aucun câblage physique.

## Situation
Le réseau fonctionne. Le client demande maintenant une segmentation des accès et une administration distante contrôlée.

## Prérequis
Parties 01 à 03 validées ; matrice de flux disponible.

## Politique de sécurité minimale
| Origine | Destination / service | Décision attendue |
| --- | --- | --- |
| Commercial | Direction | Refusé |
| Invités | Réseaux internes | Refusé |
| Management | Administration SSH des équipements | Autorisé |
| Autres VLAN | Administration SSH des équipements | Refusé |
| Services métiers autorisés | Intranet HTTP | Autorisé |

## Travail demandé
- [ ] Choisir où appliquer les règles de filtrage et justifier le choix.
- [ ] Configurer les ACL ou mécanismes compatibles avec la topologie.
- [ ] Interdire Commercial → Direction sans casser les flux nécessaires.
- [ ] Isoler le réseau invité des réseaux internes.
- [ ] Activer SSH sur les équipements compatibles.
- [ ] Restreindre l’administration au VLAN 99.
- [ ] Désactiver les interfaces inutilisées.
- [ ] Tester les communications refusées **et** les communications autorisées.
- [ ] Sauvegarder le projet.

> Si le Wi-Fi invité n’est pas suffisamment simulé par ta version de Packet Tracer, utilise un PC invité connecté **virtuellement** à un port du VLAN invité et documente cette adaptation.

## Matrice de recette à compléter
| Origine | Destination | Attendu | Observé | Conforme ? |
| --- | --- | --- | --- | --- |
| Commercial | Direction | Refus | | ☐ |
| Invité | Serveur interne | Refus | | ☐ |
| Management | SSH équipement | Autorisation | | ☐ |
| Commercial | SSH équipement | Refus | | ☐ |
| Technique | Intranet HTTP | Autorisation | | ☐ |

## Livrables
- Matrice de flux mise à jour.
- Tableau de tests de sécurité renseigné.
- Justification des règles et de leur emplacement.

## Capture conseillée
`06-securite.png` : preuve d’un accès autorisé et d’un accès refusé, avec légende.

## Validation avant la partie 05
- [ ] Les restrictions attendues sont vérifiées.
- [ ] Les services légitimes fonctionnent toujours.
- [ ] Les accès d’administration sont contrôlés.
- [ ] Les configurations sont sauvegardées.
