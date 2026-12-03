# Notes orales — séminaire MGL870

**Durée cible : 14 min 20 s**, laissant environ 40 secondes de marge avant la limite de 15 minutes. Les captures Grafana montrent des runs représentatifs; les chiffres cités sont les moyennes des cinq répétitions officielles, sauf indication contraire.

## 1. Comparer quatre protocoles — 0:15

« Mon projet compare REST, GraphQL, JSON-RPC et gRPC pour une même application d’ingestion. Je vais présenter les options, le banc d’essai, puis la conclusion que je tire des mesures. »

## 2. La question — 0:30

« Le but n’est pas de déclarer un gagnant universel. Une décision architecturale met en balance performance, ressources et exploitation. La question est : quel protocole peut-on défendre pour une charge et des contraintes données, avec des preuves? »

## 3. REST et JSON-RPC — 0:30

« REST identifie une ressource par son endpoint et envoie le tick en JSON. JSON-RPC conserve HTTP et JSON, mais ajoute une enveloppe indiquant la méthode, les paramètres et l’identifiant d’appel. La différence visuelle entre ces deux formes est importante : l’un exprime une ressource, l’autre un appel de méthode. »

## 4. GraphQL et gRPC — 0:30

« GraphQL utilise un schéma et une opération envoyée comme document; le client peut choisir la mutation. gRPC définit les méthodes et types dans un contrat proto, puis utilise HTTP/2 et Protocol Buffers. Le contrat gRPC est généré et typé; le client et l’outillage doivent le prendre en charge. »

## 5. Exemple REST / JSON-RPC — 0:25

« Les exemples portent sur le même tick unitaire. Pour REST, l’endpoint indique la ressource et le corps JSON porte les champs. Pour JSON-RPC, la requête ajoute le nom `ingest_tick`, ses paramètres et un identifiant. Cela rend la différence entre les contrats concrète sans confondre JSON-RPC avec du JSON ordinaire. »

## 6. Exemple GraphQL / gRPC — 0:25

« GraphQL exprime l’action par une mutation et peut envoyer les valeurs dans des variables. Le `.proto` gRPC décrit l’appel `IngestTick` et le message `TickMessage`. Ce dernier extrait montre le contrat; sur le fil, gRPC transmet une représentation binaire, pas ce texte lisible. »

## 7. L’application — 0:50

« J’ai construit un même microservice Rust avec quatre adaptateurs. REST utilise Axum, GraphQL async-graphql, gRPC Tonic. Point important : JSON-RPC est une route Axum avec un handler JSON-RPC 2.0 écrit à la main. Le macro de jsonrpsee génère un trait typé que le handler appelle, mais le serveur jsonrpsee n’est pas utilisé. Le handler analyse la requête et délègue au même traitement minimal : recevoir, désérialiser puis acquitter. »

## 8. Déploiement — 0:40

« Voici le diagramme UML du rapport, avec la légende JSON-RPC corrigée pour refléter le code. k6 pilote quatre conteneurs du même projet Rust; chaque serveur a une limite de 0,25 vCPU et 512 Mio. Prometheus et Grafana sont dans l’environnement d’observabilité. »

## 9. Zoom sur les services — 0:20

« Le zoom permet de lire les noms des quatre implémentations. On voit que JSON-RPC s’exécute par Axum comme handler maison, et non par un serveur jsonrpsee. »

## 10. Méthode — 0:40

« Les quatre variantes partagent le même modèle, le même traitement, le même hôte et les mêmes limites. Chaque scénario a cinq répétitions, donc dix runs officiels. Les artefacts sont archivés et 75 contrôles de validation passent sans échec sémantique. »

## 11. Pourquoi ces deux scénarios? — 1:00

« Le scénario unitaire envoie un tick par requête; le scénario batch en envoie 500. Ce facteur 500 oppose délibérément un petit message à un lot volumineux : on peut voir si les coûts fixes par requête pèsent différemment quand ils sont amortis sur beaucoup d’objets. Les 500 ticks servent donc de contraste de stress, pas de prévision d’une charge métier typique. Deux régimes permettaient de faire cinq répétitions de chacun dans le temps disponible; une série de tailles intermédiaires aurait mieux localisé le changement de régime, mais aurait demandé une campagne plus large. Les cadences montent jusqu’à 6 000 requêtes/s en unitaire et 500 en batch, par protocole. Ce sont des arrivées demandées, pas un débit garanti. »

## 12. Observabilité — 0:45

« k6 mesure débit, latence, erreurs et itérations non démarrées. cAdvisor et docker-metrics remontent les ressources des conteneurs; Prometheus collecte ces séries et Grafana les visualise. La limite mémoire est de 512 Mio, alors que la limite CPU de 0,25 vCPU est volontairement stricte. Je vais montrer les séries temporelles à côté des moyennes officielles, en les distinguant clairement. »

## 13. Résultats unitaires — 1:00

