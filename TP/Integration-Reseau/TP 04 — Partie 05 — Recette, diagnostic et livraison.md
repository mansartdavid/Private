# TP 04 — Partie 05 — Recette, diagnostic et livraison

> **Formation :** TSSR  
> **Projet :** NOVATECH, PME fictive de 30 collaborateurs  
> **Rôle :** Technicien d’intégration réseau chez NetSys Solutions  
> **Environnement :** Cisco Packet Tracer, 100 % virtuel  
> **Consigne :** aucune solution ni commande de correction fournie à l’avance.

**Règle de progression :** réalise cette partie, conserve tes preuves et fais valider tes résultats avant de passer à la suivante. Aucune intervention ni aucun câblage physique.

## Situation
L’intégration est terminée. Tu dois prouver au client que la solution répond au cahier des charges, puis livrer un dossier réutilisable par le support.

## Prérequis
Parties 01 à 04 validées et fichier `.pkt` sauvegardé.

## Mission A — Recette finale
- [ ] Reprendre tous les besoins du cahier des charges.
- [ ] Vérifier la topologie, les VLAN et les passerelles.
- [ ] Vérifier DHCP, DNS et HTTP.
- [ ] Tester les communications autorisées et interdites.
- [ ] Vérifier SSH depuis le VLAN Management et son refus ailleurs.
- [ ] Vérifier le réseau externe fictif.
- [ ] Consigner chaque résultat attendu, observé et sa conformité.

| ID | Vérification | Attendu | Observé | Statut |
| --- | --- | --- | --- | --- |
| R01 | VLAN et ports | Conformes au plan | | ☐ |
| R02 | DHCP | Paramètres corrects | | ☐ |
| R03 | DNS et intranet | Fonctionnels | | ☐ |
| R04 | Restrictions inter-VLAN | Conformes à la matrice | | ☐ |
| R05 | SSH | Limité au Management | | ☐ |
| R06 | Réseau externe simulé | Conforme au plan | | ☐ |

## Mission B — Incident à diagnostiquer
**Ticket fictif :** « Un poste Technique n’accède plus à l’intranet alors que les autres postes y accèdent. »

- [ ] Décrire les symptômes et l’impact.
- [ ] Établir une méthode de diagnostic par étapes.
- [ ] Recueillir les observations (IP, passerelle, DNS, connectivité, HTTP, etc.).
- [ ] Identifier la cause si une panne a été introduite.
- [ ] Corriger la panne et refaire les tests.
- [ ] Rédiger un compte rendu d’incident.

**Important :** le ticket ne crée pas automatiquement une panne. Pour l’exercice, demander à un formateur ou à un tiers d’introduire une anomalie dans une **copie** du projet sans en révéler la cause. Sinon, présenter la procédure de diagnostic théorique sans inventer de résultat.

## Mission C — Livraison
- [ ] Enregistrer les configurations finales des équipements.
- [ ] Sauvegarder le projet `NOVATECH.pkt`.
- [ ] Finaliser le plan d’adressage et la matrice de flux.
- [ ] Produire le compte rendu d’intervention : contexte, actions, tests, incidents, limites, conclusion.
- [ ] Vérifier la lisibilité des captures et retirer les doublons.
- [ ] Vérifier qu’aucun vrai secret ou donnée personnelle n’est publié.

## Dossier de preuves conseillé
1. `01-topologie.png` — topologie logique annotée.
2. `02-vlan.png` — VLAN et ports.
3. `03-routage.png` — routage inter-VLAN.
4. `04-services.png` — DHCP et DNS.
5. `05-intranet.png` — HTTP par nom DNS.
6. `06-securite.png` — accès autorisé et refusé.

## Livrables finaux
- Fichier Packet Tracer `.pkt`.
- Plan d’adressage et matrice de flux.
- Tableau de recette renseigné.
- Compte rendu d’intervention et, le cas échéant, d’incident.
- Captures d’écran commentées.

## Bilan personnel
Réponds brièvement :
1. Quels choix techniques as-tu dû justifier ?
2. Quelles difficultés as-tu rencontrées et comment les as-tu résolues ?
3. Quelles compétences TSSR ce TP te permet-il d’illustrer dans ton dossier professionnel ?
