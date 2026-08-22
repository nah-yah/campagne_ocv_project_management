# PLANIFICATION, RESSOURCES ET GESTION DES DEPENDANCES (OCV v2)
**Nom du Projet :** Campagne de Vaccination Communautaire OCV (Oral Cholera Vaccine)  
**Directrice de Projet / PMO :** Maria Angels  
**Cible :** Responsables Logistiques, Bailleurs et Coordinateurs de Terrain  

> [!IMPORTANT]
> Étude de cas fictive destinée à un portfolio PMO. Les calendriers, coûts et événements décrivent un scénario simulé.

---

## 1. NOTE DE CONSOLIDATION DU PLAN DE CHARGE ET GOUVERNANCE

Le plan de charge de la campagne de vaccination OCV repose sur l'exploitation efficace du temps et l'application de règles comptables strictes. L'enjeu de cette deuxième version consiste à injecter des étapes de gouvernance lourde, telles que des comités de pilotage, des revues de performance et une provision d'urgence, sans reculer la date de fin de projet.

L'analyse de l'échéancier démontre que l'ajout des nouvelles tâches n'impacte pas le calendrier de la mise en œuvre. L'élaboration du cadre logique et du dispositif de suivi des indicateurs s'insère au sein de la phase de micro-planification. Ce travail s'exécute en parallèle de l'estimation des cibles sanitaires, exploitant ainsi la marge de calcul disponible (slack).

De même, la préparation de la revue à mi-parcours et la tenue du comité de pilotage du jalon M9 s'effectuent durant le délai d'attente inamovible des 14 jours exigés entre les deux doses de vaccin. Trois jours complets de pilotage et de gouvernance se retrouvent ainsi absorbés par le temps d'attente réglementaire. Ce calcul annule tout surcoût calendaire pour la communauté. 

Dans l'archive finale de référence, le projet couvre 140 jours ouvrés du 2 mars au 11 septembre 2026. Le jalon de clôture opérationnelle est positionné au 9 septembre ; la réserve d'urgence prolonge l'horizon administratif jusqu'au 11 septembre. Les versions baseline et mi-parcours doivent être lues comme des instantanés distincts.

---

## 2. RECAPITULATIF DU POOL DE RESSOURCES (RBS, GROUPE ET MATERIEL)

L'exactitude du suivi budgétaire sous ProjectLibre requiert un paramétrage exhaustif. La gestion inclut la déclaration des taux horaires, des frais d'affectation fixes (Cost Per Use), des règles d'imputation (Accrue At), des calendriers de base, de la codification hiérarchique RBS (Resource Breakdown Structure), du groupement horizontal (Group) et des étiquettes de matériel (Material Labels).

