# Script oral — séminaire MGL870

**Durée cible : 14 min 40 s**, avec environ 20 secondes de marge. Les titres et minutages servent au repérage; le texte sous chaque titre est le script à prononcer. Les résultats chiffrés sont les moyennes des cinq répétitions officielles, sauf indication contraire. Les captures Grafana montrent des runs représentatifs.

## 1. Ouverture — 0:15

Bonjour. Cette présentation compare quatre protocoles utilisés pour envoyer des données à un service : REST, GraphQL, JSON-RPC et gRPC. Comme le sous-titre l’indique, c’est une étude expérimentale sur l’ingestion. Je vais vous montrer ce qui change quand on envoie un tick à la fois, puis un lot de 500.

## 2. Sommaire — 0:20

Le sommaire donne le chemin qu’on va suivre. D’abord, la question et les protocoles. Ensuite, l’application et son déploiement. Puis, les scénarios et les mesures. Enfin, les résultats, ce qu’on peut en retenir et les limites. Je vais suivre cet ordre pour qu’on puisse relier chaque résultat à la façon dont il a été obtenu.

## 3. La question — 0:30

La diapo présente trois dimensions : performance, ressources et exploitation. La performance, c’est le débit et la latence. Les ressources, c’est le CPU et la mémoire. L’exploitation, ce sont les contrats et les outils à maintenir. Le projet mesure surtout les deux premières, puis s’en sert pour éclairer un choix d’architecture. La question en bas résume l’approche : qu’est-ce qu’on peut réellement conclure à partir d’une expérience contrôlée?

## 4. HTTP et JSON : deux modèles d’échange — 0:30

Regardons les deux blocs. Pour REST, on pense à une ressource et à son endpoint; on envoie une requête HTTP avec les données en JSON. Pour JSON-RPC, on pense plutôt à une méthode, avec des paramètres. Les deux utilisent ici JSON, mais, comme le rappelle la phrase au bas de la diapo, un format commun ne signifie pas un contrat identique.

## 5. Schéma et contrat : GraphQL et gRPC — 0:30

Les deux blocs présentent des échanges plus structurés, mais pas de la même façon. GraphQL utilise un schéma et une opération choisie par le client; ici, le transport est HTTP avec un document JSON. gRPC part d’un service décrit dans un fichier `.proto`; le code est généré à partir de ce contrat, puis les messages passent par HTTP/2 et Protocol Buffers. La phrase en bas est à retenir : le benchmark compare les implémentations complètes, pas le coût de sérialisation isolément.

## 6. Le même tick, deux enveloppes HTTP — 0:25

Les deux exemples montrent le même tick : le symbole `SHOP`, le prix, le volume et l’horodatage. À gauche, REST envoie le JSON à `POST /api/ticks`. À droite, JSON-RPC indique la méthode `ingest_tick` et place le tick dans les paramètres. Les données restent les mêmes; c’est l’enveloppe autour qui change.

## 7. Mutation GraphQL ou méthode gRPC — 0:25

À gauche, l’extrait GraphQL montre une mutation et ses variables : le document décrit l’opération, et les valeurs sont fournies à part. À droite, l’extrait gRPC montre la méthode `IngestTick`, qui reçoit un `TickMessage` et retourne un accusé de réception, `Ack`. Le fichier `.proto` décrit ce contrat. Comme le sous-titre le précise, les exemples montrent ce que le client doit connaître; ils ne prétendent pas afficher les octets transmis.

## 8. Un même modèle, quatre adaptateurs — 0:50

En haut, la diapo rassemble les quatre adaptateurs : REST, JSON-RPC, GraphQL et gRPC, chacun avec sa technologie. Ils réalisent la même opération d’ingestion. Le parcours au centre est volontairement simple : recevoir, désérialiser, acquitter. En bas, on voit les quatre champs d’un tick. Le prototype ne fait pas de calcul financier et ne sauvegarde pas les données; il permet de comparer plus directement la réception et le décodage.

## 9. Le déploiement réel du banc d’essai — 0:40

Voici le diagramme UML du déploiement, repris du rapport. En suivant le schéma, k6 lance les scénarios et envoie les requêtes vers les conteneurs de service; les réponses retournent au générateur. Le bloc à droite résume les conditions communes : même image Rust, et un budget de 0,25 vCPU et 512 MiB par serveur. La supervision est représentée dans le diagramme aussi; je vais détailler son parcours à la diapo 13.

## 10. Zoom sur les quatre services évalués — 0:20

Ce zoom reprend la partie du diagramme qui contient les services. Le bandeau rappelle les trois éléments à comparer : une image Rust commune, quatre conteneurs et le même budget CPU et mémoire. Autrement dit, on garde le déploiement aussi semblable que possible pendant qu’on compare les interfaces.

## 11. Ce qui reste constant dans la comparaison — 0:40

Les quatre repères numérotés montrent ce qui reste commun : même modèle de tick, même traitement, même budget et cinq runs par scénario. Le bas de la diapo ajoute le même hôte et la même campagne instrumentée. Ce cadre commun rend les résultats plus comparables; il ne veut pas dire que l’expérience représente tous les environnements possibles.

## 12. Deux charges, deux questions différentes — 1:00

