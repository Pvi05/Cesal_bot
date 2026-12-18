# Cesal bot

Ce robot Discord vérifie en continu la présence de logements libres et prévient l'utilisateur par message privé Discord le cas échéant.

Dans cette version, le robot extrait du site de Césal la présence de logement toutes les 5 minutes. Il envoie alors un message à l'utilisateur uniquement si un logement est effectivement disponible. Autrement, il rappelle qu'il est en marche toutes les 6 heures.

Les résidences à surveiller et les utilisateurs à prévenir sont des paramètres modifiables.

**Si le bot vous a été utile, n'hésitez pas à star le repo 🙏😌**

## Usage

Ce robot nécessite les éléments suivants :

- Un compte Césal (attention, Césal retire les comptes non loueurs au bout de 3 mois)
- Une clé API Discord (obtenable en s'enregistrant sur Discord Dev)
- Un compte 2captcha (optionnel mais fortement recommandé)

Les clés correspondantes sont à entrer en tête du fichier de code.

Pensez également à indiquer le chemin jusqu'au fichier de cookies et la date de fin de reservation désirée.

**Pour reçevoir les messages privés du bot, vous devez avoir un serveur en commum avec lui**. Une fois cela fait, ajoutez dans le code votre ID discord à la liste des utilisateurs à notifier : [Comment obtenir mon Discord ID ?](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID#h_01HRSTXPS5H5D7JBY2QKKPVKNA)

Ce script a été construit pour tourner en continu, et fonctionnera au mieux sur une machine fixe connectée en permanence à Internet.

Le site de Césal présente un captcha qui ne peut pas être tout le temps contourné.  
La stratégie du robot ici utilise le service 2captcha pour résoudre le captcha les fois où cela est nécessaire. 2captcha est un service payant mais qui facture une fraction de centime d’euro pour 1 captcha. Notre robot conserve les cookies pour résoudre le captcha le moins de fois possible. Au total, le coût par mois d'utilisation du service ne devrait pas dépasser quelques centimes/mois (typiquement 1 ou 2 centimes).

Si vous ne souhaitez pas utiliser ce service, cela nécessitera une mise à jour manuelle des cookies à intervalle régulier (qui varie avec la fréquence de rafraîchissement).  
La procédure à suivre est la suivante :

1. Le robot vous annoncera que les cookies ne sont plus à jour
2. Connectez-vous à Césal sur Chrome avec votre appareil
3. Lancez le script `cookie_extraction2.py` sur le même appareil
4. Copiez-collez le texte imprimé en sortie derrière la commande `$cstring:` (sans espace après le :) dans la conversation Discord du bot

Pour certaines fréquences de rafraîchissement, cette procédure sera nécessaire jusqu'à plusieurs fois par semaine, il est donc **vivement recommandé d’utiliser 2captcha**.

**Dans le code de base, le robot regarde les disponibilités toutes les 5 minutes, et rappelle qu'il est en route toutes les 6 heures.**  
Ces deux valeurs peuvent être modifiées à la fin du code.

Vous trouverez également un fichier bash `cesal_bot.sh` si vous souhaitez lancer le bot au démarrage de votre appareil (avec un `plist` par exemple).

## Commandes Discord

- `$cstring` : Voir procédure ci-dessus
- `$logement` : Vérification à la demande de la disponibilité (en parallèle de la vérification continue)
- `$restart` : Normalement le robot redémarre tout seul en cas de problème. Si vous pensez néanmoins pour une raison ou une autre que le robot a arrêté de vérifier les logements, cette commande relancera la procédure si elle s’est effectivement arrêtée.
- `$setrez:` : Modifier la liste des résidences à suivre. Ex : `$setrez:4,6` pour suivre uniquement les résidences 4 et 6. **Modifiez cette valeur dans le code directement si vous souhaitez que ce changement soit permanent, autrement la valeur est reinitialisée à chaque redémarrage**.
- `$adduser:`, `$removeuser:`, `$listusers:` : Ajoute, retire et liste les utilisateurs qui recevront un message, en indiquant les id discord. **Modifiez cette valeur dans le code directement si vous souhaitez que ce changement soit permanent, autrement la valeur est reinitialisée à chaque redémarrage**.


  
