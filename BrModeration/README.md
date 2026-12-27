# BrModeration

<p align="center"><img src="affiches/fr/1-banniere.png" alt="BrModeration · banniere" width="800"></p>

<p align="center"><b><a href="https://github.com/DeuxBr/BrStarter/releases/download/v1.0.0/BrModeration-1.0.0.jar">Télécharger BrModeration 1.0.0</a></b> · <a href="https://www.spigotmc.org/resources/brmoderation.142024/">Spigot</a> · <a href="README.en.md">English</a> · <a href="../README.md">Tout le pack</a></p>

L'équipe garde la main : sanctions en un clic, récidive calculée, signalements et immobilisation.

Un modérateur choisit le motif, BrModeration choisit la durée : chaque récidive monte d'un cran, toute l'équipe sanctionne pareil.

- **Panneau** : `/punish` affiche les motifs et la sanction qui va tomber, récidive comprise.
- **Signalements** : `/report` prévient l'équipe, `/reports` les rassemble. Rejoindre, sanctionner ou clore se fait d'un clic.
- **Immobilisation** : `/freeze` retient un suspect le temps d'une vérification, et signale sa déconnexion.
- **Avertissements à paliers** : mute au troisième, bannissement au cinquième, à votre goût.
- **Dossier** : `/history` garde chaque sanction, qui l'a posée et qui l'a levée.

<p align="center"><img src="affiches/fr/2-panneau.png" alt="BrModeration · panneau" width="800"></p>

<p align="center"><img src="affiches/fr/3-signalements.png" alt="BrModeration · signalements" width="800"></p>

<p align="center"><img src="affiches/fr/4-immobilisation.png" alt="BrModeration · immobilisation" width="800"></p>

## Installation

1. Il faut un serveur Paper 1.21.4 ou plus récent, avec Java 21. Spigot et Folia ne sont pas pris en charge.
2. Copiez [`BrModeration-1.0.0.jar`](https://github.com/DeuxBr/BrStarter/releases/download/v1.0.0/BrModeration-1.0.0.jar) dans le dossier `plugins`, puis redémarrez.
3. Donnez `brmoderation.staff` à vos modérateurs.
4. Adaptez les motifs et les durées dans `reasons.yml`.

Essayé sur Paper 1.21.11 et 26.3.

## Commandes

| Commande | Effet |
| --- | --- |
| `/warn <player> [reason]` | Avertit un joueur |
| `/mute <player> [duration] [reason]` | Prive de parole |
| `/unmute <player>` | Rend la parole |
| `/kick <player> [reason]` | Expulse un joueur |
| `/ban <player> [duration] [reason]` | Bannit un joueur |
| `/unban <player>` | Lève un bannissement |
| `/history <player>` | Affiche son dossier |
| `/punish <player>` | Ouvre le panneau de sanctions |
| `/freeze <player>` | Immobilise un joueur, ou le libère |
| `/report <player> <reason>` | Signale un joueur à l'équipe |
| `/reports` | Ouvre les signalements en attente |
| `/brmoderation` | Affiche l'aide, limitée aux droits du joueur |
| `/brmoderation version` | Donne la version |
| `/brmoderation permissions [player]` | Montre les droits d'un joueur connecté |
| `/brmoderation reload` | Relit la configuration |

## Permissions

Le plus simple est de donner un groupe entier, avec LuckPerms ou un équivalent :

| Groupe | Contenu | Par défaut |
| --- | --- | --- |
| `brmoderation.player` | Tout ce qu'un joueur fait par défaut. | tous |
| `brmoderation.staff` | Les droits de l'équipe, sans la configuration. | opérateurs |
| `brmoderation.admin` | Tous les droits du plugin. | opérateurs |

Ou permission par permission :

| Permission | Effet | Par défaut |
| --- | --- | --- |
| `brmoderation.report.send` | Signaler un joueur. | tous |
| `brmoderation.report.read` | Lire et clore les signalements. | opérateurs |
| `brmoderation.panel.use` | Ouvrir le panneau de sanctions. | opérateurs |
| `brmoderation.freeze.use` | Immobiliser un joueur. | opérateurs |
| `brmoderation.warn.issue` | Avertir. | opérateurs |
| `brmoderation.mute.issue` | Priver de parole. | opérateurs |
| `brmoderation.mute.lift` | Rendre la parole. | opérateurs |
| `brmoderation.kick.issue` | Expulser. | opérateurs |
| `brmoderation.ban.issue` | Bannir pour une durée. | opérateurs |
| `brmoderation.history.read` | Lire le dossier d'un joueur. | opérateurs |
| `brmoderation.notice.read` | Voir passer les sanctions de l'équipe. | opérateurs |
| `brmoderation.target.exempt` | Ne peut être sanctionné que depuis la console. | opérateurs |
| `brmoderation.ban.permanent` | Bannir sans durée. | opérateurs |
| `brmoderation.ban.lift` | Lever un bannissement. | opérateurs |
| `brmoderation.admin.reload` | Relire la configuration. | opérateurs |
| `brmoderation.admin.permissions` | Consulter les droits d'un joueur. | opérateurs |

Pour retirer un droit donné à tous, refusez sa permission au groupe, par exemple avec LuckPerms :
`/lp group default permission set brmoderation.report.send false`.

## Configuration

- `config.yml` : les réglages. Une valeur illisible est signalée dans la console, et celle d'origine est utilisée.
- `messages.yml` : tous les textes, au format MiniMessage. Un texte vidé n'est plus envoyé.
- `reasons.yml` : les motifs du panneau `/punish`, leur icône et leurs durées successives.
- `brmoderation.db` : les données, en SQLite. Copiez ce fichier serveur arrêté pour le sauvegarder.

Rien ne quitte votre serveur, et aucune adresse IP n'est enregistrée.

## ItemsAdder

Facultatif : sans lui, le plugin fonctionne normalement. S'il est installé, il est reconnu au démarrage.

- **Motifs** : `icon: pack:objet` dans `reasons.yml`.
- **Icônes des menus** : la section `icons` de `config.yml` accepte `pack:objet`.
- **Images de police** : `<image:pack:nom>` dans `messages.yml`. `<image:pack:nom:-16>` la décale, pour habiller le fond d'un menu.

Un objet s'écrit `pack:objet`, comme dans ItemsAdder. Après `/iareload`, la configuration est relue toute seule.

Écrit pour l'API d'ItemsAdder 4.0.17.

## Licence

Gratuit, sans revente ni republication : voir [LICENCE](LICENCE).

DeuxBr · deuxbr.fr
