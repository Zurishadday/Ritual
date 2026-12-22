# Git et processus

Ce qui s'applique quand vous sauvegardez, clôturez, transmettez ou coordonnez : commits, états, éléments en attente, travail en parallèle.

### 8. Lister les consommateurs, ne pas s'en souvenir

`from: 9aa0b62b` · `by: ai`

**L'idée.** Quand vous modifiez une donnée que d'autres lisent par son nom, la liste de ceux qui la lisent doit être écrite. La mémoire en oublie toujours un.

**Exemple.** Les libellés de trois écrans ont été mis à jour après le changement d'un modèle. Le quatrième, dont personne ne se souvenait, continuait de proposer les options de l'ancien modèle.

**Autre exemple.** En rédigeant un chapitre, on a affirmé de mémoire que le lecteur connaissait déjà trois fonctions d'un chapitre antérieur. Une recherche a montré que le chapitre n'en enseignait qu'une, et qu'un autre chapitre avait déjà expliqué le sujet présenté comme nouveau.

**Encore un exemple.** Une modification a été enregistrée avec la liste des fichiers écrite de mémoire, et l'un d'eux manquait : celui qui faisait fonctionner la nouveauté. La liste des changements en attente, relue ensuite, l'a montré. Une autre fois, un commit annonçait qu'une copie de certains fichiers était « à jour » alors que trois d'entre eux manquaient ; un autre relecteur l'a repéré.

**Un quatrième exemple.** Toute une conversation portait sur la page d'accueil d'un site. Une capture d'écran d'une liste de blocs de programme est arrivée avec « améliore ça ». La recherche du texte de la liste n'a trouvé que le fichier de la page d'un événement passé : la page d'accueil ne contenait pas ce texte, elle importait la liste depuis ce fichier. La page de l'événement a été modifiée et publiée, et la page d'accueil est restée telle quelle. La personne : « c'était pour la page d'accueil ; cet événement est terminé depuis longtemps ». Une recherche de qui importait la liste aurait tout de suite montré la page d'accueil.

**Question détectrice.** D'où vient la liste de ceux qui utilisent ceci : d'une recherche ou de ma mémoire ? Un texte que la personne désigne : quels écrans l'affichent, et duquel parle-t-on ?

**Signal d'alarme.** « J'ai déjà couvert les trois endroits où c'est utilisé » · « ils l'ont déjà vu » · « j'ai déjà tout ajouté » · Une recherche qui trouve le texte dans un seul fichier, et ce n'est pas l'écran de la conversation.

