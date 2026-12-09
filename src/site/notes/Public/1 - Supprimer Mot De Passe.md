---
{"dg-publish":true,"permalink":"/public/1-supprimer-mot-de-passe/","dg-note-properties":{}}
---



Pour enlever le mot de passe sur **Windows 10 ou Windows 11**, la méthode dépend du type de compte que vous utilisez (un compte local ou un compte Microsoft connecté à Internet). \[[1](https://www.reddit.com/r/LegionGo/comments/1qtmt3t/how_to_remove_password_windows_11_im_the_only_one/?tl=fr)\]
Voici les solutions pas à pas pour supprimer la demande de mot de passe au démarrage :

---

Cas 1 : Vous utilisez un Compte Local (Le plus simple)
Si votre session n'est pas liée à une adresse e-mail, vous pouvez supprimer le mot de passe pour qu'il n'y en ait plus du tout. \[[1](https://www.reddit.com/r/LegionGo/comments/1qtmt3t/how_to_remove_password_windows_11_im_the_only_one/?tl=fr)\]
1. Ouvrez les **Paramètres** de Windows (touches `Windows + I`).
2. Allez dans **Comptes**, puis cliquez sur **Options de connexion** à gauche.
3. Cliquez sur **Mot de passe**, puis sur le bouton **Modifier**.
4. Entrez votre mot de passe actuel et cliquez sur **Suivant**.
5. À l'étape suivante, **laissez tous les champs vides** (Nouveau mot de passe, Confirmer, etc.).
6. Cliquez sur **Suivant**, puis sur **Terminer**. Votre PC démarrera désormais directement sans rien demander. \[[1](https://learn.microsoft.com/fr-fr/answers/questions/4258286/comment-supprimer-le-mot-de-passe-au-demarrage-de), [2](https://support.microsoft.com/fr-fr/accounts-billing/security/change-or-reset-your-microsoft-account-password-in-windows), [3](https://www.youtube.com/watch?v=m3rT_l7b1pk), [4](https://www.reddit.com/r/LegionGo/comments/1qtmt3t/how_to_remove_password_windows_11_im_the_only_one/?tl=fr)\]

---

Cas 2 : Vous utilisez un Compte Microsoft (Connexion automatique)
Si votre compte utilise une adresse e-mail (Outlook, Hotmail, etc.), Microsoft ne permet pas de supprimer le mot de passe, mais vous pouvez forcer Windows à le **saisir automatiquement pour vous** au démarrage. \[[1](https://www.youtube.com/watch?v=C9g7ODGnJ0o), [2](https://www.reddit.com/r/LegionGo/comments/1qtmt3t/how_to_remove_password_windows_11_im_the_only_one/?tl=fr)\]

**Étape préliminaire (Obligatoire sur Windows 11 et versions récentes) :**
1. Allez dans **Paramètres** > **Comptes** > **Options de connexion**.
2. Cherchez l'option *"Pour plus de sécurité, autorisez uniquement la connexion Windows Hello..."* et basculez le bouton sur **Désactivé**. \[[1](https://support.lenovo.com/fr/fr/solutions/ht503518), [2](https://support.lenovo.com/be/fr/solutions/ht503518), [3](https://learn.microsoft.com/fr-fr/answers/questions/4258286/comment-supprimer-le-mot-de-passe-au-demarrage-de)\]

**Configurer l'ouverture automatique :**
1. Appuyez simultanément sur les touches **Windows + R** de votre clavier pour ouvrir la boîte de dialogue *Exécuter*. \[[1](https://www.reddit.com/r/LegionGo/comments/1qtmt3t/how_to_remove_password_windows_11_im_the_only_one/?tl=fr)\]
2. Tapez `netplwiz` et appuyez sur **Entrée**. \[[1](https://www.youtube.com/watch?v=WBpN9tFCS-8), [2](https://www.reddit.com/r/LegionGo/comments/1qtmt3t/how_to_remove_password_windows_11_im_the_only_one/?tl=fr)\]
3. Dans la fenêtre qui s'ouvre, cliquez sur le nom de votre session dans la liste. \[[1](https://www.youtube.com/watch?v=WBpN9tFCS-8), [2](https://www.reddit.com/r/LegionGo/comments/1qtmt3t/how_to_remove_password_windows_11_im_the_only_one/?tl=fr)\]
4. **décochez** la case tout en haut : *"Les utilisateurs doivent entrer un nom d'utilisateur et un mot de passe pour utiliser cet ordinateur"*. *(Si la case n'apparaît pas, assurez-vous d'avoir bien fait l'étape préliminaire ci-dessus)*. \[[1](https://www.youtube.com/watch?v=WBpN9tFCS-8), [2](https://www.reddit.com/r/LegionGo/comments/1qtmt3t/how_to_remove_password_windows_11_im_the_only_one/?tl=fr)\]
5. Cliquez sur **Appliquer**. \[[1](https://www.youtube.com/watch?v=WBpN9tFCS-8), [2](https://www.reddit.com/r/LegionGo/comments/1qtmt3t/how_to_remove_password_windows_11_im_the_only_one/?tl=fr)\]
6. Une fenêtre vous demande de confirmer : tapez votre **adresse e-mail complète** dans le champ utilisateur, puis écrivez votre **mot de passe Microsoft actuel** dans les deux cases du bas. \[[1](https://www.youtube.com/watch?v=WBpN9tFCS-8), [2](https://www.reddit.com/r/LegionGo/comments/1qtmt3t/how_to_remove_password_windows_11_im_the_only_one/?tl=fr)\]
7. Cliquez sur **OK**, puis redémarrez votre PC pour tester. \[[1](https://support.lenovo.com/fr/fr/solutions/ht503518), [2](https://www.youtube.com/watch?v=WBpN9tFCS-8)\]

---

Cas 3 : Supprimer le mot de passe au retour de veille
Si Windows vous demande le mot de passe uniquement lorsque l'écran s'éteint après une absence : \[[1](https://lecrabeinfo.net/tutoriels/windows-11-supprimer-le-mot-de-passe-au-demarrage-du-pc/)\]
1. Allez dans **Paramètres** > **Comptes** > **Options de connexion**.
2. Cherchez l'option **Exiger une connexion** (ou *Demander une reconnexion après votre absence*).
3. Changez le menu déroulant pour sélectionner **Jamais**. \[[1](https://learn.microsoft.com/fr-fr/answers/questions/4258286/comment-supprimer-le-mot-de-passe-au-demarrage-de), [2](https://lecrabeinfo.net/tutoriels/windows-11-supprimer-le-mot-de-passe-au-demarrage-du-pc/)\]

Si vous rencontrez un blocage, précisez-moi :
* Êtes-vous actuellement **bloqué sur l'écran de verrouillage** (mot de passe oublié) ?
* Utilisez-vous un **code PIN à 4 chiffres** ou un long **mot de passe** ?
Je pourrai ainsi adapter la procédure si la case `netplwiz` reste invisible ou si vous devez réinitialiser un compte bloqué.


Supprimer avant de rentrer dans Windows
2 octobre 2026

Si vous êtes **bloqué sur l'écran de verrouillage** et que vous ne pouvez pas entrer dans Windows parce que vous avez perdu votre mot de passe, vous devez utiliser le CD d'installation de Windows sur lequel vous venez de forcer le démarrage.
Voici la méthode technique appelée "l'astuce des touches d'accessibilité" qui permet de supprimer ou modifier le mot de passe **sans perdre vos fichiers** : \[[1](https://www.youtube.com/watch?v=ooB3EFZuFBg), [2](https://www.youtube.com/watch?v=_nO9GG41xmw)\]

Étape 1 : Ouvrir l'invite de commandes depuis le CD
1. Démarrez votre PC ASUS sur le CD de Windows (comme vu précédemment).
2. Sur le premier écran (choix de la langue), n'appuyez pas sur Installer. Appuyez simultanément sur les touches **Maj + F10** (ou **Shift + F10**) de votre clavier.
3. Une fenêtre noire (Invite de commandes) va s'ouvrir. \[[1](https://www.youtube.com/watch?v=_nO9GG41xmw)\]

Étape 2 : Remplacer l'outil d'accessibilité (La ruse)
Vous devez localiser votre disque dur principal (généralement `C:` ou `D:` dans cet environnement de secours).
1. Tapez `C:` et appuyez sur **Entrée**, puis tapez `dir` et appuyez sur **Entrée**. Si vous voyez un dossier nommé *Windows*, vous êtes sur le bon disque. Sinon, essayez avec `D:`, puis `dir`.
2. Une fois sur le bon disque (appelons-le `C:`), tapez les commandes suivantes l'une après l'autre en appuyant sur **Entrée** à chaque ligne :
3. cmd
```
cd windows\system32
ren utilman.exe utilman.exe.bak
copy cmd.exe utilman.exe
```
1. Utilisez le code avec précaution.
2. 
3. Fermez la fenêtre noire, quittez l'installation et **redémarrez le PC normalement** (en débranchant ou éjectant le CD). \[[1](https://www.youtube.com/watch?v=ooB3EFZuFBg)\]

Étape 3 : Supprimer le mot de passe sur l'écran de connexion
1. Vous êtes de retour sur votre écran de verrouillage Windows habituel.
2. En bas à droite de l'écran, cliquez sur l'icône **Accessibilité** (le petit bonhomme ou l'icône de compteur).
3. Grâce à la ruse de l'étape 2, une fenêtre noire s'ouvre à la place du menu classique.
4. Pour voir le nom exact de votre compte, tapez : `net user` et appuyez sur **Entrée**.
5. Pour effacer le mot de passe de votre compte, tapez la commande suivante (remplacez *VotreNom* par le nom exact de votre session trouvé juste avant) :
6. cmd
```
net user "VotreNom" ""
```
1. Utilisez le code avec précaution.
2. 
3. *(Les deux guillemets à la fin signifient "mot de passe vide")*.
4. Fermez la fenêtre noire. Cliquez sur votre session et appuyez sur **Entrée** : vous entrez dans Windows sans aucun mot de passe ! \[[1](https://www.youtube.com/watch?v=ooB3EFZuFBg)\]

Une fois dans Windows, il est fortement conseillé de refaire la manipulation inverse sur le CD pour remettre le fichier `utilman.exe` d'origine pour des raisons de sécurité. \[[1](https://www.youtube.com/watch?v=_nO9GG41xmw)\]
Rencontrez-vous un **message d'erreur** spécifique lors de la saisie de ces commandes, ou préférez-vous une méthode de **réinitialisation totale d'usine** si vous n'avez pas de données importantes à garder ?

---
**Parents :** [[Ordi Dépannage]]
