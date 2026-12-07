# Script oral — séminaire MGL870

**Durée cible : 14 min 40 s.** Les sections « Questions possibles » à la fin sont une aide pour la période de questions et ne font pas partie du script oral. Les résultats mentionnés sont les moyennes des cinq répétitions officielles, sauf indication contraire.

## 1. Ouverture — 0:15

Bonjour à tous, je m'appelle Hugo Vaillant, et aujourd'hui je vais vous présenter mon projet, qui compare quatre approches pour envoyer des données à un service : REST, GraphQL, JSON-RPC et gRPC.

## 2. Sommaire — 0:20

Alors voici le sommaire de ma présentation. Je vais commencer par vous parler de la question derrière mon projet et des quatre protocoles que j'ai comparés. Ensuite, on va voir l’application que j'ai créée et son déploiement. Après ça, je vais présenter mon protocole expérimental, donc ce que j'ai étudié et comment je l'ai fait. Puis, je vais vous montrer les résultats que j'ai obtenus et, finalement, leur interprétation et ce qu'il faut retenir du projet.

## 3. La question — 0:30

La question derrière mon projet, c'est : quel protocole est-ce qu'on devrait utiliser pour quelle charge? Quand je parle de charge, je parle du payload, donc des données qu'on envoie. Il y a trois dimensions principales : la performance, les ressources et l'exploitation. La performance, c'est surtout le débit et la latence. Pour les ressources, on regarde le CPU et la mémoire. Et l'exploitation, c'est à quel point c'est facile pour une équipe de maintenir la solution. Dans mon projet, je mesure surtout la performance et les ressources, parce que ce sont les dimensions qu'on peut mesurer directement. L'exploitation est importante aussi, mais elle est plus difficile à quantifier. La question en bas résume mon approche : qu'est-ce qu'une expérience contrôlée nous permet de conclure?

## 4. HTTP et JSON : deux modèles d’échange — 0:30

Je vais faire un petit survol des quatre protocoles pour nous mettre en contexte. Pour REST, on pense à une ressource et à son endpoint; on envoie une requête HTTP avec les données en JSON. Pour JSON-RPC, on utilise aussi JSON, mais on pense plutôt à appeler une méthode du serveur avec des paramètres. Les deux utilisent JSON, mais ça ne veut pas dire qu'ils ont le même contrat.

## 5. Schéma et contrat : GraphQL et gRPC — 0:30

Ensuite, on a GraphQL et gRPC. GraphQL utilise un schéma et une opération choisie par le client; dans notre cas, c'est une mutation. Pour mes expérimentations, le transport est HTTP avec un document JSON. gRPC, lui, part d'un service décrit dans un fichier `.proto`; du code est généré à partir de ce contrat, puis les messages passent par HTTP/2 et Protocol Buffers. Le fichier `.proto` est lisible; ce sont les messages transmis par gRPC qui sont encodés en binaire. Dans mon projet, je compare les implémentations complètes, pas seulement le coût de sérialisation.

## 6. Le même tick, deux enveloppes HTTP — 0:25

Maintenant, quelques exemples pour bien visualiser les différences. Les deux exemples montrent le même tick : le symbole SHOP, le prix, le volume et le timestamp. À gauche, REST envoie le JSON à un endpoint POST. À droite, JSON-RPC indique la méthode qui s'appelle `ingest_tick` et place le tick dans les paramètres. Les données restent les mêmes; c'est l'enveloppe autour qui change.

## 7. Mutation GraphQL ou méthode gRPC — 0:25

À gauche, l'extrait GraphQL montre une mutation et ses variables : le document décrit l'opération, et les valeurs sont fournies à part. À droite, l'extrait gRPC montre la méthode `IngestTick`, qui reçoit un `TickMessage` et retourne un accusé de réception, donc un `Ack`. Le fichier `.proto` décrit ce contrat.

## 8. Un même modèle, quatre adaptateurs — 0:50