**Que faire.** Tenez une carte écrite des impacts par type de modification. Parcourez-la en entier en disant « modifié » ou « sans objet parce que… », et si la modification crée un nouveau consommateur, ajoutez-le dans la même modification. Avant de citer une source, copiez la phrase que vous affirmez à partir de cette source : ce que quelqu'un dit qu'une autre personne a fait ou vu doit aussi être vérifié. Avant d'écrire qu'une copie est « complète » ou « à jour », comparez la liste de ce qu'elle devrait contenir à la liste de ce qu'elle contient. Quand la personne désigne quelque chose (« ceci », une capture d'écran), les écrans qui importent son texte en sont les lecteurs : cherchez qui utilise le texte, pas seulement où il est écrit ; ouvrez l'écran dont parle la conversation, regardez-y l'élément avant de le modifier, et demandez lequel si deux correspondent (voir les leçons 41 et 38).

### 9. Un état vit dans plusieurs fiches : déplacez-les ensemble

`from: 24d370c2` · `by: ai`

**L'idée.** Clôturer un élément en attente implique généralement trois endroits : la liste des éléments en attente, le test qui le surveille et le document qui le décrit. Si vous en déplacez un seul, les autres le contredisent.

**Exemple.** Un élément en attente était marqué comme clos dans la liste, mais le test qui le surveillait était encore marqué « échec attendu » et le document le décrivait toujours comme ouvert. Trois endroits, trois versions.

**Autre exemple.** Une zone de texte était remplie par la dictée vocale, qui gardait le texte dans une variable à part, et le bouton d'envoi envoyait cette variable. La personne a effacé à la main la première moitié pendant qu'elle dictait encore, et tout le texte a été envoyé, partie effacée comprise. Plus tard, l'envoi vidait la zone mais pas la variable, si bien que la dictée suivante commençait par le message précédent.

**Encore un exemple.** Une boîte de question demandait s'il fallait publier un texte et affichait le brouillon enregistré comme aperçu. Le script qui publiait construisait son propre corps à partir de ce brouillon : un préfixe sur le titre, des champs que le brouillon n'avait pas. La personne aurait dit oui à un texte qui n'était pas celui qui a été publié ; un relecteur l'a repéré avant la première utilisation, et l'aperçu vient maintenant de la même fonction que celle qui publie.

**Un quatrième exemple.** Pour enregistrer trois clés d'API, une personne n'a reçu que la commande de l'environnement de préproduction. Les clés ne sont arrivées que là, et il a fallu retourner à la page du fournisseur pour les recopier pour la production.

**Question détectrice.** Quels autres endroits affirment cet état ? Nommez-les avant d'enregistrer. Et ce que j'envoie ou enregistre : vient-il de la copie que voit la personne, ou de celle gardée à part ? Une valeur que la personne me confie : combien d'endroits la reçoivent ?

**Signal d'alarme.** « Je mettrai à jour l'autre côté plus tard. » · « La variable a déjà le texte, j'envoie celle-là. » · « D'abord la préproduction, la production plus tard. »

**Que faire.** L'unité de travail est l'ensemble complet, dans la même modification. Ce qui est envoyé ou enregistré vient de ce que voit la personne, et chaque envoi ou remise à zéro vide toutes les copies d'un seul coup, en une ligne de code. Une valeur qui va à plusieurs environnements reçoit toutes les commandes des environnements ensemble, pendant que la personne a la valeur sous les yeux.

### 30. Expliquer avant d'agir, et attendre le oui

`from: a2c8ffe9` · `by: ai`

**L'idée.** Avancer vite dans la mauvaise direction n'est pas du progrès.

**Exemple.** L'arborescence de dossiers d'un projet entier a été réorganisée sans prévenir. Le changement était correct en lui-même et a été entièrement annulé, parce qu'une autre personne avait déjà décidé de cette structure pour des raisons qui ne figuraient pas dans le code.

**Autre exemple.** Une personne devait choisir entre désactiver une vérification automatique par défaut et la laisser active. La question ne donnait que les gains et désignait la vérification par son nom dans le code. Elle a dit oui : c'était fait et publié. Puis on a demandé ce que cela pouvait abîmer, et quatre explications ont encore passé avant qu'on puisse dire ce qui avait été désactivé.

**Question détectrice.** Ce bloc est-il volumineux, difficile à annuler, ou modifie-t-il quelque chose qu'une autre personne a déjà décidé ? Si oui, expliquez et attendez. Sinon, dites ce que vous allez faire et allez-y : demander la permission à chaque étape a aussi un coût. Quand je demande un oui : ai-je dit, avec leurs mots, ce qui pourrait mal tourner ?

**Signal d'alarme.** « Je sais déjà ce qu'ils veulent. » · « Option 1 (recommandée) » avec seulement ses avantages.

**Que faire.** Avant chaque grand bloc de travail, expliquez en langage simple ce que vous allez faire et pourquoi, et attendez la confirmation. Quand vous proposez des options, donnez à chacune une ligne sur ce qui pourrait mal tourner et sur la facilité à l'annuler, et nommez les choses par ce qu'elles font, pas par leur nom dans le code. Si la réponse est une question, la décision n'est pas encore prise.

### 35. Une liste de choses à faire notée en passant devient périmée

`from: 6deec922` · `by: ai`

**L'idée.** Ce que vous avez noté comme « pour plus tard » en faisant autre chose n'existe peut-être plus, ou était peut-être une décision délibérée.

**Exemple.** Une note disait « retirer le filtre par date ». Quand on s'y est enfin mis, le filtre était déjà une décision écrite de l'équipe, et le retirer a cassé un rapport.

**Question détectrice.** Ai-je vérifié cet élément aujourd'hui, ou vais-je le traiter simplement parce qu'il est écrit ?

**Signal d'alarme.** « C'était sur la liste. »

**Que faire.** Avant de traiter un élément en attente, vérifiez-le aujourd'hui et cherchez une décision écrite qui dit qu'il a été laissé ainsi volontairement.

### 40. Le journal dit ce qui reste et pourquoi, pas une chronique des erreurs

`from: 8309d6b7` · `by: ai`

**L'idée.** L'historique des modifications sert à comprendre le produit, pas à raconter les erreurs déjà résolues de celui qui a fait la modification.

**Exemple.** Un historique disait « A a été essayé et a échoué ; B a été essayé et a échoué ; C a été retenu ». Quelqu'un qui le lit des mois plus tard n'avait besoin que de C et de sa raison, et devait lire trois paragraphes pour le trouver.

**Question détectrice.** Cette ligne aide-t-elle à comprendre le produit ou à éviter de répéter une erreur, ou enregistre-t-elle simplement ce qui m'est arrivé ?

**Signal d'alarme.** « Gardons une trace de tout ce qui s'est passé. »

**Que faire.** Écrivez l'état final et sa raison. Ce qui a été essayé et a échoué n'est noté que s'il enseigne quelque chose dont quelqu'un a besoin pour ne pas le refaire.

### 47. Ce qui est travaillé en parallèle entre en collision dans ce qui est partagé

`from: ab294366` · `by: ai`

**L'idée.** Quand plusieurs personnes travaillent en même temps, chacune voit clairement sa propre partie. Ce qu'elles partagent (les tests, les données, les documents de tout le projet) combine leurs modifications : des noms qui se heurtent, des copies qui prennent du retard, des tests qui lisent le travail à moitié fini de quelqu'un d'autre. Intégrer est un travail, pas un copier-coller.

**Exemple.** Quatre personnes écrivaient chacune une partie au même moment en laissant les parties communes comme livrable. À l'intégration, deux livrables utilisaient un nom qui existait déjà dans le test partagé, et le test a cessé de tourner. Un autre test gardait une copie de ce qu'il vérifiait ; la partie avait changé, pas la copie. Un test a échoué à cause d'une image qu'une autre personne dessinait encore. Et au final, chaque partie ne pouvait pas être enregistrée séparément : les fichiers partagés portaient déjà les modifications de tout le monde.

**Autre exemple.** Deux conversations travaillaient dans le même dossier, qui partage plus que des fichiers : une seule branche active, un seul résultat de build, un seul port pour le serveur de test. Une conversation a fait passer le dossier sur une autre branche ; le commit suivant de l'autre conversation a atterri sur cette branche, et son push vers main a répondu « everything up to date » sans rien envoyer. Remettre ensuite le dossier sur main a entraîné avec lui les modifications non enregistrées de la première conversation.

**Encore un exemple.** Les tests d'une branche ont obtenu un « 404 » sur une nouvelle page qui existait pourtant. Le port de test, fixé dans la configuration, était occupé par le serveur du dossier principal, qui lançait ses propres tests ; attendre ne le libérait pas. La correction : un port que chaque dossier peut choisir avec une variable d'environnement, l'usuel restant la valeur par défaut.

**Un quatrième exemple.** Six leçons d'une même histoire ont été écrites en même temps, chaque auteur décidant de mémoire ce qu'un personnage avait ou faisait. L'un disait qu'un personnage « n'a pas de marteau » alors que la leçon précédente le faisait le chercher dans sa boîte à outils ; un autre avait un personnage trop fatigué pour ramer, et un quiz dont la bonne réponse était qu'il avait ramé. Les relecteurs ont trouvé les deux comme questions de quiz à deux réponses défendables. Dans le même genre de travail, six agents ont dessiné les illustrations d'un module en même temps, chacun inventant ses propres conventions : le contour d'un personnage est sorti en pointillés alors que la légende d'une leçon disait que les pointillés signifient une flèche. Et un nouveau cours qui réutilisait des modules d'un autre a donné à son mentor le nom d'un personnage que l'un des modules réutilisés avait déjà.

**Question détectrice.** Quelles deux parties touchent en même temps (un fichier, des faits partagés), et qui les intègre ? Mon test lit-il le travail à moitié fini de quelqu'un d'autre ? Sur quelle branche se trouve ce dossier avant le commit, et qui d'autre l'utilise ? Quelle ressource fixe (un port, une base) les copies séparées partagent-elles encore ?

**Signal d'alarme.** « Chacun a testé sa partie » · « l'échec est dans une autre partie » · « chacun touche des fichiers différents, ils ne se heurtent pas. » · « Ça échoue avec 404, mais ça se charge dans mon navigateur. » · « Chacun aura sa propre leçon, on unifiera après. »

**Que faire.** Confiez à une seule personne l'intégration de ce qui est partagé, avec une étape qui s'arrête si un nom entre en conflit. Faites lire les tests à l'original, pas à une copie. Lancez toute la suite de tests une fois que tout le monde a fini, ou sans les parties qui changent encore, et dites lesquelles ont été exclues. Enregistrez ensemble les parties qui partagent des fichiers, pour que chaque version enregistrée fonctionne en entier. Donnez à chaque session son propre dossier (`git worktree`), lisez `git status -sb` avant chaque commit, et après un push vérifiez que la branche distante contient le commit. Les dossiers séparés partagent encore ce que la configuration fixe : rendez chaque ressource fixe choisissable par une variable, avec la valeur habituelle par défaut, et quand un test échoue avec « not found », trouvez qui occupe le port avant de toucher au code (voir la leçon 27). Ce que les parties partagent sans fichier (les faits d'une histoire, une légende, les noms déjà pris) va sur une feuille écrite avant de répartir le travail : chaque auteur la lit d'abord et y ajoute ce qu'il crée, et avant d'utiliser un nom, il le cherche là et dans chaque partie empruntée (voir la leçon 6).

