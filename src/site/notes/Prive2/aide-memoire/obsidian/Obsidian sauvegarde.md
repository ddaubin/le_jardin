---
{"dg-publish":true,"permalink":"/prive2/aide-memoire/obsidian/obsidian-sauvegarde/","dg-note-properties":{}}
---


**Comment faire votre sauvegarde .zip en 30 secondes :**

1. **Sur votre disque D:\ :** Sélectionnez vos deux dossiers (_Brain_obsidian et _Lac_de_memoire), faites un **clic droit > Compresser dans un fichier ZIP** (ou _Envoyer vers > Dossier compressé_).
2. **Renommez l'archive avec la date du jour** (par exemple Sauvegarde_Obsidian_2026-12-30.zip) pour conserver facilement plusieurs versions dans le temps.
3. **Glissez-la dans votre navigateur** sur [live.com](https://onedrive.live.com/) dans un dossier dédié (par exemple Sauvegardes Obsidian).

bat

**@echo off**
**echo Compression de vos deux coffres Obsidian en cours, veuillez patienter...**
**powershell -NoProfile -Command "$date = Get-Date -Format 'yyyy-MM-dd'; Compress-Archive -Path 'D:\_Brain_obsidian', 'D:\_Lac_de_memoire' -DestinationPath \"$env:USERPROFILE\Desktop\Sauvegarde_Obsidian_$date.zip\" -Force"**
**echo.**
**echo Sauvegarde terminee sur votre Bureau !**
**pause**

**Code mis à jour à copier-coller dans Sauvegarde_Obsidian.bat :**

bat

**@echo off**
**echo Compression de vos deux coffres Obsidian en cours, veuillez patienter...**
**powershell -NoProfile -Command "$date = Get-Date -Format 'yyyy-MM-dd'; $dest = 'D:\onedrive\Applications'; if (!(Test-Path $dest)) { New-Item -ItemType Directory -Path $dest -Force | Out-Null }; Compress-Archive -Path 'D:\_Brain_obsidian', 'D:\_Lac_de_memoire' -DestinationPath \"$dest\Sauvegarde_Obsidian_$date.zip\" -Force"**
**echo.**
**echo Sauvegarde terminee dans D:\onedrive\Applications !**
**pause**



**Étape 1 : Modifier votre .bat pour qu'il se ferme tout seul (et fasse le ménage)**

Faites un clic droit sur votre fichier Sauvegarde_Obsidian.bat > **Modifier**, et remplacez tout son contenu par celui-ci (qui retire pause et supprime automatiquement les sauvegardes vieilles de plus de 30 jours pour ne pas saturer votre disque) :

bat

**@echo off**
**powershell -NoProfile -Command "$date = Get-Date -Format 'yyyy-MM-dd'; $dest = 'D:\onedrive\Applications'; if (!(Test-Path $dest)) { New-Item -ItemType Directory -Path $dest -Force | Out-Null }; Compress-Archive -Path 'D:\_Brain_obsidian', 'D:\_Lac_de_memoire' -DestinationPath \"$dest\Sauvegarde_Obsidian_$date.zip\" -Force; Get-ChildItem -Path $dest -Filter 'Sauvegarde_Obsidian_*.zip' | Where-Object { $_.LastWriteTime -lt (Get-Date).AddDays(-30) } | Remove-Item -Force"**

---

**Étape 2 : Programmer l'exécution toutes les nuits dans Windows**

1. Appuyez sur la touche **Windows** de votre clavier, tapez **Planificateur de tâches** et appuyez sur **Entrée**.
2. Dans la colonne de droite (**Actions**), cliquez sur **Créer une tâche de base...**.
3. **Nom :** Tapez Sauvegarde Obsidian et cliquez sur **Suivant**.
4. **Déclencheur :** Choisissez **Tous les jours** > **Suivant**, puis réglez l'heure souhaitée (par exemple 02:00:00) > **Suivant**.
5. **Action :** Choisissez **Démarrer un programme** > **Suivant**.
6. **Programme/script :** Cliquez sur **Parcourir...**, sélectionnez votre fichier **Sauvegarde_Obsidian.bat** sur votre Bureau (ou déplacez-le d'abord dans D:\ pour ne pas encombrer votre Bureau), puis cliquez sur **Suivant** et **Terminer**.

- **Astuce :** Dans le _Planificateur de tâches_, double-cliquez sur votre tâche Sauvegarde Obsidian > onglet **Paramètres** > cochez **« Exécuter la tâche dès que possible après un démarrage planifié manqué »**. Ainsi, si votre PC était éteint la nuit, Windows fera la sauvegarde automatiquement dès que vous allumerez votre ordinateur le matin !




