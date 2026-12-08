+++
title = "Veille technologique - GraphQL"
weight = 1
+++

## 1. Prompt de recherche

Pour commencer ma recherche, j'ai demander à un LLM doté d'un accès web de me donner des suggestions.

Voici le prompt utilisé :

> [!info]
> Je souhaite effectuer une veille technologique sur GraphQL.
> Effectue une recherche approfondie sur le Web afin de dresser un portrait actuel de l'écosystème GraphQL en décembre 2026.
> Je souhaite notamment explorer les aspects suivants :
> 1. Évolution de GraphQL : son origine, les changements importants depuis sa création et les évolutions récentes du langage.
> 2. Nouveautés technologiques : les fonctionnalités récemment ajoutées, les propositions d'évolution, les outils et les bibliothèques qui gagnent en popularité.
> 3. Écosystème actuel : les serveurs, clients, frameworks et outils de développement les plus utilisés.
> 4. Comparaison avec REST : les avantages, les limites et les situations dans lesquelles GraphQL est préférable à une API REST.
> 5. Tendances et avenir : les orientations de la communauté, les pratiques émergentes et les évolutions susceptibles d'influencer son utilisation dans les prochaines années.
> 6. Sécurité et performances : les problèmes connus, les bonnes pratiques et les solutions récentes.
> Contraintes de recherche :
> - Priorise les sources officielles, la documentation technique, les dépôts GitHub et les publications reconnues.
> - Privilégie les informations publiées ou mises à jour entre 2024 et 2026.
> - Distingue clairement les fonctionnalités déjà disponibles, les propositions en développement et les simples tendances.
> - Vérifie les dates des informations et ne présente pas une ancienne fonctionnalité comme une nouveauté.
> - Fournis les liens vers les sources utilisées.
> - Signale les informations contradictoires ou celles qui restent incertaines.
> Présente les résultats sous forme de cartographie thématique avec les éléments suivants :
> - Les sujets importants à connaître.
> - Les nouveautés qui méritent une attention particulière.
> - Les technologies et outils associés.
> - Les sources permettant de vérifier les informations.
> - Les sujets qui pourraient mériter une exploration plus approfondie dans un contexte d'enseignement collégial en informatique.
> Ne rédige pas un cours complet. L'objectif est de produire une base documentaire fiable qui permettra ensuite de sélectionner et de valider les contenus pédagogiques pertinents.

---

## 2. Réponse du modèle

Outil utilisé : Gemini Auto sur le Web

