# Propositions d'amélioration retenues

Liste arrêtée le 28/12/2026. Les numéros sont ceux de la liste d'origine (38 propositions).
« Nouvelle source » : donnée externe à vérifier pendant l'audit des sources avant tout développement.

## Fait

| N° | Proposition | Version |
|---|---|---|
| 2 | Bouton « Où ki fé bo ? » : classement des lieux de la carte par sport et par jour, trois premiers mis en avant | v18 |
| 3 | Tableau des favoris sur les jours de prévision (même écran que le n° 2) | v18 |
| 5 | Phrase de synthèse du jour en tête du panneau, écrite par des règles | v17 |
| 6 | Panneau du point à mi-hauteur sur téléphone, poignée à tirer, repère du point sur la carte | v17 |
| 7 | Même heure sur la carte et dans le panneau du point | v14 |
| 9 | Préréglages par sport dans le menu de la carte (le choix des sports au premier lancement reste à faire) | v18 |
| 10 | Appui long sur la carte, en plus du double appui (v14) ; viseur au centre avec valeurs prévues, en option dans le menu (v19) | v14, v19 |
| 12 | Correctifs iPhone : recherche en 16 px, flèches de 44 px, boutons de carte près du pouce | v14 |
| 14 | Pictogrammes de nuit (lune) sur la carte, dans le détail et le météogramme | v14 |
| 13 | Barre de chargement libellée (source, avancement) et état des sources dans le menu | v15 |
| 21 | Vent en altitude sur la carte (vers 1 500, 2 000 ou 3 000 m) et plafond approximatif des thermiques (sommet de la couche brassée) | v19 |
| 23 | Couche des pentes (30, 35, 40, 45°) calculée à partir du relief ; l'option orientations et altitudes du BERA reste à décider | v19 |
| 24 | Neige fraîche prévue sur 72 h et isotherme 0 °C sur la carte (regel et heure de dégel restent à faire) | v18 |
| 11 | Navigation dans le temps : frise des jours avec pictogrammes, lecture animée, balayage pour changer de jour | v15 |
| 15 | Légende des couches affichées, repliable | v15 |
| 28 | Ombres du relief à l'heure choisie sur la carte, et plages de soleil direct au point dans le volet | v19 |
| 33 | Lever et coucher du soleil : heure et appréciation du ciel, dans le volet du point | v19 |
| 9 (suite) | Accueil au premier lancement : choix du sport et de la zone | v20 |
| 24 (suite) | Regel de la nuit sur la carte | v20 |
| 27 | En direct : radar de pluie (RainViewer) et foudre (EUMETSAT, expérimental) | v20 |
| 29 | En direct : image satellite (EUMETSAT, toutes les 10 min) | v20 |
| hors liste | Bouton Affichage : configurations par sport (créer, renommer, supprimer) puis liste de tout ce qu'on peut afficher ; bouton Paramètres pour le reste | v20 |
| 24 (fin) | Heure de dégel sur la carte, sous la qualité du regel | v21 |
| hors liste | « Où ki fé bo ? » : zones colorées du rouge au vert sur l'étendue visible, par sport, maille affinée au zoom | v22 |
| hors liste | Plafond nuageux dans le score de chaque sport ; score de parapente revu pour le vol thermique ; zones à maille plus fine et requête légère ; sites avec flèches de décollage et d'atterrissage ; repères réduits quand la carte est chargée ; bouton radar et pluie à venir en un lieu | v23 |
| hors liste | Mode parapente : tableau des vents coloré, air instable, plafond des thermiques, sondage, zones de plafond | v23 |
| hors liste | Parapente, 10 pistes : vitesse des thermiques, potentiel Soaringmeteo, vent et cisaillement de couche, étalement, foehn, profil plus fin, décollage dans l'axe, pentes au soleil, scénarios, vent de vallée ; balises sur OpenWindMap | v25 |
| hors liste | Champ de flèches de vent en parapente, icône et lisibilité du radar, curseur des images radar, millimètres de pluie, météogramme et sondage plus précis, économie du quota Open-Meteo | v26 |
| 29 (reste) | Webcam la plus proche dans le volet du point (ligne repliée, avec la clé Windy ; testée sur réponse simulée seulement) | v27 |
| hors liste | Champs AROME complets sans quota (surfaces pluie, vent, neige ; flèches denses ; zones calculées partout), radar recoloré et pluie prévue sur 6 h, fenêtre Affichage en tuiles, volet du point en trois volets, barre des zones compacte, Plafond dans le mode parapente, affichage plus fluide | v28 |
| hors liste | Page d'un point ouverte en grand, par appui long ou double appui ; nuages du météogramme lissés | v29 |
| 34 | Coupe verticale ouest-est, sud-nord ou le long d'une trace GPX (onglet Avancé) | v20 |
| hors liste | Tout sans quota : frise des jours, jours 5 à 7 de la carte (ECMWF), 7 jours du point et comparaison de 18 modèles lus dans les fichiers publics ; chargements discrets (plus de compteur, pictogrammes et frise jamais vidés) | v32 |
| hors liste | BERA sans clé : niveau du jour et du lendemain, texte du bulletin, couche de carte (bulletins de Météo-France relayés par le réseau européen EAWS) | v32 |
| 23 (suite) | Carte des pentes officielle de l'IGN (LiDAR HD), complétée par le calcul hors de France ; couche « Itinéraires ski » de l'IGN | v32 |
| hors liste | Vigilance Météo-France du département dans la page d'un point ; balises et sites de la FFVL rétablis (data.gouv.fr) ; sondage du parapente affiché dès l'ouverture du météogramme | v32 |
| hors liste | Reprise seule après une coupure de réseau (carte, frise des jours, page ouverte), sans recharger la page ; page d'un point ouverte quand la carte est réglée au-delà de 3 jours (elle restait vide) | v32 |

