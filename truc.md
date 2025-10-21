# Rappel des consignes

On souhaite concevoir un site e-commerce de vente, livraison et revente de livres, nommé « Nile ». 

Chaque client ou vendeur potentiel disposera d’un compte utilisateur. Les utilisateurs peuvent afficher un nom différent du login utilisé pour se connecter. Une adresse électronique et une adresse postale sous toutes deux nécessaires, y compris un nom légal ou une désignation légale à minima. 

Les clients doivent ajouter un ou plusieurs comptes de facturations sur leur compte utilisateur. Un compte de facturation est un moyen de paiement : carte bancaire ou IBAN pour le moment. 

Les ouvrages sont référencés sur le site uniquement s’ils y ont été vendus au moins une fois. Il existe plusieurs critères pour les ouvrages, qui peuvent être utilisés pour effectuer des recherches : catégorie, genres, titre, auteur(s), éditeur... 

Un livre appartient à une catégorie parmi : 

- Roman 
- Magazine 
- Bande dessinée 
- Manga 

Parfois, certains ouvrages sont publiés sous plusieurs éditions. On doit pouvoir trouver les éditions d’un même ouvrage. 

Un vendeur met en vente un ou plusieurs exemplaires d’un ouvrage à un certain prix, chaque exemplaire indiquant l’état de l’ouvrage. Une vente peut être limitée dans le temps ; après que ce temps soit écoulé, les exemplaires restants sont automatiquement retirés de la vente. 

Lorsqu’une vente d’un exemplaire est validée, une facture est générée et une livraison est lancée. La date de livraison est automatiquement décidée par le système en fonction de l’adresse postale de livraison choisie par l’acheteur (chaque acheteur peut ajouter temporairement ou durablement une ou plusieurs adresses de livraison – par défaut une adresse de livraison et une adresse de facturation identique à l’adresse postale de la création de compte sont créées). 

A la réception, l’acheteur peut noter la vente, uniquement positivement (+1) ou négativement (-1). 

Enfin, en cas de non-réception d’un ouvrage par exemple, un acheteur peut faire réclamation. Les administrateurs du système contactent ensuite les parti pris pour vérifier ce qui a pu se passer et décider d’un éventuel remboursement des sommes qui pourraient être engagées. 

# Proposition de solution

## Listing de données

On peut déjà commencer à anticiper le rangement des données en étant explicite dans leur nom. Commençons par la partie client.

> Chaque client ou vendeur potentiel disposera d’un compte utilisateur.
> Les utilisateurs peuvent afficher un nom différent du login utilisé pour se connecter.
> Une adresse électronique et une adresse postale sous toutes deux nécessaires, y compris un nom légal ou une désignation légale à minima. 

On en déduit les données utiles :
- login du client
- nom affiché du client
- adresse électronique du client
- adresse postale du client
- nom légal ou désignation légale du client

On pourra imaginer distinguer les entreprises (désignation légale) des particuliers (nom légal). Restons simples pour le moment

> Les clients doivent ajouter un ou plusieurs comptes de facturations sur leur compte utilisateur.
> Un compte de facturation est un moyen de paiement : carte bancaire ou IBAN pour le moment. 

On ignore le contenu réel quant à ces informations, donc restons vague.
- informations du compte de facturation
- type de compte de facturation (CB ou IBAN)
- client du compte de facturation

Passons maintenant aux ouvrages.

> Les ouvrages sont référencés sur le site uniquement s’ils y ont été vendus au moins une fois.
> Il existe plusieurs critères pour les ouvrages, qui peuvent être utilisés pour effectuer des recherches : catégorie, genres, titre, auteur(s), éditeur... 
> [...]
> Un livre appartient à une catégorie parmi : 
> 
> - Roman 
> - Magazine 
> - Bande dessinée 
> - Manga 

- titre de l'ouvrage
- catégorie de l'ouvrage (parmi Roman, Magazine, Bande dessinée ou Manga)
- genres de l'ouvrage (le pluriel nous indique déjà que ceci va se transformer)
- auteurs de l'ouvrage (idem !)
- ~éditeur de l'ouvrage~

