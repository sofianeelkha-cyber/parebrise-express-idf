# Site Pare Brise Express IDF

Site : https://parebrise-express-idf.fr (hébergé sur GitHub Pages).

## Règle importante : garage le plus proche
Chaque client est orienté **automatiquement vers le garage partenaire le plus proche** de son code postal :
- section « Votre garage partenaire le plus proche » (code postal ou bouton « Me localiser ») ;
- indication en direct sous le champ « Code postal » des formulaires ;
- chaque demande envoyée par e-mail contient le garage attribué, son adresse et la distance ;
- après l'envoi, le client voit la fiche du garage avec les boutons Itinéraire, Waze et Appeler.

Les distances sont calculées à vol d'oiseau, avec les API gratuites de l'État (geo.api.gouv.fr et api-adresse.data.gouv.fr).
Sans réseau, le site choisit un garage du même département, sinon le premier garage de la liste.

## Ajouter un garage
Dans `index.html`, dans `CONFIG.garages`, ajouter une ligne :

```js
{ nom: "Garage Exemple", adresse: "12 rue Exemple, 93200 Saint-Denis", telephone: "0100000000", horaires: "Lun-Sam 9h-19h" },
```

`adresse` est obligatoire (avec code postal et ville). `telephone`, `horaires`, `lat` et `lon` sont facultatifs.
Tant que la liste est vide, la section des garages est masquée.

## Formulaire
Les demandes partent par FormSubmit vers parebriseservice.pro@gmail.com (`CONFIG.email`).
