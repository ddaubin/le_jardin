---
{"dg-publish":true,"permalink":"/prive/09-windows11-aides/01-obsidian/password/","dg-note-properties":{}}
---


# 🔒 Protection par mot de passe des pages privées (StatiCrypt + Vercel)

## Principe général
* **Usage quotidien dans Obsidian :** Aucun réglage ni code dans les notes. Il suffit de ranger la note dans le dossier **`Prive`** (avec `dg-publish: true` comme d'habitude) et de la publier.
* **Sécurité :** Les pages du dossier `/prive/` sont chiffrées en **AES-256** lors de la construction du site sur Vercel grâce à **StatiCrypt**. Ni le texte ni le mot de passe ne sont lisibles dans le code source.
* **Référencement :** Les pages `/prive/` sont invisibles pour les moteurs de recherche (`noindex, nofollow`).

---

## 1. Mot de passe secret (Vercel)
* **Emplacement :** Vercel → Projet `le_jardin` → **Settings** → **Environment Variables**
* **Nom de la variable (`Key`) :** `STATICRYPT_PASSWORD`
* **Valeur (`Value`) :** *(le mot de passe secret enregistré sous cadenas — à modifier ici si besoin de changer le code)*

---

## 2. Configuration du chiffrement (`package.json`)
* **Fichier sur GitHub :** `package.json` (à la racine du dépôt `ddaubin/le_jardin`)
* **Dépendance ajoutée dans `"devDependencies"` :**
```json
"staticrypt": "^3.5.4",
```
* **Ligne `"build"` dans `"scripts"` (chiffrement de `dist/prive` + interface en français) :**
```json
"build": "npm-run-all get-theme --parallel build:* && staticrypt dist/prive/* -r -d dist/prive --short --template-title \"Page protégée\" --template-instructions \"<a href='/' style='color:#16a34a;text-decoration:none;'>← Retourner à l'accueil du jardin</a>\" --template-placeholder \"Mot de passe\" --template-remember \"Se souvenir de moi\" --template-button \"OUVRIR LA PAGE\"",
```

---

## 3. Blocage des moteurs de recherche (`pageheader.njk`)
* **Fichier sur GitHub :** `src/site/_includes/components/pageheader.njk`
* **Bloc ajouté tout en bas du fichier :**
```html
{% if page.url and ("/prive/" in page.url) %}
<meta name="robots" content="noindex, nofollow">
{% endif %}
```

---

## Notes d'utilisation pour les visiteurs
* Cocher la case **« Se souvenir de moi »** lors de la première ouverture permet de naviguer librement entre toutes les pages du dossier `/prive/` sans retaper le mot de passe.
* Le lien **« ← Retourner à l'accueil du jardin »** permet de quitter la page protégée sans connaître le code.
