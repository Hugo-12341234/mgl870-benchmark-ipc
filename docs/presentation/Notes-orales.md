# Script oral — séminaire MGL870

**Durée cible : 14 min 40 s**, avec environ 20 secondes de marge. Les titres et minutages servent au repérage; le paragraphe sous chaque titre est le texte à prononcer. Les résultats chiffrés sont les moyennes des cinq répétitions officielles, sauf indication contraire. Les captures Grafana montrent des runs représentatifs.

## 1. Ouverture — 0:15

Bonjour. Je vais vous présenter mon projet, qui compare quatre protocoles de communication pour une même opération d’ingestion. L’objectif est de comprendre dans quelles conditions chaque option peut être défendue par des mesures.

## 2. Sommaire — 0:20

Je vais d’abord situer la question et expliquer les quatre protocoles avec de petits exemples. Je présenterai ensuite l’application, son déploiement et la méthode expérimentale. Nous regarderons les résultats, puis ce qu’ils signifient pour une décision d’architecture, avec les limites à garder en tête.

## 3. La question — 0:30

Choisir un protocole, ce n’est pas seulement regarder la performance. Il faut aussi tenir compte des ressources, du contrat entre les services, de l’outillage et de la capacité de l’équipe à exploiter le système. Dans quel type de charge les gains justifient-ils les compromis, ou trade-offs, de chaque option? Je cherche une décision fondée sur des preuves dans un contexte défini, pas un gagnant universel.

## 4. REST et JSON-RPC — 0:30

REST organise l’interface autour de ressources et d’endpoints. Ici, on envoie les champs du tick dans un corps JSON à une route HTTP. JSON-RPC utilise aussi HTTP et JSON, mais exprime plutôt un appel de méthode : la requête porte un nom de méthode, des paramètres et un identifiant. Donc, même si les deux utilisent du JSON, leur contrat et la façon de penser l’opération ne sont pas les mêmes.

## 5. GraphQL et gRPC — 0:30

GraphQL définit un schéma et envoie une opération, souvent une mutation. Le client choisit cette opération et peut séparer le document des valeurs. gRPC part d’un contrat en Protocol Buffers qui définit méthodes et types, puis génère le code client et serveur. Ici, il utilise HTTP/2 et transmet des messages binaires. Le contrat est plus strict, mais demande un workflow de génération et des outils adaptés.

## 6. Exemple REST et JSON-RPC — 0:25

Voici deux exemples pour le même tick. En REST, l’endpoint indique où envoyer l’opération, et le body contient les champs. En JSON-RPC, on voit la méthode `ingest_tick`, ses paramètres et l’identifiant de requête. C’est la différence entre une interface orientée ressource et un remote procedure call explicite.

## 7. Exemple GraphQL et gRPC — 0:25

GraphQL envoie une mutation; ses valeurs peuvent être fournies dans des variables. Pour gRPC, le fichier `.proto` décrit la méthode et le message. Ce texte est le contrat lisible; sur le réseau, gRPC transmet une représentation binaire Protocol Buffers. Ces exemples illustrent les interfaces, pas le coût de sérialisation isolé.

## 8. L’application — 0:50

L’application est un microservice Rust qui reçoit un tick, ou un lot de ticks, puis renvoie un acquittement. J’ai construit quatre adaptateurs qui réalisent cette même opération. REST et JSON-RPC sont servis par Axum; GraphQL utilise `async-graphql`, et gRPC utilise Tonic. Il y a une précision importante pour JSON-RPC : son endpoint est une route Axum avec un handler JSON-RPC 2.0 écrit à la main. Le macro de `jsonrpsee` génère un trait typé que le handler utilise, mais le serveur HTTP de `jsonrpsee` n’est pas lancé. Après la réception et la désérialisation, les variantes appliquent le même traitement minimal.

## 9. Déploiement — 0:40

Voici le diagramme de déploiement du rapport. k6 génère la charge, et les quatre serveurs s’exécutent dans des conteneurs distincts à partir du même projet. Chaque serveur reçoit le même budget : un quart de vCPU et 512 mébioctets de mémoire. À côté du chemin mesuré, cAdvisor et `docker-metrics` exposent les ressources, Prometheus les collecte et Grafana affiche les dashboards. Cette vue aide à séparer les services évalués de l’environnement d’observabilité.

