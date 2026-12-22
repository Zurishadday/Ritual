# Tests et vérifications

Ce qui s'applique quand vous vérifiez quelque chose : tests automatisés, validateurs, relectures, calibrage.

### 13. Un contrôle qui n'a jamais vu l'erreur ne vérifie rien

`from: e893b8c3` · `by: ai`

**L'idée.** Un test qui réussit toujours peut être cassé. La seule façon de le savoir est de le voir échouer face à la vraie erreur.

**Exemple.** Un test qui interdisait un mot ne cherchait que la version en minuscules ; avec une majuscule ou un accent, il réussissait.

**Autre exemple.** 37 enregistrements en double avaient été insérés pour un exercice, et le décompte est revenu à 92 : les données contenaient déjà des correspondances naturelles. Une vérification qui comparait le décompte avec ce qui avait été inséré, avant l'enregistrement, l'a détecté.

**Encore un exemple.** Une règle qui détectait le code indenté signalait une ligne commençant par un texte : le cas qui devait passer n'avait pas cette forme. Et un test vérifiant que la comparaison de texte fonctionnait réussissait alors que la comparaison était cassée, parce qu'une autre relecture avait rejeté l'erreur en premier.

**Un quatrième exemple.** Un classifieur qui signale les objections commerciales a obtenu 0 fausse alerte sur 30 phrases ordinaires de clients, et ce chiffre a été rapporté. En ajoutant 25 phrases sur les mêmes sujets, le contraire s'est produit : des signaux d'achat comme « puis-je payer par carte ? » l'ont fait se déclencher 7 fois. Dans un autre projet, un détecteur qui baissait les respirations dans une piste de voix baissait aussi le « s » final des mots : rien dans son test ne sonnait comme une respiration sans en être une.

