# siteThierry

## Déploiement GitHub Pages compatible LFS

Les images et archives sont suivies via Git LFS, ce qui nécessite un workflow dédié pour les récupérer pendant le déploiement.

Le workflow `deploy-pages.yml` :

1. Se déclenche sur chaque push vers `main` (ou manuellement via **Run workflow**).
2. Clone le dépôt avec `actions/checkout@v4 lfs: true` et exécute `git lfs checkout` pour restaurer les médias.
3. Archive l’intégralité du site statique et le publie via `actions/deploy-pages@v4`.

Pour forcer une nouvelle publication : `git checkout main && git pull`, faites vos changements puis poussez vers `main`. GitHub Pages reconstruira automatiquement la version en ligne avec toutes les images.
