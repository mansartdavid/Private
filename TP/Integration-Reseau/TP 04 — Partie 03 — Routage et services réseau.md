# TP 04 — Partie 03 — Routage et services réseau

> **Formation :** TSSR  
> **Projet :** NOVATECH, PME fictive de 30 collaborateurs  
> **Rôle :** Technicien d’intégration réseau chez NetSys Solutions  
> **Environnement :** Cisco Packet Tracer, 100 % virtuel  
> **Consigne :** aucune solution ni commande de correction fournie à l’avance.

**Règle de progression :** réalise cette partie, conserve tes preuves et fais valider tes résultats avant de passer à la suivante. Aucune intervention ni aucun câblage physique.

## Situation
Les équipements sont intégrés. Les postes doivent maintenant communiquer selon les besoins métiers et accéder aux services internes.

## Prérequis
Parties 01 et 02 validées ; plan IP disponible.

## Exigences
- Adressage automatique des postes de travail.
- Adresses fixes pour les serveurs.
- Routage inter-VLAN fonctionnel.
- Service DNS interne et page HTTP accessible via `intranet.novatech.local`.
- Réseau externe **simulé** avec le second routeur ; aucune connexion Internet réelle requise.

## Travail demandé
- [ ] Configurer le routage inter-VLAN selon la méthode choisie.
- [ ] Vérifier les passerelles de chaque sous-réseau.
- [ ] Déployer le DHCP : plages, masque, passerelle et DNS ; prévoir les exclusions.
- [ ] Configurer les adresses IP fixes des deux serveurs.
- [ ] Mettre en place le DNS et l’enregistrement de l’intranet.
- [ ] Publier une page HTTP d’accueil NOVATECH.
- [ ] Vérifier l’attribution DHCP depuis plusieurs VLAN.
- [ ] Vérifier la résolution du nom et l’accès HTTP depuis un poste autorisé.
- [ ] Configurer et tester le réseau externe fictif conformément au plan de conception.
- [ ] Sauvegarder les configurations et le projet.

## Tableau de tests à remplir
| Test | Résultat attendu | Résultat observé | Statut |
| --- | --- | --- | --- |
| DHCP sur PC Administration | Adresse du bon réseau | | ☐ |
| DHCP sur PC Technique | Adresse du bon réseau | | ☐ |
| Passerelle depuis PC Commercial | Joignable | | ☐ |
| DNS `intranet.novatech.local` | Nom résolu | | ☐ |
| HTTP intranet depuis Technique | Page affichée | | ☐ |
| Réseau externe fictif | Selon le plan de flux | | ☐ |

## Livrables
- Projet `.pkt` mis à jour.
- Plan IP final et tableau des services.
- Résultats des tests, y compris les anomalies rencontrées.

## Captures conseillées
- `03-routage.png` : preuve du routage inter-VLAN.
- `04-services.png` : paramètres IP DHCP et résultat DNS.
- `05-intranet.png` : page HTTP affichée par son nom.

## Validation avant la partie 04
- [ ] Les postes reçoivent des paramètres IP cohérents.
- [ ] Le routage et les services fonctionnent.
- [ ] Les résultats sont documentés et sauvegardés.
