# TBI_NORTHWIND

# Projet TBI – Data Warehouse & Dashboard Power BI (Northwind)

## Étudiante
**TEBRI Safia**  
Master 1 Big Data Analytics  
Année universitaire : **2025/2026**

## Encadrante
Mme **MEKAHLIA**

---

##  Description du projet

Ce projet a été réalisé dans le cadre du module **Business Intelligence (TBI)**.  
Il consiste à concevoir et implémenter un **Data Warehouse** ainsi qu’un **tableau de bord analytique** permettant d’analyser l’activité commerciale de la base **Northwind**.

Les données proviennent de **deux sources hétérogènes** :
- **SQL Server (SSMS)**
- **Microsoft Access**

L’objectif principal est d’intégrer, nettoyer, transformer et analyser ces données afin de produire des **indicateurs décisionnels** via **Power BI** et des **visualisations Python**.

---

## Objectifs du projet

- Centraliser les données provenant de SQL Server et Access  
- Nettoyer et harmoniser les données (ETL)
- Concevoir un **modèle en étoile (Star Schema)**
- Créer les dimensions :
  - `Dim_Employee`
  - `Dim_Clients`
  - `Dim_Temps`
- Construire la table de faits :
  - `TF_Commandes`
- Développer un **dashboard interactif Power BI**
- Intégrer des **visualisations Python** pour une analyse avancée

---

## Outils et technologies utilisés

- Power BI Desktop  
- Power Query (M)  
- Python (pandas, matplotlib)  
- SQL Server Management Studio (SSMS)  
- Microsoft Access  

---

## Architecture de la solution

1. Extraction des données depuis SQL Server et Access  
2. Transformation et nettoyage via Power Query  
3. Modélisation décisionnelle (schéma en étoile)  
4. Création de la table de faits et des dimensions  
5. Visualisation et analyse via Power BI et Python  

---

## Sources de données

### SQL Server – Northwind
- Customers  
- Employees  
- Orders  
- Territories  
- Region  

### Microsoft Access
- Customers  
- Employees  
- Orders  

---

## Processus ETL

### Nettoyage des données
- Suppression des doublons  
- Harmonisation des formats  
- Gestion des valeurs nulles  
- Normalisation des noms de colonnes  

### Modélisation des dimensions

#### Dim_Employee
- Fusion Employees (SSMS + Access)  
- Enrichissement avec Territories et Region  
- Ajout d’une clé séquentielle  
- Ajout d’une colonne `source_prod`  

#### Dim_Clients
- Union Customers (SSMS + Access)  
- Attributs : CompanyName, City, Country  
- Clé séquentielle  

#### Dim_Temps
- Créée via code M  
- Période : 1990 – 2010  
- Attributs : Année, Mois_Année  

---

## Table de faits

### TF_Commandes

**Granularité :**
- Mois  
- Client  
- Employé  

**Mesures :**
- `NBR_COMMANDES_LIVREE`  
- `NBR_COMMANDES_NON_LIVREE`  

---

## Modèle décisionnel

- Modèle en étoile  
- Relations entre la table de faits et les dimensions  
- Analyse multidimensionnelle facilitée  

---

## Visualisations

### Power BI
- Commandes livrées / non livrées  
- Performances des employés  
- Clients à risque  
- Évolution temporelle  
- Carte géographique  

### Python
- Analyse des tendances  
- Répartition des clients à risque  
- Performances logistiques  

---

## Analyse géographique

- Carte Power BI interactive  
- Taille des bulles basée sur les commandes livrées  
- Filtrage dynamique par pays ou ville  

---

## Conclusion

Ce projet démontre la mise en place réussie d’un **Data Warehouse décisionnel** à partir de données multi-sources.  
L’intégration de **Power BI** et **Python** permet une analyse complète, interactive et orientée décision.

---

**Projet réalisé par : TEBRI Safia**
