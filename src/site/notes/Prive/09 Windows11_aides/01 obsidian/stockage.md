---
{"dg-publish":true,"permalink":"/prive/09-windows11-aides/01-obsidian/stockage/","dg-note-properties":{}}
---


1. Les limites sur GitHub (le stockage)

[GitHub](https://github.com/) est conçu pour du code et du texte, pas comme un disque dur en ligne. [[1](https://github.com/orgs/community/discussions/163746), [2](https://uxdev.org/blog/github-free-plan-limits/)]

- **Taille recommandée du dépôt :** **1 Go maximum** pour un fonctionnement fluide (avec un plafond technique à **10 Go** avant blocage).
- **Taille par fichier (photo) :** **100 Mo maximum** par image (au-delà, GitHub refuse l'envoi).
- **Ce que cela représente :** Avec des photos compressées pour le web (environ 200 Ko chacune), **1 Go permet d'héberger environ 5 000 photos**. En revanche, avec des photos brutes de smartphone (5 Mo chacune), vous atteindrez la limite dès **200 photos**. [[1](https://docs.github.com/en/repositories/creating-and-managing-repositories/repository-limits), [2](https://github.com/orgs/community/discussions/163746), [3](https://github.com/orgs/community/discussions/188694), [4](https://uxdev.org/blog/github-free-plan-limits/)]

2. Les limites sur Vercel (l'affichage aux visiteurs)

Le plan gratuit (_Hobby_) de [Vercel](https://vercel.com/) impose surtout des limites de trafic mensuel. [[1](https://flexprice.io/blog/vercel-pricing-breakdown)]

- **Bande passante :** **100 Go par mois** de données transférées aux visiteurs. [[1](https://vercel.com/docs/limits/fair-use-guidelines), [2](https://flexprice.io/blog/vercel-pricing-breakdown)]
- **Stockage des déploiements :** **10 Go maximum** (Vercel garde en mémoire vos dernières mises en ligne, mais supprime automatiquement les plus anciennes pour libérer de la place). [[1](https://vercel.com/changelog/hobby-projects-now-retain-fewer-deployments-to-free-up-storage)]
- **Ce que cela représente :** 100 Go de bande passante correspondent à **plusieurs dizaines de milliers de visites** par mois sur un site de notes classique. Si ce quota est dépassé, Vercel suspend temporairement l'affichage du site jusqu'au renouvellement mensuel, sans jamais vous facturer. [[1](https://vercel.com/docs/limits/fair-use-guidelines), [2](https://flexprice.io/blog/vercel-pricing-breakdown)]

Comment éviter d'atteindre ces limites ?

La règle d'or consiste à ne jamais envoyer de photos brutes sur GitHub :

- **Compresser les images dans Obsidian :** Vous pouvez installer un plugin gratuit dans Obsidian (comme _Image Converter_ ou _Paste Image Rename_) qui redimensionne et compresse automatiquement chaque photo au moment où vous la collez dans une note.
- **Héberger les médias lourds ailleurs :** Si vous prévoyez de publier des centaines de photos haute définition ou des vidéos, il vaut mieux les stocker sur un hébergeur dédié gratuit (comme Cloudflare R2 ou Imgur) et simplement coller leur lien dans vos notes Obsidian.

Si vous souhaitez protéger votre quota dès maintenant, je peux vous indiquer :

Les **réglages exacts** pour compresser vos images automatiquement dans ObsidianComment **vérifier le poids actuel** de votre dépôt sur GitHub

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABEAAAARCAYAAAA7bUf6AAADDElEQVR4AYRTaUhUURT+3p1Rx7FlXAhacAsKTTT/tEC5h2lZmfjHFlETl9TEwDCldSTMEq00NIOIKHI0DSXEJc1dM/pTLmX5I9NQZ+xHOo4zz9e9lxyssC7v3Hfvud/53nfPOY9Iy4YoipJOp5M0VTVSTHyStNsnQNrq4S3t2usvRcclSBWaakmr1UoMJy0bBMtGT28fPDx2IjMrG23tHZicnILJZMLU1DQ6OruQmZ2DLe47+NmyMJhJnjzVICklHURBQAiBIAh/mYwQWNvIkZaRiYrKZ2Yesri4iI6ubqivXYfRJCLtdBKcnZygn5/H3OwcB7L33JwemzZtxNn0NMhkMlzNzaOKOsHiiU43g8ioWMwbDFhja0tJElFbrUF9bQ3aXjbgVVM92lsaUVejwYvnVUhNToC9wzr6ET3CIo5Bq9WBtLS2wdpKBkLlm0SRMkuwtlbAY5sbNm92wYYN6+Hq6gzv7V5QKpWg+eR5YhLtVDZoaGwGqW9s4jkwLCzgeORRWFlZsvMVjV3lZFQkVWKAXC5HZ3cPyODQEA9YMJoQfuQQJ+SOFSZBEBC6PxiWFhYcMTQ8DJ4TtpPTZFlZ/lsFwzFjCpYUj09MgNjaqpgfBqMRY2Nf+fp/0/T0NKZ03zlMpVKBeHl6QqLb1TZK3C0rh5GS0e2KD+1WlJSWY+0qJce4u7mDBAb4QaT94ezkiN7X/bhRUIQPH0c44M9p5NNnFN4uRkNTM+8VI+1mX989lMTPBz9mZuHs6IiSWwUoKbuPA4cjcCohGXq9nvMwdeeychASFo47JaVgalipv03oELIvCITdqbLqIVpaW9H/5i2Ki24iPi4GKcmJUCgUnIQl0p9+bJZ2LVszpwWtTl3NYzg42LOKEvj5+uBCznnce/AIg4NDcKFtb29nx/8dFiAIAix/VY4pkNH+yDiTgqBAf0YAwkDMYqJPID/3EtRX8hGbkIqBwQHm/s1EcRFfRseRp77M1S4dmkmYIzQkGO8H+lCYr4ariwtzmY0lXn0xC6Oj7xB2MNTsZ4ufAAAA//89RD3FAAAABklEQVQDAPwmQxn5LUwlAAAAAElFTkSuQmCC)

![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABEAAAARCAYAAAA7bUf6AAADPUlEQVR4AXxSa0hUQRT+Zu4+dNfV3WzTHvZQ+1GYlVFmJkH0pIhAkh5kUf2wCDKSHhipSSRkkRVSKUkQPaykgsoyCgrzVWpaouKKJq2xPldtd9v13tvM9VEKNsy5c+53vvPNzJlDMW7Ismzq7/0dW/fJdrvizU9LyXOrWFZobakptb3o6XTuYfGZ41IwRoQRFrU22hvSd5flX0qojs85XRN862wtzU2tnZV1qGrjqc3FeRVvrXWMd+BfoVERFtiTf7W+Mi221Nxjc1KqZjQCEEpACIGgJZCIRLKP1uqzEitzertcmRgeiggTWPTwWkPeq7xWojUKUKkoJFFWTBxkKzNZkiEzTG9S4evHTtw4WXOM5R3hOpQ5pg6r4/XLmy2Eqgmit07FuccrEbHOjOVbArHtaCjWxgchJMIPKXdXICEjHBITbazuQeF9y2WWH0YH7O7VmQmf/VU6AsiA1luAKcALB9MXY39yONbvCEbc4Xk4kR2J6SE+8PZRQ2Y8QUVw50wj2ix9cbStyb6lu91F+d1lCQgKNeB/wzxdJ2l1gkLx8hPQ8q1vF3X2SSspLyKDDSY1wiLNzJt46n3VdNpsH4UgsOt3WV1zqNspzeZF46haI0BgReX+RCYIRNZqVOxCQ4x+u5tQKqANrBwc+jXggaPfw90JzeMWid3uGs4A1BoK6m1U1RF5CHO7RLDGAnve0Z3GqxXlt8D2wzEKT5mm66SBs3QPKKUyr3bEqgBYKu3I2F9Oyora4RjwKGKDHglfim3IPl6Nh5lNoMLQpi67CP8ZXo+oOVD/bmfyXIezT8RAvxtJuUvQUNKLeykN/CkVNmVd++RKM6o/2KDRUeUU7LQIWeaHhdFTCigh5HvMppmJ4TGT0VTVCw0r7oV3MThfFA29YejZ+M5r9s6A6FbylY9xkhZJV5YUsJ+3iiwTyt2XFnYxOMyI1G2leHqjCc9yLCz+d3r7qFgzyrxe8PXTID5lXqHeVxvLckVFhFON/l5JJ3KXJm5PDsX7B1bUl/dweIw5ukUEzTcgLT+qIDwqYONIcFSEA0w1a8P2kAUZL1ekH7kW0cyxEVscHdCR+jTy+pm8qHU6gyZuBOfrHwAAAP//zez4RQAAAAZJREFUAwC0lkeF/wbYjAAAAABJRU5ErkJggg==)

![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABEAAAARCAYAAAA7bUf6AAAB80lEQVR4AZyTz0tUURTHv++8ea+xpKJx0zZXZTUEE7mJFkotBsPERRQoRDAUrdpFTViLgimkrVQ6QQQFRYxBRKt+gJkrHWFEN+IfIIr44zlz7/Hc93Rm8I0DzuN+3j33vHO+95zLfdQc72o7cqF74mh7D++f7qmDiavnyI7aWcuiBBp66Ixr2yPEzAmtFRqGdVxENJjDaF0SYUEZihV7e8PqHKrVRUkSTx0/hgqxKjvwyxGUU8kkKF9dw9ilooeHN5MYz70LGJXZYNYyj30dxo1rV+CtLgfxsqFfCTNDm5a0xiGl4LDC0OtsTQaev8KTwWHQgaZKJWVLjMMrG/iezaC3J4nOjoshTredRObDN6w7jkRXBqG0CYPeWMWljvPIzy3g1/88fk9M+xRm59F6ohUtsRYMvv0IS2q3VNHPMXkGcQWKFHGQ+zuOOwMvkXr8Aql0Bqm7T7FWVFDS4tCb98j9GBMRO0ioepdFjI8iLsiNIhJtAknJ6Ue30ZvsxKcvo3g28hlOrNmEhSCW0najPA9d8bO4n+rHzz//0PcgAw+M3XE7awrJioMihJmFebRfvo6+e2mpzBUvC7VHTRETOre4BMOy3Fyzroe0o6TMMPIvwEfuDsvB1oNYq7xWGo0i+QURcfth8WS9cvf6ZllcYG3f2gIAAP//WE1FaAAAAAZJREFUAwBcTbHNV/DkEwAAAABJRU5ErkJggg==)

+ 6

- [](https://github.com/orgs/community/discussions/163746)
    
    ![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAA8AAAAPCAYAAAA71pVKAAACj0lEQVR4AXRSW0iUQRT+ZnY3jSUzhcx0K0nNS/TghXRTH7QopAyC6sEiSbeLGkWIFSqGIRmiZD5ERVIkXlJTIVPUXC2TQiXb1eoxyXXVxdaH36J195/mH2TR0MPMnDPnO985hzlD2QpZXPzN+gfesZsFxUyflMLC90Wx+MRklnejgPUZ+5kkSSuiGaNYFqt1BpkXLiPDkI3GpmbMzs3B4VjCnM2GltZ2ZF7MRUbWJShxyxQI8pRlGqnHT2HMZIZGreYYASGEa7i1SqWCyTyBYyfTYZm2QhEqSYvIuXqdV5iF4fw5tDXXI2hnIGzTk/D19RVaF+CH1qY6FN7Kg9Uyhewr1yBJEujw6CjM4xOQGYNOp0NEeBh6ujpgt9vxadAotLG3G3sjI+C/zR9LThfGTOP4MPQRtLunD+BED8+NCNsTqnQDSqm7XUKIuIOLTheIzV6boFZR9A8OgQ68HxTggbhYkZ3HrLtCQ4KRlKDnOMHI8AjowoKdXwBPDw93NeFY4yCEQKNR8zjAOjMD6u3tLcLm53/B6XQKe72DD5mP0CZgH58toEmJCZBlhpHPY3hS84zbsgD/P2RZRm19I77wx1KSREdFgR45lII/fx04kXYUd8oqcbe8El+/fYfL5RJ8hWQyj6Oiqhr5BbehogQuXuzwwWTQ2Jho6PfHYPKnBZ3tjXjT2YWS0rJVHRQVFeLR46fQem4QSSMjwqCPjwPVarWoqizH1OQPvO7oQmlJMf8M+fxhNKIyVcbGLUKISOiz1Q8Pq+/Di4+Mcj8CA7ajof4Fet8akZp2Grk52Yp71VY+R1DQLryqe44dfN4KKMiKERK8G20tDXhZV4Msg0FxuXf6mbN4UHEPzQ21bqIC/gMAAP//9WYizQAAAAZJREFUAwDtnRTE1RsI1AAAAABJRU5ErkJggg==)
    
    GitHub
    
    Can Github repo be used as a free storage space? #163746
    
    GitHub is primarily meant for code and version control, not general file storage. larger than 100 MB
    
    ![](data:image/png;base64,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)
    
- [](https://docs.github.com/en/repositories/creating-and-managing-repositories/repository-limits)
    
    ![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAA8AAAAPCAYAAAA71pVKAAAC6ElEQVR4AWxQS0iUURT+7v3nXePMONlDK41Kq0VYmElaRotqY2JIgYsoKtSCyFJIcxEuXFgmFNrDUklEcKEYMUgKEQkqWqKW73R0fOs04zimM+P/3+78VLjwwL333HO+7zsPinXGGNPaRpfif3Qs5Hc0Tve11E+JbQ3TQ33t9rKZMVeCw8GM6+D4T+bEsNE+x8eKRz2NhVe/Zb/M6TlQmtdDS3O79xWmfr329FZn3VjvXA/HRf0TkMk8ENZUY214ntEVN9LpUioCAKoEFGoCquJHA9hnV4Xie107a18P1nB8DLhR7mjHBpyVljJrxNIvH3Yf1sMxuMY8DgnucYktT4v8FZnBrGZMJMzyxrrne9u8xeViZjphdUdXPxk4vjjvxapdxJ3CI3g7dAb5lhMo6TqNouZTeNYej8eWeHjnAEKB4vRug33KeYG67J5zQ60upcBblFYYBAWF3qgmwWF6GALVJChYB/N2LWGMQb9VAUIAL0RqG3Kn05VFXxLVAaKX4djlIASYVNjIBIGQ60UH2cqCKO9jcdITRX1uFi6JDGurEvZGGrgyl96IzWMhezYTn4cBHOJweAilajJC+Uelo2iqtEGSeBIbGvtUNw6tSZCTarVCogFm1RdIBKKPYbZ3FZ/f+wUgyYh1V3frvNRUNgnlJsoLE2zbrR2m+kBlrd6gWouINuFuRSTe5fajIK2NTo+5ZYFllw8l2Z14kdUlEA2vwgU9DsaMwZpyuilQ33wlL2Kmv8UJ68AiMl4dkU4m7mR8y3wYQKMTsMbn9HdGCIGPa17K2bsSelBfTU0m4oyM256UcDts9EPROJsYdhNdgALEvwhehQqUmXdpJT/ZuyQhNnnHbMzZkDSjUWOjPA9CSMfF1PCUB9VHnbUFP1l5Zj/fgdy1P819hiWbyJLv7/uddDM8a0uwtpJzJJksI4C20ENB+3Nro25kVh1tVakFmU148+dTQocf1kflxCaGHDLv0FT9xeMPAAAA//9bokG5AAAABklEQVQDAB1WTBA9W6ZDAAAAAElFTkSuQmCC)
    
    GitHub Docs
    
    Repository limits - GitHub Docs
    
    Here are some maximum limits for repository size: * **On-disk size** 10 GB * **Directory width** 3,000 * **Directory depth** 50 * ...
    
- [](https://flexprice.io/blog/vercel-pricing-breakdown)
    
    ![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAA8AAAAPCAYAAAA71pVKAAAB00lEQVR4AZSSTUhUURTH//fMvNFGSSMoShCpfVFmNQWFBIJtKlsIbdpFEUQQ0So3tYg2NVHkSnFUEBURF+JSxYULcSEuREVBVNyoODrim/fOvZ77xhHe6MJ53N89H5xz7nn3XDpX23Cv4v6L5QuJJnNWKhNNq+W3Gh5RzCnrIaVqUMSngKpoabyTDPs17HsoFu1zNRUeaIyBYQ/wXYBdGDcTSKtbFMxxCjEzbILWGsw+LjoGPT8+YyyVxFhHEuPd/wJpdcvt61ehNQsacrIRhaWABiT5WeMTlJ+vRDqzH2JnN4OuvkFMzi5KrBGC5FwX2j3AnerLaH76GBHFJ5iYmkbr0CgoVpJLkJ20n4XlSkUczxvrMTe3jPmFlYDtPRcP79aBKIqO1ABY7sLG5pG2pYSs9XQGX5JtePvtl/Abb963ICr+A9fFx0/fsZr1oJQMSXz5dZysKIJISWkOJ4a/f77iQd0NvPzQgpnNrXx8SErbnrQd5lpZHInam0j+T2Gkfzi4HO2HY6xNoVJHxtJuGvXN7/CzvRexqktH3pOCjMy3EBbfnsw/Kw9Ce7KLXRhjbZLntCaDRtEY3iAi55UyZkVpA8U6QH4SltN8ZGOgN5TjvD4EAAD//yeYJ+cAAAAGSURBVAMA0BdxXN2mMmoAAAAASUVORK5CYII=)
    
    Flexprice
    
    Vercel Pricing in 2026: Plans, Credits, and What You'll Actually Pay
    
    Vercel free plan includes 100 GB of Fast Data Transfer a month. Hobby ships more than it used to: DDoS mitigation, Fluid compute a...
    
    ![](data:image/png;base64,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)
    

Tout afficher

Si je compense une photos cela libérer t il de la place ou les photos anciennes resteront elles dans poubelles github et obsidian comme le fait thebrain?

14 décembre 2026

==**Non, compresser une photo déjà publiée ne libère pas automatiquement de place sur GitHub : l'ancienne version lourde reste conservée dans l'historique.**==

Contrairement à une corbeille classique que l'on vide (comme sur Windows ou dans _TheBrain_), GitHub utilise un système de contrôle de version (Git) qui garde en mémoire **chaque modification effectuée depuis la création du site**.

Voici exactement ce qui se passe dans Obsidian et sur GitHub :

1. Dans Obsidian (sur votre ordinateur)

- **Compression directe :** Si vous utilisez un plugin qui compresse et remplace l'image, l'ancien fichier lourd est supprimé de votre dossier OneDrive (il va dans la corbeille de votre ordinateur ou de OneDrive, où il est effacé définitivement au bout de 30 jours).
- **Libération locale :** Sur votre PC, la place est donc bien libérée immédiatement.

2. Sur GitHub (en ligne)

- **L'effet « mémoire infinie » :** Lorsque vous publiez la nouvelle version compressée de la photo, GitHub l'ajoute _par-dessus_ l'ancienne. L'image lourde d'origine reste stockée en arrière-plan dans l'historique des versions (les _commits_).
- **Conséquence sur le quota :** Si vous remplacez une photo de 5 Mo par une version compressée de 200 Ko, votre dépôt GitHub pèsera désormais **5,2 Mo** au lieu de 5 Mo.

Comment faire pour vraiment libérer de la place ?

- **Pour les futures photos (Prévention) :** Compressez les images _avant_ de cliquer sur « Publier ». Si l'image lourde n'a jamais été envoyée sur GitHub, elle ne prendra jamais de place dans son historique.
- **Pour les photos déjà publiées (Nettoyage) :** Si votre dépôt commence à devenir trop lourd à cause d'anciennes images, il n'existe pas de bouton « Vider la corbeille » sur GitHub. Il faut soit utiliser un outil technique pour réécrire l'historique (comme _git-filter-repo_), soit, beaucoup plus simplement, **supprimer le dépôt GitHub et en recréer un neuf** à partir de vos notes actuelles (qui ne contiennent plus que les versions légères).

Souhaitez-vous connaître la **méthode la plus simple pour compresser vos nouvelles photos** automatiquement dans Obsidian avant publication, ou vérifier **combien pèse actuellement votre dépôt** sur GitHub ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

En fin de compte même défaut que thebrain

14 décembre 2026

==**Oui, le mécanisme d'accumulation est identique, mais avec une différence majeure en votre faveur : vos fichiers restent totalement libres et indépendants.**==

C'est une réaction très légitime, surtout si vous venez de _TheBrain_, où la gestion des pièces jointes et de l'historique peut vite alourdir la base de données. Cependant, la solution Obsidian + GitHub offre deux échappatoires que _TheBrain_ ne permet pas :

1. La porte de sortie est ouverte en permanence

- **Dans TheBrain :** Vos données et médias sont enfermés dans une base de données propriétaire. Si le système s'alourdit, vous êtes tributaire des outils de nettoyage internes du logiciel.
- **Dans Obsidian + GitHub :** Vos notes sont de simples fichiers texte et vos photos sont de simples fichiers `.jpg` ou `.png` sur votre ordinateur. GitHub n'est qu'une « vitrine » temporaire : **vous pouvez supprimer votre dépôt GitHub en 10 secondes et en recréer un neuf** à partir de vos dossiers propres, sans perdre une seule note ni aucun lien.

2. Vous pouvez bloquer le problème à la source

Contrairement à _TheBrain_ qui importe vos fichiers tels quels, Obsidian permet d'intercepter les images **avant même qu'elles n'entrent dans votre système**.

En configurant un plugin comme **Image Converter**, dès que vous collez une photo de 5 Mo dans une note, Obsidian la réduit instantanément à 200 Ko. Le fichier lourd n'est jamais enregistré dans votre coffre et n'atteint jamais GitHub.

En résumé

Le fonctionnement de l'historique de GitHub présente effectivement le même piège que _TheBrain_, mais parce que **vous gardez le contrôle physique des fichiers sur votre PC**, vous pouvez repartir d'une feuille blanche sur le web à tout moment en quelques clics.

Si vous souhaitez sécuriser votre installation dès maintenant, voulez-vous que je vous donne :

La **procédure pas-à-pas** pour configurer la compression automatique dans Obsidian ?La méthode pour **vérifier le poids actuel** de votre site sur GitHub ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

Compression automatique et purge de l existant sur github et vercel

14 décembre 2026

Pour assainir votre installation et éviter que le problème ne se reproduise, ==**installez le plugin _Image Converter_ dans Obsidian pour compresser automatiquement vos photos, puis repartez d'un dépôt GitHub vierge pour effacer l'historique lourd.**==

Voici la marche à suivre complète en trois étapes simples.

---

Étape 1 : Activer la compression automatique dans Obsidian

L'objectif est que toute image collée dans vos notes soit réduite à environ 100-200 Ko _avant_ même d'être sauvegardée.

1. Ouvrez Obsidian et allez dans **Paramètres** (icône engrenage en bas à gauche) > **Modules complémentaires**.
2. Cliquez sur **Parcourir**, recherchez **Image Converter** (par _xRyul_), installez-le et activez-le.
3. Allez dans les options du plugin (_Image Converter_) et appliquez ces réglages :
    - **Format de sortie (Output Format) :** Choisissez **WEBP** (c'est le format le plus léger pour le web, idéal pour Vercel).
    - **Qualité (Quality) :** Réglez entre **75 % et 80 %** (aucune perte visible à l'œil nu, mais le poids est divisé par 10).
    - **Redimensionnement (Resize) :** Activez la limite de largeur maximale à **1200 px** (largement suffisant pour un écran d'ordinateur ou de téléphone).

---

Étape 2 : Nettoyer vos photos existantes dans Obsidian

Avant de purger GitHub, il faut alléger les images qui sont déjà dans votre coffre sur votre PC.

1. Dans Obsidian, faites un clic droit sur le dossier qui contient vos images (ou sur l'ensemble de votre coffre dans l'explorateur de fichiers à gauche).
2. Sélectionnez **Batch process images** (traitement par lot, une option ajoutée par _Image Converter_).
3. Lancez la conversion en **WEBP** (qualité 80 %, largeur 1200 px) en cochant l'option pour **supprimer/remplacer les originaux** et mettre à jour les liens dans vos notes.
4. Attendez quelques minutes que OneDrive termine la synchronisation de vos dossiers allégés.

---

Étape 3 : Purger l'historique lourd sur GitHub et Vercel

Plutôt que d'utiliser des commandes techniques complexes pour nettoyer l'historique Git, la méthode la plus propre et sans risque consiste à recréer le lien à neuf.

A. Supprimer l'ancien dépôt sur GitHub

1. Connectez-vous sur [GitHub](https://github.com/) et ouvrez le dépôt (_repository_) de votre site.
2. Notez bien son **nom exact** (par exemple `mon-jardin-digital`).
3. Allez dans l'onglet **Settings** (en haut à droite du dépôt), descendez tout en bas dans la zone rouge (**Danger Zone**) et cliquez sur **Delete this repository**.
4. Créez immédiatement un **nouveau dépôt vide portant exactement le même nom** (en cliquant sur le bouton vert **New** sur la page d'accueil de GitHub).

B. Reconnecter Vercel au nouveau dépôt

1. Allez sur votre tableau de bord [Vercel](https://vercel.com/) et ouvrez votre projet.
2. Allez dans **Settings** > **Git**.
3. Cliquez sur **Disconnect** (pour détacher l'ancien dépôt supprimé), puis sur **Connect Git Repository** pour sélectionner votre nouveau dépôt GitHub tout propre.

C. Republier vos notes légères

1. Retournez dans Obsidian et lancez une publication complète depuis votre plugin (par exemple _Digital Garden : Publish all notes_ ou votre commande Quartz habituelle).
2. Votre dépôt GitHub ne contiendra désormais que les images légères, sans aucun historique lourd en arrière-plan, et Vercel mettra automatiquement à jour votre site.

Si vous souhaitez vérifier l'efficacité de l'opération après ces étapes, voulez-vous que je vous indique **où regarder sur GitHub** pour confirmer le nouveau poids total de votre site ?