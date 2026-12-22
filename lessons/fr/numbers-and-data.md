# Chiffres et données

Ce qui s'applique quand vous calculez, mesurez ou affichez un nombre : tableaux de bord, rapports, modèles, indicateurs.

### 1. « Je n'ai pas pu le lire » n'est pas « il n'y a rien »

`from: 854879ca` · `by: ai`

**L'idée.** Chaque donnée a trois états : je l'ai, il n'y avait vraiment rien, et je ne sais pas. Les deux derniers se dessinent de la même façon sur un graphique, comme un zéro, alors qu'ils signifient le contraire.

**Exemple.** Une requête échoue à cause d'une autorisation expirée, et le tableau de bord affiche « 0 ventes » pour la région. Personne ne s'en étonne : un zéro a l'air d'une donnée.

**Autre exemple.** Un évaluateur IA d'appels commerciaux d'entraînement a affirmé que la personne avait inventé l'histoire d'un ancien client, et l'a notée parmi ses habitudes : « combler les vides avec une preuve qui n'existe pas ». Le client était réel ; l'histoire n'était simplement pas dans le manuel que l'évaluateur avait lu. Plus tard, un autre juge IA a signalé comme inventé un chiffre qui figurait dans le fichier de profil de la personne, fichier qu'il n'avait jamais ouvert. Dans les deux cas, la personne a dû corriger : « absent de ma référence » avait été noté comme « faux ».

**Encore un exemple.** Pour redessiner la boîte de dialogue d'envoi de fichiers d'une application dans une vidéo de tutoriel, une seule image de l'enregistrement d'écran de l'utilisateur a été vérifiée. Elle montrait une liste de fichiers récents, si bien que le script affirmait « il n'y a pas de bouton Parcourir ». Une seconde plus tard, après un clic sur un onglet, le bouton est apparu. L'agent qui dessinait les scènes l'a repéré ; sinon, la vidéo aurait enseigné un chemin qui n'existe pas.

**Un quatrième exemple.** Une boucle comptait les fichiers modifiés par chaque branche avec `git diff --name-only <base> $branch`. Une branche portait le même nom qu'un dossier ; git s'est arrêté sur « ambiguous argument: both revision and filename », personne n'a lu l'erreur, et le compte affichait « 0 fichier » pour une branche avec des travaux récents. Écrit `refs/heads/$branch --`, il donnait 17.

**Un cinquième exemple.** Une relecture citait un avis « bientôt disponible ». Seuls les textes des leçons avaient été cherchés, sans aucun résultat, et on a dit à la personne que la relecture avait vu une ancienne version. Cette phrase est écrite par le composant vidéo quand un fichier manque : la relecture avait vu exactement la version en ligne.

**Question détectrice.** Le chiffre que je m'apprête à afficher, ou le « tout va bien » que je m'apprête à croire, pourrait-il venir d'une requête échouée, d'une table vide, d'une autorisation refusée, ou d'un résultat que je n'ai pas lu en entier (voir la leçon 44) ? Et ce que je m'apprête à déclarer faux est-il vraiment absent de la source, ou seulement absent au moment où je le lis ?

**Signal d'alarme.** « Si ça échoue, je mets zéro et je passe à autre chose. » · « Ce n'est pas dans le manuel, donc c'était inventé. » · « Ça n'existe pas », d'après une seule capture d'écran · « 0 fichier modifié » sur une branche avec des commits récents. · « Ce n'est pas dans le contenu, donc ils ont vu une ancienne version. »

**Que faire.** Si la lecture échoue, affichez l'erreur sur la carte elle-même, et non un vide ou un zéro. Et un compteur qui affiche « 0 problème » n'est digne de confiance que s'il a d'abord trouvé un problème que vous aviez placé exprès. Les consignes d'un juge listent chaque source qui compte et disent quoi faire d'un fait trouvé dans aucune d'elles : le marquer « non vérifié » et demander, sans jamais le noter comme faux. Un fait que la personne confirme entre tout de suite dans la référence. Marquer ce qu'on ne sait pas au moment d'écrire, c'est la leçon 38. Avant d'affirmer qu'une chose n'est pas là, regardez toute la séquence autour de ce moment (une image toutes les demi-secondes, le journal complet, la page après son chargement) ; si vous ne le pouvez pas, écrivez « je ne l'ai pas vu à la seconde 30 », pas « ça n'existe pas » (voir la leçon 27). Dans une boucle de commandes, vérifiez le code de sortie de chaque appel, pas seulement celui du dernier, et confirmez un 0 autrement avant de lui faire confiance ; un nom qui peut désigner deux choses reçoit la clé que seule la bonne possède (leçon 2 : pour git, `refs/heads/<branch>` et `--`). Une phrase qu'on cite et qu'une recherche ne trouve pas se cherche dans tout ce qui construit ce qu'ils ont vu, code et composants compris, ou vue sur la page en ligne, avant de dire qu'ils ont vu une autre version (voir la leçon 16).

