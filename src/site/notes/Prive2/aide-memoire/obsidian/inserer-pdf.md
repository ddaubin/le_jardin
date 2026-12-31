---
{"dg-publish":true,"permalink":"/prive2/aide-memoire/obsidian/inserer-pdf/","dg-note-properties":{}}
---

j'ai créer plusieurs armoires dans github dont une pour engrangé des pdf dans obsidian je mettrait la commande de type <details open> <summary><strong>📄 2010 01 MAIN x</strong></summary> <br> <iframe src="https://docs.google.com/gview?url=https:/lejardin.github.io/archives-pdf/2010 01 MAIN x.pdf&embedded=true" width="100%" height="700px" frameborder="0" loading="lazy" title="2010 01 MAIN x"> </iframe> </details> que dois je faire

Pour que ce système fonctionne, **tu dois activer GitHub Pages sur ton dépôt (`archives-pdf`) et corriger la syntaxe de ton URL** (le double slash et les espaces).
Voici les étapes précises à suivre :

1. Activer GitHub Pages sur ton dépôt
Pour que ton URL `lejardin.github.io/...` soit accessible sur le web et lisible par la visionneuse Google :

- **Rends le dépôt public.** La visionneuse Google (`docs.google.com/gview`) ne peut pas accéder aux dépôts privés (sauf si tu as un compte GitHub Enterprise).
- **Active** [GitHub Pages](https://docs.github.com/fr/pages)**.** Va dans l'onglet **Settings** de ton dépôt `archives-pdf`, clique sur **Pages** dans le menu de gauche, puis sous _Branch_, sélectionne `main` (et `/ (root)`) et clique sur **Save**.
- **Attends quelques minutes.** Une bannière apparaîtra en haut de la page pour te confirmer que ton site est publié à l'adresse `https://github.io`.

2. Corriger le code HTML pour Obsidian
Ton code actuel contient deux erreurs qui empêcheront le PDF de charger : il manque un `/` après `https:` et les espaces dans le nom du fichier doivent être encodés (`%20`).


3. Bonnes pratiques pour tes prochains ajouts

- **Évite les espaces et les accents.** Renomme tes fichiers sur GitHub avec des tirets ou des underscores (par exemple `2010-01-MAIN-x.pdf`) pour éviter d'avoir à taper `%20` à chaque fois dans tes liens.
- **Respecte la casse (majuscules/minuscules).** Les serveurs GitHub sont sensibles à la casse : si ton fichier s'appelle `MAIN.pdf` sur GitHub, écrire `main.pdf` dans Obsidian provoquera une erreur 404.
- **Utilise l'intégration native en alternative.** Si la visionneuse Google met du temps à charger ou affiche parfois une page blanche (un bug fréquent de `gview`), tu peux afficher le PDF directement via le lecteur intégré d'Obsidian en remplaçant simplement l'URL par `https://github.io` dans l'attribut `src` de ton .



L'onglet **Settings** (avec une icône d'engrenage ⚙️) se trouve ==dans **la barre de navigation supérieure de ton dépôt, tout à fait à droite**, juste au-dessus de la zone coupée en haut de ta capture d'écran==.


1. **Clique sur `Save`.** (Ignore la section « Visibility / GitHub Enterprise » en dessous, tu n'en as pas besoin puisque ton dépôt est déjà public).
2. **Patiente 1 à 2 minutes**, puis actualise la page (`F5`).
3. **Vérifie la bannière en haut de la page.** Un encadré apparaîtra avec le message : _« Your site is live at `https://github.io` »_.

Une fois cette bannière affichée, tous les fichiers que tu ajouteras dans ce dépôt seront accessibles en ligne à cette adresse de base.
Par exemple, si tu ajoutes un fichier nommé `2010-01-MAIN-x.pdf` dans ce dépôt, ton code dans Obsidian sera :



Parfait, **ton site GitHub Pages est bien actif et en ligne** à l'adresse `https://github.io` !
Tu peux maintenant utiliser cette URL de base dans Obsidian. Il te suffit d'ajouter le nom exact de ton fichier PDF juste après le dernier `/` (en remplaçant d'éventuels espaces par `%20`).





je veux créer un sous dossier 2010 et comment je charge mon ficier pdf dedans ?

1. Créer le dossier `2010` et charger le fichier

2. Retourne sur la page principale de ton dépôt `pdf_webp` (clique sur l'onglet **`<> Code`** en haut à gauche).
3. Clique sur le bouton **`Add file`** puis sélectionne **`Upload files`**.
4. **Glisse ton fichier PDF** depuis ton ordinateur dans la zone centrale (ou clique sur _choose your files_).
5. **Astuce pour créer le dossier `2010` :** Sur GitHub, l'interface de _glisser-déposer_ (`Upload files`) ne permet pas de taper un nom de dossier directement si tu n'as pas déjà glissé un dossier depuis ton PC.
    - **Solution simple sur ton PC :** Crée un dossier nommé `2010` sur ton ordinateur, mets ton fichier PDF à l'intérieur, puis **glisse directement le dossier `2010` complet** dans la page GitHub (`Upload files`).
6. Descends en bas de la page et clique sur le bouton vert **`Commit changes`**.

---

2. Mettre à jour ton lien dans Obsidian



ca a marché avec cette ecriture : src="https://docs.google.com/gview?url=https://ddaubin.github.io/pdf_webp/2010/2010%2001%20Loiseau%20PB%20MAIN-c.pdf&embedded=true"

Super nouvelle, **tout est parfaitement configuré et fonctionnel** ! Tu as maintenant la structure exacte pour archiver et afficher tous tes PDF.
Pour tes prochains ajouts, voici le récapitulatif de ta méthode validée :

1. **Dépôt GitHub :** `ddaubin` / `pdf_webp` (avec GitHub Pages actif).
2. **Organisation :** Tu ranges tes fichiers dans des sous-dossiers par année (ex. `2010/`, `2011/`, etc.).
3. **Intégration Obsidian :** Tu remplaces simplement l'année et le nom du fichier dans ton modèle (en gardant `%20` à la place des espaces).


Si tu veux aller plus vite pour insérer ce code dans Obsidian, dis-moi si tu souhaites que je te prépare un **modèle automatisé** (via le plugin **Templater**) qui te demandera juste le nom du fichier et l'année pour générer le bloc complet
<details open>
  <summary><strong>📄 2010 01 Loiseau PB MAIN-c</strong></summary>
  <br>
  <iframe 
    src="https://docs.google.com/gview?url=https://ddaubin.github.io/pdf_webp/2010/2010%2001%20Loiseau%20PB%20MAIN-c.pdf&embedded=true"
    width="100%" 
    height="700px" 
    frameborder="0" 
    loading="lazy" 
    title="2010 01 Loiseau PB MAIN-c">
  </iframe>
</details>

