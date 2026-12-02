# Combien de places de stationnement vélo figurent sur la carte ?

Dans le secteur Homme de Fer à Strasbourg, l’extrait OpenStreetMap du **2 décembre 2026 à 17 h 39 UTC** contient **86 objets** marqués `amenity=bicycle_parking`. Une capacité numérique est renseignée sur 85 objets. Leur somme est de **1 282 places déclarées**. Le dernier objet ne précise aucun nombre. La couverture du tag est donc de **85/86 (98,8 %)**, avec 85 nœuds et un chemin pour l’ensemble de l’extrait.

[Ouvrir la requête dans Overpass Turbo](https://overpass-turbo.eu/?Q=%7B%7Bdata%3Aoverpass%2Cserver%3Dhttps%3A%2F%2Fmaps.vk.com%2Fosm%2Ftools%2Foverpass%2Fapi%2F%7D%7D%0A%2F%2F+Strasbourg%2C+secteur+Homme+de+Fer.+Limites+fixes%2C+pas+toute+la+ville.%0A%2F%2F+CSV+et+fiche+de+calcul+%3A+https%3A%2F%2Fgithub.com%2Fbulldo-gs%2Fbicycle-parking-capacity-audit%0A%5Bout%3Ajson%5D%5Btimeout%3A20%5D%3B%0Anwr%5B%22amenity%22%3D%22bicycle_parking%22%5D%2848.5810%2C7.7430%2C48.5845%2C7.7500%29%3B%0Aout+center%3B%0A&C=48.58275%3B7.7465%3B16) et cliquer sur **Exécuter / Run**. Les données actuelles peuvent avoir évolué. [Télécharger le classeur pour Google Sheets, LibreOffice ou Excel](https://github.com/bulldo-gs/bicycle-parking-capacity-audit/releases/download/v1.0.0/controle-capacite.xlsx). Le [CSV daté](strasbourg.csv) contient la valeur brute du tag et un lien vers chaque objet.

[Ouvrir la carte sur uMap](https://umap.openstreetmap.fr/fr/map/stationnement-velo-a-strasbourg-autour-de-la-place_1493022). La couche orange signale l’emplacement sans capacité renseignée. Chaque repère renvoie à son objet OpenStreetMap.

## Atelier pour une association vélo

1. Dans **Bilan**, comparer le nombre d’objets au sous-total des places déclarées. Chaque objet peut représenter plusieurs places. Cet inventaire inclut tous les accès et types de stationnement du secteur. Des équipements peuvent manquer, être décrits deux fois ou avoir changé. Le sous-total décrit les valeurs cartographiées et ne donne pas le nombre de places libres.
2. Dans **Atelier**, chercher `node/10610870647`. Une seule capacité manque. Pour simuler un relevé, saisir **6** dans **B48**. Le côté Atelier passe à 1 288 places déclarées et 86 valeurs connues. La colonne Source OSM conserve 1 282. Cette modification se fait dans votre classeur.
3. Remplacer le 6 par **0**. Le sous-total redescend à 1 282, mais les 86 valeurs restent connues. Effacer la cellule fait revenir l’objet dans les valeurs manquantes. Un texte tel que `~10` demande une vérification.

Pour étudier un autre secteur, remplacer les quatre coordonnées de [la requête](strasbourg.overpassql) dans l’ordre sud, ouest, nord, est. Limites de l’exercice : 48.5810, 7.7430, 48.5845, 7.7500. Un nouveau secteur nécessite son propre extrait, son propre décompte et ses propres formules couvrant toutes ses lignes. Les IDs de nœud, chemin et relation restent accompagnés du type. Le tableau conserve un zéro explicite et classe les capacités non numériques à part.

## English field note

The fixed Strasbourg block contains 86 mapped objects, 85 numeric capacities and 1,282 tagged bicycle spaces. One object lacks a capacity. Change its practice cell to six, zero, then blank and compare the two workbook columns. The source table stays available for a second facilitator. The time on the capture refers to the Overpass data snapshot. Compare a later run against its own timestamp and boundary.

## Sources et réutilisation

Un [contributeur du forum OSM France](https://forum.openstreetmap.fr/t/compter-des-places-de-parking/35186) demandait comment additionner les capacités. Un second décrivait son export CSV vers un tableur. La [documentation du tag](https://wiki.openstreetmap.org/wiki/Tag:amenity%3Dbicycle_parking) définit la capacité et les types d’objets. Un agent a reproduit cette requête dans Overpass et comparé les identifiants et les valeurs à l’extrait cartographique de l’API OpenStreetMap.

Données © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), sous [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/), y compris les données du classeur et du CSV. La requête et le texte pédagogique originaux de bulldo.gs sont placés sous [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Aucune saisie sur la carte n’est nécessaire pour cet atelier.
