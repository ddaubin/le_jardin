---
{"dg-publish":true,"permalink":"/public/7-transfert-d-un-compte-sur-l-autre/","dg-note-properties":{}}
---



N a pas fonctionné
2 octobre 2026

Puisque Windows 10 refuse catégoriquement de débloquer ce compte lié à l'e-mail Microsoft, nous ne allons plus perdre de temps à essayer de supprimer ce mot de passe verrouillé par le cloud.
La solution la plus rapide et la plus efficace maintenant est de **transformer votre compte de secours "Depannage" en votre session principale définitive**, et d'y transférer toutes vos affaires. Vous retrouverez ainsi votre ordinateur exactement comme avant, sans aucun mot de passe.
Voici comment finaliser votre PC en 3 étapes rapides :

Étape 1 : Récupérer toutes vos icônes et fichiers
Puisque vous êtes sur votre session, nous allons copier l'intégralité de votre ancien bureau et vos documents :
1. Ouvrez l'**Explorateur de fichiers** (l'icône de dossier jaune en bas).
2. Dans la colonne de gauche, cliquez sur **Ce PC**, puis double-cliquez sur **Disque local (C:)**.
3. Ouvrez le dossier **Utilisateurs** (ou *Users*), puis ouvrez le dossier de votre **ancienne session bloquée**.
4. Sélectionnez absolument tout ce qui est à l'intérieur (vous pouvez appuyer sur les touches `Ctrl + A` pour tout sélectionner).
5. Faites un clic droit sur un fichier sélectionné et cliquez sur **Copier**.
6. Revenez en arrière, allez dans le dossier **Utilisateurs** -> **Depannage** (votre session actuelle).
7. Faites un clic droit dans un espace vide et cliquez sur **Coller**. *(Si Windows vous demande de remplacer des fichiers existants, cochez la case "Faire ceci pour tous les éléments" et cliquez sur Oui)*.

Étape 2 : Renommer votre nouveau compte avec votre prénom
Si vous ne voulez pas que votre session s'appelle "Depannage" pour toujours :
1. Dans la barre de recherche Windows (en bas à gauche), tapez `Panneau de configuration` et ouvrez-le.
2. Cliquez sur **Comptes d'utilisateurs**, puis à nouveau sur **Comptes d'utilisateurs**.
3. Cliquez sur **Modifier votre nom de compte**.
4. Écrivez votre prénom (ou le nom que vous voulez) et validez.

Étape 3 : Nettoyer le PC pour qu'il démarre tout seul
Pour éviter que Windows ne vous propose 3 comptes différents au démarrage, nous allons désactiver le compte "Super-Admin" que nous avons activé tout à fait au début :
1. Cherchez `cmd` dans votre barre de recherche, faites un **clic droit** sur **Invite de commandes** et choisissez **Exécuter en tant qu'administrateur**.
2. Tapez cette commande et appuyez sur **Entrée** :
3. cmd
```
net user Administrateur /active:no
```
1. Utilisez le code avec précaution.
2. 
3. *(Si votre Windows est en anglais, remplacez par `Administrator`)*.
C'est terminé ! Vous pouvez redémarrer votre ordinateur. Il va désormais s'ouvrir **automatiquement** sur votre session contenant tous vos documents récupérés, sans jamais vous demander de mot de passe.

Est-ce que le **transfert de vos fichiers** s'est bien déroulé et avez-vous bien retrouvé vos documents sur votre nouveau bureau ?


Dois je d abord faire apparaître vichiers système et cachés ?
2 octobre 2026

**==Oui, c'est une excellente idée** de le faire avant de copier vos données==.
Bien que vos documents principaux (Photos, Documents, Téléchargements) soient visibles par défaut, certains éléments importants comme les favoris Internet, les configurations de logiciels (comme Outlook ou vos navigateurs) ou les sauvegardes de jeux sont stockés dans un dossier caché appelé **AppData**.
Voici comment afficher ces éléments masqués sous Windows 10 pour ne rien oublier :