### 2. Deux choses qui portent le même nom ne sont pas la même chose

`from: 4113e719` · `by: ai`

**L'idée.** « Client actif », « date », « le chef », « le seuil » : le même mot cache souvent deux définitions. Quand deux rapports ne concordent pas, c'est presque toujours cela.

**Exemple.** « Date » peut désigner la date de l'événement, la date de chargement ou la date de la partition. Ou « le chef » : le responsable actuel de la personne, ou celui qu'elle avait au moment de ce que vous mesurez.

**Autre exemple.** Une table de campagnes contenait les dépenses de toute l'entreprise, mais le chiffre d'affaires provenait d'un échantillon d'un achat sur cent. Les deux colonnes étaient étiquetées « pesos », et le retour sur investissement sortait négatif pour chaque campagne.

**Encore un exemple.** Le coût de certains sous-agents était tiré d'un décompte de jetons présent dans le résumé de chacun, et il sortait beaucoup trop bas : ce décompte oubliait une partie de la consommation. En additionnant la consommation de chaque réponse de leurs transcriptions, on obtenait le vrai coût. Et un journal indiquait qu'un garde-fou avait laissé « 23 lignes » alors qu'il avait laissé 19 blocs.

**Un quatrième exemple.** Un script qui publie une note cherchait d'abord une note déjà publiée portant le même titre et, s'il en trouvait une, marquait la note comme envoyée et supprimait son brouillon. Deux personnes peuvent écrire le même titre : la note de quelqu'un d'autre aurait pris la place de celle-ci, et le brouillon aurait été perdu. C'est l'auteur, et non le titre, qui dit à qui elle appartient.

**Un cinquième exemple.** Six scripts de leçons affirmaient que « le portail mélange l'ordre des options ». C'était vrai pour le quiz, pas pour l'exercice de tri, qui affiche ses cartes dans l'ordre écrit, regroupées par réponse, si bien qu'on pouvait les deviner par leur position. Et l'exercice de mise en ordre prend l'ordre écrit comme réponse : des blocs recopiés mélangés depuis le script rendaient impossible de terminer pour un apprenant qui avait pourtant bien construit la phrase. Un relecteur qui a lu le code de chaque composant a trouvé les deux.

**Un sixième exemple.** Une cohorte a été répartie en deux sessions hebdomadaires, le mercredi et le samedi. La page d'accueil, les cartes d'options et le formulaire d'inscription disaient « Démarre lundi le 14 », le jour où le premier module se débloque, avec l'heure de chaque session, mais nulle part « première session : mercredi 16 / samedi 19 ». Le propriétaire a dû le signaler.

**Question détectrice.** Existe-t-il une règle vraie pour l'une des deux choses et fausse pour l'autre ? Et si je combine deux chiffres, viennent-ils du même univers, de la même échelle et de la même période ? Quand « le système » fait quelque chose : dans quel composant, et dans ses composants frères ? La date affichée est-elle celle autour de laquelle la personne organise ses projets ?

**Signal d'alarme.** « C'est la même date » · « la vue filtre déjà » · « ce sont tous les deux en pesos » · « La date de début est déjà sur la page. »

**Que faire.** Donnez à chaque variante un nom différent dans le code et à l'écran, même si c'est laid. Et avant de diviser ou de soustraire deux chiffres provenant de sources différentes, notez d'où vient chacun : si un résultat sort identique dans tous les cas (ils perdent tous, ils gagnent tous), soupçonnez l'échelle avant le métier. Quand un chiffre vient d'un champ ou d'un comptage, lisez comment il est calculé (sa documentation ou son code) et écrivez l'unité à côté du nombre : « 19 blocs », et non « 23 lignes ». Quand c'est un nom qui correspond à deux fiches (un titre, une étiquette), ajoutez une clé que seule la bonne peut avoir, comme son auteur ou son identifiant, avant d'agir sur la correspondance. Pour obtenir le chiffre d'une deuxième façon, voir la leçon 12. Une phrase sur ce que fait « le système » nomme le composant, vérifié dans son code (« le quiz mélange ; le tri non » ; voir la leçon 38). Là où une personne choisit parmi des options, chaque option affiche la date sur laquelle la personne organise ses projets (sa première session, et non le début du cours), tirée du planning sur lequel tourne le système, dans chaque endroit qui la propose (voir la leçon 8). Quand quelqu'un demande pourquoi il voit une date, lisez sa fiche avant de la modifier (voir la leçon 38).

