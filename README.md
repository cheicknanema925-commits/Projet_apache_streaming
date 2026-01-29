# 🚀 Architecture & Analyse de Flux en Temps Réel  
## Apache Spark Streaming – Pipeline Big Data Temps Réel

Ce dépôt présente la **documentation technique complète** d’un projet de traitement de données massives en temps réel basé sur **Apache Spark Streaming**.

> ⚠️ Les scripts sources (`.py` / `.scala`) ont été perdus lors d’une migration.  
> ✅ Ce dépôt conserve néanmoins **l’intégralité de la conception logique**, de **l’architecture du système**, du **pipeline de traitement**, ainsi que les **résultats analytiques** et les **visualisations finales** obtenues.

---

## 🧭 Contexte & Objectifs du Projet

L’objectif principal de ce projet est la mise en place d’un **pipeline Big Data temps réel** capable de :

- ingérer des flux continus de données,
- traiter et transformer les données à la volée,
- calculer des **KPI instantanés**,
- afficher les résultats via une **interface web dynamique**.

### 🎯 Cas d’usage réel
Cette architecture est directement applicable à des projets concrets tels que **SangConnect**, notamment pour :
- le suivi en temps réel des stocks de sang,
- l’identification rapide des pénuries critiques,
- l’aide à la prise de décision dans les hôpitaux du Sénégal.

---

## 🏗️ Architecture Technique du Système

Le système repose sur une **architecture distribuée, découplée et tolérante aux pannes**, organisée selon le schéma suivant :

> **Ingestion → Traitement → Visualisation**

### 🔹 Vue Globale de l’Infrastructure

![Architecture du système](Images/Architecture_du_systeme.jpg)

**Principes clés :**
- séparation claire des responsabilités,
- scalabilité horizontale,
- tolérance aux pannes,
- faible latence de bout en bout.

---

## ⚡ Moteur de Traitement : Apache Spark Streaming

Apache Spark Streaming est utilisé comme **moteur central de calcul**, configuré en **micro-batchs**, afin de garantir :

- un traitement quasi temps réel,
- une forte capacité de calcul distribué,
- une bonne résilience aux défaillances.

![Architecture Spark Streaming](Images/Architecture_spark_streaming.png)  
![Flux de données Spark](Images/Architecture_spark_streaming2.png)

---

## 🔄 Pipeline de Traitement (ETL Streaming)

Le pipeline ETL est structuré en **trois grandes étapes logiques**, assurant la qualité et la cohérence des données en sortie.

---

### 🟢 Étape 1 : Ingestion & Initialisation

- Connexion aux sources de streaming :
  - Apache Kafka
  - Sockets réseau
- Création des flux via :
  - `DStreams`
  - ou `Structured Streaming`

Objectif :
- capter les événements en continu,
- structurer les données dès leur arrivée.

![Phase d’ingestion](Images/traitement1.png)

---

### 🟡 Étape 2 : Transformation & Agrégation

Cette étape constitue le **cœur métier du pipeline**.

Traitements appliqués :
- nettoyage et filtrage des données invalides,
- gestion des valeurs manquantes,
- fenêtrage temporel (*windowing*),
- calcul de moyennes mobiles et d’agrégats temps réel,
- jointures avec des données de référence.

![Logique de transformation](Images/traitement2.png)

---

### 🔵 Étape 3 : Sortie & Préparation pour la Visualisation

- structuration des résultats analytiques,
- préparation des datasets pour l’affichage web,
- exposition des données vers la couche de visualisation.

![Finalisation du pipeline](Images/traitement3.png)

---

## 📊 Visualisation & Résultats

Les résultats sont affichés via une **interface web** s’appuyant sur **Matplotlib**, permettant :

- la génération de graphiques dynamiques,
- le suivi en temps réel des indicateurs clés,
- l’analyse visuelle des tendances et anomalies.

📌 Les graphiques sont générés côté backend et exposés dans l’interface web.

![Tableau de bord final](Images/visualisation.png)

---

## 🛠️ Stack Technologique

- **Moteur de calcul** : Apache Spark Streaming  
- **Ingestion des flux** : Apache Kafka  
- **Traitement distribué** : Spark Core  
- **Visualisation** : Matplotlib  
- **Interface web** : Application web légère (backend Python)

---

## 🎓 Compétences & Savoir-faire Validés

- conception d’architectures Big Data temps réel,
- mise en place de pipelines de streaming distribués,
- configuration et optimisation de Spark Streaming,
- gestion de la tolérance aux pannes (checkpoints),
- calcul de KPI temps réel,
- visualisation de données via Matplotlib,
- exposition de résultats analytiques via interface web.

---

## ✨ Conclusion

> Ce projet illustre ma capacité à **concevoir des pipelines Big Data temps réel**, à **traiter des flux continus de données** et à **transformer ces données en indicateurs exploitables**, avec une visualisation claire et efficace orientée décision.

---

📌 *Ce dépôt met l’accent sur l’architecture, la logique métier et les résultats, indépendamment de la disponibilité du code source.*

