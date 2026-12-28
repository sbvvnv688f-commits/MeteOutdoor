# OÙKIFÉBO

OÙKIFÉBO (anciennement Météo Montagne) est une application web de météo pour la montagne (trail, randonnée, alpinisme, escalade, ski de randonnée, parapente), centrée sur une carte et sur les modèles français AROME et ARPEGE.

**En ligne** : https://sbvvnv688f-commits.github.io/MeteOutdoor/

## Fonctions

- **Carte** : temps, vent, pluie, mer de nuages, balises de vent (FFVL, Pioupiou), sites de vol libre, webcams ; curseur horaire sur 24 h et changement de jour.
- **Point** : conditions, météogramme (nuages par altitude, isotherme 0 °C, vent), meilleurs créneaux par sport.
- **Modèles** : AROME HD, AROME, ARPEGE, ECMWF, ICON et GFS superposés, synthèse par jour.
- **Neige & BERA** : bulletin d'avalanche Météo-France, cumuls de neige, limite pluie-neige, regel nocturne.

Outil d'aide à la décision : il ne remplace ni le bulletin Météo-France ni le BERA.

## Fonctionnement

Un seul fichier `index.html` (HTML, CSS, JavaScript), sans framework ni compilation. Leaflet 1.9.4 est chargé depuis cdnjs. Toutes les données sont demandées directement par le navigateur ; les réglages restent sur l'appareil (`localStorage`).

## Essai en local

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Puis ouvrir http://127.0.0.1:8000/ (pas en `file://`).

## Clés personnelles

Le BERA (API « Données Publiques BRA » de Météo-France) et les webcams (API Windy) demandent chacun une clé gratuite, saisie dans l'application et enregistrée sur l'appareil uniquement. Aucune clé ne doit figurer dans ce dépôt public.

## Sources

Prévisions : Météo-France (AROME, ARPEGE, licence Etalab), DWD, ECMWF, NOAA via [Open-Meteo](https://open-meteo.com/) (usage non commercial). Relief : Mapzen / AWS Terrain Tiles. Fonds : OpenStreetMap, OpenTopoMap, Esri. Balises : FFVL, Pioupiou. Sites : FFVL, OpenStreetMap. Webcams : windy.com. BERA : Météo-France.

## Mise en ligne

GitHub Pages publie la branche `main` (dossier racine). Le développement se fait sur des branches, fusionnées dans `main` après validation. Le numéro de version est affiché dans « Aide, légende et réglages ».
