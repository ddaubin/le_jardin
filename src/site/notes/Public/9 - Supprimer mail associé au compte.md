---
{"dg-publish":true,"permalink":"/public/9-supprimer-mail-associe-au-compte/","dg-note-properties":{}}
---



Supprimer mail associé a mon compte
23:01

Puisque vous êtes désormais connecté sur votre nouvelle session locale (qui fonctionne sans mot de passe), il existe une dernière sécurité à retirer : Windows 10 a tendance à reconnecter automatiquement votre ancienne adresse e-mail en arrière-plan pour les applications (comme le Windows Store ou Mail), ce qui pourrait bloquer à nouveau le PC à l'avenir.
Pour **supprimer définitivement toute trace de cet e-mail** et garder un compte 100 % local et libre, voici la procédure :

Étape 1 : Retirer l'e-mail des paramètres de comptes
1. Ouvrez les **Paramètres** de Windows (touches `Windows + I`).
2. Cliquez sur **Comptes**.
3. Dans la colonne de gauche, cliquez sur **E-mail et comptes** (ou *Comptes de messagerie et d'application*).
4. Regardez la section intitulée **Comptes utilisés par d'autres applications**.
5. Cliquez sur l'adresse e-mail que vous souhaitez supprimer.
6. Cliquez sur le bouton **Supprimer**, puis validez en cliquant sur **Oui**.
7. *(Si le bouton "Supprimer" n'apparaît pas et que vous voyez "Gérer", cela signifie que l'e-mail est encore lié à une application ouverte. Passez à l'étape suivante).*

---

Étape 2 : Dissocier le compte de synchronisation
1. Toujours dans le menu **Comptes**, cliquez sur **Vos informations** dans la colonne de gauche.
2. Si vous voyez votre adresse e-mail affichée sous votre prénom, cherchez un lien en bleu texte qui dit : **"Se connecter plutôt avec un compte local"** ou **"Arrêter la connexion automatique à toutes les applications Microsoft"**.
3. Cliquez dessus et suivez les instructions à l'écran (Windows va simplement vous confirmer que le compte devient local).

---

Étape 3 : Nettoyer le gestionnaire d'identifiants (Dernière étape)
Pour être certain que Windows ne tente plus jamais de vous demander le mot de passe de cette adresse e-mail :
1. Dans la barre de recherche Windows (en bas à gauche), tapez `Gestionnaire d'identifiants` et ouvrez-le.
2. Cliquez sur **Identifiants Windows**.
3. Déroulez la liste : dès que vous voyez une ligne contenant votre ancienne adresse e-mail ou le mot `MicrosoftAccount:user=...`, cliquez dessus.
4. Cliquez sur **Supprimer** et validez.
Une fois ces actions terminées, votre ordinateur est totalement libéré de ce compte Microsoft. Il n'y a plus aucun risque que le PC ne se bloque au démarrage.

Maintenant que le PC est propre, dites-moi si vous souhaitez :
* Rétablir le système de sécurité d'origine (**remettre le fichier `utilman.exe` classique**) pour que l'écran de verrouillage soit parfaitement propre.
* **Supprimer définitivement les dossiers de l'ancien compte** qui prennent encore de la place (puisque la copie est finie et le fichier `NTUSER.DAT` ignoré).
Je n arrive pas a empecher auslogic defragmentation de démarrer avec,Windows
23:18

Pour empêcher **Auslogics Disk Defrag** de se lancer automatiquement au démarrage de Windows 10, le logiciel utilise généralement une tâche planifiée ou une clé de registre persistante qui contourne le Gestionnaire des tâches classique.
Voici les **3 méthodes infaillibles** pour lui bloquer définitivement la route :

Méthode 1 : Désactiver le planificateur intégré d'Auslogics (Le plus efficace)
Le logiciel possède sa propre option de démarrage cachée dans ses réglages :
1. Ouvrez l'application **[Auslogics Disk Defrag](https://www.01net.com/telecharger/utilitaire/optimiseurs_et_tests/auslogics-disk-defrag.html)**.
2. Dans le menu du haut, cliquez sur **Settings** (Paramètres), puis sur **Program Settings** (Paramètres du programme).
3. Dans la colonne de gauche, allez sur l'onglet **General** (Général).
4. **Décochez** la case : *"Launch program at Windows startup"* (Lancer le programme au démarrage de Windows).
5. Allez ensuite sur l'onglet **Integration** (Intégration) ou **Scheduler** (Planificateur) si disponible, et vérifiez qu'aucune défragmentation automatique en arrière-plan n'est activée.
6. Cliquez sur **OK** ou **Apply** pour enregistrer.

---

Méthode 2 : Traquer l'application dans les Tâches Planifiées
Si le logiciel s'obstine, c'est qu'il a créé une tâche système qui force son ouverture :
1. Appuyez sur les touches **Windows + R**, tapez `taskschd.msc` et appuyez sur **Entrée**.
2. Dans la colonne de gauche, cliquez sur le dossier **Bibliothèque du Planificateur de tâches**.
3. Dans la liste centrale, cherchez une ligne contenant le nom **Auslogics** ou **DiskDefrag**.
4. Faites un **clic droit** sur cette tâche et sélectionnez **Désactiver** (ou *Supprimer*).

---

Méthode 3 : Le bloquer via le Gestionnaire des tâches
Pour vérifier que la méthode classique est bien configurée :
1. Appuyez simultanément sur **Ctrl + Maj + Échap** pour ouvrir le *Gestionnaire des tâches*.
2. Si vous voyez une petite fenêtre simplifiée, cliquez sur **Plus de détails** tout en bas.
3. Allez sur l'onglet **Démarrage** (icône de compteur de vitesse ou onglet textuel).
4. Cherchez **Auslogics Disk Defrag** ou *Auslogics BoostSpeed* dans la liste.
5. Cliquez dessus, puis cliquez sur le bouton **Désactiver** en bas à droite (son statut doit passer à *Désactivé*).
Une fois ces manipulations faites, redémarrez votre PC pour vérifier que le logiciel reste enfin fermé.

Dites-moi si l'une de ces méthodes a fonctionné. Si le logiciel résiste encore, je peux vous aider à :
* Utiliser un outil gratuit comme **Autoruns** pour débusquer sa clé de démarrage invisible.
* Le **désinstaller proprement** si vous préférez utiliser le défragmenteur d'origine de Windows 10 (qui fait le même travail automatiquement sans ralentir le PC).

Je ne trouve pas gestionnaire d identifiant
23:41

Si vous ne trouvez pas le **Gestionnaire d'identification** en le cherchant dans la barre de recherche, ==c'est simplement parce que Windows 10 utilise parfois des traductions différentes selon les mises à jour== (comme *Gestionnaire d'identification* ou *Informations d'identification*).
Voici les deux méthodes les plus simples pour l'ouvrir directement sans chercher :

Méthode 1 : La commande rapide (Le plus simple)
1. Appuyez simultanément sur les touches **Windows + R** de votre clavier pour ouvrir la boîte de dialogue *Exécuter*.
2. Copiez et collez exactement cette commande :
3. text
```
control /name Microsoft.CredentialManager
```
1. Utilisez le code avec précaution.
2. 
3. Appuyez sur **Entrée**. La fenêtre va s'ouvrir instantanément.

---

Méthode 2 : Passer par le Panneau de configuration
Si vous préférez y aller à la souris :
1. Ouvrez le **Panneau de configuration** (vous pouvez taper `control` dans la boîte *Windows + R*).
2. Tout en haut à droite, vérifiez que l'option *Afficher par :* est réglée sur **Grandes icônes** (ou *Petites icônes*).
3. Cherchez et cliquez sur **Gestionnaire d'identification** (il y a une icône de coffre-fort vert avec des clés).
Une fois la fenêtre ouverte, cliquez sur la section **Identifiants Windows** à droite pour chercher et supprimer les lignes contenant votre ancienne adresse e-mail.

Dites-moi si la commande a bien fonctionné pour ouvrir le coffre-fort.
Une fois cette étape validée, souhaitez-vous que l'on s'occupe de **remettre le fichier de sécurité d'origine (`utilman.exe`)** à l'aide d'une commande rapide pour que votre écran de verrouillage redevienne 100 % d'origine ?


Le mail n apparaît nulle part et pourtant il continue a vouloir se connecter
23:47

Si votre adresse e-mail continue de tenter de se connecter alors qu'elle est invisible dans le Gestionnaire d'identification et les paramètres de comptes, ==c'est parce que Windows 10 la garde en mémoire dans une zone système cachée appelée le **fournisseur d'identité Microsoft (TokenBroker)** ou via des tâches liées à votre ancienne session==.
Voici les **3 étapes radicales** pour forcer Windows à oublier définitivement cet e-mail :

Étape 1 : Nettoyer le dossier système des comptes Microsoft
Windows stocke les jetons (tokens) de connexion dans un dossier caché. Les vider va couper la tentative de connexion automatique :
1. Appuyez sur les touches **Windows + R** pour ouvrir la boîte *Exécuter*.
2. Copiez et collez ce chemin exact et appuyez sur **Entrée** :
3. text
```
%localappdata%\Packages\Microsoft.AccountsControl_cw5n1h2txyewy\LocalState
```
1. Utilisez le code avec précaution.
2. 
3. Une fenêtre s'ouvre. Vous devriez y voir un dossier nommé **MicrosoftAccount**.
4. **Supprimez complètement ce dossier MicrosoftAccount** (faites un clic droit -> Supprimer). Cela va réinitialiser les demandes de connexion fantômes de Windows.

---

Étape 2 : Supprimer l'ancien compte utilisateur (Si la copie est finie)
Si l'e-mail tente encore de s'ouvrir, c'est probablement parce que votre ancienne session bloquée est toujours présente sur le disque et que Windows tente de synchroniser ses services en arrière-plan. Puisque vous avez déplacé vos 68 Go de fichiers, il faut supprimer ce vieux compte :
1. Faites un clic droit sur le bouton **Démarrer** et choisissez **Invite de commandes (en tant qu'administrateur)**.
2. Tapez `net user` pour revoir la liste des comptes.
3. Tapez la commande suivante pour détruire définitivement l'ancien compte (remplacez `AncienNom` par le nom exact de votre ancienne session bloquée) :
4. cmd
```
net user "AncienNom" /delete
```
1. Utilisez le code avec précaution.
2. 
3. Allez ensuite dans `C:\Utilisateurs\` et si le dossier de votre ancien compte est encore là, supprimez-le manuellement pour de bon.

---

Étape 3 : Désactiver l'affichage de l'e-mail sur l'écran de verrouillage
Parfois, Windows essaie simplement d'afficher l'e-mail sur l'écran d'accueil par habitude visuelle :
1. Allez dans les **Paramètres** de Windows (`Windows + I`) > **Comptes** > **Options de connexion**.
2. Faites défiler la page tout en bas jusqu'à la section *Confidentialité*.
3. **Désactivez** l'option : *"Afficher les détails du compte tels que mon adresse de messagerie sur l'écran de connexion"*.
Une fois ces étapes validées, redémarrez votre PC. Les fenêtres intempestives ou les tentatives de connexion en arrière-plan auront totalement disparu.

Dites-moi si le harcèlement de connexion a enfin cessé après le redémarrage.
Maintenant que tout votre système est opérationnel sur votre nouvelle session, souhaitez-vous que l'on termine en beauté en **remettant le fichier d'accessibilité d'origine (`utilman.exe`)** pour sécuriser définitivement votre écran d'accueil ?

Auslogic n appait nulle part et cependant il est toujours actif au démarrage
23:57
Si Auslogics Disk Defrag continue de s'ouvrir tout seul alors qu'il est introuvable dans le Gestionnaire des tâches ou les Paramètres, c'est qu'il s'est installé en tant que Service système d'arrière-plan ou qu'il utilise le planificateur Windows caché.
Voici les 3 méthodes avancées pour l'éradiquer définitivement du démarrage :
Méthode 1 : Désactiver le Service Auslogics (Le plus probable)
Certaines versions d'Auslogics installent un service invisible qui tourne en permanence, même si le logiciel est fermé.
1. Appuyez sur les touches Windows + R, tapez services.msc et appuyez sur Entrée.
2. Dans la liste (classée par ordre alphabétique), cherchez une ligne nommée Auslogics Disk Defrag Service, Auslogics Defrag ou BoostSpeed.
3. Faites un clic droit dessus et sélectionnez Propriétés.
4. Dans la fenêtre qui s'ouvre, cliquez sur le bouton Arrêter (si le service est en cours d'exécution).
5. Dans le menu déroulant Type de démarrage, changez "Automatique" par Désactivé.
6. Cliquez sur Appliquer puis sur OK.
Méthode 2 : Nettoyer le dossier de démarrage masqué
Il arrive que le logiciel glisse un raccourci secret dans le dossier de démarrage profond de Windows :
1. Appuyez sur Windows + R, tapez exactement shell:common startup et validez.
2. Une fenêtre de dossier s'ouvre. Si vous voyez une icône Auslogics, faites un clic droit et Supprimez-la.
3. Faites à nouveau Windows + R, tapez cette fois shell:startup et validez.
4. Si l'icône Auslogics s'y trouve, supprimez-la également.
Méthode 3 : Nettoyer la Clé de Registre "Run"
Si le logiciel s'accroche, c'est qu'il est inscrit directement dans les veines du système (le Registre) :
1. Appuyez sur Windows + R, tapez regedit et appuyez sur Entrée.
2. Dans la colonne de gauche, déroulez les dossiers en suivant ce chemin exact :
HKEY\_LOCAL\_MACHINE > SOFTWARE > Microsoft > Windows > CurrentVersion > Run
3. Regardez dans la partie droite de la fenêtre. Si vous voyez une ligne appelée Auslogics ou DiskDefrag, faites un clic droit dessus et sélectionnez Supprimer.
4. Faites exactement la même vérification dans cet autre chemin :
HKEY\_CURRENT\_USER > SOFTWARE > Microsoft > Windows > CurrentVersion > Run
💡 L'Alternative Ultime : La désinstallation propre
Puisque vous êtes désormais sur une session Windows 10 toute neuve et rapide, ce logiciel tiers ne vous est plus d'aucune utilité. Windows 10 intègre par défaut son propre défragmenteur/optimiseur (parfaitement invisible et adapté aux disques durs comme aux SSD).
Si vous souhaitez supprimer complètement Auslogics pour libérer votre mémoire vive :
1. Allez dans Paramètres > Applications.
2. Cliquez sur Auslogics Disk Defrag et choisissez Désinstaller.
Redémarrez votre ordinateur après ces manipulations : le logiciel aura enfin totalement disparu de votre écran au démarrage ! Tout est rentré dans l'ordre ?


---
**Parents :** [[Ordi Dépannage]]