| Code | Nom de la Ressource | Type | Capacité | Taux Standard | Coût par Utilisation | Imputation | Calendrier de Base | Code RBS | Groupe (Group) | Material Label | Rôle et Spécificité |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **PM** | Chef de projet (Maria Angels) | Travail | 100 % | `25.00 $/h` | `0.00 $` | Prorata | **Admin (5j)** | `1.1.ADM` | `ONG Lead` | s.o. | Pilotage global, comités institutionnels. |
| **CM** | Coordinateur médical | Travail | 100 % | `30.00 $/h` | `0.00 $` | Prorata | **Urgence (6j)** | `1.2.MED` | `Cadres Nationaux` | s.o. | Supervision médicale terrain, épidémiologie. |
| **LOG**| Logisticien | Travail | 100 % | `20.00 $/h` | `150.00 $` | Prorata | **Urgence (6j)** | `1.3.LOG` | `Cadres Nationaux` | s.o. | Transport, frais fixes d'activation des camions. |
| **CDF**| Responsable chaîne du froid | Travail | 100 % | `22.00 $/h` | `0.00 $` | Prorata | **Urgence (6j)** | `1.3.LOG` | `Cadres Nationaux` | s.o. | Audit frigos, réhabilitation d'urgence. |
| **RCCE**| Responsable mobilisation sociale| Travail | 100 % | `20.00 $/h` | `0.00 $` | Prorata | **Urgence (6j)** | `1.5.SOC` | `Cadres Nationaux` | s.o. | Plaidoyer, encadrement des mobilisateurs. |
| **FIN**| Responsable admin et finance | Travail | 100 % | `22.00 $/h` | `0.00 $` | Prorata | **Admin (5j)** | `1.1.ADM` | `ONG Lead` | s.o. | Budgétisation, contrats, gestion comptable. |
| **SUP**| Superviseurs de terrain | Travail | 600 % | `15.00 $/h` | `0.00 $` | Prorata | **Urgence (6j)** | `1.2.MED` | `Renforts Locaux` | s.o. | Encadrement direct des équipes de vaccination. |
| **EQV**| Équipes de vaccination | Travail | 2000 % | `10.00 $/h` | `50.00 $` | Prorata | **Urgence (6j)** | `1.2.MED` | `Renforts Locaux` | s.o. | Forfait fixe par sortie pour kits de désinfection. |
| **DATA**| Agents données et M&E | Travail | 400 % | `12.00 $/h` | `0.00 $` | Prorata | **Urgence (6j)** | `1.4.ME`  | `Renforts Locaux` | s.o. | Recueil LQAS, saisie mobile KoboToolbox. |
| **EXT**| Partenaires externes | Externe | s.o. | `0.00 $/h` | `500.00 $` | Fin (End) | **Admin (5j)** | `2.1.EXT` | `Institutionnels` | s.o. | Frais forfaitaires de représentation institutionnelle. |
| **MAT1**| Consommables Médicaux | Matériel| s.o. | `25.00 $` | `0.00 $` | Start | s.o. | `3.1.MAT` | `Fournitures` | `Lot de 1000` | Seringues et boîtes de sécurité (Ligne 35). |
| **MAT2**| Accumulateurs de Froid | Matériel| s.o. | `12.50 $` | `0.00 $` | Start | s.o. | `3.2.MAT` | `Fournitures` | `Kit Froid` | Packs réfrigérants de secours (Ligne 34). |

---

## 3. JUSTIFICATION STRATEGIQUE DU PARAMETRAGE DES RESSOURCES

La direction du projet intègre les règles comptables, calendaires et logistiques pour optimiser la trésorerie et le suivi d'inventaire face aux exigences des bailleurs de fonds.

### 3.1. Codification RBS face au Groupement Horizontal (Group)
Le paramétrage exploite la complémentarité entre la structure hiérarchique RBS et la segmentation horizontale offerte par la colonne *Groupe* (Group). 

La colonne RBS fige l'organigramme interne fonctionnel de la mission par grands départements verticaux : direction (`1.1.ADM`), pôle santé (`1.2.MED`), logistique (`1.3.LOG`), suivi-évaluation (`1.4.ME`), mobilisation (`1.5.SOC`), institutionnels (`2.1.EXT`) et approvisionnements (`3.1.MAT`). Le filtrage par RBS isole les coûts d'exploitation de chaque département métier.