La diapo met les deux scénarios côte à côte. À gauche, le scénario unitaire : un tick par requête, avec une montée jusqu’à 6 000 requêtes par seconde. À droite, le scénario batch : 500 ticks par requête, jusqu’à 500 requêtes batch par seconde. Le premier représente des échanges individuels; le second teste un lot plus lourd, où le coût d’un appel peut être réparti sur davantage de données. Le lot de 500 crée un contraste net, mais ce n’est pas une taille universelle. Et comme le sous-titre l’indique, les cadences sont demandées au générateur; elles ne sont pas forcément atteintes.

## 13. Comment les mesures arrivent à Grafana — 0:45

La diapo sépare le parcours en deux lignes. En haut, k6 mesure le débit, la latence et les itérations; Prometheus collecte et conserve ces séries; Grafana permet de les lire dans le temps. En bas, cAdvisor et `docker-metrics` fournissent les données CPU, mémoire et réseau des conteneurs, qui sont aussi envoyées à Prometheus. Les captures suivantes illustrent des runs représentatifs; les chiffres cités viennent des cinq répétitions.

## 14. Un tick par requête : débit moyen — 1:00

Les quatre valeurs au centre sont les débits moyens des cinq runs. REST arrive à environ 3 164 requêtes par seconde; JSON-RPC est proche, à 3 058. gRPC et GraphQL sont autour de 2 200. La phrase au bas de la diapo ajoute la latence : REST a aussi le meilleur p99 moyen, à environ 1,025 seconde. La p99 représente les réponses les plus lentes; sous une charge élevée, elle peut augmenter fortement même si beaucoup de réponses sont plus rapides.

## 15. Ce que montre le run individuel dans Grafana — 0:35

Regardons les deux graphiques. À gauche, le débit servi suit la montée de charge; à droite, la p99 montre l’évolution des temps de réponse. On voit ainsi comment le système réagit au fil du test, plutôt que de regarder seulement les moyennes de la diapo précédente. La légende précise qu’il s’agit du run représentatif numéro un, pas d’une moyenne des cinq runs.

## 16. Lots de 500 : débit utile moyen — 0:55

Ici, on compare les ticks reçus par seconde. gRPC est en tête à environ 184 500 ticks/s. REST suit à 164 100; la diapo résume l’écart à environ 12 %. JSON-RPC atteint environ 104 500 et GraphQL environ 44 200. Ces nombres sont les moyennes des cinq runs. Le point important est que le classement change entre le tick unitaire et le lot de 500.

## 17. Lots de 500 : l’écart de p99 est marqué — 0:55

Les nombres affichés sont les p99 moyennes : 266 millisecondes pour gRPC, 7,59 secondes pour REST, 13,40 pour JSON-RPC et 36,42 pour GraphQL. L’appel au bas de la diapo résume l’écart : la p99 gRPC est environ 28 fois plus faible que celle de REST. Le sous-titre rappelle que plusieurs variantes sont poussées vers la saturation. Il faut donc lire ces mesures dans le contexte de cette forte charge, pas comme des latences au repos.

## 18. Ce que montre le run batch dans Grafana — 0:35

Les deux captures montrent des choses complémentaires. À gauche, les ticks par seconde; à droite, la p99. On peut ainsi mettre en regard le débit utile et le temps de réponse pendant un run batch. Comme l’indique la note au bas de la diapo, ces graphiques illustrent un run; les valeurs que je cite viennent des cinq runs consolidés.

## 19. Le CPU contraint; la mémoire reste loin de sa limite — 0:45

Cette diapo met les ressources en regard des limites fixées. Côté CPU, gRPC tient la cible autour de 0,20 vCPU dans le run batch représentatif. Côté mémoire, tous les serveurs restent sous 200 MiB, alors que la limite est de 512 MiB. La mémoire n’a donc pas été saturée et ne départage pas les options ici; le CPU est plus pertinent pour comprendre les différences du scénario batch.

## 20. Ce que l’ingénieur peut en retenir — 1:05

La diapo propose trois cas, pas un classement universel. Pour les échanges simples, REST est convaincant ici : les résultats unitaires le placent devant, et ses outils sont familiers. Pour les lots volumineux, gRPC est à considérer si le débit et la p99 sont prioritaires, et si l’équipe est prête à adopter son contrat et son outillage. Enfin, GraphQL ou JSON-RPC peuvent être pertinents quand la flexibilité des requêtes ou l’appel explicite de méthodes répond à un besoin réel. La phrase du bas résume la portée : ce sont les implications du prototype mesuré.

## 21. Ce que l’expérience ne permet pas de trancher — 1:00

Les quatre blocs résument les limites. On n’a testé que deux tailles, 1 et 500 ticks : on voit un changement de régime, mais pas son seuil exact. Il n’y a qu’un hôte et un stack Rust, donc pas de généralisation automatique. La charge est synthétique, avec un traitement minimal et un générateur k6 partagé. Enfin, les causes ne sont pas isolées : on n’a pas profilé chaque étape ni étudié les coûts d’exploitation. La note du bas est importante : une itération que k6 n’a pas démarrée indique une saturation du test, pas nécessairement une erreur du serveur.

## 22. La conclusion de ce benchmark — 0:40

La diapo reprend les deux résultats principaux. Pour les petits échanges, REST est défendable : environ 3 164 requêtes par seconde et le meilleur p99 moyen. Pour les lots de 500 sous contrainte CPU, gRPC atteint environ 184 500 ticks par seconde, soit 12 % de plus que REST, avec une p99 environ 28 fois plus faible. Ça ne veut pas dire que gRPC est toujours préférable : le seuil entre un tick et 500 n’a pas été mesuré. Le bon choix dépend du besoin réel. Merci, je suis prêt à répondre à vos questions.
