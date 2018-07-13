
Avant tout, assurez-vous de bien comprendre les principes de [Jekyll](https://jekyllrb.com) et des templates [Liquid](https://jekyllrb.com/docs/templates/).

De même, ayez en tête la bibliothèque de composants [bootstrap](https://getbootstrap.com) qui fournit des structures prêtes à l'emploi.

ceci étant, holusion.com utilise un certain nombre d'[includes](https://jekyllrb.com/docs/includes/) et de [plugins](https://jekyllrb.com/docs/plugins/) utiles.

## components

Les composants sont dans le dossier `_includes/components`, seul les plus utiles sont décris ici.

### contact_button.html

```Liquid
{% include components/contact_button.html txt="contactez-nous" %}
```
Crée un bouton qui ouvrira le formulaire de contact

### medias/youtube.html

```Liquid
{% include components/medias/youtube.html embed=######## %}
```
Inclut une vidéo youtube en fournissant son **ID**. L'intérêt par rapport à la syntaxe `<iframe>` recommandée par youtube est : 
* Chargement asynchrone, ne ralentit pas le chargement de la page
* Format [responsive](http://getbootstrap.com/docs/4.1/utilities/embed/)