### 3. La période en cours est toujours incomplète

`from: 23269694` · `by: ai`

**L'idée.** Un mois qui n'est pas terminé paraît toujours moins bon qu'un mois clos. Ce n'est pas une tendance : c'est le calendrier.

**Exemple.** La courbe des ventes « chute » au dernier point, qui correspond au mois qui n'est qu'à moitié écoulé.

**Question détectrice.** Ce calcul inclut-il une période qui n'est pas encore terminée ?

**Signal d'alarme.** « On voit déjà la tendance. »

**Que faire.** Arrêtez les indicateurs à la dernière période close, ou signalez la période partielle à l'écran. Et gardez les deux horloges séparées : les chiffres par groupe utilisent les mois clos ; les personnes nommément utilisent le jour en cours.

### 4. Un champ que la source écrase n'est pas un historique

`from: 89a9e01d` · `by: ai`

**L'idée.** Beaucoup de systèmes ne conservent que la valeur du jour. Si vous construisez une variable « historique » sur ce champ, vous mesurez le présent et le déguisez en passé.

**Exemple.** Le système ne garde que le dernier responsable de chaque personne. Pour les personnes parties, ce responsable reste figé, si bien que « le taux de rotation de l'équipe de chaque responsable » finit par mesurer « cette équipe n'existe plus ».

**Question détectrice.** Ce champ garde-t-il sa valeur précédente quand il change, ou la remplace-t-il ?

**Signal d'alarme.** « La colonne est là, je vais simplement l'utiliser. »

**Que faire.** Demandez à la source si la donnée est un instantané ou un historique avant de l'utiliser pour regarder en arrière.

### 5. Un résultat parfait est un avertissement, pas une victoire

`from: 44986978` · `by: ai`

**L'idée.** Si une seule variable sépare presque sans erreur les personnes parties de celles restées, elle contient très probablement le résultat lui-même.

**Exemple.** Un modèle devient soudain bien meilleur. Il s'avère qu'une variable vaut 1 pour toutes les personnes parties et 0 pour toutes celles restées, parce que la source la remplit différemment pour chaque groupe. Autre variante : le modèle apprend en quelle année quelque chose s'est produit, et non à qui cela est arrivé.

**Question détectrice.** Ma mesure de qualité pourrait-elle monter parce que le modèle devine quand quelque chose s'est produit au lieu de deviner à qui c'est arrivé ?

**Signal d'alarme.** « C'est presque parfait ! » · « ajustons pour l'année et passons à autre chose. »

**Que faire.** Testez vers l'avant : entraînez sur le passé et évaluez sur une période ultérieure. Et avant d'ajuster pour un facteur, demandez-vous si ce facteur est justement ce qui décide du résultat que vous voulez prédire.

### 12. Exécuter la requête ne prouve pas que le chiffre est juste

`from: 69c26b3f` · `by: ai`

**L'idée.** « Ça n'a pas échoué » n'est pas « c'est correct ». Comparez à quelque chose d'indépendant de votre propre calcul.

**Exemple.** Une question à choix multiples affirmait que comparer un nombre avec une chaîne de texte entre guillemets provoque une erreur. Dans certains autres moteurs, c'est le cas ; dans celui que les gens utilisaient réellement, la requête s'exécutait et renvoyait des lignes.

**Autre exemple.** Un texte expliquait correctement qu'un bloc nommé n'existe qu'à l'intérieur de sa propre requête, mais son propre exemple supposait que trois requêtes distinctes le partageaient. À l'exécution, la deuxième requête a provoqué une erreur : la table n'existait pas.

**Encore un exemple.** Chaque exemple d'une page a été exécuté, et trois phrases se sont tout de même révélées fausses : l'explication d'une option, écrite à la fin, décrivait ce que fait une ligne sans que personne ne l'ait jamais exécutée ; une règle de lecture des erreurs (« si elle dit ceci, alors il manque cela ») était contredite par une autre étape de la même page ; et l'introduction disait qu'une fonction « renvoie un résultat » alors qu'elle n'en renvoie pas.