> [!info]- Réponse de Gemini
> # Cartographie de veille technologique : GraphQL (décembre 2026)
>
> **Note méthodologique :** Cette cartographie synthétise l’état de GraphQL en décembre 2026 à partir de sources officielles (GraphQL Foundation, spécifications GraphQL et GraphQL over HTTP) et d’analyses techniques récentes (2025–2026). Elle distingue explicitement **ce qui est déjà publié/disponible**, **ce qui est en cours de standardisation/développement** et **ce qui relève d’une tendance ou d’une interprétation d’analystes**.
>
> ---
>
> ## 1. Évolution du langage et de la gouvernance
>
> ### Sujets importants à connaître
>
>
> * **Origine et gouvernance :** Créé à l’interne chez Meta (Facebook) en 2012 et publié en 2015, GraphQL est aujourd’hui porté par la **GraphQL Foundation** (hébergée au sein de la Linux Foundation).
> * **Principes fondateurs :** Un point d’entrée unique (typiquement), un schéma fortement typé, la sélection précise des champs par le client (réduction du *sur-fetching* et du *sous-fetching*) et l’évolution continue du schéma par ajout/dépréciation plutôt que par numérotation de version (`v1`, `v2`).
> * **Rythme des spécifications :** Après les éditions historiques (2018, 2021) et l’édition de septembre 2025, la spécification principale a connu une mise à jour majeure en **septembre 2026** (annoncée en novembre 2026).
>
> ### Nouveautés qui méritent une attention particulière
>
> * **Spécification GraphQL — édition septembre 2026 (publiée en novembre 2026) :**
> * **Sélections vides autorisées (`{}`)** : une requête minimale peut désormais être `{}` là où `{ __typename }` était auparavant la plus petite requête valide.
> * **Directives sur directives (`DIRECTIVE_DEFINITION`)** : possibilité d’appliquer une directive à la définition d’une directive (sans cycle).
> * **Clarification sémantique sur les fragments** : la spécification nuance l’idée que les fragments servent d’abord à « dédupliquer du texte » (*DRY*), mettant l’accent sur la composition et le raisonnement localisé.
> * **Validation d’inhabitabilité des types `@oneOf**` : prévention des types d’entrée `@oneOf` impossibles à instancier ou cycliques à l’infini (ex. `InfiniteOneOf`).
>
>
> * **Spécification officielle *GraphQL over HTTP* (septembre 2026, annoncée en novembre 2026) :** formalise davantage les conventions de transport HTTP (méthodes, types MIME, codes d’état, contexte d’exécution et sécurité).
>
> ### Technologies et outils associés
>
> * `spec.graphql.org` (spécification du langage)
> * `http-spec.graphql.org` (spécification du transport HTTP)
> * `graphql.org` (refonte du portail officiel lancée en septembre 2025)
> 
> ---
>
> ## 2. Nouveautés technologiques et propositions en cours
> 
> ### Sujets importants à connaître
>
> * **Livraison incrémentale (`@defer` et `@stream`) :** longtemps restées en phase de proposition (RFC), ces directives visent à envoyer une réponse initiale rapide puis des compléments progressifs sur la même connexion sans attendre le champ le plus lent.
> * **Fédération et composition de graphes :** l’architecture fédérée (un « supergraphe » composé de sous-graphes) s’enrichit de mécanismes d’invalidation de cache plus fins et de connecteurs déclaratifs vers des sources existantes (notamment REST).
> * **Génération de code typé côté client :** réduction de la taille des types générés pour ne conserver que ce qui est réellement référencé par les opérations clientes.
>
> ### Nouveautés qui méritent une attention particulière
>
> * **Distinction à maintenir en veille :**
> * *Déjà disponible / en déploiement actif (2025–2026) :* prise en charge opérationnelle de `@defer` / `@stream` dans certaines implémentations majeures (comme `graphql-js` et `graphql-java`) et télémétrie dédiée chez certains fournisseurs ; **GraphQL Codegen v6** (avril 2026, par The Guild), axé sur des types plus légers et une approche *ESM-first* ; politique **LTS** (*Long-Term Support*) introduite avec GraphOS Router v3 et directives comme `@cacheTag` ou connecteurs déclaratifs (`@connect`, `@source`).
> * *En évolution / propositions :* les directives de calcul de coût et de limitation de débit standardisées font l’objet de propositions communautaires (*draft specifications*) plutôt que d’être imposées au cœur de la spécification de base.
>
>
>
> ### Technologies et outils associés
>
> * **GraphQL Code Generator (v6)** (The Guild)
> * **Apollo GraphOS / GraphOS Router** (incluant la voie LTS avec v3)
> * **GraphQL Hive** (registre de schéma, routeur/passerelle et observabilité)
>
> ---
> 
> ## 3. Écosystème actuel (serveurs, clients, frameworks et outils)
>
> ### Sujets importants à connaître
>
> * **Couche socle et composition :** `graphql-js` (implémentation de référence JavaScript/TypeScript, ligne v17) et `graphql-tools` (utilitaires SDL, *mocking*, fusion/couture de schémas).
> * **Approches de création d’API :** *schema-first* (contrat SDL explicite), *code-first* / *resolver-based*, ou génération directe depuis une base de données (ex. PostgreSQL) ou des services existants.
>
> ### Nouveautés qui méritent une attention particulière
>
> * **Consolidation des plateformes open-source et managées :** montée en puissance d’offres open-source complètes comme **Hive** (The Guild) aux côtés d’**Apollo**, de solutions orientées bases de données/données fédérées (**Hasura**, **PostGraphile** / Graphile, **Dgraph**) et de passerelles API (**Kong**, **Azure API Management**, **Apigee**, **Tyk**, **WSO2**).
>
> ### Technologies et outils associés
>
> * **Serveurs et moteurs :** `graphql-js`, **Apollo Server / Router**, **Yoga** (The Guild), **Hot Chocolate** (.NET / ChilliCream), **graphql-java**, **Hasura**, **PostGraphile**.
> * **Clients et outils d’exploration/test :** **GraphiQL** (client officiel open-source de la GraphQL Foundation), **Banana Cake Pop**, **Postman**, **Insomnia**, **Apidog**.
>
> ---
>
> ## 4. Comparaison avec REST
>
> ### Sujets importants à connaître
>
> * **Forces de GraphQL :** récupération ciblée de données imbriquées en un aller-retour, typage fort servant de contrat auto-documenté, agrégation de sources multiples derrière un graphe unique.
> * **Limites de GraphQL :** mise en cache HTTP standard moins directe qu’avec des URL/ressources REST (souvent adressée par des caches conscients du graphe, des *persisted queries* ou des caches en périphérie/*edge*), complexité d’évaluation du coût des requêtes et risque de requêtes coûteuses côté serveur.
> * **Quand privilégier GraphQL vs REST :** GraphQL est particulièrement pertinent pour des interfaces riches (mobiles, tableaux de bord, écrans multiples) consommant des données relationnelles variées ; REST reste souvent plus simple et naturel pour des ressources CRUD standardisées, des téléversements/flux simples ou lorsque le cache HTTP classique et l’outillage traditionnel suffisent pleinement.
>
> ### Nouveautés qui méritent une attention particulière
>
> * **Hybridation plutôt que remplacement :** l’intégration de services REST existants comme sous-graphes ou sources connectées au sein d’un graphe unifié (via des connecteurs déclaratifs) montre que REST et GraphQL cohabitent fréquemment dans les architectures existantes.
>
> ### Technologies et outils associés
>
> * **Mesh / Connecteurs :** **GraphQL Mesh**, connecteurs de fédération (`@connect`, `@source`).
> * **Caches et passerelles :** **Stellate**, **GraphPilot**, **Kong Gateway**, **Azure API Management**.
>
> ---
>
> ## 5. Tendances et avenir (2026 et au-delà)
>
> ### Sujets importants à connaître
>
> * **Maturité et pragmatisme :** selon le *Hype Cycle for APIs 2026* de Gartner (relayé et commenté par Apollo en juillet 2026), GraphQL se situe dans le creux de désillusion avec une prévision d’atteinte du plateau de productivité à moins de deux ans, et une projection d’adoption en production en entreprise passant de moins de 40 % en 2026 à 60 % d’ici 2028 (selon des données Gartner rapportées en 2026).
> * **Gouvernance des données :** utilisation du graphe comme couche sémantique unifiée et gouvernée au-dessus de systèmes hétérogènes.
>
> ### Nouveautés qui méritent une attention particulière
>
> * **Agents IA et MCP (*Model Context Protocol*) — tendance à nuancer :** des initiatives et articles de 2026 explorent l’exposition de graphes GraphQL comme outils pour des agents IA (par exemple via MCP ou des passerelles dédiées), mais les analyses de 2026 soulignent que l’adoption de GraphQL *spécifiquement* pour les workflows agentiques reste limitée à ce stade, même si un graphe déjà doté de contrôles d’accès fins offre un socle utile.
>
> ### Technologies et outils associés
>
> * **MCP / Passerelles dédiées :** exposition d’API GraphQL comme outils gouvernés (ex. approches évoquées autour de Hive et GraphOS).
>
> ---
>
> ## 6. Sécurité et performances
>
> ### Sujets importants à connaître
>
> * **Risques spécifiques :** déni de service par requêtes profondément imbriquées, multiplication via des **alias**, **batching** (plusieurs opérations dans une même requête contournant un simple comptage de requêtes HTTP), autorisation insuffisante au niveau des champs/objets, et exposition de l’introspection.
> * **Défense en profondeur :** authentification en amont de l’exécution GraphQL, autorisation centralisée dans la logique métier/résolveurs, pagination bornée, limitation de profondeur/largeur/batching, analyse de coût des requêtes et **documents de confiance (*trusted documents* / liste d’autorisation par identifiant)** pour les clients internes connus.
>
> ### Nouveautés qui méritent une attention particulière
>
>* **Distinction *persisted queries* vs *trusted documents* :** les documents de confiance n’apportent une sécurité forte que lorsqu’une liste d’autorisation (*allowlist*) rejette les opérations non approuvées en production (inapplicable tel quel aux API publiques ouvertes à des tiers inconnus).
> * **Budgets de coût et en-têtes dédiés :** certains APIs et passerelles exposent désormais des métriques de coût par requête et par période (ex. en-têtes `x-graphql-cost-charged`, `x-graphql-cost-remaining`) pour réguler l’usage au-delà du simple débit HTTP.
>
> ### Technologies et outils associés
>
> * **Sécurité et audit :** **Escape**, **GraphQL. Security**, recommandations **OWASP GraphQL Cheat Sheet** et **OWASP ASVS**.
>
> ---
>
> ## Informations contradictoires ou incertaines à surveiller
>
> 1. **Date exacte et libellé de la version de la spécification en novembre 2026 :** le portail `spec.graphql.org` indique la version *September 2026* (avec une date de publication/mise à jour notée au 12 novembre 2026 et un *Working Draft* au 13 novembre 2026), tandis que certains articles de blog ou résumés citent encore la version de septembre 2025 comme référence. Il est recommandé de vérifier directement `spec.graphql.org` et `http-spec.graphql.org` lors de la préparation de supports.
> 2. **Impact réel des agents IA sur l’adoption de GraphQL :** certains contenus techniques mettent en avant le couplage naturel entre GraphQL et les agents IA/MCP, alors que l’analyse du *Gartner Hype Cycle for APIs 2026* (citée en juillet 2026) note que l’adoption de GraphQL pour les cas d’usage agentiques reste encore limitée.
> 3. **Niveau de maturité réel de `@defer` et `@stream` selon les piles :** bien que des implémentations majeures et des outils d’observabilité prennent en charge la livraison incrémentale en 2026, le support varie selon les serveurs, clients et passerelles ; il convient de valider la compatibilité exacte de la pile choisie avant tout déploiement.
>
> ---
>
> ## Sources pour vérifier les informations
>
> * **GraphQL Foundation — Redesign de GraphQL.org (sept. 2025) :** [https://graphql.org/blog/2025-09-08-announcing-graphqldotorg/](https://graphql.org/blog/2025-09-08-announcing-graphqldotorg/)
> * **Spécification GraphQL officielle :** [https://spec.graphql.org/](https://spec.graphql.org/)
> * **Annonce de la spécification GraphQL — septembre 2026 (nov. 2026) :** [https://graphql.org/blog/2026-11-13-september-2026-graphql-spec/](https://graphql.org/blog/2026-11-13-september-2026-graphql-spec/)
> * **Spécification *GraphQL over HTTP* :** [https://http-spec.graphql.org/](https://http-spec.graphql.org/)
> * **Annonce de la spécification *GraphQL over HTTP* (nov. 2026) :** [https://graphql.org/blog/2026-11-12-announcing-the-graphql-over-http-spec/](https://graphql.org/blog/2026-11-12-announcing-the-graphql-over-http-spec/)
> * **Documentation officielle — Sécurité GraphQL (mise à jour nov. 2026) :** [https://graphql.org/learn/security/](https://graphql.org/learn/security/)
> * **Répertoire officiel des fournisseurs et outils GraphQL :** [https://graphql.org/resources/vendors/](https://graphql.org/resources/vendors/)
> * **Apollo Blog — Analyse du *Gartner Hype Cycle for APIs 2026* (juill. 2026) :** [https://www.apollographql.com/blog/what-we-think-the-2026-gartner-hype-cycle-gets-right-about-graphql](https://www.apollographql.com/blog/what-we-think-the-2026-gartner-hype-cycle-gets-right-about-graphql)
> * **Guide de synthèse GraphQL 2026 (juill. 2026) :** [https://medium.com/@basukori8463/graphql-in-2026-the-complete-zero-to-hero-guide-5aed7ead1c4c](https://medium.com/@basukori8463/graphql-in-2026-the-complete-zero-to-hero-guide-5aed7ead1c4c)
> * **Bonnes pratiques de sécurité API GraphQL (2026) :** [https://ammune.ai/blog/graphql-api-security-best-practices](https://ammune.ai/blog/graphql-api-security-best-practices)
>
> ---
>
> ## Pistes d’exploration pour l’enseignement collégial en informatique
>
> * **Modélisation de données et contrats d’API :** comparer la conception d’un schéma typé (types objets, entrées, `@oneOf`, dépréciation) avec la modélisation de ressources REST et l’analyse des problèmes de *sur-fetching* / *sous-fetching*.
> * **Résolution, performance et problème N+1 :** étudier l’exécution des résolveurs, le chargement par lots (*batching* / *DataLoader* conceptuel), la mise en cache et la livraison incrémentale (`@defer` / `@stream`).
> * **Sécurité applicative et résilience :** mettre en pratique l’autorisation au niveau des champs/résolveurs, la limitation de profondeur et de coût des requêtes, l’usage des *trusted documents* et l’analyse des attaques par alias ou *batching*.
> * **Architecture distribuée et fédération :** aborder la composition de plusieurs services derrière un graphe unifié et les enjeux de gouvernance de schéma.

---

## 3. Analyse critique

L'explication donnée par le LLM est un bon point de départ pour ma recherche. La réponse explore bien tous les points demandés (Évolution, Nouveauté, Écosystème, Comparaison, Avenir et Sécurité). Par contre, elle reste assez large et ne va pas voir tous les détails.

Pour avoir les informations supplémentaires et plus précises, il faut faire une recherche Google. Un point positif du LLM est qu'il a un certain contexte qui l'aide à comprendre ce qu'on veut, contrairement à Google.

Avec les sources procurées par Gemini, je suis capable d'avoir toutes les informations nécessaires et même du surplus. Pour compléter ma recherche je vais devoir aller lire les sources qu'il m'a données.

---

## 4. Sources retenu

### [GraphQL in 2026: The Complete Zero-to-Hero Guide](https://medium.com/@basukori8463/graphql-in-2026-the-complete-zero-to-hero-guide-5aed7ead1c4c)

Guide d'ensemble qui retrace les bases et l'état de GraphQL en 2026. Il aide à situer le vocabulaire de base (requêtes, mutations, abonnements, résolveurs) et donne une vue rapide, mais comme il s'agit d'un billet de blog grand public, il convient de vérifier les points techniques fins auprès de la documentation officielle.

### [GraphQL API Security Best Practices: A Practical 2026 Guide](https://ammune.ai/blog/graphql-api-security-best-practices)

Article axé sur la sécurité pratique des API GraphQL en 2026. Il met en lumière les vulnérabilités typiques d'un point d'entrée flexible (requêtes imbriquées abusives, batching, alias, exposition de l'introspection, contrôle d'accès par champ) et les mesures de protection à appliquer côté serveur.

### [GraphQL Official WebSite](https://graphql.org/)

Portail officiel de la GraphQL Foundation et point d'ancrage principal pour valider les informations. On y retrouve l'apprentissage de base, les annonces officielles (dont celles liées aux spécifications et à l'évolution du portail), les bonnes pratiques de référence ainsi que l'accès aux spécifications officielless.

### [What We Think the 2026 Gartner Hype Cycle Gets Right About GraphQL](https://www.apollographql.com/blog/what-we-think-the-2026-gartner-hype-cycle-gets-right-about-graphql)

Billet d'Apollo commentant le positionnement de GraphQL dans le cycle de la maturité technologique en 2026. Il offre un éclairage utile sur l'adoption en entreprise, les limites perçues et les forces de GraphQL, tout en reflétant le point de vue d'un acteur majeur de l'écosystème qu'il faut vérifier avec d'autres sources.

---

## 5. Source réseaux sociaux

### [What is GraphQL?](https://www.youtube.com/watch?v=MolF0RNVQnU)

Capsule vidéo de la chaîne Microsoft Developer qui explique simplement le rôle de GraphQL comme interface de données pour le front-end. Elle illustre bien l'usage d'un point d'entrée unique, le rôle des résolveurs pour combiner plusieurs sources, la comparaison avec REST et la responsabilité du serveur pour encadrer les requêtes et la sécurité.

### [GraphQL vs REST: What's the Difference and When Should You Use Each?](https://www.youtube.com/watch?v=2wz19HOyu1w)

Vidéo comparative qui aide à distinguer les contextes d'usage de GraphQL et de REST. Elle permet de mieux cerner les arbitrages pratiques (récupération ciblée des données vs simplicité des ressources standardisées, mise en cache et complexité côté serveur) avant d'approfondir les cas concrets en laboratoire ou en projet.

---

## 6. Synthèse

Cette veille technologique m'a permis de mieux comprendre ce qu'est GraphQL, comment il s'est développé et comment il se positionne en décembre 2026 au sein des architectures web modernes. Au-delà de la simple récupération de données via un point d'entrée unique, j'ai pu observer les enjeux liés à l'évolution du langage et de sa spécification HTTP, à la maturité des outils (comme les serveurs, les routeurs, la génération de code ou la livraison incrémentale) ainsi qu'aux arbitrages nécessaires face à REST.

J'ai également constaté que les ressources ne se valent pas toutes : la documentation officielle et les spécifications servent de référence fiable pour vérifier les règles et les nouveautés, tandis que les articles de blog, analyses de marché et vidéos offrent des angles complémentaires plus concrets ou orientés tendances. Certains sujets reviennent d'une source à l'autre — notamment la comparaison avec REST, l'intérêt de la sélection précise des champs et les risques liés à la souplesse des requêtes — mais chacun insiste sur une facette différente : les guides d'introduction posent les bases, les articles d'éditeurs ou d'analystes éclairent l'adoption et la stratégie, et les ressources sécurité détaillent la protection du serveur.

Pour la suite de ma démarche, cette veille technologique constitue une base solide pour trier l'information, repérer les points qui demandent une vérification approfondie (comme l'état exact de certaines fonctionnalités ou tendances émergentes) et sélectionner les notions les plus pertinentes à approfondir pour un contexte d'enseignement en informatique.