**Un cinquième exemple.** Un pipeline de narration transcrivait chaque phrase générée et la refaisait tant que sa ressemblance avec le script restait sous 90 %. Dans une vidéo, 10 phrases sur 13 ont été refaites quatre tours de suite, quelques minutes chacune sur une machine partagée (la durée n'a pas été mesurée). Celui qui écoutait les jugeait bien dites : le transcripteur écrivait les noms et les touches en lettres et chiffres (« C2 », « Ctrl-D ») là où le script les épelait, si bien que chaque bonne prise échouait. La leçon 71 est le même contrôle qui échoue dans l'autre sens.

**Un sixième exemple.** La narration d'une autre leçon est passée dans le même type de lot, jusqu'à six prises par phrase, sans en essayer d'abord quelques-unes. Le contrôle a rejeté 15 phrases sur 29 au premier tour : 12 pour un court silence à la fin, pas pour les mots, et 3 pour des nombres écrits en chiffres. Un premier diagnostic proposait deux prises, puisque presque aucune prise tardive ne passait ; une seconde relecture a trouvé que ces prises étaient vouées à l'échec à cause du format du contrôle : une fois la comparaison corrigée, relancer après un rejet sur le texte a réussi dans 15 cas sur 18.

**Question détectrice.** Ai-je testé mon contrôle face à l'erreur sous les formes qu'elle prendrait réellement ? Et face aux cas corrects qui lui ressemblent le plus : même sujet, mêmes mots, sens opposé ? S'il relance tout seul : quelques éléments difficiles ont-ils été lancés en premier, et les relances changent-elles quelque chose une fois les faux rejets écartés ?

**Signal d'alarme.** « Il réussit déjà, donc il est bien configuré. » · « Zéro fausse alerte, c'est réglé. » · « Qu'il relance jusqu'à ce qu'il réussisse. » · « Il a six essais, quelque chose finira bien par sortir. »

**Que faire.** Calibrez-le avec deux cas : un où il doit trouver quelque chose et un où il ne doit rien trouver, et lancez-le réellement le jour même de sa création. Le cas correct compte autant que le mauvais : un contrôle qui rejette ce qui est juste est lui aussi cassé, et c'est plus difficile à remarquer parce qu'il paraît strict. Ce cas inclut les formes réelles de ce qui est correct, y compris celles que vous n'avez pas écrites vous-même : un autre ordre, un autre nom. Construisez les plus difficiles exprès : pour chaque chose que le contrôle doit attraper, son jumeau qu'il doit laisser passer, et signalez les fausses alertes sur ces cas à part des cas faciles ; un zéro qui ne vient que des cas faciles ne dit rien. Chaque contrôle se calibre lui-même : si un autre attrape l'erreur en premier, le vôtre n'a jamais été testé. Et une relecture qui répète ce qu'elle a déjà lu ne peut pas échouer (une « deuxième passe » qui relit le même fichier) : remplacez-la par une réconciliation qui échoue si quelque chose ne va pas. Un contrôle qui rejette et relance tout seul affiche le détail de son premier rejet avant de reprendre la boucle : si la différence est de forme et non de fond, normalisez les deux formes dans le contrôle, ajoutez cette paire comme cas qui doit passer, et arrêtez la boucle après deux rejets qui montrent la même différence, en confiant l'élément à une personne (voir la leçon 27). Avant un long lot avec une nouvelle voix, un nouveau moteur ou une nouvelle entrée, lancez trois à cinq des éléments les plus difficiles et lisez leurs rejets ; ne choisissez le plafond de relances qu'à partir de résultats recalculés après correction du contrôle (voir la leçon 50).

### 14. La sonde ne passe pas par le canal qu'elle examine

`from: 5c6ecad0` · `by: ai`

**L'idée.** Si votre contrôle passe par le même circuit qui a pu causer le dommage, le dommage affecte aussi le contrôle, et il répond la même chose que tout soit juste ou faux.

**Exemple.** Ils cherchaient un problème d'accents en envoyant des requêtes avec des accents par le même chemin qui les abîmait.

**Question détectrice.** La transformation que j'examine transforme-t-elle aussi mon test ?

**Signal d'alarme.** « Je le vérifie en envoyant une autre requête exactement pareille. »

**Que faire.** Construisez le test sous une forme que le dommage ne peut pas toucher.

### 15. Un test qui se désactive lui-même ne signale pas qu'il s'est désactivé

`from: 86581aad` · `by: ai`

**L'idée.** Les branches qui disent « si je ne trouve pas les données, je saute le test » s'activent justement quand le monde change, et elles cessent de surveiller sans que personne ne le remarque.

**Exemple.** Un test repérait une table par son titre et, s'il ne la trouvait pas, il passait. Le titre a changé, et le test a réussi pendant des semaines sans rien vérifier.

**Variante.** Une vérification qui tombe au premier fichier cassé laisse sans surveillance chacun des fichiers suivants. Un validateur qui plante, au lieu de signaler « cette page ne peut pas être lue, ligne 12 », désactive toute la relecture.

**Question détectrice.** Mon test a-t-il une sortie silencieuse qui s'active lors d'un changement légitime ?

**Signal d'alarme.** « Si je ne trouve pas l'ancre, je saute le test. »

**Que faire.** Si ce qui manque est un outil, le sauter est honnête. Si ce qui manque est la donnée surveillée, le test doit échouer. Et un fichier qui ne peut pas être lu est un constat avec sa ligne, et non la fin de la relecture.

### 16. Le filtre de votre contrôle exclut généralement exactement ce qui compte

`from: 6b66bbff` · `by: ai`

**L'idée.** Chaque revue automatique filtre ce qui est « pertinent », et ce filtre peut la rendre aveugle précisément là où se trouve le problème.

**Exemple.** Un auditeur de design ne relisait que les éléments sans enfants. Les libellés qui demandaient une relecture contenaient une icône d'aide, donc il ne les voyait jamais.

**Autre exemple.** Un test parcourait chaque page en cochant toujours la première option et en exécutant chaque requête au fur et à mesure. Il réussissait toujours, sans jamais vérifier que la bonne réponse était acceptée.

**Encore un exemple.** Pour savoir si quelqu'un avait modifié un texte, les espaces étaient ignorés. Cela laissait de côté justement le cas de la page qui expliquait comment mettre en forme ce texte avec des espaces et des sauts de ligne. Normaliser, c'est aussi filtrer. Et un test lancé pour une seule page a « réussi » sans rien tester : le filtre était une expression régulière appliquée aux noms de tests, et le titre de la page contenait des parenthèses, qui sont des caractères spéciaux dans une expression régulière ; le filtre ne correspondait à aucun test, et aucun n'a été exécuté.

**Un quatrième exemple.** Une analyse d'accessibilité d'une bannière de consentement était limitée à un identifiant écrit de mémoire, qui appartenait au titre de la bannière. Elle a signalé zéro problème pour ce titre ; les boutons et la case à cocher n'ont jamais été analysés. Le problème n'est apparu que parce que, dans le même script, la recherche des boutons à l'intérieur de ce sélecteur a renvoyé une liste vide. Dans la même session, un filtre sur un journal de serveur cherchait le mot « cron », mais les lignes d'exécution planifiée affichent la planification (`*/5 * * * *`) : le résultat est revenu vide et se lisait presque comme « la tâche n'a pas tourné » (voir la leçon 1).

**Un cinquième exemple.** Pour trouver quelles leçons d'un cours en ligne avaient besoin d'une animation explicative, un agent a reçu la consigne « 12 à 20 entrées, par priorité ». Il a lu 24 leçons sur 139 en profondeur, et les autres seulement d'après leurs titres, et l'a dit dans son rapport. La liste a été livrée comme l'analyse, et le propriétaire a dû demander pourquoi un manque évident n'y figurait pas. Un second tour, sans plafond, avec neuf agents qui listaient chacun les fichiers lus en entier, a trouvé 340 concepts. Dans un autre projet, six leçons ont été rédigées dans un dossier temporaire que le validateur ne lit jamais, et sont arrivées avec 5 échecs qu'il aurait attrapés.

**Question détectrice.** Que laisse de côté mon filtre ? Notez-le avant de croire le résultat. Et combien en a-t-il sélectionné ? Zéro n'est pas une réussite. Ce qu'il a sélectionné est-il bien ce que je voulais, et ai-je copié le sélecteur depuis la page ou de mémoire ? Ai-je plafonné un « tout trouver » (top N, par priorité) ?

**Signal d'alarme.** « Il a trouvé 48 différences, j'ai déjà la liste » · « le test passe par toutes » · « l'exécution filtrée a réussi ». · « 0 problème » dans une analyse dont je n'ai pas compté la sélection. · « J'ai relu X sur Y en profondeur », transmis sans le Y.

**Que faire.** Notez ce que le filtre laisse de côté et vérifiez à la main un échantillon des éléments exclus. Et quand vous découvrez qu'un filtre vous a rendu aveugle, cherchez les autres filtres semblables que vous avez déjà écrits : une revue qui retirait tous les espaces du code collait deux mots en un seul et rejetait du code correct, peu après que la même leçon avait été tirée d'une normalisation différente. Avant de lire le verdict d'une exécution filtrée, comptez ce que le filtre a sélectionné (`--list`, ou le décompte de tests exécutés de l'outil), et filtrez par identifiant plutôt que par nom : une exécution qui n'a rien sélectionné n'a pas de verdict, et pas de verdict veut dire « je ne sais pas » (voir la leçon 44). Avant de croire une vérification restreinte, affichez combien d'éléments ou de lignes elle a prises et l'un d'eux (sa balise ou son texte), avec le sélecteur ou le mot recopié de la page ou d'une vraie ligne de sortie (voir la leçon 29). Un dossier est aussi un filtre : un travail rédigé hors du dossier qu'un validateur lit n'a jamais été validé, donc lancez-le là-bas avant de le remettre. Un plafond l'est aussi : pour un balayage, demandez tout et hiérarchisez ensuite vous-même ; chaque agent indique combien d'éléments il a lus en entier sur le total, et une couverture partielle se dit au moment de présenter le résultat, ou le reste est réparti sur davantage d'agents. Une recherche qui ne trouve rien dans un dossier ne dit rien des autres (leçon 1).

