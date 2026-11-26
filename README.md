# Détection d'anomalies sur les lignes fibre optique (XPON)

Projet réalisé dans le cadre du module *Machine Learning* (ENET'Com, 2e année IDSD, 2026 – 2027).

**Équipe :** Chtourou Haitham, Bahloul Youssef

## Objectif

Détecter automatiquement les lignes fibre optique au comportement anormal à partir de leurs mesures de puissance optique, y compris les lignes que les règles de contrôle fixes ne détectent pas.

## Démarche

1. Compréhension des données et des règles de contrôle métier
2. Nettoyage (doublons, types, valeurs manquantes, valeurs parasites)
3. Enrichissement avec les tables de référence du réseau (type de carte, marque)
4. Exploration (distributions, analyse par carte et par type, corrélations)
5. Préparation des variables
6. Modèles non supervisés : Isolation Forest et Local Outlier Factor
7. Évaluation par comparaison avec les règles de contrôle
8. Analyse des limites

## Données

Les données ne sont pas publiées dans ce dépôt. Elles sont partagées séparément avec l'enseignant.

- `XPON_QUALIF` : mesures de puissance et états de chaque ligne
- `OLT_CARTE`, `OLT_CHASSIS`, `MARQUE` : tables de référence du matériel
- `Infos.docx` : règles de contrôle utilisées pour l'évaluation

## Technologies

Python, pandas, matplotlib, seaborn, scikit-learn, Google Colab
