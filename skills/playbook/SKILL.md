---
name: playbook
description: 'La méthode pour construire un outil avec Claude (app Next.js / TypeScript, automatisation n8n, base Supabase ou Neon, intégration d''API) : cadrer, construire, vérifier, mettre en ligne, et la routine de fin de projet qui la réécrit. À ouvrir au début de tout nouvel outil ou de toute grosse fonction, et à chaque fin de projet qui a construit ou modifié un outil, pour proposer les leçons.'
---

# Playbook : construire un outil avec Claude

Base : les guides officiels d'Anthropic (Claude Code best practices, context engineering,
long-running harnesses), le guide Next.js pour agents IA et HumanLayer, réglés sur des leçons
payées en production. Superpowers et spec-kit sont écartés : trop de cérémonie.

Une ligne = une règle : deux ou trois lignes de texte au plus, sans date ni anecdote. L'anecdote
va dans un journal tenu à côté de ce fichier (`journal.md`, créé au premier changement), qui date
chaque changement. Une leçon nouvelle ajuste, remplace ou supprime une ligne ; elle ne s'empile pas.

## 1. Cadrer

- Lire d'abord tout ce que l'utilisateur a donné et l'état du dépôt (pile comprise) ; ne jamais lui
  demander ce qui se lit, ni lui proposer une option, une cause ou un constat non vérifié.
- Puis UNE salve de questions fermées (4 au plus), la recommandation en premier ; une option qui
  dépend des données se vérifie dans la source avant d'être proposée.
- Un levier de coût ou de vitesse, ou une séparation (mise en ligne, base, compte), se simule sur
  l'historique réel avant d'être proposé : ce qu'il isole vraiment, ce qu'il coûte.
- Un garde-fou qui refuse (doublon, rattachement) se rejoue sur les vraies données avant la fusion.
- Un réglage se pense élément par élément (son rythme, ses canaux, ses seuils), jamais « tout ou
  rien ».
- Petite chose (tient en une phrase) : pas de cadrage, on fait.
- Grosse fonction : après les réponses, une page (ce qu'on fait, ce qu'on ne fait pas, comment
  on vérifie), puis exécution d'un trait, sans « je le fais ? ».
- Écran : demander d'abord LA référence que l'utilisateur aime et en reprendre la grammaire ; une
  maquette validée est un contrat, reconstruite carte pour carte et mise en ligne telle quelle.
- Retirer un élément d'un écran (« je ne veux pas X ») : demander ce qui s'affiche à la place
  avant de coder.
- Une idée neuve se simule sur quelques vrais cas et se valide avant toute clé et tout code ;
  puis le premier vrai envoi part au plus tôt.
- Une simulation qui dépense compare ce que le devis annonçait à ce qui a été facturé.
- Une présentation se valide par son déroulé page par page, écrit pour qui ne connaît pas le
  sujet et fini sur une décision.
- Avant de construire, inventorier ce qui existe (code, intégration, maquette, autre dépôt) et tous
  les gestes faits à la main que l'outil remplace, pas seulement celui du brief.
- Le plus simple d'abord : ni table, ni dépendance, ni service tiers, ni refonte « au passage »
  sans le dire.
- Ce qui doit tourner seul ne dépend pas d'un ordinateur personnel, souvent éteint : une routine
  dans le cloud ; ce qui reste sur la machine locale attend le réseau au réveil.
- Une automatisation qui range ou jette à la place de quelqu'un ne touche que ce qu'il a déjà vu :
  le reste s'étiquette et attend.
- Ce qui part vers quelqu'un (message, document, plan) se déclenche par un bouton ; un changement
  d'étape ou un minuteur ne sert qu'à prévenir.
- Finir des lots n'est pas avancer : si ça n'aide ni à produire ni à vendre, le dire et
  proposer ce qui fait vraiment avancer.

## 2. Construire

- Travailler dans un worktree à part (une copie du dépôt sur sa propre branche) et y commiter,
  jamais dans le dossier de l'utilisateur ; un commit par sujet ; le worktree se retire dès la fusion.
- Une mise à jour ou un nettoyage de dépendances se fait dans un dossier qui a ses propres paquets,
  jamais dans des paquets partagés avec d'autres dossiers (un `node_modules` lié).