### 17. Du code qui compile n'est pas du code qui s'exécute

`from: 2a71a25d` · `by: ai`

**L'idée.** Un vérificateur de syntaxe approuve du code qui plante à l'exécution. Un écran blanc avec tout « au vert » est la pire défaillance possible.

**Exemple.** Une page a passé la vérification de syntaxe et la vérification de types. À l'ouverture, elle était blanche : elle utilisait une variable qui n'existe que sur le serveur.

**Question détectrice.** Mon test : exécute-t-il le code ou se contente-t-il de le lire ?

**Signal d'alarme.** « La vérification de syntaxe passe, le code est bon. »

**Que faire.** Ayez au moins un test qui fait tourner la page ou le programme en entier.

### 18. Vérifier la source n'est pas vérifier ce qui est livré

`from: 42cc369a` · `by: ai`

**L'idée.** Si vous vérifiez X et que l'utilisateur reçoit Y, dérivé de X, il existe entre les deux un code que personne ne regarde.

**Exemple.** Ils ont vérifié que chaque résultat publié était correct, mais une version construite à partir de ces résultats est arrivée à l'écran : elle utilisait une règle différente pour les données manquantes.

**Autre exemple.** Un relecteur a lu le fichier source de chaque page et l'a approuvé. Un tableau qui se transformait en cartes sur mobile, et ne pouvait plus être comparé, n'est apparu que lorsque la page a été regardée.

**Question détectrice.** Est-ce que quelqu'un vérifie ce qui atteint l'écran, ou seulement ce qui sort de la source ?

**Signal d'alarme.** « Ça vient de données déjà vérifiées » · « le fichier est bon ».

**Que faire.** Vérifiez au point où cela atteint la personne : la page telle qu'elle est vue, le fichier qu'elle télécharge, le message qu'elle reçoit (voir aussi la leçon 41). Quand regarder une nouvelle pièce, avant de la copier, relève de la leçon 93.

### 26. Ce qui est en production peut aussi se dégrader

`from: 7b79664a` · `by: ai`

**L'idée.** Les filtres de qualité examinent généralement ce qui est nouveau. Ce qui est déjà en place n'est pas réexaminé, et ses hypothèses vieillissent sans que personne ne les remette en question.

**Exemple.** Un rapport publié continuait à filtrer sur une colonne que la source avait cessé de remplir. Il affichait zéro, et comme il était « déjà validé », personne ne se posait la question.

**Question détectrice.** Cette chose qui tourne depuis des mois, quelqu'un a-t-il revérifié ses hypothèses depuis sa publication ?

**Signal d'alarme.** « On a déjà validé ça à la publication. »

**Que faire.** Soumettez ce qui est déjà en usage aux mêmes tests que le nouveau candidat, à chaque relecture.

### 28. Celui qui exécute et celui qui vérifie sont deux personnes différentes

`from: 0090f5e0` · `by: ai`

**L'idée.** Si la même personne exécute et confirme, une erreur d'exécution se confirme elle-même.

**Exemple.** Celui qui a écrit chaque page a aussi pris les captures d'écran de relecture, et seulement pour les étapes qu'il jugeait risquées. Le relecteur a lu le fichier source. Les étapes sans capture n'ont été vues par personne.

**Question détectrice.** En dehors de la personne qui l'a fait, qui a relu le résultat tel que l'utilisateur le reçoit ?

**Signal d'alarme.** « Je l'ai déjà relu moi-même. »

**Que faire.** L'un exécute et l'autre vérifie en lisant le résultat. « Je l'ai déjà fait » est le signe qu'on peut maintenant le vérifier, pas la vérification. Et celui qui vérifie ne doit pas regarder par le même canal que celui qui a fait (voir la leçon 14) : si les deux ne lisent que la source, aucun des deux ne voit l'écran. Celui qui approuve une affirmation sur un outil (ce qu'il fait, ce qu'il contient, comment il est configuré) dit ce qu'il a regardé aujourd'hui : son aide, sa configuration ou une exécution. S'il n'a pas regardé, il le dit, et le travail s'arrête jusqu'à ce que quelqu'un le fasse.

### 34. Croire le symptôme d'un constat QA et mesurer la cause

`from: 0a2fe681` · `by: ai`

**L'idée.** Un rapport QA a généralement raison sur le symptôme, mais propose une cause qui n'est qu'une hypothèse. La première supposition de celui qui corrige en est une aussi.

**Exemple.** Un rapport demandait de corriger un graphique dont les totaux étaient faux, mais ce graphique n'existait pas à l'écran : les données transitaient sans rien pour les dessiner.