Maintenant, pour mon application : j'ai fait une application Rust et, pour chaque protocole, j'ai utilisé une bibliothèque pour permettre la communication avec ce protocole. Pour REST et JSON-RPC, j'ai utilisé Axum; pour GraphQL, `async-graphql`; et pour gRPC, Tonic. Pour mes tests, le traitement demandé à chaque protocole était volontairement minimal : recevoir le payload, le désérialiser, puis accuser réception. Il n'y avait pas de logique métier ni d'opérations avec une base de données. Je voulais surtout comparer le coût du chemin de communication dans ce prototype.

## 9. Le déploiement réel du banc d’essai — 0:40

Voici une vue plus globale de mon application. Sur le diagramme de déploiement, on part de k6, qui lance les différents scénarios et envoie les requêtes vers les conteneurs de service. Il y a quatre conteneurs, un dédié à chaque protocole, construits à partir de la même image Rust. Chaque serveur a le même budget : 0,25 vCPU et 512 MiB de mémoire. En bas, on voit le monitoring et l'observabilité avec cAdvisor, Prometheus et Grafana. Je vais expliquer un peu plus tard comment les mesures arrivent dans Grafana. L'idée de cette architecture est de garder le travail du service simple et les conditions de comparaison communes.

## 10. Zoom sur les quatre services évalués — 0:20

Voici un zoom sur les quatre conteneurs du diagramme. On voit qu'on a un conteneur par protocole, avec les mêmes ressources pour chacun. On garde donc le déploiement aussi semblable que possible pendant qu'on compare les interfaces.

## 11. Ce qui reste constant dans la comparaison — 0:40

En résumé, on garde le même modèle, le même traitement et le même budget pour les quatre protocoles. J'ai répété les tests cinq fois pour chacun des deux scénarios, pour voir si les résultats se répètent. Ça rend la comparaison plus solide dans les conditions testées, sans vouloir dire que les résultats s'appliquent automatiquement à tous les environnements.

## 12. Deux charges, deux questions différentes — 1:00

Maintenant, les scénarios que j'ai testés. J'ai comparé un scénario unitaire et un scénario en batch. Pour le scénario unitaire, il y a un seul tick par requête, et k6 augmente la charge jusqu'à 6 000 requêtes par seconde. Pour le scénario batch, il y a 500 ticks par requête, et k6 monte jusqu'à 500 requêtes batch par seconde. Comme chaque requête contient 500 ticks, cette cible correspond à 250 000 ticks par seconde pendant le plateau. Le premier scénario représente des échanges individuels avec un petit payload. Le deuxième teste un payload beaucoup plus lourd, pour voir ce qui arrive quand on regroupe beaucoup de données dans chaque requête. Le lot de 500 est un contraste expérimental, pas une taille universelle de production. Et les chiffres montrés ici sont les cadences demandées à k6 : certains protocoles ne réussissent pas à suivre toute la charge.

## 13. Comment les mesures arrivent à Grafana — 0:45

Maintenant, comment les mesures arrivent à Grafana, et qu'est-ce qu'on mesure? k6 mesure le débit, la latence et les itérations, puis envoie ses métriques à Prometheus. Prometheus collecte et conserve les données; Grafana les interroge pour afficher les dashboards. J'ai aussi utilisé cAdvisor et `docker-metrics` pour obtenir les données de CPU, de mémoire et de réseau des conteneurs. Ces métriques sont également envoyées à Prometheus. On peut donc mettre en regard les mesures de performance venant de k6 et les ressources matérielles des conteneurs. Les dashboards montrent les courbes des runs; les chiffres consolidés que je vais citer viennent des cinq répétitions.

## 14. Un tick par requête : débit moyen — 1:00

Voici les résultats de performance pour le scénario unitaire, avec un tick par requête. On voit les débits moyens des cinq runs. REST arrive en tête avec environ 3 164 requêtes par seconde; JSON-RPC est proche. gRPC et GraphQL sont autour de 2 200 requêtes par seconde. REST a aussi la meilleure p99 moyenne, à environ 1,025 seconde. La p99, c'est le temps sous lequel 99 % des requêtes sont terminées; elle permet donc de voir ce qui arrive aux réponses les plus lentes.

## 15. Ce que montre le run individuel dans Grafana — 0:35

