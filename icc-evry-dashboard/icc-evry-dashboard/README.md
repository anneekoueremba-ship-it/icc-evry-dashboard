# ICC Evry-Courcouronnes — Tableau de bord 2026

Tableau de bord interactif de suivi des activités de l'Impact Centre Chrétien d'Évry-Courcouronnes, de janvier à novembre 2026.

## Indicateurs suivis

- **Assistance aux cultes** (adultes et enfants)
- **Nouveaux visiteurs** et **réponses à l'appel du salut**
- **Baptêmes**
- **STAR** (bénévoles par ministère)
- **Familles d'impact**

## Fonctionnalités

- Filtres par période (mois de début et de fin)
- Vue par semaine ou par mois
- Choix de l'indicateur principal
- Infobulles au survol des graphiques
- Clic sur un mois pour zoomer sur ses semaines
- Détection automatique des anomalies (pics exceptionnels, données manquantes)
- Tableau de détail semaine par semaine
- Mode sombre automatique

## Lancer en local

```bash
npx serve public
```

Puis ouvrir http://localhost:3000

## Déployer sur Vercel

1. Pousser ce dépôt sur GitHub
2. Aller sur [vercel.com](https://vercel.com) et importer le dépôt
3. Vercel détecte automatiquement le fichier `vercel.json`
4. Cliquer sur **Deploy**

Le site est alors accessible à l'URL fournie par Vercel.

## Source des données

Les données proviennent du Google Sheet « Evry_France_FRA_Stats - 2026 » (onglets mensuels de janvier à novembre). Elles sont exportées en CSV dans le dossier `public/data/`.

## Structure

```
public/
  index.html      # Page principale
  app.js           # Logique et graphiques (d3.js)
  data/
    hebdo.csv       # Données hebdomadaires
    mensuel.csv     # STAR et familles d'impact par mois
    ministeres.csv  # STAR par ministère
    icc-logo.png    # Logo ICC
```

## Licence

Usage interne ICC Evry-Courcouronnes.
