# simonvivianmakondo.github.io

Portfolio personnel — Simon Vivian Makondo, étudiant ingénieur en Génie Informatique à l'UTC de Compiègne.

En ligne : https://simonvivianmakondo.github.io/

## Contenu

- `index.html` — le site entier : HTML, CSS et JavaScript dans un seul fichier, aucune dépendance externe.
- `cv-simon-makondo.pdf` — à déposer ici pour activer le bouton « Télécharger le CV ».

## Modifier le site

Tout se trouve dans `index.html` :

- le texte des sections dans le `<body>` ;
- les couleurs dans les variables CSS `:root` (thème jour) et `:root[data-theme="dark"]` (thème nuit) ;
- le chronogramme d'ordonnancement dans le script en bas de page (tableau `TASKS`).

Après modification :

```
git add -A
git commit -m "Mise à jour du portfolio"
git push
```

GitHub Pages redéploie automatiquement en une minute environ.
