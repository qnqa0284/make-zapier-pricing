# Make vs Zapier avis : lequel choisir ? Prix réels (dès 9 $/mois), pièges de facturation, fiabilité, IA et migration

Make coûte moins cher dès qu'un workflow compte plusieurs étapes ou un vrai volume : le plan Core affiche 10 000 crédits pour environ 9 $/mois en facturation annuelle, quand Zapier demande 19,99 $/mois (annuel) pour 750 tâches. Zapier garde l'avantage sur la simplicité : brancher deux ou trois applications prend cinq minutes, et personne ne fait plus simple. Dans les deux cas, l'unité de facturation change tout, puisque Make compte chaque étape d'un scénario, déclencheur compris, alors que Zapier ne facture que les actions qui réussissent. Ce comparatif passe au crible les prix réels, les pièges de facturation, le comportement en cas de panne, l'IA et la migration, pour que vous puissiez trancher rapidement.

## En deux mots : pour qui, à quel prix

> La plupart des lecteurs qui hésitent entre les deux ont des workflows à plusieurs étapes : pour eux, le plan **Core de Make (≈ 9 $/mois en annuel, 10 000 crédits, scénarios illimités)** offre le meilleur rapport capacité/prix des deux plateformes. Le forfait gratuit de Make, avec 1 000 crédits par mois et sans limite de durée, suffit pour juger sur pièces.
>
> 👉 [Créer un compte Make gratuit (1 000 crédits par mois)](https://www.make.com/en/register?pc=mation)

## Les tarifs de Make, plan par plan

Make propose cinq offres, du gratuit à l'Enterprise sur devis. Prix en dollars américains, en facturation annuelle :

| Plan Make | Prix (annuel) | Ce qui est inclus | Pour qui | Lien |
| --- | --- | --- | --- | --- |
| Free | 0 $ | 1 000 crédits/mois, 2 scénarios actifs, builder visuel complet, exécution toutes les 15 min | Tester sans engagement | [Commencer gratuitement](https://www.make.com/en/register?pc=mation) |
| Core | ≈ 9 $/mois | 10 000 crédits, scénarios illimités, crédits non expirants, intervalle d'1 min | Freelances, usage solo | [Voir le plan Core](https://make.com/pricing?pc=mation) |
| Pro | ≈ 16 $/mois | 10 000 crédits de base, exécution prioritaire, jusqu'à 8 M crédits disponibles | Volumes élevés | [Voir le plan Pro](https://make.com/pricing?pc=mation) |
| Teams | ≈ 29 $/mois | Rôles d'équipe, templates partagés, verrouillage de scénario | Petites équipes | [Voir le plan Teams](https://make.com/pricing?pc=mation) |
| Enterprise | Sur devis | AWS isolé, ISO 27001, SLA 99,5 %, support 24/7, SSO | Grandes organisations | [Demander un devis](https://make.com/pricing?pc=mation) |

Deux précisions sur ce tableau. Le prix du plan Core (environ 9 $ par mois pour 10 000 crédits) est confirmé par la page tarifaire de Make. Pour Pro et Teams, les montants les plus couramment observés tournent autour de 16 $ et 29 $/mois ; Make ajustant ses paliers régulièrement, un détour par la page des tarifs s'impose avant de s'abonner.

Pour situer, les équivalents côté Zapier :

| Zapier | Prix | Inclus |
| --- | --- | --- |
| Gratuit | 0 $ | 100 tâches/mois, 5 Zaps, 2 étapes maximum, polling toutes les 15 min |
| Professional | ≈ 20 $/mois en annuel (plutôt 30 $ en mensuel d'après les relevés) | 750 tâches, Zaps multi-étapes, Paths (si/alors), polling toutes les 2 min |
| Team | ≈ 69 $/mois (≈ 103,50 $ en mensuel) | 2 000 tâches, 25 utilisateurs, espaces partagés, polling toutes les minutes |
| Enterprise | Sur devis | Administration avancée, support dédié |

## Crédits contre tâches : deux compteurs qui ne se comparent pas

Comparer 10 000 crédits et 750 tâches revient à comparer des litres et des miles. Ce que chaque plateforme compte diffère, et c'est là que se cachent les surprises.

Chez Make, chaque module qui s'exécute consomme un crédit, y compris le déclencheur, y compris les modules situés derrière un filtre qui ne laisse rien passer. Make le dit lui-même : un module consomme en général un crédit, mais ceux qui traitent plusieurs paquets de données ou de l'IA peuvent en consommer davantage. Concrètement, les modules IA coûtent entre 1,1 et 2,5 crédits selon le modèle, et Make Code facture 2 crédits par seconde.

Chez Zapier, une tâche correspond à une étape d'action qui réussit. Le déclencheur ne compte pas, et depuis avril 2024, les filtres, les Paths et les formatters non plus.

Un chiffre utile pour convertir : sur le même workflow de capture de leads à trois actions, exécuté 100 fois de chaque côté, chaque lead traité a consommé environ 3,89 crédits Make contre 2,85 tâches Zapier. Un lead « coûte » donc plus d'unités chez Make ; tout se joue sur le prix et le volume des quotas.

## Combien vous coûtera vraiment votre automatisation

Prenons un cas d'école : un routage de leads en cinq étapes (déclencheur, filtre, ligne dans Google Sheets, mail Gmail, message Slack), exécuté 2 000 fois par mois.

- Sur Make : 10 000 crédits, déclencheur inclus. Cela tombe pile sur le quota du plan Core, à environ 9 $ par mois.
- Sur Zapier : 8 000 tâches (quatre actions, le déclencheur étant gratuit), très au-delà des 750 du plan Professional. Une fois le palier ajusté, la note tourne autour de 60 à 80 $ par mois, parfois davantage.

Au même volume, l'écart de prix va donc de 7 à 9. Ce ratio brut est toutefois trompeur dans les deux sens. Un utilisateur resté deux ans sur Zapier puis plus d'un an et demi sur Make estime que, sur ses propres workflows, Make revient 3 à 5 fois moins cher en pratique, précisément parce que chaque étape d'un scénario Make consomme une opération, déclencheur compris. La réalité se situe entre les deux, et dépend surtout du nombre d'étapes de vos workflows.

### Le piège du polling à vide

Côté Make, le coût caché le plus lourd concerne le polling (l'interrogation périodique d'une source). Un déclencheur en polling consomme un crédit à chaque vérification, même sans nouvelle donnée. Un scénario qui interroge une source toutes les minutes peut théoriquement brûler 43 200 crédits par mois sans exécuter la moindre action, soit plus de quatre fois le plan Core. La parade est simple : utilisez des webhooks, qui ne consomment rien tant que rien n'arrive.

Côté Zapier, le polling à vide est réellement gratuit. La page tarifaire l'écrit noir sur blanc (« Zapier never charges you a task to check for new data »), et un test de 48 heures sur un flux RSS n'a enregistré aucun mouvement de compteur : 594 tâches sur 1 000 avant et après, zéro exécution dans l'historique.

### Dépassements de quota et stabilité des prix

En cas de dépassement, Make facture des crédits supplémentaires à 25 % au-dessus du tarif du plan depuis le 6 novembre 2025. Zapier bascule sur une facturation à la tâche entre 0,04 et 0,09 $, et coupe les Zaps au-delà d'un plafond à trois fois le quota. Un mot sur la stabilité : en janvier 2024, Zapier a modifié ses paliers sans prévenir, et un utilisateur de longue date a vu sa facture passer de 29 à 89 dollars pour 3 200 tâches, à usage identique. Chez Make, aucun mouvement de ce genre à signaler à ce jour.

Si votre usage ressemble au cas d'école ci-dessus, le calcul se fait vite :

👉 [Voir les tarifs actuels de Make et estimer vos crédits](https://make.com/pricing?pc=mation)

## Quand ça casse : le test de panne qui résume tout

Zapier affiche 99,9 % de disponibilité, et en production les pannes restent rares. Le plus instructif est de regarder ce qui se passe le jour où la connexion à une application saute. Un test comparatif récent a volontairement déconnecté le compte Gmail d'un workflow de capture de leads (webhook, filtre, Google Sheets, Gmail, Slack) ; les deux plateformes ont réagi de façon très différente.

**Chez Make**, le scénario échoue dès l'initialisation, avant que le moindre module ne s'exécute (erreur de blueprint, compte introuvable) : zéro crédit facturé. Make désactive le scénario automatiquement et envoie un mail au propriétaire, qui précise que le scénario restera arrêté jusqu'à correction. Le lead reçu pendant la panne patiente dans la file, sans être perdu. La réparation demande deux gestes : créer une nouvelle connexion Gmail, réactiver le scénario. Le lead en attente part alors tout seul, de bout en bout, et les trois destinations confirment la livraison.

**Chez Zapier**, le Zap casse en plein milieu, à l'étape Gmail. La ligne Google Sheets est écrite, le message Slack part, le mail manque. Comptez quand même deux tâches facturées pour cette exécution (les deux actions réussies ; l'étape en échec n'est pas facturée). Le Zap reste activé, sans bandeau d'erreur dans l'interface. La réparation réclame trois manipulations obligatoires : reconnecter Gmail, réattribuer la nouvelle connexion à l'étape Gmail dans l'éditeur, puis relancer manuellement l'exécution. Deuxième piège : la reconnexion ne se propage pas toute seule (la nouvelle connexion affiche « Zaps : 0 »), et si vous relancez avant d'avoir réattribué, l'erreur se reproduit à l'identique, avec une deuxième ligne écrite dans le tableau et un deuxième message Slack.

Un dernier piège Make à connaître : le bouton « Active » ne prouve pas que le scénario tourne. Dans le même test, un scénario programmé toutes les 15 minutes est resté « Active » pendant 48 heures ; l'historique n'a enregistré qu'une seule exécution, la vérification de l'activation, là où une centaine étaient attendues. Contrôlez un scénario programmé par son historique d'exécution et sa consommation de crédits, jamais par l'interrupteur.

Côté construction, deux détails relevés au cours du même banc d'essai. Chez Make, le module Search Rows ne renvoie pas de numéro de ligne exploitable, et Update a Row échoue avec une erreur de type BundleValidationError tant que vous n'avez pas ajouté une colonne d'identifiant ; le filtre « equals empty » est capricieux, avec 0 à 1 résultat renvoyé sur 100 lignes au statut vide. Chez Zapier, le Looping nourri directement avec des line items ne boucle qu'une fois, la colonne entière recollée en une chaîne ; il faut passer par Looping From Numbers associé à Get Row by ID.

## IA : incluse chez Make, facturée à part chez Zapier

Chez Make, l'IA fait partie de l'abonnement. Tous les plans payants incluent les AI Agents (version next-gen de février 2026 : natifs sur le canvas, panneau de raisonnement, accès à plus de 3 000 outils) et Make Grid, qui cartographie en temps réel vos automatisations, leurs dépendances et vos agents. S'y ajoutent plus de 400 modules IA (OpenAI GPT-4.1, Anthropic Claude, Google Gemini 3.1 Pro, Perplexity, DeepSeek), un contrôle fin des prompts et des paramètres de modèle, un serveur MCP hébergé dans le cloud et Maia, l'assistant qui construit des scénarios en langage naturel directement dans le Scenario Builder.

Chez Zapier, les fonctions agentiques existent et fonctionnent, mais se paient en supplément au-delà d'un premier palier : Zapier Agents offre 400 activités par mois en gratuit, 1 500 en Pro à 33 $/mois, et les Chatbots gratuits sont limités à deux. Repères de calendrier : Agents en version stable depuis mai 2025, Copilot depuis septembre 2025, et un serveur MCP lancé en décembre 2025 qui permet à Claude ou ChatGPT de piloter plus de 30 000 actions Zapier.

Les deux plateformes s'appuient sur les mêmes grands modèles, OpenAI, Claude et Gemini. La différence tient au contrôle : granularité maximale chez Make, approche guidée chez Zapier, avec un surcoût à prévoir chez ce dernier si vos agents dépassent le palier gratuit.

## Intégrations et prise en main : à chacun son avantage

En largeur de catalogue, Zapier reste devant : 8 000 à 9 000 applications, dont les poids lourds d'entreprise (SAP, NetSuite, Workday, ServiceNow, certains réservés aux plans Team et au-delà). Make en liste environ 3 000, mais creuse la profondeur par application : 84 actions disponibles pour Xero contre 25 chez Zapier, par exemple. Et son module HTTP universel permet de brancher n'importe quelle API REST en une quarantaine de minutes, ce qui comble une bonne partie des absences.

L'éditeur Make est un canvas visuel où l'on voit les données circuler : routers, iterators, aggregators, gestionnaires d'erreur, branches parallèles, sans limite de nombre d'étapes. Zapier reste sur un formulaire linéaire, avec les Paths (si/alors) réservés au plan Professional et un plafond de 100 étapes par Zap.

La courbe d'apprentissage raconte la même histoire. Comptez une quinzaine de minutes pour votre première automatisation sur Zapier, plutôt 45 sur Make, avec les cours interactifs de Make Academy pour vous guider. Trois mois plus tard, la donne s'inverse : sur le canvas de Make, branches conditionnelles multiples, boucles avec agrégateurs et appels HTTP chaînés avec gestion de retry passent sans contorsion, là où Zapier plafonne.

Du côté des avis, G2 donne 4,6/5 à Make contre 4,5/5 à Zapier. Un comparatif indépendant en français attribue la facilité d'usage à Zapier (4,7 contre 3,8), le prix à Make (4,0 contre 2,4) et le support à Make (4,0 contre 3,6) : le support Make répond en 12 à 24 heures par mail, s'appuie sur plus de 500 articles et une communauté de 45 000 membres avec des réponses officielles, quand le plan gratuit de Zapier se contente d'un mail sous 24 à 48 heures. Le chat en direct reste réservé aux plans équipes chez les deux. Signaux à garder en tête également : des utilisateurs Make rapportent des blocages traînants sur des comptes piratés, ou un quota parti en deux jours sans aide concrète.

Côté sécurité, les deux affichent SOC 2 Type II et conformité RGPD. Zapier ajoute ISO 27001, une DPA et du chiffrement TLS ; Make conserve le SOC 3 et réserve ISO 27001 et l'AWS isolé à l'offre Enterprise.

## Migrer de Zapier vers Make : ce que ça demande vraiment

Pas d'import automatique : il faut reconstruire chaque workflow à la main. La logique reste la même, seuls les mots changent. Les Zaps deviennent des scenarios, les steps des modules, les paths des routes. Comptez 15 à 30 minutes par workflow simple, une à deux heures pour un workflow à branches et conditions multiples.

Deux éléments adoucissent la facture en temps. Une fois reconstruit sur le canvas, un workflow est souvent plus lisible qu'avant, la logique se voit d'un coup d'œil. Et les 7 900 modèles préconstruits de Make couvrent beaucoup de cas courants, de quoi partir d'une base déjà faite.

Conseil d'ordre pratique : commencez par migrer vos deux ou trois Zaps les plus gourmands en tâches. C'est là que l'écart de prix se matérialise le plus vite, et c'est le meilleur exercice d'apprentissage.

👉 [Tester le Scenario Builder de Make gratuitement](https://www.make.com/en/register?pc=mation)

### Et n8n, la troisième option ?

Pour un profil technique, n8n mérite un détour. Open source et auto-hébergeable, sa Community Edition offre des exécutions illimitées pour le coût d'un VPS, entre 20 et 150 $ par mois. Le catalogue natif compte plus de 400 intégrations, plus petit qu'ailleurs, mais les modules HTTP et webhook couvrent la plupart des besoins. En échange, vous gérez l'infrastructure vous-même.

## Verdict : qui doit prendre quoi

Prenez **Make** si vos workflows dépassent trois étapes, si votre volume grimpe, si vous voulez brancher des API personnalisées ou des modèles IA sans surcoût, et si l'éditeur visuel ne vous intimide pas. Le plan Core à environ 9 $/mois couvre la majorité des usages solo et freelance ; les équipes monteront au Pro pour l'exécution prioritaire, au Teams pour les rôles et le verrouillage des scénarios.

Restez sur **Zapier** si vous voulez connecter deux ou trois applications en cinq minutes sans y penser, si vos workflows restent linéaires (déclencheur, deux ou trois actions, terminé), si votre application de niche figure parmi les 8 000 intégrations et n'existe pas chez Make, ou si votre volume est trop faible pour rentabiliser une migration.

Avant de cliquer sur un abonnement, trois vérifications qui évitent les déconvenues :

1. Préférez un déclencheur webhook à un polling rapide : c'est la condition pour que le beau calcul de prix tienne dans le temps.
2. Après l'activation d'un scénario programmé, contrôlez l'historique d'exécution le lendemain ; le bouton Active ne prouve rien.
3. Comparez annuel et mensuel avant de payer : sur tous les plans des deux plateformes, la facturation annuelle fait baisser la note de plusieurs dollars par mois.

Le forfait gratuit de Make, avec ses 1 000 crédits mensuels et son builder complet, permet de reconstruire un vrai workflow et de comparer les compteurs chez vous, avant de payer quoi que ce soit.

👉 [Ouvrir un compte Make et démarrer avec 1 000 crédits par mois](https://www.make.com/en/register?pc=mation)
