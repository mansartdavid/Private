# TP 04 — Partie 02 — Intégration des équipements

> **Formation :** TSSR  
> **Projet :** NOVATECH, PME fictive de 30 collaborateurs  
> **Rôle :** Technicien d’intégration réseau chez NetSys Solutions  
> **Environnement :** Cisco Packet Tracer, 100 % virtuel  
> **Consigne :** aucune solution ni commande de correction fournie à l’avance.

**Règle de progression :** réalise cette partie, conserve tes preuves et fais valider tes résultats avant de passer à la suivante. Aucune intervention ni aucun câblage physique.

## Situation
La conception a été validée. Tu dois maintenant intégrer les équipements **simulés** et préparer la segmentation de niveau 2.

## Prérequis
Disposer de la topologie, du plan IP et de la matrice de flux issus de la partie 01.

## Travail demandé
- [ ] Créer et enregistrer le projet Packet Tracer `NOVATECH.pkt`.
- [ ] Placer les équipements et réaliser leurs connexions **virtuelles**.
- [ ] Définir une convention de nommage cohérente et renommer les équipements.
- [ ] Créer les VLAN nécessaires sur les commutateurs concernés.
- [ ] Affecter les ports d’accès aux VLAN selon le plan.
- [ ] Configurer les trunks entre équipements lorsque nécessaire.
- [ ] Préparer les interfaces logiques et les adresses de gestion prévues.
- [ ] Contrôler l’état des interfaces, les VLAN et l’appartenance des ports.
- [ ] Enregistrer les configurations et le fichier `.pkt`.

## Questions de réflexion
1. Quels ports doivent être en mode accès ? Pourquoi ?
2. Quels liens doivent transporter plusieurs VLAN ?
3. Comment vérifier qu’un PC appartient au bon VLAN ?
4. Quelle différence fais-tu entre VLAN utilisateur et VLAN Management ?

## Livrables
- Projet `.pkt` mis à jour.
- Tableau d’affectation des ports : équipement, interface, mode, VLAN.
- Liste des vérifications réalisées et de leurs résultats.

## Capture conseillée
`02-vlan.png` : preuve lisible des VLAN et des affectations de ports.

## Validation avant la partie 03
- [ ] Les VLAN existent aux endroits nécessaires.
- [ ] Les ports d’accès sont correctement affectés.
- [ ] Les trunks prévus sont opérationnels.
- [ ] La configuration est sauvegardée.
