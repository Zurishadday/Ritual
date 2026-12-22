# Console et outils

Ce qui s'applique quand vous lancez des commandes, des serveurs, des tests ou des captures, et quand l'outil s'interpose entre vous et le système.

### 27. Douter de l'instrument avant de douter du système

`from: 2de081bf` · `by: ai`

**L'idée.** Si un chiffre n'a pas changé alors qu'il aurait dû, ou a changé juste au moment où vous le regardiez, soupçonnez dans cet ordre : le cache, un autre processus qui écrit dans la même table, l'outil à travers lequel vous regardez, et seulement en dernier lieu le système lui-même.

**Exemple.** Une table « avait perdu la moitié de ses colonnes ». Quelques minutes plus tard, elle était complète : vous la regardiez pendant qu'un autre processus la reconstruisait.

**Autre exemple.** Une nouvelle image « ne se chargeait pas » sur la page. Le fichier était bon : le serveur de test ne voyait pas les dossiers créés après son démarrage. Un serveur mesuré continuait de répondre avec l'ancien code : arrêter sa tâche avait laissé vivant le processus précédent, sur le même port. Et un `git log` entre deux versions d'un plugin installé échouait avec « unknown revision » : la copie locale était superficielle, avec un seul commit, et l'historique n'existait que sur le dépôt distant.

**Encore un exemple.** Un script « calculait mal un motif de texte ». Le script était bon : la console par laquelle on lui passait le code transformait chaque `\n` en un vrai saut de ligne avant que le script ne le lise. Et dans un carnet où les cellules partagent la mémoire, une erreur qui aurait dû apparaître n'est pas apparue : la variable était encore stockée depuis une cellule précédente.

**Un quatrième exemple.** Juste après le déploiement d'une page sur un serveur de préproduction, une vérification automatique a signalé 528 px de débordement horizontal et des avertissements d'accessibilité ; quelques secondes plus tard, tout passait. Le site renvoyait encore la feuille de style précédente. Cela s'est produit deux fois avant que la vérification n'attende le nouveau fichier.

**Un cinquième exemple.** Le lendemain du jour où une chaîne de compilation avait été arrêtée en plein milieu, chaque build échouait avec « module not found » à propos de polices téléchargées, ce qui ressemblait à un problème de réseau. Trois exécutions ont été perdues avant que le dossier du cache de compilation soit renommé et que tout compile à nouveau : l'arrêt l'avait laissé à moitié écrit.

**Un sixième exemple.** La personne a envoyé une capture : « Étape 3 sur 7 » et le bouton « Suivant » désactivé. Sur le serveur local, cette leçon avait 8 étapes et « Suivant » était actif ; la réponse a été « rechargez, votre onglet est périmé ». La personne venait de l'ouvrir. La capture ne contenait pas la bannière « mode relecture » que le serveur local affiche toujours : c'était le site publié, en retard de deux jours. L'instrument en cause était la copie à laquelle on comparait.

**Question détectrice.** Est-ce que je regarde le système, ou un cache, une copie, ou un outil qui a gardé un ancien instantané de celui-ci ou l'a modifié en cours de route ? Qu'ai-je interrompu à mi-parcours juste avant que ça commence à échouer ? Devant la capture de quelqu'un : quelle marque y indique de quelle copie il s'agit, et est-ce bien la copie que je vérifie qui est celle de la capture ?

**Signal d'alarme.** « Je l'ai déjà corrigé et c'est toujours pareil » · « cette fois, je l'ai vraiment bien tapé » · « je viens de déployer, je peux vérifier maintenant » · « Votre onglet est périmé » ou « chez moi ça marche », dit sans comparer une marque de leur capture avec ma copie.

