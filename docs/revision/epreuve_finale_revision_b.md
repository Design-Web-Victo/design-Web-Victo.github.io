# Épreuve finale - Révision B

Ressource pour l'exercice : [epreuve_finale_revision_b.zip](../ressources/epreuve_finale_revision_b.zip){target=_blank}

## Notions couvertes par l'exercice

- [Grid](../notes/css/grid.md){target=_blank} ou [Flexbox](../notes/css/flexbox.md){target=_blank}
- [sélectionner un élément HTML en JS](../notes/js/js_getelement.md){target=_blank}
- [Manipuler les attributs d'un élément HTML](../notes/js/js_attribute.md){target=_blank} (modifier les classes)
- [Lier un événement à un élément HTML](../notes/js/js_event.md){target=_blank} (lancer la fonction depuis HTML, addEventListener)
- [Les animations](../notes/css/animation.md){target=_blank}
- [Les variables](../notes/css/variable.md){target=_blank}
- [Les objets](../notes/js/js_object.md){target=_blank}

## Mise en situation

Vous devez créer à partir d'un nouveau projet la page suivante qui simule un écran de sélection d'un jeu fictif. 

Les images et la police de caractère à utiliser sont dans le fichier de ressources à télécharger.

<figure markdown>
  ![epreuve_finale_revB_01.png](../images/epreuve_finale_revB_01.png){.center .shadow}
  <figcaption>La page à reproduire</figcaption>
</figure>

## Précisions

- Utilisez des balises sémantiques significatives quand c'est approprié.
- Utilisez les couleurs suivantes: 

```css title="Charte des couleurs"
--couleur-fond-titre: rgba(0, 0, 0, 0.75);
--vert-tortue: #57d303;
--jaune-logo: #f9db03;
--rouge-logo: #ed000f;
```

### Entête

- L'image de titre est centré à la page et à une hauteur fixe de 150px
- La couleur de fond est un dégradé qui passe de la couleur `--couleur-fond-titre` à `rgba(0, 0, 0, 0)`. Essayez de le faire avec un `linear-gradient`
- Il y a un espacement interne de `0.5rem` dans cette section, donc la hauteur total de l'entête sera de 1rem plus le 150px de l'image.

---

### Section principale

<figure markdown>
  ![epreuve_finale_revB_02.png](../images/epreuve_finale_revB_02.png){.center .shadow}
  <figcaption>Section principale</figcaption>
</figure>

- Utilisez la méthode que vous préférez pour la division de cette section (personnellement j'ai utilisé un mélange de flex et grid)
- Elle doit avoir une largeur maximal de 1000px et être centré à la page
- Utilisez la police de caractère `gameplay.ttf` disponible dans le dossier de ressources pour le titre "Sélectionnez votre personnage" et le nom du personnage.
- Pour ajouter une bordure au titre et nom du personage, utilisez la propriété `-webkit-text-stroke: 1px #000;`
- Les icones de personnages doivent être disposées de la même façon que sur le gabarit (2 par ligne sur 3 ligne au total)
- Pour ajouter le nom du personnage au-dessus de sa photo en grand format, vous pouvez:
    - Avoir l'image en arrière-plan d'une div et aligner le texte avec flexbox
    - Utiliser la propriété css `position` pour placer manuellement le texte au-dessus de l'image
    - Utiliser `translate()` sur le texte pour le déplacer au-dessus de l'image.

#### Fonctionnalité JavaScript 

- Au chargement de la page il y a déjà un personnage de sélectionné (que vous pouvez coder en dur).
- Il y a une animation en continu sur son icone d'un `box-shadow` qui augmente et diminue en intensité indéfiniment.
- Quand on clique sur une autre icone, l'animation sera sur elle et la photo et le nom du personnage va changer en conséquence. (Les noms sont dans le nom de l'image)

---

### Bas de page

- Un bouton centré à la page avec un arrière-plan dégradé des couleurs `--jaune-logo` et `--rouge-logo`
- Quand on clique sur le bouton, créez un objet avec les informations suivantes et affichez le à la console avec `console.table()`:
    - Le nom du personnage
    - Une propriété score égale à 0
    - Une propriété nouvelle partie égale à true
 