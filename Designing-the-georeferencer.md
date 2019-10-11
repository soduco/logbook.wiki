## Scénario I : création d'une rectification *from scratch*.
C'est le cas le plus simple : un utilisateur U veut géorectifier une image qu'il qu'il possède (1) sur son ordinateur ou qui est accessible par (2) http ou (3) iiif.

Le scénario démarre lorsque U clique sur un bouton du genre `new` ou `start georectifying!`, et il se termine lorsque la géorectification est faite et que U voit le resultat sur son navigateur. 
Très grossièrement, ça donne ça : 

![](https://i.imgur.com/6rxrBUl.png)
Fig. I.a

Bon, avec ce schéma on est pas beaucoup avancés. On voit quand même qu'on va avoir trois principaux processus qui s'enchaînent : récupérer l'image que l'utilisateur veut géorectifier, la géorectifier (c'est quand même le but!) et enfin l'afficher une fois géorectifiée pour que U puisse admirer le résultat^[Et éventuellement le retoucher, mais on laisse ça de coté pour le moment].

Regardons de plus près la première tache intitulée `Get the image`, dont le but est d'obtenir l'image source que U veut géorectifier.
Considérons que les données de l'image peuvent être récupérées sous trois modalités seulement : 
- l'image est directement accessible avec http à une URL 
- l'image est publiée par un service IIIF. Par exemple : https://gallica.bnf.fr/iiif/ark:/12148/btv1b9055204k/
- l'image est sur l'ordinateur de l'utilisateur, il faut donc la télécharger. 

Disons aussi que, quelque soit le choix de l'utilisateur, on souhaite non seulement obtenir l'image, mais également conserver certaines métadonnées sur  de cette image : d'où vient t-elle? par quel moyen l'a t-on récupérée? Est-elle accompagnée d'auttres métadonnées du type Dublin Core (et si oui, on aimerait les conserver aussi)?
On a là des métadonnées de **provenance**, qui renseignent sur la **source** à l'origine de la géorectification qui va être effectuée. Elle permettent de recomposer la **généalogie** d'une géorectification.

Si on décompose  : 
![](https://i.imgur.com/BVoexVl.png)
Fig I.b

## Travaux pratiques 1) : The Verniquet 72 map sheets (HD)
from David Rumsey Map Collection