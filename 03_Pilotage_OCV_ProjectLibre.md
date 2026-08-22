# PILOTAGE PROJECTLIBRE ET GESTION DE CRISE (OCV v2)
**Nom du Projet :** Campagne de Vaccination Communautaire OCV (Oral Cholera Vaccine)  
**Directrice de Projet / PMO :** Maria Angels  
**Outil mis en avant :** ProjectLibre (Configuration d'urgence : 6 jours ouvrés / semaine)  

> [!IMPORTANT]
> Étude de cas fictive destinée à un portfolio PMO. Les incidents, résultats sanitaires, coûts et dates ci-dessous sont simulés. Les fichiers baseline, mi-parcours et clôture sont des instantanés distincts.

---

## 1. RAPPORT DE PILOTAGE DE CRISE ET CLOTURE EVM

Le scénario de crise ci-dessous illustre une décision de pilotage pédagogique. L'export `Mid-Project` représente un état intermédiaire distinct ; il ne doit pas être combiné avec les valeurs de l'archive de clôture. Les indicateurs EVM doivent être recalculés pour chaque date d'état avant toute conclusion sur le CPI ou le SPI.

L'analyse logistique de la période d'inter-round détecte la matérialisation du risque R02. Une instabilité de la chaîne du froid dans deux dépôts périphériques exige l'intervention urgente d'équipes techniques supplémentaires pour réhabiliter les compresseurs. Le diagnostic de la Valeur Acquise sous ProjectLibre calcule un coût final estimé (EAC) supérieur de 12 500 dollars au budget initialement alloué en charte.

La direction du projet résout cet écart par l'activation directe de la ligne budgétaire de réserve d'urgence. Le prélèvement de 12 500 dollars sur la provision financière de la tâche `[PROVISION] Réserve d'Urgence Humanitaire` (Ligne 24) neutralise le surcoût de la réparation sans solliciter de rallonge auprès du bailleur de fonds. Le rétablissement instantané des équipements frigorifiques garantit l'intégrité des vaccins de la seconde dose. Dans l'archive finale de référence, le Round 2 démarre le 22 juillet 2026.

Le scénario de clôture arrêté au 11 septembre 2026 porte les 81 lignes du WBS à 100 % sur une durée ProjectLibre de 140 jours. Cette conclusion appartient exclusivement à l'archive `Cloture`. Les exports EVM intermédiaires conservent leurs propres écarts et ne permettent pas, sans recalcul à date constante, d'affirmer que PV, EV et AC sont identiques ou que SPI et CPI valent 1,0.

---

## 2. CONFIGURATION DE PROJECTLIBRE EN MODE D'URGENCE ET RESSOURCES

Le déploiement d'une riposte épidémiologique impose un paramétrage exigeant propre à l'action humanitaire. Ce référentiel doit être reproduit fidèlement dans l'interface du logiciel.

### 2.1. Configuration de la dualité des calendriers (Urgence 6j vs Admin 5j)
Par défaut, le logiciel planifie les activités du lundi au vendredi. Ce projet requiert l'attribution de deux calendriers distincts selon le statut des ressources.
1. Créer le projet avec la date de début fixée au **lundi 2 mars 2026**.
2. Ouvrir l'onglet **Fichier** > **Calendrier**. Par défaut, le calendrier **Standard** est actif.
3. Cliquez sur le bouton **Nouveau** (New) pour créer un second calendrier. Nommez-le `Urgence Terrain` et validez.
4. Dans la grille visuelle du calendrier `Urgence Terrain`, sélectionnez la colonne de tous les samedis (lettre S).
5. Dans le volet de gauche, activez l'option **Temps travaillé** (Working time) et définissez les horaires (08:00 à 12:00 et 13:00 à 17:00). Cliquez sur **OK**.
6. Pour rétablir le calendrier `Standard` sur cinq jours, rouvrez l'onglet **Fichier** > **Calendrier**, sélectionnez `Standard`, cliquez sur l'en-tête des samedis et activez **Chômé** (Non-working time).
7. Ouvrez **Fichier** > **Informations sur le projet** (Project Information) et sélectionnez `Urgence Terrain` comme calendrier de base du projet maître.
8. Lors de la déclaration des ressources, attribuez le calendrier `Urgence Terrain` aux profils opérationnels (CM, LOG, CDF, SUP, EQV, DATA) et assignez le calendrier `Standard` (5j/7) pour l'administration (PM, FIN, EXT).

### 2.2. Paramétrage des Ressources, RBS, Groupe et Étiquettes de Matériel
Le chiffrage du projet s'effectue en dollars américains (USD). L'intégration combine les salaires horaires, les forfaits logistiques, la codification d'audit RBS, le filtrage par Groupe et les ressources matérielles.
* **Paramétrage de la devise :** Ouvrir **Fichier** > **Informations sur le projet** ou les options générales pour définir la devise sur `USD` ($).
* **Déclaration des salaires et forfaits :** Dans la table des ressources (Menu *Ressource* > *Ressources*), renseigner les taux horaires des personnels (ex: `15.00/h` pour les superviseurs) et compléter la colonne **Coût par utilisation** (Cost Per Use) pour les frais fixes de déploiement (50 $ par sortie pour les équipes de vaccination, 150 $ par activation de camion logistique, 500 $ pour les frais de représentation en comité des externes).
* **Saisie de la codification RBS :** Complétez la colonne textuelle **RBS** avec les identifiants hiérarchiques des départements (`1.1.ADM`, `1.2.MED`, `1.3.LOG`, `1.4.ME`, `1.5.SOC`, `2.1.EXT`). Cette codification servira au filtrage des tables budgétaires par département métier.
* **Saisie de la segmentation Groupe (Group) :** Renseignez la colonne textuelle **Groupe** avec les identifiants contractuels ou les libellés d'employeurs (`ONG Lead`, `Cadres Nationaux`, `Renforts Locaux`, `Institutionnels`, `Fournitures`). Cette segmentation permet un filtrage transversal indépendant de l'organigramme.
* **Déclaration des Matériels (Material Labels) :** Déclarez les ressources `Consommables Médicaux` (Taux 25.00 $) et `Accumulateurs de Froid` (Taux 12.50 $) en type **Matériel**. Renseignez la colonne **Étiquette de matériel** (Material Label) avec les mentions `Lot de 1000` et `Kit Froid`.
* **Affectation du mode d'imputation (Accrue At) :** Configurer la colonne *Imputation* sur **Prorata** pour le versement progressif des salaires. Basculer sur **Start** (Début) pour le décaissement immédiat de l'achat des consommables médicaux. Sélectionner **End** (Fin) pour l'imputation de la réserve d'urgence et le paiement forfaitaire des comités.

### 2.3. Saisie des Coûts Fixes et Arbitrage d'Imputation (Fixed Cost Accrual)
L'intégration des chantiers logistiques majeurs et du fonds d'urgence requiert une gestion distincte dans la table des Coûts. Le choix du mode d'imputation des coûts fixes (Fixed Cost Accrual) impacte directement l'analyse comptable EVM de trésorerie.

**Création de la Ligne Budgétaire de Réserve :**
1. Dans la table d'**Entrée**, insérez une tâche dans la Phase 3 (`3. FINANCEMENT ET RECRUTEMENT`) en Ligne 24, intitulée **`[PROVISION] Réserve d'Urgence Humanitaire`**.
2. Configurez sa durée sur **`100j`** (provision fil rouge couvrant toute la campagne) sans ressource humaine assignée.

**Saisie des forfaits et arbitrage comptable dans la table Coût :**
1. Faites un clic droit sur la petite case grise vide en haut à gauche du tableau Excel (au-dessus du numéro 1) et sélectionnez la table **Coût** (Cost).
2. Repérez la colonne **Coût Fixe** (Fixed Cost) et la colonne **Imputation des coûts fixes** (Fixed Cost Accrual).
3. Sur la tâche **`[PROVISION] Réserve d'Urgence Humanitaire`** (Ligne 24), saisissez **`25000`** en Coût Fixe et réglez l'imputation sur **Fin** (End).
4. Sur la **Ligne 30 (`Dédouanement et réception nationale`)**, saisissez directement **`5000`** en Coût Fixe et basculez l'imputation sur **Début** (Start) pour le paiement initial obligatoire des droits de douane.
5. Sur la **Ligne 73 (`Enquête de couverture LQAS`)**, saisissez **`20000`** en Coût Fixe et paramétrez l'imputation sur **Fin** (End) pour le règlement final sur facture de l'évaluation externe.
6. Sur toutes les autres tâches de production (Coût Fixe = 0 $), conservez le paramétrage par défaut **Prorata**.

### 2.4. Résolution de la gestion des durées décimales (Procédures Exactes)
L'interface de ProjectLibre repose sur une architecture Java Swing spécifique. L'absence de menu *Options* dans l'onglet *Fichier* s'explique par la disposition de l'interface de bureau. Les paramètres globaux se situent dans la barre d'outils d'accès rapide ou dans les menus natifs du système d'exploitation. La neutralisation des durées décimales privilégie l'accès direct aux tâches.

**Procédure 1 : Le ciblage des tâches majeures par boîte de dialogue**
L'interface bloque l'ouverture du bouton *Informations* si plusieurs lignes sont sélectionnées. Il est cependant inutile de modifier les 81 lignes du projet. Le recalcul décimal frappe uniquement les activités comportant des affectations multiples ou partielles (ex: Lignes 10, 11, 29, 35, 73).
1. Double-cliquez sur une tâche majeure individuelle (ex: Ligne 10 `Analyse épidémiologique`).
2. Dans la boîte de dialogue, ouvrez l'onglet **Avancé** (Advanced).
3. Le menu déroulant d'arbitrage (Capacité Fixe / Durée Fixe) y est obligatoirement actif. Sélectionnez **Durée Fixe** (Fixed Duration).
4. **Action clé complémentaire :** Décochez la case **Piloté par l'effort** (Effort Driven). Cette désactivation agit comme un verrouillage direct. Elle interdit au logiciel de diviser ou de multiplier la durée lors de l'ajout de ressources. Validez par **OK**.

**Procédure 2 : L'accès aux Préférences Globales selon l'OS**
* **Sur macOS :** Le menu des préférences générales se situe dans la barre de menu supérieure native Apple (`ProjectLibre > Préférences` ou raccourci `Cmd + ,`).
* **Sur Windows / Linux :** Les paramètres s'ouvrent via la petite icône en forme d'engrenages ou de globe située dans la barre d'accès rapide au-dessus du ruban, ou via le bouton central du logo ProjectLibre en haut à gauche. Ce menu abrite l'option *Type de tâche par défaut*.

---

## 3. BILAN HUMANITAIRE ET RETOURS D'EXPERIENCE (REX)

Dans le cadre de l'atelier sur les leçons apprises (Ligne 76), trois enseignements stratégiques sont enregistrés pour les futures réponses aux épidémies.

### 3.1. Sanctuarisation du Délai Biologique
Le respect inébranlable du délai réglementaire de 14 jours entre les deux doses de vaccin représente la clé du succès immunitaire de la campagne. La planification de la revue de mi-parcours durant cette fenêtre de repos forcé constitue un exemple parfait d'optimisation du temps dans les projets d'urgence.

### 3.2. Fiabilité des Systèmes de Données Mobiles
La numérisation des carnets de vaccination via des masques de saisie KoboToolbox a permis de compiler les données du Round 1 en un temps record de 3 jours (Ligne 56). Ce flux d'information rapide a facilité l'identification immédiate des poches de non-vaccination et guidé le plan de rattrapage.

### 3.3. Importance de la Maintenance Logistique Préventive
L'évaluation et la réhabilitation des équipements frigorifiques (Lignes 33 et 34) exécutées avant l'arrivée des vaccins au pays ont permis d'éviter des pertes catastrophiques de doses. Ce choix d'ingénierie confirme qu'il ne faut jamais expédier d'intrants pharmaceutiques sans avoir préalablement validé la qualification des stockages locaux.

---

## 4. CATALOGUE DES RAPPORTS INDISPENSABLES (DEBUT A FIN DE PROJET)

La soutenance d'un dossier de direction de projet humanitaire exige la production de justificatifs d'audit extraits du logiciel à chaque jalon majeur du cycle de vie.

### 4.1. Phase de Démarrage et Cadrage Initial (Baseline 0 - Mars/Avril 2026)
Ces documents attestent de la conformité de l'initialisation avant l'octroi des fonds par le bailleur.
* **Rapport 1 : Synthèse des Informations du Projet (Project Summary)**
  * *Emplacement :* Menu `Rapports > Général > Synthèse du projet` (Project Summary).
  * *Justification PMO :* Ce livrable certifie la date de lancement au 2 mars 2026, l'affectation du calendrier maître `Urgence Terrain` sur six jours par semaine, le chiffrage en USD et l'évaluation du budget de référence initial.
* **Rapport 2 : Tableau d'Entrée WBS et Dépendances**
  * *Emplacement :* Interface principale > Table d'Entrée > Fichier > Aperçu avant impression (orientation Portrait).
  * *Justification PMO :* Cette impression textuelle fige l'ordonnancement propre des 81 lignes, la hiérarchisation des 11 phases par indentation et l'absence réglementaire de prédécesseurs sur les lots récapitulatifs.
* **Rapport 3 : Tableau Budgétaire de Référence (Table Coût Initiale)**
  * *Emplacement :* Interface principale > Table `Coût` > Fichier > Imprimer PDF.
  * *Justification PMO :* Ce document fige la budgétisation ascendante. Il atteste de la saisie des coûts fixes (Dédouanement 5 000 $, Enquête LQAS 20 000 $) et de l'existence formelle de la provision d'urgence de 25 000 dollars en imputation *End*.

### 4.2. Phase d'Exécution et Suivi de Mi-parcours (Date d'état : 15 Mai 2026)
Ces exports justifient la gestion opérationnelle et l'identification des crises logistiques.
* **Rapport 4 : Rapport d'Utilisation des Ressources (Preuve du Nivellement)**
  * *Emplacement :* Menu `Rapports > Ressources > Utilisation des ressources` (Resource Usage).
  * *Justification PMO :* Ce justificatif social prouve le respect du nivellement opéré sur les superviseurs (SUP) au mois d'avril 2026. L'auditeur visualise la répartition fonctionnelle (trois experts en formation, trois en mobilisation) et constate la suspension automatique des heures de l'équipe administrative le samedi.
* **Rapport 5 : Tableau de Suivi Opérationnel (Table Suivi)**
  * *Emplacement :* Interface principale > Table `Suivi` (Date d'état au 15/05/2026) > Imprimer PDF.
  * *Justification PMO :* Ce livrable atteste de l'achèvement effectif à 100 % des huit premières phases (dont la clôture du Round 1) et matérialise l'état d'avancement asymétrique de la Phase 9 en attente du délai inter-doses.
* **Rapport 6 : Rapport d'Audit Budgétaire Intermédiaire (EVM Intermédiaire)**
  * *Emplacement :* Menu `Rapports > Coûts > Valeur Acquise` (Earned Value au 15/05/2026).
  * *Justification PMO :* Ce diagnostic financier atteste d'un indice CPI parfait de 1.0 sur le travail exécuté et signale en temps réel l'absorption du surcoût de 12 500 dollars imputé à la crise des frigos.

### 4.3. Phase de Clôture Finale et Reddition des Comptes (Date d'état : 11 Septembre 2026)
Ce package final constitue la reddition de comptes absolue livrée aux instances internationales.
* **Rapport 7 : Synthèse Officielle de Valeur Acquise Finale (As-Built EVM Report)**
  * *Emplacement :* Menu `Rapports > Coûts > Valeur Acquise` (Date d'état au 11/09/2026).
  * *Justification PMO :* Représente la pièce maîtresse de votre soutenance. Ce document certifie la symétrie absolue des comptes sur la Ligne 1 (`PV = EV = AC = Budget Figé`), affiche des indices SPI et CPI irréprochables (1.0) et prouve l'absorption du surcoût de la crise logistique par la réserve d'urgence.
* **Rapport 8 : Diagramme de Gantt Exécutif (Vue Repliée sur 11 Lignes)**
  * *Emplacement :* Gantt > Replier les 11 phases > Fichier > Aperçu avant impression > Paysage (1 page en largeur) > Imprimer PDF.
  * *Justification PMO :* Ce livrable graphique offre la photographie macroscopique exécutive du programme. Il tient sur une seule page PDF horizontale et illustre la progression des barres noires d'achèvement au-dessus des lignes de base grises.
* **Rapport 9 : La Double Archive Native (`.pod` et `.xml`)**
  * *Emplacement :* Menu Fichier > Enregistrer (`Campagne_OCV_2026_Cloture.pod`) et Enregistrer sous > Fichier XML (`Campagne_OCV_2026_Cloture.xml`).
  * *Justification PMO :* Cette double sauvegarde fige la base de données. Le fichier `.pod` sanctuarise votre travail sous ProjectLibre, tandis que l'export standardisé `.xml` assure la réouverture universelle du réseau PERT par les équipes d'épidémiologie du Ministère de la Santé (MSPP).
