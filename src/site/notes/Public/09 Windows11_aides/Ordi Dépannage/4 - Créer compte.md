---
{"dg-publish":true,"permalink":"/public/09-windows11-aides/ordi-depannage/4-creer-compte/","dg-note-properties":{}}
---



Net user me dit que le mot de passe est lié au compte Windows
2 octobre 2026

==Ce message signifie que votre session utilise un **compte Microsoft en ligne** (une adresse e-mail Outlook, [Hotmail](https://support.microsoft.com/fr-fr/accounts-billing/manage/how-to-sign-in-to-hotmail) ou Gmail) et non un compte local==. La commande `net user` ne peut pas vider directement le mot de passe d'un compte en ligne.
Pour contourner ce problème sans réinstaller Windows, la solution la plus simple consiste à utiliser la fenêtre noire (qui est toujours ouverte) pour **créer un tout nouveau compte Administrateur local**. Vous pourrez ainsi entrer dans l'ordinateur et récupérer tous vos fichiers.
Voici comment faire, étape par étape :

1. Créer un nouveau compte administrateur
Dans la fenêtre noire sur votre écran de verrouillage, tapez les trois commandes suivantes l'une après l'autre (appuyez sur **Entrée** après chaque ligne) :

cmd
```
net user Depannage /add
net localgroup Administrateurs Depannage /add
exit
```
Utilisez le code avec précaution.

*(Note : Si votre Windows est en anglais, remplacez `Administrateurs` par `Administrators`)*.

2. Vous connecter à ce nouveau compte
1. Redémarrez votre PC normalement.
2. Sur l'écran de verrouillage, en bas à gauche, vous allez voir apparaître un nouvel utilisateur nommé **Depannage**.
3. Cliquez dessus. Il n'a **aucun mot de passe**, appuyez simplement sur **Entrée** pour l'ouvrir. Windows va mettre 1 ou 2 minutes à préparer le bureau.

3. Récupérer vos données importantes
Une fois sur le bureau de cette session de secours, vous avez accès à tout le disque dur :
1. Ouvrez l'**Explorateur de fichiers** (l'icône de dossier jaune).
2. Allez dans **Ce PC** > **Disque local (C:)** > **Utilisateurs**.
3. Double-cliquez sur le dossier qui porte le nom de votre **ancienne session** bloquée.
4. Windows va vous dire que vous n'avez pas l'autorisation, cliquez sur **Continuer** (grâce au statut Administrateur, il va vous donner l'accès).
5. Vous y trouverez tous vos fichiers personnels (*Bureau*, *Documents*, *Images*, *Téléchargements*). Vous pouvez les copier sur une clé USB ou un disque dur externe pour les mettre à l'abri.
Une fois vos fichiers sauvés, vous pourrez choisir de réinitialiser proprement le PC pour repartir à zéro, ou continuer d'utiliser ce nouveau compte ! Tout s'est bien passé pour créer le compte ?




---
**Parents :** [[Public/09 Windows11_aides/Ordi Dépannage/0 - Ordi Dépannage\|0 - Ordi Dépannage]]