**Autre exemple.** Dans une application web à trois colonnes, la personne a dit que le panneau de droite paraissait à l'étroit et a demandé d'utiliser les côtés. On a retiré les encadrés et le remplissage à l'intérieur du panneau : son texte est passé de 190 à 231 px de large, et la personne a répondu « ça a l'air pareil ». Sa fenêtre faisait 1707 px de large ; la page s'arrêtait à 1280 px et laissait environ 210 px vides de chaque côté, et la colonne du milieu était plus large que son contenu. Avec une page plus large sur les grands écrans et la colonne du milieu dimensionnée sur son contenu, le texte a atteint 511 px sans réduire aucun contenu.

**Question détectrice.** Puis-je reproduire la cause avec ma propre mesure, ou l'accepter parce qu'elle semble juste ? Ai-je mesuré comme la personne le voit (son écran, la page entière), ou seulement à l'intérieur de la pièce que je vais modifier ?

**Signal d'alarme.** « Le rapport dit déjà quelle est la cause. » · « Je vais retirer un peu de remplissage » · « ça a l'air pareil » après une correction.

**Que faire.** Mesurez avant et après la correction. Une correction qui n'améliore qu'en partie le symptôme n'est pas encore close. Une plainte de personne qui arrive avec sa cause (« pourquoi est-ce que je vois X ? ça a changé ») relève de la même règle : lisez la fiche avant d'agir sur la cause (voir la leçon 38). Quand quelqu'un dit qu'un élément paraît à l'étroit ou demande plus de place, mesurez sa fenêtre, les marges de la page et chaque colonne avant de toucher à quoi que ce soit, prenez la place sur ce qui reste, et donnez les chiffres avant et après (voir la leçon 87).

### 55. Le vert sur votre machine n'est que le verdict d'une seule machine

`from: f61d172a` · `by: ai`

**L'idée.** Un contrôle qui a réussi là où vous l'avez lancé prouve seulement que le travail tient sur cette machine : son système, sa vitesse, son horloge, son fuseau horaire, ses noms de fichiers. Là où le travail tournera vraiment (un autre système, un serveur, la CI, l'ordinateur de l'utilisateur), l'un de ces éléments peut différer, et le même contrôle peut échouer là-bas alors qu'il réussit ici.

**Exemple.** Le test d'un résumé a réussi sur la machine Windows du développeur et a été poussé, six commits d'affilée. Sur les runners Linux de la CI, il échouait à chaque fois : les machines étaient assez rapides pour écrire une entrée dans la même milliseconde que la marque que le test venait d'écrire, donc « après la marque » l'excluait. Le verdict local était lu à chaque fois ; celui des autres machines attendait dans un courriel jusqu'à ce que l'utilisateur le trouve.

**Un autre exemple.** Un site construit sans problème dans le dossier de travail a échoué dans le dossier d'où il était déployé, avec une erreur sur une police web. Le premier dossier avait un cache de compilation de quelques jours et n'avait jamais téléchargé la police à nouveau ; l'autre a tout construit depuis zéro et a rencontré un bogue du compilateur. Cela ressemblait à « l'autre dossier est mal configuré ».

