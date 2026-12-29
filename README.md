# OÙKIFÉBO

OÙKIFÉBO (anciennement Météo Montagne) est une application web de météo pour la montagne (trail, randonnée, alpinisme, escalade, ski de randonnée, parapente), centrée sur une carte et sur les modèles français AROME et ARPEGE.

**En ligne** : https://sbvvnv688f-commits.github.io/MeteOutdoor/

## Fonctions

- **Carte** : temps, vent, pluie, neige, regel, couverture nuageuse croisée avec le relief, radar de pluie, zones « Où ki fé bo ? » par sport, risque d'avalanche par massif, pentes et itinéraires hivernaux de l'IGN, ombres, balises de vent (FFVL, Pioupiou), sites de vol libre, webcams ; curseur horaire sur 24 h et frise de 7 jours.
- **Point** : prévisions heure par heure et sur 7 jours, vigilance Météo-France du département, météogramme (nuages par altitude, isotherme 0 °C, vent), meilleurs créneaux par sport, mode parapente (sondage, plafond des thermiques).
- **Modèles** : 18 modèles superposés (AROME, ARPEGE, ECMWF, ICON, GFS et modèles des pays voisins), coupe verticale.
- **Neige & BERA** : bulletin d'avalanche de Météo-France (aujourd'hui et demain, sans clé), cumuls de neige, limite pluie-neige, regel nocturne.

Outil d'aide à la décision : il ne remplace ni le bulletin Météo-France ni le BERA.

## Fonctionnement

Un seul fichier `index.html` (HTML, CSS, JavaScript), sans framework ni compilation. Leaflet 1.9.4 est chargé depuis cdnjs. Toutes les données sont demandées directement par le navigateur ; les réglages restent sur l'appareil (`localStorage`). La carte lit les prévisions dans les fichiers publics d'Open-Meteo (ni clé ni quota) avec le lecteur `@openmeteo/file-reader`, chargé à la demande depuis jsDelivr.

## Essai en local

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Puis ouvrir http://127.0.0.1:8000/ (pas en `file://`).

## Clés personnelles

Seules les webcams (API Windy) demandent une clé gratuite, saisie dans l'application et enregistrée sur l'appareil uniquement. Une clé Météo-France (API « Données Publiques BRA ») reste facultative : elle ne sert que de secours pour le BERA. Aucune clé ne doit figurer dans ce dépôt public.

## Sources

Prévisions : Météo-France (AROME, ARPEGE, licence Etalab), DWD, ECMWF, NOAA, MétéoSuisse, ItaliaMeteo-ARPAE, GeoSphere Austria, DMI, CHMI, KNMI, Met Office, Environnement Canada, CMA et JMA, via [Open-Meteo](https://open-meteo.com/) (API : usage non commercial ; fichiers publics : CC BY 4.0). BERA et vigilance : Météo-France (Licence Ouverte) ; le BERA est relayé par le réseau européen des services d'avalanche (EAWS). Pentes et itinéraires hivernaux : © IGN. Relief : Mapzen / AWS Terrain Tiles. Fonds : OpenStreetMap, OpenTopoMap, Esri. Balises : FFVL (data.gouv.fr), OpenWindMap (ex-Pioupiou). Sites : FFVL, OpenStreetMap. Radar : RainViewer. Satellite et foudre : EUMETSAT. Webcams : windy.com.

## Mise en ligne

GitHub Pages publie la branche `main` (dossier racine). Le développement se fait sur des branches, fusionnées dans `main` après validation. Le numéro de version est affiché en bas des paramètres (roue dentée).
