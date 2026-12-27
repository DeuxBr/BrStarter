# BrClaims

<p align="center"><img src="affiches/fr/1-banniere.png" alt="BrClaims · banniere" width="800"></p>

<p align="center"><b><a href="https://github.com/DeuxBr/BrStarter/releases/download/v1.0.0/BrClaims-1.0.0.jar">Télécharger BrClaims 1.0.0</a></b> · <a href="https://www.spigotmc.org/resources/brclaims.142025/">Spigot</a> · <a href="README.en.md">English</a> · <a href="../README.md">Tout le pack</a></p>

Chacun chez soi : terrains pris d'un clic sur la carte, nommés, avec leurs propres règles.

Le joueur ouvre la carte, clique sur un carré libre, le terrain est à lui. Il lui donne un nom et décide de ce que les visiteurs y font.

- **Carte cliquable** : `/claim map` montre les alentours, un clic sur un carré gris prend le terrain et trace son contour.
- **Règles par joueur** : `/claim settings` ouvre les portes, les boutons, les combats ou les monstres.
- **Nom** : « Le Moulin · chez Alice » s'affiche quand on entre.
- **Protection complète** : blocs, coffres, explosions, feu, lave, pistons et distributeurs arrêtés à la frontière.
- **Zones du serveur** : `/zone reserve` protège le spawn sans terrain ni outil.

<p align="center"><img src="affiches/fr/2-protection.png" alt="BrClaims · protection" width="800"></p>

<p align="center"><img src="affiches/fr/3-regles.png" alt="BrClaims · regles" width="800"></p>

<p align="center"><img src="affiches/fr/4-nom.png" alt="BrClaims · nom" width="800"></p>

## Installation

1. Il faut un serveur Paper 1.21.4 ou plus récent, avec Java 21. Spigot et Folia ne sont pas pris en charge.
2. Copiez [`BrClaims-1.0.0.jar`](https://github.com/DeuxBr/BrStarter/releases/download/v1.0.0/BrClaims-1.0.0.jar) dans le dossier `plugins`, puis redémarrez.
3. Protégez votre spawn avec `/zone reserve`, chunk par chunk.
4. Fixez le nombre de terrains par groupe dans `config.yml`.

Essayé sur Paper 1.21.11 et 26.3.

## Commandes

| Commande | Effet |
| --- | --- |
| `/claim take` | Protège le terrain où vous êtes |
| `/claim release` | Libère ce terrain |
| `/claim trust <player>` | Le laisse construire chez vous |
| `/claim untrust <player>` | Lui retire ce droit |
| `/claim info` | Dit à qui est ce terrain |
| `/claim list` | Liste vos terrains |
| `/claim map` | Montre les alentours, un clic prend un terrain |
| `/claim border` | Trace le contour du terrain |
| `/zone reserve` | Réserve ce terrain au serveur |
| `/zone release` | Le rend aux joueurs |
| `/claim name <name>` | Donne un nom à vos terrains |
| `/claim settings` | Règle ce que les visiteurs peuvent faire |
| `/brclaims` | Affiche l'aide, limitée aux droits du joueur |
| `/brclaims version` | Donne la version |
| `/brclaims permissions [player]` | Montre les droits d'un joueur connecté |
| `/brclaims reload` | Relit la configuration |

## Permissions

Le plus simple est de donner un groupe entier, avec LuckPerms ou un équivalent :

| Groupe | Contenu | Par défaut |
| --- | --- | --- |
| `brclaims.player` | Tout ce qu'un joueur fait par défaut. | tous |
| `brclaims.staff` | Les droits de l'équipe, sans la configuration. | opérateurs |
| `brclaims.admin` | Tous les droits du plugin. | opérateurs |

Ou permission par permission :

| Permission | Effet | Par défaut |
| --- | --- | --- |
| `brclaims.claim.use` | Prendre, nommer et régler ses terrains. | tous |
| `brclaims.claim.release` | Libérer le terrain d'un autre joueur. | opérateurs |
| `brclaims.protection.bypass` | Construire partout. | opérateurs |
| `brclaims.zone.reserve` | Réserver des terrains au serveur. | opérateurs |
| `brclaims.admin.reload` | Relire la configuration. | opérateurs |
| `brclaims.admin.permissions` | Consulter les droits d'un joueur. | opérateurs |
| `brclaims.limit.<groupe>` | Nombre de terrains du groupe, fixé dans `claims.limits` | personne |

Pour retirer un droit donné à tous, refusez sa permission au groupe, par exemple avec LuckPerms :
`/lp group default permission set brclaims.claim.use false`.

## Configuration

- `config.yml` : les réglages. Une valeur illisible est signalée dans la console, et celle d'origine est utilisée.
- `messages.yml` : tous les textes, au format MiniMessage. Un texte vidé n'est plus envoyé.
- `brclaims.db` : les données, en SQLite. Copiez ce fichier serveur arrêté pour le sauvegarder.

Rien ne quitte votre serveur, et aucune adresse IP n'est enregistrée.

## ItemsAdder

Facultatif : sans lui, le plugin fonctionne normalement. S'il est installé, il est reconnu au démarrage.

- **Protection** : poser, casser ou utiliser un bloc ou un meuble du pack est refusé chez les autres, meubles articulés compris.
- **Règle de plus** : « Meubles utilisables par tous » apparaît dans `/claim settings`.
- **Zones du serveur** : ajoutez `pack:banc` à `zones.usable-blocks` pour laisser tout le monde s'en servir.
- **Icônes des menus** : la section `icons` de `config.yml` accepte `pack:objet`.
- **Images de police** : `<image:pack:nom>` dans `messages.yml`. `<image:pack:nom:-16>` la décale, pour habiller le fond d'un menu.

Un objet s'écrit `pack:objet`, comme dans ItemsAdder. Après `/iareload`, la configuration est relue toute seule.

Écrit pour l'API d'ItemsAdder 4.0.17.

## Licence

Gratuit, sans revente ni republication : voir [LICENCE](LICENCE).

DeuxBr · deuxbr.fr