Alors avant c'était juste les moyennes, maintenant on peut voir vraiment l'exécution des tests au fil du temps, donc voici 2 dashboards qui montrent les requêtes par seconde soutenues et le p99 de latence. Donc on voit ici à gauche que GraphQL et gRPC n'ont pas réussi à se rendre à 3 000 requêtes par seconde, il y a eu trop de congestion dans leur serveur. Et on voit logiquement que leur latence a explosé jusqu'à plus de 3 secondes pour le p99. On voit vraiment que REST était le meilleur protocole, mais que même lui n'a pas réussi à se rendre à 6 000 requêtes par seconde, et sa latence a elle aussi commencé à augmenter exponentiellement, mais c'est quand même beaucoup moins pire que les autres. Ce que ça nous montre, c'est que pour des conteneurs avec une limite plus basse, quand le payload est super faible, gRPC performe mal parce qu'il doit utiliser HTTP/2 qui est plus lourd, et le payload est trop petit pour que l'avantage de Protobuf puisse compenser. Alors que REST, qui passe par un chemin HTTP beaucoup plus direct, peut soutenir un débit beaucoup plus élevé parce que le payload est presque vide, donc la désérialisation n'est pas très longue.

## 16. Lots de 500 : débit utile moyen — 0:55

Pour le scénario batch, les résultats changent. C'est gRPC qui atteint le plus grand débit utile moyen, avec environ 184 500 ticks par seconde. REST arrive deuxième avec environ 164 100 ticks par seconde. L'écart est d'environ 12 %. JSON-RPC et GraphQL restent derrière dans cette charge. Le résultat important, c'est que le classement qu'on a vu avec un tick par requête ne reste pas le même quand on envoie des lots de 500.

## 17. Lots de 500 : l’écart de p99 est marqué — 0:55

Pour les moyennes de latence maintenant, c'est là qu'on remarque l'immense avantage de gRPC, qui réussit à maintenir 266 millisecondes en moyenne. Alors que les trois autres ont des latences horribles, surtout GraphQL avec 36 secondes; il a eu un gros goulot d'étranglement avec l'augmentation du débit pour un gros payload. Donc gRPC était juste 12 % meilleur que REST pour le nombre de requêtes, mais pour la latence c'est 28 fois plus rapide.

## 18. Ce que montre le run batch dans Grafana — 0:35

Voici les dashboards pour mon scénario batch. Donc on peut voir, comme je l'ai mentionné, que gRPC a réussi à soutenir le maximum de 250 000 ticks par seconde sans aucun problème, alors que les trois autres protocoles ont, à un moment donné, arrêté d'être capables de suivre le rythme. Et pour la latence, c'est vraiment marquant aussi. L'avantage de Protobuf ici, on peut bien le voir : Protobuf permet à gRPC de désérialiser beaucoup plus rapidement et efficacement. Pour REST et JSON-RPC, le fait de devoir désérialiser d'immenses payloads a fini par saturer leur conteneur. Et pour GraphQL, le fait de devoir valider les requêtes contre le schéma, c'est beaucoup trop pour le CPU et ça a saturé presque instantanément.

## 19. Le CPU contraint; la mémoire reste loin de sa limite — 0:45

Voici justement mes dashboards pour les ressources matérielles du scénario batch. Donc on peut voir que gRPC, c'est le seul protocole qui n'a pas saturé le CPU de son conteneur, alors que GraphQL en vert, on voit que la demande sur le CPU était beaucoup trop grosse dès le début. Côté mémoire, tout le monde est resté en dessous du budget de 512 MiB, donc la mémoire n'a été saturée dans aucun cas; le problème, c'était vraiment le CPU.

## 20. Ce que l’ingénieur peut en retenir — 1:05

