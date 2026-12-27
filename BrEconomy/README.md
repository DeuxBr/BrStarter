# BrEconomy

<p align="center"><img src="affiches/fr/1-banniere.png" alt="BrEconomy · banniere" width="800"></p>

<p align="center"><b><a href="https://github.com/DeuxBr/BrStarter/releases/download/v1.0.0/BrEconomy-1.0.0.jar">Télécharger BrEconomy 1.0.0</a></b> · <a href="https://www.spigotmc.org/resources/breconomy.142026/">Spigot</a> · <a href="README.en.md">English</a> · <a href="../README.md">Tout le pack</a></p>

Une économie qui respire : les prix de rachat suivent les ventes des joueurs, puis remontent seuls.

Une ferme automatique ne ruine plus votre économie : plus un article se vend, moins la boutique le rachète cher, puis son cours remonte.

- **Cours vivants** : plancher, volume et temps de remontée se règlent en trois lignes. Vendre en une fois ou en dix rapporte autant.
- **Panier** : `/sell` ouvre un coffre, ce qu'on y dépose se vend à la fermeture. `/sell all` vide l'inventaire.
- **Boutique prête** : des articles déjà rangés et tarifés dans `shop.yml`, achat et vente à la souris.
- **Objets précieux gardés** : un objet renommé, enchanté ou usé ne part jamais dans un lot.
- **Vault** : si Vault est installé, les autres plugins utilisent ces comptes.

<p align="center"><img src="affiches/fr/2-boutique.png" alt="BrEconomy · boutique" width="800"></p>

<p align="center"><img src="affiches/fr/3-panier.png" alt="BrEconomy · panier" width="800"></p>

<p align="center"><img src="affiches/fr/4-marche.png" alt="BrEconomy · marche" width="800"></p>

## Installation

1. Il faut un serveur Paper 1.21.4 ou plus récent, avec Java 21. Spigot et Folia ne sont pas pris en charge.
2. Copiez [`BrEconomy-1.0.0.jar`](https://github.com/DeuxBr/BrStarter/releases/download/v1.0.0/BrEconomy-1.0.0.jar) dans le dossier `plugins`, puis redémarrez.
3. Choisissez le symbole de votre monnaie dans `config.yml`.
4. Relisez les prix de `shop.yml`, puis lancez `/breconomy reload`.

Essayé sur Paper 1.21.11 et 26.3.

## Commandes

| Commande | Effet |
| --- | --- |
| `/money [player]` | Affiche un solde |
| `/pay <player> <amount>` | Paie un joueur |
| `/baltop` | Classe les plus riches |
| `/shop` | Ouvre la boutique |
| `/eco <give\|take\|set> <player> <amount>` | Modifie un solde |
| `/sell` | Ouvre un panier, son contenu se vend à la fermeture |
| `/sell all` | Vend tout ce qui se vend dans votre inventaire |
| `/breconomy` | Affiche l'aide, limitée aux droits du joueur |
| `/breconomy version` | Donne la version |
| `/breconomy permissions [player]` | Montre les droits d'un joueur connecté |
| `/breconomy reload` | Relit la configuration |

## Permissions

Le plus simple est de donner un groupe entier, avec LuckPerms ou un équivalent :

| Groupe | Contenu | Par défaut |
| --- | --- | --- |
| `breconomy.player` | Tout ce qu'un joueur fait par défaut. | tous |
| `breconomy.admin` | Tous les droits du plugin. | opérateurs |

Ou permission par permission :

| Permission | Effet | Par défaut |
| --- | --- | --- |
| `breconomy.balance.read` | Consulter les soldes et le classement. | tous |
| `breconomy.payment.send` | Payer un joueur. | tous |
| `breconomy.shop.use` | Ouvrir la boutique. | tous |
| `breconomy.shop.sell` | Vendre avec /sell. | tous |
| `breconomy.balance.edit` | Donner, retirer ou fixer un solde. | opérateurs |
| `breconomy.admin.reload` | Relire la configuration. | opérateurs |
| `breconomy.admin.permissions` | Consulter les droits d'un joueur. | opérateurs |

Pour retirer un droit donné à tous, refusez sa permission au groupe, par exemple avec LuckPerms :
`/lp group default permission set breconomy.balance.read false`.

## Configuration

- `config.yml` : les réglages. Une valeur illisible est signalée dans la console, et celle d'origine est utilisée.
- `messages.yml` : tous les textes, au format MiniMessage. Un texte vidé n'est plus envoyé.
- `shop.yml` : la boutique. Un article revendu plus cher qu'il ne s'achète est retiré, pour éviter la triche.
- `breconomy.db` : les données, en SQLite. Copiez ce fichier serveur arrêté pour le sauvegarder.

Rien ne quitte votre serveur, et aucune adresse IP n'est enregistrée.

## ItemsAdder

Facultatif : sans lui, le plugin fonctionne normalement. S'il est installé, il est reconnu au démarrage.

- **Boutique** : `pack:rubis: { buy: 80, sell: 20 }` dans `shop.yml`. Achat, vente, `/sell` et cours vivants marchent comme pour un objet du jeu.
- **Objet retiré du pack** : l'article est masqué et signalé dans la console.
- **Icônes des menus** : la section `icons` de `config.yml` accepte `pack:objet`, catégories de `shop.yml` comprises.
- **Images de police** : `<image:pack:nom>` dans `messages.yml`. `<image:pack:nom:-16>` la décale, pour habiller le fond d'un menu.

Un objet s'écrit `pack:objet`, comme dans ItemsAdder. Après `/iareload`, la configuration est relue toute seule.

Écrit pour l'API d'ItemsAdder 4.0.17.

## Licence

Gratuit, sans revente ni republication : voir [LICENCE](LICENCE).

DeuxBr · deuxbr.fr
