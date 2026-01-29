\# 🚀 Architecture \& Analyse de Flux en Temps Réel : Apache Spark Streaming



Ce dépôt présente la documentation technique et les résultats d'un projet de traitement de données massives en temps réel. Bien que les scripts sources (.py/.scala) aient été perdus lors d'une migration, ce dossier archive l'intégralité de la conception logique, de l'infrastructure et des tableaux de bord obtenus.



---



\## 📝 Présentation du Projet

L'objectif de ce projet était de mettre en place un pipeline capable d'ingérer des flux de données continus, de les transformer à la volée et de fournir des indicateurs de performance (KPI) instantanés. Ce type d'architecture est directement applicable à des projets comme \*\*SangConnect\*\* pour le suivi en temps réel des stocks de sang et des besoins urgents dans les hôpitaux du Sénégal.



---



\## 🏗️ Architecture Technique du Système

Le système repose sur une architecture découplée permettant une haute disponibilité et une tolérance aux pannes. 



\### 1. Schéma Global de l'Infrastructure

L'architecture suit le modèle Ingestion -> Traitement -> Stockage/Visualisation.

!\[Architecture du système](Images/Architecture\_du\_systeme.jpg)



\### 2. Focus sur le moteur Spark Streaming

Le moteur Spark Streaming a été configuré pour traiter des micro-batchs, permettant une latence minimale entre l'arrivée d'une donnée et son analyse.

!\[Détails Spark Streaming](Images/Architecture\_spark\_streaming.png)

!\[Flux de données Spark](Images/Architecture\_spark\_streaming2.png)



---



\## ⚙️ Pipeline de Traitement (ETL Stream)

Le traitement des données a été segmenté en plusieurs étapes logiques critiques pour garantir la qualité de la donnée sortante.



\### Étape 1 : Ingestion et Initialisation

Mise en place des `DStreams` ou `Structured Streaming` pour écouter les sources (Kafka/Sockets).

!\[Phase d'initialisation](Images/traitement1.png)



\### Étape 2 : Transformation et Agrégation

C'est ici qu'intervient la logique métier : 

\* Nettoyage des données corrompues.

\* Fenêtrage temporel (Windowing) pour calculer des moyennes mobiles.

\* Jointures entre le flux et des données de référence.

!\[Logique de traitement](Images/traitement2.png)



\### Étape 3 : Sink et Sortie de Données

Préparation des structures de données finales pour être consommées par la couche de visualisation.

!\[Finalisation du traitement](Images/traitement3.png)



---



\## 📊 Résultats et Visualisation (Insights)

La finalité du pipeline est la production de rapports dynamiques. Ces visuels permettent de surveiller les tendances, d'identifier les anomalies et de prendre des décisions basées sur des faits en temps réel.



!\[Tableau de bord final](Images/visualisation.png)



---



\## 🛠️ Stack Technologique

\* \*\*Moteur de calcul :\*\* Apache Spark Streaming (Core engine)

\* \*\*Ingestion :\*\* Kafka (Pipeline de messages)

\* \*\*Visualisation :\*\* Power BI / Dashboards interactifs

\* \*\*Analyse Avancée :\*\* Implémentation de calculs de croissance (YoY) et de répartition (Contribution Share).



---



\## 🎓 Compétences Validées

\* Configuration de clusters Spark pour le streaming.

\* Gestion de la tolérance aux pannes (Checkpoints).

\* Optimisation des performances de calcul distribué.

\* Conception de tableaux de bord décisionnels en temps réel.



---

\*Ce projet témoigne de ma capacité à concevoir des architectures Big Data complexes et à extraire de la valeur à partir de données en mouvement.\*

