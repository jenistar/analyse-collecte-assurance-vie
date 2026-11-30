# Analyse de la production et de la collecte en assurance vie

Étude de cas data analyst sur une base anonymisée de production d'épargne, menée de la fiabilisation des données jusqu'au tableau de bord et aux recommandations. Projet réalisé sous Power BI.

## Contexte

Analyse d'une base de **291 835 mouvements hebdomadaires** de production d'épargne, couvrant 2024, 2025 et le début 2026. L'objectif : dégager les dynamiques d'activité (production, collecte nette, orientation vers les unités de compte) et en tirer des recommandations de pilotage. Les données sont anonymisées (marques M1 et M2, réseaux R1 à R4).

## Aperçu du tableau de bord

![Tableau de bord Power BI](dashboard/dashboard.png)

## Démarche

1. **Cadrage et qualité des données** : typage des colonnes, traitement de la catégorie Produit, repérage des points de vigilance (valeurs négatives, année 2026 partielle jusqu'à la semaine 22, réseaux hétérogènes).
2. **Construction des indicateurs** en DAX : production, collecte nette (production + rachats), taux UC, taux de rachat.
3. **Analyse** : évolution annuelle, dynamique hebdomadaire, comparaison des réseaux et des marques, montée en charge d'un nouveau produit.
4. **Restitution** : tableau de bord interactif et note d'analyse avec recommandations.

## Principaux constats

- La collecte nette passe de **510 M€ en 2024 à 1 980 M€ en 2025**, portée surtout par le reflux des rachats (taux de rachat de 83 % à 55 %).
- Le taux UC progresse de **48 % à 51 %** sur la période.
- Forte hétérogénéité entre réseaux : **R3 porte l'activité** (meilleure collecte nette et meilleur taux UC), **R2 décollecte** (collecte nette négative, taux UC le plus faible).
- Un nouveau produit lancé en 2025 montre une montée en charge rapide.

## Outils

- **Power BI** (Power Query, modèle de données, mesures DAX)
- Excel pour la donnée source

## Structure du dépôt

```
analyse-collecte-assurance-vie/
├── README.md
├── data/            données anonymisées
├── dashboard/       capture du tableau de bord et fichier .pbix
├── rapport/         note d'analyse détaillée
└── presentation/    présentation de synthèse
```

## Auteur

Jenistar Makoudjou — étudiante ingénieure, spécialité Data et IA.