Sur ce dernier point, une ligne plus loin nous renseigne :

> Parfois, certains ouvrages sont publiés sous plusieurs éditions. On doit pouvoir trouver les éditions d’un même ouvrage.

Il est donc préférable d'être capable de décliner un ouvrage en éditions.

- nom de l'éditeur
- éditeur de l'édition de l'ouvrage
- ouvrage de l'édition de l'ouvrage (formulation étrange, n'est-ce pas ?)
- année de publication de l'édition de l'ouvrage

On peut imaginer "déplacer" certaines données (catégorie ou genres par exemple) depuis l'ouvrage vers son édition. Restons simples.

> Un vendeur met en vente un ou plusieurs exemplaires d’un ouvrage à un certain prix, chaque exemplaire indiquant l’état de l’ouvrage.
> Une vente peut être limitée dans le temps ; après que ce temps soit écoulé, les exemplaires restants sont automatiquement retirés de la vente.

Ok, on commence à parler des ventes et des exemplaires.

- édition de l'exemplaire
- prix de l'exemplaire
- état de l'exemplaire
- exemplaire(s) de la vente (ici, on détecte déjà qu'on pourra avoir plusieurs exemplaires pour une même vente !)
- prix total de la vente (peut-être un doublon avec le prix de l'exemplaire ? on verra ça !)
- date limite de la vente (non-obligatoire)
- vendeur

> Lorsqu’une vente d’un exemplaire est validée, une facture est générée et une livraison est lancée.
> La date de livraison est automatiquement décidée par le système en fonction de l’adresse postale de livraison choisie par l’acheteur (chaque acheteur peut ajouter temporairement ou durablement une ou plusieurs adresses de livraison – par défaut une adresse de livraison et une adresse de facturation identique à l’adresse postale de la création de compte sont créées). 

Cela se complique !
Il semblerait que la facture et la livraison soit reliées à la vente d'UN exemplaire.
Pour faciliter tout ça, ajoutons donc des identifiants, dès maintenant : un numéro de vente.

- numéro de la vente
- exemplaire de la vente de l'exemplaire (encore cette formulation !)
- vente de la vente de l'exemplaire (décidément !)
- numéro de facture de la vente de l'exemplaire
- date de livraison de la vente de l'exemplaire
- acheteur de la vente de l'exemplaire
- adresse de livraison de la vente de l'exemplaire
- adresse de facturation de la vente de l'exemplaire
- compte de facturation de la vente de l'exemplaire

Eh oui ! On a bien un acheteur, qui a choisi un compte de facturation, comme indiqué tout au début.
Les adresses de livraison de de facturation sont à retenir également.

On peut aussi imaginer découper les informations de facturation à part, ainsi que les informations de livraison à part.
Je reste ici simple mais fonctionnel.

> A la réception, l’acheteur peut noter la vente, uniquement positivement (+1) ou négativement (-1). 

Cette information est en réalité très simple : il s'agit d'un vote facultatif sur la vente de l'exemplaire !

- vote de la vente de l'exemplaire (1 ou -1, facultatif)

> Enfin, en cas de non-réception d’un ouvrage par exemple, un acheteur peut faire réclamation.
> Les administrateurs du système contactent ensuite les parti pris pour vérifier ce qui a pu se passer et décider d’un éventuel remboursement des sommes qui pourraient être engagées. 

De même, cette information peut aisément être résolue :
- réclamation apportée à la vente de l'exemplaire (oui ou non)

On peut imaginer ajouter une raison, une date... Au choix. Mais si des données sont ajoutées en lien avec la réclamation, mieux vaut la sortir de la vente de l'exemplaire, et l'y lier.

Notre listing total de données ressemblerait donc à celui-ci :

- login du client
- nom affiché du client
- adresse électronique du client
- adresse postale du client
- nom légal ou désignation légale du client
- informations du compte de facturation
- type de compte de facturation (CB ou IBAN)
- client du compte de facturation
- titre de l'ouvrage
- catégorie de l'ouvrage (parmi Roman, Magazine, Bande dessinée ou Manga)
- genres de l'ouvrage (le pluriel nous indique déjà que ceci va se transformer)
- auteurs de l'ouvrage (idem !)
- nom de l'éditeur
- éditeur de l'édition de l'ouvrage
- ouvrage de l'édition de l'ouvrage (formulation étrange, n'est-ce pas ?)
- année de publication de l'édition de l'ouvrage
- édition de l'exemplaire
- prix de l'exemplaire
- état de l'exemplaire
- exemplaire(s) de la vente (ici, on détecte déjà qu'on pourra avoir plusieurs exemplaires pour une même vente !)
- prix total de la vente (peut-être un doublon avec le prix de l'exemplaire ? on verra ça !)
- date limite de la vente (non-obligatoire)
- vendeur de la vente
- numéro de la vente
- exemplaire de la vente de l'exemplaire (encore cette formulation !)
- vente de la vente de l'exemplaire (décidément !)
- numéro de facture de la vente de l'exemplaire
- date de livraison de la vente de l'exemplaire
- acheteur de la vente de l'exemplaire
- adresse de livraison de la vente de l'exemplaire
- adresse de facturation de la vente de l'exemplaire
- compte de facturation de la vente de l'exemplaire
- vote de la vente de l'exemplaire (1 ou -1, facultatif)
- réclamation apportée à la vente de l'exemplaire (oui ou non)

Sur un système complexe, il n'est pas rare de trouver des centaines voire plus de données.
Comprendre le système et être capable d'en sortir les données pertinentes, même à travers des possibles faux positifs, s'apprend en le faisant;
actuellement aucun processus automatisé n'y parvient correctement.

## Dictionnaire de données

Parce que nous avons nommé nos données proprement,
nous pouvons aisément dresser un dictionnaire de données,
en indiquant les points à revérifier.

| Nom de la donnée | Entité | Type | Obl ? | Notes et contraintes |
| --- | --- | --- | --- | --- |
| login | Client | Texte | Y |  |
| nom affiché | Client | Texte | N | Si absent, le login |
| adresse électronique | Client | Texte | Y |  |
| adresse postale | Client | Texte | Y |  |
| nom légal ou désignation légale | Client | Texte | Y |  |
| informations | CompteFactu | Texte | Y |  |
| type | CompteFactu | Texte | Y | CB ou IBAN |
| client | CompteFactu | Client | Y |  |
| titre | Ouvrage | Texte | Y |  |
| catégorie | Ouvrage | Texte ? | Y | parmi Roman, Magazine, Bande dessinée ou Manga |
| genres | ? | ? | ? |  |
| auteurs | ? | ? | ? |  |
| nom | Editeur | Texte | Y |  |
| éditeur | Edition | Editeur | Y |  |
| ouvrage | Edition | Ouvrage | Y |  |
| année de publication | Edition | Entier ? | Y |  |
| édition | Exemplaire | Edition | Y |  |
| prix | Exemplaire | Décimal | Y |  |
| état | Exemplaire | Texte | Y | Parmi "Neuf", "Occasion", "Abimé" |
| exemplaire(s) | ? | ? | ? |  |
| prix total | Vente | Décimal | ? |  |
| date limite | Vente | Date et heure | N |  |
| vendeur | Vente | Client | Y |  |
| numéro | Vente | Entier | Y |  |
| exemplaire | ExVendu | Exemplaire | Y |  |
| vente | ExVendu | Vente | Y |  |
| numéro de facture | ExVendu | Entier | Y |  |
| date de livraison | ExVendu | Date | Y |  |
| acheteur | ExVendu | Client | Y |  |
| adresse de livraison | ExVendu | Texte | Y |  |
| adresse de facturation | ExVendu | Texte | Y |  |
| compte de facturation | ExVendu | CmpteFactu | Y |  |
| vote | ExVendu | Entier | N | 1 ou -1 |
| réclamation apportée | ExVendu | Booléen | Y |  |

Adressons maintenant les points d'interrogation.

Tout d'abord, les listes de genres et d'auteurs.
Ces éléments se résolvent plutôt aisément, par des entités séparées.
Puis, on ajoute les liens entre les ouvrages et ces entités !

| Nom de la donnée | Entité | Type | Obl ? | Notes et contraintes |
| --- | --- | --- | --- | --- |
| nom | Genre | Texte | Y |  |
| nom | Auteur | Texte | Y |  |
| genre | GenreOuvrage | Genre | Y |  |
| ouvrage | GenreOuvrage | Ouvrage | Y |  |
| auteur | AuteurOuvrage | Auteur | Y |  |
| ouvrage | AuteurOuvrage | Ouvrage | Y |  |

> [!Note]
> Cette démarche de séparation des listes en entités sur "le coté" peut être réalisée lors de la bascule vers le MCD ou l'UML.
> Dans le cadre de notre cours, et de par une certaine expérience, je vous présente cette bascule lors de la mise au point du dictionnaire de données.

Nous avons laissé un point d'interrogation concernant les catégories.
En effet, il est imaginable (et sans doute préférable !) de séparer les catégories dans une entité à part.
Il y a plusieurs avantages à cette pratique, et elle dépend des cas.
Ici, l'avantage principal est la possibilité de refondre nos catégories si souhaité dans le futur, et ce à moindre coût.

| Nom de la donnée | Entité | Type | Obl ? | Notes et contraintes |
| --- | --- | --- | --- | --- |
| catégorie | Ouvrage | Catégorie | Y |  |
| nom | Catégorie | Texte | Y | Unique parmi Roman, Magazine, Bande dessinée ou Manga |

Enfin nous arrivons à la difficulté principale : les exemplaires mis en vente.
En réalité, la résolution peut être aisée.
Pour une vente, nous avons un certain nombre d'exemplaires, tout comme nous avons un certain nombre d'auteurs pour un ouvrage !
Résolvons donc cela de la même manière, via une entité intermédiaire :

| Nom de la donnée | Entité | Type | Obl ? | Notes et contraintes |
| --- | --- | --- | --- | --- |
| exemplaire | ExVente | Exemplaire | Y |  |
| vente | ExVente | Vente | Y |  |

Mmmmh... nous avons deux entités similaires : ExVente, qui gère la mise en vente d'un exemplaire, et ExVendu, qui gère la vente réalisée d'un exemplaire.
Partant de là, nous avons trois possibilités :
- rassembler les deux entités en une
- - rendre facultatif les données de facturation et livraison, et ne les remplir qu'à la vente effective
- - déplacer les données de facturation et livraison dans des entités à part, et ne les lier qu'à la vente effective
- laisser tel quel MAIS préciser des contraintes
- - par exemple, retirer automatiquement un exemplaire de la vente s'il est... vendu

Pour un souci de facilité d'exercice, nous allons laisser cela tel quel. La solution 2, d'expérience, est souvent préférable.
Chaque solution a ses avantages et ses inconvénients.

Il reste quelques détails.
L'année de publication est un choix, nous aurions pu choisir une DATE de publication. Pour rester simples dans le cadre de l'exercice, nous allons conserver l'année.
Le prix total est une donnée qui pourrait être calculée. Retirons-la.

| Nom de la donnée | Entité | Type | Obl ? | Notes et contraintes |
| --- | --- | --- | --- | --- |
| année de publication | Edition | Entier ? | Y |  |

Enfin, nous avons négligé quelque chose jusqu'ici.
Bien que nous avons indiqué sur les données faisant référence à d'autres entités le type de l'entité rattachée, nos entités n'ont aucun identifiant, donc rien à quoi faire référence en réalité.
Ajoutons nos identifiants !
Dans l'ensemble, il s'agit surtout d'identifiants artificiels. L'ISBN peut être utilisé (après vérification !) sur l'édition d'un ouvrage, ce qui nous donne un identifiant organique.
Encore une fois, nos entités ont besoin d'un identifiant; mais nos entités "reliant" deux entités (comme AuteurOuvrage) n'en ont nul besoin : l'identifiant EST le couple de relation !

| Nom de la donnée | Entité | Type | Obl ? | Notes et contraintes |
| --- | --- | --- | --- | --- |
| id | Client | Identifiant | Y |  |
| id | CompteFactu | Identifiant | Y |  |
| id | Ouvrage | Identifiant | Y |  |
| id | Catégorie | Identifiant | Y |  |
| id | Genre | Identifiant | Y |  |
| id | Auteur | Identifiant | Y |  |
| id | Editeur | Identifiant | Y |  |
| isbn | Edition | Identifiant | Y |  |
| id | Exemplaire | Identifiant | Y |  |
| id | Vente | Identifiant | Y |  |

A ce point, toutes nos données sont listées, dans notre dictionnaire de données !

| Nom de la donnée | Entité | Type | Obl ? | Notes et contraintes |
| --- | --- | --- | --- | --- |
| id | Client | Identifiant | Y |  |
| login | Client | Texte | Y |  |
| nom affiché | Client | Texte | N | Si absent, le login |
| adresse électronique | Client | Texte | Y |  |
| adresse postale | Client | Texte | Y |  |
| nom légal ou désignation légale | Client | Texte | Y |  |
| id | CompteFactu | Identifiant | Y |  |
| informations | CompteFactu | Texte | Y |  |
| type | CompteFactu | Texte | Y | CB ou IBAN |
| client | CompteFactu | Client | Y |  |
| id | Ouvrage | Identifiant | Y |  |
| titre | Ouvrage | Texte | Y |  |
| catégorie | Ouvrage | Catégorie | Y |  |
| id | Catégorie | Identifiant | Y |  |
| nom | Catégorie | Texte | Y | parmi Roman, Magazine, Bande dessinée ou Manga |
| id | Genre | Identifiant | Y |  |
| nom | Genre | Texte | Y |  |
| id | Auteur | Identifiant | Y |  |
| nom | Auteur | Texte | Y |  |
| genre | GenreOuvrage | Genre | Y |  |
| ouvrage | GenreOuvrage | Ouvrage | Y |  |
| auteur | AuteurOuvrage | Auteur | Y |  |
| ouvrage | AuteurOuvrage | Ouvrage | Y |  |
| id | Editeur | Identifiant | Y |  |
| nom | Editeur | Texte | Y |  |
| isbn | Edition | Identifiant | Y |  |
| éditeur | Edition | Editeur | Y |  |
| ouvrage | Edition | Ouvrage | Y |  |
| année de publication | Edition | Entier | Y |  |
| id | Exemplaire | Identifiant | Y |  |
| édition | Exemplaire | Edition | Y |  |
| prix | Exemplaire | Décimal | Y |  |
| état | Exemplaire | Texte | Y | Parmi "Neuf", "Occasion", "Abimé" |
| exemplaire | ExVente | Exemplaire | Y |  |
| vente | ExVente | Vente | Y |  |
| id | Vente | Identifiant | Y |  |
| prix total | Vente | Décimal | ? |  |
| date limite | Vente | Date et heure | N |  |
| vendeur | Vente | Client | Y |  |
| numéro | Vente | Entier | Y |  |
| exemplaire | ExVendu | Exemplaire | Y |  |
| vente | ExVendu | Vente | Y |  |
| numéro de facture | ExVendu | Entier | Y |  |
| date de livraison | ExVendu | Date | Y |  |
| acheteur | ExVendu | Client | Y |  |
| adresse de livraison | ExVendu | Texte | Y |  |
| adresse de facturation | ExVendu | Texte | Y |  |
| compte de facturation | ExVendu | CmpteFactu | Y |  |
| vote | ExVendu | Entier | N | 1 ou -1 |
| réclamation apportée | ExVendu | Booléen | Y |  |
