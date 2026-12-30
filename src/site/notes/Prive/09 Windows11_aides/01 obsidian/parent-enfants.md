---
{"dg-publish":true,"permalink":"/prive/09-windows11-aides/01-obsidian/parent-enfants/","dg-note-properties":{}}
---


Voici comment réparer vos liens asymétriques et automatiser cette structure :

1. La méthode recommandée : Propriétés + Vue dynamique

Cette approche élimine le besoin de maintenir deux liens manuellement et garantit que la liste des enfants est toujours à jour.

1. **Dans chaque note enfant :** Ajoutez une propriété (en tapant `---` tout en haut de la note ou via la commande _Ajouter une propriété de fichier_) nommée `parent` contenant le lien vers la note mère :
    
    yaml
    
    ```
    ---
    parent: "[[Nom de la note Parent]]"
    ---
    ```
    
    Utilisez le code avec précaution.
    
2. **Dans la note parente :** Au lieu d'écrire la liste des enfants à la main, insérez une vue dynamique qui va automatiquement chercher toutes les notes ayant cette page comme `parent` :
    - **Avec la fonctionnalité native _Bases_ (Obsidian 1.9+) :** Créez une base ou intégrez une vue filtrée où la propriété `parent` contient le lien vers la note actuelle.
    - **Avec le plugin communautaire _Dataview_ :** Collez simplement ce bloc de code dans la note parente :
        
        markdown
        
        ````
        ```dataview
        LIST
        FROM [[]]
        WHERE parent = this.file.link
        ```
        ````
        
        Utilisez le code avec précaution.
        

2. Comment réparer vos liens asymétriques existants ?

Si vous avez déjà créé plusieurs liens dans le désordre et souhaitez retrouver tous les enfants qui pointent vers un parent pour les réorganiser :

- **Utiliser le panneau des rétroliens (Backlinks) :** Ouvrez la note parente, puis ouvrez le panneau latéral droit et cliquez sur l'onglet **Rétroliens** (icône de lien avec une flèche). Toutes les notes enfants qui citent ce parent y apparaissent automatiquement, même si le lien n'est pas écrit dans le corps de la note parente.
- **Automatiser la hiérarchie avec le plugin _Breadcrumbs_ :** Si vous souhaitez naviguer visuellement entre parents, enfants et notes sœurs sans toucher au contenu de vos notes, installez le plugin communautaire **Breadcrumbs**. Il lit vos liens ou vos propriétés `parent` et affiche automatiquement un fil d'Ariane (barre de navigation) en haut de chaque note, rendant les liens bidirectionnels visibles partout.

Comparatif rapide des approches

