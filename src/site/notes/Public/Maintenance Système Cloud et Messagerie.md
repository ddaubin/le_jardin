---
{"dg-publish":true,"permalink":"/public/maintenance-systeme-cloud-et-messagerie/","dg-note-properties":{}}
---



**2. Maintenance Système, Cloud et Messagerie**  
* **Mises à jour Windows 11 :** Activer l'**Assistant de stockage** (*Paramètres > Système > Stockage*) et lancer manuellement le nettoyage des **Fichiers temporaires** (*Nettoyage de Windows Update*).  
* **Supprimer Copilot :** Via *Paramètres > Applications > Applications installées* ou en PowerShell administrateur (`Get-AppxPackage *Microsoft.Copilot* | Remove-AppxPackage`), et bloquer sa réinstallation via le registre (`HKCU\Software\Policies\Microsoft\Windows AI`\rightarrow DWORD `RemoveMicrosoftCopilotApp` = `1`).  
* **Google Drive (Correctif d'affichage DPI + Mode Miroir) :**  
	* Pour corriger la fenêtre minuscule sous Windows 11 : ajouter la variable d'environnement système `WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS` avec la valeur `--high-dpi-support=1 --force-device-scale-factor=1`.  
	* Passer en mode **Créer une copie miroir des fichiers** (*Préférences > Google Drive*) et pointer vers `D:` pour supprimer le lecteur virtuel et stocker les deux comptes Drive physiquement sur `D:`.  
* **Acronis Active Protection :** Le déplacement du dossier `Acronis Active Protection Storage` de la racine de `C:` vers la racine de `D:` a permis de relancer le service de protection tout en libérant `C:`.  
* **Thunderbird Portable (Colonnes récalcitrantes) :** Fermer Thunderbird, ouvrir le dossier de profil (*Aide > Informations de dépannage*), supprimer `xulstore.json` et `session.json`, relancer, masquer *Correspondants*, puis propager via *Appliquer ces paramètres à... > Dossier et ses sous-dossiers* sur la racine du compte et quitter par *Fichier > Quitter*.  
* **Alternatives Cloud Souveraines (Infomaniak & Nextcloud) :**  
	* **Infomaniak my kSuite (Gratuit) :** 20 Go mail (`@ik.me`), 15 Go **kDrive**, suite OnlyOffice en ligne, kMeet (hébergement en Suisse). Version **my kSuite+** à 19 €/an (1 To).  
	* **Nextcloud :** Solution libre et open-source auto-hébergée (Files, Talk, Groupware, Collabora Online).  
   


---
**Parents :** [[Public/09_Windows11_aides\|09_Windows11_aides]]