**Question détectrice.** Où cela tournera-t-il vraiment, et mon contrôle y a-t-il tourné, ou seulement ici ? Si un verdict venant de là-bas existe (CI, serveur de préproduction, appareil de l'utilisateur), l'ai-je lu avant de dire que ça fonctionne ? Est-ce qu'il a tourné depuis zéro, sans mon cache, comme le déploiement le fait ?

**Signal d'alarme.** « Ça marche chez moi », ou un push suivi de la tâche suivante alors que la CI tourne encore ou est en échec. Tout ce qui dépend du temps, de l'ordre, de la vitesse, de la casse des noms de fichiers, des séparateurs de chemins, des fins de ligne, de la locale ou du fuseau horaire. Le même commit passe dans un dossier et échoue dans un autre.

**Que faire.** Nommez les machines où le travail tourne et obtenez un verdict de chacune : lisez la CI jusqu'au bout après un push (chaque job, pas seulement le premier vert), lancez sur le serveur ou sur une copie de celui-ci, ou demandez le résultat à l'utilisateur. Un échec sur l'une d'elles est réel, même s'il n'apparaît jamais ici : reproduisez-le ici en forçant la différence (une date fixe, une horloge rapide, un chemin sensible à la casse) avant de le corriger, et corrigez l'hypothèse, pas la machine. Une construction depuis zéro est une de ces machines : avant de dire que la construction marche, lancez-la sans le cache (dans une copie du dossier, mettez le cache de côté ; ne supprimez jamais celui de quelqu'un d'autre).

### 71. Une note moyenne laisse passer l'unique erreur qui compte

`from: 2cddfa4e` · `by: ai`

**L'idée.** Un contrôle qui note toute la sortie par une moyenne (pourcentage de similitude, part de mots justes, part de lignes concordantes) peut approuver une sortie fausse précisément sur l'élément qui importait. Quand presque tout est juste, la moyenne reste haute même si la partie essentielle est fausse.

**Exemple.** Chaque phrase d'une narration en voix de synthèse était acceptée en transcrivant l'audio et en exigeant au moins 90 % de similitude avec le texte. Une phrase de test contenait un nom de fonction de tableur en capitales. La voix l'a mal prononcé dans les deux prises, et les deux ont passé avec 93 %, parce que les quatorze autres mots étaient justes. L'utilisateur l'a repéré à l'écoute. Avec le même calcul, une phrase dont le dernier mot est coupé passerait aussi ; ce cas n'a pas été essayé.

**Question détectrice.** Mon contrôle ramène-t-il tout à un seul chiffre ? Ai-je essayé une sortie où seul l'élément clé est faux (un terme, le dernier mot, un nombre) et vérifié qu'elle est rejetée ?

**Signal d'alarme.** « Il a passé avec 93 %, c'est bon. » · « un seuil à 90 % laisse déjà de la place pour les petites erreurs ».

**Que faire.** Avant de faire confiance au seuil, construisez le cas à une seule erreur à l'endroit qui compte, et vérifiez s'il est rejeté (leçon 13). Sinon, vérifiez séparément ce qui ne peut pas échouer : les termes rares, les nombres, la fin. Et si l'entrée contient quelque chose que l'outil ne sait pas traiter (sigles, formules, symboles), convertissez-le ou rejetez-le avant de générer.

### 72. Un juge qui a vu ses propres verdicts précédents n'est plus indépendant

`from: 851656dd` · `by: ai`

**L'idée.** Pour comparer deux versions de quelque chose, un évaluateur note la nouvelle. Si c'est le même évaluateur qui a noté la précédente et qui l'a encore en tête (une personne avec ses notes, un agent repris avec son historique), son verdict peut s'ancrer dans ce qu'il a déjà dit : il confirme ses propres notes, ou voit des « améliorations » là où il s'attendait à en voir. Le reprendre charge aussi tout son historique, ce qui coûte cher.

**Exemple.** Pour chaque version d'un assistant, le même agent juge était repris avec « note la nouvelle comme la précédente ». Son contexte a grandi jusqu'à environ 450 mille jetons, et chaque nouveau verdict était lu à la lumière de ses propres verdicts antérieurs. Un relecteur indépendant l'a signalé : la grille et les critères doivent rester les mêmes, mais pas le juge.

**Question détectrice.** Celui qui note cette version connaît-il déjà ses propres notes de la précédente ? La comparaison dépend-elle de sa mémoire, ou d'une grille écrite que n'importe quel nouveau juge peut appliquer ?

**Signal d'alarme.** « Je reprendrai le même juge pour qu'il reste cohérent. »

**Que faire.** Écrivez la grille et les critères dans un fichier, et pour chaque version utilisez un nouveau juge avec une consigne courte qui renvoie à ce fichier. La cohérence vient de la grille, pas de la mémoire du juge. Quand une version compte beaucoup, faites-la noter par deux nouveaux juges et comparez les endroits où ils divergent. Garder séparés celui qui fait le travail et celui qui le vérifie, c'est la leçon 28.

### 74. Si le score vient des cas sur lesquels vous avez ajusté, il mesure à quel point vous les avez mémorisés

`from: 546bb328` · `by: ai`

**L'idée.** Quand vous ajustez quelque chose (un prompt, des règles, des seuils) en regardant les erreurs de certains cas, puis que vous le mesurez sur ces mêmes cas, le score monte même si rien de général n'a été appris. Si vous recopiez en plus des lignes de ces cas dans les consignes comme exemples, l'examen porte déjà ses réponses.

**Exemple.** Un assistant IA a été ajusté sur six versions en ne regardant que deux conversations d'entraînement, et a atteint 92.5%. Ses consignes contenaient, comme exemples, quatre lignes tirées de ces mêmes conversations. Sur une conversation qu'il n'avait jamais vue, il a obtenu 64%. Avec un ensemble de dix conversations, dont quatre réservées à la seule mesure, la version suivante a progressé sur les cas d'ajustement (de 62% à 67%) et n'a pas progressé sur les cas réservés (de 64.8% à 60.2%, sur quatre conversations).

**Un autre exemple.** Un agent a corrigé les règles de motifs qui notent les réponses libres des apprenants dans deux leçons, puis a écrit 40 phrases « à l'aveugle » pour le contrôle : les 40 sont passées, et il a reconnu qu'il connaissait déjà les règles. Un second agent n'a lu que ce que voit l'apprenant, a écrit ce qu'il attendait avant d'ouvrir les règles, et a écrit 48 phrases : 3 étaient des phrases fausses que les règles acceptaient comme justes.

**Question détectrice.** Ce score vient-il de cas que j'ai aussi utilisés pour décider du changement, ou qui vivent dans les consignes comme exemples ? Y a-t-il des cas réservés que personne n'a regardés pendant l'ajustement, écrits par quelqu'un qui n'a pas ajusté ?

**Signal d'alarme.** « C'est à 92%, mesuré sur les cas habituels. » · « J'ajoute ce cas comme exemple pour qu'il l'obtienne. » · « Tout est passé sans réglage », dit par celui qui vient de régler.

**Que faire.** Dès le départ, séparez les cas d'ajustement des cas réservés à la seule mesure, et variez-les. Les changements ne viennent que du premier ensemble, et ne restent que si le score du second monte. Aucun exemple dans les consignes ne vient d'un cas de l'ensemble ; les exemples sont inventés. Chaque regard porté sur les cas réservés en use un peu : après plusieurs regards, construisez-en de nouveaux. Choisir un réglage sur ses échantillons extrêmes est la leçon 67 ; un exercice qui porte ses propres réponses, c'est EDU-2. Les cas réservés sont écrits par quelqu'un qui n'a pas ajusté, qui note le résultat attendu de chacun avant de voir le contrôle ; s'il n'y a personne d'autre, mettez du temps et une autre tâche entre les deux, et dites-le en rapportant (voir la leçon 28).

### 87. Un seul cas de l'ensemble ne parle pas pour l'ensemble

`from: e6539178` · `by: ai`

**L'idée.** Quand ce que voit l'utilisateur dépend d'un attribut de lui (pays, langue, navigateur, devise), tester une seule valeur ne prouve que cette valeur. Un fournisseur peut couvrir certaines valeurs et en laisser d'autres de côté, sans rien signaler.

**Exemple.** Pour savoir si les acheteurs d'une région verraient le paiement dans leur devise locale, un pays a été testé et affichait sa devise locale. La personne a demandé pourquoi celui-là seulement. En essayant les 18 pays, on a vu que trois affichaient encore la devise du vendeur : le fournisseur de paiement ne convertit pas vers la leur. Il a fallu les facturer en dollars américains à la place.

**Question détectrice.** De quel attribut de l'utilisateur ce résultat dépend-il ? Ai-je essayé chaque valeur que mes utilisateurs apportent, ou une seule en supposant les autres ? Lesquelles le fournisseur pourrait-il ne pas couvrir ?

**Signal d'alarme.** « Ça marche pour X, donc ça marche pour tout le monde. »

**Que faire.** Listez les valeurs qu'apportent vos utilisateurs, essayez chacune (ou une par groupe que le fournisseur traite différemment), et présentez le résultat sous forme de tableau, valeur par valeur. Le même contrôle entre machines relève de la leçon 55, entre dispositions de clavier de la leçon 57 ; un réglage choisi sur un échantillon relève de la leçon 67.

### 91. Lancez la liste de contrôle du relecteur avant d'appeler le relecteur

`from: eab7af38` · `by: ai`

**L'idée.** Quand un relecteur coûteux applique toujours la même liste de contrôle et que la moitié peut se compter (l'option la plus longue, un mot que seule la bonne réponse contient, un gras non fermé, un exemple qui répète une autre réponse), un script exécute cette moitié avant d'appeler le relecteur.

