---
{"dg-publish":true,"permalink":"/public/09-windows11-aides/ordi-depannage/2-demarrer-cd/","dg-note-properties":{}}
---

Pour forcer votre PC ASUS à démarrer sur un CD ou un DVD, la méthode la plus rapide consiste à ==utiliser le **Menu de démarrage (Boot Menu)** sans entrer dans les réglages complexes du BIOS==. \[[1](https://www.asus.com/be-fr/support/faq/1013017/), [2](https://rog.asus.com/be-fr/support/faq/1013017/)\]

Méthode 1 : Le menu de démarrage rapide (Recommandé)
1. Éteignez complètement votre ordinateur.
2. Insérez votre CD/DVD dans le lecteur.
3. Allumez le PC et appuyez immédiatement et de manière répétée (tapotez) sur la touche **Échap (ESC)** de votre clavier.
4. Un menu bleu ou gris apparaît à l'écran avec la liste des périphériques connectés.
5. Utilisez les flèches de votre clavier pour sélectionner votre **lecteur CD/DVD** (souvent nommé *SATA*, *DVD-RAM* ou la marque du lecteur).
6. Appuyez sur **Entrée**.
7. *Attention :* Si l'écran affiche brièvement *"Appuyez sur n'importe quelle touche pour démarrer du CD..."*, appuyez immédiatement sur une touche (comme Espace) pour valider. \[[1](https://www.asus.com/fr/support/faq/1013017/), [2](http://www.chantal11.com/2009/04/demarrer-ordinateur-sur-lecteur-cd-dvd-seven-vista/), [3](https://www.forum-des-portables-asus.fr/forums/threads/boot-sur-cd-rom.19019/), [4](https://www.youtube.com/watch?v=83ebjWpAFF0)\]

---

Méthode 2 : Modifier l'ordre dans le BIOS (Si la méthode 1 ne fonctionne pas)
Si le lecteur CD n'apparaît pas ou que la touche Échap ne donne rien, vous devez ajuster les paramètres de sécurité de la carte mère : \[[1](https://www.asus.com/ca-fr/support/faq/1013017/), [2](https://rog.asus.com/be-fr/support/faq/1013017/)\]
1. Allumez le PC en tapotant la touche **F2** pour entrer dans le [BIOS ASUS](https://www.asus.com/fr/support/faq/1013017/). \[[1](https://www.forum-des-portables-asus.fr/forums/threads/comment-faire-le-boot-sur-cd-ou-clef-usb.11963/), [2](https://www.asus.com/fr/support/faq/1051479/)\]
2. Si vous êtes face à une interface moderne, appuyez sur **F7** pour basculer en **Mode Avancé (Advanced Mode)**. \[[1](https://www.asus.com/ca-fr/support/faq/1013017/)\]
3. **Désactiver les sécurités de démarrage :**
	* Allez dans l'onglet **Security** (Sécurité), sélectionnez **Secure Boot** (ou *Secure Boot Control*) et réglez-le sur **Disabled** (Désactivé).
	* Allez dans l'onglet **Boot** (Démarrage), sélectionnez **Fast Boot** (Démarrage rapide) et réglez-le sur **Disabled**.
	* *(Optionnel sur les vieux PC)* Si disponible, cherchez l'option **Launch CSM** (ou *Compatibilité héritée*) et passez-la sur **Enabled** (Activé). \[[1](https://www.asus.com/ca-fr/support/faq/1013017/), [2](https://www.asus.com/be-fr/support/faq/1013017/)\]
1. **Choisir le CD :** Toujours dans l'onglet **Boot**, allez tout en bas dans la section **Boot Override**. Sélectionnez directement votre lecteur CD/DVD et validez avec **Entrée**. \[[1](https://www.asus.com/fr/support/faq/1013017/), [2](https://www.asus.com/be-fr/support/faq/1013017/)\]
2. Si vous préférez enregistrer ce choix définitivement, appuyez sur **F10**, puis validez par **Yes** (Oui) pour redémarrer. \[[1](https://rog.asus.com/be-fr/support/faq/1013017/), [2](https://www.forum-des-portables-asus.fr/forums/threads/boot-sur-cd-rom.19019/)\]

Si votre CD ne s'affiche toujours pas dans la liste, dites-moi :
* S'agit-il d'un **CD d'installation Windows**, d'un outil de réparation ou d'un autre système ?
* Quel est le **modèle exact** de votre PC ASUS (ou la version de Windows) ?
Je pourrai ainsi vous guider si votre système nécessite un réglage UEFI spécifique.


---
**Parents :** [[Public/09 Windows11_aides/Ordi Dépannage/0 - Ordi Dépannage\|0 - Ordi Dépannage]]
