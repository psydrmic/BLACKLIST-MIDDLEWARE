# BLACKLIST-MIDDLEWARE

Liste d'adresses IP de scanners et de robots malveillants, détectées automatiquement par un middleware Laravel puis publiées ici, mise à jour toutes les heures.

Les IP sont bannies **dès la première requête** vers un chemin piège (par exemple `/wp-login.php` ou `/.env` sur un site qui n'utilise pas WordPress). Aucun visiteur légitime n'a de raison de demander ces adresses.

## Fichiers

| Fichier | Contenu |
|---|---|
| `banned-ips.txt` | Une adresse IP par ligne (IPv4 ou IPv6), prête à être utilisée par un pare-feu |
| `banned-ips.csv` | Même liste avec la raison du bannissement et la date (`ip`, `reason`, `banned_at`) |

## Comment une IP arrive dans la liste

1. Un middleware Laravel, placé en tête de la pile globale, examine chaque requête, y compris celles qui mènent à une page 404.
2. Si le chemin demandé contient un motif piégé, le middleware :
   - enregistre la tentative (IP, chemin, user-agent, date) en base de données ;
   - ajoute l'IP à la table des IP bannies ;
   - répond `403` ;
   - bloque ensuite toutes les requêtes suivantes de cette IP.
3. Une commande planifiée (`php artisan blacklist:export`) exporte la table vers ce dépôt toutes les heures, et ne publie que s'il y a un changement.

### Motifs surveillés

```
wp-login, wp-admin, wp-content, wp-includes, xmlrpc.php,
.env, .git, phpmyadmin, phpinfo, cgi-bin, eval-stdin
```

Les adresses locales et celles de confiance du propriétaire sont exclues (liste blanche).

## Utiliser la liste

Télécharge le fichier brut :

```bash
curl -fsSL https://raw.githubusercontent.com/psydrmic/BLACKLIST-MIDDLEWARE/main/banned-ips.txt -o banned-ips.txt
```

**Vérifie toujours le contenu avant de l'appliquer** : ne garde que les lignes qui ressemblent à une adresse IP.

```bash
grep -E '^[0-9a-fA-F:.]+$' banned-ips.txt > ips-valides.txt
```

### Avec ipset et iptables (recommandé pour une longue liste)

```bash
sudo ipset create blacklist-mw hash:ip -exist
while read -r ip; do sudo ipset add blacklist-mw "$ip" -exist; done < ips-valides.txt
sudo iptables -I INPUT -m set --match-set blacklist-mw src -j DROP
```

Les adresses IPv6 demandent un second ensemble (`family inet6`) et `ip6tables`.

### Avec ufw

```bash
while read -r ip; do sudo ufw deny from "$ip"; done < ips-valides.txt
```

### Avec nginx

```bash
sed 's/^/deny /; s/$/;/' ips-valides.txt | sudo tee /etc/nginx/conf.d/blacklist.conf > /dev/null
sudo nginx -t && sudo systemctl reload nginx
```

Puis ajoute `include /etc/nginx/conf.d/blacklist.conf;` dans le bloc `server` ou `http`, si ce n'est pas déjà chargé automatiquement.

## Limites à connaître

- **Faux positifs possibles** : un visiteur légitime peut taper une mauvaise adresse par erreur. Un seul accès à un chemin piégé suffit à être listé.
- **IP dynamiques et partagées** : une adresse peut changer de propriétaire avec le temps (fournisseurs mobiles, VPN, hébergeurs). Une IP bannie aujourd'hui n'est pas forcément coupable dans six mois.
- **Ne remplace pas** un pare-feu, des mises à jour de sécurité ou une authentification solide. C'est une couche de protection supplémentaire.
- **Aucune garantie** : la liste est fournie telle quelle, sans garantie d'exactitude ni d'exhaustivité. Tu l'utilises à tes risques.

## Retrait d'une IP

Si ton adresse figure dans la liste par erreur, ouvre une [issue](../../issues) avec l'adresse concernée et la date approximative de l'incident. Elle sera examinée et retirée si elle n'a pas sa place ici.

## Dépôts liés

Cette liste fait partie d'un ensemble de listes d'IP bannies publiées sur le même compte, notamment les listes issues des journaux SSH et du plugin Joomla, ainsi qu'une compilation sans doublon de l'ensemble.

## Mises à jour

Le dépôt est mis à jour automatiquement par un serveur, toutes les heures. Les commits portent le message « Mise à jour : N IP bannies ».