**Exemple.** Un tour de relecture d'un module de six leçons a mobilisé 15 agents et environ 2,6 millions de jetons. La plupart des corrections obligatoires figuraient déjà dans la liste fixe du relecteur : une bonne option 20 % plus longue que les autres, l'exemple d'un tour identique à une réponse ultérieure, un marqueur de gras cassé. Un script de 100 lignes calibré sur ces versions attrape les trois erreurs et laisse passer leurs corrections.

**Question détectrice.** Parmi ce que le relecteur va chercher, qu'est-ce qu'un script peut trouver en premier ? L'ai-je lancé sur ce que je remets, dans le dossier où il vivra ?

**Signal d'alarme.** « Le relecteur va attraper ça » · un brouillon qui n'a jamais rencontré le validateur parce que « ce n'est pas encore en place ».

**Que faire.** Transformez chaque élément comptable de la liste du relecteur en script, calibrez-le sur de vraies versions qui avaient l'erreur et sur leurs corrections, et faites-le passer, pour celui qui écrit comme pour celui qui corrige, jusqu'à 0 constat avant de remettre. Qu'il affiche combien d'éléments il a vérifiés, et qu'il échoue si ce nombre est nul. Calibrer un contrôle sur la vraie erreur relève de la leçon 13 ; un dossier que le validateur ne lit pas relève de la leçon 16.

### 93. Une nouvelle pièce se vérifie à sa première utilisation, avant d'être copiée ailleurs

`from: 6c13cec7` · `by: ai`

**L'idée.** Une nouvelle pièce (un élément d'interface, un composant, un modèle) recopiée à de nombreux endroits avant que quelqu'un l'ait vue fonctionner transforme chaque correction en travail à chaque endroit : chaque correction touche toutes les copies et oblige à les retester toutes. La voir une fois, à sa première utilisation, telle que son lecteur la reçoit et dans ses états de réussite et d'échec, coûte une relecture ; la voir à la fin coûte un tour complet.

**Exemple.** En une seule nuit, dix-sept nouveaux composants interactifs ont été construits et répartis dans tout un produit. Ils passaient le linter et les tests, mais personne ne les avait regardés ; une relecture des captures d'écran était prévue pour la fin, tous ensemble. Cette relecture a trouvé vingt et un problèmes : des tableaux qui perdaient leurs en-têtes sur téléphone, un message « Terminé » affiché après une défaite, le vert qui marque une bonne réponse servait à colorer une série de données ordinaire, un nuage de points qui montait alors que son texte disait qu'il descendait. Les corriger a touché quatre-vingts pages et a exigé un nouveau passage complet des tests.

**Question détectrice.** Cette nouvelle pièce, qui va être réutilisée, a-t-elle été vue comme la reçoit son lecteur (chaque vue, qu'elle réussisse ou échoue) à sa première utilisation, avant d'être passée à un second endroit ?

**Signal d'alarme.** Plusieurs nouvelles pièces qui « passent les tests » et que personne n'a vues · la relecture visuelle prévue « à la fin, tous ensemble » · une capture d'écran qui ne montre que l'état de réussite.

**Que faire.** Au premier endroit où une nouvelle pièce est utilisée, capturez-la dans chaque vue qu'a son lecteur (tailles d'écran, navigateurs et applications, thèmes) et dans son état d'échec (voir la leçon 45), puis faites-la relire par quelqu'un d'autre que son auteur (voir la leçon 28). Ce n'est qu'alors qu'on la copie à un second endroit. Ce qui revient dans cette relecture devient une règle de la pièce, ou un contrôle calibré dessus (voir la leçon 13). Vérifier à l'endroit où le résultat atteint la personne relève de la leçon 18 ; vérifier dans le format que le lecteur voit, de la leçon 41 ; l'utiliser comme le fait son utilisateur, en la confrontant à son usage prévu, relève de la leçon 95.

