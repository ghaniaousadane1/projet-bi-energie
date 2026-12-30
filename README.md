# Analyse de la production et de la consommation énergétique

Projet de Business Intelligence réalisé en équipe (UMMTO, 4e année Ingénieur IA, 2026/2027).
Données internes simulées : 12 sites, 60 installations, 1er semestre 2026.

## Contenu
| Dossier | Contenu |
|---|---|
| 01_OLTP | Base opérationnelle : scripts SQL, données, schémas |
| 02_Entrepot | Entrepôt en constellation |
| 03_ETL | SSIS et SQL : staging, nettoyage, chargement |
| 04_Cube_OLAP | Cube SSAS et captures |
| 05_Requetes_KPI | Requêtes et indicateurs |
| 06_Tableau_de_bord | Captures Power BI |
| 07_Rapport | Rapport final |

## Ma contribution (Ghania Ousadane)
- ETL avec SSIS et SQL : extraction, nettoyage, contrôle qualité, chargement
- Tableau de bord Power BI

## Résultats
- 100 lignes externes : 98 chargées, 2 rejetées, 15 anomalies tracées
- Taux de couverture global : 118,77 %

## Aperçu
![Tableau de bord](06_Tableau_de_bord/vue_generale.png)

## Exécution
Voir `03_ETL/NOTICE_REPRODUCTION.txt`. Adapter les connexions et les chemins à votre machine.