Étape 1 : Activer l'affichage des éléments masqués
1. Ouvrez l'**Explorateur de fichiers** (le dossier jaune).
2. Tout en haut de la fenêtre, cliquez sur l'onglet **Affichage**.
3. Dans le bandeau qui s'ouvre, cochez simplement la case **Éléments masqués** (située vers la droite).
4. *(Vous allez immédiatement voir apparaître des dossiers aux icônes un peu transparentes, c'est normal).*

Étape 2 : Le dossier crucial à ne pas oublier (`AppData`)
Lorsque vous allez faire la copie des dossiers de votre ancienne session (comme expliqué à l'étape précédente), assurez-vous de bien inclure le dossier **AppData** :
1. Dans `C:\Utilisateurs\AncienCompte`, vous allez maintenant voir le dossier transparent nommé **AppData**.
2. Copiez-le et collez-le dans `C:\Utilisateurs\Depannage`.

⚠️ **Attention aux fichiers système :** En revanche, vous n'avez **pas** besoin de cocher l'option *"Masquer les fichiers protégés du système d'exploitation"* dans les options avancées. Ces fichiers système appartiennent à Windows et les copier sur votre nouvelle session pourrait créer des bugs. Contentez-vous d'activer les **Éléments masqués**.
Une fois cette case cochée, vous pouvez lancer la copie générale (`Ctrl + A` puis `Ctrl + V`) en toute sécurité.

Dites-moi si la copie s'est lancée correctement ou si Windows vous affiche des **messages d'erreur de droits d'accès** (type "Accès refusé") sur certains éléments cachés !

Puis je faire déplacer au lieu de copier ?
2 octobre 2026

**==Non, il est fortement déconseillé de faire "Déplacer" (Couper/Coller)** pour cette manipulation==. Il vaut mieux **rester sur "Copier" (Copier/Coller)**.
Voici pourquoi c'est important :
* **Le risque de blocage :** Si Windows rencontre un seul fichier protégé ou verrouillé par les droits de sécurité de votre ancien compte au milieu du transfert, le processus va s'interrompre. Avec un "Couper/Coller", vos fichiers se retrouveraient éparpillés à moitié d'un côté et à moitié de l'autre, ce qui rendrait la vérification très compliquée.
* **La sécurité de vos données :** En utilisant le bouton **Copier**, vos données d'origine restent intactes et en sécurité à leur emplacement initial. Si un bug survient pendant le transfert, vous ne risquez absolument rien.

Que faire après la copie ?
Une fois que vous aurez vérifié que tout fonctionne parfaitement sur votre nouvelle session (vos documents ouvrent bien, vos images sont là), vous pourrez tout simplement **supprimer définitivement l'ancien dossier** ou l'ancien compte pour libérer de l'espace sur votre disque dur.
Vous pouvez donc lancer la **copie** sereinement.

Une fois le transfert terminé, dites-moi si vous souhaitez que je vous guide pour **supprimer proprement l'ancien compte** afin de récupérer l'espace disque. Tout s'est bien passé pour le lancement de la copie ?

68 giga je n ai pas,assez de place sur c:
2 octobre 2026

C'est un problème très courant. Comme vous n'avez pas assez de place pour cloner les fichiers sur le même disque dur, nous allons ==utiliser une méthode de transfert **dossier par dossier** en combinant le **Couper/Coller** (Déplacer) uniquement pour vos fichiers personnels (qui ne risquent rien) et le **Copier/Coller** pour le dossier sensible== `AppData`.
Voici la méthode pour libérer de la place au fur et à mesure sans saturer votre disque :

Étape 1 : Déplacer vos fichiers personnels (Sans risque)
Les dossiers comme les vidéos, la musique ou les téléchargements prennent beaucoup de place et ne contiennent aucun fichier système verrouillé. Vous pouvez les **déplacer** directement.
1. Allez dans `C:\Utilisateurs\AncienCompte`.
2. Faites un clic droit sur le dossier **Vidéos** et choisissez **Couper** (ou `Ctrl + X`).
3. Allez dans `C:\Utilisateurs\Depannage` (ou votre nouveau nom), faites un clic droit dans le vide et choisissez **Coller** (ou `Ctrl + V`).
4. Répétez exactement la même opération (**Couper / Coller**) pour les dossiers suivants :
	* **Musique**
	* **Téléchargements**
	* **Images**
	* **Documents**
	* **Bureau**
À chaque dossier déplacé, l'espace se libère instantanément sur votre disque `C:`, ce qui évite de le saturer.

Étape 2 : Copier le dossier sensible `AppData`
Le dossier `AppData` (qui contient vos configurations) est celui qui pose problème si on le déplace, car il contient des fichiers cachés utilisés par le système. Pour lui, nous allons utiliser **Copier/Coller**.
1. Grâce aux étapes précédentes, vous avez maintenant libéré plusieurs dizaines de gigas sur votre disque.
2. Allez dans `C:\Utilisateurs\AncienCompte`.
3. Faites un clic droit sur le dossier transparent **AppData** et choisissez **Copier**.
4. Allez dans `C:\Utilisateurs\Depannage` et choisissez **Coller**.

Étape 3 : Que faire si un fichier refuse d'être déplacé ?
Si pendant le transfert d'un dossier, Windows affiche un message *"Accès refusé"* ou *"Fichier en cours d'utilisation"* :
1. Cochez la case **"Faire ceci pour tous les éléments actuels"**.
2. Cliquez sur le bouton **Ignorer** (Ne cliquez pas sur Annuler). Windows déplacera tout le reste et laissera seulement le petit fichier qui bloque.
Une fois ces étapes terminées, l'ancien dossier `C:\Utilisateurs\AncienCompte` sera presque vide et vous aurez récupéré toutes vos affaires.
Dites-moi si vous avez réussi à déplacer les premiers gros dossiers (comme les Vidéos ou les Téléchargements) et si le disque commence à respirer !

Une fois le transfert terminé, voulez-vous que l'on vérifie ensemble comment **récupérer vos favoris Internet** ou vos **anciens mots de passe de navigateur** depuis le dossier AppData que vous venez de copier ?





---
**Parents :** [[Ordi Dépannage]]