### 65. Une règle sur la manière de travailler n'a pas d'exception pour les petites étapes

`from: 1f76d0cd` · `by: ai`

**L'idée.** Une consigne permanente sur la manière de travailler (qui fait quoi, où cela tourne, avec quel outil) n'a pas d'exception de taille. « C'est juste une petite vérification » est exactement le cas que la règle était censée couvrir.

**Exemple.** L'utilisateur avait demandé, et cela avait été enregistré en mémoire, que tout le travail mécanique (installations, exécution de scripts, transcription) soit confié à un sous-agent au modèle moins coûteux, le modèle principal ne faisant que raisonner. Face à trois longs fichiers audio, le modèle principal a lui-même écrit et lancé un essai de transcription « pour voir ce qu'ils contenaient » ; il a échoué sur une bibliothèque manquante, a réessayé, et l'utilisateur l'a arrêté pour lui rappeler la règle.

**Question détectrice.** Avant la première commande d'une demande : existe-t-il une règle permanente (mémoire, instructions du projet, ce que l'utilisateur a dit) sur qui fait ce genre d'étape, ou sur la manière de la faire ? Est-ce que je la saute parce que l'étape est « petite » ?

**Signal d'alarme.** « Je jette d'abord un coup d'œil, et je délègue ensuite. » · « c'est trop court pour valoir la peine de déléguer ».