« Pour un tick par requête, REST sert en moyenne 3 164 requêtes/s et JSON-RPC 3 058; gRPC et GraphQL sont autour de 2 200. REST a le meilleur p99 moyen, à 1,025 seconde. Une interprétation plausible est que le chemin REST direct et le JSON simple sont avantageux sur un message minuscule; JSON-RPC ajoute une enveloppe, GraphQL doit analyser et exécuter une opération, et les coûts fixes de l’appel gRPC sont moins amortis. Ce sont des mécanismes plausibles, pas des durées de parsing mesurées séparément. Sous cette charge de stress, les longues p99 reflètent aussi les files d’attente et ne sont pas des latences au repos. »

## 14. Courbes Grafana — individuel — 0:35

« Les captures montrent le débit et le p99 du run représentatif numéro un. On voit que le débit servi cesse de suivre la montée de charge et que les files s’allongent. Les chiffres précédents, eux, résument les cinq runs et non cette seule courbe. »

## 15. Résultats batch — débit — 0:55

« Avec des lots de 500 ticks, gRPC sert en moyenne 184 455 ticks/s, environ 12 % de plus que REST à 164 073. JSON-RPC suit à 104 489 et GraphQL à 44 244. Cette inversion par rapport aux messages unitaires est le résultat architectural central du projet. »

## 16. Résultats batch — p99 — 0:55

« La p99 batch moyenne est de 266 ms pour gRPC, contre 7,59 secondes pour REST, 13,40 pour JSON-RPC et 36,42 pour GraphQL. gRPC est environ 28 fois plus bas que REST. Il atteint la cadence demandée; les autres protocoles accumulent des itérations qui ne démarrent pas. Ces itérations signalent une saturation, pas des erreurs de réponse. »

## 17. Courbes Grafana — batch — 0:35

« Le panneau de gauche montre les ticks/s, celui de droite la p99 au cours du run représentatif. Le débit gRPC se stabilise près du plafond, pendant que la p99 reste basse. Cela correspond aux mesures consolidées, sans les remplacer. »

## 18. CPU et mémoire — 0:45

« La télémétrie de ressources aide à interpréter le résultat. En batch, les variantes textuelles s’approchent de la limite de 0,25 vCPU, tandis que gRPC atteint la cible autour de 0,20. La mémoire, elle, reste sous 200 Mio sur tous les runs, contre une limite de 512 : ce n’est pas le goulot observé. Il n’y a pas non plus de gagnant mémoire universel : gRPC a une empreinte échantillonnée supérieure en unitaire mais inférieure en batch. L’avantage batch s’accorde davantage avec la marge CPU et la charge utile binaire; le benchmark ne profile toutefois pas chaque étape pour prouver cette cause. »

## 19. Implications — 1:05

« Ma conclusion pratique est conditionnelle. Pour les petits échanges et une intégration générique, REST est défendable dans les conditions observées. Pour des lots volumineux répétitifs sous contrainte CPU, gRPC devient défendable grâce à son débit et sa p99; on accepte alors contrat proto, génération des clients et outillage dédié. GraphQL peut être justifié si la flexibilité des opérations a de la valeur, et JSON-RPC si l’appel de méthode est utile, mais le benchmark d’ingestion fixe ne leur donne pas cet avantage. »

## 20. Limites — 1:00

« L’expérience couvre deux tailles, 1 et 500 ticks, donc elle ne localise pas le seuil entre les deux. Elle utilise un hôte, un stack Rust et un générateur k6 partagé. Le traitement est synthétique et minimal, sans persistance; la surcharge ne représente pas un SLO de production. Les bibliothèques et transports diffèrent, le coût d’exploitation n’a pas été mesuré, et le handler JSON-RPC maison n’a pas passé une suite complète de conformité. Ces limites bornent la portée sans annuler les tendances répétées. »

## 21. Conclusion et questions — 0:40

« Pour ce projet, REST est le meilleur choix mesuré pour le tick unitaire; gRPC est le choix défendable pour le lot de 500 sous contrainte CPU, avec environ 12 % de débit utile en plus que REST et une p99 environ 28 fois plus faible. Ce n’est pas une loi générale, et le point de bascule exact reste inconnu. Mais c’est bien une conclusion architecturale appuyée par les résultats de ce banc. Merci. »

## Sources principales

- Diagramme UML du rapport : `../figures/architecture.png`
- Captures Grafana : `../screenshots/rerun/individual_run_1/` et `../screenshots/rerun/batch_run_1/`
- Résultats consolidés : `../../results/rerun_20261119-104900/summary/consolidated_results.csv`
- Exports Prometheus : `../../results/rerun_20261119-104900/{individual,batch}/run_*/prometheus.json`
- Validation de campagne : `../../results/rerun_20261119-104900/summary/validation_report.md`
- Méthode reproductible : `../benchmark-rerun.md`
- Rapport complet : `../REPORT.md`
