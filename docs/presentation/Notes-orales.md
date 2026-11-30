# Notes orales — séminaire MGL870

**Durée cible : 14 min 20 s**, avec environ 40 secondes de marge avant la limite de 15 minutes. Les captures Grafana montrent des runs représentatifs; les chiffres cités sont les moyennes des cinq répétitions officielles.

## 1. Comparer quatre protocoles — 0:20

« Mon projet compare REST, GraphQL, JSON-RPC et gRPC pour une même application d’ingestion. Je vais présenter les choix de conception, le banc d’essai, puis ce que les mesures permettent — et ne permettent pas — de conclure. »

## 2. La question — 0:40

« L’objectif n’est pas de déclarer un gagnant universel. Une décision architecturale met en balance la performance, les ressources et les capacités d’exploitation. La question est plutôt : quel protocole peut-on défendre pour une charge et des contraintes données, à partir de preuves? »

## 3. REST et JSON-RPC — 0:50

« REST expose ici des endpoints HTTP orientés ressource, avec un contenu JSON. JSON-RPC utilise une enveloppe JSON qui identifie une méthode et ses paramètres. Les deux sont inspectables avec des outils Web courants, mais l’interface et le contrat ne sont pas les mêmes : l’un est organisé autour des ressources, l’autre autour d’appels de méthode. »

## 4. GraphQL et gRPC — 0:50

« GraphQL s’appuie sur un schéma et laisse le client sélectionner l’opération; cette flexibilité peut être utile quand les besoins de lecture varient. gRPC décrit les services dans un contrat proto, génère les interfaces et utilise HTTP/2 avec Protocol Buffers. Son typage et son outillage dédié sont des avantages, mais aussi des contraintes d’intégration. Le benchmark compare ces stacks complètes : il n’isole pas la sérialisation seule. »

## 5. L’application — 0:55

« J’ai construit un même microservice Rust avec quatre adaptateurs : Axum pour REST, un handler Axum pour JSON-RPC, async-graphql et Tonic. Tous reçoivent le même modèle Tick — symbole, prix, volume et horodatage — et effectuent le même traitement minimal : recevoir, désérialiser puis acquitter. Cette portée réduit les différences métier, même si les bibliothèques et transports restent différents. »

## 6. Déploiement — 0:40

« Voici la figure UML de déploiement du rapport. Elle montre le générateur k6, les quatre services conteneurisés et la chaîne de supervision. Chaque serveur reçoit le même budget : 0,25 vCPU et 512 Mio. Je vais maintenant distinguer cette topologie des scénarios de charge et des mesures observées. »

## 7. Zoom sur les services — 0:25

« Ce zoom reprend les quatre nœuds de service du diagramme précédent. Il met en évidence les implémentations et les budgets identiques, sans remplacer ni redessiner la figure UML du rapport. »

## 8. Méthode — 0:50

« Les quatre variantes partagent le même modèle, le même traitement applicatif, le même hôte et les mêmes limites de ressources. Chaque scénario a été répété cinq fois, soit dix exécutions officielles. La campagne et ses artefacts ont été conservés pour permettre de vérifier les calculs et les conditions. »

## 9. Scénarios — 0:55

« Le premier scénario envoie un tick par requête; la charge monte par paliers jusqu’à 6 000 requêtes par seconde par protocole. Le second envoie 500 ticks par requête et monte jusqu’à 500 requêtes par seconde par protocole. Ce sont les cadences demandées au générateur, pas la promesse qu’elles seront servies. Ces deux charges représentent des profils distincts, pas toute la diversité des usages possibles. »

## 10. Observabilité — 0:50

« k6 produit les mesures de charge et de latence. cAdvisor et docker-metrics remontent les ressources des conteneurs. Prometheus collecte les séries, puis Grafana permet de les visualiser dans le temps. Nous observons le débit, la latence p99, le CPU, la mémoire et le réseau. Les captures des prochaines diapositives sont des exemples de runs; les chiffres de synthèse viennent des cinq répétitions. »