**Un quatrième exemple.** Dans un module d'un cours de langue, cinq règles pratiques données aux apprenants, écrites de mémoire, échouaient sur des cas voisins : « entendez-vous un *n* à la fin ? » distinguait *thirteen* de *thirty*, mais *seventy-one* finit aussi par un *n* ; « une syllabe s'ajoute avec *-es* » échoue sur *nurses*, qui s'écrit avec un simple *-s*. Des relecteurs les ont trouvées, pas l'auteur.

**Question détectrice.** Qu'est-ce qui, en dehors de mon propre code, va me permettre de vérifier ce résultat ? Et pour tout ce que le texte dit que le système fait, qu'il s'agisse d'un exemple, d'une règle ou de l'explication d'une option, l'ai-je exécuté sur le vrai moteur ? Et une règle pratique que je donne à un apprenant : sur quels cas voisins l'ai-je essayée ?

**Signal d'alarme.** « Chez moi ça marche » · « ça n'a pas renvoyé d'erreur » · « c'est comme ça que ça marche, je viens de l'expliquer » · « Le repère le plus sûr, c'est… ».

**Que faire.** Recoupez avec un chiffre connu, le système source ou la période précédente. Testez dans l'environnement réel : avec ses autorisations, ses bibliothèques et la copie du code qui s'exécute réellement. Chaque affirmation sur le comportement du système est exécutée une fois avant d'être écrite, y compris celle qui apparaît au passage dans un exemple ou qui est écrite en dernier. Si l'affirmation est une règle générale (« seulement », « toujours », « jamais »), cherchez le cas qui la ferait échouer et exécutez-le aussi : « convertir en entier ne lit que les entiers » a été vérifié avec une chaîne de texte contenant des décimales, et s'est révélé faux pour un nombre à décimales. Quand vous énoncez une fraction (« cinq sur six »), nommez le tout dont elle est une fraction ; et un scénario inventé se vérifie lui aussi : la taille, l'écart et la p-value doivent être cohérents entre eux. Une règle pratique donnée à un apprenant est un contrôle qu'il fera seul : sous cette règle, écrivez trois cas voisins que vous n'avez pas utilisés pour la concevoir, et appliquez-la à chacun (voir la leçon 13).

### 36. Mesurer avant d'écrire

`from: 7f939dd3` · `by: ai`

**L'idée.** Chaque chiffre d'un document provient d'une mesure datée et sourcée, et non de la mémoire ou d'une version antérieure du document.

**Exemple.** Une explication disait qu'un bogue faisait perdre « presque un ticket sur cinq ». Mesuré, c'était plus d'un sur cinq : la phrase venait d'un calcul mental, et non des données.

**Autre exemple.** Un texte affirmait qu'un groupe de cohortes « dépassait 50 % » ; cinq des douze étaient en dessous. Dans un autre, l'illustration montrait un calcul fait à la main qui ne tombait pas juste : le pourcentage multiplié par le total ne donnait pas le nombre dessiné.

**Un troisième exemple : la portée, pas le chiffre.** Dans un cours écrit à partir d'un dossier de recherche avec des sources citées, chaque chiffre était juste et les phrases autour ne l'étaient pas : « la documentation de deux systèmes décrit trois mécanismes » alors qu'elle n'en décrivait qu'un ; « aucun article ne l'interdit » après en avoir lu deux ; une enquête qui demandait « que faites-vous pour améliorer vos chances quand vous postulez ? » racontée comme « adapte son CV à chaque offre » ; « personne ne l'a mesuré » et « il n'existe pas d'étude » alors que la recherche n'avait simplement pas trouvé d'étude ; « les guides s'accordent » sans qu'aucun guide ne figure parmi les sources. Chacune était écrite à côté de sa source ; les relecteurs les ont repérées une à une.

**Un quatrième exemple : ce que la source dit à l'encontre.** Un paragraphe de README donnait le résultat favorable d'un test, avec chaque chiffre juste, alors que le fichier de résultats auquel il renvoyait disait que, sur les totaux, il n'y avait aucune différence. Le même jour, le paragraphe a été placé en tête de page et ses chiffres ont été repris dans des images pour une publication, chaque fois sans relire le fichier. Un relecteur extérieur l'a ouvert et a qualifié le titre de survente de son propre résultat nul.

