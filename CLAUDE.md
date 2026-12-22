# Daily Flow : consignes pour Claude Code

Établi le 24 septembre 2026, mis à jour le 20 octobre 2026 (démarrage hors connexion), les 21 et 22 octobre 2026 (mot de passe oublié ou changé, nettoyage de la base, textes de conflit vus en réel, charte de l'app, crochet de reprise de session), le 10 novembre 2026 (secrets et réglages de Claude Code) et les 24 novembre et 22 décembre 2026 (vérifications R8 de supabase-js ; le 22 décembre, trois défauts de déconnexion corrigés). Ce fichier est lu au début de chaque session. Il résume l'état réel de l'app et la méthode de travail de Christophe. En cas de doute sur le fonctionnement de Daily Flow, ce fichier et le code font foi. Les fiches du dossier docs décrivent la logique de Budget perso et les leçons tirées pour Daily Flow.

## Méthode de travail (obligatoire)

- Répondre en français, en tutoyant, en commençant par « Christophe ».
- Avant une analyse ou une modification importante : reformuler la demande en quelques puces et attendre la validation.
- Diagnostic d'abord, sur le code réel. Aucun code avant validation explicite.
- Travailler bloc par bloc : sauvegarde avant modification, contrôle de syntaxe et test après chaque bloc.
- Banc d'essai avec un serveur simulé qui vérifie réellement les versions. Un serveur qui accepte tout masque les défauts.
- Livrer par une demande de fusion (pull request), jamais par une fusion directe. Christophe relit et décide.
- Toute interface nouvelle : maquette validée avant le code. La charte graphique de l'app est figée. La charte de l'app (docs/charte-application.md, copie dans le Contexte du projet Claude) fixe son allure ; la charte des livrables (section 7.1) s'applique pour le reste, et tout nouveau couple de couleurs sous les seuils de contraste se soumet à Christophe avant emploi.
- Contrôle de contraste de tout nouveau texte sur fond coloré, dans les neuf ambiances (seuil 4,5 pour un texte courant, 3 pour un texte large, critère 1.4.3 de la WCAG, niveau AA).
- Aucun tiret cadratin : rechercher et éliminer les caractères U+2014, U+2013 et U+2212 avant livraison, y compris dans les commentaires.
- Tests réels guidés pas à pas sur les deux appareils de Christophe (PC et téléphone Android), avec vérification dans les journaux Supabase quand c'est possible.
- Ne jamais présenter comme vérifié ce qui ne l'a pas été. Signaler les limites.
- Dépôt modifié en dehors de la session : au début de chaque nouvelle demande de Christophe, lancer `git fetch origin main` et comparer avec la version sur laquelle la session travaille. Si main a avancé (par exemple un fichier déposé par Christophe sur GitHub), le dire avant toute autre chose, et proposer de mettre à jour la branche de travail avant de lire ou de modifier quoi que ce soit. Une session travaille sur la copie faite à son ouverture : sans cette vérification, elle lit des fichiers périmés.
- Crochet de reprise de session (voir « Déploiement ») : quand le crochet signale une alerte ou un échec de git fetch, Claude la relaie à Christophe en tête de sa première réponse, même si la demande porte sur autre chose. Son message ne s'affiche pas chez Christophe (constaté sur Budget et sur Daily Flow le 22 octobre 2026) : seul Claude le reçoit.

## Secrets et réglages de Claude Code (10 novembre 2026)

Contexte : selon l'étude d'Apiiro du 5 novembre 2026 (relayée par The Hacker News le 7 novembre), répondre « Oui, et ne plus demander » à une demande d'autorisation enregistre la commande telle quelle, mot de passe ou clé compris, dans `.claude/settings.local.json` ; un bogue signalé l'écrit parfois dans `.claude/settings.json`, qui est versionné ici. L'exclusion que Claude Code pose sur la machine ne vaut pas dans les sessions web : chaque session part d'un conteneur neuf (aucune exclusion globale constatée le 10 novembre 2026). Seul le `.gitignore` du dépôt protège. Contrôle du 9 novembre 2026 sur tout l'historique, toutes branches : aucun de ces fichiers n'a contenu de secret ; seules la clé publishable et l'ancienne clé anon (dans l'historique) y figurent, publiques par conception.

