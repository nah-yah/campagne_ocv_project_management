# DOSSIER DE PRESENTATION : GESTION DE PROJET HUMANITAIRE (PMO)
**Nom du Projet :** Campagne de Vaccination Communautaire OCV (Oral Cholera Vaccine) - Version 2  
**Directrice de Projet / PMO :** Maria Angels  
**Outil mis en avant :** ProjectLibre (Configuration d'urgence : 6 jours par semaine)  
**Contexte :** Réponse épidémiologique d'urgence simulée (Cible : 50 000 personnes, 2 doses, Couverture ≥ 90 %)  

> [!IMPORTANT]
> Ce dépôt est une simulation pédagogique de portfolio PMO. Il ne décrit pas une campagne réellement exécutée et ne constitue pas une communication officielle des institutions citées.

---

## PRESENTATION EXECUTIVE DU SHOWCASE OCV (v2)

Ce dossier rassemble les livrables de direction de projet d'une campagne de vaccination humanitaire d'envergure. Son objectif consiste à démontrer une expertise de niveau Senior PMO dans le pilotage de projets de santé publique sous contraintes d'urgence (coordination internationale ICG / OMS / UNICEF, chaîne du froid, mobilisation communautaire et gestion de crise).

La version 2 intègre sept tâches de gouvernance supplémentaires : cadre logique, suivi M&E, comités de lancement, revue à mi-parcours, clôture et bilan financier. Le scénario final de référence est l'archive de clôture ProjectLibre : 140 jours ouvrés du 2 mars au 11 septembre 2026, réserve administrative incluse.

Ce projet démontre une capacité opérationnelle à :
1. Cadrer une intervention d'urgence sanitaire (Charte, alignement MSPP, objectifs SMART).
2. Structurer un WBS exhaustif de 81 lignes réparties en 11 phases logiques.
3. Maitriser le moteur de ProjectLibre sous calendrier d'urgence (6 jours travaillés par semaine, lundi à samedi).
4. Piloter le chemin critique international (approvisionnement ICG, dédouanement, respect du délai inter-doses de 14 jours).
5. Résoudre les conflits de ressources sur le terrain via le nivellement des équipes de supervision (SUP).

---

## ARCHITECTURE DES FICHIERS DU WORKSPACE

Le dépôt comprend trois documents maîtres et un manifeste de données. Les fichiers historiques restent à leur emplacement afin de préserver leurs liens publics.

| Fichier | Description | Cible et utilisation |
| :--- | :--- | :--- |
| [`01_Cadrage_OCV_et_Gouvernance.md`](01_Cadrage_OCV_et_Gouvernance.md) | Charte, WBS, RACI et registre des risques. | Cadrage et gouvernance |
| [`02_Planification_OCV_et_Ressources.md`](02_Planification_OCV_et_Ressources.md) | Ressources, affectations, dépendances et chemin critique. | Planification et logistique |
| [`03_Pilotage_OCV_ProjectLibre.md`](03_Pilotage_OCV_ProjectLibre.md) | Paramétrage ProjectLibre, suivi EVM et scénario de crise. | Pilotage PMO |
| [`MANIFESTE_DONNEES.md`](MANIFESTE_DONNEES.md) | Versions, instantanés et règles de lecture des exports. | Traçabilité des données |

---

## VISUALISATION MACRO DU CALENDRIER (MERMAID)

```mermaid
gantt
    title Campagne OCV - scénario final simulé (2026)
    dateFormat  YYYY-MM-DD
    section Cadrage
    Initiation et charte        :done, 2026-03-02, 2026-03-17
    Micro-plan et M&E           :done, 2026-03-17, 2026-04-03
    section Préparation
    Financement                 :done, 2026-03-27, 2026-04-27
    Approvisionnement ICG       :done, 2026-04-27, 2026-06-22
    Chaîne du froid             :done, 2026-04-27, 2026-05-22
    Formation                   :done, 2026-04-27, 2026-05-25
    section Mise en œuvre
    Vaccination Round 1         :done, 2026-06-22, 2026-07-02
    Revue inter-round           :done, 2026-07-02, 2026-07-23
    Vaccination Round 2         :done, 2026-07-22, 2026-08-04
    section Clôture
    Évaluation et clôture       :done, 2026-08-04, 2026-09-09
    Réserve administrative      :done, 2026-09-09, 2026-09-11
```

---

## POINTS FORTS POUR LA PRESENTATION EN ENTRETIEN

1. L'intégration de la gouvernance : les tâches de revue à mi-parcours s'insèrent dans la fenêtre inter-round et sont visibles séparément dans le WBS et l'archive de clôture.
2. Le Pilotage Logistique de la Chaîne du Froid : L'alignement strict de la réhabilitation des équipements frigorifiques avant la réception des vaccins au dépôt central sanctuarise la qualité des antigènes et protège l'investissement financier.
3. La Gestion Avancée des Conflits de Ressources : L'identification et la résolution de la surallocation des superviseurs (SUP) entre les formations, la mobilisation communautaire et le monitoring terrain démontrent une excellente acuité opérationnelle.

Consultez le [README principal](README.md) et le [manifeste des données](MANIFESTE_DONNEES.md) avant d'interpréter les exports ProjectLibre.