Hors liste, demandé le 28/12 : pictogrammes météo sur les favoris et les villes principales (au moins une par département) au lieu d'un quadrillage. Fait en v14. Complété en v15 : bourgs et villages de vallée dans les zones sans grande ville, fond « Plan » par défaut, zoom au doigt réservé à la carte.

Autres demandes du 28/12, faites en v17 : favoris accessibles par un bouton étoile à droite de la recherche (retirés du menu et du panneau), favoris renommables, jours mieux séparés dans le météogramme (fond alterné, trait épais à minuit, étiquette du jour).

Demande du 28/12, faite en v18 : volet du point simplifié, avec choix d'un seul sport (score, tuiles propres au sport, une seule ligne de score dans le météogramme, créneaux du sport), détails repliés, réglages du point dans l'onglet Avancé.

Demande du 28/12, faite en v19 : choix du thème (automatique, clair, sombre) dans le menu de la carte.

Demandes du 29/12, faites en v29 à v31 : page d'un point ouverte en grand par appui long ou double appui ; liens directs vers le BERA du massif, risque du jour et du lendemain ; thème clair par défaut ; couverture nuageuse croisée avec le relief ; Plafond et Regel en surfaces colorées ; radar préchargé ; carte sans appel à l'API à quota (pictogrammes et viseur lus dans les champs) et page d'un point lue dans les fichiers publics quand le quota est atteint.

Demandes du 29/12, faites en v32 : frise des jours et carte entière sans l'API à quota ; large choix de modèles ; moins de chargements intempestifs ; BERA intégré sans clé ; inventaire des sources ouvertes (ci-dessous).

