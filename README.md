# Gestionnaire de tâches avancé (To-do List Pro)

Application web de gestion de tâches réalisée en **HTML, CSS et JavaScript** natifs, sans framework.

## Fonctionnalités

- Ajout d'une nouvelle tâche
- Message d'erreur si le champ est vide
- Filtre par statut : toutes, complètes ou incomplètes
- Recherche d'une tâche par mot-clé

## Technologies

- HTML5
- CSS3
- JavaScript (DOM)

## Utilisation

```bash
git clone https://github.com/DJERANEDJIMASNGAR/Projetgithub.git
cd Projetgithub
```

Ouvrez ensuite `index.html` dans votre navigateur.

## Astuce : vider le cache CSS

Si vos modifications CSS ne s'affichent pas, utilisez le script PowerShell qui incrémente le paramètre `?v=` dans `index.html` :

```powershell
.\scripts\bump_css_version.ps1
git add index.html
git commit -m "Bump CSS version"
git push
```

Vous pouvez aussi automatiser cette étape avec un hook `pre-commit` en configurant `core.hooksPath`.

## Auteur

**Djimasngar Djerane**, étudiant en 3e année de Développement d'Applications Web et Mobiles, N'Djamena (Tchad).

- GitHub : [DJERANEDJIMASNGAR](https://github.com/DJERANEDJIMASNGAR)