**Un cinquième exemple : un chiffre venu d'ailleurs.** Dans un cours, « la somme se chiffre en milliers » a été copiée d'une leçon jumelle qui utilisait un autre tableau ; sur le tableau de cette leçon, c'était faux. Le coût d'une génération vocale était donné comme le nombre de crédits multiplié par un prix par crédit, alors que chaque génération avait été facturée à son propre tarif. Et dans un cours, une apprenante inventée racontait son projet final avec des chiffres qui ne venaient pas des données de ce projet : celui qui avait fait le projet y verrait des nombres qui ne sont pas les siens.

**Question détectrice.** De quelles données et de quelle date viennent ce chiffre, ou cette comparaison (« plus d'un millier », « plus de la moitié », « presque tous ») ? La phrase autour d'un chiffre sourcé dit-elle plus que la source : plus large (« tous », « aucun », « seulement », « la loi »), plus certaine, ou portant sur des preuves que je n'ai pas cherchées (« personne ne l'a mesuré », « les guides s'accordent ») ? Passe-t-il sous silence ce que la source dit à l'encontre ?

**Signal d'alarme.** « C'est le chiffre qu'on avait déjà » · « ça sort à peu près ça » · « on voit bien qu'ils passent tous » · « c'est à peu près ce que dit la source » · Une affirmation déplacée vers un endroit plus visible (le haut d'une page, un graphique, une publication) sans être relue par rapport à sa source.

