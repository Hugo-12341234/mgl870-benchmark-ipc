# Script oral — séminaire MGL870

**Durée cible : 14 min 40 s**, avec environ 20 secondes de marge. Les titres et minutages servent au repérage; le texte sous chaque titre est le script à prononcer. Les résultats chiffrés sont les moyennes des cinq répétitions officielles, sauf indication contraire. Les captures Grafana montrent des runs représentatifs.

## 1. Ouverture — 0:15

Bonjour. Mon projet compare quatre façons de faire communiquer des services pour recevoir un tick, c’est-à-dire une mise à jour de marché. La question est simple : est-ce que le meilleur choix change quand on envoie un tick ou un gros lot?

## 2. Sommaire — 0:20

Je vais d’abord expliquer les quatre options avec des exemples, puis montrer l’application et comment je l’ai déployée. Ensuite, je vais expliquer les deux tests et les mesures. On regardera les résultats, ce qu’on peut en conclure pour un ingénieur, et ce que cette expérience ne permet pas de trancher.

## 3. La question — 0:30

Quand on choisit une façon de faire communiquer deux services, la vitesse n’est pas le seul critère. Il faut aussi penser au contrat entre les services, aux outils, puis à ce qui sera facile à maintenir. Mon projet regarde surtout la performance sous une limite de CPU. L’idée n’est pas de déclarer un protocole gagnant partout, mais de comprendre ce qui arrive dans deux situations concrètes et de voir si les résultats permettent une décision défendable.

## 4. HTTP et JSON : deux modèles d’échange — 0:30

Pour REST, le client envoie une requête HTTP à une adresse qui représente une ressource ou une opération, avec les données en JSON. JSON-RPC utilise aussi HTTP et JSON dans cette expérience, mais la requête nomme explicitement une méthode, comme `ingest_tick`, et lui passe des paramètres. On peut imaginer REST comme « envoyer ces données à cette adresse », et JSON-RPC comme « appeler cette fonction à distance ». Le contenu est proche; la manière de décrire l’action change.

## 5. Schéma et contrat : GraphQL et gRPC — 0:30

GraphQL expose un schéma et le client envoie une opération définie par ce schéma. Ici, c’est une mutation pour transmettre le tick. gRPC fonctionne avec un contrat écrit dans un fichier `.proto`, qui décrit les méthodes et les types. Du code peut ensuite être généré à partir de ce contrat. Dans ce projet, gRPC utilise HTTP/2 et Protocol Buffers, un format binaire. C’est plus structuré, mais ça vient aussi avec du code généré et des outils différents.

## 6. Le même tick, deux enveloppes HTTP — 0:25

Sur cette diapo, les deux exemples transportent le même tick : le symbole, le prix, le volume et l’horodatage. À gauche, REST envoie ces champs dans le corps d’une requête HTTP. À droite, JSON-RPC les place dans les paramètres d’une méthode nommée. La donnée ne change pas; c’est l’enveloppe autour de la donnée qui change.

## 7. Mutation GraphQL ou méthode gRPC — 0:25

Ici, GraphQL décrit une mutation avec les valeurs du tick. Dans la version gRPC, le fichier `.proto` décrit la méthode et les champs attendus. Le fichier est lisible par une personne, mais les messages envoyés sur le réseau sont encodés en binaire. Ces exemples montrent ce que le client doit connaître pour appeler le service; ils ne mesurent pas séparément le coût de chaque étape.

## 8. Un même modèle, quatre adaptateurs — 0:50

L’application est écrite en Rust. Elle reçoit un tick, ou une liste de ticks, le désérialise puis répond que la requête a été acceptée. Et c’est important : dans ce projet, elle ne sauvegarde pas les ticks et ne fait pas de calcul financier. On mesure donc surtout le chemin de communication et de décodage, pas une application métier complète. REST et JSON-RPC passent par des routes Axum; GraphQL utilise `async-graphql`; gRPC utilise Tonic. Petite précision : JSON-RPC est une route Axum avec un handler écrit pour ce projet. `jsonrpsee` génère un trait typé utilisé par ce handler, mais son serveur réseau n’est pas lancé ici.

## 9. Le déploiement réel du banc d’essai — 0:40

