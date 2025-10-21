# Projet personnel : Prévisions de la concentration en PM 2.5 dans l'air à Fontainebleau
## Description
L'objectif de ce projet est de prévoir la concentration de particules fines (PM 2.5) dans l'air à Fontainebleau pour la fin de 2025 et l'année 2026 complète.

Des recherches sur les particules fines PM 2.5 ont été réalisées avant de commencer le projet. Les renseignements viennent du site d'[AirParif](https://www.airparif.fr/les-particules-fines) et du site du site officiel du gouvernement du Canada : [Canada.ca](https://www.canada.ca/fr/sante-canada/services/publications/vie-saine/infographie-particules-fines.html
).

## Fichiers du repository
- Rapport : README.md
- Notebook : Previsions_PM25_Fontainebleau.ipynb
- Données : fontainebleau.csv
- Modèle : modele_projet_pm25_xgb.json

## Données
Les données utilisées dans ce projet viennent du site Airparif qui surveille la qualité de l'air dans la région Île-de-France et sont mises à disposition sous la licence **Open Database License (ODbL) v1.0**.

Pour plus d’informations, consultez la licence complète [ici](https://opendatacommons.org/licenses/odbl/1-0/).

L'unique modification apportée a été de créer un seul fichier contenant toutes les années. Chaque année était sauvegardée dans un seul fichier.

Informations :
- Source : [Airparif](https://data-airparif-asso.opendata.arcgis.com/search?tags=station%2CZone%2520rurale%2520Sud-Est%2520-%2520For%25C3%25AAt%2520de%2520Fontainebleau)
- Données : horaires entre le 01/01/2019 à 01:00 et le 27/09/2025 à 21:00
- Variables présentes : "PM25", "NO2", "SO2", "NO", "NOX", "O3"
- Unité des variables : $\text{µg/m}^3$

## Contenu du notebook
1. Nettoyage des données (gestion des données manquantes et négatives)
2. Modèle XGBoost
3. Prévisions
4. Conclusion