---
{"dg-publish":true,"permalink":"/prive/09-windows11-aides/01-obsidian/git-hub-et-canvas/","dg-note-properties":{}}
---

dans obsidian a quoi sert canvas

Dans [Obsidian](https://fr.wikipedia.org/wiki/Obsidian_\(logiciel\)), ==**Canvas est un espace de travail visuel infini permettant d'organiser ses idées et ses notes de manière spatiale** sous forme de cartes reliées entre elles==, à la manière d'un tableau blanc ou d'une carte mentale (_mind map_).

À quoi ça sert concrètement ?

- **Faire du brainstorming et des cartes mentales.** Vous pouvez jeter des idées rapidement sur le tableau sans avoir besoin de créer un fichier pour chacune d'elles, puis les convertir en vraies notes plus tard si besoin.
- **Structurer un projet complexe ou un écrit.** Vous pouvez disposer vos chapitres, scènes ou étapes côte à côte, les regrouper par thèmes avec des codes couleur et tracer des flèches annotées pour visualiser la logique globale.
- **Créer des tableaux de bord visuels.** Il est possible de rassembler au même endroit des notes existantes de votre coffre, des PDF, des images, des vidéos et même des pages web interactives pour centraliser les ressources d'un sujet.
- **Synthétiser des recherches.** Vous pouvez afficher plusieurs sources en parallèle sur le même écran pour les comparer et annoter vos conclusions directement à côté.

Bon à savoir

- **Indépendance des liens.** Les flèches tracées dans un Canvas sont purement visuelles ; elles ne créent pas de liens bidirectionnels (`[[lien]]`) dans le reste de votre coffre et n'apparaissent pas dans la vue graphique globale.
- **Format ouvert.** Chaque tableau est sauvegardé localement dans votre coffre sous la forme d'un fichier `.canvas` (utilisant le format ouvert JSON Canvas) et peut être exporté en image pour être partagé.

Cette vidéo présente concrètement comment créer et organiser vos notes sur un tableau Canvas dans Obsidian :

![[Pasted image 20261229181255.png\|Pasted image 20261229181255.png]]

9:06

[](https://www.youtube.com/watch?v=zB1JniakHCc)
Obsidian Canvas Tutoriel (mindmaps...)
4 k vues · il y a 1 an
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAA8AAAAPCAYAAAA71pVKAAABsUlEQVR4AaSSu0tcQRTGfzO77m4TCSEgpAhJEIQEEvIoElIE0tgmRaqQPoUJBJKQEGLhWxQULKx89YKFIP4BiiAIKiLaaKEi2KioqKve8RvvrHt3tXOY757Hd76Zw7ljucG6FDtIOx5nYlRnHeUocKQL99m4+GkNvPwM2R+Q+wWVDUJrAo3ifgviX3xxPHvieJCzkKuF9BK4QTBtQJOgQlR4CR1odMAF3w+pBbj70YLxhZQsa6BC4KwkXRpE360S1UJiR1B1C2pfQc09/CS4/pBHVu3eSSjlnsL9Svj3Fdp+wqd38LAKUioVm9i3fSaTSMRupHZ96x/eQ30dvHmuWVXEXPGb8eJ8MQ6eTUHkYHwSugZgRvPJq6NAB3MisdkOQTASbuxB9xD86YSBMVheg1N1EyqC2ZHYrYQgGIk3JR6ZgDlRJ0b5tFC+zarEdFO+zjTxvMB1okKx65U4O6qeXitVB04vi2YwPfJ7i/AxLYo9/w2it3A0rJlOHcL8NGzp5Rx3wEE78B/s3yJ8fKDX5/mtPpidMizu62Yw4Azrhz5hWN4zzOxehc8v7sd16FfAOQAAAP//T+notwAAAAZJREFUAwCAhowfpL1g1QAAAABJRU5ErkJggg==)
YouTube · Eva

Si vous le souhaitez, dites-moi **ce que vous cherchez à organiser** (prises de notes de cours, écriture, gestion de projet, etc.) afin que je vous donne une méthode concrète pour structurer votre premier Canvas.

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

cela reste purement local ca ne part pas sur github ?

==**Oui, par défaut, tout reste purement local sur votre appareil.**== [Obsidian](https://fr.wikipedia.org/wiki/Obsidian_\(logiciel\)) ne dispose d'aucune connexion automatique ou native avec GitHub.

Ce qu'il faut savoir sur le stockage

- **100 % local :** Comme vos notes en Markdown (`.md`), un fichier `.canvas` est un simple fichier texte (au format JSON) enregistré directement dans le dossier de votre coffre sur votre disque dur. Rien n'est envoyé dans le cloud d'Obsidian ni ailleurs.
- **L'exception des pages web intégrées :** Si vous glissez un lien internet (une page web ou une vidéo YouTube) dans votre Canvas, Obsidian chargera cette page depuis internet pour l'afficher. Le reste de votre tableau, lui, reste strictement hors ligne.

Quand est-ce que cela peut partir sur GitHub ?
Un fichier Canvas n'est envoyé sur GitHub **que si vous l'avez configuré volontairement**, par exemple :

- Si vous utilisez un plugin communautaire comme **Obsidian Git** pour sauvegarder et synchroniser votre coffre.
- Si vous avez vous-même initialisé un dépôt Git dans le dossier de votre coffre pour le synchroniser manuellement.

_Note : Si vous utilisez GitHub pour sauvegarder votre coffre, gardez en tête que les fichiers `.canvas` sont au format JSON. Ils sont tout à fait compatibles avec Git, même si la lecture des modifications (les « diffs ») y est moins lisible que sur une note classique._

Si vous utilisez déjà **Git** ou **GitHub** pour synchroniser votre coffre, dites-moi si vous souhaitez savoir comment gérer proprement les fichiers `.canvas` (ou comment les exclure via un fichier `.gitignore` pour qu'ils restent strictement locaux).

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

GitHub

**Si votre coffre Obsidian est synchronisé avec GitHub, vos fichiers `.canvas` y seront envoyés automatiquement comme n'importe quelle autre note**, sauf si vous demandez à Git de les ignorer.
Voici comment gérer vos fichiers Canvas selon votre objectif :

1. Les laisser se synchroniser (recommandé pour la sauvegarde)

- **Comment ça marche :** Un fichier `.canvas` est un simple fichier texte (JSON). GitHub le sauvegarde et en conserve l'historique sans problème.
- **Visualisation :** Sur l'interface web de GitHub, vous ne verrez pas le rendu visuel du tableau blanc, uniquement le code brut (coordonnées des cartes, textes et liens). Il faudra ouvrir le fichier dans Obsidian pour revoir votre schéma.
- **Attention aux conflits :** Évitez de modifier le même Canvas simultanément sur deux appareils différents avant de synchroniser, car fusionner deux fichiers JSON manuellement dans Git est fastidieux.

2. Les garder strictement en local (via `.gitignore`)
Si vous utilisez Canvas uniquement comme brouillon temporaire et ne voulez pas encombrer votre dépôt GitHub :

3. Ouvrez le fichier `.gitignore` situé à la racine de votre coffre Obsidian (ou créez-en un s'il n'existe pas).
4. Ajoutez simplement la ligne suivante et enregistrez :

text

```
*.canvas
```

Utilisez le code avec précaution.

_Note : Si un fichier `.canvas` a déjà été envoyé sur GitHub par le passé, ajouter cette ligne ne le supprimera pas du dépôt ; cela empêchera uniquement l'envoi des nouveaux fichiers._

Souhaitez-vous savoir comment **retirer un fichier `.canvas` déjà présent** sur votre dépôt GitHub, ou avez-vous besoin d'aide pour **créer le fichier `.gitignore`** ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

je vais essayer d'installer github

Pour synchroniser votre coffre Obsidian avec GitHub, ==**la méthode la plus simple consiste à installer le logiciel** [Git](https://git-scm.com/book/fr/v2/D%C3%A9marrage-rapide-Installation-de-Git) **sur votre ordinateur, puis à utiliser le plugin communautaire « Git » directement dans Obsidian.**==
Voici les grandes étapes pour tout mettre en place :

1. Préparer GitHub et votre ordinateur

- **Créer un dépôt privé :** Connectez-vous sur [GitHub](https://github.com/) et créez un nouveau dépôt (_New repository_). Pensez bien à le mettre en **Privé** (_Private_) pour que vos notes restent confidentielles.
- **Installer Git :** Téléchargez et installez [Git](https://git-scm.com/) sur votre ordinateur (laissez les options par défaut lors de l'installation).

2. Lier votre coffre à GitHub

- **Cloner le dépôt :** Utilisez [GitHub Desktop](https://desktop.github.com/) (l'interface visuelle la plus simple pour débuter) pour « cloner » votre nouveau dépôt vide dans un dossier sur votre ordinateur.
- **Placer vos notes :** Déplacez le contenu de votre coffre Obsidian actuel dans ce nouveau dossier (ou ouvrez directement ce dossier comme un coffre dans Obsidian).

3. Automatiser dans Obsidian

- Allez dans les **Paramètres** d'Obsidian > **Modules complémentaires** (_Community plugins_).
- Désactivez le mode restreint, cliquez sur **Parcourir** et installez le plugin nommé **Git** (anciennement _Obsidian Git_).
- Activez-le, puis réglez l'intervalle de sauvegarde automatique dans ses options (par exemple toutes les 10 ou 15 minutes).

_Note : Si vous utilisez Obsidian sur téléphone ou tablette, la synchronisation GitHub est beaucoup plus complexe à mettre en place que sur ordinateur._

Pour que je vous guide pas à pas avec les bonnes commandes, dites-moi :

- Votre **système d'exploitation** (Windows, Mac ou Linux)
- Si vous souhaitez synchroniser uniquement sur **ordinateur** ou aussi sur **mobile**