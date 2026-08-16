# DOSSIER DE PRESENTATION : GESTION DE PROJET HUMANITAIRE (PMO)
**Nom du Projet :** Campagne de Vaccination Communautaire OCV (Oral Cholera Vaccine) - Version 2  
**Directrice de Projet / PMO :** Maria Angels  
**Outil mis en avant :** ProjectLibre (Configuration d'urgence : 6 jours par semaine)  
**Contexte :** Réponse épidémiologique d'urgence (Cible : 50 000 personnes, 2 doses, Couverture ≥ 90 %)  

---

## PRESENTATION EXECUTIVE DU SHOWCASE OCV (v2)

Ce dossier rassemble les livrables de direction de projet d'une campagne de vaccination humanitaire d'envergure. Son objectif consiste à démontrer une expertise de niveau Senior PMO dans le pilotage de projets de santé publique sous contraintes d'urgence (coordination internationale ICG / OMS / UNICEF, chaîne du froid, mobilisation communautaire et gestion de crise).

La version 2 intègre sept nouvelles tâches de gouvernance majeure (Cadre logique, Suivi M&E, Comités de lancement, mi-parcours et clôture, Bilan financier). L'ordonnancement rigoureux dans ProjectLibre prouve que l'ajout de ces étapes de contrôle n'allonge pas le calendrier opérationnel grâce à une exploitation optimale des marges (slack).

Ce projet démontre une capacité opérationnelle à :
1. Cadrer une intervention d'urgence sanitaire (Charte, alignement MSPP, objectifs SMART).
2. Structurer un WBS exhaustif de 81 lignes réparties en 11 phases logiques.
3. Maitriser le moteur de ProjectLibre sous calendrier d'urgence (6 jours travaillés par semaine, lundi à samedi).
4. Piloter le chemin critique international (approvisionnement ICG, dédouanement, respect du délai inter-doses de 14 jours).
5. Résoudre les conflits de ressources sur le terrain via le nivellement des équipes de supervision (SUP).

---

## ARCHITECTURE DES FICHIERS DU WORKSPACE

Le dossier a été structuré en 5 documents maîtres afin d'assurer une lecture fluide, directe et exécutive.

| Fichier | Description | Cible et Utilisation |
| :--- | :--- | :--- |
| `01_Cadrage_OCV_et_Gouvernance.md` | Charte de projet, arborescence WBS complète (81 lignes), matrice RACI humanitaire et registre des risques sanitaires. | Cadrage, Bailleur, MSPP, Cluster Santé. |
| `02_Planification_OCV_et_Ressources.md` | Pool des 10 groupes de ressources, table complète d'affectation, tableau du réseau PERT, analyse du chemin critique et résolution de la surallocation des superviseurs. | Logisticiens, Coordinateurs Médicaux, PMO. |
| `03_Pilotage_OCV_ProjectLibre.md` | Guide pratique ProjectLibre (calendrier 6j/7, saisie des jalons 0j), suivi budgétaire en USD, pilotage EVM et procédure de clôture financière. | Auditeurs PMO, Chefs de Projets, Bailleurs. |
| `04_Presentation_PowerPoint_OCV.md` | Script de présentation structuré diapositive par diapositive au format Marp / PowerPoint. | Soutenance bailleur, Entretien Cluster Santé. |
| `05_Masterclass_OCV_ProjectLibre.md` | Masterclass d'apprentissage pas à pas pour construire le projet d'urgence de A à Z dans l'application ProjectLibre. | Formation pratique, Guide de saisie pas à pas. |

---

## VISUALISATION MACRO DU CALENDRIER (MERMAID)

```mermaid
gantt
    title Campagne de Vaccination OCV - Planning Macro (2026)
    dateFormat  YYYY-MM-DD
    section Cadrage & Micro-plan
    Initiation et Charte        :done,    des1, 2026-03-02, 2026-03-10
    Micro-plan et M&E           :done,    des2, 2026-03-11, 2026-03-25
    section Financement & Appro
    Requête Bailleur et Accord  :active,  cla1, 2026-03-26, 2026-04-15
    Demande ICG et Expédition   :         cla2, 2026-03-26, 2026-05-05
    section Logistique & Form
    Chaîne du froid et Intrants :         log1, 2026-04-16, 2026-05-05
    Formation des équipes       :         form1, 2026-04-25, 2026-05-05
    section Mise en œuvre
    Vaccination Round 1         :         r1, 2026-05-06, 2026-05-12
    Revue et Délai inter-doses  :         inter, 2026-05-13, 2026-05-28
    Vaccination Round 2         :         r2, 2026-05-29, 2026-06-04
    section Évaluation & Clôture
    Enquête de couverture LQAS  :         eval1, 2026-06-05, 2026-06-12
    Bilan DAF et Clôture        :         eval2, 2026-06-13, 2026-06-25
```

---

## POINTS FORTS POUR LA PRESENTATION EN ENTRETIEN

1. L'Intégration de la Gouvernance sans retard : L'insertion des revues à mi-parcours (Lignes 58 à 60) pendant l'attente réglementaire inamovible des 14 jours entre les deux doses (Ligne 61) prouve une maîtrise parfaite de l'optimisation calendaire.
2. Le Pilotage Logistique de la Chaîne du Froid : L'alignement strict de la réhabilitation des équipements frigorifiques avant la réception des vaccins au dépôt central sanctuarise la qualité des antigènes et protège l'investissement financier.
3. La Gestion Avancée des Conflits de Ressources : L'identification et la résolution de la surallocation des superviseurs (SUP) entre les formations, la mobilisation communautaire et le monitoring terrain démontrent une excellente acuité opérationnelle.

👉 **Naviguez dans les 5 fichiers maîtres du workspace pour explorer les spécifications détaillées de ce nouveau projet.**
