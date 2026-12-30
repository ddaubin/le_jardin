---
{"dg-publish":true,"permalink":"/prive/09-windows11-aides/01-obsidian/fond-speciaux-et-cadrage/","tags":["aide-memoire"],"dg-note-properties":{"tags":["aide-memoire"]}}
---


# Mon pense-bête : Obsidian, GitHub & Vercel

*Toute la technique (GitHub, Vercel, chiffrement StatiCrypt, indexation) est automatique. Au quotidien, tout se passe uniquement dans Obsidian.*

---

## 1. Publier une note sur le site
1. Tout en haut de la note (avant tout texte), ajouter le bloc de propriétés :
```yaml
---
dg-publish: true
---
```
2. Ouvrir la palette de commandes (`Ctrl + P`) et lancer **Digital Garden: Publish Single Note**.
3. Attendre environ **40 secondes** que Vercel mette le site à jour en ligne.

---

## 2. Protéger une note par mot de passe
* **Comment faire :** Ranger simplement la note dans le dossier **`Prive`** à la racine du coffre, avec `dg-publish: true`.
* **À savoir :**
  * Le navigateur mémorise le mot de passe après la première saisie (fausse alerte normale si la page s'ouvre directement ensuite).
  * Pour vérifier que le verrou fonctionne : ouvrir la page en **navigation privée** (`Ctrl + Shift + N`).
  * Pour changer le mot de passe un jour : aller sur **Vercel** > Projet > *Settings* > *Environment Variables* > modifier `STATICRYPT_PASSWORD`, puis faire un *Redeploy* dans l'onglet *Deployments*.

---

## 3. Habiller une note (Fonds spéciaux)
Ajouter ces lignes dans le bloc `---` tout en haut de la note :

* **Fond marbré (sur Obsidian ET sur le site web) :**
```yaml
---
cssclasses: fond-marbre
dg-content-classes: fond-marbre
dg-publish: true
---
```

* **Fond parchemin uni :**
```yaml
---
cssclasses: fond-catalogue
dg-content-classes: fond-catalogue
dg-publish: true
---
```

---

## 4. Placer et dimensionner les images
Ajouter `|position` (et éventuellement `|taille` en pixels) après le nom de l'image :

* **À droite :** `![[mon-image.jpg|right]]` ou `![[mon-image.jpg|right|300]]`
* **À gauche :** `![[mon-image.jpg|left]]` ou `![[mon-image.jpg|left|300]]`
* **Au centre :** `![[mon-image.jpg|center]]` ou `![[mon-image.jpg|center|500]]`

---

## 5. Options utiles en haut d'une note (`---`)
* **Changer le titre affiché sur le site (sans renommer le fichier) :** `title: Mon joli titre`
* **Cacher la note du menu de gauche (tout en la laissant publiée) :** `dg-hide: true`
* **Définir la page d'accueil (une seule note par site !) :** `dg-home: true`

---

## 6. Rappel d'architecture de mes deux sites
* **Site 1 (`le_jardin`) :** Dépôt GitHub `ddaubin/le_jardin` → Projet Vercel `lejardin-omega`
* **Site 2 (`lac-de-memoire`) :** Dépôt GitHub `ddaubin/lac-de-memoire` → Projet Vercel `lac-de-memoire-jade`
