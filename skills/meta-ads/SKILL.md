---
name: meta-ads
description: 'Le playbook Meta Ads (Facebook, Instagram) : structure, audiences et zone, âge, placements, créa comme ciblage, formulaire Meta ou page, signal CAPI, ce que Meta active seul. Déclencher dès qu''il est question de stratégie, structure, pose, audit ou optimisation Meta pour un client, après la méthode générale (methode-ads) et avant le playbook du client.'
---

# Meta Ads : le playbook

Se lit après la méthode générale (`methode-ads`), qui porte ce qui vaut sur toutes les régies
(mesure, allumage, budget, 14 jours, tests, visuels, choix de sécurité) et ce qui l'emporte
quand deux règles se croisent. **Meta change plus vite que les trois autres régies réunies :
avant tout arbitrage important, vérifier en ligne ce qui a bougé.**

Chaque règle porte sa marque : **prouvée en production**, **lue ailleurs** (doc Meta, Meta
Engineering, Jon Loomer, études d'agences) ou **choix de la maison**. Une section annonce la
sienne en tête ; une ligne qui en porte une autre le dit.

## La créa EST le ciblage

*Section lue ailleurs, sauf mention.*

Depuis Andromeda (le moteur déployé fin 2025), Meta lit le CONTENU de l'annonce pour prédire à
qui la montrer. GEM est le modèle central unique de la diffusion depuis le 13/10/2026.

- Un manque de diversité créative se paie en coût par mille sur le compte entier.
- Un concept s'épuise en **2 à 3 semaines** (contre 6 et plus en 2024). D'où les quatre visuels
  neufs par semaine de la méthode générale.
- **Des CONCEPTS réellement différents** (angle, émotion, format) : Meta groupe les variantes
  cosmétiques comme une seule annonce. Un visuel neuf peut être une variante de texte sur un
  concept validé.
- « 15 à 20 visuels actifs par ensemble » : lu ailleurs, jamais mesuré en production, ce n'est pas
  une cible.
- **Vidéo contre statique : pas d'écart** quand les deux ont du volume (prouvée en production).
- Le mix gagnant : statique simple, vidéo verticale courte, carrousel. Le filmé au téléphone bat
  le léché ; les Reels fatiguent environ 40 % plus vite que le fil.
- Fatigue, un repère et pas une règle de coupe : fréquence au-dessus de 3,5 sur 7 jours ET
  engagement en baisse de 25 % ET coût par résultat en hausse de 30 %.
- **Colonne « Diversité créative »** d'Ads Manager (estimée, en développement) : elle note chaque
  ensemble sur la ressemblance VISUELLE des images ; changer un titre ou un bouton ne la fait pas
  bouger. La lire avant d'ajouter des visuels.

## Structure

*Section lue ailleurs, sauf mention.*

- **Par défaut, chaque lancement pose deux ensembles qui se testent l'un contre l'autre** : une
  audience large (Advantage+) et une par centres d'intérêt, et dans chacun une annonce par visuel
  (choix de la maison). Le client peut n'en garder qu'un : il est prévenu qu'il ne
  saura pas lequel marche.
- **La créa dynamique ne se pose que sur demande du client** (une seule annonce, 10 visuels au
  plus, Meta place seul images et vidéos ; changer un visuel relance l'apprentissage de toute
  l'annonce). L'annonce classique permet de lire quel visuel gagne et d'ajouter les visuels de la
  semaine sans toucher au reste.
- **3 à 5 campagnes AU TOTAL par compte**, 1 à 3 ensembles par campagne. Une campagne par
  objectif réel et mandat budgétaire, pas une par hypothèse d'audience. La diversité se met dans
  les créas, pas dans les ensembles.
- **Apprentissage : environ 50 contacts par semaine et par ensemble.** Budget hebdomadaire d'un
  ensemble ≈ coût par contact visé × 50. Sous ce volume, le dire avec le budget proposé.
- Des ensembles qui se chevauchent sont dédupliqués dans l'enchère : zéro portée en plus. Un
  ensemble large et un ensemble d'intérêts côte à côte ne sont pas concernés (voir Audiences).
  Segmenter reste légitime pour des zones économiquement distinctes, des tests isolés, les
  catégories réglementées.
- Sous budget de campagne (CBO), le coût par contact d'un ensemble n'est pas fiable : **mesurer
  au niveau de la campagne**.
- **Un minimum de dépense d'ensemble se pose en pourcentage du budget de la campagne, jamais en
  euros** (choix de la maison) : il suit le budget quand celui-ci change, alors qu'un
  minimum en euros reste figé et finit par prendre tout le budget, ou presque rien. On en pose un
  sur l'ensemble que Meta laisse sans dépense quand on veut qu'il soit vraiment testé.
- Le rapport d'Advantage+ sur-attribue (environ 12 points face à l'incrémental mesuré).
- Format flexible : réservé aux ventes et aux applications ; refusé sur « site + formulaire ».

## Audiences, zone et âge

- **Large et intérêts se valent** (prouvée en production ; la littérature dit que le large gagne, ce
  n'est pas ce qu'on mesure). On lance les deux et on garde celui qui gagne. Les intérêts : trois
  à cinq, larges, tirés du métier du client et cherchés chez Meta, jamais inventés. Les textes
  sont les mêmes sur chaque annonce d'une campagne par défaut.
- **Dans l'ensemble par centres d'intérêt, l'audience Advantage+ se coupe** : sinon Meta ne lit les
  intérêts que comme une piste, et les deux ensembles visent les mêmes gens (prouvée en production).
- **Âge : 18 à 65 ans recommandé**, Meta trouve seul les bons âges. Sous l'audience Advantage+,
  l'âge n'est qu'une suggestion : **Meta refuse un âge maximum sous 65 ans ou un âge minimum
  au-dessus de 25 ans** (sous-code 1870189). Un âge ferme exige l'audience Advantage+ coupée.
  L'âge se propose, il ne se devine jamais. Le sexe ne se cible pas.
- Sur une cible jeune, regarder chaque semaine la part de dépense par âge : Meta chasse le
  contact facile (lu ailleurs).
- **Zone : « la ville seule, ou la ville et ses alentours ? »**, toujours demandé. La ville seule :
  ses codes postaux. Ses alentours : un rayon de 17 à 80 km (règle de Meta ; 20 km pour la ville
  et sa première couronne, 40 km pour l'agglomération), jamais deviné. En catégorie spéciale
  (logement, emploi, crédit) : 25 km au moins, sans code postal ni centres d'intérêt.
- Le type de lieu ne se touche pas : Meta a retiré « y vit » (refus 1870194). Une zone se resserre
  par exclusion de codes postaux.

## Placements

- **Jamais d'Audience Network** (méthode générale). Le vrai verrou est au niveau du COMPTE
  (Paramètres publicitaires, Contrôles des emplacements, les deux cases décochées) : à poser sur
  tout compte suivi. Sans plateformes déclarées, un ensemble créé par l'API prend l'Audience
  Network : les plateformes se nomment toujours (Facebook, Instagram, Messenger, Threads), sans
  lui. Avant de conclure qu'il ne diffuse pas, lire la dépense par plateforme.
- **Les places ne se choisissent plus à la main** pour les objectifs Prospects, Ventes,
  Interactions et Application (lu ailleurs, 12/10/2026) : on ne les fait pas choisir au client.
  Reste à régler : les exclusions par objectif au niveau du compte, et le visuel par placement,
  qui tient « story et carré, chacun à sa place ». Ce qui part s'éprouve en `validate_only`.
- **Jamais de médias ajoutés par Meta** (Related Media, Flex media) ni d'IA générative sur
  l'annonce (méthode générale).
- **Les retouches Advantage+ de l'annonce sont laissées à Meta par défaut**, réduites à celles qui
  ne changent ni le média ni le message (bouton, luminosité, commentaire mis en avant, résumé de
  la page) ; le playbook d'un client peut les couper (choix de la maison).
- Instagram Explore n'existe plus en v26.0 de l'API.

## Ce que Meta active seul, à refuser

*Faits lus ailleurs ; les refuser découle du choix de la maison : jamais Meta sur la création.*

- **Navigation produit**, allumée par défaut le 28/10/2026 sur les annonces existantes : elle
  détourne le clic avant le site et casse le trajet annonce, page, formulaire, CRM. À refuser dans
  l'avis d'Ads Manager, compte par compte (aucune API connue).
- **Tests d'IA générative** (page générée à la place du site) : à couper dans les paramètres
  publicitaires de chaque compte.
- **Vitrine de produits** : Meta peut l'accrocher seul à une créa depuis la v27 de l'API ; chaque créa posée précise qu'elle est coupée.
- **Conditions du libre-service au 30/10/2026** : Meta peut faire des tests sur la diffusion et les prix, lit les
  sites avec des robots, et l'annonceur répond des contenus générés par l'IA. À dire au client.

## Signal et optimisation

*Section lue ailleurs, sauf mention.*

- **Pixel et API de conversions ensemble, dédupliqués par `event_id`** : l'hybride capte 90 à 98 %
  des événements contre 60 à 80 % pour le pixel seul. Qualité de correspondance visée au-dessus de
  6 sur 10.
- **Optimiser sur un événement qui produit au moins 50 occurrences par semaine.** Un événement rare
  reste en apprentissage limité ; remonter d'un cran dans l'entonnoir tant que le volume ne suit
  pas.
- **Conversion Leads** : renvoyer les étapes du CRM (rendez-vous, qualifié) par l'API de
  conversions et optimiser sur l'étape aval. Prérequis : formulaire Meta, environ 50 contacts par
  semaine, étape atteinte par 1 à 40 % des contacts sous 28 jours, envoi au moins quotidien.
  Atteignable dès 10 à 15 k€ par mois en B2C.
- **Le lead qualifié SANS formulaire Meta** (en test, pas de doc Meta) : objectif Prospects, lieu
  Site web, « Maximiser le nombre de prospects qualifiés », deux événements dans l'ordre (Lead, puis
  l'étape CRM renvoyée). C'est la voie pour Typeform, Tally ou HubSpot.
- L'intégration native HubSpot envoie les étapes de cycle de vie à l'API de conversions
  (formulaires HubSpot seulement, à partir de la création de l'événement).
- **Ce qui relance l'apprentissage** : budget de ±20 % (règle de praticiens), stratégie d'enchère,
  audience, ajout de visuels, changement d'événement. Les visuels de la semaine s'ajoutent quand
  même (méthode générale).
- Meta bloque une heure au-delà de 4 changements de budget par heure sur un ensemble.

## Formulaire Meta ou page

*Section lue ailleurs, sauf mention.*

- **Formulaire Meta contre page : pas de verdict** (mesuré en production, les résultats se
  contredisent d'un client à l'autre). Le formulaire donne le plus de contacts au coût le plus bas,
  sans quitter Facebook ni Instagram, mais moins qualifiés ; la page gagne au coût par contact
  QUALIFIÉ quand elle convertit (au-dessus de 15 %, elle se justifie).
- **Un formulaire Meta qui trie** : une à trois questions à choix posées avant les coordonnées,
  jamais plus de cinq champs. Le type « avec relecture » (Higher Intent : la personne relit ses
  coordonnées avant l'envoi) donne moins de contacts, plus sérieux. **La vérification du téléphone
  par SMS** supprime les faux numéros et les robots, au prix d'un peu moins de contacts ; elle exige
  le téléphone dans les questions (choix de la maison).
- Sans site, le formulaire marche quand même : la page de confidentialité peut être fournie au nom
  de l'entreprise, et l'écran de fin renvoyer à sa page Facebook.
- **Champs cachés d'un formulaire Meta : `utm_source` et `utm_medium` seuls, jamais
  d'`utm_campaign`** (choix de la maison). Tout autre champ caché se demande avant.
- **Un ensemble « site + formulaire » exige le VRAI lien du site sur chaque annonce** (vu en
  production). Meta envoie une partie des clics vers le site, une autre vers le formulaire. Le lien de
  façade `http://fb.me/` ne vaut que pour un ensemble au formulaire SEUL ; posé sur un ensemble
  mixte, il envoie les clics sur Facebook. Avant la pose, lire la destination de l'ensemble ; après,
  relire le lien de chaque annonce chez Meta.
- Lu ailleurs : le formulaire gagne au coût par contact, la page au coût par opportunité qualifiée. Piège
  documenté : coût par contact affiché 8 £, coût réel par conversation qualifiée 80 à 120 £ (40 %
  des contacts ne se souviennent pas d'avoir rempli).
- Après l'allumage, le lead d'essai d'un formulaire Meta passe par l'outil de test de Meta
  (developers.facebook.com/tools/lead-ads-testing).
- Ordres de grandeur du coût par contact en 2026 : B2C froid 4 à 18 €, services locaux 8 à 35 €,
  B2B froid 25 à 75 €, prise de rendez-vous 60 à 150 €.

## Application à faire installer

- **Une campagne d'installations par magasin** (App Store ou Google Play), l'annonce montrée seulement sur
  les téléphones de ce magasin.
- Meta doit connaître l'application et en recevoir les installations (réglé par le développeur) ;
  sinon, une campagne de contacts en attendant.
- **Sur iPhone, Meta ne voit qu'une partie des installations, et en retard** (règles d'Apple) : le
  dire avec chaque chiffre.

## Les concurrents

- Dans la bibliothèque publicitaire de Meta, **ne garder que des annonceurs qui ont au moins 10
  annonces en diffusion et une annonce qui dure depuis 3 semaines** : sous ce seuil, ce n'est pas
  une preuve que ça marche (choix de la maison).

## Les erreurs qui coûtent le plus cher, dans l'ordre

*Section lue ailleurs, sauf mention.*

1. Multiplier les ensembles : le signal se fragmente, rien ne sort de l'apprentissage. Un
   ensemble large et un ensemble d'intérêts côte à côte ne comptent pas comme une erreur.
2. Un étage de retargeting à petit budget : non incrémental, redondant.
3. Toucher aux campagnes pendant l'apprentissage.
4. Optimiser le coût par contact là où le lead qualifié se lit, sans boucle CRM : Meta apprend à
   trouver des remplisseurs de formulaires.
5. Cinq créas recyclées pendant deux mois.
6. Le pixel seul, sans API de conversions.
7. Un événement d'optimisation trop rare pour le budget.
8. Le large sans surveiller la dépense par âge et par sexe.
9. Croire le rapport d'Advantage+ sur parole.
10. Une annonce d'un ensemble « site + formulaire » posée avec `http://fb.me/` comme lien (vu en
    production).
