---
name: google-ads
description: 'Le playbook Google Ads : structure par budget mensuel, Search avant Performance Max et Demand Gen, mots-clés et négatifs, annonces Search, enchères, AI Max, mesure européenne (Consent Mode v2, conversions améliorées, import CRM). Déclencher dès qu''il est question de stratégie, structure, pose, audit ou optimisation Google Ads pour un client, après la méthode générale (methode-ads) et avant le playbook du client.'
---

# Google Ads : le playbook

Se lit après la méthode générale (`methode-ads`), qui porte ce qui vaut sur toutes les régies et
ce qui l'emporte quand deux règles se croisent. **Avant tout arbitrage important, vérifier en
ligne ce qui a changé** : échéances, bêtas sorties, seuils modifiés.

Chaque règle porte sa marque : **prouvée en production**, **lue ailleurs** (doc Google, étude Optmyzr
sur 503 comptes, praticiens) ou **choix de la maison**. Une section annonce la sienne en tête ; une
ligne qui en porte une autre le dit.

## Les choix de la maison sur Google

- **Jamais de Display ni de partenaires de recherche** : ils mangent le budget sans conversion
  (vu en production ; lu ailleurs : +33 à 50 % de coût par conversion pour les partenaires). En lisant
  un compte, regarder les réseaux de chaque campagne et signaler tout de suite un Display allumé.
- **Jamais de retargeting**, y compris un groupe « first-party » dans Demand Gen, et **aucune liste
  de clients** (Customer Match), ni pour cibler ni pour exclure (méthode générale).
- **Les notes de qualité Google ne se relisent pas** (niveau de qualité, expérience sur la page,
  taux de clic attendu) : un changement d'annonce ou de page se juge sur les demandes reçues.
- **Les cinq étapes de conscience en Search** : les mots-clés de problème (« fuite d'eau plafond »)
  parlent à l'étape 2 (l'étape 1 ne cherche pas), ceux de solution ou de marque aux étapes 3 à 5.

## La structure, par budget mensuel

*Section lue ailleurs, sauf mention.*

Le socle : **la marque et le reste en campagnes Search séparées, budgets séparés**. Objectifs et
enchères sont radicalement différents : c'est la seule séparation non négociable. Pour des leads, le
Search reste le canal principal ; Performance Max et Demand Gen sont des couches, jamais des
remplaçants.

- **Sous 5 k€ par mois** : la marque et 1 à 2 campagnes hors marque regroupées. **Ni Performance
  Max, ni Demand Gen** (choix de la maison). Le smart bidding a besoin d'environ 30
  conversions par mois PAR campagne pour converger : trop de campagnes, et aucune n'y arrive.
- **5 à 15 k€ par mois** : AI Max en expérience sur le hors-marque mûr ; **Performance Max
  seulement si l'import des conversions qualifiées tourne**, avec la marque exclue.
- **15 à 30 k€ par mois** : Demand Gen si de vraies vidéos existent ; tROAS avec des valeurs par
  étape du CRM ; test d'incrémentalité de Performance Max par les expériences.
- Ce qui est mort : les groupes à un seul mot-clé, la segmentation par type de correspondance, zone
  ou appareil, les annonces dynamiques (absorbées par AI Max, migration automatique en février
  2027), l'exact comme stratégie par défaut.
- **Performance Max coûte moins que le Search voisin, mais sa qualité est contestée par les
  clients** (le coût est mesuré en production, la qualité seulement déclarée).

## Mots-clés

*Section lue ailleurs.*

- **La requête large et le smart bidding ne marchent qu'à trois conditions réunies** : smart bidding
  actif, environ 30 conversions par mois par campagne, négatifs revus chaque semaine. Une condition
  manque, c'est l'hémorragie.
- La réponse est **hybride** : le large pour découvrir, l'exact pour les termes prouvés et chers.
- **Négatifs structurels dès le lancement**, pas après coup : emploi, salaire, gratuit, avis,
  définition, concurrents selon la stratégie. Les 2 à 3 premières semaines de large sont
  chaotiques par construction.
- **Les recommandations appliquées automatiquement se coupent dès la création du compte** : elles allument du
  large en douce.
- Ajouter en exact, dans le Search, tout terme de recherche de Performance Max qui convertit.

## Annonces Search

*Prouvée en production sur la note de l'annonce, pas sur les leads.*

- **Aucune épingle.** Une épingle bride les combinaisons et fait tomber la note de l'annonce. La
  ville et la preuve se placent dans le lot, pas en position fixe.
- **Les mots-clés du groupe, tels quels, dans les titres** : 5 titres au moins qui reprennent les
  mots-clés les plus affichés, plus un titre `{KeyWord:…}`. Jamais un mot-clé qui ne se lit pas en
  français, ni une ville sans son accent.
- **Les mots-clés aussi dans les descriptions** : 3 descriptions sur 4 en contiennent un.
- **15 titres et 4 descriptions, toujours 4** : une annonce à 2 ou 3 descriptions plafonne. Seulement
  des chiffres vérifiés.
