---
{"dg-publish":true,"permalink":"/prive2/aide-memoire/obsidian/stat-visites-site2/","dg-note-properties":{}}
---

**L'offre gratuite d'**[Umami Cloud](https://cloud.umami.is/) **a été limitée à 1 seul site web par compte (« Website limit reached »).**
vous pouvez simplement **utiliser le même identifiant data-website-id sur vos deux sites**.

- **Umami ne bloque pas les visites venant d'un autre domaine :** Le champ _Domain_ dans Umami sert uniquement à titre indicatif dans votre tableau de bord.
- **Vous distinguerez facilement vos deux sites :** Dans le rapport **Pages** d'Umami, les adresses complètes (ou les titres des pages) s'affichent, et vous pouvez filtrer par nom d'hôte (**Hostname** : lejardin-omega.vercel.app vs lac-de-memoire-jade.vercel.app) en un clic dans le tableau de bord Umami.

**Les 2 étapes immédiates sur le dépôt GitHub de « Le Lac de Mémoire » :**
1. **Modifiez vercel.json à la racine du dépôt :**
- Ajoutez les deux règles /stats/script.js et /stats/api/send en haut de "routes" (en complétant bien avec cloud.umami.is/script.js et api-gateway.umami.dev/api/send comme sur _Le Jardin_).
1. **Collez exactement la même ligne dans src/site/_includes/layouts/index.njk et note.njk** (juste avant </head>) :
html
<script defer src="/stats/script.js" data-website-id="a311797a-2a6e-4560-b6ab-a6606b2acef5"></script>