Donc qu'est-ce qu'on doit retenir de tous ces résultats? La conclusion la plus évidente, c'est qu'il n'y a pas un protocole qui est définitivement meilleur que les autres. Ça va toujours dépendre de nos besoins. Selon mes expérimentations, pour les échanges simples, donc quand le payload est très léger et très simple, REST est définitivement la meilleure option, parce qu'en plus d'avoir obtenu les meilleurs résultats de performance, REST est un protocole très simple à maintenir. Tout le monde est familier avec REST, et ses outils sont très simples. Quand on a au contraire un payload très volumineux, gRPC est clairement le protocole à considérer si le débit et la latence sont prioritaires. Oui, la maintenance peut être un peu plus complexe, mais avec les résultats qu'on a vus, c'est vraiment de loin la meilleure option, donc ça vaut grandement la peine. Et c'est sûr que JSON-RPC et GraphQL, dans les deux scénarios, n'ont pas très bien performé, mais ça ne veut pas du tout dire qu'il ne faut jamais les utiliser. Encore une fois, ça dépend du contexte. Si la priorité, c'est la flexibilité des requêtes ou si les appels explicites de méthodes répondent à un besoin réel, alors c'est peut-être mieux de les utiliser, même s'ils n'auront pas nécessairement les meilleurs résultats de performance.

## 21. Ce que l’expérience ne permet pas de trancher — 1:00

Alors, qu'est-ce que mon expérience ne permet pas de trancher? On a quelques limites, évidemment. On n'a testé que deux tailles, 1 tick et 500 ticks : on voit clairement un changement des résultats entre les deux scénarios, mais c'est difficile d'établir un seuil exact à partir d'une taille précise où gRPC devient meilleur. On n'a aussi qu'un hôte et un stack Rust, donc pas de généralisation automatique. La charge était synthétique, dans un environnement de test contrôlé; il y aurait sûrement des différences dans une vraie application en production avec une base de données et de la logique métier. Et finalement, les causes ne sont pas isolées, mais c'est assez simple de comprendre pourquoi on a obtenu ces résultats en regardant comment chaque protocole fonctionne.

## 22. La conclusion de ce benchmark — 0:40

Alors en conclusion, pour les petits échanges, REST reste probablement la meilleure option : il avait environ 3 164 requêtes par seconde et le meilleur p99 moyen. Mais pour les lots de 500, avec des contraintes CPU, gRPC atteint environ 184 500 ticks par seconde, soit 12 % de plus que REST, avec une p99 environ 28 fois plus faible. Par contre, ça ne veut pas nécessairement dire qu'il faut toujours utiliser ces protocoles de cette façon. En ingénierie logicielle, vous le savez probablement bien, mais le bon choix dépend toujours du besoin réel et du contexte. Merci de m'avoir écouté.

---

# Questions possibles

Ces réponses sont des notes de préparation, pas un texte à lire pendant les diapositives. L'idée est de retenir le raisonnement et de répondre naturellement.

## 1. Pourquoi avoir comparé ces quatre protocoles?

Ils représentent des façons différentes de décrire un échange entre services. REST utilise une interface orientée ressources; JSON-RPC exprime un appel de méthode; GraphQL laisse le client choisir une opération définie par un schéma; gRPC utilise un contrat typé et des messages Protocol Buffers. Les comparer permet de voir si le choix dépend du volume de données envoyé. Le projet ne cherche pas à tester tous les protocoles possibles ni à déclarer un gagnant universel.

## 2. Pourquoi un tick et un lot de 500?

Un tick seul représente un payload très petit, où chaque requête porte ses propres coûts fixes. Un lot de 500 crée un contraste important : une requête transporte beaucoup plus de données, ce qui peut changer le poids relatif du transport et du décodage. La campagne et son temps d'exécution permettaient cinq répétitions pour chacune de ces deux tailles. Ce choix ne révèle pas le point exact où le classement change; il faudrait ajouter des lots intermédiaires, par exemple 10, 50, 100 et 250 ticks.

## 3. Que veut dire 500 requêtes batch par seconde?

Chaque requête batch contient 500 ticks. La cadence demandée au plateau est donc 500 × 500, soit 250 000 ticks par seconde et par protocole. C'est une cible de charge, pas une promesse de débit servi. Les moyennes batch du tableau couvrent aussi les phases de montée en charge, donc elles ne sont pas égales au débit du plateau.

## 4. Est-ce que gRPC a vraiment tenu 250 000 ticks par seconde?