Voici le diagramme de déploiement du rapport. k6 envoie les requêtes vers des conteneurs distincts, et chaque serveur est limité à un quart de vCPU et 512 mébioctets de mémoire. Il y a une nuance au sujet du code : chaque conteneur lance le même binaire, qui contient les quatre handlers; le test cible l’interface prévue par son port. Pour les ressources, cAdvisor et `docker-metrics` alimentent Prometheus, puis Grafana affiche les courbes. La mesure vient donc du trafic de k6 et des ressources réelles des conteneurs.

## 10. Zoom sur les quatre services évalués — 0:20

Ce zoom rappelle les bibliothèques derrière chaque option : Axum pour les routes HTTP, `async-graphql` pour GraphQL, un handler Axum maison pour JSON-RPC, puis Tonic et le code généré pour gRPC. C’est donc une comparaison des implémentations utilisées, pas une expérience qui sépare parfaitement le protocole de ses bibliothèques.

## 11. Ce qui reste constant dans la comparaison — 0:40

Pour rendre la comparaison plus équitable, le langage, la machine, le tick, la limite de ressources et le travail demandé restent les mêmes. Chaque scénario sollicite les quatre options en parallèle, avec cinq répétitions. Les profils de charge et les données de chaque run sont conservés. Les 75 contrôles de validation passent. Mais ça vérifie que les résultats et les fichiers sont cohérents; ça ne veut pas dire que le générateur a réussi à démarrer chaque requête demandée. On va justement distinguer ces deux choses dans les résultats.

## 12. Deux charges, deux questions différentes — 1:00

Le premier test envoie un tick par requête; le second envoie 500 ticks dans chaque requête. Pourquoi ces deux tailles? Le premier représente un message minuscule, où chaque appel a son propre coût. Le lot sert à voir si ce coût peut être réparti sur beaucoup de données. Le nombre 500 est un contraste expérimental, pas une recommandation pour toutes les applications. Les tailles intermédiaires auraient permis de mieux repérer le moment où le classement change, mais elles ne sont pas dans cette campagne. k6 augmente progressivement la cadence : jusqu’à 6 000 requêtes par seconde en unitaire, et jusqu’à 500 requêtes par seconde pour les lots, par protocole. Ce sont les cadences demandées, pas la promesse qu’elles seront toutes servies.

## 13. Comment les mesures arrivent à Grafana — 0:45

k6 mesure le débit, les temps de réponse et les erreurs. Il compte aussi les itérations qu’il n’a pas réussi à démarrer à temps. Prometheus conserve les mesures, tandis que cAdvisor et `docker-metrics` donnent les ressources des conteneurs; Grafana rassemble le tout en courbes. Une itération qui n’a pas démarré n’est pas une réponse d’erreur du serveur : c’est du travail prévu que k6 n’a pas pu lancer. Les captures sont des exemples de runs; les tableaux s’appuient sur les cinq répétitions.

## 14. Un tick par requête : débit moyen — 1:00

En unitaire, REST sert en moyenne environ 3 164 requêtes par seconde, et JSON-RPC environ 3 058. GraphQL et gRPC sont autour de 2 200. REST a aussi la p99 moyenne la plus basse, à environ 1,02 seconde. La p99, c’est le temps sous lequel 99 % des réponses sont terminées; le dernier 1 % prend plus longtemps. Ici, ces temps sont mesurés pendant une forte montée en charge, pas au repos. Par exemple, la p50 de REST est d’environ 12 millisecondes, mais sa p99 dépasse une seconde : certaines requêtes attendent longtemps quand le système sature. C’est une différence importante entre le cas typique et les réponses les plus lentes.

## 15. Ce que montre le run individuel dans Grafana — 0:35

Cette capture montre un run individuel représentatif. On peut suivre le débit au fil de la montée en charge, puis voir la p99 grimper quand le système peine à suivre. Ça rend la saturation plus facile à comprendre qu’un seul chiffre dans un tableau. Par contre, il ne faut pas lire la capture comme une moyenne des cinq runs : elle illustre un run précis, tandis que les résultats précédents sont consolidés.

## 16. Lots de 500 : débit utile moyen — 0:55

