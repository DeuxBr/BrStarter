# BrChat

<p align="center"><img src="affiches/fr/1-banniere.png" alt="BrChat · banniere" width="800"></p>

<p align="center"><b><a href="https://github.com/DeuxBr/BrStarter/releases/download/v1.0.0/BrChat-1.0.0.jar">Télécharger BrChat 1.0.0</a></b> · <a href="https://www.spigotmc.org/resources/brchat.142023/">Spigot</a> · <a href="README.en.md">English</a> · <a href="../README.md">Tout le pack</a></p>

Un chat vivant : carte de joueur au survol, objet montré en main, canal d'équipe et filtre anti-spam.

Un chat où l'on survole un pseudo pour savoir à qui l'on parle, où l'on montre son épée, et où l'équipe a son propre canal.

- **Carte de joueur** : niveau, monde et ancienneté au survol du pseudo. Un clic prépare un message privé.
- **Objet en main** : `[item]` montre l'objet avec ses enchantements.
- **Canal d'équipe** : `/staff` pour un message, ou pour y rester.
- **Filtre** : répétitions, majuscules, liens et mots interdits, sans bloquer « concert » pour « con ».
- **Formats par groupe**, mentions sonores, messages privés, `/ignore` et annonces régulières.

<p align="center"><img src="affiches/fr/2-objet.png" alt="BrChat · objet" width="800"></p>

<p align="center"><img src="affiches/fr/3-equipe.png" alt="BrChat · equipe" width="800"></p>

<p align="center"><img src="affiches/fr/4-filtre.png" alt="BrChat · filtre" width="800"></p>

## Installation

1. Il faut un serveur Paper 1.21.4 ou plus récent, avec Java 21. Spigot et Folia ne sont pas pris en charge.
2. Copiez [`BrChat-1.0.0.jar`](https://github.com/DeuxBr/BrStarter/releases/download/v1.0.0/BrChat-1.0.0.jar) dans le dossier `plugins`, puis redémarrez.
3. Donnez à vos groupes la permission `brchat.format.<nom>` du format voulu.
4. Adaptez les annonces dans `config.yml`.

Essayé sur Paper 1.21.11 et 26.3.

## Commandes

| Commande | Effet |
| --- | --- |
| `/msg <player> <message>` | Écrit en privé |
| `/r <message>` | Répond au dernier message privé |
| `/ignore <player>` | Masque ou réaffiche un joueur |
| `/broadcast <message>` | Écrit à tout le serveur |
| `/chatclear` | Vide le chat des joueurs |
| `/chatlock` | Ferme ou rouvre le chat |
| `/staff [message]` | Écrit à l'équipe, ou y reste |
| `/brchat` | Affiche l'aide, limitée aux droits du joueur |
| `/brchat version` | Donne la version |
| `/brchat permissions [player]` | Montre les droits d'un joueur connecté |
| `/brchat reload` | Relit la configuration |

## Permissions

Le plus simple est de donner un groupe entier, avec LuckPerms ou un équivalent :

| Groupe | Contenu | Par défaut |
| --- | --- | --- |
| `brchat.player` | Tout ce qu'un joueur fait par défaut. | tous |
| `brchat.staff` | Les droits de l'équipe, sans la configuration. | opérateurs |
| `brchat.admin` | Tous les droits du plugin. | opérateurs |

Ou permission par permission :

| Permission | Effet | Par défaut |
| --- | --- | --- |
| `brchat.private.send` | Écrire en privé. | tous |
| `brchat.ignore.use` | Masquer les messages d'un joueur. | tous |
| `brchat.chat.item` | Montrer son objet avec [item]. | tous |
| `brchat.staff.use` | Lire et écrire dans le canal de l'équipe. | opérateurs |
| `brchat.chat.clear` | Vider le chat. | opérateurs |
| `brchat.chat.lock` | Fermer le chat, et y écrire encore quand il est fermé. | opérateurs |
| `brchat.filter.bypass` | Échapper au filtre. | opérateurs |
| `brchat.ignore.exempt` | Ses messages ne peuvent pas être ignorés. | opérateurs |
| `brchat.chat.color` | Couleurs et styles MiniMessage dans ses messages. | opérateurs |
| `brchat.announcement.send` | Écrire à tout le serveur. | opérateurs |
| `brchat.admin.reload` | Relire la configuration. | opérateurs |
| `brchat.admin.permissions` | Consulter les droits d'un joueur. | opérateurs |
| `brchat.format.<nom>` | Format de chat du groupe, défini dans `formats` | personne |

Pour retirer un droit donné à tous, refusez sa permission au groupe, par exemple avec LuckPerms :
`/lp group default permission set brchat.private.send false`.

## Configuration

- `config.yml` : les réglages. Une valeur illisible est signalée dans la console, et celle d'origine est utilisée.
- `messages.yml` : tous les textes, au format MiniMessage. Un texte vidé n'est plus envoyé.
- `brchat.db` : les données, en SQLite. Copiez ce fichier serveur arrêté pour le sauvegarder.

Rien ne quitte votre serveur, et aucune adresse IP n'est enregistrée.

## ItemsAdder

Facultatif : sans lui, le plugin fonctionne normalement. S'il est installé, il est reconnu au démarrage.

- **Émojis** : les images que le joueur a le droit d'écrire, comme `:coeur:`, s'affichent dans le chat et les messages privés.
- **Grades** : `<image:pack:nom>` dans un format de `config.yml` affiche un badge devant le pseudo. La balise marche aussi dans `messages.yml`, les raccourcis et les annonces.
- **Objet en main** : `[item]` montre l'objet du pack avec son nom.

Un objet s'écrit `pack:objet`, comme dans ItemsAdder. Après `/iareload`, la configuration est relue toute seule.

Écrit pour l'API d'ItemsAdder 4.0.17.

## Licence

Gratuit, sans revente ni republication : voir [LICENCE](LICENCE).

DeuxBr · deuxbr.fr