La colonne *Groupe* (Group) instaure un filtrage horizontal basé sur l'origine contractuelle ou l'employeur des ressources, indépendamment de leur département. Les libellés attribuent les catégories `ONG Lead` (expatriés et direction), `Cadres Nationaux` (experts techniques locaux), `Renforts Locaux` (agents communautaires recrutés sur le terrain), `Institutionnels` (ministère et agences de l'ONU) et `Fournitures` (achats matériels directs). 

Ce double référentiel offre un atout d'analyse absolu aux auditeurs du bailleur de fonds. Le filtrage par *Groupe* permet d'isoler instantanément la masse salariale totale versée aux `Renforts Locaux`. Cette vue prouve l'impact économique direct de la mission sur l'emploi communautaire, tout en isolant les charges administratives de la structure `ONG Lead`.

### 3.2. Automatisation des achats par les Étiquettes de Matériel
L'insertion de ressources matérielles dotées d'étiquettes physiques automatise la gestion des stocks dans le logiciel. Pour l'achat des seringues et des boîtes de sécurité (Ligne 35), le logiciel abandonne le calcul en heures au profit de l'unité physique `Lot de 1000`. L'affectation de 200 lots sur la tâche ordonne à ProjectLibre de calculer automatiquement un budget d'achat de 5 000 dollars (200 lots x 25 dollars).

De manière analogue, la réhabilitation des équipements frigorifiques (Ligne 34) intègre l'assignation de 400 unités de la ressource matérielle `Accumulateurs de Froid`, valorisée à 12,50 dollars par `Kit Froid`. Le logiciel intègre immédiatement un investissement direct de 5 000 dollars. Ce mécanisme fiabilise le calcul budgétaire des fournitures et instaure un suivi d'inventaire propre et vérifiable.

### 3.3. Arbitrage des Coûts par Utilisation (Cost Per Use)
L'affectation d'un coût fixe par utilisation reflète les dépenses logistiques incompressibles du terrain. L'imputation de 50 dollars sur chaque sortie des équipes de vaccination (EQV) finance la désinfection obligatoire des glacières portatives et la distribution des équipements de protection individuelle (blouses, gants, masques). De même, le forfait de 150 dollars alloué au logisticien (LOG) couvre les frais de mise en service, d'inspection mécanique préalable et de qualification thermique des camions frigorifiques avant chaque expédition vers les dépôts périphériques.

Concernant les partenaires externes (EXT), le montant forfaitaire de 500 dollars sert uniquement à financer les frais logistiques de représentation institutionnelle lors des comités de pilotage. Ce déclenchement automatique agit comme un jeton de présence institutionnel. Il couvre le transport routier sécurisé depuis la capitale, la location de la salle de conférence et les repas de travail des officiels du ministère pour une réunion de quatre heures. Sur l'ensemble des cinq comités du projet, ce mécanisme automatise un budget de gouvernance propre de 2 500 dollars.

### 3.4. Sanctuarisation des Coûts Fixes Majeurs et de la Provision
Pour les chantiers techniques majeurs et le fonds d'urgence, le paramétrage recourt à la table des Coûts pour imposer des forfaits fixes sur les tâches lourdes sans fausser les réunions courantes.
* **La Réserve d'Urgence (Ligne 24) :** La création de la tâche `[PROVISION] Réserve d'Urgence Humanitaire` dotée d'un Coût Fixe de 25 000 dollars isole un fonds de contingence en conformité avec les directives des bailleurs de fonds (normes ECHO / USAID).
* **Le Dédouanement (Ligne 30) :** L'inspection douanière, l'entreposage frigorifique sous douane et les frais de transitaire pour 100 000 doses d'antigènes exigent l'affectation d'un Coût Fixe de 5 000 dollars.
* **L'Enquête LQAS (Ligne 73) :** Le mandatement d'une mission d'évaluation externe par l'UNICEF ou une université partenaire implique le versement de per diem pour une équipe d'enquêteurs, la location de véhicules 4x4 et la certification des résultats. Cette mission est sanctuarisée par un Coût Fixe dédié de 20 000 dollars.

### 3.5. Synchronisation de la Trésorerie (Accrue At)
L'attribution des modes d'imputation obéit à la réalité des flux financiers du projet. Le mode *Prorata* s'applique aux ressources humaines. Le versement des salaires s'effectue progressivement au fil des jours travaillés. En revanche, les dépenses d'investissement logistique appliquent le mode *Start* (Début) sur les tâches d'achat de consommables et de kits froids. Ce choix force le décaissement immédiat des fonds nécessaires à l'acquisition du matériel avant le démarrage des opérations. Enfin, le mode *End* (Fin) fige l'imputation de la réserve d'urgence et la facturation des évaluations externes à la clôture formelle des livrables.

### 3.6. Coexistence des Calendriers de Base (Base Calendar)
Le paramétrage sépare les rythmes de travail pour refléter l'organisation opérationnelle. Le calendrier *Urgence Terrain* (6 jours par semaine, lundi au samedi) encadre les personnels médicaux, logistiques et de supervision. Ce rythme intensif permet d'interrompre la propagation de l'épidémie. En parallèle, le calendrier *Admin* (5 jours par semaine, lundi au vendredi) gère le Chef de Projet, la Finance et les Partenaires Externes. 

La coexistence de ces deux calendriers au sein du même projet repose sur un arbitrage automatique du logiciel. Le samedi matin, le moteur de calcul planifie 8 heures de travail pour le Logisticien. Simultanément, le logiciel identifie que le samedi est un jour chômé pour le Chef de Projet. Le système suspend l'activité administrative le week-end et réactive son compteur le lundi matin à 08h00. Le travail logistique progresse le samedi, prime sur la pause administrative et s'enregistre sans provoquer la moindre erreur comptable.

---

## 4. TABLEAU D'AFFECTATION GLOBALE ET DEPENDANCES PERT (81 LIGNES)

Ce référentiel consolide les 81 lignes du projet (incluant la tâche maître en Ligne 1 et la Réserve en Ligne 24). Il définit les durées, les liaisons du réseau PERT et la liste exacte des ressources affectées avec leur **pourcentage d'unités de charge** (ou quantités physiques pour le matériel) à renseigner dans ProjectLibre.

| # | Code WBS | Nom de la Tâche ou du Jalon | Durée (j) | Prédécesseurs | Ressources Assignées et Unités (%) | Explication de la Dépendance |
|---|:---:|:---|:---:|:---:|:---|:---|
| **1** | **1** | **CAMPAGNE DE VACCINATION OCV** | s.o. | s.o. | s.o. | Tâche récapitulative globale du projet. |
| **2** | **1.1** | **1. INITIATION ET CADRAGE** | s.o. | s.o. | s.o. | Lot récapitulatif de la Phase 1. |
| **3** | **1.1.1** | Réunion de lancement et accord MSPP | 2 | s.o. | `PM (100%), CM (100%), EXT (100%)` | Démarre le 2 mars 2026. |
| **4** | **1.1.2** | Définition zone cible et dénombrement | 3 | `3` | `PM (100%), CM (100%)` | Nécessite l'accord formel du ministère. |
| **5** | **1.1.3** | Rédaction de la charte projet | 3 | `4` | `PM (100%)` | S'exécute sur le périmètre défini. |
| **6** | **1.1.4** | **[N]** Préparation présentation de lancement | 2 | `5` | `PM (100%), CM (100%)` | Synthèse des livrables de la charte. |
| **7** | **1.1.5** | Comité de pilotage : validation du lancement | 1 | `6` | `PM (100%), EXT (100%)` | Soutenance de la présentation face au ComEx. |
| **8** | **1.1.6** | ◆ **JALON M1 : Projet approuvé** | 0 | `7` | s.o. | Signature officielle de lancement. |
| **9** | **1.2** | **2. EVALUATION ET MICRO-PLANIFICATION** | s.o. | s.o. | s.o. | Lot récapitulatif de la Phase 2. |
| **10**| **1.2.1** | Analyse des données épidémiologiques | 4 | `8` | `CM (100%), DATA (200%)` | 1 Médecin et 2 Agents de données. |
| **11**| **1.2.2** | Cartographie des sites de vaccination | 4 | `10SS+2d`| `LOG (100%), SUP (300%)` | 1 Logisticien et 3 Superviseurs terrain. |
| **12**| **1.2.3** | Estimation cibles par site et calcul intrants| 3 | `11` | `CM (100%), LOG (100%)` | S'exécute à la fin de la cartographie. |
| **13**| **1.2.4** | **[N]** Cadre logique et indicateurs (M&E) | 3 | `10` | `CM (50%), DATA (200%)` | 2 Agents de données et appui médical à 50 %. |
| **14**| **1.2.5** | **[N]** Dispositif de suivi des indicateurs | 3 | `13` | `DATA (200%)` | 2 Agents de données pour KoboToolbox. |
| **15**| **1.2.6** | Élaboration du micro-plan | 5 | `12` | `PM (100%), CM (100%), LOG (100%)`| Intégration globale des intrants. |
| **16**| **1.2.7** | ◆ **JALON M2 : Micro-plan validé** | 0 | `15,14` | s.o. | Convergence : Exige le micro-plan (15) et les outils M&E (14). |
| **17**| **1.3** | **3. FINANCEMENT ET RECRUTEMENT** | s.o. | s.o. | s.o. | Lot récapitulatif de la Phase 3. |
| **18**| **1.3.1** | Élaboration du budget prévisionnel détaillé | 4 | `12` | `FIN (100%), PM (100%)` | Chiffrage basé sur le calcul des intrants (12). |
| **19**| **1.3.2** | Soumission de la requête au bailleur | 2 | `18` | `PM (100%), FIN (100%)` | Envoi officiel du dossier financier. |
| **20**| **1.3.3** | Délai d'instruction bailleur (attente) | 15 | `19` | `EXT (100%)` | Fenêtre d'analyse incompressible du bailleur. |
| **21**| **1.3.4** | ◆ **JALON M3 : Financement confirmé** | 0 | `20` | s.o. | Signature de la convention d'aide. |
| **22**| **1.3.5** | Recrutement du personnel de campagne | 10 | `21` | `PM (50%), FIN (100%)` | Publication des postes dès validation du financement. |
| **23**| **1.3.6** | Contractualisation | 3 | `22` | `FIN (100%)` | Signature des contrats de travail. |
| **24**| **1.3.7** | **`[PROVISION] Réserve d'Urgence Humanitaire`**| 100| `21` | s.o. | Provision pour risques (Coût Fixe : 25 000 $). |
| **25**| **1.4** | **4. DEMANDE ET APPROVISIONNEMENT VACCINS**| s.o. | s.o. | s.o. | Lot récapitulatif (Chemin critique du projet). |
| **26**| **1.4.1** | Préparation du dossier de demande OCV (ICG) | 5 | `16` | `CM (100%), PM (100%)` | Constitution du dossier d'urgence ICG. |
| **27**| **1.4.2** | Soumission de la requête à l'instance ICG | 1 | `26` | `PM (100%), EXT (100%)` | Saisie sur le portail international. |
| **28**| **1.4.3** | Instruction et décision d'allocation ICG | 10 | `27` | `EXT (100%)` | Délibération des experts internationaux. |
| **29**| **1.4.4** | Production et expédition internationale | 20 | `28` | `EXT (100%)` | Mise en flacon et fret aérien vers le pays. |
| **30**| **1.4.5** | Dédouanement et réception nationale | 4 | `29` | `LOG (100%), EXT (100%)` | Procédure douanière (Coût Fixe : 5 000 $). |
| **31**| **1.4.6** | ◆ **JALON M4 : Vaccins reçus au dépôt central**| 0 | `30` | s.o. | Disponibilité physique des antigènes au pays. |
| **32**| **1.5** | **5. CHAINE DU FROID ET LOGISTIQUE** | s.o. | s.o. | s.o. | Lot récapitulatif de la Phase 5. |
| **33**| **1.5.1** | Évaluation de la capacité chaîne du froid | 3 | `16` | `CDF (100%)` | Inventaire des frigos dès fin du micro-plan (16). |
| **34**| **1.5.2** | Renforcement / réhabilitation des équipements| 8 | `33` | `CDF (100%), LOG (100%), MAT2 (400 Kits)`| Réparation et affectation de 400 Kits Froid. |
| **35**| **1.5.3** | Achat des consommables | 6 | `21` | `LOG (100%), FIN (100%), MAT1 (200 Lots)`| Achat et affectation de 200 Lots de consommables. |
| **36**| **1.5.4** | Plan de transport et distribution | 3 | `15` | `LOG (100%)` | Routage logistique basé sur le micro-plan (15). |
| **37**| **1.5.5** | Prépositionnement des intrants (hors vaccins)| 4 | `34,35` | `LOG (100%), SUP (300%)` | 1 Logisticien et 3 Superviseurs en périphérie. |
| **38**| **1.5.6** | ◆ **JALON M5 : Logistique prête** | 0 | `36,37` | s.o. | Chaîne du froid qualifiée et transport planifié. |
| **39**| **1.6** | **6. FORMATION** | s.o. | s.o. | s.o. | Lot récapitulatif de la Phase 6. |
| **40**| **1.6.1** | Élaboration des modules et supports | 4 | `16` | `CM (100%)` | Rédaction des guides de vaccination. |
| **41**| **1.6.2** | Formation des formateurs (ToT) | 2 | `40,23` | `CM (100%), SUP (300%)` | 1 Médecin forme 3 Superviseurs. |
| **42**| **1.6.3** | Formation des superviseurs | 2 | `41` | `SUP (600%)` | Les 6 Superviseurs se perfectionnent. |
| **43**| **1.6.4** | Formation vaccinateurs et mobilisateurs | 3 | `42` | `SUP (600%), EQV (2000%)` | Les 6 Superviseurs forment les 20 Équipes. |
| **44**| **1.6.5** | ◆ **JALON M6 : Équipes formées** | 0 | `43` | s.o. | Capacité humaine qualifiée et opérationnelle. |
| **45**| **1.7** | **7. MOBILISATION SOCIALE (RCCE)** | s.o. | s.o. | s.o. | Lot récapitulatif de la Phase 7. |
| **46**| **1.7.1** | Élaboration du plan de communication | 3 | `16` | `RCCE (100%)` | Définition des messages de santé publique. |
| **47**| **1.7.2** | Production des supports | 6 | `46` | `RCCE (100%)` | Impression des bannières et spots radio. |
| **48**| **1.7.3** | Engagement des leaders et autorités locales | 5 | `46` | `RCCE (100%), SUP (300%)` | 1 Expert RCCE et 3 Superviseurs en communauté. |
| **49**| **1.7.4** | Sensibilisation porte-à-porte J-3 (Round 1) | 3 | `47,48` | `RCCE (100%), EQV (1000%)` | 10 Équipes déploient le porte-à-porte. |
| **50**| **1.7.5** | ◆ **JALON M7 : Communauté mobilisée** | 0 | `49` | s.o. | Acceptation sociale validée. |
| **51**| **1.8** | **8. MISE EN OEUVRE (ROUND 1)** | s.o. | s.o. | s.o. | Lot récapitulatif de la Phase 8. |
| **52**| **1.8.1** | Briefing pré-campagne et distribution finale | 1 | `31,38,44,50`| `PM (100%), SUP (600%)` | Convergence Majeure : Vaccins (31) + Logistique (38) + Formation (44) + Mobilisation (50). |
| **53**| **1.8.2** | Vaccination Round 1 | 5 | `52` | `EQV (2000%), SUP (600%)` | Déploiement total des 20 Équipes et 6 Superviseurs. |
| **54**| **1.8.3** | Supervision et monitoring quotidien R1 | 5 | `53SS` | `SUP (600%), CM (100%)` | Exécution en parallèle du Round 1 (`SS`). |
| **55**| **1.8.4** | Gestion des déchets R1 | 2 | `53FF` | `LOG (100%)` | Destruction des boîtes en parallèle de la fin (`FF`). |
| **56**| **1.8.5** | Saisie et compilation des données R1 | 3 | `53` | `DATA (400%)` | Les 4 Agents compilent les fiches sanitaires. |
| **57**| **1.8.6** | ◆ **JALON M8 : Round 1 terminé** | 0 | `55,56` | s.o. | Fin de la première vague de vaccination. |
| **58**| **1.9** | **9. INTER-ROUND ET REVUE MI-PARCOURS** | s.o. | s.o. | s.o. | Lot récapitulatif de la Phase 9. |
| **59**| **1.9.1** | Revue couverture R1 et plan de rattrapage | 2 | `57` | `CM (100%), DATA (400%)` | 1 Médecin et 4 Agents évaluent les écarts. |
| **60**| **1.9.2** | **[N]** Préparation de la revue à mi-parcours| 2 | `59` | `PM (100%), CM (100%)` | Rédaction des bilans pour le bailleur. |
| **61**| **1.9.3** | **[N]** Comité de pilotage : revue mi-parcours | 1 | `60` | `PM (100%), EXT (100%)` | Présentation officielle des résultats intermédiaires. |
| **62**| **1.9.4** | **[N]** ◆ **JALON M9 : Revue mi-parcours validée**| 0 | `61` | s.o. | Quitus officiel du bailleur pour le Round 2. |
| **63**| **1.9.5** | Délai réglementaire entre doses (attente) | 14 | `57` | `EXT (100%)` | Attente 14j : Délai biologique incompressible. Absorbe le travail des lignes 59 à 62. |
| **64**| **1.9.6** | Réapprovisionnement des sites pour R2 | 2 | `63,62` | `LOG (100%)` | Distribution de la seconde dose dans les frigos. |
| **65**| **1.10**| **10. MISE EN OEUVRE (ROUND 2)** | s.o. | s.o. | s.o. | Lot récapitulatif de la Phase 10. |
| **66**| **1.10.1**| Sensibilisation J-3 (Round 2) | 2 | `63` | `RCCE (100%), EQV (1000%)` | 10 Équipes relancent la sensibilisation. |
| **67**| **1.10.2**| Vaccination Round 2 | 5 | `64,66` | `EQV (2000%), SUP (600%)` | Déploiement total des 20 Équipes et 6 Superviseurs. |
| **68**| **1.10.3**| Supervision et monitoring R2 | 5 | `67SS` | `SUP (600%), CM (100%)` | Monitoring en parallèle du Round 2 (`SS`). |
| **69**| **1.10.4**| Gestion des déchets R2 | 2 | `67FF` | `LOG (100%)` | Destruction des déchets en parallèle de la fin (`FF`). |
| **70**| **1.10.5**| Saisie et compilation des données R2 | 3 | `67` | `DATA (400%)` | Les 4 Agents de données compilent le deuxième tour. |
| **71**| **1.10.6**| ◆ **JALON M10 : Round 2 terminé** | 0 | `69,70` | s.o. | Validation de la clôture des opérations terrain. |
| **72**| **1.11**| **11. EVALUATION ET CLOTURE** | s.o. | s.o. | s.o. | Lot récapitulatif de la Phase 11. |
| **73**| **1.11.1**| Enquête de couverture (LQAS) | 5 | `71` | `DATA (400%), SUP (600%)`| Enquête d'échantillonnage (Coût Fixe : 20 000 $). |
| **74**| **1.11.2**| Analyse et couverture finale | 4 | `73` | `DATA (400%), CM (100%)`| Rapprochement des résultats avec le cadre logique. |
| **75**| **1.11.3**| **[N]** Bilan financier (prévu vs réalisé) | 4 | `74` | `FIN (100%), PM (100%)` | Rapprochement budgétaire DAF. |
| **76**| **1.11.4**| Atelier leçons apprises | 1 | `74` | `PM (100%), CM (100%), FIN (100%), LOG (100%), CDF (100%), RCCE (100%)`| Collecte des retours d'expérience (REX). |
| **77**| **1.11.5**| **[N]** Préparation présentation de clôture | 3 | `74,75` | `PM (100%), CM (100%), FIN (100%)`| Rédaction de la restitution finale. |
| **78**| **1.11.6**| **[N]** Comité de pilotage : restitution finale| 1 | `77` | `PM (100%), EXT (100%)` | Soutenance face au bailleur et au ministère. |
| **79**| **1.11.7**| Rapport final et redevabilité bailleur | 6 | `74,75,78`| `PM (100%), CM (100%), FIN (100%)`| Envoi du dossier administratif finalisé. |
| **80**| **1.11.8**| Clôture financière et archivage | 4 | `79` | `FIN (100%), PM (100%)` | Archivage légal et clôture comptable. |
| **81**| **1.11.9**| ◆ **JALON M11 : Projet clôturé** | 0 | `80` | s.o. | Jalon ultime marquant la fin du projet. |

---

## 5. RESOLUTION DES CONFLITS DE RESSOURCES (SURALLOCATION)

### 5.1. Identification du pic d'allocation
L'analyse de la ressource `SUP` (Superviseurs de terrain) sous ProjectLibre révèle une surallocation majeure au cours du mois d'avril 2026. Ce conflit apparaît en raison du chevauchement de trois activités lourdes :
1. La cartographie des sites et le prépositionnement logistique (Ligne 37).
2. La formation des formateurs et des vaccinateurs (Lignes 41 à 43).
3. L'engagement des leaders et le porte-à-porte (Lignes 48 et 49).

### 5.2. Stratégie de Nivellement PMO et Défense en Entretien
L'ouverture de la vue **Ressource > Utilisation des ressources** (Resource Usage) permet de lisser la charge de travail. La direction du projet déploie deux leviers d'action :
* **Dédoublement fonctionnel :** Scission des 6 superviseurs en deux sous-groupes spécialisés. Trois superviseurs encadrent exclusivement les formations logistiques (`SUP (300%)`), tandis que les trois autres animent la mobilisation communautaire (`SUP (300%)`).
* **Sanctuarisation de la supervision terrain :** Les nouveaux comités de pilotage insérés dans la version 2 sollicitent uniquement le Chef de Projet, le Coordinateur Médical et la Finance. Ce choix protège les superviseurs de terrain et évite toute aggravation de la surcharge opérationnelle.

**Justification Exécutive face aux Auditeurs :**
La justification de ce nivellement repose sur la spécialisation des compétences. L'explication formelle démontre que le maintien de 6 superviseurs généralistes sur toutes les tâches aurait généré un épuisement professionnel et un échec organisationnel. En divisant l'équipe en un pôle formation et un pôle communautaire, la direction du projet annule la surallocation dans ProjectLibre tout en augmentant la qualité de l'encadrement sur le terrain.

---

## 6. PLAN DE CONTINUITE D'ACTIVITE (PCA ET GESTION DES ALEAS)

La réussite d'une campagne de vaccination d'urgence repose sur l'intégration d'un Plan de Continuité d'Activité (PCA) capable d'absorber les défaillances logistiques sans rompre le calendrier d'administration des doses.

### Protocole de Résilience Logistique
* **Gestion du flottement des approvisionnements ICG :** La Ligne 29 (`Production et expédition`) comporte un délai de 20 jours. Pour parer au risque de retard aérien, le projet négocie un stock tampon d'urgence de 5 000 doses prêté par l'UNICEF au niveau régional. Ce stock garantit le lancement du Round 1 à la date fixée, le temps que le fret principal soit dédouané.
* **Sécurisation de l'alimentation électrique (Fuel Buffer) :** Les délestages électriques locaux menacent le maintien de la chaîne du froid (Ligne 34). Le budget intègre un contrat d'approvisionnement prioritaire en carburant pour alimenter les génératrices de secours des frigos 24 heures sur 24.
* **Flexibilité des ressources humaines en cas d'isolement :** Si des troubles civils coupent l'accès aux sites périphériques (Risque R04), le projet active le protocole de délégation communautaire. Les superviseurs locaux reçoivent une formation renforcée en gestion autonome pour piloter la vaccination sans nécessiter le déplacement de l'équipe de coordination centrale.