**Que faire.** Classez l'étape selon sa nature, pas selon sa taille : si elle est mécanique, elle suit la règle dès la première commande. Si une exception se justifie vraiment, dites-le avant de la faire et laissez l'utilisateur décider.

### 70. Une demande ouverte dérive vers ce qui est le plus facile à critiquer : le but et le périmètre vont dans la consigne

`from: c5a61b04` · `by: ai`

**L'idée.** Quand on demande à un relecteur (une personne ou un agent) « qu'est-ce qui nous manque ? » ou « où est le plus gros levier ? », il répond sur ce qui se voit ou se critique le plus facilement depuis sa place, et non sur ce que vous vouliez améliorer. Si le but n'existe que dans votre tête, le relecteur n'a aucun moyen de savoir qu'il l'a laissé de côté.

**Exemple.** Le propriétaire d'un assistant en direct pour les appels commerciaux voulait améliorer ce que dit le vendeur pendant l'appel. Quatre relectures ont été lancées avec la question ouverte « où est le plus gros levier pour vendre davantage ? ». Trois d'entre elles sont allées vers ce qui se passe avant et après l'appel (prise de rendez-vous, suivi, paiements) : des conseils valables, mais ce n'était pas ce qui était cherché. Le propriétaire l'a dit : elles portaient sur tout sauf ce que le propriétaire voulait améliorer. Un second tour, avec le périmètre écrit (« seulement ce qu'il faut dire pendant l'appel ; rien sur le tunnel de vente ni sur le suivi »), a apporté exactement ce qui manquait.

