# BrSpawn

<p align="center"><img src="affiches/fr/1-banniere.png" alt="BrSpawn · banniere" width="800"></p>

<p align="center"><b><a href="https://github.com/DeuxBr/BrStarter/releases/download/v1.0.0/BrSpawn-1.0.0.jar">Télécharger BrSpawn 1.0.0</a></b> · <a href="https://www.spigotmc.org/resources/brspawn.142022/">Spigot</a> · <a href="README.en.md">English</a> · <a href="../README.md">Tout le pack</a></p>

Vos joueurs voyagent en deux clics : menus de résidences et de warps, exploration au hasard, départs mis en scène.

Vos joueurs retrouvent leurs lieux dans un menu, partent à l'aventure avec `/wild` et voient leur départ se préparer sous leurs pieds.

- **Menus** : `/homes` et `/warp` ouvrent un inventaire, un clic suffit. L'objet tenu pendant `/setwarp` devient l'icône du warp.
- **Exploration** : `/wild` cherche un endroit sûr, hors de l'eau et de la lave, à la distance que vous fixez.
- **Départ visible** : compte à rebours, anneau de particules et son. Bouger ou prendre un coup annule.
- **Demandes** : `/tpa` et `/tpahere` se répondent d'un clic dans le chat.
- **Arrivée contrôlée** : pas de téléportation dans un mur ni dans la lave.

<p align="center"><img src="affiches/fr/2-menus.png" alt="BrSpawn · menus" width="800"></p>

<p align="center"><img src="affiches/fr/3-wild.png" alt="BrSpawn · wild" width="800"></p>

<p align="center"><img src="affiches/fr/4-demandes.png" alt="BrSpawn · demandes" width="800"></p>

## Installation

1. Il faut un serveur Paper 1.21.4 ou plus récent, avec Java 21. Spigot et Folia ne sont pas pris en charge.
2. Copiez [`BrSpawn-1.0.0.jar`](https://github.com/DeuxBr/BrStarter/releases/download/v1.0.0/BrSpawn-1.0.0.jar) dans le dossier `plugins`, puis redémarrez.
3. Placez le spawn avec `/setspawn`.
4. Créez un warp avec `/setwarp <name>`, un objet en main pour lui donner son icône.

Essayé sur Paper 1.21.11 et 26.3.

## Commandes

| Commande | Effet |
| --- | --- |
| `/spawn` | Rejoint le spawn |
| `/home [name]` | Rejoint une résidence |
| `/homes` | Ouvre le menu de vos résidences |
| `/sethome [name]` | Enregistre une résidence ici |
| `/delhome <name>` | Oublie une résidence |
| `/warp [name]` | Rejoint un warp, ou ouvre le menu |
| `/tpa <player>` | Demande à rejoindre un joueur |
| `/tpahere <player>` | Invite un joueur à venir |
| `/tpaccept [player]` | Accepte une demande |
| `/tpdeny [player]` | Refuse une demande |
| `/back` | Revient à l'endroit précédent |
| `/setspawn` | Place le spawn ici |
| `/setwarp <name>` | Crée un warp, avec l'objet en main pour icône |
| `/delwarp <name>` | Supprime un warp |
| `/wild` | Part explorer un endroit au hasard |
| `/brspawn` | Affiche l'aide, limitée aux droits du joueur |
| `/brspawn version` | Donne la version |
| `/brspawn permissions [player]` | Montre les droits d'un joueur connecté |
| `/brspawn reload` | Relit la configuration |

## Permissions

Le plus simple est de donner un groupe entier, avec LuckPerms ou un équivalent :

| Groupe | Contenu | Par défaut |
| --- | --- | --- |
| `brspawn.player` | Tout ce qu'un joueur fait par défaut. | tous |
| `brspawn.staff` | Les droits de l'équipe, sans la configuration. | opérateurs |
| `brspawn.admin` | Tous les droits du plugin. | opérateurs |

Ou permission par permission :

| Permission | Effet | Par défaut |
| --- | --- | --- |
| `brspawn.spawn.use` | Rejoindre le spawn. | tous |
| `brspawn.home.use` | Enregistrer et rejoindre ses résidences. | tous |
| `brspawn.warp.use` | Ouvrir le menu des warps et les rejoindre. | tous |
| `brspawn.request.use` | Demander à rejoindre un joueur, et répondre. | tous |
| `brspawn.wild.use` | Partir explorer au hasard. | tous |
| `brspawn.back.use` | Revenir à l'endroit précédent. | opérateurs |
| `brspawn.teleport.instant` | Ni attente ni délai entre deux téléportations. | opérateurs |
| `brspawn.spawn.set` | Placer le spawn. | opérateurs |
| `brspawn.warp.set` | Créer et supprimer des warps. | opérateurs |
| `brspawn.admin.reload` | Relire la configuration. | opérateurs |
| `brspawn.admin.permissions` | Consulter les droits d'un joueur. | opérateurs |
| `brspawn.homes.<groupe>` | Nombre de résidences du groupe, fixé dans `homes.limits` | personne |

Pour retirer un droit donné à tous, refusez sa permission au groupe, par exemple avec LuckPerms :
`/lp group default permission set brspawn.spawn.use false`.

## Configuration

- `config.yml` : les réglages. Une valeur illisible est signalée dans la console, et celle d'origine est utilisée.
- `messages.yml` : tous les textes, au format MiniMessage. Un texte vidé n'est plus envoyé.
- `brspawn.db` : les données, en SQLite. Copiez ce fichier serveur arrêté pour le sauvegarder.

Rien ne quitte votre serveur, et aucune adresse IP n'est enregistrée.

## ItemsAdder

Facultatif : sans lui, le plugin fonctionne normalement. S'il est installé, il est reconnu au démarrage.

- **Warps** : un objet du pack tenu pendant `/setwarp` devient l'icône du warp.
- **Icônes des menus** : la section `icons` de `config.yml` accepte `pack:objet`.
- **Images de police** : `<image:pack:nom>` dans `messages.yml`. `<image:pack:nom:-16>` la décale, pour habiller le fond d'un menu.

Un objet s'écrit `pack:objet`, comme dans ItemsAdder. Après `/iareload`, la configuration est relue toute seule.

Écrit pour l'API d'ItemsAdder 4.0.17.

## Licence

Gratuit, sans revente ni republication : voir [LICENCE](LICENCE).

DeuxBr · deuxbr.fr
