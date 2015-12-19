# RoadMap

## MENU GÉNÉRAL :	
* Films
* Séries
* Recherche

## VUE GÉNÉRALE :

### Films : 
* les plus populaires
* les mieux notés
* les prochaines sorties

### Séries : 
* les plus populaires
* les mieux notés
* les prochaines sorties

### Display :
* Mobile et Tablette : affiche du premier résultat de la catégorie avec bandeau nom de la catégorie au bas de l’affiche. Slide vers la droite affiche le film suivant de la catégorie (10 résultats max)
* Desktop : affichage carroussel => titre de la catégorie et dix éléments cliquables (affiches) à la Netflix : au hover agrandissement  de la zone avec affichage de 30 résultats

## VUE PAR ONGLET :
* Mobile et Tablette : Icones pour représenter chaque catégorie, + ajoutés à la fin les 3 catégories de l’index. Afficher seulement 6 catégories, et ajouter un bouton “+” pour en afficher d’avantage
* Desktop : meme display que dans vue générale

## VUE PAR CATEGORIE :
* Mobile et Tablette : meme display que sur l’index
* Desktop : pas de vue

## VUE PAR FICHE FILM / SERIE / ACTEUR :
* Mobile : background noir / Affichage verticale des informations : affiche, titre… Casting / Filmographie : affichage photo + nom.
* Desktop : background image du film avec opacité basse / Affichage horizontale des infos. Casting / Filmographie : affichage photo + nom.

## Id genre Movie:
* 28 : Action
* 12 : Adventure
* 16 : Animation
* 35 : Comedy
* 80 : Crime
* 99 : Documentary
* 18 : Drama
* 10751 : Family
* 14 : Fantasy
* 10769 : Foreign
* 36 : History
* 27: Horror
* 10402 : Music
* 9648: Mystery
* 10749 : Romance
* 878 : Science Fiction
* 10770: TV Movie
* 53 : Thriller
* 10752: War
* 37: Western

## Id genre Serie :
* 10759 : Action & Adventure
* 16 : Animation
* 35 : Comedy
* 99 : Documentary
* 18 : Drama
* 10761 : Education
* 10751 : Family
* 10762 : Kids
* 9648 : Mystery
* 10763 : News
* 10764 : Reality
* 10765 : Sci-Fi & Fantasy
* 10766 : Soap
* 10767 : Talk
* 10768 : War & Politics
* 37 : Western

## ANGULAR COMPONENT

* Films
* Séries
* Recherche
* Pour chaque catégorie : recupérer la liste de toutes les catégories en fonction de son menu (Films, séries), et générer une vue pour chaque catgéorie en fonction de son id et de son nom
* Fiche Film : ajouter les recommandations (films similaires)
* Fiche Série : ajouter les recommandations (séries similaires) 
* Fiche Acteur : ajouter filmographies

### NOTES :
* Icone en svg