La cible au plateau correspond bien à 250 000 ticks/s, et le dashboard du run représentatif montre gRPC près de cette cible pendant le plateau. La moyenne sur l'ensemble des cinq runs et toute la durée du profil est plus basse, environ 184 455 ticks/s, parce qu'elle inclut les rampes et les périodes avant le plateau. Le pic moyen rapporté est d'environ 251 797 ticks/s. Je distingue donc la cible, le comportement du plateau et la moyenne consolidée; je ne dirais pas que gRPC a soutenu 250 000 ticks/s pendant toute l'expérience.

## 5. Pourquoi dire que gRPC est meilleur en batch si sa moyenne n'est pas 250 000 ticks/s?

Parce que la comparaison porte sur les quatre protocoles sous le même profil. gRPC a la plus grande moyenne consolidée, environ 184 455 ticks/s, contre environ 164 073 pour REST, 104 489 pour JSON-RPC et 44 244 pour GraphQL. Son débit au plateau du run représentatif se rapproche aussi de la cible. Ça soutient une conclusion favorable à gRPC dans ce scénario, mais pas l'affirmation qu'il a suivi chaque itération pendant toute la campagne.

## 6. Si le taux d'erreur est zéro, pourquoi parler de saturation ou d'itérations manquées?

Ce sont deux mesures différentes. Le taux d'erreur concerne les requêtes qui ont effectivement été lancées et qui ont reçu une réponse invalide ou en échec. Les itérations abandonnées sont des opérations que k6 n'a pas réussi à démarrer au rythme demandé. Les résultats officiels ont zéro erreur applicative rapportée, mais environ 31 à 35 % des itérations batch planifiées sont abandonnées au niveau du test. Il faut donc éviter de dire que les quatre services ont servi toute la charge demandée.

## 7. Pourquoi REST est-il devant avec un tick, puis gRPC avec 500?

Les résultats montrent cette inversion, mais l'expérience n'a pas mesuré séparément le coût de chaque étape. Une explication plausible est que le coût par appel et les bibliothèques pèsent relativement plus quand le message est minuscule, tandis qu'un grand lot rend les coûts de traitement des données plus importants et peut favoriser le format binaire de gRPC. Les mesures CPU sont compatibles avec cette explication. Pour la prouver, il faudrait profiler les étapes de transport, de parsing et de désérialisation séparément.

## 8. Est-ce que le benchmark prouve que Protocol Buffers est la cause du gain?

Non. Le résultat est celui de l'implémentation gRPC complète dans ce projet : protocole, bibliothèque, encodage, décodage et serveur. Les messages binaires peuvent contribuer au résultat, mais le benchmark n'a pas isolé leur effet. Je peux dire que le résultat est compatible avec cette hypothèse, pas que la causalité est démontrée.

## 9. Pourquoi GraphQL est-il beaucoup plus lent dans le scénario batch?

On observe un débit batch plus faible et une p99 plus élevée pour l'implémentation GraphQL testée. Le traitement d'une mutation GraphQL et les étapes de parsing/exécution peuvent contribuer, surtout avec une charge soutenue. Mais je n'ai pas mesuré séparément le temps de validation du schéma ou le coût du moteur GraphQL. Donc je ne peux pas affirmer que la validation du schéma, à elle seule, explique le résultat.

## 10. Est-ce que REST est le meilleur protocole pour les petits messages?

Dans cette expérience et avec ces implémentations, oui : REST a le meilleur débit moyen et le meilleur p99 moyen dans le scénario unitaire. Je ne dirais pas que REST est toujours le meilleur. Le résultat ne mesure pas tous les besoins fonctionnels, tous les frameworks, ni tous les environnements. « Le meilleur dans le scénario testé » est plus précis que « le meilleur en général ».

## 11. Est-ce que GraphQL et JSON-RPC sont de mauvais choix?

Non. Ils ont obtenu des résultats de performance plus faibles dans ces scénarios d'ingestion fixes, mais le benchmark n'évalue pas tous leurs avantages. GraphQL peut être utile quand les clients ont besoin de choisir les données ou les opérations. JSON-RPC peut être adapté quand un modèle d'appel de méthode explicite correspond au besoin. Le bon choix dépend aussi des contrats, des outils, des clients et des exigences de l'application.

