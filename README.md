# Campagne de vaccination OCV 2026

> [!IMPORTANT]
> Ce dépôt est une simulation pédagogique de gestion de projet destinée à un portfolio PMO. Il ne documente pas une campagne de vaccination réellement exécutée, ne contient aucune donnée de bénéficiaire et ne constitue pas une communication officielle du MSPP, de l'OMS/PAHO, de l'UNICEF ou de l'ICG.

Ce projet illustre la planification d'une campagne communautaire de vaccin oral contre le choléra pour une population simulée de 50 000 personnes. Il couvre le cadrage, le WBS, les responsabilités, les risques, les ressources, le suivi de la valeur acquise et plusieurs instantanés ProjectLibre.

## Référence du scénario

L'archive `Campagne_de_Vaccination_OCV_2026_Cloture.xml` constitue la référence calendaire du scénario final simulé :

- début : 2 mars 2026 ;
- jalon opérationnel de clôture : 9 septembre 2026 ;
- fin administrative, réserve incluse : 11 septembre 2026 ;
- durée ProjectLibre : 140 jours ouvrés ;
- état simulé de clôture : 100 %.

Les exports `Baseline`, `Mid-Project` et `Cloture` sont des instantanés distincts. Leurs dates, coûts et pourcentages ne doivent pas être combinés comme s'ils provenaient du même état du projet.

## Documentation

- [Cadrage et gouvernance](01_Cadrage_OCV_et_Gouvernance.md)
- [Planification et ressources](02_Planification_OCV_et_Ressources.md)
- [Pilotage ProjectLibre et scénario de crise](03_Pilotage_OCV_ProjectLibre.md)
- [Présentation historique du showcase](README_Showcase_OCV.md)
- [Manifeste des fichiers et règles de lecture](MANIFESTE_DONNEES.md)

## Contenu du dépôt

| Groupe | Rôle |
| --- | --- |
| Documents Markdown | Présentation, cadrage, planification et pilotage |
| Fichiers `.pod` | Archives natives ProjectLibre |
| Fichiers `.xml` | Exports structurés des scénarios |
| Fichiers `.csv` | États de coûts, tâches, avancement et valeur acquise |
| Fichier `.pdf` | Export de restitution EVM |

## Lecture des indicateurs EVM

Dans les exports hiérarchiques, la ligne `ID 1 - CAMPAGNE DE VACCINATION` est la ligne récapitulative du projet. Une somme de toutes les lignes additionnerait plusieurs fois les tâches, leurs phases et le projet maître. Les formules de contrôle et les limites connues sont détaillées dans le [manifeste](MANIFESTE_DONNEES.md).

## Utilisation

Les fichiers `.pod` s'ouvrent dans ProjectLibre. Les fichiers XML permettent l'inspection structurée et les CSV servent aux analyses tabulaires. Les noms et chemins historiques sont volontairement conservés afin de préserver les liens existants.

## Statut

Dépôt de démonstration en cours de consolidation documentaire. Les données opérationnelles, épidémiologiques et financières sont fictives.
