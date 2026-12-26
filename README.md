# **AFCM Yalidine Analysis**

![R](https://img.shields.io/badge/R-276DC3?logo=r&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
[![Licence MIT](https://img.shields.io/badge/licence-MIT-blue)](LICENSE)

## **Description**

Ce projet a pour objectif d'analyser les réponses d'un questionnaire portant sur l'expérience utilisateur du site Yalidine en utilisant l'Analyse Factorielle des Correspondances Multiples (AFCM).

### **Objectifs principaux**

- Identifier les associations pertinentes entre les questions et réponses.
- Explorer les axes principaux de différenciation dans les données.
- Fournir des recommandations pour améliorer l'expérience utilisateur sur le site Yalidine.

---

## **Structure du projet**

- **Data** : Contient le fichier des données brutes issues du questionnaire.
- **Scripts** : Scripts R utilisés pour le traitement des données et l'AFCM.
- **Visualisations** : Graphiques générés à partir des analyses (biplots, contributions, etc.).
- **Rapport** : Rapport final contenant les analyses, interprétations et recommandations.

---

## **Fonctionnalités**

1. Nettoyage et préparation des données.
2. Transformation des données en tableau disjonctif.
3. Réalisation d’une AFCM avec le package **FactoMineR**.
4. Étude des valeurs propres et des contributions des modalités.
5. Visualisation des résultats avec **factoextra** et autres outils graphiques.
6. Proposition d'améliorations pour le site Yalidine.

---

## **Prérequis**

- **Python**
  - Pandas
- **R** (version 4.0 ou supérieure)
  - FactoMineR
  - factoextra
  - ggplot2

---

## **Installation et Utilisation**

1. Clonez le projet :
   ```bash
   git clone https://github.com/aachraf94/AFCM_YalidineWebSite_Analysis.git
   ```
2. Installez les packages R : `install.packages(c("FactoMineR", "factoextra", "ggplot2"))`.
3. Exécutez `Scripts/notebook.ipynb` (préparation des données), puis `Scripts/script.r` (AFCM et graphiques).

Les résultats commentés sont dans le [rapport](Rapport/Rapport%20TP%20AFCM%20-%20ANAD.pdf).

---

## **Exemple de résultat**

![Biplot des lignes et des colonnes](Visualisations/plot_biplot_ligne-colonne.png)

---

## **Auteur et licence**

[Achraf Abdelkebir](https://github.com/aachraf94), TP du module d'analyse de données (ANAD) à l'ESI. Code sous licence [MIT](LICENSE) ; les réponses au questionnaire et la marque Yalidine n'en font pas partie.