**Que faire.** Prenez un second instantané quelques minutes plus tard avant de déclarer un désastre. Si un instrument vous a déjà trompé de la même façon, remplacez-le au lieu de continuer à le surveiller : un raté qui se répète n'est pas de la malchance, c'est le mauvais outil. Une console qui transforme `\n` ou `\\` en cours de route ne convient pas pour lui passer du code : le code va dans un fichier, écrit avec un outil qui n'y touche pas, et s'exécute depuis là. Et tout ce qui est mécanique (une commande qui a déjà échoué trois fois) se bloque par un garde-fou, il ne se retient pas de mémoire. Avant de mesurer un serveur, vérifiez quel processus occupe son port. Avant de lire l'historique d'une copie, vérifiez si elle est superficielle (`git rev-parse --is-shallow-repository`), et si c'est le cas, interrogez le dépôt distant. Après un déploiement, attendez que le site renvoie un marqueur que cette seule version possède (une classe, un texte, un paramètre `?v=`), dans une boucle avec un nombre maximal de tentatives, avant de mesurer. Après avoir interrompu un build, mettez son cache de côté avant le lancement suivant (il peut être reconstruit) ; face à une erreur de build étrange, comparez l'heure du cache à la dernière fois où quelque chose a été interrompu. Quand quelqu'un envoie une capture d'une panne, trouvez-y ce qui distingue les copies (l'adresse, une bannière d'environnement, la version, un compteur qui a récemment changé) ; si rien ne le fait, demandez l'adresse avant de diagnostiquer, et dites quelle copie la personne voit et ce que contient chacune (voir les leçons 8 et 86). Le rapport d'un outil selon lequel une action a réussi relève de la leçon 97.

### 29. Vérifier la commande avant de la transmettre à quelqu'un d'autre

`from: c5211260` · `by: ai`

**L'idée.** Celui qui exécute la commande de quelqu'un d'autre le fait à l'aveugle. Chaque commande cassée entame la confiance qu'il aurait accordée à la suivante.

**Exemple.** Une commande de déploiement contenait un nom de branche tapé de mémoire. La branche avait un autre nom, et celui qui l'a lancée a perdu une demi-heure avant de demander.

**Autre exemple.** Pour voir une modification, une personne a reçu `cd folder && npx next dev -p 3001`. Son terminal était Windows PowerShell 5.1, qui refuse `&&`. Corrigée et lancée depuis son propre terminal, le serveur a répondu « not found » : les pages à examiner ne s'affichent qu'avec une variable d'environnement que la commande ne définissait pas.

**Encore un exemple.** Pour publier en production, une personne a reçu deux commandes qui avaient marché dans la session de l'assistant. Dans sa fenêtre, les deux ont échoué : un certificat exigé par l'antivirus de la machine n'était défini, par deux variables d'environnement, que dans la session de l'assistant.

**Question détectrice.** Pour chaque nom de cette commande, l'ai-je lu aujourd'hui dans le système, ou l'ai-je tapé de mémoire ? Dans quel shell et dans quel dossier vont-ils l'exécuter, et l'ai-je exécutée ainsi ? Cela dépend-il de quelque chose que seule ma session a défini (une variable, un certificat, un indicateur) ?

**Signal d'alarme.** « C'est la même commande que d'habitude. » · `&&`, `export` ou `$VAR` dans une commande destinée à Windows PowerShell 5.1. · « Ça a marché chez moi. »

**Que faire.** Exécutez-la vous-même avant de la transmettre, et recopiez chaque nom (script, chemin, branche) depuis le système, pas depuis la mémoire. Écrivez-la dans leur shell (dans PowerShell 5.1 : `;` et `$env:NAME = 'value'`), et avant de transmettre un lien, demandez cette adresse exacte et vérifiez la réponse attendue. Si vous la lancez pour eux, lancez-la dans leur propre terminal, pas comme enfant de votre appel d'outil (voir la leçon 69). Écrivez dans le même bloc tout ce que votre session avait défini pour elle, et lancez-la une fois dans une fenêtre neuve qui n'a aucune de vos variables.

### 44. Ce que vous retirez de la sortie peut être le verdict

