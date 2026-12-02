# Atlas ferroviaire — fréquentation voyageurs en France

Site interactif : **https://atlas-ferroviaire.github.io/**

Atlas de la fréquentation des gares et du réseau ferré actuel, pour la France métropolitaine, ses 13 régions et ses 96 départements.

Projet personnel, indépendant de SNCF. Il ne s'agit pas d'une publication officielle : les données utilisées sont celles publiées en open data par SNCF, l'IGN et l'INSEE.

## Contenu

- **Carte interactive** du réseau : type de voie (LGV, électrifiée, non électrifiée), nombre de voies, statut des lignes, gares dimensionnées selon leur fréquentation et colorées selon leur évolution depuis 2019.
- **Chiffres clés** par territoire : voyageurs annuels, évolution 2019-2024, longueur du réseau exploité, taux d'électrification, part de voie unique, voyages par habitant, nombre de gares.
- **Évolution de la fréquentation** de 2015 à 2024.
- **Tableau des gares**, triable et filtrable.

Chaque territoire a son propre lien, par exemple :
- Jura : https://atlas-ferroviaire.github.io/#dep-39
- Bourgogne-Franche-Comté : https://atlas-ferroviaire.github.io/#reg-27
- France : https://atlas-ferroviaire.github.io/#france

## Sources

- **SNCF Open Data** : fréquentation en gares, gares de voyageurs, gares TGV, lignes par statut, lignes électrifiées, régime d'exploitation des lignes, lignes LGV (licence ODbL)
- **IGN** : Admin Express (limites départementales et régionales), Licence Ouverte Etalab
- **INSEE** : estimations de population au 1er janvier 2024, Licence Ouverte Etalab

## Choix méthodologiques

- Le réseau pris en compte est le réseau **exploité** ; les lignes neutralisées et fermées sont affichées à part.
- Les sections en **voie banalisée** sont comptées comme **voie unique**, conformément à la documentation SNCF Réseau ; seul le régime « Double voie » est compté comme double voie.
- Les **LGV** comptent toujours comme **double voie**, y compris leurs tronçons notés « voie banalisée ».
- Le contournement Nîmes - Montpellier (ligne 834000) est compté comme **LGV** sur toute sa longueur, alors que le fichier SNCF ne le classe ainsi que jusqu'à Nîmes Pont du Gard.
- Les tronçons qui figurent dans le fichier des régimes d'exploitation mais pas dans celui des statuts (raccordements, voies-mères, lignes de Douai à Valenciennes et de Lamothe à Arcachon, LGV Interconnexion Est…) sont ajoutés au réseau exploité, avec leur électrification lorsqu'elle est connue. Les lignes de Corse, hors réseau ferré national, n'en font pas partie.
- La longueur du réseau, le taux d'électrification et la part de voie unique sont mesurés sur le seul **réseau exploité**, découpé là où l'électrification ou le nombre de voies change. Six lignes absentes du fichier des régimes mais connues en double voie (Boulogne – Calais, Paris – Laon, Aulnay – Aéroport CDG, Mitry – Aéroport CDG, Thionville – Apach, Nanterre – La Défense) sont complétées à la main ; les autres lignes sans régime (environ 35 km) sont exclues de la part de voie unique.
- La fréquentation est celle publiée par la SNCF, sans correction (par exemple pour des gares en travaux).
- Les longueurs sont calculées par département à partir des tracés SNCF Réseau.
- La liste des gares TGV a fait l'objet de corrections ponctuelles.

## Confidentialité

Le site ne dépose aucun cookie, ne contient aucun outil de mesure d'audience et ne fait appel à aucun service tiers : toutes les ressources (code, données, police Inter, bibliothèque D3.js) sont servies depuis ce dépôt.

## Mises à jour

Le site sera actualisé avec les données 2025 dès leur publication. Les suggestions et corrections sont les bienvenues.

## Auteur

Analyse et conception : **Jules Bourgeois**

## Licence

- **Code et conception graphique** : © 2026 Jules Bourgeois, tous droits réservés.
- **Données** (`data.json`, `lignes.json`, `territoires.json`) : bases dérivées de données ouvertes, diffusées sous licence **ODbL**, comme les données SNCF d'origine.
- **D3.js** (`d3.min.js`) : licence ISC.
- **Police Inter** (`fonts/`) : licence SIL Open Font License 1.1, voir `fonts/OFL.txt`.

Détails dans [LICENSE](LICENSE).
