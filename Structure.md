# Structure du site web

Il peut être utile de se renseigner sur [Jekyll](https://jekyllrb.com/docs/home/) (le générateur de site utilisé) avant tout. Les pages sont écrites en html (`.html`) ou en markdown (`.md`).

## Dossiers principaux

Le site est en deux langues, séparées dans deux dossiers : `fr/` et `en/`. Dans chacun d'eux on retrouvera les mêmes répertoires "spéciaux" : 

#### _posts : le blog

Un *post* doit être daté. Le fichier est toujours nommé `yyyy-mm-dd-titre_du_post.html` Il doit aussi comporter une image, de taille 800x450 et un titre. Optionellement (mais recommandé), on peut fournir deux images : simple (400x225) et double (800x450) résolution.

Additionellement, on peut donner des `tags` au post pour le relier à du contenu similaire.

Exemple d'entête de post : 
```
---
title: Digital Art
image: /static/img/posts/art_numerique/h_itsme_titre.jpg
image2x: /static/img/posts/art_numerique/h_itsme_titre_2x.jpg
tags: evenementiel, formation
---
```
#### products : les produits