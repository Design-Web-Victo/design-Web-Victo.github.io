# Épreuve finale - Révision A

Projet de départ : [epreuve_finale_revision_a.zip](../ressources/epreuve_finale_revision_a.zip){target=_blank}

## Notions couvertes par l'exercice

- [Grid](../notes/css/grid.md){target=_blank} ou [Flexbox](../notes/css/flexbox.md){target=_blank}
- [sélectionner un élément HTML en JS](../notes/js/js_getelement.md){target=_blank}
- [Manipuler les attributs d'un élément HTML](../notes/js/js_attribute.md){target=_blank} (modifier les classes)
- [Lier un événement à un élément HTML](../notes/js/js_event.md){target=_blank} (lancer la fonction depuis HTML, addEventListener)
- [Créer, ajouter et supprimer un élément HTML](../notes/js/js_create_element.md){target=_blank}
- [Les animations](../notes/css/animation.md){target=_blank}
- [Les formulaires](../notes/formulaire/structure.md) et [les contrôles de saisie](../notes/formulaire/element.md){target=_blank}
- [Les variables](../notes/css/variable.md){target=_blank}

## Mise en situation

Vous devez développer une carte de produit affichant les informations d'un casse-tête. Vous utiliserez ensuite cette carte pour afficher quelques produits, dont les informations vous seront données, dans une section prédéfinie d'une page html déjà construite. Dans cette même page se situe un formulaire qui vous permettra d'ajouter de nouveaux produits en utilisant la carte que vous aurez produite.

Vous devrez aussi développer une deuxième page utilisant le même style pour afficher le détail d'un produit.  

## Section liste-puzzles

- Le fichier **index.html** est incomplet. 
  La structure de base est présente, mais les produits ne s'affichent pas dans la section **liste-puzzles**. 

- Liez les feuilles de styles au fichier html (base.css qui contient les styles de base de la page et style.css qui contiendra vos ajouts)
- Reproduisez la section des produits en vous basant sur l'image présentée à la prochaine page:

<figure markdown>
  ![Gabarit](../images/final_page.png){.center .shadow}
  <figcaption><a href="../images/final_page.png" target="_blank">Taille réelle</a></figcaption>
</figure>

### Précisions

  - Dans le fichier **scripts.js** vous avez un tableau d'objets avec les informations de différents casse-têtes. Vous pouvez les utiliser pour tester mais ==vous n'êtes pas tenu de les afficher automatiquement au chargement==.
  - La largeur des cartes représentant chaque produit doit être uniforme et se situer entre 240 et 300 pixels.  *(dans l'exemple fourni, la largeur maximale d'une carte est fixée à 300 pixels)*
  - Les marges entre les cartes doivent être uniformes. *(dans l'exemple fourni, il y a une marge de 1rem entre les cartes et le reste de l'espacement est distribué à droite)*
  - Les marges intérieures doivent être uniformes. *(dans l'exemple fourni, il y a un padding de 1rem dans les cartes)*
  - L'image doit être animée au survol de la souris et s'agrandir un peu. Assurez-vous de prévoir un espace pour qu'elle puisse s'agrandir sans dépasser la taille de la carte.  *(dans l'exemple fourni, sa taille augmente de 10%)*
  - Le titre du fabricant (ex: Ravensburger) doit être aligné à droite et être en italique. 
  - Le prix doit être aligné à gauche et utiliser la police Roboto Mono (https://fonts.google.com/specimen/Roboto+Mono).
  - Le titre du casse-tête et le nombre de morceaux doivent être alignés à gauche et être en gras.
  - Le lien « Plus d'informations » doit mener à la page produit.html *(consultez la page suivante pour des précisions sur la page produit.html)*. Le style du lien (coins arrondis, pointeur, marges et taille du texte) doit être le même que le bouton « Ajouter » présent dans la zone de gauche (sidenav). La couleur de fond doit être définie par la variable **fourth-color** et la couleur du texte et de la bordure doit être définie par la variable **second-color**. Au survol de la souris, les couleurs de texte et de fond doivent être inversées. 
  - Les bordures des produits réguliers doivent être de 1 pixel, avec des coins arrondis et une bordure de couleur définie par la variable **bordure-card**. 

## Bouton « Ajouter »

Le formulaire présent dans la zone de gauche (aside) doit permettre à l'utilisateur d'ajouter un produit dans la section « liste-puzzles ».

### Précisions

  - Vous n'avez pas à faire de validations. Nous présumons que l'utilisateur saisit les informations correctement. 
  - Le style d'un produit ajouté doit être identique aux autres présents dans la section, à l'exception de l'ombre qui doit être présente seulement sur les produits ajoutés en utilisant le bouton. 
  - Le produit doit s'ajouter **à la suite** des autres produits déjà présent. 
  - Les **nouveaux** produits doivent avoir un contour (*box-shadow* ou bordure) de votre choix.
  - Lorsque la case « Ajouter une image aléatoire » est **cochée**, l'url de l'image à utiliser est https://picsum.photos/800/600?random=indiceNombre", où indiceNombre représente un nombre initialisé à 1 qui incrémente de 1 à chaque nouvellle image alératoire générée.
  - Lorsque la case « Ajouter une image aléatoire » n'est pas **cochée**, l'url de l'image à utiliser doit correspondre à l'image default_puzzle.jpg présente dans le dossier assets/images.

  Voici un exemple d'affichage attendu avec **deux** produits ajoutés: 

<figure markdown>
  ![ProduitsAjoutes](../images/final_produitsAjoutes.png){.center .shadow}
  <figcaption>Voici un exemple d'affichage attendu avec <strong>deux</strong> produits ajoutés</figcaption>
</figure>

## Page produit.html

- Créez le fichier produit.html
- Ajoutez le titre "Épreuve finale A24 - Produit.html - votreNom (1234567)"
- Liez correctement les feuilles de styles utilisées dans la page index.html
- Ne liez pas le fichier JavaScript (cette page n'a pas d'interactivité)
- Recopiez l'entête du fichier index.html
- Reproduisez la section principale (main) en vous basant sur l'image présentée à la prochaine page:
 
 ![PageProduit](../images/final_page_produit.png "Page produit")

### Précisions

  - Utilisez les valeurs par défaut présentes dans l'image. (Nom du casse-tête, fabricant, prix, etc...)
  - L'image doit être placée à gauche et les informations à droite.
  - L'image doit correspondre à l'image default_puzzle.jpg présente dans le dossier assets/images.
  - Le nom du casse tête doit être un titre de niveau 1.
  - Le nom du fabricant doit être un sous-titre de niveau 2.
  - Le nombre de morceaux et le prix doit être un sous-titre de niveau 3. 
  - Le prix doit utiliser la police Roboto Mono (https://fonts.google.com/specimen/Roboto+Mono).
  - La description doit contenir un paragraphe d'alignement **justifié** de 150 mots (lorem ipsum).






