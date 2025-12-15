Titre du Projet : Modélisation d'un Data Warehouse (ETL) et Conception d'un Tableau de Bord Analytique Hybride pour le Pilotage des Commandes Northwind.


1. PRE-REQUIS ET ENVIRONNEMENT
	1.1. Logiciels et Sources de Données
		-Power BI Desktop (version récente)
		-Accès à une base de données Northwind sur SQL Server
		-Accès à un fichier Microsoft Access contenant les données complémentaires Northwind.
	1.2. Configuration PythonPython doit être installé sur machine
		-L'environnement Python doit être configuré dans Power BI Desktop (Options > Paramètres des scripts Python)
		-Les bibliothèques suivantes sont nécessaires et doivent être installées :pip install pandas matplotlib seaborn

2. ETAPES DE REPRODUCTION
	2.1. Partie ETL (Power Query)
	Le processus ETL (Extraction, Transformation, Chargement) construit le Data Warehouse
		-Ouvrir le Fichier : Ouvrir le fichier Power BI (.pbix)
		-Mise à Jour des Sources : Dans Power Query, mettre à jour les requêtes sources (SQL Server et Access) pour qu'elles pointent vers vos chemins de fichiers et vos identifiants de connexion locaux
		-Exécution : Fermer et appliquer les modifications. Power BI exécutera l'ETL complet : consolidation multi-source, modélisation des dimensions (Dim_Client, Dim_Employee, Dim_Temps) et création de la table de faits agrégée (TF_Commandes).

	2.2. Exécution des Scripts Python
	Pour chaque visualisation Python, assurez-vous que les champs requis sont bien glissés dans la zone Valeurs du visuel pour créer le DataFrame dataset
	Visualisation                       Champs Nécessaires (Power BI Valeurs)
	Tendance des Livraisons             mois_annee, nbr_commandes_livree, 							    nbr_commandes_non_livree
	Performance des Employés	    Nom de l'Employé, nbr_commandes_livree, 						    nbr_commandes_non_livree
	Clients à Risque	            CompanyName, nbr_commandes_non_livree

Note de Robustesse : Chaque script Python inclut la conversion dataset['mois_annee'].astype(str) pour garantir la compatibilité avec matplotlib et éviter l'erreur de type de données.

3. JUSTIFICATION DES CHOIX TECHNIQUES
	3.1. Architecture Data Warehouse
		Schéma en Étoile : Choisi pour sa performance en lecture analytique et sa clarté. Il sépare les Faits (TF_Commandes) agrégés des Dimensions (Dim_Temps, etc.).
		ETL via Power Query : Retenu pour gérer l'intégralité de la chaîne ETL dans l'environnement Power BI, permettant la consolidation facile des sources hétérogènes (SQL et Access) et l'utilisation de l'opération Regrouper par pour l'agrégation de la table de faits.
		Clés Séquentielles : Utilisées dans les dimensions pour assurer l'intégrité référentielle et éviter la dépendance aux clés de production.
	
	3.2. Intégration et Librairies Python
		Intégration Python : Ajoutée pour dépasser les limitations des visuels natifs de Power BI et permettre la création de visualisations personnalisées et d'analyses de second niveau (ex : tri des clients à risque).
		Librairies Pandas : Essentielle pour la manipulation de DataFrames, l'agrégation, et l'implémentation de solutions de robustesse (conversion de type de données) nécessaires à l'interopérabilité avec Power BI.
		Matplotlib & Seaborn : Fournissent une flexibilité de personnalisation graphique supérieure, utilisées ici pour présenter la tendance temporelle et la performance des employés de manière claire et professionnelle.


Projet réalisé par TEBRI Safia.