- Repartir de l'état réel : lire, puis retoucher au plus juste ; jamais réécrire en bloc un
  fichier ou un objet en ligne, ni relancer un script de création sur ce qui existe.
- Un objet en ligne qui a sa copie dans un dépôt se lit en ligne et se compare avant d'écrire :
  la version en ligne gagne.
- Écrire dans le style des fichiers voisins ; pas de formatage automatique ; surveiller
  l'ampleur du diff.
- Un fichier parti d'un voisin se relit en entier avant le commit : chaque nom, exemple ou
  commentaire de l'original se remplace ou se retire.
- Un seul chemin d'écriture par geste, un seul calcul par chiffre, une seule source de vérité ;
  les écrans sont des vues. Un montant calculé à partir d'un autre se recalcule à chaque geste qui
  change sa source.
- Un écran partagé qui apprend une langue la reçoit en objet simple jusqu'à chaque composant ; un
  test prouve que la langue d'origine ne bouge pas d'un caractère.
- Un tri par nom laisse toujours un reste : ce qui n'entre dans aucun groupe se montre avec son
  montant et se range à la main, jamais en silence ni deviné.
- Ne jamais coder une API ou un framework de mémoire : lire la version installée
  (`node_modules/next/dist/docs`, le SDK, la doc à jour).
- Aucune donnée inventée : ni faux chiffre, ni maquette à valeurs factices. Une donnée absente
  s'écrit « à brancher ».
- Script qui écrit : sauvegarde avant, essai à blanc par défaut qui n'écrit jamais chez un tiers.
- L'accord donné à un script recopie ce que l'essai a montré (date, limite), et le script refuse si
  ça a bougé.
- Un script se rejoue sans double effet, écrit au fil des lots, son garde-fou est codé dedans.
- Un geste ajouté à la création d'un compte prévoit dans le même lot le rattrapage des comptes déjà
  créés, sinon ils restent vides sans que rien ne le dise.
- Prévoir la reprise d'une opération coupée ; retrouver une ligne par une clé métier.
- Une requête qui enchaîne des appels à un tiers se borne sous son plafond ; ce que la borne n'a
  pas lu se rend « inconnu », jamais 0 ni « absent ».
- Une réponse trop longue se coupe entre deux éléments et dit ce qu'elle tait (combien, comment
  filtrer), jamais au milieu.
- Recherches et audits : des sous-agents en lecture seule ; seul l'agent principal écrit, et il
  revérifie les constats qui décident.
- Reprendre le lien de partage d'un autre outil, c'est d'abord lister toutes les pages qu'il ouvre
  déjà, et fermer celles qui ne servent pas au nouvel usage.
- Un connecteur ouvert à des utilisateurs pèse sa liste d'outils dès le départ : seul le courant
  s'affiche, le reste se joint à la demande. Pour tenir le plafond, on raccourcit les phrases,
  jamais le schéma : un champ sans forme décrite reçoit n'importe quoi.
- Prompt d'un outil : un test à passer, une liste fermée, des contre-exemples réels, jamais de
  « sauf si » ; une règle qui se lit dans les données se code après le modèle.
- Ce que le texte d'un outil promet à l'utilisateur (« le lien ne change pas ») se vérifie dans
  le code, cas limites compris.
- Des exemples donnés à un modèle n'emportent que ce qu'il doit reprendre : la marque ou le logo
  d'exemple se retire, ou se dit à remplacer.
- Un outil connu pour être cassé ne se retente pas sans avoir lu ses filtres par défaut ; ce que
  l'utilisateur a écarté ne se repropose pas.

## 3. Vérifier

