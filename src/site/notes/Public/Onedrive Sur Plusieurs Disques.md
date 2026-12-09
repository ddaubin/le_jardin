---
{"dg-publish":true,"permalink":"/public/onedrive-sur-plusieurs-disques/","dg-note-properties":{}}
---



-=- :{sous windows, jai encore oublié comment on associe deux disques avec un racourci:(style="color:#0000ffff"):}:
-=- Pour accéder directement à l'outil permettant d'associer ou de gérer vos disques, le raccourci le plus rapide consiste à utiliser la commande diskmgmt.msc.
-=- Voici comment ouvrir l'utilitaire de **Gestion des disques** et la procédure pour combiner vos volumes :
-=- **1. Le raccourci pour ouvrir la Gestion des disques**
1. Appuyez simultanément sur les touches **Windows + R** de votre clavier pour ouvrir la boîte de dialogue "Exécuter".
2. Tapez **diskmgmt.msc** et appuyez sur **Entrée**.
3. *(Alternative : Vous pouvez aussi faire un clic droit sur le bouton Démarrer de Windows et choisir **Gestion des disques**).* ([1](https://www.youtube.com/watch?v=wL64kRCzges), [2](https://www.hdd-tool.com/fr/windows-10/merge-partitions-windows-10.html))
**\_ \_** 
-=- **==:{2. Comment associer deux disques physiques en un seul volume:(style="color:#0000ffff"):}:==**
-=- Si vous souhaitez que deux disques durs physiques différents (par exemple, le Disque 1 et le Disque 2) n'apparaissent que sous une seule et unique lettre de lecteur dans votre explorateur, vous devez créer un **Volume fractionné**. ([1](https://www.easeus.fr/partition-manager-tips/comment-combiner-deux-disques-durs-en-un-seul-volume.html))
-=- ⚠️ **Attention importante :** Cette manipulation nécessite de **supprimer toutes les données** présentes sur les deux disques concernés. Sauvegardez impérativement vos fichiers ailleurs avant de commencer. De plus, si l'un des deux disques tombe en panne plus tard, toutes les données du volume combiné seront perdues. Le disque système (C:) ne peut pas être associé de cette manière. ([1](https://learn.microsoft.com/fr-fr/answers/questions/4044985/comment-fusionner-2-disques), [2](https://www.easeus.fr/partition-manager-tips/comment-combiner-deux-disques-durs-en-un-seul-volume.html))
-=- **La procédure pas à pas :**
1. Dans la fenêtre de la Gestion des disques, localisez les deux disques à associer.
2. Faites un clic droit sur les partitions existantes de ces deux disques et sélectionnez **Supprimer le volume** jusqu'à ce que les deux disques affichent un espace noir marqué **"Non alloué"**.
3. Faites un clic droit sur l'espace non alloué du premier disque et choisissez **Nouveau volume fractionné**.
4. L'assistant s'ouvre : cliquez sur *Suivant*.
5. Dans la liste de gauche, sélectionnez le deuxième disque, puis cliquez sur **Ajouter** pour le faire passer dans la colonne de droite.
6. Suivez les instructions de l'assistant pour attribuer une lettre et formater le nouvel ensemble (en NTFS).
7. Windows va vous avertir qu'il doit convertir les disques de "De base" à "Dynamique". **Validez.** ([1](https://www.youtube.com/watch?v=goVRYqbhO8c), [2](https://www.youtube.com/watch?v=wL64kRCzges), [3](https://www.easeus.fr/partition-manager-tips/comment-combiner-deux-disques-durs-en-un-seul-volume.html))
-=- Une fois l'opération terminée, vos deux disques physiques fusionneront virtuellement pour ne former qu'un seul grand espace de stockage.
-=- Si jamais vous parliez plutôt d'associer deux **partitions** situées sur un **même et unique disque dur** (comme fusionner une partition vide avec le lecteur C: ou D:), faites-le moi savoir afin que je vous donne les étapes spécifiques pour **étendre le volume**.
-=- non plus simple, un racourcci m'a permi de faire prendre en compte un dossier du disue e par one drive qui ne gerait normalement qu'un dossier du disque d
-=- Pour intégrer un dossier situé sur votre disque E: dans votre dossier OneDrive (situé sur le disque D:), le raccourci idéal est **le lien symbolique de dossier**, créé via la commande **mklink /d**.
-=- Cette méthode crée un "raccourci magique" : OneDrive pense que le dossier est physiquement sur le disque D:, alors que les fichiers restent réellement stockés sur votre disque E:.
-=- Voici la procédure rapide pour le mettre en place :
-=- **La manipulation pas à pas**
1. Ouvrez le **Menu Démarrer**, tapez **cmd**, faites un clic droit sur *Invite de commandes* et choisissez **Exécuter en tant qu'administrateur**.
2. Tapez la commande suivante en l'adaptant à vos dossiers (conservez bien les guillemets) :
-=- cmd
-=- mklink /d "D:\\OneDrive\\MonDossierE" "E:\\MonDossierSource"
-=- Utilisez le code avec précaution.
-=- **💡 Comment personnaliser cette commande :**
* **Le premier chemin** ""D:\\OneDrive\\MonDossierE"" : C'est l'emplacement du nouveau dossier virtuel que vous créez *à l'intérieur* de votre OneDrive. **Attention :** Ce dossier ne doit pas encore exister, c'est la commande qui va le créer.
* **Le second chemin** "E:\\MonDossierSource" : C'est le dossier réel qui contient déjà vos fichiers sur votre disque E:.
-=- Dès que vous appuyez sur Entrée, un dossier avec une petite flèche de raccourci va apparaître dans votre dossier OneDrive et la synchronisation va démarrer immédiatement.
-=- Rencontrez-vous un **message d'erreur** (comme "Le fichier existe déjà") en exécutant la commande, ou souhaitez-vous de l'aide pour **trouver les chemins exacts** de vos dossiers ?
-=- Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)
-=- peut on recommencer cette operation pour plusieurs dossier sur plusieurs disques
-=- **Oui, tout à fait !** Vous pouvez répéter cette opération autant de fois que vous le souhaitez, pour autant de dossiers et de disques différents (F:, G:, etc.) que nécessaire.
-=- Il n'y a aucune limite technique de la part de Windows. Le principe reste strictement le même à chaque fois.
-=- **⚠️ Les 3 règles d'or à respecter pour que cela fonctionne :**
* **Le dossier de destination (dans OneDrive) ne doit pas exister :** C'est la commande mklink qui doit créer le lien. Si vous créez manuellement un dossier vide dans votre OneDrive avant de taper la commande, vous obtiendrez un message d'erreur ("Le fichier existe déjà").
* **Le dossier source (sur le disque externe) doit déjà exister :** C'est le dossier qui contient vos données.
* **Le disque doit rester branché :** Si vous faites cela avec un disque dur externe ou une clé USB et que vous la débranchez, OneDrive affichera une erreur de synchronisation (car il ne trouvera plus le chemin). Tout rentrera dans l'ordre dès que vous rebrancherez le disque.
-=- **Exemple concret pour multiplier les dossiers :**
-=- Si vous voulez ajouter un dossier de photos du disque E: et un dossier de projets du disque F:, vous ouvrirez votre Invite de commandes en administrateur et taperez successivement :
-=- cmd
mklink /d "D:\\OneDrive\\Photos\_E" "E:\\MesPhotos"
mklink /d "D:\\OneDrive\\Projets\_F" "F:\\Travail\\Projets"
Utilisez le code avec précaution.
-=- Chaque dossier apparaîtra individuellement dans votre OneDrive et se synchronisera sur le cloud comme s'ils étaient tous stockés au même endroit.
-=- Souhaitez-vous de l'aide pour **automatiser la création** de plusieurs dossiers d'un coup, ou voulez-vous vérifier comment **supprimer proprement l'un de ces liens** si vous changez d'avis plus tard ?
-=-  
-=- oui comment supprimer si je change d'avis
-=- Pour supprimer l'association, la règle absolue est de ne pas supprimer le dossier depuis l'application OneDrive ou l'explorateur comme un dossier classique, car cela risquerait de supprimer vos vrais fichiers restés sur l'autre disque.
-=- Le moyen le plus propre et sécurisé consiste à utiliser **la commande rmdir**.
-=- Voici comment faire :
-=- **La méthode 100% sécurisée (Recommandée)**
1. Ouvrez le **Menu Démarrer**, tapez **cmd** et ouvrez l'**Invite de commandes** (pas besoin d'être administrateur cette fois-ci).
2. Tapez la commande suivante en indiquant le chemin du dossier virtuel situé **dans votre OneDrive** :
-=- cmd
-=- rmdir "D:\\OneDrive\\Photos\_E"
-=- Utilisez le code avec précaution.
-=- Cette commande détruit instantanément le "pont" (le lien symbolique) créé entre vos disques. **Vos fichiers réels situés sur le disque E: restent intacts et en parfaite sécurité.**
:-: ---
:-: 
-=- **La méthode alternative (Via l'explorateur Windows)**
-=- Si vous préférez utiliser la souris :
1. Fermez complètement l'application OneDrive (clic droit sur l'icône du nuage en bas à droite près de l'horloge -> *Quitter OneDrive*). Cette étape est **cruciale** pour éviter que OneDrive ne supprime les fichiers dans le cloud et sur vos autres disques.
2. Allez dans votre dossier OneDrive sur le disque D:.
3. Faites un clic droit sur le raccourci (le dossier avec la petite flèche) et choisissez **Supprimer** (ou l'icône de la corbeille).
4. Relancez OneDrive.
-=- Voulez-vous vérifier si la suppression a bien fonctionné, ou avez-vous besoin d'un conseil pour **libérer de l'espace sur votre cloud** après avoir retiré ces dossiers ?
-=- 
-=- sur mon disque d j'ai aussi deux abonnement different google drive, peut on de meme avoir deux one drive ?
-=- Oui et non : cela dépend de la nature de vos comptes OneDrive. Contrairement à Google Drive qui permet d'associer très facilement plusieurs abonnements personnels sur le même ordinateur, Microsoft impose une restriction stricte sur Windows : ([1](https://www.youtube.com/watch?v=LdZhVpqECHs), [2](https://www.m365.fm/blog/how-to-manage-multiple-accounts-in-onedrive/))
* **Ce qui est POSSIBLE :** Associer **1 compte OneDrive Personnel** ET **plusieurs comptes OneDrive Professionnels ou Scolaires** (Microsoft 365 Business/Entreprise).
* **Ce qui est IMPOSSIBLE directement :** Connecter **2 comptes OneDrive Personnels en même temps** dans l'application Windows. ([1](https://www.youtube.com/watch?v=LdZhVpqECHs), [2](https://www.m365.fm/blog/how-to-manage-multiple-accounts-in-onedrive/))
-=- Si vos deux abonnements OneDrive entrent dans la catégorie "1 Personnel + 1 Pro", voici comment les configurer sur votre disque D: :
-=- **Comment ajouter le deuxième compte (Si l'un est Pro/Scolaire)**
1. Cliquez sur l'icône du **nuage OneDrive** (en bas à droite près de l'horloge).
2. Cliquez sur l'icône d'**engrenage (Paramètres)**.
3. Allez dans l'onglet **Compte** et cliquez sur **Ajouter un compte**.
4. Entrez l'adresse e-mail de votre second compte.
5. **Étape cruciale pour votre stockage :** Durant la configuration, Microsoft va vous proposer un emplacement par défaut (souvent sur le disque C:). Cliquez sur le lien **Modifier l'emplacement** et sélectionnez un dossier vide créé au préalable sur votre **disque D:**. ([1](https://support.cci.drexel.edu/software-courses/office-365-or-office365/office-365-public-documentation-home/office-365-onedrive/office-365-onedrive-tips-and-tricks/office-365-2-onedrive-accounts-1-computer/), [2](https://www.youtube.com/watch?v=LdZhVpqECHs), [3](https://www.m365.fm/blog/how-to-manage-multiple-accounts-in-onedrive/))
-=- Vous aurez alors deux icônes OneDrive distinctes dans votre barre des tâches (généralement une grise pour le personnel, une bleue pour le pro). Vous pourrez utiliser la technique des raccourcis (mklink) vue précédemment sur les deux comptes de manière totalement indépendante. ([1](https://www.youtube.com/watch?v=LdZhVpqECHs))
:-: ---
:-: 
-=- **L'astuce si vous avez absolument 2 comptes PERSONNELS**
-=- Si l'application officielle vous bloque parce que vos deux comptes sont personnels, vous avez deux alternatives pour contourner le problème :
1. **La méthode Web (Gratuite) :** Utilisez l'application OneDrive classique pour votre compte principal sur le disque D:, et passez par votre navigateur internet (Chrome, Edge) pour glisser-déposer vos fichiers sur le second compte. ([1](https://www.m365.fm/blog/how-to-manage-multiple-accounts-in-onedrive/))
2. **La méthode logicielle (Pour synchroniser sur le disque D:) :** Vous pouvez installer un logiciel tiers comme **RaiDrive** ou **Cyberduck**. Ces outils permettent de connecter un deuxième compte OneDrive personnel et de le faire apparaître dans Windows comme un bête disque dur externe (un lecteur réseau), ce qui vous permet de déplacer vos fichiers très simplement.
-=- 


---
**Parents :** [[Public/09_Windows11_aides\|09_Windows11_aides]]