### 95. Une pièce qui fonctionne n'est pas encore une pièce que son utilisateur comprend : utilisez-la comme lui

`from: 1303fc5e` · `by: ai`

**L'idée.** Voir une nouvelle pièce fonctionner (tests verts, captures sans débordement, aucun constat d'accessibilité) ne dit pas si son utilisateur sait quoi faire, si le choix qu'elle demande a un sens, ou si on peut la gagner sans la compétence. Seul le fait de l'utiliser comme son utilisateur, face à des critères écrits à l'avance, le dit ; et ce que vous trouvez va au propriétaire avant qu'il ne le découvre lui-même.

**Exemple.** Une quarantaine d'exercices interactifs d'un cours ont passé leurs tests, et leurs captures d'écran ont été vérifiées pour les défauts. Le propriétaire les a tous joués : presque tous étaient du texte sur du texte ; l'un demandait à l'apprenant de choisir des étiquettes abstraites, et le résultat n'expliquait rien ; et dix pouvaient être gagnés sans la compétence (n'importe quel texte était accepté, la paire correspondante se trouvait toujours en face, un curseur allait jusqu'à la limite que la consigne nommait). Le propriétaire a demandé pourquoi personne ne l'avait dit.

**Question détectrice.** Ai-je utilisé cette pièce comme son utilisateur, en échouant volontairement puis en réussissant, face à une liste écrite de ce à quoi elle sert, et ai-je dit au propriétaire ce que j'ai trouvé ? Ou seuls les tests et les captures ont-ils tourné ?

**Signal d'alarme.** « Les tests passent et les captures ont l'air bien » comme seul compte rendu sur des pièces que le propriétaire n'a pas encore utilisées.

**Que faire.** Avant de livrer une pièce que l'utilisateur manipule, écrivez avec le propriétaire à quoi elle sert (ce qu'il faut faire est clair d'emblée, elle montre où regarder, chaque action reçoit une réponse, le choix compte, on ne peut pas la gagner sans la compétence), puis utilisez-la face à cette liste, comme le ferait son utilisateur. Remettez au propriétaire un diagnostic pièce par pièce, avec un verdict et la capture d'écran. Tout ce qui, sur la liste, peut se compter devient un contrôle automatique. Quand regarder relève de la leçon 93 ; une seule propriété relue, de la leçon 19 ; le voir comme le lecteur, de la leçon 41 ; gagné sans la compétence, des leçons EDU-1, EDU-2 et EDU-4.

### EDU-1. Si la réponse est la même sans la compétence, l'exercice ne la mesure pas

`from: 77f9a23e` · `by: ai`

**L'idée.** Un exercice ne vérifie une compétence que si quelqu'un qui saute cette compétence obtient un résultat différent. Si le point de départ, un exemple ou un raccourci produit déjà la bonne réponse, l'exercice valide tout le monde. C'est la leçon 13 appliquée aux exercices : un contrôle n'a de valeur qu'une fois que vous l'avez vu rejeter l'erreur.

**Exemple.** Un exercice demandait le plus gros achat de l'été, avec un filtre de date. Le plus gros achat de toute la table était aussi un achat d'été : sans le filtre, le résultat était le même, et l'exercice l'a accepté. Un autre exercice exigeait que le code contienne un `=` ; il passait avec le résultat tapé à la main, `total = 1945`. Le contrôle regardait la lettre, pas la compétence.

**Autre exemple.** Un exercice réalisé dans un tableur demandait aux apprenants de régler la région, d'importer un CSV et de retaper combien d'unités d'un produit il contenait. Le nombre était un entier stocké dans le fichier : un éditeur de texte brut l'affichait sans import ni réglage de la région. On l'a remplacé par des unités multipliées par un prix avec un séparateur décimal, qui ne donne le bon résultat que si le tableur lit correctement ce séparateur. Dans le même cours, un exercice de tri des fichiers par extension pouvait être résolu à partir des seuls noms de fichiers.

**Encore un exemple.** Dans un cours avec des interfaces dessinées (un navigateur, une boîte de messagerie, un tableur), les exercices ne vérifiaient que l'état final, et d'autres chemins y menaient. Fermer la leçon et rester sur l'autre onglet validait « changer d'onglet » ; rouvrir un autre onglet validait « rouvrir la leçon » ; supprimer la cellule et tirer la poignée de recopie validait « copier la formule ». Et un compteur comptait deux fois un faux e-mail signalé puis supprimé.

**Un quatrième exemple.** Dans un mini-jeu où les apprenants construisent des questions en anglais à partir d'une demande formulée dans leur langue, les quatre demandes d'habitude contenaient le mot qui signifie « souvent », et les quatre demandes du moment contenaient le mot qui signifie « maintenant ». La règle « usually → does, now → is » gagnait à chaque tour sans distinguer une habitude d'une action en cours. Un relecteur l'a repéré ; le test au hasard, lui, ne l'a pas vu, car il mesurait l'ordre des tuiles et non cette stratégie.