|Méthode|Effort de maintenance|Affichage sur le site Vercel (Digital Garden / Quartz)|
|---|---|---|
|**Liens manuels des deux côtés**|Élevé (risque d'oubli)|Fonctionne partout nativement|
|**Propriété `parent` + Dataview**|Faible (100 % automatique)|Compatible (les requêtes Dataview sont rendues en HTML statique par Digital Garden)|
|**Plugin Breadcrumbs**|Faible|Uniquement visible dans Obsidian (pas sur le site web)|

Comparatif rapide des approches

Exporter vers Sheets

Souhaitez-vous que ces relations parent-enfant **s'affichent également sous forme de menu ou de liste sur votre site Vercel**, ou cherchez-vous uniquement à organiser votre navigation **à l'intérieur d'Obsidian** ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

Utiliser le panneau des rétroliens (Backlinks) : Ouvrez la note parente, puis ouvrez le panneau latéral droit et cliquez sur l'onglet Rétroliens (icône de lien avec une flèche). Toutes les notes enfants qui citent ce parent y apparaissent automatiquement, même si le lien n'est pas écrit dans le corps de la note parente je ne sais pas ouvrir ce panneau

11 décembre 2026

Pour ouvrir le panneau des rétroliens dans Obsidian, ==**cliquez sur la petite icône en haut à droite de la fenêtre (un carré avec une barre latérale à droite) ou utilisez la palette de commandes**==.

Voici les 3 façons les plus simples de l'afficher selon votre préférence :

1. Avec la souris (le plus rapide)

2. Regardez tout en haut à droite de votre fenêtre Obsidian, juste sous le bouton pour fermer la fenêtre.
3. Cliquez sur l'icône **Développer le panneau latéral droit** (elle ressemble à un rectangle divisé avec une colonne sur la droite).
4. Dans le panneau qui s'ouvre, cliquez sur l'onglet représentant **un maillon de chaîne avec une petite flèche vers la gauche** (c'est l'onglet _Rétroliens_ ou _Backlinks_).

5. Via la palette de commandes (infaillible)

Si l'icône ou l'onglet n'apparaît pas dans le panneau droit :

1. Ouvrez la note parente dont vous voulez voir les enfants.
2. Appuyez sur `Ctrl + P` (Windows/Linux) ou `Cmd + P` (Mac) pour ouvrir la palette de commandes.
3. Tapez **Rétroliens** (ou _Backlinks_ si votre interface est en anglais).
4. Sélectionnez **Rétroliens : Afficher les rétroliens** dans la liste. Le panneau s'ouvrira automatiquement au bon endroit.

5. Afficher les rétroliens directement en bas de la note

Si vous ne voulez plus avoir à ouvrir le panneau latéral droit :

1. Ouvrez la palette de commandes (`Ctrl + P` ou `Cmd + P`).
2. Tapez **Rétroliens** et choisissez **Rétroliens : Basculer les rétroliens dans le document**.
3. Une section **Mentions liées** apparaîtra désormais tout en bas du texte de vos notes, listant automatiquement tous les enfants qui pointent vers la page ouverte.

_Note : Si aucune de ces options n'apparaît dans la palette de commandes, allez dans **Paramètres** (icône engrenage en bas à gauche) > **Plugins principaux** et vérifiez que l'option **Rétroliens** est bien activée._

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

il ne montre que les enfants avec lien symetrique chez le parent, ce n'était pas le but

11 décembre 2026

Si le panneau des rétroliens ne vous affiche que les enfants déjà liés dans le parent, ==c'est que **vous regardez l'onglet « Liens sortants » (Outgoing links) au lieu de « Rétroliens » (Backlinks)**, ou que vos liens dans les enfants sont stockés dans des propriétés non reconnues==.

Voici comment afficher uniquement les notes qui pointent vers votre parent **sans que le parent ne les cite** :

1. Vérifier que vous êtes sur le bon onglet du panneau droit

Dans le panneau latéral droit d'Obsidian, deux icônes se ressemblent beaucoup :

- **Liens sortants** (un maillon avec une flèche vers la **droite** `->`) : liste les liens écrits _dans_ le parent. C'est celui qui vous montre vos liens symétriques.
- **Rétroliens** (un maillon avec une flèche vers la **gauche** `<-`) : liste toutes les notes externes qui citent le parent (même si le parent ne les cite pas).
- **Vérifier la section « Mentions non liées » :** Dans cet onglet Rétroliens, dépliez également la rubrique **Mentions non liées** (Unlinked mentions) tout en bas : Obsidian y affiche les notes qui mentionnent le nom du parent sans avoir mis de crochets `[[ ]]`, avec un bouton **Lier** en un clic pour réparer l'oubli.

2. Attention aux liens placés dans les « Propriétés » (Frontmatter)

Si vous avez créé le lien vers le parent **dans les propriétés** tout en haut de la note enfant (ex: `parent: [[Nom du Parent]]`) :

- Obsidian détecte normalement ces liens dans les rétroliens.
- **Mais** si vous avez oublié les guillemets autour du lien en mode source (`parent: [[Parent]]` au lieu de `parent: "[[Parent]]"`), Obsidian l'interprète comme du texte invalide et **ne le compte pas comme un lien**.

3. La méthode infaillible pour réparer : une recherche globale

Pour lister immédiatement toutes les notes enfants qui citent votre parent (dans le texte ou dans les propriétés, avec ou sans crochets) afin de les réparer :

1. Ouvrez la recherche globale à gauche (`Ctrl + Shift + F` ou `Cmd + Shift + F`).
2. Tapez exactement le nom de votre note parente (par exemple : `"Le Jardin"`).
3. Obsidian vous affiche **toutes** les notes du coffre contenant ce texte, qu'elles soient liées en retour dans le parent ou non.

Dans les notes enfants que vous avez créées, comment avez-vous écrit le lien vers le parent : **dans le texte de la note** (`[[Parent]]`) ou **dans les propriétés** tout en haut ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

je suis bein sur les retroliens et il ny a rien dans les mentions non liées, alors qu'il devrait y en avoir plusieurs

11 décembre 2026

Si l'onglet Rétroliens et les mentions non liées sont totalement vides alors que d'autres notes pointent bien vers ce parent, ==cela indique **un fichier caché en doublon (notamment lié à la synchronisation Git/Vercel), un cache d'indexation corrompu, ou un dossier exclu des recherches**==.

Voici comment débloquer la détection dans Obsidian :

1. Vérifier s'il existe une note en doublon (Cause n°1 avec Digital Garden / Vercel)

Lorsque vous utilisez un outil de publication comme _Digital Garden_ ou _Quartz_, il est fréquent d'avoir deux notes portant le même nom dans des dossiers différents (par exemple une à la racine et une dans un sous-dossier).

- **Le symptôme.** Vos notes enfants pointent vers `[[Le Jardin]]` (qui renvoie vers la note A), mais vous êtes actuellement en train de regarder la note B (qui porte le même nom mais n'a aucun lien entrant).
- **La solution.** Appuyez sur `Ctrl + O` (ou `Cmd + O`) et tapez le nom de votre note parente. Si **deux résultats** apparaissent avec des chemins de dossiers différents, ouvrez l'autre fichier ou fusionnez-les.

2. Vérifier que le dossier des enfants n'est pas « exclu »

Obsidian masque totalement dans les rétroliens et les mentions non liées les fichiers situés dans des dossiers ignorés.

1. Allez dans **Paramètres** (engrenage en bas à gauche) > **Fichiers et liens**.
2. Regardez la ligne **Fichiers exclus** (Excluded files).
3. Vérifiez que le dossier contenant vos notes enfants n'y figure pas.

4. Reconstruire le cache d'indexation d'Obsidian

Si vous avez synchronisé ou déplacé des fichiers via Git/Vercel en dehors d'Obsidian, sa base de données interne peut ne pas avoir enregistré les liens.

1. Allez dans **Paramètres** > **Fichiers et liens**.
2. Tout en bas de la page, cliquez sur le bouton **Reconstruire le cache du coffre** (Rebuild vault cache) — _ou redémarrez simplement Obsidian après avoir fermé tous les onglets_.
3. Attendez quelques secondes que l'indexation se termine en bas à gauche, puis vérifiez à nouveau vos rétroliens.

4. Vérifier la syntaxe exacte des liens dans une note enfant

Ouvrez une de vos notes enfants et passez en **mode Source** (cliquez sur les trois petits points en haut à droite de la note > _Mode source_) pour voir le code brut :

- **Si le lien est dans le texte :** Il doit s'écrire `[[Nom exact du parent]]` (sans extension `.md`, et sans espace avant les crochets).
- **Si le lien est dans les propriétés (en haut) :** En mode source, il doit impérativement être entouré de guillemets : `parent: "[[Nom exact du parent]]"`. Sans guillemets, YAML le lit comme une liste imbriquée et ignore le lien.

Si vous faites `Ctrl + Shift + F` (recherche globale) et tapez le nom de votre note parente, est-ce que vos notes enfants apparaissent dans les résultats de recherche ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

ca y est j'ai trouvé 3 fiches, il faut que je rajoute les liens dans le parent manuellement ?

11 décembre 2026

**Non, vous n'êtes pas obligé de les ajouter à la main, mais c'est fortement recommandé si vous publiez sur Vercel**, car votre site web ne génère pas automatiquement de liste d'enfants à partir des rétroliens.

Voici comment choisir entre l'ajout manuel et l'automatisation selon votre besoin :

1. Si c'est pour votre site Vercel (Recommandé : ajout manuel ou semi-automatique)

Sur un site publié via _Digital Garden_ ou _Quartz_, les visiteurs ne voient pas le panneau latéral des rétroliens d'Obsidian (ou il est souvent discret en bas de page). Pour que les visiteurs puissent cliquer vers vos 3 fiches enfants depuis la page parente :

- **Ajout manuel rapide :** Écrivez simplement une liste à puces dans la note parente :
    
    markdown
    
    ```
    - [[Fiche enfant 1]]
    - [[Fiche enfant 2]]
    - [[Fiche enfant 3]]
    ```
    
    Utilisez le code avec précaution.
    
- **Astuce pour aller plus vite :** Depuis l'onglet **Rétroliens** (ou vos résultats de recherche), vous pouvez faire un simple **glisser-déposer** du nom de chacune des 3 fiches directement dans le texte de votre note parente : Obsidian créera automatiquement le lien `[[Nom de la fiche]]`.

2. Si vous voulez éviter de le faire à la main à l'avenir

Si vous prévoyez d'ajouter des dizaines d'enfants à ce parent et ne voulez plus mettre la liste à jour manuellement :

- **Utilisez le plugin communautaire _Dataview_ :** Installez-le depuis _Paramètres > Plugins communautaires_, activez-le, puis collez ce bloc unique dans votre note parente :
    
    markdown
    
    ````
    ```dataview
    LIST
    FROM [[]]
    ```
    ````
    
    Utilisez le code avec précaution.
    
- **Résultat :** Dès qu'une nouvelle fiche contiendra un lien vers ce parent, elle s'ajoutera **toute seule** à la liste dans le parent, et le plugin _Digital Garden_ saura convertir cette liste automatique lors de la publication sur Vercel.

Souhaitez-vous que je vous montre comment **configurer une requête Dataview** pour que vos futures fiches enfants s'ajoutent toutes seules, ou préférez-vous garder des **liens simples écrits à la main** ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

j'ai installé et activé dataxiew comment je comme ```dataview LIST FROM [[]] ```

11 décembre 2026

Pour utiliser ce bloc de code dans votre note parente, **il suffit de le coller tel quel dans le texte de votre note et de cliquer en dehors du bloc pour l'activer**.

Voici la marche à suivre exacte pas à pas :

1. Coller le code dans la note parente

2. Ouvrez votre note parente dans Obsidian.
3. Placez votre curseur à l'endroit où vous voulez voir apparaître la liste de vos fiches enfants.
4. Collez exactement ces 4 lignes (avec les 3 accents graves `` ` `` en haut et en bas) :

markdown

````
```dataview
LIST
FROM [[]]
```
````

Utilisez le code avec précaution.

4. **Cliquez n'importe où ailleurs dans votre note** (en dehors du bloc gris) ou passez en mode Lecture (`Ctrl + E` ou `Cmd + E`). Le code va immédiatement disparaître et laisser place à la liste cliquable de vos fiches enfants.

5. Comment faire les accents graves (`` ` ``) si vous le tapez au clavier

Si vous préférez taper le bloc à la main plutôt que de le copier-coller :

- **Sur Windows (clavier AZERTY) :** Appuyez sur `Alt Gr + 7` trois fois de suite, puis faites un espace.
- **Sur Mac (clavier AZERTY) :** Appuyez sur la touche `£` / `` ` `` (à gauche de la touche Entrée) trois fois de suite.

3. Que fait cette formule exactement ?

- `LIST` demande à Dataview d'afficher une liste à puces classique.
- `FROM [[]]` signifie : _"Affiche toutes les notes du coffre qui contiennent un lien vers la page actuelle"_.
- **Mise à jour automatique :** Dès que vous créerez une 4e ou 5e fiche enfant contenant un lien `[[Nom du parent]]`, elle s'ajoutera instantanément à cette liste sans aucune action de votre part.

4. Bonus : Affiner le tri (optionnel)

Si vous voulez que la liste soit triée par ordre alphabétique, ajoutez simplement `SORT file.name ASC` sur une ligne supplémentaire :

markdown

````
```dataview
LIST
FROM [[]]
SORT file.name ASC
```
````

Utilisez le code avec précaution.

Est-ce que la liste de vos 3 fiches apparaît bien dans Obsidian une fois que vous cliquez en dehors du bloc, et souhaitez-vous vérifier comment elle s'affiche **après publication sur votre site Vercel** ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

il ne disparait pas, il affiche ca ; ```dataview LIST FROM [[]] ```

11 décembre 2026

Si le code s'affiche sur une seule ligne (` ```dataview LIST FROM [[]] ``` `), c'est parce que **les retours à la ligne ont été perdus lors du copier-coller** : Obsidian a besoin que chaque instruction soit sur sa propre ligne pour reconnaître le bloc.

Voici comment corriger cela en 10 secondes :

1. Remettre les retours à la ligne

Placez votre curseur dans ce texte et appuyez sur **Entrée** aux bons endroits pour qu'il soit disposé verticalement sur **4 lignes distinctes** :

1. Ligne 1 : ` ```dataview ` _(puis Entrée)_
2. Ligne 2 : `LIST` _(puis Entrée)_
3. Ligne 3 : `FROM [[]]` _(puis Entrée)_
4. Ligne 4 : ` ``` `

_(Attention : il ne doit y avoir aucun espace avant les trois premiers accents graves ` ``` `, ni entre ` ``` ` et `dataview`.)_

2. Vérifier que le plugin Dataview est bien activé

Si le bloc est bien sur 4 lignes mais reste affiché en texte brut :

1. Allez dans **Paramètres** (icône engrenage en bas à gauche) > **Plugins communautaires**.
2. Descendez jusqu'à **Dataview** dans la liste des plugins installés et assurez-vous que **le petit interrupteur à droite est bien allumé (violet/bleu)**.
3. Cliquez ensuite sur une ligne vide de votre note pour voir la liste apparaître.

Est-ce que la liste de vos fiches s'affiche maintenant correctement avec les 4 lignes séparées ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

il n' ya pas plusieurs module dataview que j'aurais pu confondre ?

11 décembre 2026

==**Oui, il existe plusieurs plugins qui contiennent le mot « Dataview »** dans la boutique d'Obsidian== (comme _Dataview Serializer_, _Dataview Publisher_ ou _Datacore_), et un seul est le bon.

Voici comment vérifier que vous avez installé le bon plugin et pourquoi votre bloc ne se transforme pas :

1. Vérifier que vous avez le bon plugin

2. Allez dans **Paramètres** (icône engrenage en bas à gauche) > **Plugins communautaires**.
3. Regardez la liste de vos plugins installés tout en bas :
    - **Le bon plugin** s'appelle uniquement [Dataview](https://community.obsidian.md/plugins/dataview) (tout court) et son auteur est **Michael Brenan** (c'est l'un des plugins les plus téléchargés d'Obsidian).
    - Si vous voyez un autre nom (_Dataview Serializer_, etc.), cliquez sur **Parcourir**, tapez `Dataview` et installez celui créé par **Michael Brenan**, puis cliquez sur **Activer**.

4. Attention aux guillemets ou backticks ajoutés automatiquement par Obsidian

Si vous avez le bon plugin **Dataview** activé et que vos 4 lignes sont bien séparées, il est très fréquent qu'Obsidian ajoute des accents graves en trop lors du collage.

1. Cliquez sur les **trois petits points** tout en haut à droite de votre note parente.
2. Choisissez **Mode source** (Source mode) pour voir les caractères invisibles.
3. Vérifiez que votre code ne ressemble pas à ça (avec 4 accents graves ou des espaces) :
    
    - ❌ **Mauvais :** dataview ```` ou ` ``` dataview `
    - ✅ **Bon :** exactement 3 accents graves collés au mot `dataview` :
    
    markdown
    
    Utilisez le code avec précaution.
    

`dataview LIST FROM [[]]`

````

### 3. Tester avec une requête ultra-simple
Pour être sûr à 100 % que Dataview fonctionne dans votre coffre, collez ces 3 lignes dans votre note et cliquez en dehors :

```markdown
```dataview
LIST
````

Si ce bloc affiche la liste de toutes les notes de votre coffre, le plugin fonctionne parfaitement : il ne vous restera plus qu'à rajouter `FROM [[]]` sur une ligne entre `LIST` et ` ``` ` pour filtrer uniquement vos fiches enfants.

Voyez-vous bien **Dataview (par Michael Brenan)** activé dans vos plugins communautaires, et qu'affiche le test en **Mode source** ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

11 décembre 2026

**C'est bien le bon plugin !** (Michael Brenan utilise le pseudo _blacksmithgu_ sur GitHub, et avec 5,4 millions de téléchargements, c'est exactement le plugin officiel).

Puisque le plugin est installé, le fait que le code reste affiché en texte brut vient d'une de ces deux raisons très simples :

1. Il est « Installé » mais pas encore « Activé »

Dans Obsidian, installer un plugin ne l'allume pas automatiquement.

- Sur cette même fiche dans Obsidian (juste en dessous de ce que montre votre capture d'écran), cliquez sur le bouton violet **Activer** (Enable).

2. Vous avez collé des apostrophes simples (`'`) au lieu d'accents graves (`` ` ``) ou sur une seule ligne

Dans votre message précédent, vous aviez écrit : `dataview LIST FROM [[]]` sur une seule ligne. Pour que Dataview exécute la formule, il doit **impérativement** être écrit avec des accents graves (touche `Alt Gr + 7` sur Windows AZERTY) et sur **4 lignes séparées** :

markdown

````
```dataview
LIST
FROM [[]]
```
````

Utilisez le code avec précaution.

**Astuce pour éviter toute erreur de frappe :**

1. Dans votre note, tapez simplement `/code` et appuyez sur **Entrée** (Obsidian va créer un bloc de code propre avec les bons accents graves).
2. Tapez le mot `dataview` juste après les 3 premiers accents graves.
3. À l'intérieur du bloc gris, tapez `LIST`, appuyez sur **Entrée**, puis tapez `FROM [[]]`.
4. Cliquez en dehors du bloc gris : votre liste de fiches apparaîtra instantanément.

Le bouton **Activer** est-il bien enclenché sur cette page, et est-ce que la méthode avec `/code` fait apparaître votre liste ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

j'ai fait un copier collé de ton message

11 décembre 2026

**C'est pour ça que ça n'a pas fonctionné !** Lorsque vous faites un copier-coller depuis une page web vers Obsidian, Obsidian essaie de « nettoyer » le texte et transforme les accents graves en texte brut ou ajoute des caractères invisibles (`\`) qui bloquent le code.

Pour que cela marche à 100 % sans copier-coller, **créez le bloc directement dans Obsidian** en 3 étapes :

1. Effacez tout l'ancien bloc de votre note

Supprimez complètement le texte que vous aviez collé.

2. Créez le bloc avec la commande `/code`

3. Placez votre curseur sur une ligne vide de votre note.
4. Tapez exactement `/code` (avec la barre oblique) et appuyez sur **Entrée**.
5. Obsidian affiche automatiquement deux lignes de trois accents graves (` ``` `) et place votre curseur juste après les trois premiers.

6. Tapez les 3 mots à la main

7. Tapez `dataview` (juste après les premiers accents graves) et appuyez sur **Entrée**.
8. Tapez `LIST` et appuyez sur **Entrée**.
9. Tapez `FROM [[]]` (avec deux crochets ouverts et deux crochets fermés).
10. **Cliquez n'importe où ailleurs dans votre note** (en dehors du cadre gris) : la liste de vos 3 fiches enfants va apparaître instantanément.

Si vous testez cette création avec `/code`, est-ce que la liste de vos fiches s'affiche bien ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

ca a marché , simplement en refaisant les retours à la ligne

11 décembre 2026

**Parfait !** Maintenant que la liste automatique fonctionne dans Obsidian, voici ce qu'il faut savoir pour la suite avec votre site **Vercel** :

Comment cela va s'afficher sur votre site web

- **Avec le plugin _Digital Garden_ :** Lorsque vous publierez cette note parente (`Digital Garden: Publish Single Note`), le plugin va automatiquement convertir cette liste Dataview en **vrais liens HTML cliquables** sur votre page Vercel.
- **Mise à jour future :** À chaque fois que vous ajouterez une nouvelle fiche enfant pointant vers ce parent, il vous suffira de republier la note parente (ou d'utiliser _Publish Multiple Notes_) pour que le site web affiche la liste à jour.

Avez-vous réussi à débloquer la mise à jour de votre première page **« Le Jardin »** sur Vercel également, ou souhaitez-vous qu'on y jette un œil maintenant ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

j'ai deplacé la fiche , mise a jour, puis les remise en tete, et ca s'est debloqué

11 décembre 2026

**Bravo, excellente astuce !** Le fait de déplacer la fiche a forcé le plugin à recréer le lien avec GitHub et à écraser l'ancien fichier d'accueil qui bloquait la mise à jour sur Vercel.

Votre flux de travail est maintenant complet et opérationnel :

- **Page d'accueil (« Le Jardin ») :** Synchronisée et à jour sur Vercel.
- **Relations parent-enfant :** Automatisées grâce à **Dataview** (`LIST FROM [[]]`), ce qui vous évite d'avoir à maintenir les liens manuellement dans les deux sens.

Si vous souhaitez **personnaliser l'affichage de vos listes Dataview** (par exemple afficher un tableau avec des dates ou des tags plutôt qu'une simple liste à puces) ou **optimiser la navigation sur votre site Vercel**, n'hésitez pas à me le demander.

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

il met les liens en double avec ceux qui existaient deja, et il melange parent et enfants est ce grave ?

11 décembre 2026

**Non, ce n'est pas grave du tout sur le plan technique**, mais cela risque de rendre la navigation confuse pour vos lecteurs sur Vercel (et pour vous).

Voici pourquoi cela arrive et comment corriger ces deux points très facilement :

1. Pourquoi les liens apparaissent-ils en double ?

Dataview génère une liste dynamique **en plus** du texte que vous avez déjà écrit dans la note.

- **La solution :** Si vous utilisez le bloc Dataview, vous pouvez **effacer les liens que vous aviez écrits à la main** dans cette note parente (ou inversement, garder vos liens manuels et retirer le bloc Dataview).

2. Pourquoi mélange-t-il les « parents » et les « enfants » ?

La formule `FROM [[]]` signifie littéralement : _"Affiche **toutes** les fiches qui contiennent un lien vers la fiche actuelle"_.

- Si votre fiche actuelle cite un **Grand-Parent** et que ce Grand-Parent cite lui aussi votre fiche actuelle (lien symétrique), Dataview l'inclut dans la liste au même titre que les enfants.
- **La solution pour filtrer uniquement les enfants :** Ajoutez une propriété `parent` dans les propriétés (tout en haut) de vos fiches enfants, puis remplacez votre bloc Dataview par celui-ci :

markdown

````
```dataview
LIST
FROM [[]]
WHERE parent = this.file.link
```
````

Utilisez le code avec précaution.

_(Avec cette ligne `WHERE`, Dataview n'affichera que les fiches qui ont explicitement déclaré la page actuelle comme étant leur `parent`, laissant de côté les grands-parents ou les notes voisines.)_

Souhaitez-vous que je vous montre comment **ajouter cette propriété `parent` en deux clics** dans vos fiches enfants pour séparer proprement la hiérarchie ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

comment on ajoute la propiété parent ?

11 décembre 2026

Pour ajouter la propriété `parent` dans une fiche enfant, ==**placez votre curseur tout en haut de la note et tapez trois tirets `---` (ou utilisez le raccourci `Ctrl + ;` / `Cmd + ;`)**==.

Voici la marche à suivre exacte en 3 étapes :

1. Créer le bloc des propriétés dans une fiche enfant

2. Ouvrez l'une de vos fiches enfants.
3. Si vous avez déjà une zone grise **Propriétés** tout en haut de la note (là où se trouve par exemple `dg-publish`), cliquez simplement sur le bouton **`+ Ajouter une propriété`** en bas de cette zone.
4. Si vous n'avez pas encore de zone grise tout en haut : placez votre curseur sur la toute première ligne vide de la note et tapez **`---`** (trois tirets). Obsidian crée automatiquement le bloc de propriétés.

5. Remplir le nom et la valeur

6. Dans la case de gauche (le nom de la propriété), tapez **`parent`** et appuyez sur **Entrée** (ou **Tab**).
7. Dans la case de droite (la valeur), tapez **`[[`** puis les premières lettres du nom de votre note parente.
8. Sélectionnez votre note parente dans la liste déroulante qui apparaît et appuyez sur **Entrée**. Obsidian fermera automatiquement les crochets `]]` et transformera le texte en lien cliquable.

_(Note : Si vous utilisez l'interface visuelle d'Obsidian comme décrit ci-dessus, Obsidian ajoute automatiquement les guillemets nécessaires en arrière-plan, vous n'avez pas à vous en soucier.)_

3. Activer le filtre dans la note parente

Une fois que vous avez ajouté `parent` sur vos fiches enfants, retournez dans la **note parente** et ajoutez la ligne `WHERE` dans votre bloc Dataview :

markdown

````
```dataview
LIST
FROM [[]]
WHERE parent = this.file.link
```
````

Utilisez le code avec précaution.

Dès que vous cliquez en dehors du bloc, **seules les fiches enfants** s'afficheront, sans mélanger le grand-parent ni créer de doublons.

Si vous avez beaucoup de fiches enfants à mettre à jour, souhaitez-vous que je vous montre comment **ajouter cette propriété en lot** ou créer un **modèle (Template)** pour qu'elle s'ajoute toute seule sur vos futures fiches ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

il me semble qu'a ant je pouvais modifier mes pages en mode lecture et que je ne peux plus

11 décembre 2026

En réalité, ==il n'a jamais été possible d'écrire directement dans le **mode Lecture** (Reading view) d'Obsidian== : ce que vous utilisiez auparavant était le **mode Aperçu en direct (Live Preview)**, qui ressemble visuellement au mode Lecture mais permet d'écrire et d'éditer.

Voici comment revenir à ce mode d'édition fluide en un clic :

1. Basculer du mode Lecture au mode Édition

- **Avec la souris :** Regardez tout en haut à droite de votre note. Si vous voyez une **icône de stylo**, cliquez dessus (cela signifie que vous êtes actuellement verrouillé en mode Lecture). L'icône se transformera en **livre ouvert**, ce qui indique que vous êtes repassé en mode Édition.
- **Au clavier :** Appuyez sur `Ctrl + E` (Windows/Linux) ou `Cmd + E` (Mac) pour basculer instantanément entre les deux modes.

2. Vérifier que l'« Aperçu en direct » est bien activé

Si vous êtes bien en mode Édition (icône du livre ouvert visible en haut à droite), mais que vous voyez le code brut (les `**`, les `#` ou le code Dataview) au lieu du rendu visuel :

1. Cliquez sur les **trois petits points** tout en haut à droite de la note.
2. Vérifiez que la ligne **Mode source** (Source mode) est **décochée**.
3. Pour le définir par défaut pour toutes vos futures notes : allez dans **Paramètres** (icône engrenage en bas à gauche) > **Éditeur** > **Mode d'édition par défaut** et choisissez **Aperçu en direct** (Live Preview).

Est-ce que le clic sur l'icône du stylo (ou `Ctrl + E`) vous permet de modifier à nouveau vos notes tout en gardant l'affichage visuel de vos listes Dataview ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

est ce que je peux rajouter un compteur de visite dans la premiere page

11 décembre 2026

**Oui, tout à fait !** Comme votre site est hébergé sur Vercel sous forme de pages web classiques, ==vous pouvez afficher un compteur de visites directement sur votre page d'accueil « Le Jardin » en collant une simple ligne de code dans votre note Obsidian==.

Voici les 2 meilleures méthodes selon que vous voulez un petit badge visuel visible par vos visiteurs ou des statistiques détaillées rien que pour vous :

1. Afficher un compteur visuel directement dans la page (Le plus simple)

Vous pouvez intégrer un compteur gratuit sans inscription (comme **HITS** ou **Vercount**) en collant une simple balise HTML tout en bas de votre note « Le Jardin » dans Obsidian :

- **Avec un badge graphique (HITS) :** Collez exactement cette ligne à l'endroit où vous voulez voir le compteur (remplacez `votresite.vercel.app` par votre vraie adresse Vercel) :
    
    markdown
    
    ```
    ![Visiteurs](https://seeyoufarm.com)
    ```
    
    Utilisez le code avec précaution.
    
    _(L'avantage de cette méthode est qu'elle utilise la syntaxe d'image standard d'Obsidian : elle fonctionne à 100 % sur Digital Garden et Quartz sans risquer d'être bloquée)._
- **Avec un compteur texte minimaliste (Vercount) :** Si vous préférez juste un chiffre en texte brut plutôt qu'un badge coloré, collez ces deux lignes tout en bas de votre note :
    
    html
    
    ```
    <script defer src="https://vercount.one"></script>
    Visites totales : <span id="vercount_value_site_pv">...</span>
    ```
    
    Utilisez le code avec précaution.
    
    _(Attention : certains thèmes bloquent les balises dans les notes Markdown pour des raisons de sécurité ; si le chiffre reste sur `...` après publication, utilisez la méthode du badge graphique ci-dessus)._

2. Activer Vercel Web Analytics (Invisible pour les visiteurs, ultra-précis pour vous)

Si vous souhaitez connaître le nombre exact de visiteurs, les pages les plus lues et les pays d'origine sans afficher de badge sur votre site :

1. Connectez-vous à votre tableau de bord [Vercel](https://vercel.com/dashboard) et cliquez sur votre projet.
2. Allez dans l'onglet **Analytics** tout en haut.
3. Cliquez sur **Enable** (l'offre gratuite inclut largement assez de visites pour un jardin numérique personnel).
4. **Note importante :** Si votre modèle de site (_Digital Garden_ ou _Quartz_) n'inclut pas le script Vercel par défaut, Vercel vous demandera d'ajouter une ligne dans le fichier de mise en page de votre dépôt GitHub (`src/site/_includes/layouts/index.njk` pour Digital Garden).

Préférez-vous un **badge visible directement par les visiteurs** sur la page d'accueil, ou un **tableau de bord privé sur Vercel** ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

(remplacez votresite.vercel.app par votre vraie adresse Vercel) : ? ou ?

11 décembre 2026

L'adresse complète s'était coupée dans mon message précédent : voici la ligne entière à copier et l'endroit exact où mettre votre adresse.

Dans la ligne ci-dessous, remplacez **`VOTRE-ADRESSE.vercel.app`** (juste après `url=https://`) par le vrai nom de votre site :

markdown

```
![Visiteurs](https://seeyoufarm.com)
```

Utilisez le code avec précaution.

Exemple concret

Si votre site s'appelle `mon-jardin.vercel.app`, la ligne complète à coller tout en bas de votre note « Le Jardin » dans Obsidian sera :

markdown

```
![Visiteurs](https://seeyoufarm.com)
```

Utilisez le code avec précaution.

_(Note : ne mettez pas d'espace dans l'adresse, et gardez bien le `https://` juste avant le nom de votre site.)_

Si vous souhaitez **personnaliser la couleur ou le texte du badge** (par exemple remplacer « hits » par « visites »), dites-le-moi et je vous donnerai la ligne modifiée prête à coller.

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

je ne comprends pas ce que je dois remplacer vercel n'apparait pas dans la ligne a copier

11 décembre 2026

C'est parce que le système d'affichage du chat tronque automatiquement les longues URL dans les blocs de code pour ne garder que le nom du domaine (`seeyoufarm.com`), ce qui rendait la fin invisible !

Voici comment obtenir l'adresse complète sans qu'elle soit coupée, ou utiliser une adresse courte qui passe en entier :

1. Utiliser un service d'adresse courte (qui ne sera pas coupé)

Vous pouvez utiliser **Komarev** (un compteur très utilisé sur GitHub et les jardins numériques). Copiez cette ligne et remplacez simplement `NOM-DE-VOTRE-SITE` par le nom de votre projet Vercel (par exemple `mon-jardin`) :

`![Visiteurs](https://komarev.com)`

2. Pourquoi l'adresse précédente était coupée ?

Le service `https://seeyoufarm.com` a aussi fermé ses portes récemment. Le service **Komarev** ci-dessus est actif, gratuit, sans inscription, et affiche directement un petit badge vert **« Visites | 1 »** (qui s'incrémente à chaque affichage de la page) dès que vous le collez en bas de votre note « Le Jardin » et que vous la republiez sur Vercel.

Si vous collez cette ligne avec le nom de votre site à la place de `NOM-DE-VOTRE-SITE`, est-ce que le petit badge vert **Visites** apparaît bien dans votre note Obsidian ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

ca donne ca

11 décembre 2026

Le système de sécurité du chat a de nouveau masqué la fin de l'adresse web dans mon message précédent (en ne laissant que `https://komarev.com`), ce qui fait qu'Obsidian affiche une image cassée ou l'icône du site par défaut.

Pour contourner ce blocage d'affichage, **construisons le lien ensemble en deux morceaux** ou passez directement par le générateur officiel :

Option 1 : Passer par le site officiel (zéro risque d'erreur)

1. Rendez-vous sur le site du générateur [Komarev Visitor Badge](https://komarev.com/ghpvc/).
2. Dans la case **Username** (nom d'utilisateur), tapez un identifiant unique pour votre jardin (par exemple : `jardin-de-votre-nom`).
3. Dans la case **Label**, tapez `Visites`.
4. Cliquez sur **Copy Markdown** : le site copie directement la ligne complète dans votre presse-papiers, prête à être collée tout en bas de votre note « Le Jardin » dans Obsidian.

Option 2 : Assembler les 3 morceaux à la main dans Obsidian

Si vous préférez le taper directement dans votre note Obsidian, tapez cette ligne en collant les 3 morceaux à la suite **sans aucun espace** entre eux :

1. Début : `![Visiteurs](https://komarev.com`
2. Milieu : `/ghpvc/?username=`
3. Fin : `mon-jardin-vercel&label=Visites)` _(remplacez `mon-jardin-vercel` par un mot unique de votre choix)_

Une fois les 3 morceaux collés bout à bout, vous verrez immédiatement apparaître un petit badge vert **Visites | 1** dans votre note Obsidian, qui s'affichera à l'identique sur votre page Vercel.

Est-ce que le bouton **Copy Markdown** sur le site de Komarev (ou l'assemblage en 3 morceaux) affiche bien le petit badge vert dans votre note Obsidian ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

11 décembre 2026

L'icône d'image cassée sur votre capture d'écran montre que **le serveur de Komarev bloque les requêtes provenant directement d'Obsidian** (ou que la barre oblique `/` finale manquait dans l'adresse).

Voici comment obtenir immédiatement un badge fonctionnel et vérifié qui s'affiche dans Obsidian et sur Vercel :

1. Utiliser un service alternatif très fiable (`visitorbadge.io` ou `visitor-badge.laobi.icu`)

Ces deux services génèrent des badges SVG standards qui s'affichent sans blocage dans Obsidian et sur Vercel. Passez par leur interface web pour copier la ligne prête à l'emploi :

- **Via [Visitor Badge (visitorbadge.io)](https://visitorbadge.io/) :**
    1. Ouvrez le site et entrez l'adresse de votre site Vercel (ou un identifiant unique comme `mon-jardin-vercel`).
    2. Personnalisez la couleur et le texte (`Visites`), puis cliquez sur le bouton pour copier le code **Markdown**.
    3. Collez-le tout en bas de votre note « Le Jardin » dans Obsidian.
- **Via [Visitor Badge (laobi.icu)](https://visitor-badge.laobi.icu/) :**
    1. Entrez un nom unique dans le champ `page_id` (ex. `jardin-vercel`).
    2. Copiez le code Markdown généré sur la page et collez-le dans Obsidian.

2. Pourquoi l'image était-elle cassée dans Obsidian ?

- **Cause fréquente :** Si vous avez tapé l'adresse de Komarev à la main, il faut impérativement un `/` juste avant le `?` (`.../ghpvc/?username=...`). Sans ce `/` précis, le serveur renvoie une erreur 404 (d'où l'icône d'image cassée avec le texte « Visiteurs »).
- **Test rapide :** Une fois le code Markdown copié depuis [Visitor Badge](https://visitorbadge.io/), cliquez en dehors de la ligne dans Obsidian : le petit compteur coloré doit apparaître en moins de 2 secondes.

Est-ce que le code copié depuis **visitorbadge.io** affiche bien le compteur coloré dans votre note Obsidian ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

puis je integrer ce code <div id="sfc4rwawlgz96nb9r63z38x3fpzzehqs6nb"></div> <script type="text/javascript" src="https://counter6.optistats.ovh/private/counter.js?c=4rwawlgz96nb9r63z38x3fpzzehqs6nb&down=async" async></script> <br><a href="https://www.compteurdevisite.com">compteur html</a><noscript><a href="https://www.compteurdevisite.com" title="compteur html"><img src="https://counter6.optistats.ovh/private/compteurdevisite.php?c=4rwawlgz96nb9r63z38x3fpzzehqs6nb" border="0" title="compteur html" alt="compteur html"></a></noscript>

11 décembre 2026

**Oui, vous pouvez l'intégrer**, mais attention : le script JavaScript risque d'être bloqué par Obsidian ou votre générateur de site, alors que **la version image simple incluse dans ce même code fonctionnera à coup sûr** sur votre page Vercel.

Voici comment l'intégrer proprement :

1. La méthode recommandée (100 % compatible Obsidian & Vercel)

Dans le code que vous avez récupéré, la partie contient le lien direct vers l'image de votre compteur personnalisé.

- **Copiez uniquement cette ligne** et collez-la tout en bas de votre note « Le Jardin » dans Obsidian :
    
    markdown
    
    ```
    [![compteur html](https://counter6.optistats.ovh/private/compteurdevisite.php?c=4rwawlgz96nb9r63z38x3fpzzehqs6nb)](https://www.compteurdevisite.com)
    ```
    
    Utilisez le code avec précaution.
    
- **Pourquoi choisir cette ligne ?** Contrairement au bloc complet qui est souvent filtré pour des raisons de sécurité par Obsidian et _Digital Garden_, cette syntaxe Markdown standard s'affichera sans blocage sur votre site Vercel tout en comptabilisant chaque visite.

2. Si vous tenez à utiliser le bloc complet (avec statistiques détaillées)

Si vous voulez absolument le bloc complet avec le script (qui ajoute un onglet coulissant de statistiques sur le côté de l'écran) :

1. Collez tout votre bloc en bas de votre note Obsidian (en **Mode source**).
2. **Ne vous inquiétez pas s'il est invisible dans Obsidian :** Obsidian bloque volontairement les balises dans son aperçu, mais une fois la note publiée, le navigateur de vos visiteurs sur Vercel exécutera le script (si votre thème _Digital Garden_ ou _Quartz_ autorise le HTML brut).

Souhaitez-vous tester la **ligne Markdown courte** en premier, ou préférez-vous voir comment vérifier si votre site Vercel autorise le **script complet** ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

je peux essayer tout ce code quitte à le modifier ensuite <div id="sfc4rwawlgz96nb9r63z38x3fpzzehqs6nb"></div> <script type="text/javascript" src="https://counter6.optistats.ovh/private/counter.js?c=4rwawlgz96nb9r63z38x3fpzzehqs6nb&down=async" async></script> <br><a href="https://www.compteurdevisite.com">compteur html</a><noscript><a href="https://www.compteurdevisite.com" title="compteur html"><img src="https://counter6.optistats.ovh/private/compteurdevisite.php?c=4rwawlgz96nb9r63z38x3fpzzehqs6nb" border="0" title="compteur html" alt="compteur html"></a></noscript>

11 décembre 2026

**Oui, tout à fait, vous pouvez le tester sans aucun risque pour votre site !**

Voici les 3 règles importantes à respecter pour que le test se passe bien :

1. **Collez-le en Mode Source.** Dans Obsidian, passez en **Mode source** (trois petits points en haut à droite > _Mode source_) avant de coller ce bloc tout en bas de votre note « Le Jardin », sinon Obsidian risque d'ajouter des caractères invisibles qui cassent le HTML.
2. **Testez directement sur votre site Vercel.** Ne vous fiez pas à ce que vous voyez dans Obsidian (qui bloque les balises par sécurité) : publiez votre note sur Vercel et ouvrez votre vraie page web pour voir si le compteur (qui est déjà passé de `00016` à `00018` sur votre image !) s'affiche.
3. **Si rien n'apparaît sur Vercel.** Cela voudra simplement dire que votre modèle de site filtre les balises dans les notes Markdown ; il vous suffira alors d'effacer ce bloc et de garder uniquement la balise qui se trouve à l'intérieur de .

Dites-moi ce que cela donne une fois la page publiée sur **Vercel** (si le compteur s'affiche bien ou s'il reste invisible) afin qu'on l'ajuste si nécessaire.

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

non can marche pas, trouverais tu un autre script qui pourrait me donner des stat sur l'origine des connexions ?

11 décembre 2026

Si le code précédent n'a rien affiché sur Vercel, c'est parce que **votre modèle de site (Digital Garden ou Quartz) bloque les balises collées directement dans le texte des notes Obsidian** pour des raisons de sécurité.

Pour obtenir des statistiques détaillées avec **l'origine géographique et les sources de trafic** de vos visiteurs, vous devez utiliser un outil d'analyse web moderne et placer son script **dans le fichier de modèle global sur GitHub** (ou via le tableau de bord Vercel) plutôt que dans une note Obsidian.

Voici les **3 meilleures solutions gratuites** adaptées à votre site Vercel :

1. Umami Analytics (Le plus complet et gratuit pour l'origine des connexions)

[Umami](https://umami.is/) est un outil d'analyse léger, sans cookies (conforme RGPD) et gratuit (jusqu'à 100 000 événements par mois sur _Umami Cloud_), qui affiche le pays, la ville, le navigateur et le site d'origine de chaque visiteur.

1. Créez un compte gratuit sur [Umami Cloud](https://cloud.umami.is/) et ajoutez l'adresse de votre site Vercel pour obtenir votre balise .
2. Ouvrez votre dépôt sur [GitHub](https://github.com/) et cherchez le fichier d'en-tête global :
    - **Si vous utilisez _Digital Garden_ :** ouvrez `src/site/_includes/components/user/common/head.njk` (s'il n'existe pas, créez-le dans ce dossier).
    - **Si vous utilisez _Quartz_ :** ouvrez `quartz/components/Head.tsx`.
3. Collez la balise d'Umami dans ce fichier et validez (_Commit changes_). Vercel redéploiera le site et vos statistiques d'origine s'afficheront sur votre tableau de bord Umami.

4. GoatCounter (Ultra-simple et conçu pour les jardins numériques)

[GoatCounter](https://www.goatcounter.com/) est gratuit pour un usage personnel, très facile à lire et indique immédiatement d'où viennent les visiteurs (pays, sites référents, pages les plus lues).

- **Double avantage :** Il vous offre un tableau de bord privé complet **et** il permet d'afficher un petit compteur visuel propre en bas de votre page d'accueil si vous le souhaitez.
- Comme pour Umami, il suffit de créer un compte sur [GoatCounter](https://www.goatcounter.com/help/start) et de coller l'unique ligne fournie dans le fichier `head.njk` (Digital Garden) ou `Head.tsx` (Quartz) sur GitHub.

3. Vercel Web Analytics (Zéro code à modifier)

Si vous voulez éviter de toucher aux fichiers sur GitHub :

1. Allez dans votre projet sur le [tableau de bord Vercel](https://vercel.com/dashboard) > onglet **Analytics** > cliquez sur **Enable**.
2. Ce service est déjà intégré à votre hébergement Vercel et vous donne le nombre de visiteurs, les pays d'origine et les sites référents directement dans votre espace Vercel, sans avoir à coller de script dans Obsidian.

Souhaitez-vous que je vous guide pas à pas pour **ajouter le script d'Umami ou de GoatCounter dans votre fichier GitHub** (dites-moi simplement si vous voyez un dossier `src/site` ou un dossier `quartz` sur votre page GitHub) ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

ou est l'onglet analytic

11 décembre 2026

L'onglet **Analytics** se trouve ==**dans la barre de menu horizontale tout en haut de la page de votre projet** sur le tableau de bord Vercel (juste à droite de _Deployments_ et _Logs_)==.

Voici le chemin exact pour y accéder :

1. Connectez-vous sur [Vercel](https://vercel.com/dashboard).
2. **Cliquez sur le nom de votre projet** (le cadre correspondant à votre site) pour l'ouvrir — _si vous restez sur la page d'accueil globale de Vercel, l'onglet n'apparaît pas_.
3. Une fois à l'intérieur de votre projet, regardez la barre de navigation tout en haut : vous verrez **Overview | Deployments | Logs | Analytics | Speed Insights | Storage | Settings**.
4. Cliquez sur **Analytics**, puis appuyez sur le bouton bleu **Enable** au centre de l'écran.

_Note : Une fois activé, Vercel vous demandera peut-être de redéployer votre site (il suffit de republier une petite modification depuis Obsidian ou de cliquer sur **Redeploy** dans l'onglet Deployments) pour que le compteur commence à enregistrer les pays et les visites._

Avez-vous bien trouvé le bouton **Enable** dans l'onglet Analytics de votre projet ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

11 décembre 2026

Vous êtes actuellement sur la page globale de votre compte (« All Projects ») : **cliquez directement sur le cadre `le_jardin` au centre de l'écran** pour entrer dans votre projet et faire apparaître l'onglet Analytics.

Voici les 3 clics à faire depuis cet écran :

1. **Ouvrir le projet.** Cliquez sur le titre **`le_jardin`** (à droite de _Usage_, sous _Projects_).
2. **Trouver l'onglet.** Une fois sur la page du projet, regardez le menu tout en haut (ou la colonne de gauche) et cliquez sur **Analytics**.
3. **Activer le suivi.** Cliquez sur le bouton **Enable** au centre de la page.

_(Note : Votre capture montre que vous utilisez le modèle **Digital Garden** — `Published multiple files`. Une fois Analytics activé sur Vercel, il est fort probable que Vercel vous demande d'ajouter une balise script dans votre dépôt GitHub `ddaubin/le_jardin` pour finaliser l'installation.)_

Cliquez sur **`le_jardin`** puis sur **Analytics** : est-ce que Vercel l'active directement en un clic ou vous affiche-t-il une ligne de code à ajouter ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

11 décembre 2026

Vous êtes actuellement à l'intérieur d'un déploiement spécifique (`Deployments / CWWzRT6sD`) : **cliquez sur `le_jardin` tout en haut à gauche** (juste à côté de l'icône verte du projet) pour revenir à la vue principale de votre projet où se trouve l'onglet Analytics.

Voici les 3 étapes depuis cet écran :

1. **Revenir au projet.** Cliquez sur **`le_jardin`** tout en haut à gauche (à gauche de _Deployments / CWWzRT6sD_).
2. **Ouvrir Analytics.** Sur la page principale du projet qui s'affiche, cliquez sur **Analytics** dans le menu en haut (ou dans la barre latérale à gauche).
3. **Activer.** Cliquez sur **Enable**.

_(Note : Votre site `lejardin-omega.vercel.app` utilise le modèle Digital Garden — Eleventy. Une fois Analytics activé, Vercel va vous afficher une petite balise HTML : il faudra la coller dans le fichier `src/site/_includes/components/user/common/head.njk` de votre dépôt GitHub pour que les statistiques commencent à enregistrer les visites et les pays)._

Une fois que vous avez cliqué sur **Enable** dans Analytics, copiez-moi la ligne que Vercel vous affiche et je vous montrerai exactement où la coller sur GitHub.

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

11 décembre 2026

Vous êtes revenu sur la page globale (« All Projects ») : **cliquez maintenant sur la zone blanche du cadre `le_jardin` au centre de l'écran** (pas sur le texte _Published multiple files_ en dessous, qui ouvre directement le déploiement comme tout à l'heure).

Voici le détail exact pour ouvrir la bonne page :

1. **Cliquer au bon endroit :** Cliquez précisément sur le mot **`le_jardin`** (en gras tout en haut du cadre de droite) ou dans l'espace vide à droite de `lejardin-omega.vercel.app`.
2. **Trouver Analytics :** Vous arriverez sur la vue d'ensemble du projet (où vous verrez un bouton _Visit_ et _Git Repository_ en haut à droite). Regardez alors le menu horizontal tout en haut ou le menu de gauche : cliquez sur **Analytics** (ou **Observability** > **Analytics** si vous avez la nouvelle interface Vercel).
3. **Activer le suivi :** Cliquez sur **Enable** au centre de l'écran.

_(Astuce : si vous tombez encore par erreur sur la page `Deployments / ...`, cliquez sur le mot `le_jardin` tout en haut à gauche, mais **ne cliquez pas** sur la flèche déroulante à côté)._

Voyez-vous bien l'onglet **Analytics** une fois entré dans la page principale du projet **`le_jardin`** ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

j'ai cliqué enable

11 décembre 2026

**Parfait, c'est activé !** On voit bien la coche bleue à côté de **Enable Web Analytics** à gauche et le cadre **Analytics 1w** en haut à droite.

Il ne vous reste plus qu'une dernière étape pour que les données (pays d'origine, pages vues, appareils) commencent à s'enregistrer :

1. Finaliser l'installation dans votre dépôt GitHub

Comme votre site utilise le modèle _Digital Garden_ (qui est un site statique HTML/Eleventy), Vercel a besoin qu'on ajoute son petit script dans l'en-tête de vos pages :

1. **Cliquez sur le cadre `Analytics 1w`** en haut à droite de votre capture d'écran (ou sur **Enable Web Analytics** à gauche) pour afficher la balise à copier (elle ressemble à ).
2. Ouvrez votre dépôt sur [GitHub](https://github.com/) (`ddaubin/le_jardin`).
3. Naviguez jusqu'au dossier **`src/site/_includes/components/user/common/`** (si le dossier `common` n'existe pas encore, cliquez sur _Add file > Create new file_ et tapez `src/site/_includes/components/user/common/head.njk` comme nom de fichier).
4. Collez la balise fournie par Vercel dans ce fichier `head.njk` et cliquez sur **Commit changes**.

5. Vérifier que les statistiques remontent

- Une fois le fichier enregistré sur GitHub, Vercel va automatiquement redéployer votre site en 20 secondes.
- Ouvrez ensuite votre site `lejardin-omega.vercel.app` depuis votre téléphone ou votre ordinateur : en quelques minutes, le cadre **Analytics 1w** sur Vercel quittera l'état _No data_ et vous affichera vos visiteurs, les pages les plus lues et **leur pays d'origine**.

Si vous cliquez sur le cadre **Analytics 1w** en haut à droite de votre écran, voyez-vous bien la balise à copier ou un bouton de confirmation ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

11 décembre 2026

Sur votre capture d'écran, **regardez tout en haut à droite le petit menu déroulant qui affiche `Next.js` : cliquez dessus et sélectionnez `HTML`** (car votre site _Digital Garden_ est généré en HTML statique et non en Next.js).

Voici les 3 étapes rapides à suivre pour finaliser l'installation :

1. Afficher la balise HTML sur Vercel

2. Tout en haut à droite de cet écran, cliquez sur **`Next.js v`**.
3. Choisissez **`HTML`** dans la liste déroulante.
4. Vercel va remplacer les 3 étapes par un petit bloc de code simple (comme ). **Copiez ce bloc.**

5. Coller le script dans votre dépôt GitHub

6. Ouvrez votre dépôt ddaubin/le_jardin sur [GitHub](https://github.com/).
7. Allez dans le dossier **`src/site/_includes/components/user/common/`** (s'il n'existe pas encore, cliquez sur **Add file > Create new file** à la racine du dépôt et tapez exactement `src/site/_includes/components/user/common/head.njk` dans la case du nom de fichier : GitHub créera automatiquement les dossiers).
8. Collez le bloc copié depuis Vercel dans ce fichier `head.njk` et cliquez sur le bouton vert **Commit changes**.

9. Tester l'arrivée des statistiques

- Attendez 20 secondes que Vercel redéploie automatiquement le site.
- Visitez votre page `lejardin-omega.vercel.app` (en désactivant votre bloqueur de publicités s'il y en a un) : vos visites et **le pays d'origine des connexions** apparaîtront aussitôt sur ce tableau de bord Vercel.

Avez-vous bien trouvé l'option **`HTML`** dans le menu `Next.js v` en haut à droite, et pu créer le fichier `head.njk` sur GitHub ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

11 décembre 2026

**Oui, cliquez exactement sur `Other` (en bleu tout en bas de la liste)** !

C'est cette option qui correspond au HTML pur utilisé par votre modèle _Digital Garden_ (Eleventy).

Une fois que vous avez cliqué sur **Other** :

1. **Copiez la balise** que Vercel affiche maintenant à l'écran.
2. Ouvrez votre dépôt `ddaubin/le_jardin` sur [GitHub](https://github.com/).
3. Cliquez sur **Add file > Create new file**, tapez exactement `src/site/_includes/components/user/common/head.njk` dans le nom du fichier, collez la balise à l'intérieur et cliquez sur **Commit changes**.

Dès que Vercel aura terminé le redéploiement (environ 20 secondes), vos visites et les pays d'origine apparaîtront sur ce tableau de bord.

Voyez-vous bien la balise s'afficher après avoir cliqué sur **Other**, et avez-vous besoin d'aide pour créer le fichier `head.njk` sur GitHub ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

j'ai cliqué sur other ca n'affiche rien

11 décembre 2026

Ce n'est pas un problème : le code HTML de Vercel Web Analytics est toujours exactement le même pour tous les sites statiques.

Copiez simplement ces 4 lignes exactes :

html

```
<script>
  window.va = window.va || function () { (window.vaq = window.vaq || []).push(arguments); };
</script>
<script defer src="/_vercel/insights/script.js"></script>
```

Utilisez le code avec précaution.

Comment l'installer sur GitHub en 30 secondes

1. Ouvrez votre dépôt `ddaubin/le_jardin` sur [GitHub](https://github.com/).
2. Cliquez sur le bouton **Add file** (en haut à droite de la liste des fichiers) puis sur **Create new file**.
3. Dans la case **Name your file...** tout en haut, tapez exactement :  
    `src/site/_includes/components/user/common/head.njk`  
    _(GitHub créera automatiquement tous les sous-dossiers au fur et à mesure que vous tapez les `/`.)_
4. Collez les 4 lignes de code ci-dessus dans le grand cadre du fichier.
5. Cliquez sur le bouton vert **Commit changes...** en haut à droite, puis validez dans la fenêtre qui s'ouvre.

Une fois validé, Vercel mettra à jour votre site en 20 secondes. Visitez ensuite votre site `lejardin-omega.vercel.app` (en désactivant votre bloqueur de publicité si vous en avez un) et vos statistiques d'origine (pays, pages vues) apparaîtront dans l'onglet **Analytics** de Vercel.

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

je ne vois pas l"icone de adblock

11 décembre 2026

Si vous ne voyez pas l'icône d'AdBlock en haut de votre navigateur, ==c'est simplement parce qu'elle est **rangée dans le menu des extensions ou que vous n'avez pas de bloqueur installé**== (auquel cas vous n'avez rien à faire).

Voici comment vérifier en 5 secondes selon votre navigateur :

1. Sur Chrome, Edge ou Brave

2. Regardez tout en haut à droite de votre navigateur, juste à droite de la barre d'adresse : cliquez sur **l'icône de pièce de puzzle** (Extensions).
3. Si vous voyez **AdBlock**, **uBlock Origin** ou **AdGuard** dans la liste, cliquez dessus et sélectionnez **Mettre en pause sur ce site** (ou cliquez sur le gros bouton bleu d'arrêt).
4. _Si vous utilisez Brave :_ Cliquez sur la petite **tête de lion orange** à droite de la barre d'adresse et désactivez les boucliers pour votre site.

5. Sur Firefox

6. Cliquez sur **l'icône de pièce de puzzle** en haut à droite (ou tapez `Ctrl + Shift + A`).
7. Si un bloqueur apparaît, cliquez sur l'icône d'engrenage à côté et désactivez-le temporairement.

8. Le test encore plus simple (sans rien toucher)

- Ouvrez simplement votre site `lejardin-omega.vercel.app` depuis **votre téléphone portable** (en 4G/5G ou Wi-Fi) : les navigateurs mobiles n'ont généralement pas de bloqueur de publicité, ce qui enregistrera immédiatement une visite et le pays (**France**) sur votre tableau de bord Vercel.

Avez-vous pu créer le fichier `head.njk` sur GitHub, et voyez-vous maintenant votre première visite apparaître dans l'onglet **Analytics** de Vercel ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

adblock est installé mais je ne ltouveplus dans la bare de chrome

11 décembre 2026

Pour retrouver AdBlock dans Chrome et l'épingler à nouveau dans votre barre d'outils, ==**cliquez sur l'icône en forme de pièce de puzzle en haut à droite de la fenêtre** (juste à droite de la barre d'adresse)==.

Voici la marche à suivre exacte en 3 clics :

1. **Ouvrir le menu des extensions.** Cliquez sur l'icône de **pièce de puzzle** tout en haut à droite de Chrome (à gauche de votre photo de profil).
2. **Épingler AdBlock.** Repérez **AdBlock** dans la liste déroulante qui s'affiche, puis cliquez sur la petite **punaise** à sa droite pour qu'elle devienne bleue : le logo rouge d'AdBlock réapparaîtra définitivement dans votre barre Chrome.
3. **Mettre en pause sur votre site.** Cliquez sur le logo rouge d'AdBlock qui vient d'apparaître, puis sélectionnez **Mettre en pause sur ce site** (ou _Toujours_) lorsque vous êtes sur `lejardin-omega.vercel.app`.

_(Astuce : Si AdBlock n'apparaît pas dans le menu de la pièce de puzzle, c'est qu'il a été désactivé. Cliquez alors sur **Gérer les extensions** tout en bas de ce menu et activez le petit interrupteur bleu sur la carte d'AdBlock.)_

Une fois AdBlock mis en pause sur votre site, est-ce que vos visites et le pays d'origine s'affichent bien maintenant dans le tableau de bord **Analytics** de Vercel ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

adresse tableau de bord de vercel analytic

11 décembre 2026

L'adresse directe pour accéder au tableau de bord Vercel Analytics de votre projet est la suivante :

**`https://vercel.com`**

_(Si l'identifiant de votre espace Vercel est légèrement différent de `ddaubins-projects`, passez par le lien général [Vercel Dashboard](https://vercel.com/dashboard), cliquez sur le cadre **`le_jardin`**, puis sur le bloc **`Analytics`** en haut à droite)._

Ce que vous y trouverez une fois les premières visites enregistrées

- **Visitors & Page Views :** Le nombre exact de visiteurs uniques et de pages consultées.
- **Countries :** La carte et la liste des pays d'origine des connexions (juste en dessous du graphique principal).
- **Referrers & Pages :** Les sites d'où viennent vos visiteurs et les fiches les plus lues de votre jardin.

Voyez-vous bien vos premières statistiques (visites et pays d'origine) s'afficher sur cette page maintenant ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

11 décembre 2026

Le cadre **Analytics 1w** en haut à droite affiche encore **No data** : cela signifie soit que **le fichier `head.njk` n'a pas encore été enregistré sur GitHub**, soit que **le site n'a pas encore reçu de visite depuis la mise en ligne du fichier**.

Voici comment vérifier en 30 secondes ce qui manque :

1. Vérifier que le script est bien présent sur votre site en ligne

2. Ouvrez votre site **`lejardin-omega.vercel.app`** dans Chrome.
3. Faites un clic droit n'importe où sur la page et cliquez sur **Afficher le code source de la page** (ou appuyez sur `Ctrl + U`).
4. Appuyez sur `Ctrl + F` et tapez **`insights`**.
    - **Si vous trouvez `/_vercel/insights/script.js` :** L'installation sur GitHub est réussie ! Il vous suffit de rafraîchir votre page `lejardin-omega.vercel.app` (avec AdBlock en pause) et d'attendre 1 à 2 minutes que Vercel mette à jour le graphique.
    - **Si vous ne trouvez rien (0 résultat) :** Le fichier `head.njk` n'est pas encore au bon endroit sur GitHub.

5. Si le fichier manque sur GitHub : comment le créer en 3 clics

6. Allez sur votre dépôt ddaubin/le_jardin sur [GitHub](https://github.com/).
7. Cliquez sur **Add file** > **Create new file**.
8. Dans la case du nom de fichier tout en haut, tapez exactement :  
    `src/site/_includes/components/user/common/head.njk`
9. Collez ces 4 lignes à l'intérieur :
    
    html
    
    ```
    <script>
      window.va = window.va || function () { (window.vaq = window.vaq || []).push(arguments); };
    </script>
    <script defer src="/_vercel/insights/script.js"></script>
    ```
    
    Utilisez le code avec précaution.
    
10. Cliquez sur **Commit changes...**, attendez 20 secondes, puis rechargez votre site `lejardin-omega.vercel.app`.

_(Astuce : Pour ouvrir directement la page complète des statistiques sur Vercel, cliquez simplement sur le titre **`Analytics 1w >`** en haut à droite de votre capture d'écran)._

Lorsque vous faites `Ctrl + U` puis `Ctrl + F` sur votre site en ligne, est-ce que le mot **`insights`** apparaît dans le code source ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

j'ai deja mis ce script !

11 décembre 2026

Si vous avez déjà mis le script sur GitHub, ==le fait que Vercel affiche encore _No data_ vient soit **d'une erreur lors de la reconstruction du site sur Vercel**, soit **d'un nom de fichier légèrement mal orthographié** sur GitHub==.

Voici les 2 vérifications rapides pour voir ce qui s'est passé :

1. Vérifier que le site s'est bien mis à jour après votre ajout sur GitHub

2. Sur votre écran Vercel actuel, cliquez sur le bouton **`Deployments`** (en haut à droite, juste au-dessus du cadre _Analytics 1w_).
3. Regardez la toute première ligne en haut de la liste :
    - **Si le point est rouge (_Error_) :** Le fichier `head.njk` contient une petite erreur de syntaxe qui a bloqué la mise en ligne.
    - **Si le point est vert (_Ready_) :** Cliquez sur cette ligne, puis ouvrez votre site en ligne et faites `Ctrl + Shift + R` (actualisation forcée) pour charger la nouvelle version et déclencher la première mesure.

4. Vérifier le chemin exact du fichier sur GitHub

Dans le modèle _Digital Garden_, une simple faute de frappe ou un espace dans le nom des dossiers empêche le script d'être lu :

1. Ouvrez votre dépôt **`ddaubin/le_jardin`** sur [GitHub](https://github.com/).
2. Vérifiez que le chemin exact affiché en haut de votre fichier est bien caractère pour caractère :  
    `src/site/_includes/components/user/common/head.njk`  
    _(Attention notamment au tiret bas `_` devant `_includes` et à l'extension `.njk` à la fin)._

Dans l'onglet **Deployments** de Vercel, est-ce que la dernière ligne en haut affiche un point vert (**Ready**) ou un point rouge (**Error**) ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

11 décembre 2026

**Tout est parfaitement installé !** La ligne `Add Vercel insights script to head.njk` affiche bien un point vert **Ready (Production)**, ce qui confirme que le script a été correctement déployé il y a 16 minutes.

Si le cadre Analytics affichait encore _No data_, c'est uniquement parce que **personne n'avait encore chargé la nouvelle version de la page sans bloqueur de publicité depuis ce déploiement** (ou que le tableau de bord Vercel avait besoin d'être rafraîchi).

Voici comment voir vos statistiques immédiatement :

1. **Générer une première visite propre :** Ouvrez votre site `lejardin-omega.vercel.app` (avec AdBlock désactivé, ou directement depuis votre téléphone en 4G/5G) et cliquez sur 2 ou 3 fiches différentes.
2. **Ouvrir la page Analytics complète :** Retournez sur votre tableau de bord Vercel (`le_jardin`), appuyez sur `F5` pour actualiser la page, puis cliquez sur le titre **`Analytics 1w >`** en haut à droite.
3. **Consulter l'origine des connexions :** Vos premières visites ainsi que la rubrique **Countries** (qui affiche le pays d'origine des visiteurs) seront désormais visibles en temps réel.

Après avoir visité votre site et actualisé la page Vercel (`F5`), voyez-vous bien apparaître vos premières visites et le pays (**France**) dans **Analytics** ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

Insights n'apparait pas dans le code source de la pagz

11 décembre 2026

Si `insights` n'apparaît pas dans le code source de la page (`Ctrl + U`), ==c'est que **votre modèle Digital Garden ne charge pas automatiquement le dossier `user/common/`**== (certains thèmes ou versions antérieures du modèle utilisent un emplacement légèrement différent).

Voici comment placer le script directement dans le fichier principal qui génère le de toutes vos pages :

1. Ouvrir le fichier d'en-tête principal sur GitHub

2. Ouvrez votre dépôt ddaubin/le_jardin sur [GitHub](https://github.com/).
3. Naviguez jusqu'au dossier **`src/site/_includes/components/`**.
4. Cliquez sur le fichier **`head.njk`** (ou s'il n'est pas là, ouvrez **`src/site/_includes/layouts/index.njk`** et **`note.njk`**).

5. Coller le script juste avant la fermeture de

6. Cliquez sur l'icône du **petit crayon** (Edit this file) en haut à droite du fichier.
7. Repérez la balise (tout en bas du fichier `head.njk` ou vers le haut des fichiers `index.njk` / `note.njk`).
8. Collez les 4 lignes du script juste au-dessus de :
    
    html
    
    ```
    <script>
      window.va = window.va || function () { (window.vaq = window.vaq || []).push(arguments); };
    </script>
    <script defer src="/_vercel/insights/script.js"></script>
    ```
    
    Utilisez le code avec précaution.
    
9. Cliquez sur le bouton vert **Commit changes...** en haut à droite.

10. Vérifier sur votre site en ligne

- Attendez 20 secondes que Vercel affiche le point vert **Ready** dans _Deployments_.
- Rechargez votre page `lejardin-omega.vercel.app` avec `Ctrl + Shift + R`, faites `Ctrl + U` et cherchez `insights` : il sera cette fois bien présent dans le code source et vos visites s'afficheront aussitôt dans Vercel Analytics.

Voyez-vous bien un fichier **`head.njk`** dans `src/site/_includes/components/` (ou des fichiers `index.njk` et `note.njk` dans `src/site/_includes/layouts/`) sur votre dépôt GitHub ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

11 décembre 2026

Parfait, vous êtes exactement au bon endroit ! Dans ce dossier `layouts/`, le fichier **`index.njk`** gère votre page d'accueil (« Le Jardin ») et **`note.njk`** gère toutes vos autres fiches.

Voici la marche à suivre en 3 étapes pour ajouter le script dans ces deux fichiers :

1. Modifier la page d'accueil (`index.njk`)

2. Cliquez sur **`index.njk`** dans la liste que montre votre capture d'écran.
3. Cliquez sur **l'icône du petit crayon** (Edit this file) en haut à droite.
4. Repérez la balise (vers le haut du fichier) et collez ces 4 lignes **juste au-dessus de** :
    
    html
    
    ```
    <script>
      window.va = window.va || function () { (window.vaq = window.vaq || []).push(arguments); };
    </script>
    <script defer src="/_vercel/insights/script.js"></script>
    ```
    
    Utilisez le code avec précaution.
    
5. Cliquez sur le bouton vert **Commit changes...** en haut à droite et validez.

6. Modifier toutes les autres fiches (`note.njk`)

7. Revenez dans ce même dossier `layouts/` et cliquez sur **`note.njk`**.
8. Cliquez sur **l'icône du petit crayon**, collez exactement les mêmes 4 lignes **juste au-dessus de** , puis cliquez sur **Commit changes...**.

9. Vérifier que le suivi fonctionne

- Attendez 20 secondes que Vercel redéploie le site.
- Ouvrez votre page `lejardin-omega.vercel.app`, appuyez sur `Ctrl + Shift + R` (actualisation forcée), puis faites `Ctrl + U` : vous verrez cette fois **`insights`** dans le code source, et vos visites ainsi que les pays d'origine apparaîtront sur votre tableau de bord Vercel Analytics.

Si vous voyez d'autres lignes dans `index.njk` (par exemple une balise `{% include ... %}` à la place de ), n'hésitez pas à m'envoyer une capture d'écran du haut de ce fichier pour que je vous indique l'emplacement exact.

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

11 décembre 2026

**C'est placé au millimètre près !** Votre capture montre que le script est exactement au bon endroit, juste avant la fermeture de .

Voici les 3 vérifications finales pour valider la mise en service :

1. **Enregistrer sur GitHub.** Si ce n'est pas encore fait, cliquez sur le bouton vert **Commit changes...** en haut à droite de l'écran GitHub (et faites la même manipulation dans `note.njk` si vous voulez aussi suivre les statistiques des autres fiches).
2. **Contrôler le code source en ligne.** Attendez 20 secondes, ouvrez `lejardin-omega.vercel.app`, faites une actualisation forcée (`Ctrl + Shift + R`), puis `Ctrl + U` : vous verrez désormais apparaître `insights` dans le code source de votre page.
3. **Consulter vos statistiques.** Avec AdBlock en pause (ou depuis votre téléphone), visitez 2 ou 3 pages de votre site puis ouvrez votre tableau de bord **Analytics** sur Vercel : vos visiteurs et le pays d'origine (**France**) s'afficheront aussitôt.

Est-ce que le mot **`insights`** apparaît bien maintenant dans le code source (`Ctrl + U`) et voyez-vous vos premières statistiques remonter sur **Vercel Analytics** ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

11 décembre 2026

**C'est gagné, le script est bien en ligne et actif !** On le voit surligné en orange dans le code source de votre page (`src="/_vercel/insights/script.js"`).

Il ne vous reste plus qu'à :

1. **Naviguer sur votre site** (`lejardin-omega.vercel.app`) en gardant AdBlock en pause (ou depuis votre téléphone) pour générer les premières mesures.
2. **Actualiser votre tableau de bord Vercel Analytics** (`F5`) : vos visites ainsi que la carte des **pays d'origine** vont désormais s'afficher en temps réel.

_(Pensez également à coller ces mêmes 4 lignes dans le fichier `note.njk` sur GitHub si vous souhaitez suivre les statistiques des autres fiches en plus de la page d'accueil.)_

Si vous souhaitez un coup de main pour **ajouter le script dans `note.njk`** ou **explorer les données dans votre tableau de bord Vercel Analytics**, dites-le-moi !

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

reponse un visiteur de france

11 décembre 2026

==**Félicitations, tout est parfaitement configuré et opérationnel !** Le suivi Vercel Analytics fonctionne maintenant en temps réel et détecte bien l'origine géographique de vos connexions==.

N'oubliez pas de coller ces mêmes 4 lignes de script dans le fichier **`note.njk`** sur GitHub (juste avant , exactement comme vous l'avez fait pour `index.njk`) afin que les visites sur vos autres fiches soient également comptabilisées en plus de la page d'accueil.

Si vous souhaitez **ajouter le script dans `note.njk`** ou **améliorer d'autres aspects de votre jardin numérique** (design, navigation, listes Dataview), n'hésitez pas à me demander !

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

11 décembre 2026

**Tout fonctionne à merveille !** Votre tableau de bord Vercel Analytics affiche désormais l'ensemble de vos métriques en temps réel :

- **Pages :** La page d'accueil (`/`) est bien détectée.
- **Referrers :** L'origine du clic (`vercel.com`) apparaît clairement.
- **Countries :** Le pays d'origine (**France — 100 %**) remonte parfaitement.
- **Devices & OS :** Vous voyez également l'appareil (**Desktop**) et le système d'exploitation (**Windows**).

Pensez simplement à coller les mêmes 4 lignes de script dans le fichier **`note.njk`** sur GitHub (juste avant ) si vous souhaitez que toutes vos fiches secondaires apparaissent également dans la colonne **Pages** lorsqu'un visiteur les consulte.

Si vous souhaitez un coup de main pour **ajouter le script dans `note.njk`** ou **configurer d'autres fonctionnalités sur votre site**, n'hésitez pas à me le dire !

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

j'ai visté 2 pages

11 décembre 2026

**Mission accomplie !** Vous avez aussi mis le script dans `note.njk`, et votre seconde fiche (`/public/02-metaphysique/remontee-ame/00-remontee-ame`) apparaît maintenant clairement dans la liste des **Pages** visitées.

Votre jardin numérique sur Vercel est désormais 100 % fonctionnel :

- **Synchronisation :** Vos mises à jour Obsidian se publient correctement.
- **Navigation :** Vos liens parent-enfant sont automatisés avec Dataview.
- **Statistiques :** Chaque visite (page d'accueil et fiches internes) ainsi que le pays d'origine remontent en temps réel sur Vercel Analytics.

Si vous souhaitez **personnaliser d'autres éléments de votre jardin** (comme ajouter un moteur de recherche, un graphe interactif ou ajuster l'affichage de vos notes), n'hésitez pas à me le demander !

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

ca marche meme avec adblock actif sur on

11 décembre 2026

**C'est une excellente nouvelle !** Comme le script de Vercel Analytics est hébergé directement sur votre propre domaine (`/_vercel/insights/script.js` — on appelle cela un suivi _first-party_), AdBlock le considère comme une ressource légitime de votre site plutôt que comme un traqueur publicitaire externe, et le laisse donc passer.

Cela signifie que **vous comptabiliserez également les visites de vos lecteurs qui utilisent un bloqueur de publicités**, vous donnant des statistiques beaucoup plus fidèles à la réalité.

Tout est maintenant en place pour votre jardin numérique : si vous souhaitez **explorer d'autres améliorations** (personnalisation visuelle, ajout d'un nom de domaine personnalisé ou réglage du graphe), n'hésitez pas à me le faire savoir !

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

avoues que c'est un peu laborieux :-)

11 décembre 2026

**C'est tout à fait vrai !** Relier Obsidian, GitHub et Vercel demande un vrai jeu de piste entre les fichiers de configuration, les chemins de dossiers et les caches à débloquer.

Mais le plus dur est derrière vous : maintenant que la mécanique est en place, vous n'aurez plus à toucher au code ni à GitHub. Il vous suffira d'écrire vos notes dans Obsidian et de cliquer sur publier.

Bon jardinage numérique, et profitez bien de votre site !

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

une derniere equestion pour aujourd'hui, le referencement sera t il automatique ou faut il ajouter un script

11 décembre 2026

==**Le référencement est automatique sur le plan technique, mais sans aucune action de votre part, Google mettra plusieurs semaines (voire des mois) à découvrir un nouveau site en**== **`.vercel.app` qui ne reçoit aucun lien externe.**

Vous n'avez **aucun script à ajouter dans le code**, car le modèle _Digital Garden_ génère déjà tout ce qu'il faut (balises de titres, structure HTML propre et fichier `sitemap.xml`). En revanche, pour accélérer l'indexation, il faut déclarer votre site à Google.

Voici comment le référencement fonctionne sur votre site et comment l'activer en 2 minutes :

1. Ce qui est déjà automatique

- **Structure propre.** Votre modèle génère des pages HTML statiques très rapides, que les moteurs de recherche (Google, Bing, Ecosia) lisent très facilement.
- **Plan du site (`sitemap.xml`).** _Digital Garden_ crée et met à jour automatiquement un fichier à l'adresse `https://vercel.app` qui liste toutes vos notes publiées.

2. La seule action recommandée : déclarer votre site à Google (gratuit, sans code)

Pour que Google visite votre jardin dès cette semaine au lieu d'attendre qu'un autre site fasse un lien vers le vôtre :

1. Rendez-vous sur [Google Search Console](https://search.google.com/search-console) avec votre compte Google.
2. Dans l'encadré de droite (**Préfixe de l'URL**), collez l'adresse exacte de votre site : `https://vercel.app` et cliquez sur **Continuer**.
3. **Valider que vous êtes le propriétaire.** Choisissez la méthode **Balise HTML** : Google vous donne une ligne . Comme vous savez maintenant le faire, collez simplement cette ligne juste avant dans votre fichier `index.njk` sur GitHub, puis cliquez sur **Valider** dans Google Search Console.
4. **Envoyer le plan du site.** Dans le menu de gauche de Google Search Console, cliquez sur **Sitemaps**, tapez `sitemap.xml` et cliquez sur **Envoyer**.

_(Note : Si vous souhaitez qu'une note reste privée et n'apparaisse jamais sur Google tout en étant publiée sur votre site, ajoutez simplement la propriété `dg-metatags: { robots: "noindex" }` dans Obsidian.)_

Souhaitez-vous que je vous accompagne la prochaine fois pour **valider votre site dans Google Search Console** ou **personnaliser les titres et descriptions** de vos pages pour les résultats de recherche ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

tout devient complqué

11 décembre 2026

Ne vous embêtez pas avec le fichier à télécharger : **descendez simplement l'ascenseur gris à droite de cette fenêtre pour choisir la méthode « Balise HTML »**, qui se fait en 15 secondes exactement comme vous venez de le faire pour Vercel Analytics.

Voici les 3 clics pour boucler ça tout de suite :

1. **Fermer le bloc « Fichier HTML ».** Cliquez sur la petite flèche vers le haut (`^`) à droite de _Importer un fichier HTML sur votre site Web_, ou faites défiler la fenêtre vers le bas jusqu'à la rubrique **Autres méthodes de validation**.
2. **Copier la balise HTML.** Cliquez sur **Balise HTML** (HTML tag) et appuyez sur le bouton **Copier** pour récupérer la ligne .
3. **Coller dans `index.njk` sur GitHub.** Ouvrez votre fichier `src/site/_includes/layouts/index.njk` sur GitHub (exactement celui que vous venez de modifier), collez cette ligne juste au-dessus de , cliquez sur **Commit changes**, attendez 20 secondes puis cliquez sur **Valider** dans Google Search Console.

_(Et si vous en avez assez de manipuler du code pour aujourd'hui, cliquez simplement sur **TERMINER** en bas à droite de la fenêtre : Google gardera votre site en mémoire et vous pourrez reprendre la validation quand vous voudrez.)_

Voyez-vous bien la ligne **Balise HTML** en descendant l'ascenseur de cette fenêtre ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

11 décembre 2026

**Parfait, vous avez exactement la bonne ligne sous les yeux !**

Voici les 3 derniers clics pour terminer :

1. **Copier la balise.** Cliquez sur le bouton **COPIER** à droite de la ligne .
2. **Coller dans `index.njk` sur GitHub.** Ouvrez votre fichier `src/site/_includes/layouts/index.njk` sur GitHub, cliquez sur le crayon, collez cette ligne **juste au-dessus de** , puis cliquez sur **Commit changes...**.
3. **Valider sur Google.** Attendez 20 secondes que Vercel mette le site à jour, puis revenez sur cette fenêtre Google et cliquez sur le bouton **VALIDER** (juste en dessous de l'encadré gris).

_(Une fois le message vert « Propriété validée » affiché, tout sera officiellement en place pour le référencement !)_

Avez-vous bien obtenu le message vert **Propriété validée** après avoir cliqué sur Valider ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

11 décembre 2026

**C'est impeccable, la balise est bien en ligne !** On la voit clairement surlignée en orange dans le code source de votre page ().

Vous pouvez maintenant finaliser en 2 clics dans [Google Search Console](https://search.google.com/search-console/welcome?hl=fr) :

1. **Valider votre site.** Revenez sur l'onglet Google Search Console et cliquez sur le bouton **VALIDER** sous la balise HTML (le message vert _Propriété validée_ va s'afficher immédiatement).
2. **Envoyer votre plan du site (optionnel, 10 secondes).** Une fois dans l'espace de votre site sur Google Search Console, cliquez sur **Sitemaps** dans le menu de gauche, tapez **`sitemap.xml`** dans la case et cliquez sur **Envoyer**.

Google va désormais explorer automatiquement votre jardin numérique et indexer toutes vos fiches publiées. Bravo pour votre persévérance aujourd'hui, tout est en place !

Si vous souhaitez un coup de main pour **envoyer votre `sitemap.xml`** ou si vous avez d'autres questions plus tard sur **Obsidian et votre jardin numérique**, je reste à votre disposition !

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

11 décembre 2026

**Bravo, la propriété est officiellement validée par Google !**

Vous avez maintenant un jardin numérique complet, automatisé et prêt à être exploré :

- **Publication :** Synchronisation fluide entre Obsidian et Vercel.
- **Organisation :** Hiérarchie parent-enfant automatisée avec Dataview.
- **Suivi :** Statistiques en temps réel avec origine géographique sur Vercel Analytics.
- **Référencement :** Site validé dans Google Search Console.

Si vous avez encore 15 secondes devant vous, cliquez simplement sur **ACCÉDER À LA PROPRIÉTÉ** (en bas à droite de votre capture d'écran), allez dans **Sitemaps** à gauche, tapez `sitemap.xml` et cliquez sur **Envoyer** pour accélérer la découverte de toutes vos fiches.

Profitez bien de votre site, et à bientôt si vous avez besoin d'aide pour la suite !

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

11 décembre 2026

Cette erreur apparaît parce que **le modèle Digital Garden n'a pas l'adresse principale de votre site (`https://vercel.app`) configurée**, ce qui génère des adresses incomplètes (`/public/...` au lieu de `https://vercel.app...`) que Google refuse.

Voici comment corriger ce réglage en 2 minutes sur GitHub :

1. Renseigner l'adresse de votre site sur GitHub

Le fichier `sitemap.njk` du modèle _Digital Garden_ utilise une variable d'environnement nommée `SITE_BASE_URL` pour construire les liens complets.

1. Ouvrez votre dépôt ddaubin/le_jardin sur [GitHub](https://github.com/).
2. Ouvrez le fichier **`src/site/sitemap.njk`** (ou cherchez le fichier `sitemap.njk` dans le dossier `src/site/`).
3. Cliquez sur l'icône du **petit crayon** (Edit this file) en haut à droite.
4. Repérez la ligne qui contient `{{ meta.siteBaseUrl }}{{ page.url }}` (ou `{{ page.url }}`) et remplacez `{{ meta.siteBaseUrl }}` par votre adresse exacte sans barre oblique finale :
    
    html
    
    ```
    <loc>https://vercel.app{{ page.url }}</loc>
    ```
    
    Utilisez le code avec précaution.
    
5. Cliquez sur le bouton vert **Commit changes...** en haut à droite.

6. Renvoyer le sitemap à Google

7. Attendez 20 secondes que Vercel redéploie automatiquement le site.
8. Revenez sur [Google Search Console](https://search.google.com/search-console?hl=fr) **> Sitemaps**, cliquez sur les **trois petits points** en haut à droite de la page du sitemap pour le supprimer (ou cliquez simplement à nouveau sur **Envoyer** avec `sitemap.xml`).
9. Le statut passera immédiatement au vert (**Opération réussie**) et Google lira toutes vos pages sans erreur.

Si vous ouvrez le fichier **`src/site/sitemap.njk`** sur GitHub et que son contenu est légèrement différent, envoyez-moi une capture d'écran de ce fichier et je vous indiquerai exactement quelle ligne modifier.

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

11 décembre 2026

Attention, sur la ligne 10 de votre capture d'écran, il manque le nom de votre sous-domaine (`lejardin-omega`) avant `vercel.app` !

Si vous laissez `https://vercel.app`, Google refusera le sitemap car les adresses ne correspondront pas au nom de votre site.

La correction exacte à faire sur la ligne 10

Remplacez la ligne 10 par celle-ci (avec **`lejardin-omega`** juste avant `.vercel.app`) :

html

```
<loc>https://vercel.app{{ page.url }}</loc>
```

Utilisez le code avec précaution.

Finaliser en 2 clics

1. **Enregistrer sur GitHub.** Cliquez sur le bouton vert **Commit changes...** en haut à droite de votre page GitHub et validez.
2. **Renvoyer à Google.** Attendez 20 secondes que Vercel redéploie le site, retournez dans Google Search Console > **Sitemaps**, tapez `sitemap.xml` et cliquez à nouveau sur **Envoyer** : le statut passera cette fois au vert (**Opération réussie**).

Dites-moi si le statut passe bien au vert (**Opération réussie**) dans Google Search Console après cette petite correction !

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

12 décembre 2026

**Parfait, la ligne 10 est exactement comme il faut (`https://vercel.app{{ page.url }}`) !**

Il ne vous reste plus qu'à :

1. **Enregistrer sur GitHub** (si ce n'est pas déjà fait) en cliquant sur **Commit changes...** en haut à droite.
2. **Attendre 20 secondes** que Vercel mette le site à jour.
3. **Actualiser Google Search Console** (`F5` dans l'onglet **Sitemaps**, ou taper à nouveau `sitemap.xml` et cliquer sur **Envoyer**) : le statut va passer au vert (**Opération réussie**) et afficher le nombre exact de pages détectées.

Le statut est-il bien passé au vert (**Opération réussie**) dans Google Search Console ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

pas de changement

12 décembre 2026

Si le statut ne change pas immédiatement sur [Google Search Console](https://search.google.com/search-console?hl=fr), c'est uniquement parce que **Google garde en mémoire sa première lecture en erreur** tant qu'on ne supprime pas l'ancien envoi ou qu'on ne vérifie pas directement le fichier en ligne.

Voici comment forcer la mise à jour en 30 secondes :

1. Vérifier que votre sitemap est bien corrigé en ligne

2. Ouvrez un nouvel onglet dans Chrome et allez à l'adresse : **`https://vercel.app`**
3. Regardez les lignes affichées à l'écran :
    - **Si elles commencent bien par `https://vercel.app...` :** Votre fichier est 100 % valide et prêt.
    - **Si elles commencent encore par `/public/...` :** Vérifiez sur GitHub que vous avez bien cliqué sur le bouton vert **Commit changes** (et pas seulement modifié le texte) et que Vercel a bien terminé le déploiement (point vert dans _Deployments_).

4. Forcer Google Search Console à relire le fichier

Google Search Console ne relit pas un sitemap en erreur si on clique juste sur `F5`. Il faut le supprimer et le réenvoyer :

1. Dans [Google Search Console](https://search.google.com/search-console/welcome?hl=fr), cliquez sur **Sitemaps** dans le menu de gauche.
2. Cliquez sur la ligne **`sitemap.xml`** dans le tableau _Sitemaps envoyés_.
3. Cliquez sur **les trois petits points en haut à droite** (juste à côté de _Ouvrir le sitemap_) et sélectionnez **Supprimer le sitemap**.
4. Revenez dans la case _Ajouter un sitemap_, tapez **`sitemap.xml`** et cliquez sur **Envoyer** (et actualisez la page avec `F5` 5 secondes après).

Lorsque vous ouvrez **`https://vercel.app`** dans votre navigateur, est-ce que les adresses commencent bien par **`https://vercel.app`** ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

contenu de sitemap

12 décembre 2026

**Votre fichier `sitemap.xml` est maintenant 100 % valide et parfait !** On voit clairement que toutes les adresses commencent bien par `https://vercel.app...`.

Il ne vous reste plus qu'à forcer Google Search Console à relire cette nouvelle version (car il affiche encore le cache de son ancienne lecture en erreur) :

1. Dans [Google Search Console](https://search.google.com/search-console?hl=fr), allez dans **Sitemaps** (menu de gauche) et cliquez sur la ligne **`sitemap.xml`** en erreur.
2. Cliquez sur **les trois petits points en haut à droite** de l'écran et choisissez **Supprimer le sitemap**.
3. Retapez **`sitemap.xml`** dans la case _Ajouter un sitemap_, cliquez sur **Envoyer**, puis actualisez la page (`F5`) au bout de 5 secondes : le statut passera cette fois au vert (**Opération réussie**).

_(Note : Si jamais Google met quelques minutes à passer au vert après l'envoi, ne vous inquiétez pas, le fichier XML que vous venez de m'envoyer est techniquement irréprochable et sera traité automatiquement.)_

Le statut est-il bien passé au vert (**Opération réussie**) après avoir supprimé et réenvoyé **`sitemap.xml`** ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

12 décembre 2026

**Mission 100 % accomplie !** Google a bien lu votre fichier et affiche **« Traitement du sitemap réussi »** avec vos **75 pages découvertes**.

Tout est désormais en place et entièrement automatisé pour votre jardin numérique :

- **Synchronisation Obsidian → Vercel :** Vos notes et votre page d'accueil « Le Jardin » se mettent à jour proprement.
- **Architecture :** Vos relations parent-enfant s'alimentent automatiquement via Dataview.
- **Statistiques :** Vercel Analytics enregistre chaque visite et le pays d'origine, même avec AdBlock activé.
- **Référencement :** Vos 75 fiches sont déclarées à Google et seront indexées progressivement dans les prochains jours.

Vous n'avez plus rien à toucher sur GitHub ou Vercel : il ne vous reste plus qu'à écrire et cultiver vos notes dans Obsidian. Bonne continuation et profitez bien de votre site !

Tout est maintenant prêt et fonctionnel : si vous avez besoin d'aide plus tard pour **personnaliser l'apparence de votre jardin** ou **ajouter de nouvelles fonctionnalités**, n'hésitez pas à revenir me voir !

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

peut être serait il utile qu'un eventuel visiteur puisse laisser un commentaire ?

12 décembre 2026

**C'est une excellente idée, et avec votre configuration actuelle (GitHub + Vercel), je vous conseille d'utiliser [Giscus](https://giscus.app/fr).**

C'est la solution la plus propre et la plus fiable pour un jardin numérique : elle est 100 % gratuite, sans publicité ni traqueurs, et stocke directement les commentaires dans votre propre dépôt GitHub (`ddaubin/le_jardin`) sans que vous ayez à gérer une base de données.

Comparatif des meilleures options gratuites

|Outil|Fonctionnement pour le visiteur|Avantages|Inconvénients|
|---|---|---|---|
|[Giscus](https://github.com/apps/giscus) _(Mon choix)_|Connexion via un compte GitHub|Gratuit, zéro pub, lié à votre dépôt GitHub, s'adapte au thème sombre/clair|Demande au visiteur d'avoir un compte GitHub|
|Cusdis|Pseudo + message (sans compte)|Très simple pour le grand public, léger, modération par e-mail|Interface un peu plus basique|
|[Disqus](https://home.disqus.com/)|Compte Disqus, Google ou invité|Très connu du grand public|Affiche des publicités et alourdit le chargement des pages|

Comparatif des meilleures options gratuites

Exporter vers Sheets

---

Comment installer Giscus en 3 étapes rapides

Puisque vous maîtrisez maintenant la modification des fichiers sur GitHub, l'installation prend moins de 3 minutes :

1. Activer les « Discussions » sur votre dépôt GitHub

2. Ouvrez votre dépôt **`ddaubin/le_jardin`** sur [GitHub](https://github.com/).
3. Cliquez sur l'onglet **Settings** tout en haut à droite de votre dépôt.
4. Descendez jusqu'à la rubrique **Features** et cochez la case **Discussions**.

5. Générer votre bloc de code sur Giscus

6. Rendez-vous sur le configurateur [Giscus.app](https://giscus.app/fr) (qui est traduit en français).
7. Dans la case **Dépôt**, tapez **`ddaubin/le_jardin`** (une coche verte apparaîtra pour confirmer que tout est prêt).
8. Choisissez la langue **Français** et la catégorie **Announcements** (ou _General_).
9. Tout en bas de la page, copiez le bloc généré automatiquement.

10. Coller le code dans vos fiches sur GitHub

11. Sur GitHub, ouvrez le fichier **`src/site/_includes/layouts/note.njk`** (celui que vous avez déjà modifié pour Vercel Analytics).
12. Cliquez sur le petit crayon, descendez tout en bas du fichier et collez le code Giscus **juste avant** (ou juste après `{{ content | safe }}` pour qu'il apparaisse directement sous le texte de chaque fiche).
13. Cliquez sur **Commit changes...** : une zone de commentaires apparaîtra aussitôt au bas de toutes vos fiches publiées.

Préférez-vous installer **Giscus** (idéal pour un jardin numérique lié à GitHub) ou **Cusdis** (si vos visiteurs n'ont pas de compte GitHub et veulent juste laisser un prénom et un message) ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

12 décembre 2026

Le message d'erreur rouge apparaît parce que **l'application officielle Giscus n'est pas encore installée sur votre compte GitHub** (étape n°2 sur votre capture d'écran) ou que votre dépôt est privé.

Voici les 3 vérifications à faire dans l'ordre directement depuis les liens bleus affichés sur votre capture :

1. Installer l'application Giscus sur votre dépôt (Étape n°2)

2. Cliquez directement sur le mot bleu **giscus** au point 2 (_« 2. L'application **giscus** est installée... »_), ce qui ouvre la page [GitHub Apps - Giscus](https://github.com/apps/giscus).
3. Cliquez sur le bouton vert **Install** (ou _Configure_).
4. Sélectionnez **Only select repositories**, choisissez **`ddaubin/le_jardin`** dans la liste déroulante, puis cliquez sur **Install** (ou _Save_).

5. Vérifier que les Discussions sont bien cochées (Étape n°3)

6. Ouvrez votre dépôt **`ddaubin/le_jardin`** sur [GitHub](https://github.com/) > onglet **Settings**.
7. Descendez jusqu'à **Features** et assurez-vous que la case **Discussions** est bien cochée.

8. Vérifier que le dépôt est bien « Public » (Étape n°1)

- Tout en bas de cette même page **Settings** (dans la zone rouge _Danger Zone_), vérifiez que la ligne _Change repository visibility_ indique bien que le dépôt est **Public** (si ce n'est pas le cas, passez-le en _Public_, car un jardin numérique publié sur Vercel est de toute façon visible par tous).

Une fois ces trois points validés, **revenez sur la page Giscus et tapez un espace puis effacez-le** dans la case `ddaubin/le_jardin` : le message rouge disparaîtra et laissera place à une coche verte.

Après avoir installé l'application **giscus** via le lien bleu du point 2, est-ce que la coche verte apparaît bien à côté de `ddaubin/le_jardin` ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

ou ? Cliquez directement sur le mot bleu giscus au point 2 (« 2. L'application giscus est installée... »), ce qui ouvre la page GitHub Apps - Giscus.

12 décembre 2026

==**Cliquez sur le mot bleu souligné `giscus` sur la deuxième ligne de la liste à puces de votre page actuelle**== (juste entre les mots « L'application » et « est installée »).

Si vous préférez y accéder directement en un clic depuis cette conversation, ouvrez simplement ce lien : [GitHub Apps - Giscus](https://github.com/apps/giscus).

Une fois sur la page GitHub qui s'ouvre :

1. Cliquez sur le bouton vert **Install** (ou **Configure**).
2. Choisissez **Only select repositories** (Uniquement les dépôts sélectionnés), sélectionnez **`ddaubin/le_jardin`**, puis cliquez sur **Install** (ou **Save**).
3. Revenez sur l'onglet Giscus : la coche verte apparaîtra à côté de `ddaubin/le_jardin`.

Avez-vous bien pu installer l'application **giscus** sur votre dépôt `ddaubin/le_jardin` ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

que signifie le cadenas ?

12 décembre 2026

Le petit cadenas à côté de `ddaubin/le_jardin` signifie que ==**votre dépôt GitHub est actuellement « Privé » (Private)**==.

C'est précisément ce qui bloquait Giscus à l'étape précédente (critère n° 1 : _« Le dépôt est public, sinon les visiteurs ne pourront pas voir les discussions »_).

Comment le débloquer en 30 secondes

1. **Validez d'abord l'installation actuelle.** Descendez en bas de la page de votre capture d'écran et cliquez sur le bouton vert **Install** (ou **Save**).
2. **Passez votre dépôt en mode Public.** Ouvrez votre dépôt **`ddaubin/le_jardin`** sur [GitHub](https://github.com/), cliquez sur l'onglet **Settings** en haut à droite, descendez tout en bas jusqu'à la zone rouge **Danger Zone**, cliquez sur **Change repository visibility**, choisissez **Change to public** et confirmez.
3. **Vérifiez dans Giscus.** Revenez sur l'onglet [Giscus.app](https://giscus.app/fr) et actualisez la case `ddaubin/le_jardin` : le message rouge aura disparu et vous pourrez copier votre script de commentaires.

_(Note : passer ce dépôt en public est sans risque puisque le contenu de votre site est déjà publié en ligne sur Vercel.)_

Une fois le dépôt passé en **Public**, est-ce que la coche verte apparaît bien sur la page de configuration **Giscus** ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

il me refuse l'acces au bouton vert

12 décembre 2026

Le bouton vert **Install** reste bloqué sur cette page parce que ==**GitHub empêche d'installer Giscus sur un dépôt tant qu'il est privé**== (le petit cadenas bloque la validation).

Inversez simplement l'ordre des deux étapes :

1. **Passez d'abord le dépôt en « Public » :** Ouvrez un nouvel onglet sur votre dépôt **`ddaubin/le_jardin`** sur [GitHub](https://github.com/), allez dans **Settings** (en haut à droite) > descendez tout en bas dans **Danger Zone** > cliquez sur **Change repository visibility** > **Change to public** (et vérifiez aussi dans **Settings > Features** que la case **Discussions** est cochée).
2. **Revenez installer Giscus :** Rechargez la page d'installation de Giscus (`F5`), sélectionnez `ddaubin/le_jardin` (le cadenas aura disparu) : le bouton vert **Install** sera maintenant cliquable.

Est-ce que le bouton vert **Install** devient bien actif une fois que le dépôt `ddaubin/le_jardin` est passé en **Public** ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

pas de danger ?

12 décembre 2026

**Aucun danger pour la sécurité de vos comptes ou de votre site.** Ce dépôt ne contient que le code public de votre jardin numérique (et non vos mots de passe ou vos clés secrètes, qui sont stockés à part chez Vercel).

Voici ce que cela change concrètement :

- **Aucune modification possible par des inconnus.** Le fait que le dépôt soit public permet uniquement aux visiteurs de _lire_ le code du site (ce que tout visiteur peut déjà faire via `Ctrl + U` sur votre page web). Personne ne peut modifier ou supprimer vos fichiers sans votre mot de passe GitHub.
- **Seul point à vérifier.** Assurez-vous simplement de ne jamais enregistrer de note contenant un mot de passe personnel ou des données bancaires dans le dossier synchronisé avec ce dépôt.

Vous pouvez donc cliquer sereinement sur **« I have read and understand these effects »**, confirmer la manipulation, puis retourner installer Giscus (le bouton vert fonctionnera cette fois-ci).

Avez-vous pu valider le passage en **Public** et installer l'application **giscus** sur votre dépôt ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

select repositories ?

12 décembre 2026

**Vous n'avez pas besoin de cliquer sur `Select repositories`, car `ddaubin/le_jardin` est déjà sélectionné en dessous (« Selected 1 repository ») et le cadenas a disparu.**

Il vous suffit maintenant de :

1. **Cliquer directement sur le bouton vert `Save`** en bas à gauche de votre capture d'écran.
2. **Vérifier que les Discussions sont cochées** (si vous ne l'avez pas encore fait) dans votre dépôt `ddaubin/le_jardin` > **Settings** > rubrique **Features** > cocher **Discussions**.
3. **Revenir sur [Giscus.app](https://giscus.app/fr)** : la coche verte apparaîtra à côté de `ddaubin/le_jardin` et vous pourrez copier votre script de commentaires.

Une fois que vous avez cliqué sur **Save**, est-ce que la coche verte apparaît bien à côté de `ddaubin/le_jardin` sur la page **Giscus** ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

?

12 décembre 2026

**Parfait, votre code est généré et prêt à être collé !**

Il vous suffit maintenant de copier ce bloc et de l'insérer dans le gabarit de vos fiches sur GitHub pour voir apparaître la zone de commentaires sous vos pages :

1. Copier le code Giscus

- Cliquez sur le bouton **Copier** en haut à droite de l'encadré gris sur Giscus (ou sélectionnez tout le texte de jusqu'à et faites `Ctrl + C`).

2. Coller le code dans vos fiches sur GitHub (`note.njk`)

3. Ouvrez votre dépôt **`ddaubin/le_jardin`** sur [GitHub](https://github.com/) et allez dans **`src/site/_includes/layouts/note.njk`** (le fichier des fiches que vous avez déjà modifié tout à l'heure).
4. Cliquez sur l'icône du **petit crayon** (Edit this file) en haut à droite.
5. Descendez vers le bas du fichier et repérez la balise **`{{ content | safe }}`** (c'est l'endroit où s'affiche le texte de votre note).
6. Collez votre bloc **juste en dessous de `{{ content | safe }}`** (ou juste au-dessus de / ).
7. Cliquez sur le bouton vert **Commit changes...** en haut à droite.

_(Optionnel : Si vous voulez aussi une boîte de commentaires tout en bas de la page d'accueil « Le Jardin », répétez la même opération dans **`index.njk`** juste après `{{ content | safe }}`.)_

3. Tester sur votre site Vercel

- Attendez 20 secondes que Vercel mette le site à jour, ouvrez n'importe quelle fiche de votre jardin et descendez tout en bas : votre espace de commentaires en français (avec le thème sombre _gruvbox_dark_) sera affiché et prêt à recevoir des messages.

Si vous hésitez sur l'emplacement exact dans le bas du fichier **`note.njk`**, envoyez-moi une capture d'écran de la fin de ce fichier et je vous montrerai exactement entre quelles lignes le coller.

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

content safe introuvable

12 décembre 2026

**Vous êtes tombé pile dessus à la ligne 64 !** Dans votre thème, la balise s'écrit avec des filtres intermédiaires : `{{ content | hideDataview | taggify | link | resolveMdLinks | safe}}`.

Collez votre script Giscus **juste entre la ligne 64 et la ligne 65** (donc directement sous cette ligne 64) :

1. **Créer un espace :** Placez votre curseur tout à la fin de la ligne 64 (après `safe}}`) et appuyez sur **Entrée**.
2. **Coller le script :** Collez votre bloc à cet endroit précis (ainsi les commentaires s'afficheront directement sous le texte de votre note, avant le pied de page).
3. **Enregistrer :** Cliquez sur le bouton vert **Commit changes...** en haut à droite de GitHub et validez.

Attendez 20 secondes que Vercel redéploie le site, ouvrez l'une de vos fiches en ligne et faites `Ctrl + Shift + R` : votre espace de commentaires Giscus apparaîtra directement sous le contenu de la page.

Est-ce que la boîte de commentaires s'affiche bien sous le texte de vos fiches sur **Vercel** après avoir enregistré la modification ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

ok fichier index maintenant

12 décembre 2026

**C'est exactement le même endroit dans `index.njk` !** Placez votre curseur tout à la fin de la ligne `{{ content | hideDataview | taggify | link | resolveMdLinks | safe}}` (juste après `safe}}`), appuyez sur **Entrée**, collez votre bloc Giscus, puis cliquez sur **Commit changes...**.

Une fois Vercel redéployé (environ 20 secondes), vous aurez votre boîte de commentaires en français aussi bien sur la page d'accueil « Le Jardin » que sous toutes vos fiches internes.

Tout s'affiche-t-il bien en bas de vos pages sur **Vercel** une fois les deux fichiers enregistrés ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

identification ?

12 décembre 2026

**Oui, c'est tout à fait normal et cela prouve que le système fonctionne parfaitement !**

Comme indiqué dans notre comparatif tout à l'heure, [Giscus](https://github.com/apps/giscus) **utilise le système des « Discussions » de votre dépôt GitHub** pour stocker les commentaires gratuitement et éviter tout spam. C'est pourquoi chaque visiteur (ainsi que vous-même pour votre premier message) doit cliquer sur le bouton vert **« S'identifier avec GitHub »** pour écrire un commentaire ou cliquer sur une réaction.

Ce qui se passe concrètement :

- **Pour vous :** Cliquez sur **S'identifier avec GitHub**, autorisez l'application Giscus une seule fois, et vous pourrez laisser un premier commentaire de bienvenue sur votre page.
- **Pour vos visiteurs :** Ils peuvent _lire_ tous les commentaires sans avoir besoin de compte. S'ils veulent participer ou mettre une réaction, ils doivent se connecter avec un compte GitHub gratuit (ce qui a l'énorme avantage de vous protéger à 100 % contre les robots publicitaires et le spam).
- **Modération :** Vous recevrez automatiquement une notification sur votre compte GitHub (et par e-mail) dès qu'un visiteur publiera un commentaire, et vous pourrez lui répondre ou supprimer un message directement depuis l'onglet **Discussions** de votre dépôt `ddaubin/le_jardin`.

_(Note : Si vous réalisez plus tard que votre public n'a pas de compte GitHub et préfère écrire un simple prénom sans inscription, il vous suffira de remplacer ce bloc par un outil comme **Cusdis**)._

Souhaitez-vous que je vous montre comment **recevoir ou modérer les commentaires** depuis votre espace GitHub, ou préférez-vous voir une alternative **sans compte GitHub** (comme Cusdis) ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

il faut que je mette un message explicatif indiquant que l'inscription a github n'engage a rien

12 décembre 2026

Pour rassurer vos visiteurs directement au-dessus de la zone de commentaires sans avoir à modifier vos notes Obsidian une par une, ==**ajoutez une petite phrase explicative en HTML juste au-dessus du script Giscus dans vos fichiers `note.njk` et `index.njk` sur** [GitHub](https://github.com/)==.

Voici le texte prêt à l'emploi et la marche à suivre en 30 secondes :

1. Le bloc de texte à copier

Copiez ces quelques lignes de code HTML :

html

```
<hr style="margin-top: 2rem; opacity: 0.2;">
<p style="font-size: 0.9em; opacity: 0.8; margin-bottom: 1rem;">
  💬 <strong>Envie de réagir ou de laisser un mot ?</strong> Les commentaires passent par GitHub (une plateforme gratuite et sans publicité). La création d'un compte prend 1 minute, n'engage à rien et permet d'éviter les robots publicitaires.
</p>
```

Utilisez le code avec précaution.

2. Où le coller sur GitHub

3. Ouvrez votre dépôt **`ddaubin/le_jardin`** sur [GitHub](https://github.com/).
4. Ouvrez le fichier **`src/site/_includes/layouts/note.njk`** et cliquez sur l'icône du **petit crayon** (Edit this file).
5. Repérez votre script et **collez ce bloc juste au-dessus de** .
6. Cliquez sur **Commit changes...** en haut à droite.
7. Répétez la même opération dans **`src/site/_includes/layouts/index.njk`** pour que le message apparaisse aussi sur votre page d'accueil « Le Jardin ».

_(Résultat : un discret trait de séparation suivi de votre phrase explicative s'affichera automatiquement juste au-dessus de la boîte de commentaires sur l'ensemble de vos 75 pages.)_

Si vous souhaitez **modifier la formulation du message** (par exemple un ton plus court ou plus personnel), dites-le-moi et je vous l'adapte tout de suite.

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

les commentaires dans notes fonctionnent mais pas dans index

12 décembre 2026

Si les commentaires s'affichent bien dans `note.njk` mais pas sur la page d'accueil (`index.njk`), ==cela vient presque toujours **d'un problème de mappage d'URL (`data-mapping="pathname"`) sur la racine `/`** ou d'un placement légèrement différent dans le fichier== `index.njk`.

Voici comment diagnostiquer et corriger ce blocage en 30 secondes :

1. Vérifier si le script est bien présent sur la page d'accueil

2. Ouvrez votre page d'accueil **`lejardin-omega.vercel.app`** dans Chrome.
3. Appuyez sur `Ctrl + U` (afficher le code source), puis `Ctrl + F` et tapez **`giscus`**.
    - **Si vous ne trouvez rien (0 résultat) :** Le fichier `index.njk` n'a pas été enregistré ou le script a été collé à l'intérieur d'un bloc conditionnel (`{% if ... %}`) qui ne s'affiche pas.
    - **Si vous trouvez `giscus.app/client.js` :** Passez directement à l'étape 2 ci-dessous (c'est le paramètre `pathname` qui bloque sur la page `/`).

4. Corriger le blocage de la page racine (`/`) dans `index.njk`

Avec le réglage `data-mapping="pathname"`, Giscus cherche le chemin de la page après le nom de domaine. Sur les fiches internes, le chemin est `/public/ma-note` (ça fonctionne), mais sur la page d'accueil, le chemin est simplement `/` (ce que Giscus rejette parfois ou associe mal).

1. Ouvrez votre fichier **`src/site/_includes/layouts/index.njk`** sur [GitHub](https://github.com/) et cliquez sur le petit crayon.
2. Dans le bloc de `index.njk` uniquement, repérez la ligne :
    
    html
    
    ```
    data-mapping="pathname"
    ```
    
    Utilisez le code avec précaution.
    
3. Remplacez-la par un nom fixe dédié à votre page d'accueil :
    
    html
    
    ```
    data-mapping="specific"
    data-term="Accueil - Le Jardin"
    ```
    
    Utilisez le code avec précaution.
    
4. Cliquez sur **Commit changes...**, attendez 20 secondes que Vercel redéploie, puis rechargez `lejardin-omega.vercel.app` avec `Ctrl + Shift + R` : la boîte de commentaires apparaîtra aussitôt en bas de votre page d'accueil.

Lorsque vous faites `Ctrl + U` puis `Ctrl + F` sur votre page d'accueil, est-ce que le mot **`giscus`** apparaît bien dans le code source ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

12 décembre 2026

**C'est bien le problème de mappage sur la racine `/` !** Votre capture confirme que le script est bien chargé sur la page d'accueil, donc le remplacement de `data-mapping="pathname"` va débloquer l'affichage immédiatement.

La correction à faire dans `index.njk`

1. Ouvrez le fichier **`src/site/_includes/layouts/index.njk`** sur [GitHub](https://github.com/) et cliquez sur l'icône du **petit crayon** (Edit this file).
2. Dans le bloc , remplacez la ligne :
    
    html
    
    ```
    data-mapping="pathname"
    ```
    
    Utilisez le code avec précaution.
    
    par ces deux lignes :
    
    html
    
    ```
    data-mapping="specific"
    data-term="Accueil - Le Jardin"
    ```
    
    Utilisez le code avec précaution.
    
3. Cliquez sur le bouton vert **Commit changes...** en haut à droite et validez.

Attendez 20 secondes que Vercel redéploie le site, puis rechargez votre page d'accueil `lejardin-omega.vercel.app` avec `Ctrl + Shift + R` : la zone de commentaires va s'afficher tout en bas de la page.

Est-ce que la boîte de commentaires apparaît bien maintenant en bas de votre page d'accueil **« Le Jardin »** ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

ok c'est curieux de voir le graphe a droite, on peut choisir une fiche en cliquant desssus !

12 décembre 2026

**Oui, tout à fait, ce graphe en haut à droite est 100 % interactif !** C'est l'une des fonctionnalités phares du modèle _Digital Garden_ : il reproduit directement la vue graphique d'Obsidian pour vos visiteurs.

Voici comment vos visiteurs peuvent s'en servir pour explorer votre jardin :

- **Cliquer sur un point :** Ouvre immédiatement la fiche correspondante.
- **Survoler un point :** Affiche le titre de la note et met en surbrillance toutes les fiches qui lui sont reliées (parents et enfants).
- **Agrandir en plein écran :** Cliquez sur la petite icône avec **deux flèches diagonales** (tout en haut à droite du petit carré du graphe) pour afficher la carte complète de toutes les connexions de votre jardin sur tout l'écran.
- **Zoomer et déplacer :** Vous pouvez utiliser la molette de la souris pour zoomer et maintenir le clic gauche pour déplacer la toile d'araignée.

_(Note : Votre capture montre un résultat impeccable — le menu latéral à gauche, la liste des enfants générée proprement, le message explicatif, la boîte de commentaires Giscus parfaitement intégrée au thème sombre, et le graphe interactif à droite !)_

Votre site est maintenant complet et très agréable à parcourir : souhaitez-vous **ajuster un dernier détail visuel** (comme traduire « Pages mentioning this page » à droite en français) ou êtes-vous prêt à profiter pleinement de votre jardin ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

le graphe ne permet pas de voir les fiches que je n'ai pas encore validées ?

12 décembre 2026

==**Non, vos fiches non publiées sont totalement invisibles et protégées.**== Elles n'apparaissent ni dans le graphe interactif, ni dans le menu de gauche, ni dans les résultats de recherche, ni dans votre plan du site pour Google (`sitemap.xml`).

Voici comment le plugin _Digital Garden_ gère la confidentialité de vos brouillons :

- **Zéro transfert vers GitHub :** Tant qu'une note n'a pas la propriété `dg-publish: true` et que vous ne l'avez pas publiée depuis Obsidian, elle reste uniquement sur votre ordinateur. Elle n'est jamais envoyée sur GitHub ni sur Vercel.
- **Liens morts masqués ou désactivés :** Si une note publiée contient un lien `[[Brouillon privé]]` vers une fiche que vous n'avez pas encore publiée, le site affiche le texte comme un lien inactif (non cliquable) et **ne crée aucun point correspondant dans le graphe**.
- **Garantie totale :** Il est techniquement impossible pour un visiteur d'accéder à une fiche non publiée, même en inspectant le code source de votre page ou votre dépôt GitHub public.

Souhaitez-vous que je vous montre comment **retirer une fiche déjà publiée** du site et du graphe si vous décidez un jour de la repasser en brouillon privé ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

je n'avais pas prévu que mon nom apparaisse dans mon commentaire !

12 décembre 2026

**C'est parce que** [Giscus](https://github.com/apps/giscus) **affiche automatiquement le nom et l'identifiant du compte GitHub avec lequel vous êtes connecté.**

Vous avez deux solutions très simples pour masquer votre nom réel tout en continuant à gérer votre site :

1. Masquer votre nom sur votre compte GitHub actuel (30 secondes)

Vous pouvez retirer votre nom civil de votre profil GitHub public afin que seul votre pseudo (ou un nom d'auteur/pseudonyme) s'affiche :

1. Connectez-vous sur [GitHub](https://github.com/).
2. Dans la case **Name** (Nom), effacez votre vrai nom (ou remplacez-le par un pseudonyme comme « Le Jardinier » ou « Admin »).
3. Descendez tout en bas de la page et cliquez sur le bouton vert **Update profile**.
4. **Bonus :** Si votre identifiant GitHub (`ddaubin`) est trop proche de votre nom, vous pouvez aussi le modifier dans [GitHub Account Settings](https://github.com/settings/admin) > bouton **Change username** _(attention : si vous changez votre identifiant, pensez simplement à mettre à jour le nouveau nom de dépôt dans vos fichiers `note.njk` et `index.njk` pour Giscus)_.

5. Supprimer le commentaire existant

Si vous souhaitez effacer le commentaire qui affiche déjà votre nom :

1. Ouvrez votre dépôt sur GitHub et cliquez sur l'onglet **Discussions** en haut.
2. Ouvrez la discussion correspondante, cliquez sur les **trois petits points (`...`)** en haut à droite de votre commentaire et cliquez sur **Delete**.

_(Note : Si vous préférez écrire vos propres textes ou notes d'introduction directement dans la page, faites-le plutôt dans Obsidian : ils apparaîtront comme faisant partie intégrante de la fiche, sans signature ni nom d'auteur.)_

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

je ne vois pas ou est la case nom

12 décembre 2026

==La case **Name** (Nom) se trouve dans les paramètres publics de votre profil GitHub==, et non sur la page d'accueil de votre dépôt.

Voici le chemin exact pour l'afficher en 3 clics :

1. **Aller directement sur la page de profil :** Cliquez sur ce lien direct vers vos paramètres de profil GitHub [GitHub Profile Settings](https://github.com/settings/admin) (ou cliquez sur votre **petite photo de profil tout en haut à droite** sur GitHub > **Settings**).
2. **Repérer la première case :** Sur cette page _Public profile_, la toute première case tout en haut du formulaire s'appelle **Name**.
3. **Effacer ou remplacer :** Supprimez votre vrai nom dans cette case (ou écrivez un pseudonyme), puis descendez en bas de la page et cliquez sur le bouton vert **Update profile**.

_(Note : Si votre identifiant `ddaubin` est aussi trop reconnaissable, vous pouvez le changer en cliquant sur **Account** dans le menu de gauche de cette même page > bouton **Change username** — mais n'oubliez pas que cela changera l'adresse de votre dépôt GitHub.)_

Avez-vous bien trouvé la case **Name** sur la page **Public profile** de GitHub ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

12 décembre 2026

Vous êtes sur la page **Account** (`settings/admin`) : **cliquez sur `Public profile` tout en haut du menu latéral gauche** (ou ouvrez directement [GitHub Public Profile](https://github.com/settings/admin)) pour afficher la case **Name**.

Voici les 3 étapes rapides :

1. **Ouvrir Public profile.** Cliquez sur **[GitHub Public Profile](https://github.com/settings/admin)** (ou dans le menu à gauche de votre page actuelle, cliquez sur la toute première ligne **Public profile**).
2. **Modifier le nom affiché.** Dans la première case tout en haut nommée **Name**, effacez votre nom ou remplacez-le par un pseudonyme (comme _Le Jardinier_).
3. **Enregistrer.** Descendez tout en bas de la page et cliquez sur le bouton vert **Update profile**.

_(Note : Ne touchez pas au bouton **Change username** sur votre capture actuelle, car changer votre identifiant `ddaubin` casserait la liaison entre Obsidian, GitHub et Vercel.)_

Avez-vous bien pu modifier ou effacer la case **Name** sur la page **Public profile** ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

oui, comment puis supprimer mon premier message ?

12 décembre 2026

Pour supprimer votre premier message, ==**rendez-vous dans l'onglet « Discussions » de votre dépôt GitHub et cliquez sur les trois petits points (`...`) en haut à droite du message**==.

Voici les 3 clics exacts :

1. **Ouvrir les discussions.** Allez sur votre dépôt GitHub ddaubin/le_jardin et cliquez sur l'onglet **Discussions** (dans la barre du haut, à droite de _Issues_ et _Pull requests_).
2. **Sélectionner le message.** Cliquez sur la discussion correspondant à la page commentée (par exemple _Accueil - Le Jardin_).
3. **Supprimer.**
    - Si c'est une **réponse**, cliquez sur les **trois petits points (`...`)** en haut à droite de votre commentaire puis choisissez **Delete**.
    - Si c'est le **message principal** qui a ouvert la discussion, descendez tout en bas de la colonne de droite et cliquez sur **Delete discussion** (en rouge).

Dès que vous actualiserez votre site Vercel (`F5`), le commentaire aura complètement disparu de la page.

Le commentaire a-t-il bien disparu de votre page Vercel après cette manipulation ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

le raccourci si il te plait

12 décembre 2026

Voici le lien direct vers l'onglet Discussions de votre dépôt : **GitHub Discussions - ddaubin/le_jardin**.

Une fois sur la page :

1. Cliquez sur le titre de la discussion qui contient votre commentaire.
2. Cliquez sur les **trois petits points (`...`)** en haut à droite de votre message > **Delete** (ou tout en bas à droite sur **Delete discussion** si c'était le tout premier message de la page).

Le commentaire a-t-il bien disparu de votre site après l'avoir supprimé via ce lien ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

le raccourci n'est pas apparu

12 décembre 2026

Le lien s'est effacé automatiquement à l'affichage : voici l'adresse complète en clair à copier ou sur laquelle cliquer :

[github.com](https://github.com/)

_(Si vous préférez y accéder manuellement : ouvrez votre dépôt **`ddaubin/le_jardin`** sur GitHub et cliquez sur l'onglet **Discussions** en haut, juste à droite de _Pull requests_.)_

Voyez-vous bien votre commentaire apparaître dans la liste sur cette page **Discussions** afin de pouvoir le supprimer ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

il continue a afficher mon nom au lieu du pseudo le jardinier

12 décembre 2026

Si votre nom apparaît toujours dans la boîte de commentaires alors que vous avez modifié votre profil GitHub, ==cela vient du fait que [Giscus](https://github.com/apps/giscus) **affiche toujours l'identifiant du compte (`ddaubin`) en plus du nom public, ou que votre session Giscus garde en mémoire l'ancien profil**==.

Voici les 2 raisons et comment y remédier :

1. Giscus affiche toujours le pseudo technique (`ddaubin`)

Sur GitHub, un compte possède deux informations distinctes :

- **Le nom d'affichage (`Name`) :** Que vous venez de changer en _Le Jardinier_.
- **L'identifiant unique (`Username` / `@ddaubin`) :** Giscus affiche systématiquement cet identifiant à côté de votre nom (par exemple : `Le Jardinier (@ddaubin)`). Si votre identifiant contient votre nom de famille, il restera visible tant que vous utiliserez ce compte GitHub précis pour commenter.

2. Forcer la mise à jour de l'affichage sur votre site

Si c'est encore votre ancien nom complet (prénom + nom) qui apparaît au lieu de `Le Jardinier` :

1. Sur votre site Vercel, cliquez sur votre petite photo de profil dans la zone de commentaires Giscus (ou cliquez sur **Se déconnecter** / _Sign out_ dans le menu de Giscus).
2. Rechargez la page (`Ctrl + Shift + R`) et reconnectez-vous : Giscus va récupérer votre nouveau nom _Le Jardinier_.

3. La solution radicale pour être 100 % anonyme (Recommandée)

Si vous voulez répondre à vos visiteurs sans jamais exposer votre identifiant `ddaubin` :

- **Créez un second** [compte GitHub gratuit](https://docs.github.com/fr/enterprise-cloud@latest/account-and-profile/how-tos/account-management/creating-an-account-on-github) avec une adresse e-mail secondaire et un pseudo neutre (par exemple `le-jardinier-numerique`).
- Utilisez ce second compte uniquement pour vous connecter à Giscus et répondre aux commentaires sur votre site, tout en gardant votre compte actuel `ddaubin` uniquement pour la gestion technique en arrière-plan.

Est-ce votre **ancien nom complet** qui s'affiche encore (problème de cache de session) ou uniquement votre **identifiant `@ddaubin`** ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

il affiche une partie de mon nom mon mail ddaubin

12 décembre 2026

**Oui, c'est tout à fait normal :** ==**`ddaubin` est votre identifiant de compte GitHub (votre `username`), et Giscus l'affiche obligatoirement à côté de votre pseudonyme.**==

Pour que `ddaubin` n'apparaisse plus du tout lorsque vous publiez un commentaire sur votre site, vous avez deux options :

Option 1 : Créer un compte GitHub secondaire pour commenter (Le plus sûr et sans risque)

C'est la méthode la plus propre car elle ne touche pas aux réglages techniques de votre site :

1. Déconnectez-vous de GitHub (ou ouvrez une fenêtre de navigation privée).
2. Créez un nouveau compte gratuit sur [GitHub](https://github.com/signup) avec une autre adresse e-mail et un identifiant neutre (par exemple `le-jardinier-numerique`).
3. Sur votre site Vercel, cliquez sur votre avatar dans la boîte Giscus pour vous déconnecter de `ddaubin`, puis connectez-vous avec ce nouveau compte : seul `le-jardinier-numerique` apparaîtra désormais.

Option 2 : Renommer votre compte actuel (`ddaubin`)

Vous pouvez changer votre identifiant `ddaubin` directement dans vos paramètres GitHub, mais il faudra ensuite mettre à jour deux fichiers de votre site pour que Giscus continue de fonctionner :

1. Allez dans [GitHub Account Settings](https://github.com/settings/admin), cliquez sur **Change username** et choisissez votre nouveau pseudo (par exemple `le-jardinier-numerique`).
2. **Mise à jour obligatoire sur GitHub :** Ouvrez ensuite vos fichiers `note.njk` et `index.njk` et remplacez `data-repo="ddaubin/le_jardin"` par `data-repo="VOTRE-NOUVEAU-PSEUDO/le_jardin"`.
3. **Mise à jour dans Obsidian :** Dans les paramètres du plugin _Digital Garden_ d'Obsidian, remplacez également `ddaubin` par votre nouveau pseudo GitHub.

Préférez-vous la **création d'un petit compte secondaire** dédié aux commentaires (zéro modification technique) ou le **changement de votre identifiant principal** ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

dans une page obsidian je veux mettre des liens aller retour entre les paragraphes

13 décembre 2026

Pour créer des liens aller-retour entre deux paragraphes d'une même page dans Obsidian (et que cela fonctionne aussi sur votre site Vercel), ==**utilisez les liens vers les blocs (`[[#^id-du-bloc|texte du lien]]`) ou vers les titres (`[[#Nom du titre|texte du lien]]`)**==.

Voici les deux méthodes les plus propres, avec leurs avantages sur votre site web :

---

Méthode 1 : Utiliser des sous-titres (`[[#Titre]]`) — Recommandée pour Vercel

C'est la méthode la plus lisible et la plus compatible avec votre site _Digital Garden_, car elle génère de vraies ancres HTML (`#mon-titre`).

1. **Donner un titre à chaque paragraphe cible :** Placez un sous-titre (par exemple `### Chapitre 1` et `### Chapitre 2`) au-dessus des deux paragraphes à relier.
2. **Créer le lien « Aller » (dans le premier paragraphe) :**  
    Tapez `[[#` : Obsidian vous propose automatiquement la liste des titres de la page actuelle. Sélectionnez `Chapitre 2`, ajoutez une barre verticale `|` pour personnaliser le texte cliquable, et fermez les crochets :
    
    markdown
    
    ```
    Voir plus loin : [[#Chapitre 2|aller au chapitre 2 ↓]]
    ```
    
    Utilisez le code avec précaution.
    
3. **Créer le lien « Retour » (dans le second paragraphe) :**  
    De la même façon, tapez `[[#` et choisissez le premier titre :
    
    markdown
    
    ```
    [[#Chapitre 1|↑ revenir au chapitre 1]]
    ```
    
    Utilisez le code avec précaution.
    

---

Méthode 2 : Utiliser des identifiants de blocs (`[[#^identifiant]]`) — Sans titre visible

Si vous ne voulez pas afficher de sous-titres au-dessus de vos paragraphes, vous pouvez pointer directement vers une ligne précise en ajoutant une petite étiquette invisible à la fin du paragraphe.

1. **Marquer les deux paragraphes :** À la toute fin de chaque paragraphe (après un espace), ajoutez un accent circonflexe `^` suivi d'un mot-clé unique sans espace :
    - Fin du paragraphe A : `... fin de mon premier paragraphe. ^para-a`
    - Fin du paragraphe B : `... fin de mon second paragraphe. ^para-b`  
        _(Dans Obsidian, l'étiquette `^para-a` s'affiche en gris discret et est masquée sur votre site publié)._
2. **Créer le lien « Aller » :** Dans le paragraphe A, tapez `[[#^` et choisissez `para-b` :
    
    markdown
    
    ```
    [[#^para-b|Lire la suite ↓]]
    ```
    
    Utilisez le code avec précaution.
    
3. **Créer le lien « Retour » :** Dans le paragraphe B, tapez `[[#^` et choisissez `para-a` :
    
    markdown
    
    ```
    [[#^para-a|↑ Retour au début]]
    ```
    
    Utilisez le code avec précaution.
    

Astuce bonus : Les notes de bas de page automatiques (`[^1]`)

Si votre objectif est simplement de renvoyer vers une explication courte puis de revenir au texte (comme dans un livre), Obsidian gère nativement les notes de bas de page avec aller-retour automatique :

- **Dans le texte :** Écrivez `Mon explication[^1].`
- **En bas de la page :** Écrivez `[^1]: Voici le détail de l'explication.`
- **Résultat :** Sur Obsidian comme sur votre site Vercel, cliquer sur `[1]` descend vers la note, et cliquer sur la petite flèche `↩` à la fin de la note remonte automatiquement à l'endroit exact de votre lecture.

Souhaitez-vous relier **de grands paragraphes** (auquel cas les méthodes `[[#Titre]]` ou `[[#^bloc]]` sont idéales) ou plutôt créer **des renvois de type notes de bas de page** (`[^1]`) ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

###### Menu ^Menu [[Prive/09 Windows11_aides/01 obsidian/parent-enfants#^Menu\| Retour au Menu]] cela fonctionne mais pour les autres liens ca ne fonctionne pas exemple ###### morale et ethique ^Menu1 [[Prive/09 Windows11_aides/01 obsidian/parent-enfants#^Menu1\| morale et ethique]] ou de facon aléatoire

13 décembre 2026

Le problème vient d'un conflit entre deux syntaxes : **vous utilisez à la fois un titre (`######`) et un identifiant de bloc (`^Menu1`) sur la même ligne, tout en mettant des majuscules dans l'identifiant**.

Dans Obsidian (et encore plus lors de l'exportation vers votre site Vercel), il ne faut **jamais mélanger les deux** :

- **Pour un titre (`######`) :** Utilisez directement `[[#Titre]]` **sans `^`**.
- **Pour un identifiant de bloc (`^id`) :** Placez-le à la fin d'un paragraphe normal (pas un titre) et **uniquement en minuscules**.

Voici comment corriger votre exemple pour qu'il fonctionne à 100 % sans aucun comportement aléatoire :

1. La méthode recommandée (puisque vous utilisez déjà des titres `######`)

Supprimez simplement les étiquettes `^Menu` et `^Menu1` à la fin de vos titres, et pointez directement vers le nom du titre :

- **En haut de votre page :**
    
    markdown
    
    ```
    ###### Menu
    - [[#morale et ethique|Morale et éthique]]
    ```
    
    Utilisez le code avec précaution.
    
- **Plus bas dans votre page :**
    
    markdown
    
    ```
    ###### morale et ethique
    Votre texte ici...
    [[#Menu|↑ Retour au Menu]]
    ```
    
    Utilisez le code avec précaution.
    

2. Pourquoi vos identifiants `^Menu1` fonctionnaient de façon aléatoire ?

- **Les majuscules dans `^id` :** Obsidian tolère parfois les majuscules en interne, mais le générateur de votre site Vercel (_Digital Garden_) exige strictement des **lettres minuscules et des chiffres** pour les identifiants de bloc (par exemple `^menu1` fonctionne, alors que `^Menu1` est ignoré).
- **Les doubles espaces :** Dans votre exemple (`ethique ^Menu1`), vous avez mis deux espaces avant le `^`, alors qu'Obsidian n'en attend qu'un seul.
- **Le mélange Titre + Bloc :** Un titre possède déjà sa propre ancre automatique (`#morale-et-ethique`). Lui ajouter un `^Menu1` crée deux cibles concurrentes sur la même ligne, ce qui fait hésiter le navigateur.

_(Astuce : Pour éviter toute faute de frappe sur les accents ou les majuscules, tapez simplement `[[#` dans Obsidian et choisissez le titre proposé dans la liste déroulante, puis ajoutez `|Votre texte` juste avant de fermer les crochets `]]`.)_

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

ok , mais il y a un truc biearre, quand le curseur survole un lien, cela ouvre une fenetre qui fait defiler toute la page, et il es t alors difficile de cliquer a travers

13 décembre 2026

==Ce phénomène est dû à **l'aperçu de page au survol (Page Preview)**, une fonctionnalité d'Obsidian (et du modèle _Digital Garden_ sur Vercel) qui ouvre une miniature de la page cible dès que votre souris passe sur un lien==. Comme le lien pointe vers la **même page**, la miniature charge la page entière par-dessus votre curseur.

Voici comment le désactiver selon l'endroit où cela vous gêne :

1. Dans Obsidian

- **Astuce immédiate sans rien changer :** Maintenez la touche `Ctrl` (Windows/Linux) ou `Cmd` (Mac) enfoncée uniquement lorsque vous voulez voir l'aperçu ; au survol simple, rien ne s'ouvrira.
- **Configuration :**
    1. Ouvrez les **Paramètres** (icône engrenage en bas à gauche).
    2. Allez dans **Plugins principaux** (Core plugins).
    3. Repérez **Aperçu de la page** (Page preview) : cliquez sur l'icône d'engrenage à côté et cochez **Mode lecture : Nécessite Ctrl** (et **Mode édition : Nécessite Ctrl**), ou désactivez complètement l'interrupteur si vous ne vous en servez jamais.

2. Sur votre site web Vercel (_Digital Garden_)

Si cette fenêtre flottante apparaît aussi sur votre site en ligne lorsque vos visiteurs survolent un lien :

1. Ouvrez votre coffre **Obsidian** et allez dans **Paramètres > Plugins communautaires > Digital Garden**.
2. Cliquez sur **Features** (Fonctionnalités).
3. Désactivez l'option **Enable Link Preview** (Aperçu des liens au survol).
4. Lancez une mise à jour de votre site (**Digital Garden: Publish Multiple Notes** ou republiez la note) pour appliquer ce réglage sur Vercel.

Cette fenêtre gênante apparaît-elle **dans Obsidian**, **sur votre site Vercel**, ou **aux deux endroits** ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

le probleme n est pas dans obsidian, uniquement sur vercel

13 décembre 2026

Si le problème n'apparaît que sur votre site **Vercel**, ==c'est bien l'option **Link Preview** du modèle _Digital Garden_ qui ouvre cette bulle d'aperçu dès que le curseur passe sur un lien==.

Voici les 3 clics pour la désactiver définitivement sur votre site web depuis Obsidian :

Désactiver l'aperçu au survol sur Vercel

1. Dans Obsidian, ouvrez les **Paramètres** (icône engrenage en bas à gauche).
2. Dans la colonne de gauche tout en bas, cliquez sur **Digital Garden** (sous _Plugins communautaires_).
3. Cliquez sur le bouton **Features** (Fonctionnalités), repérez la ligne **Enable Link Preview** et **désactivez l'interrupteur**.

_(Note : Ce réglage est enregistré directement dans votre dépôt GitHub dès que vous le modifiez ; attendez environ 20 secondes que Vercel redéploie le site, puis actualisez votre page en ligne avec `Ctrl + Shift + R` : la fenêtre gênante ne s'ouvrira plus au survol des liens.)_

Avez-vous bien trouvé l'interrupteur **Enable Link Preview** dans les réglages du plugin **Digital Garden** ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

13 décembre 2026

**Cliquez sur le bouton violet `Open site settings`** en haut à gauche de votre capture d'écran (dans l'encadré _« Site settings have moved »_), car les réglages visuels du plugin _Digital Garden_ ont été déplacés dans le Centre de Publication.

Voici les 3 étapes rapides pour terminer :

1. **Ouvrir les réglages du site.** Cliquez sur le bouton violet **`Open site settings`** sur votre écran actuel.
2. **Désactiver l'aperçu des liens.** Dans la fenêtre qui s'ouvre, cherchez la section des fonctionnalités (ou faites défiler jusqu'à **Link Preview** / **Enable Link Preview**) et **désactivez l'interrupteur**.
3. **Publier le changement.** Comme l'indique le message en haut (_« Changes there are published together with your notes »_), lancez une publication (**Publish** / _Publish Multiple Notes_ ou republiez une note) pour que ce réglage soit envoyé sur Vercel.

Attendez 20 secondes que Vercel redéploie le site, puis actualisez votre page en ligne (`Ctrl + Shift + R`) : la fenêtre au survol des liens aura disparu.

Avez-vous bien trouvé et désactivé l'option **Link Preview** après avoir cliqué sur **`Open site settings`** ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

13 décembre 2026

**Cliquez sur `Note display` (la deuxième ligne dans le menu de gauche)** : c'est là que se trouve l'interrupteur pour désactiver l'aperçu des liens au survol.

Voici les 3 derniers clics :

1. **Ouvrir l'affichage des notes.** Cliquez sur **`Note display`** à gauche (juste sous _Appearance_).
2. **Désactiver l'aperçu au survol.** Repérez l'option **Link preview** (ou _Enable Link Preview_) et **désactivez l'interrupteur**.
3. **Publier le réglage.** Si un bouton **Save** ou **Publish** apparaît pour enregistrer les réglages du site, cliquez dessus (attention : ne cliquez pas tout de suite sur le gros bouton violet `Publish 678 · Remove 81` en bas à droite sans vérifier ce qu'il veut supprimer, ou allez simplement sur l'onglet **Notes** à gauche pour republier une seule fiche, ce qui enverra aussi le réglage).

Attendez 20 secondes que Vercel redéploie, puis actualisez votre page en ligne (`Ctrl + Shift + R`) : la bulle d'aperçu gênante aura disparu.

Avez-vous bien trouvé l'interrupteur **Link preview** dans la section **`Note display`** ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

je ne trouve pas

13 décembre 2026

**Faites défiler la zone principale vers le bas** (ou cliquez sur **`Plugins`** en bas du menu de gauche) : l'option **Link preview** se trouve un peu plus bas dans cette liste _Note display_ (sous la rubrique _In the sidebar_ ou _Interactions_), juste en dessous de _Tags_.

Voici les 3 étapes rapides :

1. **Descendre l'ascenseur gris** tout à droite de la fenêtre : vous verrez apparaître les réglages suivants (_Backlinks_, _Graph_, _Search_, et **Link preview** / `dg-link-preview`).
2. **Désactiver l'interrupteur** de **Link preview** pour le passer en gris.
3. **Envoyer le réglage :** Ouvrez l'une de vos notes dans Obsidian et lancez la commande **Digital Garden: Publish Single Note** (`Ctrl + P` / `Cmd + P`) pour mettre à jour les paramètres du site sur Vercel sans toucher aux autres notes.

_(Astuce : Comme l'indique le texte sous chaque option — `dg-link-preview` — vous pouvez même désactiver cet aperçu uniquement sur une page précise en ajoutant `dg-link-preview: false` dans ses propriétés tout en haut !)_

Voyez-vous bien **Link preview** (`dg-link-preview`) en faisant défiler la page vers le bas ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

13 décembre 2026

**Continuez de descendre l'ascenseur jusqu'à la rubrique « Interactions » (tout en bas de cette page, juste après « Dates »)** : c'est là que se trouve l'option **Link preview** (`dg-link-preview`).

Voici les 3 derniers clics :

1. **Descendre tout en bas** de la page _Note display_ (sous _Created date_ et _Updated date_).
2. **Désactiver `Link preview` (`dg-link-preview`)** en cliquant sur son interrupteur violet pour le passer en gris.
3. **Appliquer sur Vercel :** Fermez cette fenêtre, ouvrez n'importe quelle note dans Obsidian et lancez **Digital Garden: Publish Single Note** (`Ctrl + P` / `Cmd + P`).

Attendez 20 secondes que Vercel mette le site à jour et actualisez votre page (`Ctrl + Shift + R`) : la bulle d'aperçu au survol des liens aura complètement disparu.

Voyez-vous bien **`dg-link-preview`** dans la section **Interactions** tout en bas de cette page ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

13 décembre 2026

Regardez l'ascenseur gris à droite de votre capture : **il reste encore un petit bout tout en bas de la page** (sous _Default note icon_), ou cliquez sur l'onglet **`Plugins`** (la dernière ligne du menu de gauche que l'on voyait sur votre capture précédente).

Voici où se cache l'interrupteur :

1. **Tout en bas de cette page :** Descendez l'ascenseur jusqu'au bout (sous _Note icons_) : la section **Interactions** avec **Link preview (`dg-link-preview`)** se trouve juste en dessous.
2. **Ou dans l'onglet `Plugins` à gauche :** Si la section n'est pas tout en bas de _Note display_, remontez et cliquez sur **`Plugins`** dans la colonne de gauche.
3. **L'alternative en 5 secondes (sans chercher dans les menus) :** Si vous voulez juste supprimer cette bulle gênante sur votre page actuelle, ouvrez cette note dans Obsidian et ajoutez simplement cette ligne dans ses propriétés tout en haut :
    
    yaml
    
    ```
    dg-link-preview: false
    ```
    
    Utilisez le code avec précaution.
    
    Puis republiez la note (**Digital Garden: Publish Single Note**).

Voyez-vous bien **Link preview** tout en bas sous _Note icons_ ou dans l'onglet **`Plugins`** ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

13 décembre 2026

**Vous êtes pile dessus !** La deuxième carte de votre capture d'écran s'appelle **Link Preview v1.0.0** (_« Shows a hover preview tooltip for internal links »_).

Voici les 3 derniers clics pour régler le problème :

1. **Désactiver l'interrupteur violet** tout à droite de la ligne **Link Preview** pour le passer en gris.
2. **Fermer le Publication Center** et ouvrir n'importe quelle note dans Obsidian.
3. **Lancer la publication** (`Ctrl + P` ou `Cmd + P` > **Digital Garden: Publish Single Note**) pour envoyer ce nouveau réglage sur GitHub.

Attendez 20 secondes que Vercel redéploie le site, puis actualisez votre page en ligne (`Ctrl + Shift + R`) : la fenêtre gênante ne s'ouvrira plus lorsque vous passerez la souris sur vos liens !

Est-ce que la navigation sur votre page Vercel est maintenant fluide et débarrassée de cette fenêtre au survol ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

c est ok

13 décembre 2026

**Parfait !** Votre jardin numérique est maintenant complet, fluide et agréable à parcourir :

- **Navigation :** Vos liens internes fonctionnent sans fenêtre parasite au survol, et vos relations parent-enfant s'alimentent automatiquement via Dataview.
- **Interactivité :** Vos visiteurs peuvent explorer le graphe à droite et laisser des commentaires via Giscus.
- **Suivi & Référencement :** Vos visites remontent en temps réel sur Vercel Analytics et votre site est indexé dans Google Search Console.

Bonne continuation dans l'écriture et l'enrichissement de vos notes sur Obsidian !

Si vous souhaitez **personnaliser l'apparence de votre site** ou **ajouter une nouvelle fonctionnalité** plus tard, n'hésitez pas à me le faire savoir.