- Aucun secret dans une commande. Claude ne fait jamais passer dans une commande la clé secrète ou le mot de passe de la base Supabase, un jeton GitHub ou le mot de passe du compte Daily Flow. Si une tâche semble l'exiger, Claude s'arrête et propose une autre voie (requête lancée par Christophe dans l'éditeur SQL, connecteur Supabase sur accord explicite).
- Au clic. Si une demande d'autorisation porte malgré tout sur une commande qui contient une valeur sensible, Claude le dit à Christophe avant qu'il réponde : « Oui » pour cette fois seulement, jamais « Oui, et ne plus demander ».
- Avant chaque commit. Relire la liste des fichiers indexés (`git diff --cached --name-only`) ; jamais de `git add -A` sans cette relecture, jamais de `git add -f`. `.claude/settings.local.json`, `CLAUDE.local.md` et les fichiers `.env` sont exclus par `.gitignore`. `.claude/settings.json` ne contient que deux crochets (reprise de session, garde-fou des secrets) : s'il contient une section `permissions` ou toute autre valeur nouvelle, s'arrêter et prévenir Christophe avant de valider.
- Garde-fou automatique (10 novembre 2026) : `.claude/hooks/garde-secrets.sh`, en deux étages.
  - Crochet PreToolUse, lancé par `.claude/settings.json` avant chaque commande Bash : il bloque une commande qui contient une forme connue de secret ; il bloque les contournements (`git add -f`, `--no-verify`, `git commit -n`, et toute commande qui écrit `core.hooksPath` en toutes lettres, même pour le lire ; `git config --list` reste permis pour le lire) ; il prévoit le contenu d'un `git commit` ou d'un `git push` ; il active à chaque appel les contrôles Git de la copie (`core.hooksPath` = `.claude/git-hooks`, seul réglage qu'il modifie). Les commandes git sont reconnues dans la commande seule ; les secrets sont cherchés dans tout l'appel, description comprise (sans `jq`, tout l'appel est examiné : plus prudent, quelques blocages à tort possibles).
  - Contrôles Git (`.claude/git-hooks/pre-commit` et `pre-push`) : au moment exact du commit et de l'envoi, ils refusent un fichier exclu, un `.claude/settings.json` avec autre chose que `hooks`, ou une ligne ajoutée avec un secret ou un mot de passe écrit en dur, quelle que soit la façon dont le commit a été lancé (commande enchaînée, script, fichier écrit par l'outil d'écriture).
  - Il n'affiche jamais la valeur trouvée. Quand il bloque, Claude le dit à Christophe en tête de réponse et ne le contourne jamais ; un faux positif se tranche avec Christophe, et le garde-fou ne se modifie qu'avec son accord.
  - Vérifié en réel le 10 novembre 2026 : une commande contenant une fausse clé est bloquée avant exécution, sans qu'aucune demande d'autorisation s'affiche (le crochet agit avant elle). Au même test, un `git add X && git commit` enchaîné n'a pas été bloqué (la prévision ne voyait pas le fichier encore non suivi) : d'où les contrôles Git, ajoutés le jour même. Test réel n° 2 du même jour : commit enchaîné bloqué avant exécution ; commit lancé par un script refusé par le contrôle Git ; aucune demande d'autorisation affichée ; aucun crochet Git propre à l'environnement. Ce test a aussi montré que la courte description écrite pour chaque commande déclenchait à tort la prévision de commit (lectures bloquées tant qu'un fichier fautif restait indexé) : corrigé le jour même, les commandes git sont lues dans la commande seule. Banc du 10 novembre 2026 : 51 scénarios, dont des commits et des envois réels ; aucun faux positif sur le contenu réel des trois dépôts. Vu au banc seulement, par choix : le refus d'un envoi par le contrôle Git (pour ne jamais risquer une fausse clé dans un dépôt public).
  - Limites : formes de secret connues seulement (un mot de passe quelconque dans une commande lui échappe) ; dépôt de la session seulement ; s'il ne peut pas s'exécuter, il laisse passer : les règles ci-dessus restent obligatoires. Pour un envoi, il juge les commits que la copie ne sait pas déjà en ligne : dans une copie limitée à une branche, il peut bloquer par prudence des commits déjà envoyés ; faire alors `git fetch origin` de la branche, puis relancer (vu le 10 novembre 2026 sur outil-unique).
- Si un secret part quand même dans le dépôt (public) : le tenir pour compromis, même supprimé aussitôt, car l'historique, les copies et les clones le gardent. Dans l'ordre :
  1. révoquer et renouveler d'abord : mot de passe du compte par « Changer le mot de passe » dans l'app (voir « Mot de passe ») ; mot de passe de la base ou clé secrète régénérés depuis le tableau de bord Supabase, réglages du projet (chemin exact à vérifier à l'écran le moment venu) ; jeton GitHub révoqué dans GitHub (Settings, Developer settings, Personal access tokens) ;
  2. ensuite seulement, retirer la valeur du dépôt ; réécrire l'historique ne se fait qu'avec l'accord de Christophe et n'efface pas les copies déjà faites ;
  3. regarder dans les journaux de Supabase et le journal de sécurité du compte GitHub si la valeur a servi ;
  4. noter dans ce fichier ce qui s'est passé et ce qui a été fait.

## Réflexes de chantier (fiche du 24 septembre 2026)

Points de vigilance de la fiche « Daily Flow : reste à faire et points de vigilance » (document du projet Claude) qui ne figurent pas ailleurs dans ce fichier :
- V2, diagnostic : contrôler par son empreinte que le fichier lu est bien celui qui est publié, avant de s'y fier.
- V4, banc : un échec peut venir du banc lui-même (saisie simulée sans événement de frappe, scénario mal ordonné, comme le 21 octobre 2026) ; l'isoler avant de corriger l'app.
- V5, après le test réel : écrire noir sur blanc dans ce fichier ce qui est vérifié (banc ou réel, avec la date) et ce qui reste ouvert, et contrôler qu'aucun document plus ancien ne le contredit.
- V12, base : après chaque migration, relancer l'analyseur de sécurité de Supabase et relire les politiques et les droits réels.
- V14, déploiement en plusieurs étapes (compte, migration, fichier, connexion) : écrire l'ordre de bascule avant, le suivre pas à pas, et contrôler à l'écran les réglages que SQL ne montre pas (fermeture des inscriptions, modèles de courriel).
- V15, offre gratuite de Supabase : pas de protection contre les mots de passe divulgués ; le projet est mis en pause après une période sans activité suffisante (environ une semaine selon la fiche, seuil non chiffré par la documentation, non vérifié). Après une longue absence, le relancer depuis le tableau de bord, possible pendant un an.
- V18, dépôt par l'interface de GitHub : créer un dossier par « Create new file » en tapant docs/, toujours valider par « Commit changes », vérifier le nom exact du fichier (pas de « (2) »), puis faire contrôler le dépôt.
- V21, connecteur Supabase : rester devant l'écran quand Claude interroge la base ; ses demandes de confirmation se perdent sinon (voir « Base de données »).

La fiche du 24 septembre est entièrement traitée au 22 octobre 2026 (R9 faite ce jour-là). Seule R8 reste à surveiller (voir « En attente »).

## L'app

- Un fichier index.html, publié par GitHub Pages sous chrisbesan25.github.io/daily-flow-v2-claude/ (toujours avec la barre finale). Le dépôt est public.
- Seule exception à la règle du fichier unique (20 octobre 2026) : sw.js, le service worker du démarrage hors connexion. docs/sw-arret.js est sa version d'arrêt de secours.
- Données dans Supabase (projet daily-flow-v2-claude) : tables tasks et prefs (notes supprimée le 21 octobre 2026, voir « Base de données »).
- Connexion par compte Supabase (e-mail et mot de passe), inscriptions fermées. Mot de passe oublié ou changé par un code reçu par e-mail (voir « Mot de passe »). La clé publishable est dans le fichier : elle est publique par conception. Aucun autre secret ne doit jamais entrer dans le dépôt.
- Bibliothèque figée : supabase-js 2.117.0. La changer seulement volontairement, après essai. Si elle change : modifier aussi BIBLIO dans sw.js (même adresse que l'import) et passer VERSION à la suivante. Même règle pour l'adresse Google Fonts (POLICES dans sw.js).
- Budget perso est publié sur le même site : les deux apps partagent le stockage du navigateur. Les clés de Daily Flow commencent par daily-flow-v3 (et df-uid pour les anciens appareils), celles de Budget par budget-. Caches du service worker : daily-flow-v3-sw-* pour Daily Flow, budget-sw-* pour Budget (20 octobre 2026) ; aucun code ne touche aux caches de l'autre app.

## Synchronisation : acquis à ne pas casser

- Tout l'état local tient dans une seule clé, daily-flow-v3-etat, écrite d'un seul coup et seulement si quelque chose a changé.
- Chaque tâche a sa base : la dernière version vue en ligne (updated_at et champs gérés). Une modification locale se détecte par comparaison avec la base, jamais par un drapeau.
- Chaque écriture est conditionnelle : elle n'aboutit que si la version en ligne est encore celle de la base.
- Chaque onglet décide sur sa propre mémoire, jamais sur le stockage partagé.
- Le temps réel est un simple signal de relecture. Les suppressions arrivent par un abonnement sans filtre.
- Relectures : ouverture, retour au premier plan, focus de la fenêtre (une par tranche de 2 secondes), retour du réseau, page restaurée, reconnexion du canal, et relecture légère (identifiants et versions) toutes les 30 secondes quand la page est visible.
- L'événement storage est un signal de relecture du serveur, jamais une recopie de l'état d'un autre onglet. Il est filtré sur les clés exactes. Déconnexion et connexion se propagent aux autres onglets.
- Double modification : fusion par champ ; question seulement si le même champ a deux valeurs différentes. La version en ligne l'emporte sans question pour trois champs seulement : l'ordre (position), la date de mise en corbeille (deleted_at) et l'ambiance (theme). Le fait d'être ou non à la corbeille (deleted) suit la règle générale : question si les deux côtés divergent.
- Textes des questions de conflit validés le 24 septembre 2026 (« Modifiée à deux endroits », « Ici », « Ailleurs », conséquence de chaque réponse). Ne pas les changer sans validation. Vus en réel le 22 octobre 2026 (R9) : même texte modifié sur le PC et sur le téléphone en mode avion, question affichée au retour du réseau, choix « Ici » appliqué sur les deux appareils, suppression propagée.
- Déconnexion (22 décembre 2026) : sesN, numéro de session, augmente à chaque déconnexion (doLogout et remoteLogout). Après chaque attente du serveur, doSync, runOp, syncPrefs et tryRefresh comparent ce numéro et abandonnent s'il a changé : une réponse tardive ne réécrit rien sur l'appareil. Toute nouvelle fonction qui attend le serveur puis écrit l'état local doit faire ce contrôle. doLogout efface aussi lui-même la session enregistrée (clé daily-flow-v3-auth).
- Déconnexion refusée hors connexion (texte validé le 22 décembre 2026, ne pas le changer sans validation) : refus immédiat si navigator.onLine est faux ; sinon serverAnswers interroge d'abord le serveur (5 s au plus, une panne 5xx compte comme une absence ; bouton neutralisé, « Vérification… »), et la question « Se déconnecter ? » n'est posée que s'il répond. Ne pas se fier à navigator.onLine seul : il reste vrai sur un wifi sans internet, et le téléphone de Christophe s'est dit en ligne pendant l'essai réel hors connexion. Les modifications en attente sont recomptées après la vérification, avant la question, puis la saisie est bloquée (document.body.inert) jusqu'à la fin. Si le réseau tombe entre les deux et que supabase-js garde la session, la déconnexion est abandonnée et rien n'est effacé.
- Saisie en cours : seulement si quelque chose a été tapé dans la zone d'édition. Une zone simplement ouverte n'empêche pas le rafraîchissement.

## Mot de passe (vérifié au banc et en réel le 21 octobre 2026)

- Lien « Mot de passe oublié ? » sur l'écran de connexion et de reconnexion ; menu, rubrique Compte : « Changer le mot de passe » (après confirmation). Un seul écran pour les deux : code reçu par e-mail, nouveau mot de passe (PW_MIN, 12 caractères) et confirmation.
- Fonctions pwStart, pwFromMenu, showPw, pwSubmit, pwFinish ; variable pw. Tant que pw est ouvert, startSession ne fait rien : la session de récupération ne démarre l'app qu'après « Continuer ». Une fois vérifié, le code n'est plus redemandé.
- Supabase : verifyOtp type recovery, puis updateUser. Le serveur ferme alors les sessions des autres appareils, qui affichent « Reconnexion » en gardant leurs modifications en attente (vu en réel : le téléphone l'a demandé presque aussitôt).
- Modèle de courriel « Reset password » (Authentication, Emails, Templates) modifié le 21 octobre 2026 : objet « Daily Flow : ton code pour changer de mot de passe », corps avec {{ .Token }} et sans lien. Ne pas le remettre par défaut, sinon le courriel ne contient plus de code.
- Service d'envoi par défaut de Supabase : 2 courriels par heure au plus pour le projet, seulement aux adresses de l'équipe de l'organisation (celle du compte en fait partie). Site URL (http://localhost:3000) et Redirect URLs (vide) ne servent pas : inchangées.
- Banc : 54 vérifications sur 54 (serveur Supabase simulé, deux appareils, deux onglets). Réel : changement depuis le menu du PC, téléphone reconnecté avec le nouveau mot de passe. Non vu en réel : le lien depuis l'écran de connexion et les messages d'erreur (vus au banc seulement).
- Secours sans l'app : docs/secours-mot-de-passe.md (requête SQL testée sur un compte d'essai le 21 octobre 2026).

## Base de données

- Sécurité par ligne active, politiques de propriétaire uniquement (user_id égal à l'identifiant du compte connecté). Aucun droit pour le rôle anonyme.
- Toute nouvelle table : sécurité par ligne, politiques de propriétaire et droits accordés au seul rôle authenticated, dans la migration qui la crée, et ajout au temps réel si l'app l'écoute. À partir du 30 octobre 2026, Supabase n'accorde plus de droits d'office aux nouvelles tables (courriel de Supabase du 23 septembre 2026).
- Aucune migration sans feu vert explicite de Christophe.
- Fonction rls_auto_enable (déclencheur sur événement ensure_rls) : active la sécurité par ligne sur toute nouvelle table de public. À garder. Droit d'exécution retiré à public, anon et authenticated le 21 octobre 2026 (migration r7_revoquer_execution_rls_auto_enable) ; contrôlé avant et après sur une table d'essai : la sécurité s'active toujours ; les deux alertes de Supabase ont disparu.
- Nettoyage du 21 octobre 2026 (R12), lancé par Christophe dans l'éditeur SQL, donc absent de l'historique des migrations :
  - tasks : colonnes héritées notes, tags, subtasks, due_date et due_time supprimées (vides sur les 20 tâches) ; restent id, user_id, text, category, completed, deleted, position, color, created_at, updated_at, deleted_at ;
  - table notes supprimée (0 ligne, inutilisée), avec ses règles, ses index et son inscription au temps réel ;
  - index idx_tasks_user supprimé (doublon de idx_tasks_user_deleted) ;
  - prefs : ligne orpheline du compte d'essai supprimée, puis colonne héritée tags supprimée (5 anciennes étiquettes inutilisées, supprimées avec l'accord de Christophe) ; restent user_id, cats, updated_at, theme.
- Après nettoyage : sécurité par ligne et 8 règles de propriétaire sur tasks et prefs, temps réel sur les deux, aucune alerte de performance. Seule alerte de sécurité restante : protection contre les mots de passe divulgués, non disponible sur l'offre gratuite.
- Pas de clé étrangère vers auth.users (user_id est du texte) : choix maintenu le 21 octobre 2026. Ne jamais supprimer le compte (voir docs/secours-mot-de-passe.md).
- Connecteur Supabase de Claude : les suppressions qu'il lance demandent une confirmation qui n'arrive pas à temps (annulées deux fois le 21 octobre 2026). Toute instruction destructrice passe donc par l'éditeur SQL, lancée par Christophe, avec garde-fous dans une transaction. Accès du connecteur seulement sur accord explicite, pour un chantier donné.
- Vérifié en réel après R7 et R12 : sur le PC le 21 octobre 2026, sur le téléphone le 22 octobre 2026 (ajout, modification, suppression, ambiance, synchronisation, temps réel dans les deux sens).

## Démarrage hors connexion (vérifié au banc et en réel le 20 octobre 2026)

- sw.js, portée /daily-flow-v2-claude/ seulement, cache daily-flow-v3-sw-<VERSION> ; il ne supprime que les caches daily-flow-v3-sw-*.
- Page en « réseau d'abord » : version en ligne revalidée (cache: 'no-cache'), sinon, sans réseau ou au-delà de 4 s, la dernière copie enregistrée ; une réponse arrivée en retard met la copie à jour pour l'ouverture suivante.
- supabase-js 2.117.0 et les 8 modules qu'il importe depuis jsdelivr : cache d'abord (adresses à version fixe). Ils sont obligatoires à l'installation : si l'un manque (réseau coupé, jsdelivr injoignable), l'installation échoue et la version déjà en place reste en service avec son cache. Les modules d'une version précédente du cache sont repris sans réseau.
- Google Fonts (feuille et fichiers) : cache d'abord, rafraîchis en arrière-plan en CORS ; une réponse en erreur ne remplace jamais la bonne copie.
- Supabase (données, connexion, temps réel) n'est jamais intercepté. L'import de supabase-js dans le module n'a pas été modifié.
- L'enregistrement est dans un script classique placé avant le module, avec la constante SW_ACTIF : il s'exécute même si la bibliothèque ne se charge pas.
- Vérifié en réel le 20 octobre 2026 sur le PC et le téléphone Android :
  - cache de 16 entrées sur le PC (page, 9 modules jsdelivr, feuille Google Fonts, 5 fichiers de police) ;
  - démarrage sans réseau avec les tâches et les polices, sans écran de connexion ;
  - tâche ajoutée hors ligne (« 1 modification en attente ») puis envoyée au retour du réseau ;
  - deux inscriptions distinctes dans chrome://serviceworker-internals.
- Vérifié au banc, pas en réel : jeton Supabase expiré hors ligne (l'app s'ouvre, le jeton est rafraîchi au retour du réseau) ; mise à jour pendant que jsdelivr est injoignable ; coupure en pleine installation.
- Mise à jour réelle vérifiée le 20 octobre 2026 sur le PC et le téléphone : passage de VERSION à v2, cache daily-flow-v3-sw-v2 complet à la place de v1, démarrage sans réseau avec les tâches, cache de Budget intact.
- Limites connues :
  - premier lancement sans réseau non couvert : l'app doit avoir été ouverte une fois en ligne après chaque installation (sur réseau mobile, la laisser ouverte une vingtaine de secondes) ;
  - une adresse sans barre finale ne s'ouvre pas hors ligne : favoris et icônes doivent finir par /daily-flow-v2-claude/ (vérifié le 20 octobre 2026) ;
  - après un déploiement, une ouverture hors ligne ou sur réseau lent sert l'ancienne page, sans signe visible, jusqu'à la prochaine ouverture en ligne rapide ;
  - hors ligne, « Dernière synchronisation » peut afficher une heure ancienne : l'heure n'est enregistrée sur l'appareil que lorsque les données changent (persist n'écrit que si le contenu change). Comportement antérieur, devenu visible hors ligne ; aucune donnée en jeu.

### Désactivation (dans l'ordre de préférence)

1. SW_ACTIF=false dans index.html, puis déposer : à la prochaine ouverture en ligne, la page retire son service worker et ses caches daily-flow-v3-sw-*, sans toucher à Budget.
2. Secours : remplacer le contenu de sw.js par celui de docs/sw-arret.js et déposer (à combiner avec 1 pour un arrêt complet).
3. Sur un seul appareil, sans dépôt :
   - PC : F12, Appli, Service workers, « Unregister » sur la portée /daily-flow-v2-claude/, puis Espace de stockage du cache : supprimer seulement daily-flow-v3-sw-*.
   - Android : chrome://serviceworker-internals (page disponible, vérifié le 20 octobre 2026), « Unregister » sur la ligne dont la portée est /daily-flow-v2-claude/ seulement.
- Ne jamais utiliser « Effacer les données du site » ni « Effacer et réinitialiser » pour désactiver le service worker (utiliser les trois moyens ci-dessus) : cela efface aussi les modifications en attente, la session et toutes les données locales de Budget, dont son code d'accès.
- Nettoyage complet du navigateur (habitude de Christophe, cookies compris) : possible. Avant, vérifier « Tout est enregistré en ligne » ici et aucune modification en attente dans Budget ; après, rouvrir chaque app une fois en ligne et ressaisir les codes, ce qui remet en place le démarrage hors connexion. L'exception « toujours autoriser les cookies » de Chrome ne protège pas d'un nettoyage manuel (règle convenue le 20 octobre 2026).

## Déploiement

- Si une version change les clés de stockage : fermer tous les onglets sauf un sur chaque appareil avant de déployer.
- Après dépôt, GitHub Pages met quelques minutes à publier (attendre une dizaine de minutes avant un essai réel : le 22 décembre 2026, un essai fait dans la minute de la publication montrait encore l'ancien comportement) ; recharger en forçant sur le PC, fermer et rouvrir l'app sur le téléphone.
- Service worker (depuis le 20 octobre 2026) :
  - une modification de sw.js change toujours VERSION ; une modification de la seule page n'en a pas besoin ;
  - après un dépôt, ouvrir l'app en ligne, avec un bon réseau, sur chaque appareil, et vérifier que la nouvelle version est affichée avant toute saisie ;
  - une version qui change les clés ou le format des données doit savoir lire l'ancien format : une ancienne page peut encore tourner hors ligne ;
  - avant de supprimer, de renommer le dépôt ou de le passer en privé (ce qui arrête GitHub Pages sur le plan gratuit) : désactiver d'abord (voir « Désactivation ») et ouvrir l'app en ligne sur chaque appareil, sinon l'ancienne copie reste servie sans fin.
- Crochet de reprise de session (22 octobre 2026) : .claude/settings.json lance .claude/hooks/reprise-session.sh au démarrage de chaque session. Il fait git fetch, puis alerte si main ou la branche de travail en ligne contient des commits absents de la copie de travail, en précisant si elle a changé depuis la dernière session ; il n'alerte pas sur des commits déjà présents dans la copie (nos propres envois) et ne modifie rien. Repère gardé dans .git/daily-flow-reprise-session (perdu avec le conteneur : dans une copie neuve, seule la comparaison avec la copie de travail joue). Il complète la règle de reprise de la « Méthode de travail », qui reste : git fetch origin main au début de chaque nouvelle demande.

## Déjà vérifié : ne pas refaire

Recommandations du second complément du 24 septembre, traitées le jour même :
- Réponse tardive : testée au banc, aucun recul ni en ligne ni dans le stockage, grâce aux décisions prises en mémoire par chaque onglet. Le bloc 2 de Budget n'est pas à porter.
- Questions de conflit : textes alignés et déployés (bloc 3 de Budget).
- Champ touché pendant un réaffichage : risque jugé faible (au pire un appui perdu, jamais une donnée), non porté.
- Fermeture des autres onglets au déploiement : règle retenue (voir Déploiement).

## En attente

- Démarrage hors connexion : chantier clos le 20 octobre 2026, rien en attente.
- À décider plus tard : hors ligne, « Dernière synchronisation » peut afficher une heure ancienne (voir « Limites connues »).
- Charte de l'app : rien d'ouvert. docs/charte-application.md (version 1.1 du 22 octobre 2026) ; tous les couples sous les seuils sont acceptés tels quels par écrit (R10 le 21 octobre 2026, les huit autres familles le 22 octobre 2026, section 5.1). Rien n'est changé dans l'app.
- Garde-fou des secrets (10 novembre 2026) : vu en réel (commande bloquée, commit enchaîné bloqué, commit refusé par le contrôle Git) ; refus d'un envoi vérifié au banc seulement, par choix (voir « Secrets et réglages de Claude Code »).
- Déconnexion : chantier clos le 22 décembre 2026 (demandes n° 19, 20 et 21), rien à faire. Trois défauts corrigés : session gardée hors ligne avec un jeton expiré ; tâches réécrites sur l'appareil par une réponse arrivée après la déconnexion ; tâche perdue si elle était saisie pendant les 26 secondes d'attente de supabase-js (d'où le refus hors connexion).
  - Vu en réel le 22 décembre 2026 : refus hors connexion sans la question, sur le téléphone et sur le PC, tâches gardées ; déconnexion en ligne sur les deux ; sur le PC, connexion bien redemandée quand l'onglet est fermé puis rouvert sans s'être reconnecté.
  - Vu au banc seulement (32 scénarios, 166 vérifications sur 166 ; page réelle, serveur simulé qui contrôle versions et identité) : jeton expiré, réponse tardive, saisie pendant la vérification, coupure juste après, deux onglets.
- Constat au banc, sans suite : après une coupure avec un jeton expiré, supabase-js attend une minute avant de retenter le renouvellement (REFRESH_FAILURE_COOLDOWN_MS, inchangé en 2.121.0). Une modification faite au retour du réseau peut donc rester en attente environ 60 secondes ; elle n'est pas perdue.
- Crochet de reprise de session : vérifié au banc le 22 octobre 2026 (12 scénarios sur un faux dépôt) et en réel le même jour, au démarrage d'une session : alerte juste (main passé de feaa532 à 515efa5 par la fusion de la demande n° 11, commit absent de la copie), reçue par Claude et relayée ; non affichée chez Christophe.

Actions encore ouvertes de la fiche « Daily Flow : reste à faire et points de vigilance » du 24 septembre 2026 (document du projet Claude, pas du dépôt ; numérotation de la fiche, priorité P1 à P3). R4, R5 et R6 sont faites au 20 octobre 2026 (démarrage hors connexion, CLAUDE.md de Budget, crédit Claude Code). R2 est vérifiée le 20 octobre 2026 : seuls les dépôts Budget et daily-flow-v2-claude sont ouverts à Claude sur GitHub, jamais budget-data. Au 21 octobre 2026 : R1 faite (mot de passe long, propre à Daily Flow, rangé dans le gestionnaire, changé par l'app) ; R3 faite (voir « Mot de passe ») ; R10 close sans changement (contrastes de l'ambiance ivoire gardés tels quels, charte figée ; couples couverts : section 5.1 de docs/charte-application.md) ; R11 close sans changement (aucun appui perdu constaté) ; R7 et R12 faites (voir « Base de données »). Au 22 octobre 2026 : R9 faite (voir « Synchronisation »).
- R8 (P3) : surveiller les versions de supabase-js ; rester en 2.117.0, toute montée de version volontaire, après banc et test réel (et BIBLIO dans sw.js, voir « L'app »). Vérifié le 21 octobre 2026 : dernière version 2.118.0 (15 octobre), aucun correctif de sécurité de la bibliothèque depuis 2.117.0 ; décision de rester en 2.117.0. Déclencheur pour passer en 2.117.1 (renouvellement de session entre deux onglets) : un écran « Reconnexion » sans raison avec deux onglets ouverts. Vérifié le 24 novembre 2026 : dernière version 2.119.2 (19 novembre) ; aucune alerte de sécurité (base npm) ; aucun écran « Reconnexion » sans raison constaté par Christophe ; décision de rester en 2.117.0. Vérifié le 22 décembre 2026 : dernière version 2.121.0 (21 décembre) ; aucune alerte de sécurité (base npm, dépendances comprises ; alertes GitHub non consultées directement) ; décision de rester en 2.117.0. Prochaine vérification vers le 24 janvier 2027 (rappel programmé).
  - Erreur du 24 novembre corrigée le 22 décembre 2026 : la note disait qu'aucune correction ne touchait l'app. Faux : la 2.119.0 change aussi la déconnexion locale (scope local), ce que son journal ne dit pas. Le journal des modifications ne suffit donc pas : comparer aussi le code source des versions avec les fonctions utilisées par l'app.
  - Défaut en cause, en 2.117.0 (vu au banc le 22 décembre 2026, pas en réel) : une déconnexion faite hors ligne avec un jeton expiré laisse la session sur l'appareil, et l'app se reconnecte seule à la prochaine ouverture en ligne. Corrigé le 22 décembre 2026 dans doLogout, sans changer de version (voir « Synchronisation »).

## Documents de référence (dossier docs)

- fiche-portage-synchro-daily-flow.md : logique de synchronisation validée sur Budget perso, 22 septembre 2026.
- complement-fiche-synchro-onglets-daily-flow.md : plusieurs onglets et relecture automatique, 23 septembre 2026.
- complement-2-verification-croisee-daily-flow.md : vérification croisée Budget et Daily Flow, 24 septembre 2026.

- fiche-pont-hors-connexion.md : démarrage hors connexion de Budget et de Daily Flow, 20 octobre 2026.
- secours-mot-de-passe.md : oubli du mot de passe, lien de l'app et requête SQL de dernier recours, 21 octobre 2026.
- sw-arret.js : version d'arrêt de secours du service worker (voir « Désactivation »).
- charte-application.md : charte de l'app (polices, couleurs par ambiance, couples sous les seuils de contraste), 22 octobre 2026.

Les trois premières se lisent ensemble ; en cas de contradiction entre elles, la plus récente prévaut. Ce CLAUDE.md prévaut sur toutes.