## 12. Pourquoi ne pas avoir une vraie base de données et de la logique métier?

Le but était de réduire les variables qui pourraient masquer les coûts de communication. Une base de données ajouterait notamment des attentes d'entrée-sortie; une logique métier ajouterait un autre coût de calcul. Mais cela limite la portée du résultat : on mesure un prototype d'ingestion minimal, et pas le temps de réponse d'un système complet en production. Une suite de tests plus réaliste serait une prochaine étape.

## 13. Pourquoi imposer une limite de 0,25 vCPU et 512 MiB?

Le budget identique rend les différences plus visibles sous une contrainte commune et permet d'observer les ressources. Ce n'est pas présenté comme le budget typique de tous les systèmes de production. Les résultats répondent à la question « que voit-on dans cet environnement contraint? »; avec une autre limite, le classement ou l'importance des écarts pourrait changer.

## 14. La mémoire a-t-elle influencé les résultats?

Pas comme goulot visible dans cette campagne. Les serveurs restent sous 200 MiB pour une limite de 512 MiB. C'est une conclusion utile : la mémoire n'a pas été saturée dans les mesures disponibles. Le CPU semble plus contraignant dans le scénario batch, mais l'expérience ne prouve pas qu'il explique à lui seul tout l'écart de performance.

## 15. Pourquoi cinq répétitions? Est-ce suffisant statistiquement?

Cinq répétitions permettent de comparer si une tendance se répète et de calculer des moyennes et des variations entre runs. Elles ne suffisent pas à établir une preuve statistique générale ou à exclure toutes les variations de l'environnement. Les résultats doivent être présentés comme une tendance reproductible dans cette campagne, pas comme une garantie universelle. La p99 de gRPC en batch varie particulièrement entre les runs, ce qui mérite de rester prudent sur sa valeur exacte.

## 16. Que signifie p99?

La p99 est le temps de réponse sous lequel 99 % des requêtes mesurées terminent; le dernier 1 % prend plus longtemps. Elle aide à repérer les longues attentes que la moyenne ou la médiane peuvent cacher. Dans cette expérience, la p99 élevée est mesurée sous forte charge et reflète notamment les files d'attente possibles; ce n'est pas la latence au repos.

## 17. Est-ce que la comparaison isole vraiment les protocoles?

Elle contrôle plusieurs facteurs importants : même langage, même modèle, même traitement, même image, mêmes limites et mêmes profils de charge. Mais elle compare des implémentations concrètes, avec des bibliothèques différentes. Elle n'isole pas le coût abstrait du protocole de celui des bibliothèques, du serveur, de l'hôte ou du générateur. C'est pourquoi la conclusion porte sur les implémentations et les conditions de ce prototype.

## 18. Pourquoi utiliser un conteneur par protocole?

Cela permet d'appliquer et de mesurer une limite de ressources distincte pour chaque variante, tout en réutilisant la même image Rust et le même artefact. Chaque conteneur est la cible du scénario correspondant. Ce choix aide à garder le déploiement symétrique, même si les résultats ne représentent pas nécessairement quatre images de production optimisées indépendamment.

## 19. Les résultats viennent-ils directement de Grafana?

Grafana sert à visualiser les séries temporelles et à comparer le comportement au fil d'un run. Les moyennes consolidées viennent des résumés k6 et des données collectées pour la campagne; les captures Grafana illustrent des runs représentatifs. C'est pour ça que les captures aident à comprendre la tendance, mais qu'elles ne remplacent pas les données consolidées.

## 20. Quelle serait la prochaine expérience à faire?

Je testerais d'abord plusieurs tailles intermédiaires entre 1 et 500 ticks pour mieux localiser le changement de régime. Je vérifierais aussi séparément que le générateur peut fournir la charge visée, puis je profilerais les étapes de traitement pour tester les explications concernant le transport et la désérialisation. Enfin, je répéterais la comparaison avec une charge applicative plus réaliste et sur une autre plateforme pour mesurer jusqu'où les tendances se généralisent.