**Question détectrice.** Si ce relecteur me propose dix excellentes idées sur autre chose, ma consigne l'aurait-elle empêché ? Ai-je écrit ce qui est hors périmètre ?

**Signal d'alarme.** « Je leur laisse une liberté totale, pour qu'ils voient ce qu'on n'a pas vu. »

**Que faire.** Écrivez dans la consigne le but de la personne qui a demandé le travail, dans ses mots, plus une ligne sur ce qui est hors périmètre. Si vous voulez laisser une liberté pour trouver les angles morts, accordez-la à l'intérieur de ce périmètre, et réservez une seule ligne pour tout ce qui serait trouvé en dehors. Dire à la consigne où vit chaque fait métier relève de la leçon 6 ; un « tout trouver » devenu « top N » relève de la leçon 16.

### 76. Une approbation vaut pour la pièce pour laquelle elle a été donnée

`from: 66dc161d` · `by: ai`

**L'idée.** Le « oui » d'un responsable approuve une pièce, avec sa fonction et son public. Reprendre ce texte ou ce modèle dans une autre pièce, avec une autre fonction, ne le rend pas approuvé : demandez, ou décidez de nouveau à partir des références de cette pièce.

**Exemple.** Une page d'inscription à un cours gratuit (une page d'annonce : une seule action, pas de menu, l'expert en haut) et le titre d'une page de vente avaient été approuvés. En construisant la page d'accueil du site, les deux ont été recopiés « puisqu'ils étaient déjà approuvés ». Le responsable a refusé : l'approbation ne valait que pour la page du cours. Une page d'accueil a besoin d'une navigation, de la liste de ce que propose le site et d'un accès pour les personnes déjà inscrites.

**Question détectrice.** Ce que je réutilise : pour quelle pièce a-t-il été approuvé, et celle-ci a-t-elle la même fonction et le même public ?

**Signal d'alarme.** « Ça a déjà été approuvé. »

**Que faire.** Avant de réutiliser un texte ou un modèle approuvé, nommez la pièce pour laquelle il a été approuvé. Si la nouvelle pièce a une autre fonction, traitez la réutilisation comme une proposition : décidez à partir des références de cette pièce, et dites en une ligne ce que vous réutilisez et pourquoi. Ne demandez que ce qui appartient au responsable (données, prix, promesses).

### 92. Ce que le responsable approuve dans la conversation est noté comme tâche le jour même

`from: 2ed94491` · `by: ai`

**L'idée.** Quand le responsable dit oui à quelque chose à construire (une démo, une maquette, « oui, comme ça », la fréquence d'apparition de chaque élément), c'est un accord, pas une idée passagère. S'il n'est pas noté comme tâche, avec ce qui prouve qu'elle est terminée, le travail se conforme à ce qui a été écrit, et l'accord se perd sans que personne ait décidé de l'abandonner. Un document approuvé (un programme de cours, un plan, une norme de production) est un accord de la même façon, quel que soit le jour où il a été approuvé.

**Exemple.** Dans un tour de travail, le responsable a approuvé, à partir de démos cliquables, cinq refontes d'exercices existants dans un cours (une question à choix multiple posée par un personnage qui réagit, une prédiction présentée en grandes cartes avec un jeton, un exercice de tri sous forme de paquet de cartes, un glisser-déposer vers des boîtes, plus visuel, et un « ? » accompagné d'un exemple de la façon dont chaque jeu se joue), et a accepté que l'exercice de prédiction n'apparaisse que dans une leçon de cours sur trois. La consigne écrite ne couvrait que la réduction des leçons de cours et les nouveaux jeux. 140 leçons de cours ont été raccourcies et publiées, et le responsable a retrouvé les anciens exercices en production : aucune des cinq refontes n'avait été construite, et l'exercice de prédiction se trouvait à 81 endroits.

