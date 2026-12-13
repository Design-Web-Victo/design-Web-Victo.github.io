# Épreuve finale - Révision C

## Notions couvertes par l'exercice

- [Les formulaires](../notes/formulaire/structure.md) et [les éléments de saisie](../notes/formulaire/element.md)
- [La validation HTML](../notes/formulaire/validation_html.md) et [la validation JavaScript](../notes/formulaire/validation_js.md)
- [Le design adaptatif](../notes/responsive_design.md) et les [media queries](../notes/css/mediaquery.md)
- [Lier un événement à un élément HTML](../notes/js/js_event.md)
- [Les objets JavaScript](../notes/js/js_object.md) et [les tableaux](../notes/js/js_array.md)
- [Le stockage local](../notes/js/js_local_storage.md)

## Mise en situation

Vous devez créer une page permettant à un visiteur de commenter une image et de lui attribuer une note sur 10. La page doit s'adapter à la largeur de l'écran. Les avis soumis doivent être conservés dans le navigateur à l'aide de `localStorage`.

Créez un nouveau projet avec la structure suivante :

```text
revision_c/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
```

Utilisez une image aléatoire de Picsum, comme dans la révision A. Remplacez `indiceNombre` par un nombre entier positif :

```text
https://picsum.photos/800/600?random=indiceNombre
```

Par exemple, utilisez `https://picsum.photos/800/600?random=1` pour l'image à commenter. Insérez cette adresse comme source de l'image dans la page.

## Structure de la page

- Utilisez des éléments sémantiques appropriés (`header`, `main`, `section`, `form`, `figure` et `footer`, au besoin).
- La page doit présenter un titre, l'image à commenter et un formulaire d'avis.
- Sur grand écran, le formulaire doit être à gauche et l'image à droite.
- Sur petit écran, le formulaire et l'image doivent s'empiler sans défilement horizontal. L'image doit rester entièrement visible et conserver ses proportions.
- Utilisez une mise en page CSS avec Grid ou Flexbox et au moins un point de rupture avec une media query.
- Les champs, les boutons et les textes doivent demeurer lisibles et faciles à utiliser au clavier et sur écran tactile.
- Ajoutez un texte alternatif descriptif à l'image et associez chaque champ à une étiquette visible.

## Formulaire d'avis

Le formulaire doit contenir :

- un champ de commentaire obligatoire;
- un champ de note obligatoire, avec une valeur entière de 1 à 10;
- un bouton de soumission.

### Validation

- Utilisez les attributs HTML appropriés : `required`, `min`, `max`, `step`, `minlength` et `maxlength`.
- Le commentaire doit contenir de 20 à 300 caractères, après avoir retiré les espaces au début et à la fin.
- La note doit être un nombre entier entre 1 et 10 inclusivement.
- À la soumission, interceptez l'événement `submit` en JavaScript et empêchez le comportement par défaut du formulaire.
- Si une valeur est invalide, affichez un message compréhensible près du champ concerné. N'enregistrez pas l'avis invalide.
- Les messages d'erreur doivent pouvoir être annoncés par les technologies d'assistance.
- Après une soumission valide, affichez une confirmation et videz le formulaire.

## Enregistrement et affichage des avis

- Chaque avis doit être représenté par un objet contenant le commentaire et la note.
- Regroupez les avis dans un tableau JavaScript. À chaque soumission valide, ajoutez le nouvel objet à ce tableau sans remplacer les avis précédents.
- Enregistrez le tableau complet sous une même clé dans `localStorage`, dans un format qui permet de le reconstituer.
- Au chargement de la page, récupérez les avis enregistrés et reconstituez le tableau; si aucune donnée n'est présente, commencez avec un tableau vide.
- Affichez les avis du tableau sous le formulaire. Une nouvelle soumission doit s'ajouter aux avis existants, sans les remplacer.
- Si aucun avis n'est enregistré, affichez un message indiquant qu'il n'y a pas encore d'avis.
- Après deux soumissions valides, rechargez la page : les deux avis doivent toujours être affichés.

> Les données restent dans le navigateur utilisé pour l'exercice; elles ne sont pas envoyées à un serveur.

## Vérifications à effectuer

1. Soumettre le formulaire vide : il doit être refusé.
2. Entrer un commentaire composé uniquement d'espaces ou de moins de 20 caractères : il doit être refusé.
3. Entrer une note de 0, de 11 ou une valeur décimale : elle doit être refusée.
4. Soumettre un commentaire valide avec la note 1, puis un autre avec la note 10 : les deux avis doivent apparaître.
5. Recharger la page : les avis doivent être conservés.
6. Vérifier la disposition sur un grand écran et sur un écran étroit : l'image doit être à droite sur grand écran, et le contenu doit s'empiler sur petit écran sans débordement horizontal.


