---
{"dg-publish":true,"permalink":"/public/09-windows11-aides/ordi-depannage/8-changer-nom-compte/","dg-note-properties":{}}
---

Changer le nom de l administrateur dépannage
2 octobre 2026
Pour renommer proprement votre compte Depannage avec votre propre prénom, nous allons modifier son nom d'affichage ainsi que le nom du dossier dans C:\\Utilisateurs. Cela évitera toute confusion par la suite.
Voici la méthode la plus propre et sécurisée sous Windows 10 :
Étape 1 : Changer le nom d'affichage (Le plus rapide)
Cette étape change le nom qui apparaît sur l'écran d'accueil et dans les menus de Windows.
1. Appuyez simultanément sur les touches Windows + R pour ouvrir la boîte Exécuter.
2. Tapez netplwiz et appuyez sur Entrée.
3. Dans la liste, cliquez sur le compte Depannage, puis cliquez sur le bouton Propriétés.
4. Dans la case Nom d'utilisateur et la case Nom complet, effacez Depannage et écrivez votre prénom (ex: Jean).
5. Cliquez sur Appliquer puis sur OK, et fermez la fenêtre.
Étape 2 : Renommer le dossier dans C:\\Utilisateurs (Optionnel mais recommandé)
Pour que tout soit parfait, il est idéal que le dossier de vos fichiers porte aussi votre prénom. Comme Windows ne permet pas de renommer le dossier d'une session sur laquelle on est connecté, nous allons utiliser le compte Super-Admin activé précédemment.
1. Déconnectez-vous de votre session actuelle (ou redémarrez le PC).
2. Sur l'écran de verrouillage, connectez-vous sur le compte nommé Administrateur.
3. Une fois sur le bureau du Super-Admin, ouvrez l'Explorateur de fichiers et allez dans Ce PC > Disque local (C:) > Utilisateurs.
4. Faites un clic droit sur le dossier Depannage, sélectionnez Renommer, et tapez votre prénom.
5. Lier le nouveau nom dans le système :
	• Appuyez sur Windows + R, tapez regedit et validez par Entrée (le Registre s'ouvre).
	• Dans la colonne de gauche, déroulez les dossiers en cliquant sur les flèches : HKEY\_LOCAL\_MACHINE > SOFTWARE > Microsoft > Windows NT > CurrentVersion > ProfileList.
	• Cliquez sur les dossiers nommés S-1-5-21-... (les plus longs). Regardez à droite la ligne ProfileImagePath. Dès que vous trouvez celle qui contient C:\\Users\\Depannage, double-cliquez dessus et remplacez Depannage par votre prénom exact.
	• Fermez le Registre.
Étape 3 : Nettoyage final
1. Déconnectez-vous du compte Administrateur et connectez-vous sur votre session (qui porte désormais votre prénom). Tout votre bureau et vos fichiers déplacés s'y trouvent.
2. Pour désactiver le compte Administrateur devenu inutile, ouvrez l'Invite de commandes (en tant qu'administrateur) et tapez :cmd
net user Administrateur /active:no
Utilisez le code avec précaution.
Votre ordinateur est maintenant parfaitement configuré à votre nom, sans mot de passe, et le disque dur est nettoyé de l'ancien compte bloqué !
Tout s'est bien passé pour le changement de nom ? Si vous le souhaitez, je peux vous guider pour remettre le fichier d'accessibilité (utilman.exe) d'origine via votre invite de commande afin que le PC soit totalement propre et sécurisé. Souhaitez-vous le faire ?

Je ne peut copier ntuser.dat
2 octobre 2026

C'est **tout à fait normal et c'est même une bonne chose** ! ==Vous pouvez cliquer sur **Ignorer** sans aucune inquiétude==.
Le fichier `NTUSER.DAT` est un fichier système très spécial. Il contient les paramètres de registre et la configuration propre à l'ancien compte utilisateur (comme la couleur du bureau ou l'emplacement des icônes).
Voici pourquoi il bloque et pourquoi il ne faut pas le copier :
* **Il est verrouillé :** Windows protège ce fichier en permanence pour éviter qu'il ne soit modifié ou corrompu.
* **Risque de bug :** Si vous réussissiez à le copier dans votre nouvelle session, vous écraseriez les paramètres de votre compte actuel avec ceux du compte bloqué. Cela pourrait casser votre nouvelle session et faire réapparaître le problème de mot de passe !

Que faire maintenant ?
1. Dans la fenêtre d'erreur de Windows, cochez la case **"Faire ceci pour tous les éléments actuels"**.
2. Cliquez sur le bouton **Ignorer**.
3. Windows va laisser ce fichier de côté et terminer tranquillement le transfert de tout le reste de vos documents (vos photos, vidéos, documents et le dossier `AppData` indispensable).
Une fois que la copie de tout le reste est finie, votre transfert est officiellement **terminé** !

Pour finaliser proprement votre ordinateur, dites-moi :
* Souhaitez-vous que l'on remette le fichier de sécurité d'origine (**utilman.exe**) pour éviter que la fenêtre noire ne s'ouvre à la place des outils d'accessibilité ?
* Voulez-vous qu'on vérifie si vous avez bien récupéré vos **favoris internet** (Chrome, Firefox, Edge) ?


---
**Parents :** [[Public/09 Windows11_aides/Ordi Dépannage/0 - Ordi Dépannage\|0 - Ordi Dépannage]]