- « Fait » = vu fonctionner : sur le rendu pour un écran (taille réelle et téléphone, depuis
  l'écran où il commence), dans les données pour un flux.
- Un outil de mesure (pixel, PostHog) n'est vu qu'une fois le bandeau accepté en production et
  l'événement lu dans l'outil ; le 200 renvoyé au navigateur ne suffit pas.
- Sur un écran, chaque variante se sert et chaque bouton se clique à la souris, pas seulement
  au clavier.
- Un lot de visuels passe une épreuve automatique au rendu, puis un relecteur qui n'a pas vu le
  travail ; une épreuve neuve se rejoue sur tout ce qui est déjà validé avant de fusionner.
- Une planche d'essai se remplit avec les textes de la marque montrée, jamais avec ceux d'un
  autre métier.
- L'épreuve des visuels relève : débord, bouton collé à un texte ou une carte, texte trop petit,
  mot seul, texte sur une photo, détouré coupé, logo caché.
- Un chantier ne se ferme qu'après avoir relu son titre en entier : tout ce qu'il annonce est fait.
- Un chiffre annoncé se mesure par la lecture même de l'écran, avec les vrais réglages, jamais par
  la seule fonction écrite.
- L'agent vérifie lui-même : jamais un geste de vérification renvoyé à l'utilisateur, ni une
  fausse confirmation envoyée à un vrai client.
- Un message d'outil (« succès », « applied », « timed out ») ne prouve rien : relire l'état
  réel et le comparer à la source.
- Vérifier en lecture seule, c'est lire le code de l'écran avant d'y cliquer : un éditeur qui
  enregistre au clic n'est pas une lecture.
- Vérifier par les effets (export, API, base), pas par les journaux : un flux qui échoue en
  silence ressemble à un flux qui n'a rien à faire.
- Deux copies de React dans les paquets donnent des centaines de faux rouges : vérifier d'où vient
  le `node_modules` avant de croire à une panne.
- Un temps se donne en médiane d'une dizaine de passages à chaud, jamais sur un seul essai.
- Une animation ou un film de page publique se mesure au format téléphone avant la mise en ligne :
  poids à l'ouverture et processeur au défilement, jamais à l'œil sur ordinateur.
- Tout écran signalé (vide, en erreur, introuvable) : d'abord le compte connecté, avant de
  soupçonner le code, surtout quand plusieurs espaces portent le même nom.
- Chercher la source avant de deviner (la phrase exacte dans le code, la vraie erreur dans les
  journaux) ; jamais deux corrections à l'aveugle, ni un rejeu avant d'avoir corrigé la cause.
- Une page qui marche en local mais pas en ligne se cherche d'abord dans ce que l'hébergeur a reçu
  (fichiers ignorés, chemin servi), avant de toucher au code.
- Le refus d'un service tiers s'explique en comparant l'envoi refusé aux envois acceptés, champ par
  champ ; une erreur 500 se sonde par l'écriture la plus simple.
- Après une panne, relire que le flux tourne encore et ce que les flux suivants ont fait pendant.
- Build lancé avant toute mise en ligne ; les tests se jugent sur leur nombre d'échecs ; un
  test se prouve rouge sur l'ancienne condition, pas sur l'ancien fichier.
- Un contrôle lancé en arrière-plan a toujours une durée limite et signale quand il l'atteint ;
  s'il n'affiche plus rien, il est bloqué, pas « en cours ».
- Un test qui passe seul mais casse avec les autres cache un défaut jusqu'à preuve du contraire.
- Un test qui fixe sa date de référence date toutes ses données à partir d'elle, jamais de
  l'heure réelle : sinon il casse un jour sans prévenir.
- Tester jusqu'au bout, en parcours complet tel que l'utilisateur le vit (lien d'e-mail ouvert dans
  un nouvel onglet, jusqu'au lead ou au document), aux conditions de la prod, puis nettoyer.
- Un formulaire à chemins se teste à l'écran chemin par chemin, chacun jusqu'à sa fin, coordonnées
  comprises : le rejeu de la logique ne voit pas ce que l'outil en ligne fait autrement.
- Une étape remplacée par des données fictives ou sautée par un mode essai n'est pas testée :
  chaque échange avec un service extérieur passe une fois en vrai.
- Un essai en vrai qui crée quelque chose se prévoit avec son retrait : vérifier d'abord que l'outil
  sait le supprimer sur chaque service touché, sinon ajouter ce geste.
- Un accès de démo ou de test vit sous sa propre adresse (prenom+demo@…), jamais sous celle du vrai
  compte : un écran d'autorisation peut le rebrancher sans bruit sur le vrai.
- Ce qui tourne à heure fixe naît avec son lancement à la main et avec une alerte dans la messagerie
  de l'équipe, qui part aussi quand rien n'a réussi depuis deux jours.
- Avant chaque fusion : une revue par des agents qui n'ont pas vu le raisonnement, chaque constat
  revérifié dans le code. Les corrections nées de cette revue sont relues elles aussi.
- Ce qui part en public se recoupe avec les données privées : un client se reconnaît sans son nom.
- Deux corrections ratées : repartir d'une discussion neuve avec un meilleur brief.
- Le rapport d'un agent (audit, fusion proposée) se relit dans la source, élément par élément,
  avant d'être proposé : un agent surestime ce qui se fusionne ou se supprime.
- Un tri, un filtre ou un rattachement se juge sur ce qu'il REND, relu ligne par ligne contre
  la source jusqu'à ce que le compte tombe juste, pas sur sa règle.
- Un outil qui lit des sites ou des pages inconnus se rejoue sur les mêmes vrais cas avec l'ancien
  code : ce que la correction change se sépare de ce qui était déjà là.
- Les chiffres d'un script jetable ne sont pas la référence d'un outil : ils se recomptent avec
  les règles de l'outil (fuseau horaire, filtres), et chaque écart s'explique.
- Un outil repris d'ailleurs (dépôt public, modèle) se recale sur une mesure réelle avant d'être
  livré : ses seuils sont ceux de son auteur.
- Écrire chez un tiers exige une correspondance exacte, une seconde preuve et l'accord de
  l'utilisateur dans la discussion qui écrit ; sinon on s'abstient et on le dit.

## 4. Mettre en ligne

- Une modification n'est en ligne qu'une fois publiée ou déployée : rejouer l'outil jusqu'à y voir
  le nouveau comportement, et ne demander à l'utilisateur de relancer qu'après.
- Un déploiement affiché « réussi » peut correspondre à un envoi ignoré par l'hébergeur : seul le
  déploiement de production compte.
- Une commande que l'utilisateur lance ne lui est donnée qu'une fois le code arrivé dans son
  dossier, et après avoir été lancée à blanc, telle quelle.
- Serveur MCP : un outil neuf, ou une valeur neuve au catalogue d'un outil, n'est accepté qu'une
  fois le serveur redéployé et la connexion rechargée.
- Une vérification de la branche principale « en attente » depuis plus de 2 minutes : regarder
  d'abord si le vérificateur auto-hébergé est allumé (`gh api repos/<dépôt>/actions/runners`).
- Ce qui tourne sur un serveur (tâche de fond, conteneur) se rejoue avant le déploiement dans la
  même image que lui (Node, ffmpeg, Docker), mémoire comprise : la machine locale cache les pannes.
- Déployer par git depuis un dossier propre aligné sur la prod ; une variable d'environnement
  ne compte qu'au déploiement suivant et, marquée sensible, se vérifie en production.
- Fusionner sans attendre l'accord seulement si la règle du dépôt le permet, si tout est vert et
  sans migration.
- Une migration se prépare jusqu'au bout, se donne en UNE commande, se relit en base avant de
  fusionner, et se pose aussi sur la base d'essai.
- Avant de fusionner, rattraper la branche principale (conflits réglés dans la branche), puis toute
  la suite de tests, ceux sur base jetable compris dès qu'une migration touche une table existante.
- Jamais une réponse toute prête qui affirme un geste fait (« C'est lancé ») : seule la relecture
  le prouve.
- Une colonne ne se supprime qu'après la mise en ligne du code qui ne s'en sert plus, et après
  avoir compté ce qu'elle porte ; dans une migration, les opérations longues passent avant
  celles qui bloquent une table.
- Avant d'ouvrir un dépôt à quelqu'un, vérifier ce qu'un envoi sur la branche principale déclenche
  (mise en ligne automatique) et le couper si besoin.
- Avant de supprimer une branche distante, vérifier qu'aucune PR ouverte ne s'appuie dessus :
  GitHub la ferme sans retour possible.
- Ce qui envoie, publie ou dépense chez un tiers naît en brouillon, écrit en toutes lettres : c'est
  le clic de l'utilisateur qui le fait partir.
- Un message préparé pour l'utilisateur se relit dans le fil avant l'envoi : il l'a peut-être déjà
  posté.
- Geste bloqué par un garde-fou : tout préparer, ouvrir l'écran où il se fait, donner le geste en
  une phrase (lien direct, libellé relu sur CET écran), puis relire le résultat.
- Un droit permanent se demande dans la discussion qui le pose ; une écriture en ligne sur
  plusieurs objets se demande en un seul accord qui les nomme tous.
- Ce qui touche la prod, même en lecture, passe par UN script que l'utilisateur lance ou autorise
  avant ; un ménage de données simule d'abord ; une migration s'essaie sur une base jetable.

## 5. Pièges d'intégration

- Vérifier le compte visé par un connecteur (celui de l'utilisateur ou un autre, préprod ou prod) et
  son droit d'écrire ; les accès confiés pour un compte ne servent qu'à ce compte.
- Un essai en production passe par un navigateur vierge, sans compte connecté, avec une adresse
  jetable dont on peut lire la boîte.
- Secrets jamais dans le chat ni dans un dépôt : l'utilisateur colle la clé lui-même dans l'écran ou
  le fichier ouvert pour lui, puis on vérifie la forme posée, jamais la valeur.
- Un secret resté à sa valeur d'exemple rend tout mort : le vérifier avant de déboguer.
- Une clé ou un jeton se prouve par un vrai usage, ou par une épreuve vue répondre autrement
  avec une valeur fausse ; jamais par une seule réponse, ni par les droits qu'il affiche.
- Webhook : répondre en moins de 3 s puis traiter, protégé par un secret, avec un filet de
  rattrapage périodique.
- Une app Meta n'a qu'une adresse de leads pour toutes ses pages : un déclencheur « Facebook Lead
  Ads » allumé ailleurs la prend sans prévenir ; si plus rien n'arrive, lire l'abonnement de l'app.
- API : fixer sa version dans chaque appel et garder une trace de chaque refus.
- API : relever la forme sur un appel brut avec ses propres accès, lire le détail plutôt que la
  liste, mesurer le coût réel d'un appel avant d'automatiser.
- API paginée : vérifier la page 2 et la dernière (un lien « page suivante » peut revenir même
  à la fin).
- Une réponse vide ou un zéro se recoupe avant d'y croire : autre source, valeur qui existe,
  période close, nouvel essai une minute après.
- Un zéro se recoupe aussi sur la forme réelle du signal : l'événement peut partir autrement que
  celui qu'on lit, ou arriver dans un autre champ.
- Avant d'écrire une valeur chez un tiers, lire le type du champ ; une valeur se prend sur les
  choix exacts, jamais en cherchant un mot dans un texte libre.
- App OAuth Google en mode Test : accès morts en 7 jours, la publier ; un droit sensible neuf
  demande une app à part, jamais l'app déjà validée.
- Connexion Google réservée à une organisation : un Gmail y est refusé, quel que soit son rôle ;
  à l'invitation, dire d'entrer par le lien reçu par mail.
- n8n : éditeur fermé avant une modification par API, publier après écriture ; toute chaîne qui
  tourne seule naît branchée sur un flux d'erreur vers la messagerie de l'équipe.
- Supabase : clé publique dans le navigateur, donc la RLS est la seule frontière ; toute
  adresse de retour neuve s'ajoute aux Redirect URLs avant la mise en ligne.
- Changer l'adresse d'un outil : les pages se redirigent, un connecteur MCP (OAuth, jeton) reste
  servi sur place ; un renvoi perd le jeton et débranche chaque utilisateur sans erreur visible.
- Un service à crédits ou à quota gratuit s'arrête en silence à zéro : recharge automatique ou
  alerte ; si la mise en ligne en dépend, sa consommation se mesure chaque mois.
- Une solution de secours se teste avec le quota à zéro : elle ne doit pas dépendre du même quota.
- Une donnée qui ne remonte pas : regarder d'abord à quel compte elle a été rattachée.
- Un geste fait à la main chez une régie (publier, allumer, rattacher) se relit par l'API avant
  d'enchaîner : l'écran peut dire « fait » quand l'API relit l'ancien état.
- Copier une créa Meta lue par l'API : retirer `standard_enhancements` (refusé depuis 2026) et,
  dans une vidéo, garder `image_hash` ou `image_url`, jamais les deux.
- Test A/B Meta ou Google : lire d'abord les tests en cours ; une campagne n'entre que dans un
  seul test actif, et toucher le budget fausse le test.
- Un test de page se fait dans la même campagne (Meta : un ensemble doublé, Google : une
  expérience), jamais par une campagne neuve qui demande un budget.
- Dans un test, une annonce de la variante est partagée avec l'originale : on la copie, on ne
  la réécrit pas.

## 6. Écrans

- Un écran sert une décision : ce qui est à faire en tête, un verdict clair, la donnée brute en
  preuve dessous. Un zéro se montre.
- Une vue d'avancement montre le système : chaque outil en carte, chaque flèche dit ce qui
  passe, et sur la carte Marche / Reste / Bloque avec qui s'en charge ; repliable.
- L'écran de travail tient sur une hauteur : une saisie terminée se replie en une ligne, et ce
  que l'utilisateur sait déjà (son propre argumentaire) se réduit à ce qui fait mouche.
- Les mots du métier, dans la langue de l'utilisateur ; ni identifiant ni champ technique (le
  technique va derrière « Avancé »).
- Anti-slop : échelle typo fermée, graisse 500 au plus, un seul accent de couleur, filets
  plutôt que cadres ; ni dégradé, ni émoji, ni faux compteur.
- Réutiliser les composants maison (jamais de menu déroulant natif) ; le geste principal
  toujours visible, les gestes secondaires peuvent passer au survol.
- Une valeur qui peut être fausse se corrige d'un clic. Un geste réversible se fait tout de
  suite avec « Annuler » ; un geste qui engage de l'argent se confirme.
- Une fonction n'existe que si on l'atteint en cliquant, qu'on peut la défaire, et que son
  effet tient après rechargement : un OK qui ne s'écrit nulle part n'est pas un geste.
- Logo ou illustration : jamais dessinés à la main par l'agent. Un générateur d'images propose,
  l'utilisateur choisit, l'agent reprend l'image en vecteurs sans rien inventer.
- Les goûts d'un projet (curseurs, italique, onglets) ne se généralisent pas sans demander.

## 7. Contexte et mémoire

- Le contexte est la ressource rare. Le CLAUDE.md global reste sous 200 lignes ; une ligne n'y
  reste que si, sans elle, Claude se trompe.
- Où va une leçon : vaut dans toute discussion → noyau du CLAUDE.md global ; méthode pour
  construire → ce playbook ; propre à un dépôt → son CLAUDE.md ; propre à un projet ou à un
  compte → sa mémoire.
- Erreur répétée deux fois → règle écrite ; consigne collée trois fois → skill ; règle qui doit
  tenir à coup sûr → contrôle automatique (hook).
- Contrôle tombé deux fois et toujours réparé par le même geste à la main → ce geste s'automatise.
- Pointer vers un fichier plutôt que recopier. Une vieille note se revérifie avant de s'y
  fier ; une note dépassée se supprime.
- Une règle neuve se cherche d'abord dans la mémoire, les skills et la doctrine ; si elle en
  contredit une, la question se pose tout de suite, jamais deux règles qui cohabitent.

## 8. Routine de fin de projet

Quand une discussion qui a construit ou modifié un outil se termine :

1. Relire la discussion : ce qui a coûté un détour, ce que l'utilisateur a dû redire, ce qui a
   marché du premier coup.
2. Proposer 0 à 3 leçons en questions fermées, chacune en avant / après sur une ligne
   existante de ce playbook ou du noyau : l'ajuster, la remplacer ou la supprimer. Une ligne
   neuve seulement si aucune ne couvre le sujet ; en retirer une si possible. D'abord
   chercher le contrôle automatique qui peut tenir la règle à sa place.
3. Sur le oui de l'utilisateur, et seulement sur son oui : changer la ligne et dater l'entrée dans le journal
   (avant, après, pourquoi, discussion d'origine).
4. Rien à retenir : le dire en une ligne (« Playbook : rien à changer »).

Une leçon propre à un projet ou à un dépôt ne vient pas ici : elle va dans sa mémoire ou dans
le CLAUDE.md du dépôt.