Avec 500 ticks par requête, le classement change. gRPC atteint environ 184 455 ticks par seconde, contre 164 073 pour REST, soit environ 12 % de plus. JSON-RPC atteint près de 104 489, et GraphQL environ 44 244. Ce sont des moyennes sur toute la durée du profil, y compris les rampes; ce n’est donc pas le débit du seul plateau. Au plateau, gRPC se rapproche de la cible de 500 requêtes batch par seconde. Le fait que le classement change selon la taille est le résultat central du projet.

## 17. Lots de 500 : l’écart de p99 est marqué — 0:55

Pour la p99 des requêtes batch, gRPC est à environ 266 millisecondes. REST est à 7,59 secondes, JSON-RPC à 13,40 et GraphQL à 36,42. Dans ces conditions, la p99 de gRPC est environ 28 fois plus faible que celle de REST. Il faut aussi regarder ce que k6 a réussi à lancer : environ 31 à 35 % des itérations planifiées sont abandonnées dans les runs batch. Ça peut coexister avec zéro erreur parmi les requêtes qui ont bel et bien été exécutées. On mesure un système poussé jusqu’à ses limites, et non quatre services qui suivent parfaitement toute la demande.

## 18. Ce que montre le run batch dans Grafana — 0:35

Cette capture montre un run batch dans le temps. À gauche, le débit en ticks; à droite, la p99. On voit que gRPC se maintient près de la cible pendant le plateau, alors que les autres options prennent beaucoup plus de retard. Le tableau donne les moyennes des cinq répétitions. Et comme la p99 gRPC varie davantage d’un run à l’autre que son débit, il vaut mieux retenir la grande différence observée, sans prétendre que chaque run donne exactement la même valeur.

## 19. Le CPU contraint; la mémoire reste loin de sa limite — 0:45

Les courbes de ressources aident à interpréter ces écarts. En batch, les variantes HTTP se rapprochent davantage de la limite de 0,25 vCPU; gRPC reste autour de 0,20. La mémoire, elle, demeure sous 200 mébioctets pour une limite de 512. Elle n’a donc pas été le facteur limitant visible dans cette expérience. C’est utile de l’avoir mesurée, mais on ne peut pas dire que gRPC gagne grâce à une cause précise : le CPU observé rend cette explication plausible, sans isoler le coût de chaque bibliothèque.

## 20. Ce que l’ingénieur peut en retenir — 1:05

Ma conclusion pratique est conditionnelle. Pour un petit message envoyé à la fois, REST est le meilleur choix mesuré ici : il sert le plus de requêtes par seconde et a la meilleure p99 de ce scénario. Pour de gros lots répétitifs, avec peu de CPU disponible, gRPC est plus convaincant dans ce test : il traite plus de ticks et garde une p99 beaucoup plus basse. Ce gain vient avec un contrat `.proto`, du code généré et des outils spécifiques à intégrer. GraphQL peut être un bon choix quand la flexibilité des requêtes compte, mais notre test n’en tire pas vraiment parti. JSON-RPC peut être adapté si l’on veut appeler des méthodes distantes. Le bon choix dépend donc de la charge réelle et des besoins de l’équipe, pas seulement de ce classement.

## 21. Ce que l’expérience ne permet pas de trancher — 1:00

Il y a plusieurs limites. Je n’ai testé que deux tailles, 1 et 500; je ne connais donc pas le seuil exact où gRPC devient préférable. Il n’y a qu’un hôte et un stack Rust, avec un générateur k6 partagé entre les tests. Le serveur ne sauvegarde rien et n’exécute pas de logique métier. Le handler JSON-RPC est fait maison, et le benchmark ne profile pas séparément le transport, le parsing ou la désérialisation. Enfin, cinq répétitions montrent une tendance utile, mais ne constituent pas une preuve statistique universelle. La conclusion est solide pour ces conditions, et doit être retestée pour un autre système.

## 22. La conclusion de ce benchmark — 0:40

Si je résume : dans mon expérience, REST est le choix le plus convaincant pour un tick à la fois, tandis que gRPC prend l’avantage pour les lots de 500 sous une limite CPU. L’important, ce n’est pas de dire « gRPC est toujours plus rapide »; c’est de choisir un scénario qui ressemble au besoin réel, puis de le mesurer. Et si le point de bascule entre un tick et 500 compte pour le projet, il faudra tester des tailles entre les deux. Merci!
