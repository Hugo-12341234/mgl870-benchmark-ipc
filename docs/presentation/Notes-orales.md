# Notes orales — séminaire MGL870

**Durée des sections : environ 14 min 05 s** (marge de 55 secondes avant la limite de 15 minutes, pour les transitions et les pauses).  
Les captures Grafana montrent des runs représentatifs; les chiffres cités sont les moyennes des cinq répétitions officielles.

## 1. Titre — 0:35

« Mon projet compare quatre protocoles d’ingestion — REST, GraphQL, JSON-RPC et gRPC — et les compromis architecturaux associés. Je vais d’abord expliquer les options et le système que j’ai construit, puis les scénarios mesurés, les résultats et ce qu’un ingénieur peut en retenir. »

## 2. Question et attributs — 0:55

« Ce n’est pas seulement une question de vitesse. Le choix d’une interface affecte la performance et les ressources, mais aussi la facilité d’intégration, le diagnostic et l’évolution des contrats. Ma question est donc : quelles conclusions peut-on défendre à partir de mesures dans un contexte contrôlé, sans supposer qu’un protocole est universellement supérieur? »

## 3. Les quatre options — 1:25

« REST expose ici des endpoints HTTP orientés ressource et transporte du JSON. JSON-RPC utilise aussi HTTP et JSON, mais structure l’échange comme une méthode et ses paramètres. GraphQL transmet une opération — ici une mutation — évaluée selon un schéma; il donne de la flexibilité au client. gRPC décrit ses services dans un contrat proto, génère les interfaces et utilise HTTP/2 avec Protocol Buffers. Chaque option a donc une forme de contrat, un transport et un outillage différents. Le benchmark compare ces implémentations concrètes; il n’isole pas le coût de la sérialisation à lui seul. »

## 4. L’application construite — 1:10

« Le dépôt contient un même projet Rust avec quatre adaptateurs. Le modèle Tick a quatre champs : symbole, prix, volume et horodatage. L’application se limite à recevoir un tick ou une liste de ticks, désérialiser le message et retourner un succès. Il n’y a ni base de données ni logique métier. Cette simplicité cherche à réduire les variables non pertinentes. REST, GraphQL et JSON-RPC passent par les composants HTTP d’Axum; gRPC utilise Tonic et le contrat dans `proto/tick.proto`. »

## 5. Diagramme UML de déploiement — 1:15

« Cette diapositive reprend le diagramme de déploiement UML du rapport, pas un schéma de remplacement. À gauche, on voit la figure complète; à droite, le zoom reprend ses conteneurs de service. k6 envoie les charges aux quatre répliques dédiées. Elles utilisent la même image Rust et ont chacune une limite de 0,25 vCPU et 512 MiB. k6 publie ses mesures; cAdvisor et docker-metrics observent les conteneurs; Prometheus centralise les séries et Grafana les affiche. »

## 6. Scénarios et méthode — 1:30

« Nous avons évalué deux charges. Le scénario individuel envoie un tick par requête, avec une cadence qui monte jusqu’à 6 000 requêtes par seconde par protocole. Le scénario batch envoie 500 ticks par requête et monte jusqu’à 500 requêtes par seconde par protocole. Ce sont des cadences demandées, pas des résultats garantis. Le modèle, le traitement applicatif et les limites sont communs. La campagne officielle comprend cinq répétitions de chaque scénario, soit dix runs. Les résumés k6, les exports Prometheus et les manifestes sont conservés. »

## 7. Résultats — scénario individuel — 1:20

« Pour un tick par requête, REST atteint en moyenne 3 164 requêtes par seconde et JSON-RPC 3 058. GraphQL et gRPC sont autour de 2 200. La p99 moyenne REST est de 1,025 seconde. Il faut lire cela dans le contexte du test de charge : les serveurs sont poussés vers la saturation et la latence reflète aussi les files d’attente. Ce n’est pas une mesure de latence au repos ni un SLO de production. »

## 8. Résultats — scénario batch — 1:30

« Avec des lots de 500, gRPC sert en moyenne environ 184 455 ticks par seconde, contre 164 073 pour REST. C’est un avantage moyen de débit utile d’environ 12 %. L’écart le plus marqué concerne la p99 : 266 millisecondes pour gRPC contre 7,59 secondes pour REST, 13,40 pour JSON-RPC et 36,42 pour GraphQL. gRPC atteint les 500 appels par seconde demandés dans les cinq runs. Les autres variantes ont des itérations non démarrées; ce n’est pas un taux d’erreur applicatif. »

## 9. Captures Grafana — 0:55

« Voici trois captures Grafana des runs représentatifs : le débit individuel, le débit utile batch et la p99 batch. Elles rendent visibles la montée en charge et les différences temporelles; ce ne sont pas les seules sources des chiffres. Les valeurs du résumé proviennent des cinq répétitions, et les fichiers consolidés constituent la source de référence. »

## 10. Ce que cela signifie pour les ingénieurs — 1:20

« Pour un service où les échanges sont petits et où l’intégration et l’inspection sont importantes, REST reste une option convaincante dans les conditions observées. Pour de gros lots internes et répétitifs, si la p99 et la pression CPU sont critiques, les résultats rendent gRPC défendable, à condition d’accepter la génération des clients, la gouvernance du contrat proto et des outils de diagnostic adaptés. GraphQL garde sa valeur quand la flexibilité des requêtes est réellement utile; elle l’est peu pour une mutation d’ingestion fixe. JSON-RPC offre une méthode explicite tout en gardant un message JSON lisible. »

## 11. Preuves et limites — 1:25

« La campagne a cinq répétitions par scénario, 75 contrôles réussis, zéro échec sémantique et des mesures k6 et de ressources conservées. Cela rend la tendance vérifiable dans ce domaine expérimental, mais ne la généralise pas automatiquement. L’étude couvre deux tailles, un hôte et un stack, tandis que les quatre scénarios partagent le générateur k6. Elle ne mesure pas directement le coût opérationnel pour une équipe. De plus, l’endpoint JSON-RPC est un handler maison dont les tests ne constituent pas une suite complète de conformité. Enfin, les bibliothèques et transports diffèrent : on ne peut pas attribuer toute différence à Protobuf seul. »

## 12. Conclusion et questions — 0:45

« En résumé, les résultats favorisent REST dans le scénario unitaire testé et rendent gRPC particulièrement intéressant pour le batch de 500 ticks, notamment pour la latence de queue. La leçon pour l’ingénieur n’est pas de recopier ce classement, mais de définir sa charge critique, ses attributs de qualité et ses contraintes d’exploitation, puis de mesurer des options dans un environnement représentatif. Les suites utiles seraient de répéter l’essai sur une charge métier réaliste, d’isoler les coûts de traitement et d’évaluer l’opérabilité des contrats. Merci; je suis prêt à répondre à vos questions. »

## Sources principales

- Diagramme UML du rapport : `../figures/architecture.png`
- Captures Grafana : `../screenshots/rerun/individual_run_1/` et `../screenshots/rerun/batch_run_1/`
- Résultats consolidés : `../../results/rerun_20261119-104900/summary/consolidated_results.csv`
- Validation de campagne : `../../results/rerun_20261119-104900/summary/validation_report.md`
- Méthode reproductible : `../benchmark-rerun.md`
- Rapport complet : `../REPORT.md`
