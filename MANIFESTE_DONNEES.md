# Manifeste des données et des versions

Ce manifeste explique comment lire les fichiers du dépôt sans confondre les différents instantanés du scénario pédagogique.

> [!NOTE]
> Tous les chiffres, événements et résultats décrivent une simulation de portfolio. Ils ne représentent ni une campagne réelle ni des données officielles des organisations citées.

## Hiérarchie de référence

1. `Campagne_de_Vaccination_OCV_2026_Cloture.xml` : référence du calendrier final simulé.
2. `Campagne_de_Vaccination_OCV_2026_Cloture.pod` : archive ProjectLibre correspondante.
3. `Campagne_de_Vaccination_OCV_2026_Mid-Project.xml` et fichiers associés : instantané intermédiaire.
4. `Campagne_de_Vaccination_OCV_2026_Baseline.xml` et fichiers associés : référence initiale.
5. Les documents Markdown expliquent le scénario ; lorsqu'une valeur diverge, l'instantané explicitement nommé prévaut pour l'étape concernée.

## Inventaire logique

| Ensemble | Fichiers principaux | Usage |
| --- | --- | --- |
| Documentation | `01_Cadrage_OCV_et_Gouvernance.md`, `02_Planification_OCV_et_Ressources.md`, `03_Pilotage_OCV_ProjectLibre.md` | Méthode PMO et narration pédagogique |
| Présentation | `README.md`, `README_Showcase_OCV.md` | Accueil et lecture du portfolio |
| Baseline | `Campagne_de_Vaccination_OCV_2026_Baseline.pod`, `Campagne_de_Vaccination_OCV_2026_Baseline.xml`, exports `Baseline_*.csv` | Plan initial |
| Mi-parcours | fichiers contenant `Mid-Project` | État intermédiaire simulé |
| Clôture | fichiers contenant `Cloture` | État final simulé |
| EVM | exports contenant `Earned Value` ou `Earned_Value` | Analyse de la valeur acquise |
| Résumé | `Campagne_de_Vaccination_OCV_2026_Project Summary.csv` | Export initial de synthèse, et non bilan de clôture |

## Repères calendaires du scénario final

| Élément | Valeur |
| --- | --- |
| Début du projet | 2 mars 2026 |
| Round 1 | 22 juin au 2 juillet 2026 |
| Revue inter-round | 2 au 23 juillet 2026 |
| Round 2 | 22 juillet au 4 août 2026 |
| Évaluation et clôture opérationnelle | 4 août au 9 septembre 2026 |
| Fin administrative de la réserve | 11 septembre 2026 |
| Durée ProjectLibre | 140 jours ouvrés |

## Contrôles EVM

Les colonnes utilisent les conventions suivantes :

| Champ | Interprétation | Contrôle |
| --- | --- | --- |
| BCWS / PV | Valeur planifiée | Base du calcul SPI |
| BCWP / EV | Valeur acquise | Avancement valorisé |
| ACWP / AC | Coût réel | Base du calcul CPI |
| CPI | `BCWP / ACWP` | Une valeur inférieure à 1 signale un dépassement |
| SPI | `BCWP / BCWS` | Une valeur inférieure à 1 signale un retard |
| EAC | Estimation à terminaison | Ne devrait pas être inférieure au coût déjà engagé pour un projet incomplet |

Dans `Campagne_de_Vaccination_OCV_2026_Earned_Value_clean.csv`, la ligne `ID 1` est la synthèse projet. La ligne `TOTAL` additionne aussi les phases et les tâches détaillées ; elle ne doit donc pas être utilisée comme BAC ou coût global du projet.

## Règles de maintenance

- Conserver les chemins actuels afin de préserver les liens publics.
- Ajouter les nouveaux documents sans déplacer les exports historiques.
- Nommer tout nouvel export avec son état et sa date : `YYYY-MM-DD_etat_type.ext`.
- Enregistrer les CSV en UTF-8 et utiliser ` AM` / ` PM` plutôt que les caractères de séparation non reconnus.
- Documenter la date d'état de chaque nouvel export EVM.
- Ne publier aucune donnée nominative de bénéficiaire.