**Que faire.** Avant d'écrire un chiffre, mesurez-le à nouveau et notez à côté quelles données et quelle date l'ont fourni. Les mots de quantité (« presque », « plus de », « la plupart ») sont des chiffres déguisés : mesurez-les de la même façon. Et si une image contient des calculs, faites en sorte que le même script qui la dessine fasse le calcul. À côté d'une affirmation sourcée, reprenez aussi la portée de la source : qui l'a mesurée, sur quelle population, à quelle date et, pour une enquête, la question posée ; un mot absolu que la source n'a pas est retiré. Ce que vous n'avez pas trouvé se dit en votre nom (« nous n'avons trouvé aucune étude »), et une recommandation sans source se signe (« nous recommandons »). Un chiffre copié d'un texte jumeau, ou raconté par un personnage inventé, est mesuré à nouveau sur les données de ce texte ; un coût se calcule à partir du relevé de chaque élément, et non d'un tarif unique pour tous. Une recherche limitée aux « principales » et présentée comme complète relève de la leçon 16.

### 50. Si deux explications prédisent la même chose, votre exemple ne tranche pas entre elles

`from: db3075db` · `by: ai`

**L'idée.** Un exemple ne confirme votre explication que si l'explication rivale donnerait un résultat différent. Si les deux prédisent la même chose, l'exemple vous laisse croire celle qui vous est venue en premier à l'esprit.

**Exemple.** Une leçon comparait l'effet d'une hausse de cinq points sur la première étape d'un tunnel de conversion et sur sa dernière étape. La première l'emportait, et le texte disait : « elles valent plus là où il y a plus de visites ». Mais la première étape était aussi celle qui convertissait le moins, et c'était la vraie cause ; dans un tunnel où la première étape convertit mieux, c'est la dernière qui l'emporte, malgré moins de visites. Dans un autre projet, une page était accusée de mettre 2.7 s à se charger ; un test qui demandait les pages une à une passait même sans le correctif, parce que la vraie cause était quarante requêtes lancées en même temps.

**Autre exemple.** Une vidéo de démonstration générée disait « ça a marché parce que vous avez d'abord supprimé les espaces », mais aucune cellule de sa feuille d'exemple ne contenait d'espaces superflus : sans suppression, le remplacement donnait le même résultat. Un relecteur l'a signalé. Une cellule avec un espace final, qui ne correspond qu'après suppression des espaces, a fait apparaître la cause dans les données, et une assertion dans le script qui construit la démo échoue désormais si elle cesse de la montrer.

**Encore un exemple.** Le tour d'un assistant IA a pris 16 secondes au début d'un appel, et 55 à la fin. On en a accusé la conversation, envoyée en entier à chaque tour et qui grandit ; le message a été coupé en deux et le temps n'a pas bougé. Pendant le même appel, la charge de la machine avait elle aussi augmenté : un benchmark lourd utilisait son processeur. Une exécution ultérieure, avec un autre modèle et une machine plus calme, a pris un temps stable de 21 secondes, mais elle changeait deux choses à la fois : elle ne dit donc toujours pas laquelle était la cause.

**Question détectrice.** Quelle autre explication donnerait ce même résultat ? Mon exemple l'écarte-t-il ? Si l'étape à laquelle j'attribue ce résultat est sautée, celui-ci change-t-il ? Avant de corriger une cause qui grandit avec le temps : qu'est-ce qui d'autre grandit pendant le même temps ?

**Signal d'alarme.** « Les chiffres le confirment. »

**Que faire.** Avant d'enseigner ou de rapporter pourquoi quelque chose se produit, écrivez l'explication rivale et construisez un cas où les deux prédisent des résultats différents. Comparez des segments de même taille, essayez une autre taille d'exemple, et mesurez une affirmation générale sur des données simulées avant de l'écrire. Si vous ne pouvez pas les séparer, dites que l'exemple est compatible avec les deux. Quand du code construit l'exemple (une démo, un jeu de données d'exemple), laissez-y une assertion qui échoue si l'explication rivale donnerait le même résultat. Avant de corriger, mesurez en ne changeant que la variable soupçonnée (le même message, long et court, sur la machine dans le même état), notez ce qui d'autre tournait, et mesurez à nouveau après la correction (leçon 34).

### 75. Une économie mesurée dans une unité qui n'est pas celle que vous payez peut être presque nulle

`from: cf5a2f7f` · `by: ai`

**L'idée.** Quand vous calculez combien une modification fait économiser, le chiffre arrive dans l'unité que vous avez sous la main : jetons, requêtes, lignes, minutes. Mais la facture est dans une autre unité, avec des remises, des caches et des coûts fixes. Mesurée dans la mauvaise unité, une grosse économie peut devenir petite, voire un coût une fois qu'on a compté ce que coûte l'alternative.

**Exemple.** L'analyse d'une longue session avec un assistant IA a conclu : « démarrer une nouvelle session au-delà de 200 mille jetons ferait économiser 76% ». Elle valorisait chaque jeton au même prix, alors que 98.7% d'entre eux étaient des lectures de cache, que la grille tarifaire facture environ un dixième. Une nouvelle session doit aussi reconstruire le cache et relire les fichiers. Le chiffre a été repris sans vérification ; un relecteur indépendant l'a corrigé. L'économie réelle, en argent, n'a pas été mesurée.

**Question détectrice.** Dans quelle unité cela est-il réellement payé, et mon chiffre est-il dans cette unité ? Ai-je retranché ce que coûte l'alternative ?

**Signal d'alarme.** « Économise 76% des jetons » (ou des requêtes, ou des lignes) sans dire combien en argent ni dans la limite qui compte.

**Que faire.** Convertissez l'économie dans l'unité qui est payée (l'argent, la limite du forfait, le temps de la personne), avec ses remises et ses caches, et retranchez le coût de l'alternative. Si vous ne pouvez pas convertir, dites-le : « en jetons ; coût non mesuré ». Additionner un coût à partir du prix propre à chaque élément relève de la leçon 36 ; deux chiffres sur des échelles différentes, de la leçon 2.

### AI-3. Un modèle affiné apprend aussi les bords et le bruit de fond de ses exemples

`from: 381ee3d8` · `by: ai`

**L'idée.** Un modèle entraîné sur des exemples copie tout ce que ces exemples ont en commun, et pas seulement ce que vous vouliez enseigner. Si chaque extrait se termine brusquement ou porte le même bruit de fond, le modèle génère des fins brusques et ce bruit.

**Exemple.** Pour cloner une voix, les extraits d'entraînement ont été coupés 0.1 s après le dernier mot, et les enregistrements sources portaient un bruit de pièce d'environ −48 dB. Le modèle affiné terminait chaque phrase sur sa dernière syllabe (−23 dB au dernier échantillon) et mettait ce bruit dans chaque phrase, même avec une voix de référence propre. L'utilisateur l'a entendu (« ça s'arrête net ») ; la vérification automatique de la transcription disait que le texte était complet, et elle l'a manqué (une relecture d'une seule dimension, leçon 19).

**Question détectrice.** En dehors de ce que je veux enseigner, qu'ont presque tous mes exemples en commun : leur début et leur fin, leur fond sonore, leur format ? Est-ce que je veux que le modèle produise aussi cela ?

**Signal d'alarme.** « Le texte correspond, donc le jeu de données est bon. » · « le bruit est faible, le modèle apprend la voix, pas la pièce ».

**Que faire.** Mesurez dans le jeu de données les mêmes propriétés que vous exigerez de la sortie (pour l'audio : le niveau à la fin de chaque extrait, le plancher de bruit, la longueur de la queue) et imposez-les comme filtres avant l'entraînement. Si la sortie a un défaut qui n'est pas dans le code, cherchez-le d'abord dans les données.