Relecture du code du 29/12, avant la mise en ligne de la v32. Défauts confirmés puis corrigés, chacun rejoué avant et après : appels des sites de vol qui se croisaient (appel inutile à OpenStreetMap, repères dessinés après l'arrêt de la couche) ; massif du BERA choisi à la main appliqué à tous les lieux ; bulletin de demain illisible présenté comme « pas encore paru » ; bulletin sans niveau présenté comme « non publié » ; fichier pas encore paru compté comme une panne ; vigilance : dernier bulletin réellement déposé, couleur des heures qui restent, vagues-submersion du littoral ; cumul de neige interrompu pris pour complet ; frise des jours figée quand les pictogrammes sont coupés ; phrase de synthèse qui se répétait ; ligne « pluie dans les 3 h » affichée sous les heures d'un autre jour ; cumul de la synthèse (heures de jour) qui contredisait le total du jour. Constat écarté après vérification réelle : l'heure des relevés des balises FFVL (les dates portent leur fuseau). Laissés en l'état : voir « À faire ».

## À faire

**Répondre à « où ki fé bo ? »**

- Règle de couleur des zones : à décider par l'utilisateur.

**Ergonomie**

- Appui simple sur un pictogramme et « valeur sous le doigt » : à décider par l'utilisateur.
- Dire explicitement quand un modèle de la comparaison n'est plus mis à jour (aujourd'hui sa courbe est simplement absente).
- Essai sur un vrai iPhone (gestes, vitesse) : jamais fait.
- Délai maximal sur les lectures : aujourd'hui, sur un réseau très faible, une lecture qui pend attend que le navigateur abandonne (délai jamais mesuré sur iPhone). À faire avec prudence : un délai trop court couperait les connexions lentes mais vivantes.
- Choix du menu Affichage : le surlignage du choix actif n'apparaît pas sur les iPhone restés entre iOS 15.0 et 15.3.
- Phrase de synthèse : tournure maladroite quand la pluie commence à midi (« pluie faible le matin… précipitations à partir de 12 h »).

**Contenu**