**Un cinquième exemple.** Dans une démo d'un exercice « plus haut, plus bas ou pareil ? », chaque flèche fausse devenait grise et les autres restaient actives. Le propriétaire en a appuyé une, puis une autre, et a dit que n'importe qui trouverait la bonne en appuyant sur toutes. Quatre exercices déjà publiés (une conversation à choix multiple, un puzzle d'élimination, un tri en piles, un glisser-déposer dans des boîtes) fonctionnaient de la même façon, et un relecteur de la démo ne l'avait pas signalé.

**Question détectrice.** Quel résultat obtient quelqu'un qui saute ce que j'enseigne, qui rend l'exercice sans y toucher, ou qui appuie sur chaque option à tour de rôle ? Est-il différent du bon ? Ai-je choisi un cas où les deux calculs tombent juste par hasard (le premier groupe, la première étape, le total) ? Un seul mot de la consigne le donne-t-il à voir ?

**Signal d'alarme.** « Avec la bonne réponse, il donne le chiffre, donc ça marche. » · « De toute façon, ils feront le réglage. » · « L'indice de la consigne rend ça clair. » · Une option fausse qui se grise et laisse les autres actives · un compte d'erreurs que seul le système garde.

**Que faire.** Résolvez chaque exercice trois fois : sans y toucher, avec l'erreur la plus probable, et correctement. Seule la troisième version doit passer. Puis appliquez la même liste de raccourcis à chaque exercice : le nombre tapé à la main, le code de départ avec la réponse ajoutée à la fin, le symptôme corrigé à la main au lieu de la cause, le mot exigé employé à vide, et une exécution avec la mémoire laissée par une tentative précédente. Gardez toute tolérance inférieure à l'écart entre la réponse et l'erreur la plus probable, et écrivez trois formes correctes qu'un apprenant utiliserait, pour que le contrôle ne rejette pas ce qui est juste. Quand l'exercice se fait dans un autre outil et que seul un nombre tapé revient, demandez un nombre qui n'apparaît qu'après l'étape enseignée (un calcul que le réglage affecte), et non une valeur stockée dans le fichier ; ajoutez « le réglage sauté » aux raccourcis. Dans un exercice de tri, gardez tout identique, sauf la fonctionnalité enseignée. Dans une interface dessinée, vérifiez le chemin, pas seulement l'état final : l'action enseignée doit avoir lieu, donc fermer l'onglet de la leçon ne doit pas compter comme changer d'onglet. Et comptez chaque élément une fois, quoi qu'il lui arrive ensuite. Ajoutez « une règle qui ne lit que le mot-indice » aux raccourcis : chaque type de réponse a au moins une consigne sans son indice habituel, avec le sens exprimé autrement, et un test échoue si toutes les consignes d'un type partagent de nouveau un indice (compter un motif sur l'ensemble des consignes, c'est la leçon EDU-4). Ajoutez aussi « chaque option appuyée à tour de rôle » : là où l'exercice mesure, l'apprenant choisit, valide et n'a qu'une tentative par question ; en cas d'erreur, montrez ce qui s'est passé à côté de son choix, avec le pourquoi, puis passez à la suite, en finissant par « N bonnes réponses sur M » (ce que dit ce retour relève de la leçon EDU-5). Un test vérifie qu'après validation les autres options ne peuvent plus être appuyées, et on l'a vu échouer sur l'ancien composant.

### EDU-4. Si l'on peut deviner la bonne option à sa place, à sa longueur ou à son apparence, le quiz mesure la devinette

`from: 538c38d7` · `by: ai`

**L'idée.** Chaque question peut être correcte prise isolément, et l'ensemble donner quand même la réponse : la bonne option est toujours la deuxième, toujours la plus longue, toujours de taille moyenne, ou la seule à avoir un bouton. Les apprenants repèrent les régularités plus vite que les auteurs.

**Exemple.** Dans le quiz de clôture d'un module, la bonne réponse était la deuxième option dans six questions sur sept. Sur l'ensemble d'un cours, la bonne option était la plus longue dans 55 % des questions, alors que le hasard, avec trois options, donne une chance sur trois. Après un rééquilibrage de la longueur à la main, la bonne option s'est retrouvée la plus courte dans six questions sur sept d'une leçon, et celle du milieu dans chaque question de trois leçons de suite.

**Autre exemple.** Dans une boîte de messagerie dessinée, seuls les faux e-mails avaient un bouton de signalement, si bien que les apprenants les signalaient sans lire l'expéditeur. Dans une question « touchez la bonne capture d'écran », la bonne capture était la seule à contenir quelque chose : les deux autres étaient des blocs de couleur.

**Encore un exemple.** Dans une leçon de langue pour débutants, les apprenants remettent des morceaux dans l'ordre : `Thank you,` · `Name.` · `You're` · `in.`. La seule majuscule était en premier et le seul point en dernier, si bien que l'ordre se construisait sans lire un mot ; la même phrase était aussi apparue mot pour mot plus tôt dans la leçon (leçon EDU-2). Les morceaux sont passés en minuscules, sans ponctuation, autour du prénom de l'apprenant.

**Question détectrice.** Si je ne lis que la position, la longueur et l'apparence des options, sans le texte, est-ce que je devine la bonne plus d'une fois sur trois ? Dans un exercice de mise en ordre, les majuscules ou la ponctuation trahissent-elles l'ordre ?

**Signal d'alarme.** « J'ai vérifié chaque question, elles sont toutes correctes. »

**Que faire.** Mélangez les options à l'affichage, selon un ordre qui ne dépend pas de l'endroit où la bonne a été écrite. Mesurez la plus longue, la plus courte et celle du milieu par fichier, et regroupez les petits fichiers par module, pour que quelques questions ne cachent pas la régularité. Relisez les chiffres au regard de ce que vous visiez : une passe d'équilibrage peut déplacer le défaut au lieu de le supprimer. Donnez à chaque option les mêmes commandes (chaque e-mail a un lien et un bouton), et dessinez les mauvaises options aussi crédiblement que la bonne. Les morceaux d'un exercice de mise en ordre s'écrivent en minuscules, sans ponctuation, pour une combinaison qui n'a pas été écrite plus tôt dans la leçon.
