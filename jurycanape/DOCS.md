# Le Jury du Canapé

Soirée Miss France entre amis : chacun note les Miss sur 20 depuis son téléphone, puis classe les
qualifiées et fait son podium. Classement, stats et « Flash info » en direct.

## Configuration

- **party_password** : le mot de passe à donner aux invités. Obligatoire : tant qu'il est vide, personne ne peut entrer.
- **participants** (facultatif, dans les options non utilisées) : les prénoms, séparés par des virgules ;
  vide, la liste prévue au départ est gardée. **Le premier a la régie** (annonce du Top,
  du Top 5 et du couronnement, photos des candidates, remise à zéro).

Changer le mot de passe déconnecte tout le monde.

## Accès

Port 3000, à exposer par le tunnel Cloudflare (nom d'hôte interne de l'add-on). Le site demande
le mot de passe, puis « Qui es-tu ? ».

Vue télé : `/#tele` (une fois connecté), à ouvrir sur la télé ou à caster.
