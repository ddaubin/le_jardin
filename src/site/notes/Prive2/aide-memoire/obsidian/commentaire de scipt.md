---
{"dg-publish":true,"permalink":"/prive2/aide-memoire/obsidian/commentaire-de-scipt/","dg-note-properties":{}}
---

est ce que je peux desactiver une ligne de script en la mettant en commentaire ?
**Oui, tout à fait.** En HTML (dans vos fichiers index.njk et note.njk), il suffit d'encadrer la ligne de script avec les balises de commentaire **<!--** et **-->**.
Le navigateur ignorera alors complètement le script sans que vous ayez besoin de le supprimer, ce qui vous permet de le réactiver très facilement plus tard.
**Exemple concret :**
- **Ligne active :**
html
script defer src="/stats/script.js" data-website-id="a311797a-2a6e-4560-b6ab-a6606b2acef5"></script
Utilisez le code avec précaution.
- **Ligne désactivée (en commentaire HTML) :**
html
<!-- <script defer src="/stats/script.js" data-website-id="a311797a-2a6e-4560-b6ab-a6606b2acef5"></script> -->
Utilisez le code avec précaution.

**Bon à savoir :**

- **Dans un fichier .njk (Nunjucks),** vous pouvez aussi utiliser **{# ... #}** ({# <script ...></script> #}). La différence est que le commentaire HTML (<!-- ... -->) reste visible si quelqu'un inspecte le code source de la page, alors que le commentaire Nunjucks ({# ... #}) est totalement retiré avant même l'envoi de la page au visiteur. Les deux désactivent parfaitement le script.
- N'oubliez pas d'enregistrer (**Commit changes**) sur GitHub pour que Vercel mette à jour la page.