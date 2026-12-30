---
{"dg-publish":true,"permalink":"/prive/09-windows11-aides/supprimer-cle-de-registre/","dg-note-properties":{}}
---

Il est impossible de supprimer certaines lignes du registre
C'est un problème très fréquent avec Adobe. Le message "Impossible de supprimer, erreur d'accès refusé" se produit parce que le système d'exploitation Windows verrouille ces clés, soit parce qu'un service Adobe fantôme tourne encore en tâche de fond, soit parce que les autorisations de sécurité appartiennent à un profil système bloqué. 
malekal.com +1
Voici les 3 méthodes pour forcer la suppression de ces clés récalcitrantes, de la plus simple à la plus redoutable :
**Méthode 1 : Démarrer en Mode Sans Échec (Le plus efficace)**
Lorsque Windows démarre normalement, il lance des dizaines de micro-services cachés. En mode sans échec, seul le strict minimum est chargé, ce qui déverrouille généralement les clés de registre Adobe.
1. Restez appuyé sur la touche **Maj (Shift)** de votre clavier et cliquez sur **Démarrer > Redémarrer**.
2. Votre PC va redémarrer sur un écran bleu. Allez dans : **Dépannage** > **Options avancées** > **Paramètres** > **Redémarrer**.
3. Au redémarrage, appuyez sur la touche **4** ou **F4** pour choisir *Activer le mode sans échec*.
4. Une fois sur votre bureau (qui aura une apparence un peu différente), ouvrez regedit et tentez de supprimer les lignes Adobe. Elles devraient s'effacer sans résistance.
5. Redémarrez normalement après l'opération.
**Méthode 2 : Forcer les autorisations de la clé (Via Regedit)**
Si le mode sans échec ne suffit pas, c'est que la clé possède une sécurité appelée "Propriétaire : TrustedInstaller ou SYSTEM" qui vous interdit d'y toucher, même si vous êtes Administrateur. 
malekal.com
1. Dans l'Éditeur du Registre (regedit), faites un **clic droit** sur la clé Adobe impossible à supprimer et choisissez **Autorisations**.
2. Cliquez sur le bouton **Avancé** (en bas à droite).
3. Tout en haut, à la ligne *Propriétaire*, cliquez sur le lien bleu **Modifier**.
4. Dans la case blanche, écrivez exactement le mot Administrateurs (au pluriel) puis cliquez sur **Vérifier les noms** et validez par **OK**.
5. Cochez la case **"Remplacer le propriétaire des sous-conteneurs et des objets"** qui vient d'apparaître juste en dessous du propriétaire.
6. Cliquez sur **Appliquer**.
7. De retour sur la petite fenêtre des autorisations, cliquez sur la ligne **Administrateurs**, cochez la case **Autoriser** en face de **Contrôle total**, puis validez par OK.
8. Faites un clic droit sur la clé : vous pouvez maintenant la **Supprimer**. 
**Méthode 3 : L'arme absolue (PowerRun)**
Si vous ne voulez pas modifier les autorisations à la main ou que cela reste bloqué, il existe un minuscule utilitaire gratuit et portable appelé [PowerRun](https://power-run.de/) (développé par Sordum). 
Cet outil permet de lancer l'Éditeur du Registre avec les privilèges "NT AUTHORITY\\SYSTEM", c'est-à-dire un niveau de droit supérieur à celui d'un administrateur standard. Face à ce niveau d'autorisation, aucune clé du registre ne peut résister ou refuser la suppression. 
Avez-vous réussi à supprimer la clé en utilisant le **Mode Sans Échec** (Méthode 1), ou préférez-vous que l'on tente de débloquer la situation avec les **Autorisations** ?
Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

---
**Parents :** [[Prive/09 Windows11_aides/00 Windows11_aides\|Prive/09 Windows11_aides/00 Windows11_aides]]
