# ✅ Checklist de remise en service - PC Beau-père (Windows 10)

## Informations
- OS : Windows 10 22H2
- RAM : 8 Go
- Stockage : HDD 500 Go
- Objectif : Validation finale après mises à jour

---

# 1. Windows

## Vérifier l'activation

```cmd
slmgr /xpr
```

✅ Windows activé

---

## Vérifier la version

```cmd
winver
```

✅ Version 22H2

---

## Vérifier Windows Update

Paramètres → Mise à jour et sécurité

✅ Plus aucune mise à jour disponible

✅ Aucun redémarrage requis

---

# 2. Intégrité système

## Vérification des fichiers système

```cmd
sfc /scannow
```

Résultat attendu :

```text
La protection des ressources Windows n'a trouvé aucune violation d'intégrité.
```

✅ Conforme

---

## Vérification de l'image Windows

```cmd
DISM /Online /Cleanup-Image /RestoreHealth
```

✅ Aucun problème détecté

---

# 3. Vérification du disque

## État SMART

```cmd
wmic diskdrive get model,status
```

✅ Status = OK

---

## Vérification du système de fichiers

```cmd
chkdsk C: /scan
```

✅ Aucune erreur

---

## Défragmentation (HDD uniquement)

```cmd
dfrgui
```

✅ Optimisation effectuée

---

# 4. Mémoire

## Vérifier la quantité de RAM

```cmd
msinfo32
```

ou

Gestionnaire des tâches → Performances → Mémoire

✅ 8 Go détectés

---

# 5. Pilotes

## Gestionnaire de périphériques

```cmd
devmgmt.msc
```

✅ Aucun périphérique inconnu

✅ Aucun triangle jaune

---

# 6. Sécurité

## Microsoft Defender

Sécurité Windows :

✅ Protection temps réel active

✅ Pare-feu activé

✅ Définitions à jour

---

## Contrôle de compte utilisateur (UAC)

```cmd
UserAccountControlSettings.exe
```

✅ Niveau recommandé

---

# 7. Logiciels

## Navigateur

✅ Edge ou Firefox à jour

---

## Lecteur PDF

✅ Adobe Reader ou équivalent installé

---

# 8. Nettoyage

## Désinstallation des logiciels inutiles

```cmd
appwiz.cpl
```

Supprimer :

- Antivirus expirés
- Logiciels publicitaires
- Logiciels OEM inutiles
- Barres d'outils

✅ Nettoyage effectué

---

## Nettoyage disque

```cmd
cleanmgr
```

✅ Fichiers temporaires supprimés

---

# 9. Démarrage

## Vérification des programmes au démarrage

```cmd
taskmgr
```

Onglet **Démarrage**

Désactiver :

- Updaters inutiles
- Logiciels non utilisés

✅ Démarrage optimisé

---

# 10. Tests utilisateur

## Internet

✅ Navigation web

✅ Recherche Google

✅ YouTube

---

## Périphériques

✅ Clavier

✅ Souris

✅ Audio

✅ Webcam (si présente)

✅ Imprimante (si présente)

---

# 11. Sauvegarde

## Créer un point de restauration

```cmd
SystemPropertiesProtection
```

Nom :

```text
PC Beau-père - Installation finalisée
```

✅ Point créé

---

# 12. Validation finale

## Redémarrage

```cmd
shutdown /r /t 0
```

Après redémarrage :

✅ Ouverture de session rapide

✅ Pas de message d'erreur

✅ Internet fonctionnel

✅ Aucun périphérique manquant

✅ Windows Update à jour

✅ Utilisation disque normale

---

# Résultat

PC validé pour remise à l'utilisateur.

Configuration finale :

- Windows 10 22H2
- 8 Go RAM
- HDD 500 Go
- Système à jour
- Antivirus actif
- Point de restauration créé

Amélioration future recommandée :
- SSD SATA 240 Go ou 480 Go
