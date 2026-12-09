---
{"dg-publish":true,"permalink":"/public/sauvegarde-disque/","dg-note-properties":{}}
---



Pour sauvegarder l'intégralité de votre **disque C:** sur un disque dur externe, la meilleure méthode consiste à créer une "Image Système".
Voici la méthode officielle et gratuite intégrée à Windows :
**Étape 1 : Brancher le disque externe**
* Connectez votre disque dur externe à un port USB de votre PC.
* Assurez-vous qu'il dispose d'**au moins autant d'espace libre** que l'espace actuellement utilisé sur votre disque C.
**Étape 2 : Lancer l'outil de sauvegarde Windows**
1. Ouvrez le menu **Démarrer**, tapez **Panneau de configuration** et ouvrez-le.
2. Cliquez sur **Sauvegarder et restaurer (Windows 7)** *(ne vous fiez pas au nom "Windows 7", c'est bien l'outil officiel utilisé sous Windows 10 et Windows 11)*.
3. Dans la colonne de gauche, cliquez sur le lien **Créer une image système**.
**Étape 3 : Configurer la sauvegarde**
1. L'outil va chercher les disques disponibles. Cochez la case **Sur un disque dur**.
2. Dans le menu déroulant, sélectionnez votre **disque dur externe**. Cliquez sur **Suivant**.
3. Windows vous montre les partitions qui seront sauvegardées (le disque C: et les partitions système de démarrage sont cochées par défaut). Cliquez sur **Suivant**.
4. Confirmez en cliquant sur le bouton **Démarrer la sauvegarde**.
**Étape 4 : Patienter et finaliser**
* Le processus peut prendre de 20 minutes à plusieurs heures selon la quantité de fichiers sur votre disque C et la vitesse de votre disque externe. Vous pouvez continuer à utiliser votre PC pendant ce temps.
* À la fin, Windows vous demandera si vous souhaitez *"créer un disque de réparation système"*. Cliquez sur **Non** (une simple clé USB de récupération classique fera l'affaire si besoin).


Si vous trouvez l'outil Windows trop ancien ou s'il se bloque, vous pouvez utiliser la référence gratuite du secteur : **Hasleo Backup Suite** ou **Macrium Reflect Free** (si vous l'avez déjà). Ces logiciels font la même chose (un clone complet), mais de manière beaucoup plus rapide et avec une interface plus moderne.
Format demandé ntfs
**Étape 2 : Lancer la sauvegarde**
Une fois votre disque configuré en NTFS, vous pouvez exécuter la sauvegarde :
**Si vous utilisez l'outil Windows officiel :** Reprenez la procédure précédente via le *Panneau de configuration > Sauvegarder et restaurer (Windows 7)*. Le logiciel détectera votre disque NTFS et créera l'image système sans encombre. 
**Si vous préférez un outil gratuit plus moderne :** Vous pouvez télécharger l'outil de référence . Une fois ouvert, il vous suffit de cliquer sur **Backup** > **System Backup**, puis de sélectionner votre disque externe pour créer un clone parfait de votre disque C. 
Votre disque externe contient-il des **fichiers importants** que vous devez mettre à l'abri avant de lancer le formatage NTFS, ou est-il déjà **complètement vide** ? 
Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)
 **Traces dans le système :** Tout comme Adobe, Samsung Magician installe un petit service en arrière-plan pour surveiller l'état de santé du disque au démarrage. Si un jour vous souhaitez le désinstaller, sachez qu'une désinstallation classique via Windows fonctionne très bien, mais que vous pourrez également utiliser **Revo Uninstaller** pour être certain qu'il ne reste aucune clé de registre orpheline. 
Samsung magicien est installé comment je sauvegarde mon disque c ?
Pour sauvegarder l'intégralité de votre **disque C:** à l'aide de [Samsung Magician](https://semiconductor.samsung.com/consumer-storage/magician/), vous allez utiliser la fonction intégrée appelée [Data Migration](https://www.samsung.com/uk/support/memory-storage/where-can-i-download-the-samsung-data-migration-tool-to-back-up-my-data-to-an-ssd-drive/) (Clonage de disque). Elle va réaliser une copie miroir exacte de votre Windows, de vos paramètres, logiciels et fichiers personnels. 
**Règle absolue avec Samsung Magician**
Ce logiciel possède une contrainte stricte : **Le disque de destination (votre disque externe ou second disque) doit impérativement être un disque de la marque Samsung**. Si votre disque externe est d'une autre marque (Crucial, Western Digital, SanDisk...), Samsung Magician refusera de lancer le clonage. 
**Que faire si votre disque externe n'est pas un Samsung ?**
Si Samsung Magician est bloqué parce qu'il ne détecte pas un disque cible Samsung, utilisez l'alternative gratuite mentionnée plus tôt : [Hasleo Backup Suite](https://www.hasleo.com/) ou l'utilitaire **Sauvegarder et restaurer** intégré à Windows. Eux acceptent toutes les marques de disques sans restriction. 
Puisque [Samsung Magician](https://semiconductor.samsung.com/consumer-storage/magician/) refuse de coopérer, **ne perdez pas de temps à essayer de le réparer**. Vous allez utiliser l'alternative universelle gratuite la plus fiable du marché pour cloner votre disque C: en 3 clics : [Hasleo Backup Suite](https://www.hasleo.com/). 
**La solution de secours (100 % Gratuite et sans blocage)**
1. Téléchargez et installez l'outil officiel : [Hasleo Backup Suite Free](https://www.easyuefi.com/backup-software/backup-suite-free.html).
2. Ouvrez le logiciel et cliquez sur le grand bouton **Cloner** (ou **Clone** / **Disk Clone**).
3. L'outil vous propose trois choix, sélectionnez **Clone de Système (System Clone)**.
4. Le logiciel va automatiquement sélectionner votre disque système **C:** actuel.
5. Il vous demande ensuite de cliquer sur votre **disque externe** pour le choisir comme "Cible".
6. Cliquez sur **Suivant** puis sur **Démarrer (Start)**. 
Contrairement à Samsung Magician, [Hasleo](https://www.hasleo.com/terms-conditions.html) **se moque de la marque de votre disque externe**. Il va forcer le clonage et copier l'intégralité de votre système Windows, vos sessions, vos paramètres et vos fichiers à l'identique. 
Toujours rien
Pour télécharger [Hasleo Backup Suite](https://www.hasleo.com/) en toute sécurité et éviter les sites frauduleux ou pleins de publicités, vous devez vous rendre sur le site officiel de l'éditeur.
**Le lien direct et officiel**
**Site officiel :** [easyuefi.com](https://www.easyuefi.com/backup-software/backup-suite-free.html)
**Lien de téléchargement direct :** 
**Comment faire sur le site ?**
Une fois sur la page, cliquez sur le gros bouton bleu "Download (Free)".
Le fichier d'installation nommé Hasleo\_Backup\_Suite\_Free.exe va se télécharger.
Ouvrez-le et suivez les étapes d'installation classiques (vous pouvez choisir la langue française si elle vous est proposée).
Une fois installé, ouvrez le logiciel, allez dans la section Clone (Cloner) System Clone (Clone de Système), et vous pourrez enfin sélectionner votre Samsung T9 pour y copier votre disque C: sans aucun blocage !
1. Restaurateur en tant que MBR ?  Décocher / Refuser (Choisir GPT)
Ne cochez pas cette option. Le MBR est un ancien système de démarrage (datant de Windows 7 et avant).
Votre ordinateur actuel et votre disque **Samsung T9** utilisent la technologie moderne appelée **GPT** (liée au BIOS UEFI). Si vous forcez la conversion en MBR, votre sauvegarde risque de ne pas pouvoir démarrer si vous devez restaurer votre PC un jour.
Laissez le logiciel cloner le disque avec son format d'origine (qui est le GPT).
**2. Cloner disque entier secteur par secteur ?  Décocher / Non**
**Ne cochez pas non plus cette option.**
Un clonage "secteur par secteur" copie absolument tout, y compris l'espace vide et inutile de votre disque C:. Cela va rendre la sauvegarde extrêmement longue (parfois plusieurs heures pour rien) et va user inutilement les cellules de mémoire de votre nouveau Samsung T9.
En laissant cette case **décochée**, [Hasleo](https://www.hasleo.com/terms-conditions.html) va faire un clonage "intelligent" : il va copier uniquement les données réelles (Windows, vos logiciels, vos fichiers), ce qui est beaucoup plus rapide et tout aussi sécurisé.
**En résumé pour lancer le clonage :**
1. Sélectionnez votre **Samsung T9** comme cible.
2. Laissez les options par défaut (**Pas** de MBR, **Pas** de secteur par secteur).
3. Cliquez sur le bouton **Procéder** (ou *Start* / *Suivant*) pour lancer la copie.
Le logiciel a-t-il commencé à afficher une **barre de progression avec un pourcentage** ? Si oui, vous pouvez laisser le PC travailler tranquillement jusqu'à la fin !
Réponse la version gratuite ne supporte pas le clonage sur un disque usb !
**Vous avez tout à fait raison, et je m'en excuse.** [Hasleo](https://www.hasleo.com/terms-conditions.html) a récemment bloqué cette fonctionnalité : la version gratuite n'autorise plus le clonage direct d'un système Windows vers un disque connecté en USB externe. 
Puisque le logiciel officiel de Samsung et Hasleo bloquent tous les deux à cause de la connexion USB, voici la solution gratuite ultime pour contourner cette restriction : **créer une image de sauvegarde** au lieu d'un clonage direct. 
Pour ce faire, vous allez utiliser la fonction **Sauvegarde (Backup)** de , qui est 100 % gratuite, illimitée et parfaitement compatible avec votre Samsung T9 en USB. 
**La méthode par "Image de Sauvegarde" (100% fonctionnelle en USB)**
Au lieu de faire une copie "en direct" (clonage), Hasleo va créer un unique fichier sécurisé (comme une photo géante) contenant tout votre disque C: et le stocker sur votre T9. C'est la méthode idéale pour une sauvegarde de sécurité. 
1. Ouvrez [Hasleo Backup Suite](https://www.easyuefi.com/backup-software/backup-suite-free.html).
2. Dans le menu de gauche, cliquez sur **Sauvegarde** (ou *Backup*).
3. Choisissez l'option **Sauvegarde Système** (ou *System Backup*).
4. Le logiciel va automatiquement cocher votre disque **C:** actuel.
5. En bas, à la ligne **Destination**, cliquez sur l'icône de dossier pour parcourir votre ordinateur et sélectionnez votre disque externe **Samsung T9**.
6. Cliquez sur le bouton bleu **Procéder** (ou *Proceed*) en bas à droite. 
Le logiciel va créer le fichier de sauvegarde sur votre T9 sans aucun message d'erreur. Une fois que la barre atteint 100 %, votre disque C: est totalement à l'abri. 
**Alternative : Si vous vouliez absolument un "Clonage direct"**
Si votre but final était de cloner le disque pour ouvrir votre ordinateur, enlever l'ancien disque et mettre le T9 à la place (ce qui est rare avec un T9 qui est un disque externe portable), il vous faut un logiciel qui accepte encore le clonage USB gratuitement. 
Dans ce cas précis, téléchargez l'outil gratuit [DiskGenius Free Edition](https://www.diskgenius.com/). Dans son menu du haut, l'option **OS Migration** (Migration de système) permet de cloner Windows vers un disque USB sans débourser un centime. 
La méthode de la **Sauvegarde Système** (Option 1) a-t-elle pu se lancer sur votre T9, ou préférez-vous passer sur **DiskGenius** pour forcer un clonage direct ?
La sauvegarde est en cours Méthode de restauration ?
**C’est une excellente nouvelle, vous pouvez maintenant laisser la sauvegarde se terminer sereinement !** Votre disque C: est en train d'être mis à l'abri sur votre Samsung T9.
Pour restaurer cette sauvegarde le jour où vous en aurez besoin (en cas de plantage complet, de virus, ou si Windows refuse de démarrer), la procédure est très simple.
Voici la méthode officielle pour restaurer votre système :
**Étape 1 : Si Windows démarre encore (Restauration simple)**
Si votre PC fonctionne mais que vous voulez revenir en arrière (par exemple pour annuler de mauvaises manipulations ou retrouver vos fichiers) :
1. Branchez votre disque **Samsung T9**.
2. Ouvrez [Hasleo Backup Suite](https://www.01net.com/telecharger/utilitaire/accessibilite/hasleo-backup-suite.html).
3. Dans l'onglet principal, vous verrez s'afficher votre sauvegarde. Cliquez simplement sur le bouton **Restaurer** (Restore) situé juste à côté.
4. Suivez les instructions : le logiciel va redémarrer le PC automatiquement dans un mode spécial pour écraser le disque C: actuel et le remplacer par votre sauvegarde propre.
**Étape 2 : Si Windows ne démarre plus du tout (Le vrai plan de secours)**
Si votre ordinateur a un écran noir ou bleu et refuse de s'allumer, il faut utiliser la fonction de secours du logiciel.
**Pour cela, il y a une chose très importante à faire dès maintenant (pendant ou juste après la sauvegarde) :**
1. Branchez une **clé USB vide** (de 4 Go ou plus) sur votre PC.
2. Dans [Hasleo Backup Suite](https://www.easyuefi.com/backup-software/backup-suite-free.html), cliquez sur **Outils** (Tools) dans le menu de gauche, puis sur **Créer un disque d'urgence** (Create Emergency Disk).
3. Sélectionnez votre clé USB et validez. Le logiciel va copier un micro-système de secours dessus.
**Le jour où le PC tombe en panne :**
1. Branchez votre clé USB de secours ET votre disque Samsung T9.
2. Allumez le PC en tapant sur la touche de démarrage (souvent F12, F11 ou Échap selon la marque de votre PC) pour forcer l'ordinateur à démarrer sur la clé USB plutôt que sur Windows en panne.
3. [Hasleo](https://www.hasleo.com/terms-conditions.html) va s'ouvrir sur un écran simplifié. Il vous suffira de cliquer sur **Restaurer**, de sélectionner le fichier de sauvegarde présent sur votre **Samsung T9**, et votre ordinateur sera réparé à l'identique en quelques minutes.


---
**Parents :** [[Public/09_Windows11_aides\|09_Windows11_aides]]