`from: c24ec5bb` · `by: ai`

**L'idée.** Ne regarder que les dernières lignes d'un résultat, ou le faire passer par une autre commande, peut jeter justement la partie qui disait « échec ». Une sortie tronquée d'un test raté ressemble exactement à celle d'un test réussi.

**Exemple.** Une page a été marquée comme relue parce que son test « s'était terminé sans erreur ». Le résultat est passé par une commande qui n'affichait que la fin, et l'avis disant que le test avait échoué s'est perdu en chemin.

**Autre exemple.** Une suite de tests relançait automatiquement chaque test en échec. Les tests réussis au second essai ne comptaient pas comme échecs, seulement comme « instables », et la cause restait cachée : chaque changement d'étape demandait à nouveau la page au serveur. Sans relance, l'échec apparaissait et pouvait être mesuré. Dans une autre suite, un test a échoué une fois et a réussi en étant relancé : la relance a écrasé la trace du premier échec, et sa cause a été perdue. Et une suite s'est terminée avec le code de sortie 0 et sans aucun décompte de réussites ni d'échecs : sa sortie complète avait été enregistrée dans le dossier que l'outil de tests vide à son démarrage, si bien que l'outil qui écrit le verdict l'avait effacée.

**Encore un exemple.** `npm test 2>&1 | tail -4 && git commit …` : un script n'a pas pu se charger, le test s'est terminé avec une erreur, et le commit est passé quand même, parce que le `&&` regardait le code de sortie de `tail`, qui vaut toujours zéro. Dans un autre cas, `Select-Object -First 1` a coupé un script dès qu'il avait sa première ligne : il n'a jamais atteint son propre nettoyage, et une copie modifiée d'un fichier est restée en place.

