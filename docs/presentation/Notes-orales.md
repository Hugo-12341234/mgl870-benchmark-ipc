# Notes orales — séminaire MGL870

**Durée cible : 13 min 50 s** (marge de 1 min 10 s avant la limite de 15 minutes).  
Les temps comprennent les transitions. Les résultats correspondent aux moyennes des cinq répétitions de la campagne officielle.

## 1. Titre — 0:35

« Mon projet cherche à déterminer dans quelles conditions le choix de gRPC se défend face à REST, GraphQL et JSON-RPC. Le résultat principal n’est pas qu’un protocole gagne partout : le classement change entre un tick par requête et un lot de 500 ticks. Je vais montrer le système testé, les preuves, puis les limites qui bornent la conclusion. »

## 2. La décision — 1:10

« Il s’agit d’une question d’architecture parce qu’un protocole ne modifie pas seulement la vitesse : il influence aussi les contrats, l’outillage et le diagnostic. J’ai retenu quatre attributs : performance, efficacité des ressources, opérabilité et évolution du contrat. Les deux scénarios isolent une différence simple mais importante : faut-il payer le coût d’un échange par objet, ou amortir ce coût sur un lot? »

## 3. Les options — 1:30

« REST expose une ressource via HTTP et JSON. JSON-RPC reste en JSON, mais nomme explicitement la méthode et les paramètres. GraphQL transmet un document de requête et s’appuie sur un schéma, ce qui donne au client davantage de flexibilité. gRPC formalise les méthodes dans un fichier proto, génère les contrats et utilise HTTP/2 avec Protocol Buffers. Ces interfaces ne sont pas interchangeables dans tous les systèmes; ici, elles réalisent la même opération d’ingestion afin de comparer leur coût dans un cas contrôlé. »

## 4. Déploiement — 1:45

« Le code est un seul projet Rust : Axum sert REST, GraphQL et l’adaptateur JSON-RPC, tandis que Tonic sert gRPC à partir de `tick.proto`. Docker Compose réplique la même image dans quatre conteneurs. Chaque conteneur a la même limite, 0,25 vCPU et 512 MiB, et reçoit la charge du protocole qui lui est associé. k6 exécute les deux profils. Prometheus reçoit les mesures de k6 et la télémétrie des conteneurs; Grafana permet de visualiser les tendances. Ce déploiement contrôle le code commun et sépare les budgets de ressources. Il s’agit d’un banc expérimental, pas d’une architecture de production optimisée. »

## 5. Méthode — 1:40

« Le traitement applicatif est volontairement minimal : recevoir le tick, le désérialiser puis retourner un succès, sans base de données ni logique métier. Cela évite de comparer quatre systèmes différents. Le scénario unitaire monte jusqu’à 6 000 requêtes par seconde par protocole; le scénario batch regroupe 500 ticks et monte à 500 requêtes par seconde. Ce sont des cadences offertes, pas des débits garantis. La campagne officielle comprend cinq répétitions par scénario, dix exécutions au total, avec les résumés k6, les exports Prometheus et les manifestes conservés. Les 75 contrôles d’intégrité passent. »

## 6. Résultat unitaire — 1:25

« Pour un tick par requête, REST atteint en moyenne 3 164 requêtes par seconde, suivi de JSON-RPC à 3 058. gRPC et GraphQL sont autour de 2 200. La p99 moyenne REST est d’environ 1,025 seconde. Il faut toutefois lire ces chiffres comme un test de saturation : la demande monte jusqu’à 6 000 par protocole et les quatre serveurs finissent par se mettre en file d’attente. La p99 n’est donc pas une latence au repos ni un SLO de production. Dans ce régime, la complexité supplémentaire de gRPC n’achète pas le meilleur résultat unitaire. »

## 7. Résultat batch — 1:30

« Avec 500 ticks par requête, gRPC sert en moyenne environ 184 455 ticks par seconde, contre 164 073 pour REST. L’écart moyen de débit utile est d’environ 12 %, pas un ordre de grandeur. La différence la plus forte est la p99 : 266 millisecondes pour gRPC contre environ 7,6 secondes pour REST, 13,4 secondes pour JSON-RPC et 36,4 secondes pour GraphQL. gRPC atteint la cible de 500 appels par seconde dans chaque run sans itérations abandonnées; les autres protocoles en abandonnent. Une itération abandonnée n’est pas une réponse en erreur : c’est du travail que k6 n’a pas pu démarrer. »

## 8. Décision conditionnelle — 1:30

« La recommandation est donc conditionnelle. Pour de petits échanges généralistes où la facilité d’intégration compte, REST reste une option défendable et obtient ici le meilleur résultat unitaire. Pour de gros lots internes et répétitifs, si la p99 et la pression CPU sont critiques et que les consommateurs peuvent gérer les contrats proto et les outils de diagnostic, gRPC devient défendable. GraphQL conserve une valeur quand la flexibilité des requêtes est réellement utile; elle n’est pas sollicitée par une mutation d’ingestion fixe. »

## 9. Défendabilité et limites — 1:50

« Les arguments sont soutenus par cinq répétitions, des métriques de ressources, des sources numériques archivées et 75 contrôles passés. Mais la portée est bornée : seulement deux tailles de charge, un hôte et un stack, un générateur k6 partagé, et aucune mesure directe du coût organisationnel d’opérabilité. Le seuil exact se situe quelque part entre 1 et 500 ticks; l’expérience ne le localise pas. Enfin, l’endpoint JSON-RPC est un handler maison testé sur le chemin de succès, pas une campagne complète de conformité à la spécification. Il faut donc attribuer les écarts aux implémentations et piles mesurées, sans prétendre isoler Protocol Buffers seul. »

## 10. Conclusion — 0:55

« La conclusion défendable est : REST pour le micro-message observé; gRPC devient une option solide pour les lots volumineux sous la contrainte CPU testée. La prochaine expérience utile mesurerait des lots de 10, 50, 100 et 250 ticks, profilerait les étapes de traitement et répéterait les essais dans d’autres environnements. La leçon transférable n’est pas le classement brut : c’est de caractériser la charge critique, comparer une baseline avec des alternatives, mesurer et documenter les conséquences. Merci; je suis prêt à répondre à vos questions. »

## Sources principales

- Résultats consolidés : `../../results/rerun_20261119-104900/summary/consolidated_results.csv`
- Validation de campagne : `../../results/rerun_20261119-104900/summary/validation_report.md`
- Méthode reproductible : `../benchmark-rerun.md`
- Rapport complet : `../REPORT.md`