## 10. Zoom sur les services — 0:20

Le zoom montre les quatre conteneurs et leurs technologies. On compare des implémentations complètes, pas des protocoles abstraits; chaque bibliothèque a son chemin d’exécution. Le langage et le budget restent constants, mais les bibliothèques diffèrent.

## 11. Méthode — 0:40

La campagne officielle comprend cinq répétitions pour chacun de deux scénarios, donc dix runs au total. Les serveurs, l’hôte et le budget de ressources sont contrôlés, et les mêmes mesures sont collectées pour comparer les résultats. Les scripts conservent les résumés k6, les exports Prometheus et les manifestes des runs. Enfin, 75 contrôles automatisés vérifient la cohérence des artefacts et des résultats, sans échec sémantique.

## 12. Pourquoi deux scénarios? — 1:00

Le premier scénario envoie un tick par requête; le second envoie un lot de 500 ticks. Ce contraste permet d’observer deux profils différents : un petit payload où chaque appel a un coût fixe important, puis un payload plus grand où ce coût peut être amorti sur plusieurs ticks. Les 500 éléments ne sont pas présentés comme une taille universelle de production; ils forment un stress contrasté qui met en évidence des comportements différents. Deux scénarios permettaient aussi de répéter chaque test cinq fois dans le temps disponible. Avec des tailles intermédiaires, on pourrait localiser plus précisément où les résultats changent, mais cette expérience ne prétend pas mesurer ce seuil. La charge offerte monte jusqu’à 6 000 requêtes par seconde en unitaire et 500 en batch, pour chaque protocole. Ce sont des valeurs demandées au générateur, pas un débit garanti.

## 13. Observabilité — 0:45

Pour comprendre les courbes, voici comment les mesures arrivent dans Grafana. k6 suit le débit, les latences, les erreurs et les itérations qu’il n’a pas pu démarrer. Les métriques de conteneur incluent le CPU et la mémoire; Prometheus les stocke et Grafana les présente sous forme de séries temporelles. Une itération non démarrée ne signifie pas automatiquement une réponse en erreur : elle indique que le générateur n’a pas pu lancer le travail prévu. Les captures montrent la forme d’un run représentatif; pour les chiffres de synthèse, je m’appuie sur les cinq répétitions officielles.

## 14. Résultats unitaires — 1:00

Avec un tick par requête, REST sert en moyenne 3 163 requêtes par seconde. JSON-RPC suit à environ 3 058, tandis que gRPC et GraphQL se situent autour de 2 200. REST a également la meilleure p99 moyenne, à environ 1,025 seconde. Une interprétation plausible est que le chemin REST direct et le petit document JSON gardent le traitement simple. JSON-RPC ajoute son enveloppe et GraphQL doit analyser et exécuter une opération. Les coûts fixes du contrat gRPC sont aussi moins amortis quand chaque message est minuscule. Mais le benchmark ne profile pas séparément ces étapes : je présente donc ces mécanismes comme des explications possibles, pas comme des causes prouvées. Et ces p99 correspondent à une charge élevée, avec des files d’attente; ce ne sont pas des latences au repos.

## 15. Courbes Grafana — individuel — 0:35

Cette capture Grafana illustre le run individuel numéro un. On peut suivre comment le débit servi réagit pendant la montée de charge, et comment la p99 évolue lorsque le serveur approche de sa capacité. Elle aide à comprendre la dynamique dans le temps. Les valeurs de débit et de latence que je viens de donner viennent toutefois des moyennes consolidées sur cinq répétitions, pas de cette seule capture.

## 16. Résultats batch — débit — 0:55

Avec des lots de 500 ticks, le classement change. gRPC sert en moyenne environ 184 455 ticks par seconde, contre 164 073 pour REST. Cela représente à peu près 12 % de débit utile en plus. JSON-RPC atteint environ 104 489 ticks par seconde, et GraphQL environ 44 244. Ce résultat suggère que le coût fixe d’un appel pèse moins quand il est réparti sur un lot, tandis que le format binaire de gRPC peut être avantageux pour cette charge. Là encore, c’est une interprétation cohérente avec les observations, pas une mesure séparée du coût de chaque étape.