- 23 (suite). Surligner les pentes dans les orientations et altitudes citées par le BERA : à décider par l'utilisateur.
- Itinéraires ski : les ajouter ou non à la configuration par défaut du ski (aujourd'hui : bouton à activer).
- Parapente : score plafonné vers 55 en hiver, seuils personnels : à décider par l'utilisateur.
- Rejouer la page d'un point par l'API un jour où le quota n'est pas épuisé (chemin non revérifié le 29/12).

**Au-delà** : voir l'inventaire ci-dessous.


## Plus tard, à ne pas oublier

- 38. Vue 3D du relief avec les nuages (nouvelle bibliothèque de carte à valider).

## Non retenues pour l'instant

1, 4, 8, 16, 17, 18, 19, 20, 22, 25, 26, 30, 31, 32, 35, 36, 37.

## Inventaire des sources ouvertes (29/12/2026)

Critères : gratuit, sans compte ni clé, appelable depuis le navigateur (en-tête CORS), licence qui permet l'affichage. « Vérifié » : requête réelle refaite pendant le développement. « Relevé » : requête réelle faite pendant l'inventaire seulement, à refaire avant tout développement.

### Intégré en v32 (vérifié)

| Source | Ce qu'elle apporte |
|---|---|
| Fichiers publics d'Open-Meteo (stockage AWS, CC BY 4.0) | Champs et séries de 17 modèles sans quota : AROME, ARPEGE, ECMWF IFS et AIFS, GFS, ICON-CH1 et CH2, ICON-2I, C-LAEF, HARMONIE (DMI, KNMI), ALADIN, UKMO, GEM, CMA, JMA |
| Relais EAWS `static.avalanche.report` et contours `regions.avalanches.org` (CC0) | BERA de Météo-France sans clé, massif exact du point |
| data.gouv.fr, jeux de la FFVL (Licence Ouverte) | Balises de vent, relevés toutes les 5 min, terrains de vol avec orientations |
| IGN Géoplateforme `data.geopf.fr` | Carte des pentes (LiDAR HD), itinéraires hivernaux à ski et à raquettes |
| Météo-France par data.gouv.fr (Licence Ouverte) | Vigilance par département |
| `geo.api.gouv.fr` | Département du point ouvert |

### À proposer (relevé, non intégré)

| Piste | Intérêt | Réserve |
|---|---|---|
| Niveaux d'avalanche des pays voisins dans le même relais EAWS (Suisse, Val d'Aoste, Piémont, Lombardie, Aragon, Catalogne, Andorre) | Couche BERA continue de l'autre côté de la frontière | Licences propres à chaque service ; Catalogne et Andorre non vérifiées ; contours à filtrer par dates |
| Pictogrammes météo hors de France près des frontières | Carte moins vide en Suisse et en Italie | Liste de lieux à constituer (aujourd'hui `VILLES` ne couvre que la France) |
| Hauteur de neige mesurée, réseau nivo-météo de Météo-France (fichier annuel, Licence Ouverte) | Seule neige mesurée en France sans clé | Un jour de retard, fichier compressé à décompresser dans le navigateur |
| Stations de MétéoSuisse (fichier `VQHA80.csv`, CC BY 4.0) | Vent et température mesurés en altitude à la frontière, toutes les 10 min | Coordonnées des stations dans un second fichier |
| EUMETSAT, images « brouillard et nuages bas » et « neige » (même service que l'image satellite déjà affichée) | Mer de nuages observée, jour et nuit ; enneigement vu du ciel | Toujours préciser l'heure demandée ; usage personnel et non commercial |
| Neige vue par satellite : NASA GIBS (chaque jour, 250 à 500 m), Sentinel-2 (détail, tous les 2 à 3 jours) | Limite de l'enneigement réel | Nuages ; Sentinel-2 en pleine résolution demande une bibliothèque |
| Relief plus fin : Mapterhorn (LiDAR HD IGN, swissALTI3D) | Ombres et couverture nuageuse plus précises, pentes hors de France | Tuiles lourdes (80 à 160 ko) ; contenu non décodé pendant l'inventaire |
| Altimétrie de l'IGN (altitude, profil, dénivelé) | Dénivelé d'une trace GPX, altitude exacte d'un point | 5 requêtes par seconde |
| swisstopo : pentes de plus de 30°, itinéraires à ski, zones de tranquillité de la faune | Équivalent suisse des couches de l'IGN | Étendue côté France à cartographier |
| refuges.info (CC BY-SA 2.0) | Refuges et cabanes, état, places | Partage à l'identique |
| winds.mobi | Une seule requête pour Holfuy, SLF, MétéoSuisse, FFVL, Pioupiou | Conditions d'usage à trancher par l'utilisateur (pas de licence ; identification du client impossible depuis un navigateur) |
| MET Norway et Bright Sky (stations de prévision du DWD) | Secours mondial si les fichiers publics manquaient | Variables incomplètes (ni neige ni isotherme pour MET Norway) |
| Météogramme d'ensemble de l'ECMWF (image, CC BY 4.0) | Incertitude à 10 jours | Image seulement |
| Biodiv'Sports (zones de quiétude de la faune) | Savoir où ne pas passer | Piste repérée, non vérifiée |
| Clé personnelle Météo-France | Radar officiel, BERA en direct | Compte et clé à créer par l'utilisateur |

### Écarté, et pourquoi

| Source | Raison |
|---|---|
| API interne de meteofrance.com | Non publique (jetons de session) : interdit par les règles du projet |
| Météociel, Météo-Parapente | Données non ouvertes : inspiration pour la présentation seulement |
| Mandataire ou rotation d'adresses pour l'API Open-Meteo | Contournement de quota : interdit ; remplacé par les fichiers publics |
| ICON du DWD dans les fichiers publics | Grille en triangles non lisible simplement : reste demandé à l'API |
| MeteoAlarm, 7Timer, fichiers du DWD, mesures du SLF, Holfuy, Infoclimat, foto-webcam.eu | Pas d'en-tête CORS, ou clé obligatoire : inutilisables depuis un navigateur |
| GeoSphere Austria (AROME Autriche) | Arrêté depuis le 04/11/2026 ; remplacé par C-LAEF dans la comparaison |
| FMI | Séries vides sur les Alpes |
| Copernicus neige | Service public éteint (403) |
| Theia neige | HTTP seul : bloqué depuis une page HTTPS |
| OpenSlopeMap | Réutilisation sur un autre site interdite sans accord |
| Camptocamp | Refuse les appels venant d'un autre site ; sorties sous licence sans modification ni usage commercial |
| Skitour, OpenAIP | Clé personnelle obligatoire |
| Paragliding Earth | En maintenance (503) |
| Plan IGN comme fond de carte | S'arrête à la frontière (vide à Zermatt) |
| SCAN 25 de l'IGN | Absent du point d'accès public |
| Webcams sans clé | Aucune source ouverte ne couvre les Alpes françaises |