**Question détectrice.** Est-ce que je lis le verdict (combien ont réussi, combien ont échoué, comment cela s'est terminé), ou seulement un morceau de la sortie ? Et qu'est-ce qui décide de l'étape suivante : le code de sortie du test, ou celui de la commande qui tronque ?

**Signal d'alarme.** « Aucune erreur n'est apparue à l'écran » · « les dernières lignes suffisent » · « je l'enchaîne pour que ce ne soit qu'une seule commande ».

**Que faire.** Trouvez la ligne du verdict avant de changer un statut. Si vous enchaînez des commandes, assurez-vous que l'échec de la première parvient jusqu'à la fin. Si la sortie n'a pas de verdict, cela signifie « je ne sais pas », pas « c'est passé » (voir la leçon 1). Et enregistrez la sortie complète dans un fichier et cherchez le verdict là : ainsi, vous n'avez pas à décider à l'avance combien lire. Dans un shell, `set -o pipefail` fait échouer un tube lorsque le test échoue ; n'interrompez jamais un script qui nettoie après lui-même. Gardez le fichier de la sortie complète hors de tout dossier que l'outil vide au démarrage. Avant de relancer un test échoué, copiez la trace et la capture d'écran du premier échec vers un endroit que la relance suivante ne touche pas.

### 53. Le code passe par l'éditeur, pas par le traitement de texte du shell

`from: 34503dce` · `by: ai`

**L'idée.** Réécrire un fichier source avec les outils de chaînes du shell (le lire, remplacer, le réécrire) fait passer le code par des règles conçues pour autre chose : un encodage par défaut, la priorité des opérateurs, le guillemetage et l'échappement. La modification semble juste dans la commande, et le fichier qui en sort est différent de ce que la commande semble dire.

**Exemple.** Deux modifications dans une même session, toutes deux dans Windows PowerShell 5.1. Une lecture-remplacement-écriture d'un script (`Get-Content`, `-replace`, `Set-Content -Encoding utf8`) a lu le fichier dans la page de codes ANSI du système et l'a réécrit en UTF-8 : chaque ✓ et · est devenu `âœ“` et `Â·`, et son auto-contrôle a affiché la marque déformée. Puis une liste de remplacements écrite comme ``@('old', 'new' + "`n" + 'more')`` a perdu des lignes : dans PowerShell, la virgule lie plus fort que `+`, donc chaque paire est devenue quatre éléments, et seul le premier morceau du nouveau texte a été écrit.

**Question détectrice.** Cette modification de code passe-t-elle par l'éditeur, ou par la lecture, le remplacement et l'écriture du shell, avec ses règles d'encodage, de priorité et de guillemets ?

**Signal d'alarme.** « C'est un simple remplacement, je le fais en une seule commande » · « plusieurs remplacements d'un coup, c'est plus rapide ».

**Que faire.** Modifiez le code avec les outils d'édition et d'écriture de l'éditeur. Quand une modification doit être scriptée, écrivez le script dans un fichier et lancez-le avec un interpréteur qui lit et écrit en UTF-8 et dont les littéraux de chaînes sont simples (`node fix.mjs`, `python -I fix.py`). Puis regardez le diff : une modification qui a touché plus de lignes que prévu, ou des caractères que vous n'aviez pas touchés, vient du shell.

### 60. Ce qui passe en argument d'un processus a un plafond qu'on ne voit qu'en grandissant

`from: c0be3e59` · `by: ai`

**L'idée.** Une bibliothèque qui lance un autre programme peut lui transmettre votre texte sous forme d'arguments de ligne de commande. Le système d'exploitation plafonne cette ligne (sous Windows, environ 32 000 caractères), et l'erreur que vous obtenez en dépassant ce plafond ne le dit presque jamais.

**Exemple.** Un serveur appelait un modèle de langage à travers une bibliothèque qui lance un outil en ligne de commande et lui transmet un long texte de configuration sous forme d'option. Avec de courts textes, cela marchait. Le texte de configuration d'un rôle incluait un fichier de règles de plusieurs pages : sous Windows, cela échouait avec « le nom de fichier ou l'extension est trop long », et la bibliothèque l'a signalé comme « outil introuvable ». Cela a été corrigé en passant ce texte par un fichier temporaire.

**Question détectrice.** Ce texte qui grandit avec le contenu (un texte de configuration, une liste, une requête) : comment atteint-il l'autre processus — ligne de commande, variable d'environnement, URL ? Que se passe-t-il s'il est dix fois plus long ?

**Signal d'alarme.** « Ça marchait déjà avec l'exemple court. »

**Que faire.** Tout ce qui peut grandir voyage dans un fichier, par l'entrée standard ou dans le corps d'une requête, jamais en arguments, en variables d'environnement ni dans l'URL. Testez une fois avec le plus long texte que vous attendez, sur le système le plus strict où il tournera.

### 62. Arrêter un travail en arrière-plan, c'est arrêter ce qui le lance, puis prouver qu'il ne reste rien

`from: 6ce10c02` · `by: ai`

**L'idée.** Un travail de fond a généralement un lanceur (un script qui enchaîne les étapes une à une) et des processus enfants (chaque étape). Si vous ne tuez que l'enfant, le lanceur passe à l'étape suivante ; le GPU, le disque ou le réseau restent occupés pendant que vous annoncez « c'est arrêté ».

**Exemple.** Un utilisateur a demandé d'arrêter un entraînement de modèle qui tournait pendant la nuit. L'agent qui l'avait lancé a été arrêté, puis le processus Python qui entraînait le modèle. Une vérification a trouvé un autre processus Python en train de s'entraîner sous un nouveau PID : le script lanceur était passé à l'étape suivante. Il a fallu trouver tout l'arbre des processus, fermer le lanceur et un `tail -f` qui suivait encore le journal, puis confirmer avec `nvidia-smi` ce qui utilisait encore le GPU.

**Autre exemple.** Un travail en arrière-plan qui enchaînait « construire, lancer les vérifications, prendre des captures d'écran » pour plusieurs sections a été arrêté pour qu'il ne tourne pas sur des fichiers en cours de modification. Le port a été vérifié et le serveur tué. Malgré cela, les processus de capture ont continué et ont terminé deux sections de plus.

**Question détectrice.** Qui a lancé ce processus, et le relancera-t-il si je le ferme ? Après l'avoir arrêté, quelle commande prouve que rien de ce qui est à moi ne tourne encore ?

**Signal d'alarme.** « J'ai tué le processus, il est arrêté. » · « J'ai vérifié le port. » · Des fichiers écrits après l'arrêt.

**Que faire.** Fermez tout l'arbre depuis le lanceur (`taskkill /t /f` sous Windows, tuez le groupe de processus sous Unix). Puis cherchez dans les processus en cours, par ligne de commande, ce qui reste de ce travail, et vérifiez la ressource (GPU, port, verrou de fichier) jusqu'à ce qu'elle soit libre ; ne dites « arrêté » qu'après cette vérification (voir la leçon 38). Par conception, donnez au travail un arrêt propre (un fichier `STOP` qu'il vérifie avant chaque étape), et faites en sorte que le lanceur s'arrête quand une étape est tuée au lieu de passer à la suivante.

### 69. Un processus lancé depuis un outil de courte durée meurt quand l'outil se termine

`from: 7870a42f` · `by: ai`

**L'idée.** Un serveur ou un programme de longue durée lancé depuis une commande qui se termine (l'outil de commande d'un assistant, une étape de CI, une session distante) devient en général l'enfant de cette commande. Quand la commande se termine, l'outil ou le lanceur ferme en général tout ce qu'il a démarré (son groupe de processus, son job, sa session). Vous l'avez vu démarrer et répondre ; une minute plus tard, il a disparu, et rien ne vous le signale.

**Exemple.** L'application locale d'une personne tournait encore sur une ancienne version. Pour lui donner la nouvelle, le script de démarrage de l'application a été relancé depuis l'outil de commande de l'assistant, le serveur a été vu en train de répondre sur son port, et la personne a été prévenue : « c'est maintenant sur la nouvelle version ». La commande s'est terminée, le système a fermé les processus qu'elle avait ouverts, et la personne n'avait plus d'application du tout. Le problème n'est apparu qu'une demi-heure plus tard, quand un agent a constaté que plus rien n'écoutait sur les ports.

**Question détectrice.** De quel parent est enfant ce que je viens de lancer, et reste-t-il vivant quand ce parent se termine ? L'ai-je vérifié après la fin de l'outil, ou seulement pendant qu'il tournait ?

**Signal d'alarme.** « Je l'ai relancé, il répond sur le port. »

**Que faire.** Ce qu'une personne utilise chaque jour, elle le démarre elle-même, avec son propre raccourci ou son propre service. Si vous devez le lancer, détachez-le de son parent (un mode d'arrière-plan qui survit à la commande, un service système), et vérifiez dans un appel séparé, ensuite, qu'il est toujours vivant. Si vous ne pouvez pas le garantir, ne dites pas que c'est fait : demandez à la personne de l'ouvrir. Arrêter ce genre de travail relève de la leçon 62 ; le lancer deux fois, de la leçon 22.

### 78. Ce que le shell trouve, un programme peut ne pas le trouver

`from: 8b07c6d7` · `by: ai`

**L'idée.** Un nom de commande qui fonctionne dans le shell peut échouer quand un programme le lance : le shell résout des raccourcis (fichiers batch, alias, fonctions) qu'un appel système direct ne connaît pas. Alors, c'est un autre programme portant le même nom qui s'exécute, ou aucun.

**Exemple.** Un script Node appelait `python` pour générer de l'audio. Dans le shell, `python` était un shim de gestionnaire de versions (un fichier `.bat`) ; depuis Node, sans shell, le système d'exploitation ouvrait un alias du magasin d'applications qui affiche seulement « Python was not found ».

**Question détectrice.** Le programme que je lance depuis du code : est-il résolu par le shell (un shim, un fichier batch, un alias), ou est-ce un vrai exécutable ? L'ai-je essayé lancé depuis le code, et non depuis le shell ?

**Signal d'alarme.** « Mais ça marche dans le terminal. »

**Que faire.** Exécutez l'étape une fois avec le même programme que celui qui la lancera. Si la commande est un shim, lancez-la à travers le shell (en Node, `shell: true` sous Windows, avec des arguments sans espaces ni guillemets) ou par son chemin complet, et faites en sorte que l'erreur indique quelle commande n'a pas été trouvée. Une autre machine relève de la leçon 55 ; la configuration d'un autre script, de la leçon 66.

### 79. Un générateur qui ne retrouve pas ce qu'il a déjà fait refait tout

`from: ae59e617` · `by: ai`

**L'idée.** Un processus qui saute le travail déjà terminé (grâce à une empreinte de chaque partie, à un cache ou à un dossier de travail) n'est peu coûteux que sur la machine ou la copie de travail où vit cet état. Lancé ailleurs, il ne voit rien de fait et recommence depuis le début : un travail coûteux, une nouvelle fois, que personne n'a demandé.

**Exemple.** La narration audio d'une leçon avait été enregistrée étape par étape avec un modèle de voix lent (sans mesure de temps), et le générateur sautait les étapes inchangées grâce à son dossier de travail, qui n'est pas dans git. Un agent, pour régénérer une seule étape, l'a lancé dans une autre copie du dépôt qui ne possédait pas ce dossier : il s'est mis à enregistrer toute la leçon sur le GPU partagé. Il a fallu l'arrêter à la main.

**Question détectrice.** Où vit l'état qui permet de sauter ce travail déjà fait ? Existe-t-il dans le dossier et sur la machine où je m'apprête à le lancer ? Si ce n'est pas le cas, le processus s'arrête-t-il, ou refait-il tout en silence ?

**Signal d'alarme.** « Une seule étape a changé » dans une copie fraîche · un dossier de travail dans .gitignore · un agent à qui l'on demande de « lancer le générateur » sans lui dire où se trouve son cache.

**Que faire.** Faites en sorte que le générateur refuse de repartir de zéro quand un résultat existe déjà et que son état manque, et qu'il indique où le lancer (avec une option explicite, comme `--all`, pour qui veut vraiment tout reconstruire). Dans les consignes données aux agents, nommez le dossier où le lancer. Un état manquant lu comme « rien n'a été fait » est le « je n'ai pas pu le lire » de la leçon 1, sous une autre forme.

### 82. Un outil qui vide son dossier au démarrage emporte ce que d'autres y ont enregistré

`from: b6b0c760` · `by: ai`

**L'idée.** Beaucoup d'outils vident leur dossier de sortie à chaque démarrage, pour que les exécutions ne se mélangent pas. Si d'autres processus y enregistrent leurs propres fichiers parce que c'est « le dossier des résultats », la prochaine exécution les supprime sans prévenir, et personne ne s'en aperçoit avant de chercher le fichier.

**Exemple.** Un exécuteur de tests de navigateur vidait son dossier de résultats à chaque démarrage. Des agents de relecture y enregistraient leurs rapports, et un script y enregistrait des fichiers d'étapes par leçon. En une journée, deux longs rapports ont été perdus, dont un demandé par le responsable du projet, et un relecteur a signalé que l'un de ces fichiers d'étapes n'existait pas, parce qu'une exécution de tests l'avait supprimé quelques minutes plus tôt. Ils ont été récupérés dans les transcriptions des agents.

**Question détectrice.** Quel outil écrit dans ce dossier, et l'un d'eux le vide-t-il au démarrage ou à la fin ? Ce que j'enregistre ici survit-il à la prochaine exécution de cet outil ? L'ai-je vérifié avec un fichier de test ?

**Signal d'alarme.** « Je le laisse dans le dossier des résultats » · « le fichier n'existe pas » pour quelque chose écrit quelques minutes plus tôt · un seul dossier ignoré qui contient à la fois des artefacts jetables et des livrables.

**Que faire.** Donnez à chaque outil qui vide son dossier son propre sous-dossier (avec Playwright, `outputDir`) et gardez les livrables en dehors, ou dans un endroit versionné. Vérifiez-le : déposez un fichier de test, lancez l'outil, et constatez qu'il est toujours là. La sortie complète d'un test conservée dans ce dossier relève du cas de la leçon 44 ; modifier un fichier qu'un générateur écrit, de la leçon 48.

### 83. Un programme lancé depuis du code avec son entrée restée ouverte peut attendre une entrée qui n'arrive jamais

`from: 5616491e` · `by: ai`

**L'idée.** Quand du code lance un autre programme et laisse son entrée standard ouverte comme un tuyau dans lequel il n'écrit jamais et qu'il ne ferme pas, le programme peut attendre cette entrée avant de faire son travail : quelques secondes, ou indéfiniment. Rien ne plante ; chaque appel est simplement plus lent, et le temps paraît être celui du démarrage du programme lui-même.

**Exemple.** Un assistant en arrière-plan lançait un assistant en ligne de commande pour chaque demande, avec son entrée standard laissée ouverte. Chaque appel prenait de 9 à 22 secondes, et le retard était mis sur le compte du démarrage de l'assistant. Sa sortie d'erreur indiquait qu'il avait attendu 3 s une entrée qui n'est jamais arrivée ; en ignorant l'entrée, la médiane de quatre appels est passée de 22.1 s à 12.3 s, en alternant les deux façons.

**Question détectrice.** Quand mon code lance un programme, que reçoit son entrée standard : un tuyau ouvert dans lequel je n'écris jamais, mon terminal, ou rien ? Ai-je lu ce que le programme affiche sur sa sortie d'erreur au démarrage ?

**Signal d'alarme.** « C'est juste le démarrage » · les mêmes secondes perdues à chaque appel.

**Que faire.** Donnez au processus enfant l'entrée dont il a besoin puis fermez-la, ou ignorez-la (`stdio: ["ignore", "pipe", "pipe"]` en Node, `stdin=subprocess.DEVNULL` en Python, `< /dev/null` dans un shell). Lisez sa sortie d'erreur une fois avant de mesurer sa vitesse. Figez les options de démarrage dans un test, pour qu'un changement ultérieur ne rouvre pas l'entrée. Une commande qui marche dans le shell et échoue depuis le code relève de la leçon 78.

### 88. Sous Windows et macOS, « AR.txt » et « ar.txt » sont le même fichier

`from: 3ceae570` · `by: ai`

**L'idée.** Les disques Windows, et les disques macOS par défaut, ignorent la casse des noms de fichiers. Deux noms qui ne diffèrent que par la casse désignent le même fichier : en supprimer un supprime l'autre, et en écrire un écrase l'autre.

**Exemple.** Une commande a enregistré deux URL dans `AR.txt` et `PE.txt`, puis, à la fin, a supprimé de vieux fichiers temporaires nommés `ar.txt` et `pe.txt`. Quand on a relu les URL, les fichiers n'existaient plus : la suppression les avait emportés. Il a fallu les régénérer.

**Question détectrice.** Cette commande utilise-t-elle deux noms qui ne diffèrent que par la casse ? Sur le disque où elle s'exécute, sont-ils le même fichier ?

**Signal d'alarme.** Un fichier que vous venez de créer a disparu après un `rm` ou un `mv` avec un nom proche.

**Que faire.** Utilisez des noms qui diffèrent par plus que la casse, ou affichez la sortie directement au lieu de l'enregistrer. Si un fichier a disparu après une suppression, vérifiez d'abord si son nom ne différait que par la casse. Une différence entre machines, casse comprise, relève de la leçon 55 ; deux choses sous un même nom, l'erreur inverse, de la leçon 2.

### 96. Une exécution qui dépasse le tour a besoin d'une machine éveillée et d'un signe qu'elle avance

`from: 1b96031b` · `by: ai`

**L'idée.** Une tâche qui dépasse le tour (une heure de tests, un rendu, un gros téléchargement) dépend de deux choses : que la machine reste éveillée et que son processus parent reste en vie. Si la machine se met en veille, la tâche n'échoue pas et ne signale rien : elle reste figée, et la notification de fin n'arrive jamais. Attendre qu'on vous prévienne n'est pas la surveiller.

**Exemple.** Une suite de tests de navigateur d'une heure avait été lancée en arrière-plan sur un ordinateur portable, le soir, sans rien pour garder la machine éveillée. Le lendemain matin, son fichier de sortie portait encore l'heure de démarrage, 18 heures plus tôt, et rien n'avait été écrit depuis ; personne ne s'en est aperçu avant que la personne demande « c'est fini ? ». Il n'a jamais été vérifié si l'ordinateur s'était endormi ou si la tâche était morte avec son parent (leçon 69) : dans les deux cas, rien ne montrait qu'elle avançait.

**Question détectrice.** Cette exécution va-t-elle dépasser mon tour ? Qu'est-ce qui garde la machine éveillée entre-temps, et comment verrai-je qu'elle avance (un fichier qui grossit, une date de modification) au lieu d'attendre qu'on me le dise ?

**Signal d'alarme.** « Ça tourne encore » sans avoir regardé quand elle a écrit pour la dernière fois · une tâche d'une heure sans nouvelle le lendemain.

**Que faire.** Avant de la lancer, demandez que la machine reste éveillée (l'option de maintien éveillé de l'hôte, ou le réglage du système). Si l'exécution n'écrit son résultat qu'à la fin, faites-la aussi laisser un signe de progression. Avant de dire qu'elle tourne encore, vérifiez l'heure de sa dernière écriture et que son processus est vivant (voir les leçons 38 et 62) ; une notification qui doit partir toute seule est la leçon 25.

### 97. Le « cliqué » d'un outil n'est pas l'état de la page : relisez le choix avant l'étape qui ne peut pas se défaire

`from: 1e2408ac` · `by: ai`

**L'idée.** Quand une automatisation choisit une option dans un menu, le clic peut ne pas s'appliquer (le menu s'est fermé, l'élément a changé) tandis que l'outil signale quand même un succès. Si l'étape suivante est difficile à défaire, lisez sur la page ce qui est réellement sélectionné avant de la faire.

**Exemple.** En créant un dépôt de test, l'automatisation a choisi « Privé » dans le menu de visibilité, et l'outil a signalé le clic comme fait ; la page indiquait toujours « Public ». On ne l'a remarqué qu'en vérifiant une capture avant d'appuyer sur le bouton de création : un clic de plus, et le dépôt aurait été public.

**Question détectrice.** Avant ce clic qui crée, publie, supprime ou envoie quelque chose, ai-je lu sur la page elle-même (et non dans le rapport du clic) que l'option choisie est bien celle qui est sélectionnée maintenant ?

**Signal d'alarme.** « Clic effectué sur l'élément » pris pour la preuve que l'option a changé · choisir et confirmer dans le même lot d'actions.

**Que faire.** Séparez le choix de la confirmation : choisissez, relisez la valeur sélectionnée sur la page (texte ou capture), et seulement ensuite confirmez. Si elle n'a pas changé, rouvrez le menu et choisissez à nouveau. Hors d'un navigateur, c'est pareil : une API qui répond 200 à un réglage a pu l'ignorer ; relisez donc le réglage avant l'étape qui en dépend. Demander à la personne avant une étape difficile à défaire est la leçon 30 ; se méfier de l'outil à travers lequel on regarde est la leçon 27.
