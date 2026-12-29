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

Hors liste, demandé le 28/12 : pictogrammes météo sur les favoris et les villes principales (au moins une par département) au lieu d'un quadrillage. Fait en v14. Complété en v15 : bourgs et villages de vallée dans les zones sans grande ville, fond « Plan » par défaut, zoom au doigt réservé à la carte.

Autres demandes du 28/12, faites en v17 : favoris accessibles par un bouton étoile à droite de la recherche (retirés du menu et du panneau), favoris renommables, jours mieux séparés dans le météogramme (fond alterné, trait épais à minuit, étiquette du jour).

Demande du 28/12, faite en v18 : volet du point simplifié, avec choix d'un seul sport (score, tuiles propres au sport, une seule ligne de score dans le météogramme, créneaux du sport), détails repliés, réglages du point dans l'onglet Avancé.

Demande du 28/12, faite en v19 : choix du thème (automatique, clair, sombre) dans le menu de la carte.

Demandes du 29/12, faites en v29 à v31 : page d'un point ouverte en grand par appui long ou double appui ; liens directs vers le BERA du massif, risque du jour et du lendemain ; thème clair par défaut ; couverture nuageuse croisée avec le relief ; Plafond et Regel en surfaces colorées ; radar préchargé ; carte sans appel à l'API à quota (pictogrammes et viseur lus dans les champs) et page d'un point lue dans les fichiers publics quand le quota est atteint.

## À faire

**Répondre à « où ki fé bo ? »**


**Ergonomie**


**Contenu**

- 23 (suite). Surligner les pentes dans les orientations et altitudes citées par le BERA : à décider par l'utilisateur.

**Au-delà**


## Plus tard, à ne pas oublier

- 38. Vue 3D du relief avec les nuages (nouvelle bibliothèque de carte à valider).

## Non retenues pour l'instant

1, 4, 8, 16, 17, 18, 19, 20, 22, 25, 26, 30, 31, 32, 35, 36, 37.