- **Un titre `{LOCATION(City)}`** (« Plombier à {LOCATION(City)} ») en plus du titre
  `{KeyWord:…}`, seulement dans les groupes génériques : un groupe ciblé sur une ville touche
  aussi des gens qui cherchent depuis ailleurs.
- **Liens annexes et images posés au niveau de la campagne**, et vérifiés dans l'interface : ceux du
  compte ne s'affichent pas toujours.
- Une annonce réécrite pour Google part d'une proposition de valeur qui a gagné ailleurs, en titres
  courts, jamais recopiée d'une autre régie.
- **La note se lit dans l'interface Google Ads**, qui la recalcule tout de suite ; l'API reste
  « En calcul » pendant des heures.

## Enchères

*Section lue ailleurs.*

- Séquence : Maximiser les conversions sans cible, puis un coût par acquisition cible une fois 30
  conversions par mois atteintes, posé sur le coût RÉEL constaté, jamais rêvé (l'écart étrangle la
  diffusion). Sous environ 15 conversions par mois : CPC manuel ou Maximiser les clics encadré.
- **Une seule conversion principale** : le lead qualifié là où il se lit, sinon le lead ; les
  micro-conversions en observation. Des objectifs mal alignés envoient 30 à 50 % du budget vers du
  bruit.
- **Le tROAS n'a de sens qu'avec des valeurs différenciées** (lead, qualifié, rendez-vous) importées
  du CRM ; sans valeurs, rester en coût par acquisition.
- Attribution, comptage (une par clic pour des leads) et fenêtres IDENTIQUES entre actions, sinon
  les campagnes ne se comparent pas.

## Performance Max : les quatre conditions

*Section lue ailleurs.* Au-dessus de 5 k€ par mois, et seulement si ces quatre conditions sont
réunies :

1. **La marque exclue**, toujours : l'algorithme chasse les conversions les moins chères (la
   marque), le rendement affiché monte, l'incrémental baisse. 91 % des comptes ont un chevauchement
   Performance Max et Search, et quand un écart existe, le Search gagne environ 2 fois plus souvent.
2. **Les négatifs préventifs**, les mêmes listes que le Search.
3. **L'import des conversions qualifiées branché** : sans retour du CRM, du volume et une qualité
   médiocre.
4. **Le rapport par canal surveillé** : il dit où part la dépense (Search, Display, YouTube, Gmail,
   Maps).

Les groupes d'éléments ne se dupliquent pas par audience. Les signaux d'audience sont des
suggestions, pas du ciblage, et jamais une liste de clients.

## AI Max et Demand Gen

*Section lue ailleurs, sauf la prospection seule : choix de la maison.*

- **AI Max** : successeur de « large et smart bidding » sur un compte mûr (30 conversions par mois,
  mesure propre). À tester en expérience, jugée sur les conversions QUALIFIÉES sur un cycle complet.
  Poser les exclusions de marque et de zone AVANT de l'allumer, sinon l'extension d'URL envoie le
  trafic n'importe où.
- **Demand Gen** (YouTube, Discover, Gmail, Maps) : sans vidéos fortes, résultats faibles quels que
  soient les réglages ; seuil pratique, 10 à 15 k€ par mois de budget total. **Prospection seule** :
  aucun groupe de remarketing.

## La mesure, le chantier prioritaire en Europe

*Section lue ailleurs, sauf mention.*

- **Sur le site du client : Consent Mode v2 en Advanced** : sans lui, pas de conversions améliorées
  et le smart bidding tourne à l'aveugle. En France (fort taux de refus), les petits comptes passent
  sous le seuil de modélisation : argument de plus pour regrouper.
- **Conversions améliorées pour les leads** : l'e-mail haché remplace le GCLID comme clé, et récupère
  30 à 50 % de l'attribution perdue à cause des bandeaux de consentement.
- **Import CRM avec des valeurs par étape** : chaque étape du CRM est envoyée à Google en
  conversion hors ligne, avec sa valeur, puis on passe au tROAS.
- **Le coût par lead cache le coût par lead qualifié** (prouvée en production) : un écart invisible pour
  Google sans cet import.
- Depuis le 15 juin 2026, les envois hors ligne passent par la Data Manager API (bloqués dans la
  Google Ads API) : toute intégration neuve la vise.

## Les erreurs qui coûtent le plus cher, dans l'ordre

*Section lue ailleurs.*

1. Des micro-conversions en objectif principal (30 à 50 % du budget sur du bruit).
2. Une Performance Max sans la marque exclue ni l'import hors ligne.
3. Le large sans négatifs ni seuil de conversions.
4. Trop de campagnes pour le budget : aucune ne converge. 100 leads à 50 €, c'est 5 000 € au
   minimum, pas 1 000.
5. Les partenaires de recherche ou le Display laissés allumés.
6. Un coût par acquisition cible fantaisiste posé trop tôt.
7. Consent Mode v2 absent ou en Basic sur le site du client.
8. Des fenêtres d'attribution incohérentes entre actions.
