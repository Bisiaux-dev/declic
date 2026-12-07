# Déclic : présentation et documentation

Site publié sur https://bisiaux-dev.github.io/declic/ via [Quartz v4](https://quartz.jzhao.xyz) + GitHub Pages.

Déclic est un jeu de rôle en ligne conçu pour le Centre des Possibles : il aide des jeunes à repérer des compétences à partir de leurs propres mots. Ce site en présente :

- l'**accueil** : le lien vers le jeu et des captures ;
- la **présentation** : les choix du jeu et leurs sources en psychologie (Bandura, auto-efficacité) ;
- la **documentation** technique.

## Utilisation

1. Les pages sont dans `content/` (Markdown, wikilinks Obsidian).
2. `npx quartz build --serve` pour un aperçu local.
3. Un push sur `main` redéploie le site (workflow `.github/workflows/deploy.yml`).
