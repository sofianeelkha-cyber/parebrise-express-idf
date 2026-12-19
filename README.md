# Site Pare Brise Express IDF

Site : https://parebrise-express-idf.fr (hébergé sur GitHub Pages).

## Règle importante : garage le plus proche
Chaque client est orienté **automatiquement vers le garage partenaire le plus proche** de son code postal :
- section « Votre garage partenaire le plus proche » (code postal ou bouton « Me localiser ») ;
- indication en direct sous le champ « Code postal » des formulaires ;
- chaque demande envoyée par e-mail contient le garage attribué, son adresse et la distance ;
- après l'envoi, le client voit la fiche du garage : photo, agent à demander, boutons Écrire à l'agent, SMS, Itinéraire et Waze ;
- l'e-mail de la demande indique aussi l'agent et son portable.

Les distances sont calculées à vol d'oiseau, avec les API gratuites de l'État (geo.api.gouv.fr et api-adresse.data.gouv.fr).
Sans réseau, le site choisit un garage du même département, sinon le premier garage de la liste.

## Ajouter un garage
Dans `index.html`, dans `CONFIG.garages`, ajouter une ligne :

```js
{ nom: "Garage Exemple", adresse: "12 rue Exemple, 93200 Saint-Denis", photo: "img/garages/exemple.jpg", agent: "Karim", agentMobile: "0600000000", horaires: "Lun-Sam 9h-19h" },
```

`adresse` est obligatoire (avec code postal et ville).
- `photo` : photo de la devanture, dans `img/garages/`, pour que le client reconnaisse le garage en arrivant.
- `agent` : prénom de l'agent qui gère la prestation (« À votre arrivée, demandez Karim »).
- `agentMobile` : portable de l'agent. Le client a un bouton « Écrire à Karim » (WhatsApp, message pré-rempli) et un bouton SMS. On ne donne pas le numéro fixe du garage.
- `horaires`, `lat`, `lon` : facultatifs.
Tant que la liste est vide, la section des garages est masquée.

## Formulaire
Les demandes partent par FormSubmit vers parebriseservice.pro@gmail.com (`CONFIG.email`).
