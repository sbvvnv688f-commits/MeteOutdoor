# OÙKIFÉBO (dépôt MeteOutdoor, à renommer) : instructions du projet

Réponds en français, de façon directe. Exécute toi-même les commandes possibles ; ne sollicite l'utilisateur que pour une décision, une connexion ou une clé.

## 1. Contexte

- **Utilisateur** : pratiquant de trail, randonnée, alpinisme, escalade, ski de randonnée et parapente, surtout dans les Alpes du Nord. Usage principal : iPhone, Safari.
- **But** : décider où et quand sortir, à partir d'une carte centrale, avec les modèles locaux français (AROME, ARPEGE).
- **Dépôt** : https://github.com/sbvvnv688f-commits/MeteOutdoor (public)
- **En ligne** : https://sbvvnv688f-commits.github.io/MeteOutdoor/ (GitHub Pages, branche `main`, dossier racine)
- **Nom** : OÙKIFÉBO (ancien nom : Météo Montagne). Sans accents quand le support l'exige (nom de dépôt, fichiers) : `OUKIFEBO`. Les clés `localStorage` gardent le préfixe `mm_`.
- **Logo** : manche à air et soleil (piste 29), dans `logo.svg` (icône d'onglet, mât et contour clairs en thème sombre) et en SVG dans l'en-tête (`currentColor`). Couleurs : encre, bleu #257de0, jaune #f6b400. Icône d'écran d'accueil : `apple-touch-icon.png` (180 px, fond blanc opaque, rendu depuis le même dessin).
- **Version** : v31 (affichée en bas des paramètres, `#verTxt`, et en tête du diagnostic `seaDiag`). Augmenter les deux occurrences à chaque mise en ligne.
- **Essai local** : `python -m http.server 8000 --bind 127.0.0.1` à la racine, puis http://127.0.0.1:8000/. Jamais `file://`.

## 2. État technique

- Un seul fichier, `index.html` (environ 1 350 lignes) : HTML, CSS et JavaScript sans framework ni étape de compilation.
- Leaflet 1.9.4, chargé depuis cdnjs. Graphiques dessinés sur canvas.
- Aucun serveur : toutes les API sont appelées depuis le navigateur.
- Réglages dans `localStorage`, clés préfixées `mm_` (`mm_layers` porte aussi `bera`) : `mm_place`, `mm_favs`, `mm_model`, `mm_off`, `mm_layers`, `mm_param`, `mm_view`, `mm_base`, `mm_massif`, `mm_massifs`, `mm_mfkey`, `mm_windykey`, `mm_legend` (légende repliée), `mm_sport` (sport choisi), `mm_theme` (auto, light ou dark), `mm_altlv` (niveau du vent en altitude : 850, 800 ou 700), `mm_boardsrc` (favoris ou lieux de la carte), `mm_basev` (marqueur : fond « Plan » appliqué une fois par défaut), `mm_seen` (accueil du premier lancement déjà vu), `mm_configs` (configurations d'affichage), `mm_quota` (compteur du jour des appels Open-Meteo estimés), `mm_apidown` (heure jusqu'à laquelle l'API n'est plus appelée après un refus pour quota).

**Interface (depuis la v13)** : plus d'onglets en haut. La carte occupe tout l'écran sous l'en-tête (logo, recherche).

| Élément | Contenu |
|---|---|
| Carte (accueil) | Carte plein écran, curseur 0-23 h, flèches de jour ; boutons en bas à droite, au-dessus du bandeau horaire : Affichage (carrés superposés), « Ma position », Paramètres (roue) |
| Affichage (`#menu`) | En haut les configurations (une par sport par défaut, plus celles créées ; appliquer, renommer, supprimer, rétablir), puis tout ce qu'on peut afficher : fond de carte, météo, couches |
| Paramètres (`#settings`) | Apparence, aller à une zone, clés API, état des sources et diagnostic, aide, version |
| Panneau du point (`#sheet`) | S'ouvre par un appui sur un pictogramme météo, un double appui ou un appui long sur la carte, ou « Voir les prévisions ici ». Onglets : Prévisions (conditions, météogramme, créneaux), Neige & BERA, Avancé (comparaison des modèles) |

Un appui simple sur la carte : altitude de la mer de nuages si la couche est affichée ; le zoom au double appui de Leaflet est désactivé. Couche BERA : massifs colorés selon le risque maximal (`loadBeraMap`, `drawBeraMap`), avec la clé Météo-France.

**Fonctions principales**

- Carte : `initMap`, `setBase`, `wxPoints` (pictogrammes météo : favoris puis villes de `VILLES`, sans chevauchement, jamais de quadrillage), `lattice` (grille de la mer de nuages), `setMapT`, `refreshLayers`
- Panneau et menu : `openPoint`, `openSheet`, `sheetMode` (mi-hauteur ou plein écran sur téléphone, poignée `#sheetGrab`), `markPoint` (repère du point ouvert), `setPane`, `openMenu`, `openSettings`, `closeMenu` (ferme les deux), `syncMenu`
- Sport choisi (`S.sport`, clé `mm_sport`, `setSport`) : il commande le score, les tuiles (`renderNow`), la ligne unique du météogramme et les créneaux du volet, ainsi que le classement
- Synthèse du jour par règles : `synthDay`, `renderSynth`
- Zones « Où ki fé bo ? » (bouton `#btnWhere`, barre `#zbar`) : `setZones`, `zoneGrid` (maille la plus fine tenant en 120 points sur l'étendue visible), `loadZones` (requête légère `ZV` : 19 variables, un seul jour, environ 2 appels par point, cache `zoneCache` ; ne jamais revenir aux profils complets, qui ont épuisé le quota horaire d'Open-Meteo en v22), `zoneVal` (meilleure moyenne sur 3 h de jour), `drawZones`, état `ZN`, volet Leaflet `zone`
- Scores : `scoreH(sport, o)` porte toutes les règles (plafond nuageux `cb` pour chaque sport, vol thermique avec `thermal`) ; `hourOf(P, i)` prépare l'heure depuis un profil complet, `zoneVal` depuis la requête légère ; `P.ceil` = base des nuages au-dessus du point
- Mode parapente (classe `vol` sur `<body>` quand le sport est Parapente, éléments `.volonly`) : inspiré de la présentation de Météo-Parapente, sans reprendre ses données ; météogramme avec vent coloré `VOLC`, air instable en jaune (`lapse`), plafond des thermiques en tirets ; sondage `renderSnd` (`#snd`, point de rosée par niveau `dewPt`) ; plafond par la méthode de la particule `parcelTop` (`P.tdry`, +1,5 °C au sol, 0,98 °C par 100 m), borné par la base des cumulus ; zones en mode Plafond (`ZN.mode`, `zonePlaf`, `zoneTdry` sur 850 et 700 hPa)
- Parapente, compléments (v25) : `loadVolX` et `volExtra` chargent, seulement quand le sport est Parapente, le flux de chaleur du sol d'ICON (`sensible_heat_flux`, `models=icon_seamless`, négatif vers le haut : on prend l'opposé), la pression à 145 km dans les quatre directions et les 20 scénarios d'ICON-D2 (`ensemble-api.open-meteo.com`, 48 h) → `P.x` ; `wstar` (vitesse convective), `volPot` (formule de Soaringmeteo : 1,55 m/s, 400 m, 16 km/h), `layerOf` (vent moyen vectoriel, cisaillement, base des cumulus à humidité moyenne, `P.lay`, `P.wl`) ; score de vol = volabilité × (0,55 + 0,45 × potentiel) ; `volAlerts` (une ligne `#volLine`, vide si rien : orages, étalement, cisaillement ≥ 2 km/h par 100 m, vent de couche ≥ 20 km/h, foehn seulement avec ≥ 4 hPa ET ≥ 30 km/h à 700 hPa, scénarios divergents), `volDetail` (dans le détail replié) ; zones : flux lu une case sur quatre (`fluxCache`, champ `fk`) ; couche « Pentes au soleil » `paintSunny` (`LAY.sunny`) ; décollage dans l'axe `windNear`, `axisOf` (anneau vert, orange ou rouge sur le repère). Ne pas rajouter d'alerte sans condition de vent : l'écart de pression seul a donné une fausse alerte de foehn par temps calme
- **Champs complets (v28), la réponse au quota** : `omIndex`, `omUrl`, `omReader`, `OmTail` (fin de fichier lue en une fois : sans cela la recherche d'une variable coûte une requête par variable), `omFetch` (8 lectures à la fois, 2 nouvelles tentatives), `omWin` (fenêtre alignée sur les blocs de 32 points), `omAt` (interpolation), `omPick` (AROME 0,01° jusqu'à 6 degrés carrés, AROME 0,025° jusqu'à 40, ARPEGE au-delà ou après 51 h). Fichiers `.om` d'Open-Meteo sur `https://openmeteo.s3.amazonaws.com/data_spatial/<modèle>/` (`latest.json`, un fichier par échéance, CORS ouvert, CC BY 4.0, ni clé ni quota), modèles `meteofrance_arome_france_hd` (16 variables de surface, 51 h), `meteofrance_arome_france0025` (149 variables dont neige et niveaux de pression), `meteofrance_arpege_europe` (102 h), `meteofrance_arome_france_hd_15min` (6 h au quart d'heure). Vent en composantes u/v en m/s. Runs AROME toutes les 3 h ; pour une heure passée on lit le run précédent
- Surfaces sur la carte (v28) : canevas `SF.cv` dans le volet Leaflet `zone`, `sfKind` (pluie, vent, vent en altitude, neige cumulée, zones, pluie prévue du radar), `sfLoad` (heure courante puis reste de la journée en tâche de fond), `sfDraw` (synchrone, depuis `SF.rdy`), `sfTick` (curseur), `sfRaster`, `sfArrows` (flèches tous les 38 px), `sfSnow` (cumul entre maintenant et l'heure choisie), `sfPopup` (valeur sous le doigt), `sfHides` (les étiquettes des villes s'effacent sous une surface chiffrée). Palettes `RAINP`, `SNOWP`, `WINDP`, `CUMP`
- Zones « Où ki fé bo ? » (v28) : `zoneFld` et `zoneAt` calculent le score partout sur les champs (créneaux de jour toutes les 2 h, meilleure moyenne de deux créneaux) ; l'ancien calcul par points (`loadZones`, `drawZones`) ne sert plus qu'au-delà de l'échéance des champs et pour le Plafond du mode parapente (`plafOn`, choix `plaf` de `mm_param`)
- Radar (v28) : tuiles RainViewer recolorées sur canevas (`RadarTiles`, `rvRecolor`, table officielle `RVC` couleur → dBZ), puis pluie prévue AROME au quart d'heure sur le même curseur (`radarFut`, `RAD.fut`, `RAD.fms`, `radarPlay`)
- Gestes (v29) : la page d'un point s'ouvre en grand ; appui long (600 ms) et double appui détectés par nos propres écouteurs tactiles sur le conteneur de la carte (`gOpen`, garde de 900 ms contre les doubles détections), en plus des événements Leaflet. Test headless : fermer d'abord `#welcome`, qui recouvre la carte dans un profil neuf
- Nuages du météogramme (v29) : nébulosité interpolée entre niveaux et entre heures sur une trame au demi-pixel, agrandie avec lissage (plus de pavés)
- BERA dans l'onglet Neige (v29) : table `BMF` (identifiant de massif → page publique `meteofrance.com/meteo-montagne/<massif>` et région, adresses vérifiées le 29/12/2026 ; centre approximatif), `beraLinks` (liens toujours affichés, même sans clé), `nearMassif` (sans clé : massif estimé par proximité, signalé « à vérifier », fiabilité mesurée d'environ 73 %), pastilles « Aujourd'hui » et « Demain » dans `renderBera`. Le bulletin XML ne chiffre que le jour et le lendemain (`RISQUEMAXI`, `RISQUEMAXIJ2`) : ne rien inventer au-delà. Aucun niveau de risque ni contour de massif n'est accessible sans clé ; ne pas utiliser l'API interne du site meteofrance.com
- Couverture nuageuse (v30, remplace la couche « Mer de nuages » ; clé `sea` de `mm_layers` conservée) : `clFetch` lit dans les champs l'humidité à neuf niveaux (`CLV`, 950 à 600 hPa), le géopotentiel (`ghFor`, relu une fois par demi-journée) et la nébulosité basse, moyenne et haute, puis range par nœud et par tranche de 250 m (`CLB`, `CLN`) la part de nuage à cette altitude (`inC`) et la couverture du ciel au-dessus (`ab`) ; `paintSea` croise ces tables avec le relief pixel par pixel (blanc : terrain dans le nuage ; gris : sous les nuages ; rien : dégagé ou au-dessus) ; `drawSea` repeint au curseur, `loadSea` précharge les 4 heures voisines ; `clText` (appui sur la carte), `demAt`, `seaDiag`. État : `CLD` (attention, `CL` est déjà le tracé d'un pictogramme)
- Plafond et Regel en surfaces (v30) : `plafBuild` (méthode de la particule sur les champs : température à 2 m et à 8 niveaux, relief moyen `demAvg` pour approcher le sol du modèle, base des cumulus par l'écart au point de rosée ; palette `PLAFP` ; heure du curseur, plus « le plus haut de la journée ») ; `sfRegel`, `regelAt` (minimum de 18 h la veille à 8 h, ramené à l'altitude du terrain à 0,65 °C par 100 m, nébulosité moyenne de la nuit ; même règle que le tableau, sans le vent) ; relief basse résolution `demGrid`. L'ancien calcul par points ne sert plus au plafond
- Radar préchargé (v30) : `rvTile` garde chaque tuile recolorée (`RVT`), `rvPaint` et `radarSet` changent d'image sans recréer les tuiles, `radarPre` précharge les 13 images de la vue puis la pluie prévue (barre « Radar (préchargement) »)
- Chargements (v30) : `getJSON` garde 20 min les réponses d'Open-Meteo dans le cache du navigateur (`JCN`, jamais la pluie au quart d'heure ; abandonné pour la session s'il ne répond pas en 400 ms, `jcOff`) ; lecteur et index des champs chargés d'avance 2,5 s après le démarrage ; `preconnect` vers les trois hôtes principaux
- **Sans quota (v31)** : la carte n'appelle plus l'API Open-Meteo. Pictogrammes des villes, viseur et vent des décollages sont lus dans les champs complets, une lecture par heure pour toute la vue (`wxFill`, `wxH`, `loadWx`, `wxTick`, heures voisines préchargées en silence) ; température ramenée de l'altitude du modèle (`hsWin`, fichier `static/HSURF.om`) à celle du lieu (`demGrid`) à 0,65 °C par 100 m ; code de temps déduit par `wmoOf` (pluie, neige, nuages, CAPE : ce n'est pas le code de l'API) ; axe des heures construit sur l'appareil (`axisLocal`, `parisOff`). Au-delà de 4 jours seulement, `wxApi` rappelle l'API pour les villes affichées. Frise des jours : un appel quotidien léger par ville de référence (`DAYS`)
- **Séries temporelles (v31)** : `https://openmeteo.s3.amazonaws.com/data/<modèle>/<variable>/chunk_<n>.om` (grille × temps ; n = partie entière de temps Unix / pas / longueur ; `static/meta.json` donne `chunk_time_length`, `temporal_resolution_seconds`, `data_end_time` ; vérifié en réel le 29/12/2026 : AROME 0,025° 108 h, ARPEGE Europe 186 h, AROME 15 min 48 pas ; mêmes variables que les champs). `tsReader` (fin de fichier de 4 ko), `tsGrid`, `tsSeries` (3 requêtes par variable et par fichier, environ 200 ms chacune : le dépôt est aux États-Unis), `tsProfile` (profil complet d'un lieu sous la forme d'une réponse de l'API : 70 variables, 11 niveaux, AROME puis suite ARPEGE en tâche de fond par `P.more`, `P.src` = `ts` ou `ts2`, note `#srcNote`). `loadProfile`, `loadProfiles` et `rainIn` y basculent quand l'API refuse ; après un refus pour quota, `apiDown` suspend les appels (1, 10 ou 30 min, clé `mm_apidown`)
- Lectures réparties (v31) : `omFetch` répartit les requêtes sur trois adresses du même dépôt (`OMH`), 18 à la fois au lieu de 6 ; une adresse secondaire qui échoue trois fois de suite est abandonnée. Barre de chargement : seulement ce que l'utilisateur attend, les préchargements d'heures voisines sont silencieux. Cache des réponses de l'API porté à 1 h
- Thème (v30) : clair par défaut tant que rien n'est choisi (`mm_theme` absent) ; « auto » reste proposé dans les paramètres
- Volet du point (v28) : onglets `jour` (Prévisions : bande horaire `#hrs` et 7 jours `#wk`, `renderJour`, `pickHour`, `loadWeek`), `prev` (Météogramme), `sport` (Créneaux : score, tuiles, créneaux), `neige`, `mod`
- Champ de vent par points (v26, remplacé en v28 par les champs complets) : `volField` (sport Parapente, couche météo, choix Vent ou Vent en altitude), `loadWind` (verrou `WF.busy`), `loadWind1` (maille `zoneGrid(60)`, 9 variables `WFV`, un seul jour, cache `windCache` de 2 h), `windArrow` (flèche colorée `VOLC`, point gris sous le relief), `drawWind`, groupe `G.wind` ; les étiquettes des villes sont alors masquées, `wxM` reste rempli pour la frise des jours
- Quota Open-Meteo (10 000 appels par jour et par connexion, épuisé le 28/12 par les essais) : `quota`, `quotaAdd` (dans `getJSON`), `quotaLow` (à 8 500, champ de vent et zones suspendus avec un message) ; caches `profCache`, `volCache`, `windCache`, `zoneCache` de 2 h ; carte rechargée 600 ms après un déplacement. Limiter aussi les essais headless : une vue à peu de points
- Curseur des images radar (v26) : `RAD`, `radarUrl`, `radarShow`, `radarSync` (une heure passée du curseur principal choisit l'image la plus proche, sinon la dernière), barre `#radarBar` dans le bandeau horaire, visible seulement radar actif ; tuiles en classe `radarT` (opacité 1, filtre de contraste). RainViewer : 13 images sur 2 h, aucune prévision, une seule palette
- Météogramme (v26) : `PXH = 20`, zone d'altitude de 440 px (`Y.altH`), graduations tous les 500 m, valeurs toutes les 2 h, pluie en mm au-dessus des barres ; sondage de 400 px, traits tous les 250 m et 1 °C. Millimètres aussi dans `rainIn`, les pictogrammes de la carte et la frise des jours (cumul du jour)
- Webcam la plus proche du point (v27) : `camNear` (`#camNear`, ligne repliée du volet, affichée seulement avec la clé Windy et si une webcam existe à moins de 30 km ; image chargée à l'ouverture ; jamais testée avec une vraie clé)
- Pluie à venir en un lieu : `rainIn` (`minutely_15=precipitation`, 3 h, vérifié en réel), `rainNote` (volet), `rainPopup` (appui sur la carte quand le radar est affiché) ; bouton radar `#btnRadar`
- Repères réduits quand la carte est chargée : `dense` (classes `d1`, `d2` sur la carte)
- Classement « Où ki fé bo ? » (`#board`, ouvert depuis la barre des zones) : `openBoard`, `renderBoard`, `dayStat`, `loadProfiles` (plusieurs lieux en un appel, cache `profCache` de 2 h)
- Configurations d'affichage : `CFGS` (clé `mm_configs`), `CFG_DEF`, `cfgNow`, `cfgOn`, `cfgApply`, `cfgSave`, `cfgRename`, `renderCfg` ; `setPreset(sport)` applique celle du sport (accueil)
- Thème : `applyTheme` (attribut `data-theme` sur `<html>`, posé avant l'affichage par un petit script dans l'en-tête)
- Vent en altitude sur la carte : choix `alt`, variables `ALTV` chargées à la demande et rangées dans `gridCache`
- Viseur central : `aimLoad`, `aimShow` (un appel léger par déplacement, cache `aimCache`)
- Relief calculé dans le navigateur (tuiles terrarium, tuile et huit voisines : `demTile`, `demMosaic`) : pentes `paintSlope` (zoom ≥ 11), ombres portées `paintShade` et `shaded` (zoom ≥ 9, retracées au changement d'heure), position du soleil `sunPos` (contrôlée contre les heures de lever et coucher d'Open-Meteo), ensoleillement direct du point `sunSpans`
- En direct (`LIVE`, `EUM`, `loadLive`) : radar de pluie RainViewer (rafraîchi toutes les 5 min), image satellite et foudre EUMETSAT en WMS ; couches `radar`, `sat`, `flash` de `mm_layers`
- Regel de la nuit sur la carte : choix `regel` (même règle que `renderSnow`), avec l'heure de dégel (première heure de 6 h à 18 h où la température repasse au-dessus de 0 °C)
- Accueil au premier lancement : `welcome` (`#welcome`, sport et zone)
- Coupe verticale (onglet Avancé) : `XS`, `loadXs` (ouest-est, sud-nord ou trace GPX lue par `parseGpx`, 80 points de relief par `elevAt`, cinq profils du modèle), `drawXs`
- Lever et coucher du soleil : `sunNote`, `renderSun` (`daily=sunrise,sunset`, nuages bas, moyens et hauts)
- Favoris : bouton étoile `#btnFavs` à droite de la recherche, `favList`, `favRename`
- Réseau : `tfetch` (tout appel passe par lui : barre de chargement libellée `busyOn`/`busyOff`, état des sources `srcMark`/`renderSources` affiché dans le menu), `getJSON`
- Légende des couches : `renderLegend`
- Temps : `renderTime`, `renderDays` (frise des jours, temps de 13 h à la ville affichée la plus proche du centre), `play` (défilement des heures), balayage du bandeau pour changer de jour
- Prévisions : `loadWx`, `drawWx`, `wxHtml`
- Mer de nuages : `loadSea`, `seaLayer`, `drawSea`, `summitNear`, `seaAt`, `paintSea`, `seaDiag`
- Autres couches : `loadBal`, `loadCam`, `loadSites`
- Point : `loadProfile`, `buildProfile`, `score`, `renderMeteo`, `bestWindow`
- BERA : `getMassifs`, `findMassif`, `getBera`, `parseBera`, `renderBera`, `loadBeraMap`, `drawBeraMap`

## 3. Sources de données et niveau de confiance

Le code a été écrit sans accès à ces API et testé avec des réponses simulées. Seul le chargement des prévisions sur la carte a été constaté en réel. **Tout le reste est à vérifier** (audit prévu à l'étape 2).

Constats réels du 28/12/2026 (Edge headless, depuis http://127.0.0.1:8000) : Pioupiou répond ; `data.ffvl.fr` est injoignable depuis le navigateur (cause non établie : CORS ou adresse) ; Open-Meteo a répondu « Minutely API request limit exceeded » quand la mer de nuages, les prévisions et un profil ont chargé ensemble ; le voile de mer de nuages se dessine bien avec de vraies données. Variables vérifiées par appel réel : `freezing_level_height`, vents et géopotentiel par niveau de pression, `cloud_cover_low/mid/high`, `daily=sunrise,sunset`, liste d'altitudes `elevation=a,b` pour plusieurs lieux. `dew_point_2m`, `shortwave_radiation`, `wind_speed_850hPa` et `wind_speed_700hPa` sont renseignés avec `meteofrance_seamless` (appel réel du 29/12). Quota : un appel compte pour (nombre de variables / 10) par lieu ; la limite horaire a été atteinte le 28/12 par les zones calculées avec les profils complets. `boundary_layer_height` et `visibility` sont nuls avec `meteofrance_seamless` et `icon_seamless` ; `boundary_layer_height` n'est renseigné qu'avec le modèle par défaut (sans `models=`), celui qu'utilise la carte.

| Source | Usage | À vérifier |
|---|---|---|
| `api.open-meteo.com/v1/forecast` | Prévisions, profils verticaux | Identifiants de modèles, variables nulles, quota gratuit |
| `geo.api.gouv.fr/communes` | Liste `VILLES` (3 408 lieux : 15 communes les plus peuplées par département, puis le bourg le plus peuplé par maille d'environ 22 km, puis le village le plus peuplé par maille d'environ 9 km dans les massifs ; position des mairies), relevée une fois le 28/12/2026 et figée dans le code : aucun appel depuis l'appli | Rien (réponse réelle constatée) |
| `geocoding-api.open-meteo.com` | Recherche de lieux | Fonctionnement réel |
| `elevation-tiles-prod` (AWS, format terrarium) | Relief de la mer de nuages | CORS sur les deux adresses utilisées |
| `public-api.meteofrance.fr/public/DPBRA/v1` | BERA | En-tête `apikey`, CORS, structure XML |
| `data.ffvl.fr/json/` : `balises`, `relevesmeteo`, `sites` | Balises et sites | Adresses, CORS, noms des champs, unités |
| `api.openwindmap.org/v1/live-with-meta/all` | Balises Pioupiou (l'ancienne adresse `api.pioupiou.fr` renvoie une erreur depuis fin décembre 2026 et ferme le 31/01/2027) | Rien : même format, CORS ouvert, 721 stations (appel réel du 29/12) |
| `overpass-api.de` | Sites, en secours de la FFVL | Étiquettes `free_flying` |
| `api.windy.com/webcams/api/v3` | Webcams | CORS, durée de vie des images |
| `api.rainviewer.com/public/weather-maps.json` | Radar de pluie (images passées seulement, pas de prévision) | Rien (réponse réelle, CORS ouvert) ; couverture inégale en montagne |
| `view.eumetsat.int/geoserver/wms` | Image satellite `mtg_fd:rgb_geocolour`, foudre `mtg_fd:li_afa` | Réponse réelle constatée ; justesse de la foudre non établie (tache vue en hiver sur le Mont-Blanc) |

Le BERA et les webcams demandent chacun une clé personnelle gratuite, saisie dans l'application (jamais dans le code).

## 4. Couverture nuageuse (ex-mer de nuages)

**Demande de l'utilisateur (29/12/2026)** : montrer la couverture nuageuse en tenant compte du relief : un fond de vallée peut être sous les nuages et les reliefs voisins non. La détection stricte d'une « mer de nuages » (ciel bleu au-dessus, sommets émergés) ne subsiste que dans le volet du point (`seaLayer`).

**Faiblesses connues**

- L'altitude des couches vient de l'humidité à neuf niveaux espacés de 250 à 600 m (`rhToCc`) : précision d'environ 200 m, une couche mince peut passer entre deux niveaux (elle est alors rendue comme « ciel couvert sous 2 500 m », sans altitude).
- Sous 540 m (niveau 950 hPa) le brouillard de plaine n'est pas situé.
- Le géopotentiel est relu une fois par demi-journée seulement.
- Constaté en réel le 29/12/2026 à 14 h (Annecy sous une couche vers 1 000 à 1 250 m, Chamonix dégagé) ; jamais comparé à une webcam ou à une image satellite. Méthode : regarder les vraies données (bouton « Diagnostic couverture nuageuse ») avant de changer un seuil.

## 5. Exigences validées, à conserver

- La carte est le cœur de l'application et occupe tout l'espace sous l'en-tête. Fond « Plan » par défaut.
- Pictogrammes météo : jamais de quadrillage ; favoris, grandes villes (au moins une par département), puis bourgs et villages de vallée là où il n'y a pas de ville.
- Le zoom au doigt agit dans la carte seulement, jamais sur la page (`touch-action`, viewport, événements `gesture*`).
- Interface épurée : textes d'aide et réglages dans le volet replié. Volet du point : un seul sport à la fois (score, quatre tuiles utiles à ce sport, une ligne de score dans le météogramme, ses créneaux) ; légende, détail complet et explications repliés ; altitude et modèle dans l'onglet Avancé.
- Curseur limité à 24 h, changement de jour par les flèches, heure conservée.
- Couches affichables et masquables depuis le menu de la carte : Temps, Vent, Pluie, Nuages (couverture nuageuse), BERA, Balises, Sites parapente, Webcams.
- Pas de barre d'onglets : le détail d'un point s'ouvre depuis la carte (pictogramme ou double appui) ; « Avancé » contient la comparaison des modèles.
- Pictogrammes météo dessinés en SVG (`ICONS`). Aucun émoji météo.
- Sous la pluie, un sport n'est jamais « favorable » ni « moyen ».
- Météogramme large, avec échelle des heures en haut et en bas.
- Un message clair quand une source ne répond pas, jamais un écran vide sans explication.
- Le BERA est affiché à côté du score de ski de randonnée, sans jamais être fondu dedans. Rappel visible : l'outil ne remplace ni le bulletin Météo-France ni le BERA.

## 7. Règles de travail

- Une branche par sujet, des commits courts en français. Ne rien pousser sur `main` sans l'accord de l'utilisateur : `main` est la version en ligne.
- Augmenter le numéro de version affiché à chaque mise en ligne.
- N'écrire jamais de clé API dans le code ni dans un commit : le dépôt est public. Les clés restent dans `localStorage`.
- Conserver les clés `mm_` existantes, ou écrire une migration, pour ne pas perdre les favoris.
- Pas de framework ni de nouvelle dépendance sans demander. Seule exception acceptée par l'utilisateur le 29/12/2026 : le lecteur `@openmeteo/file-reader` (GPL-2.0), chargé à la demande depuis jsDelivr, version figée.
- N'inventer aucune adresse d'API, variable ou champ : vérifier dans la documentation ou dans une réponse réelle.
- Distinguer toujours ce qui a été testé en réel, simulé ou supposé.
- Avant de dire qu'un défaut est corrigé : le reproduire, le corriger, puis montrer la preuve.
- Vérifier chaque écran au format iPhone (390 × 844), en thème clair et sombre. Tests d'interface en headless, sans ouvrir de fenêtre sur l'écran de l'utilisateur.
- Conserver les mentions des sources de données et des fonds de carte.
- Fichiers en fins de ligne LF (le poste Windows a `core.autocrlf=true` en global ; le dépôt local est réglé sur `false`).

## 8. Suite prévue

Les propositions d'amélioration retenues par l'utilisateur sont dans `docs/propositions.md` (faites, à faire, plus tard). L'heure de la carte (`mapT`) et celle du panneau (`S.sel`) sont liées par `syncSel` ; de nuit (`is_day` à 0), `icoKey` remplace le soleil par la lune.

Piège rencontré (v15, corrigé en v16) : la classe `.legend` sert à la légende du météogramme ; la légende de carte utilise `.mapleg`. Avant d'ajouter une classe CSS, vérifier qu'elle n'existe pas déjà.