## 17. Résultats batch — p99 — 0:55

La différence est encore plus nette pour la latence de queue, mesurée ici par la p99 moyenne. gRPC est à environ 266 millisecondes; REST est à 7,59 secondes, JSON-RPC à 13,40 secondes et GraphQL à 36,42 secondes. La p99 gRPC est donc environ 28 fois plus faible que celle de REST dans ce scénario. Il faut lire ce résultat avec les itérations abandonnées : les autres variantes n’arrivent pas à démarrer tout le travail demandé, alors que gRPC suit la cible. Cela signale une saturation côté capacité, pas nécessairement des erreurs de réponse.

## 18. Courbes Grafana — batch — 0:35

Sur cette capture du run batch représentatif, le graphique de gauche montre les ticks par seconde et celui de droite la p99 dans le temps. On voit que le débit gRPC se maintient près de la cible, alors que la latence reste bien plus basse. C’est une illustration visuelle du comportement temporel. Comme pour la diapositive précédente, la courbe sert à comprendre la tendance; les valeurs chiffrées reposent sur les cinq runs.

## 19. CPU et mémoire — 0:45

Les ressources complètent l’analyse. En batch, les variantes textuelles s’approchent davantage de la limite CPU de 0,25 vCPU, tandis que gRPC tient la cadence autour de 0,20 vCPU. La mémoire reste sous 200 mébioctets pour les serveurs mesurés, avec une limite de 512 : elle n’apparaît donc pas comme le goulot d’étranglement dans cette expérience. Il n’y a pas non plus de gagnant mémoire général : l’empreinte observée varie selon le scénario. L’avantage batch de gRPC est compatible avec une meilleure efficacité CPU pour cette charge, mais sans profiling par étape, on ne peut pas attribuer précisément le gain à une seule cause.

## 20. Implications — 1:05

Ce que j’en retiens pour un ingénieur logiciel, c’est que le choix doit suivre le workload et les contraintes de l’équipe. Pour des messages unitaires de petite taille, REST est un choix défendable ici : ses performances sont les meilleures parmi les variantes mesurées, et son intégration reste familière. Pour des lots volumineux et répétitifs, sous une contrainte CPU serrée, gRPC est plus convaincant grâce à son débit et à sa p99. Il faut alors accepter les trade-offs : contrat proto, génération de code, compatibilité des clients et outillage plus spécialisé. GraphQL peut avoir du sens lorsque la flexibilité des requêtes est importante; JSON-RPC, si un appel de méthode explicite correspond au besoin. Notre scénario fixe d’ingestion ne mesure pas directement ces avantages fonctionnels. La conclusion porte donc sur cette application et ces implémentations, pas sur un classement universel des quatre technologies.

## 21. Limites — 1:00

Les limites précisent jusqu’où on peut généraliser. D’abord, deux tailles seulement sont testées : un tick et 500 ticks. On voit une différence de régime, mais pas le seuil exact. Ensuite, l’expérience utilise un seul hôte, un stack Rust particulier et une limite CPU volontairement basse. Le service fait un traitement minimal, sans persistance ni charge métier réaliste, et le générateur k6 est partagé. Le benchmark n’isole pas le coût de parsing par profiling et ne mesure pas les coûts opérationnels de l’équipe. Enfin, le handler JSON-RPC est fait maison et n’a pas passé une suite complète de conformité. Ces limites ne font pas disparaître les tendances observées; elles bornent la conclusion que l’on peut raisonnablement en tirer.

## 22. Conclusion et questions — 0:40

Ma conclusion pour ce projet est donc claire, mais conditionnelle : pour le tick unitaire, REST donne le meilleur résultat mesuré; pour un lot de 500 ticks sous contrainte CPU, gRPC sert environ 12 % de ticks en plus que REST, avec une p99 environ 28 fois plus faible. C’est une décision architecturale défendable à partir de cette expérience, pas une règle universelle. Le seuil exact entre les deux profils reste inconnu et devrait être testé si ce détail compte pour le système visé. Merci, je suis prêt à répondre à vos questions.