## 11. Résultats unitaires — 0:50

« Pour un tick par requête, le débit moyen est de 3 164 requêtes par seconde pour REST, 3 058 pour JSON-RPC, 2 208 pour gRPC et 2 192 pour GraphQL. REST dépasse JSON-RPC d’environ 3,5 %. Le p99 moyen REST est de 1,025 seconde. Les serveurs sont poussés vers la saturation : ce p99 reflète donc aussi les files d’attente, et ne doit pas être interprété comme une latence au repos. »

## 12. Courbes Grafana — individuel — 0:35

« Ces deux captures du premier run montrent le débit servi et le p99 pendant la montée en charge individuelle. Elles rendent visibles la dynamique et la formation des files. Elles sont illustratives : pour les comparaisons chiffrées, je m’appuie sur les moyennes consolidées des cinq runs. »

## 13. Résultats batch — débit — 0:55

« Avec des lots de 500 ticks, gRPC sert en moyenne 184 455 ticks par seconde, contre 164 073 pour REST. Cela représente environ 12 % de plus. JSON-RPC atteint environ 104 500 et GraphQL 44 200 ticks par seconde. Dans les cinq runs, gRPC atteint la cible de 500 requêtes batch par seconde. »

## 14. Résultats batch — p99 — 0:55

« L’écart le plus net est la latence de queue : le p99 moyen gRPC est de 266 millisecondes, contre 7,59 secondes pour REST, 13,40 pour JSON-RPC et 36,42 pour GraphQL. La valeur de gRPC est environ 28 fois plus faible que celle de REST dans ce scénario. Les longues latences des autres variantes indiquent une saturation sous cette cadence, et non une propriété universelle du protocole. »

## 15. Courbes Grafana — batch — 0:40

« Ici, le panneau de gauche montre les ticks servis par seconde; celui de droite montre le p99. Ce sont des captures du run représentatif numéro un. Elles aident à voir les écarts dans le temps, alors que les conclusions numériques reposent sur les cinq répétitions. »

## 16. Implications — 1:15

« Pour de petits échanges où l’intégration et l’inspection sont importantes, REST reste convaincant dans les conditions observées. Pour de gros lots internes lorsque débit et p99 dominent, gRPC mérite d’être considéré, en tenant compte du contrat proto, de la génération des clients et du diagnostic. GraphQL a de la valeur si la flexibilité des opérations est réellement utile; elle l’est peu pour une ingestion fixe. JSON-RPC propose un modèle d’appel explicite en gardant un message JSON lisible. Ce sont des pistes à confronter au contexte, pas des prescriptions générales. »

## 17. Preuves et limites — 1:20

« Cinq répétitions par scénario, 75 contrôles réussis, aucune erreur sémantique et les artefacts conservés donnent des résultats vérifiables. Mais leur portée demeure bornée : deux profils de charge, un hôte et un stack, avec un générateur k6 partagé entre les services. Le coût opérationnel est évalué qualitativement. Le handler JSON-RPC est fait maison et n’a pas subi une validation complète de conformité. Enfin, les bibliothèques et les transports diffèrent; on ne peut pas attribuer toute variation à Protobuf ou à un seul facteur. »

## 18. Conclusion et questions — 0:35

« La conclusion la plus solide n’est pas un classement universel, mais une méthode de décision : tester la charge métier pertinente, mesurer les coûts qui comptent et choisir selon les SLO et les capacités de l’équipe. Merci; je suis prêt à répondre à vos questions. »

## Sources principales

- Diagramme UML du rapport : `../figures/architecture.png`
- Captures Grafana : `../screenshots/rerun/individual_run_1/` et `../screenshots/rerun/batch_run_1/`
- Résultats consolidés : `../../results/rerun_20261119-104900/summary/consolidated_results.csv`
- Validation de campagne : `../../results/rerun_20261119-104900/summary/validation_report.md`
- Méthode reproductible : `../benchmark-rerun.md`
- Rapport complet : `../REPORT.md`