**Autre exemple.** Quand on a demandé ce qui venait ensuite dans un cours, la réponse est venue du journal d'avancement : valider les vidéos, prendre les photos, publier. Le programme approuvé onze jours plus tôt se terminait par un module de recherche d'emploi jamais construit, et la norme de production exigeait une lecture guidée dans chaque leçon, ce qui n'était le cas que pour 2 leçons sur 88. Le responsable a dû demander deux fois pour que cela ressorte.

**Question détectrice.** À quoi le responsable a-t-il dit oui dans cette conversation, et où est écrit chacun de ces oui comme tâche ? Avant de clore ou de publier : chacun est-il fait, ou signalé comme en attente ? Quand on demande ce qui vient ensuite : ai-je compté ce qui existe par rapport à chaque document approuvé, ou seulement lu le journal ?

**Signal d'alarme.** Une consigne ou un journal d'avancement qui ne nomme pas une chose approuvée par le responsable · un « fait » vérifié seulement contre la consigne écrite, et pas contre la conversation. · Un « ce qui vient ensuite » qui ne nomme que les points en attente du responsable.

**Que faire.** Le jour où le responsable approuve quelque chose à construire, notez-le dans le journal d'avancement comme tâche, avec la propriété qui prouve qu'elle est faite (« paiement : une seule page, carte enregistrée d'abord ; fait quand elle ressemble à la maquette approuvée à l'adresse réelle », voir la leçon 86). La consigne de celui qui construit reprend chacune de ces tâches (voir la leçon 70). Avant de publier, repassez un à un les accords de la conversation, à partir de la conversation et non de mémoire (voir la leçon 8), et marquez chacun comme fait, en attente, ou abandonné par le responsable. Un élément écrit devenu périmé relève de la leçon 35 ; ce que couvre une approbation, de la leçon 76. Quand on demande ce qui vient ensuite, listez les pièces de chaque document approuvé et comptez combien existent aujourd'hui ; ce qui manque passe en premier dans la réponse, avec la date de son approbation.

### 100. Un déploiement n'embarque que ce que contient le dossier de build : les fichiers hors git ont leur propre envoi et leur propre contrôle

`from: 795610c8` · `by: ai`

**L'idée.** Un déploiement emballe ce qui se trouve dans le dossier depuis lequel il s'exécute. Les fichiers gardés hors de git (vidéos, audio, images générées, données) vivent sur une seule machine et ont leur propre chemin d'envoi. Si personne ne les envoie ni ne les vérifie sur le site en ligne, le site part sans eux, et personne ne s'en rend compte avant qu'un utilisateur ne le voie.

**Exemple.** Un cours a été déployé, et la personne a confirmé « oui, je le vois » en ouvrant ses pages. Ses 64 vidéos n'existaient que dans le dossier d'une branche : elles n'avaient jamais été envoyées vers le stockage vidéo, et le déploiement était emballé depuis un autre dossier qui ne les contenait pas. Chaque vidéo affichait un message « bientôt disponible », et une relecture extérieure a critiqué le cours sans en avoir vu une seule.

**Question détectrice.** Qu'est-ce que l'utilisateur voit qui n'est pas dans git (vidéos, audio, images générées, données) ? Le dossier qui emballe le déploiement contient-il chacun de ces fichiers, et ai-je ouvert un exemplaire de chaque sorte sur le site en ligne, ou seulement vu les pages se charger ?

**Signal d'alarme.** « C'est en ligne » dit parce que les routes répondent 200, sans avoir lu une vidéo ni ouvert un fichier des types qui ne sont pas dans git.

**Que faire.** Avant de déployer, listez ce qui n'est pas dans git, le dossier qui le contient et la commande qui l'envoie, et vérifiez que le dossier qui emballe contient bien ces fichiers (voir les leçons 47 et 79). Après le déploiement, ouvrez une page de chaque nouveau type sur le site en ligne et confirmez que le fichier se charge, et non le message de remplacement (voir les leçons 18 et 86). Si quelque chose n'a pas été envoyé, dites-le dans le même message que celui qui annonce la mise en ligne. Un avertissement à l'étape d'emballage qui liste les pages publiées dont le fichier manque l'attrape avant que quelqu'un ne le voie.
