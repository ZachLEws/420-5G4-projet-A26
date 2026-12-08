+++
title = "Notes de cours - GraphQL"
weight = 2
+++

## 1. Introduciton

__GraphQL__ est l'une des technologies les plus utilisé dans les applications web récentes. C'est à la fois :

* un __langage de requête__ open source pour les API ;
* un __environnement d'exécution__ côté backend, qui répond à ces requêtes avec les données existantes.

Il est aujourd'hui utilisé par plusieurs entreprises qui mènent l'industrie, comme __Meta, AWS, GitHub et PayPal__, pour n'en nommer que quelques-unes.

### 1.1 Origines

GraphQL a été créé en 2012 par __Meta (Facebook)__ pour répondres aux problèmes que les applicaitons mobiles rencontrais:

* des __réseaux lents__ ;
* des __écrans complexes__ ;
* des __données relationnelles riches__.

Après 3 ans d'existance Meta le publie en open source. Depuis 2018, le language et ses spécifications sont gouverné par la __GraphQL Foundation__ (hébergé aau sein de la Linux Foundation). À ce jour la fondation font encore des mises à jour régulière des spécifications du langage et des son transport HTTP avec la denière mise à jour lors de l'écriture de ce cours étant en septembre 2026.

### 1.2 Problématiques résolues

#### Over-fetching 

Avec une API classique (REST), une demande te retourne souvent l'intégralité d'une ressource (par exemple 25 champs pour un seul utilisateur) alors que l'interface n'a besoin que 2 de ces champs. Cela augmente inutilement la bande passante et le temps d'analyse du JSON.

#### Under-fetching 

À L'inverse du over-fetching, des fois nous voulons afficher une vue complète d'une ressource ce qui prend plusieurs appels en cascade:

1. `GET /users/42`
2. puis `GET /users/42/posts`
3. puis `GET /posts/9/comments`

#### Évolution sans multiplication des versions 

Dans une API classique, une modification importante entraîne souvent la création d'une nouvelle version (`/api/v1/...`, `/api/v2/...`, etc.). GraphQL repose plutôt sur un __graphe évolutif__ : on ajoute de nouveaux champs et on rend progressivement obsolètes les anciens (voir la section [2.4](#24-évolution-du-schéma)).

#### Un seul appel, exactement les champs voulus

Avec GraphQL, le client décrit précisément ce dont il a besoin, et le serveur répond avec cette forme exacte :

```graphql
query {
  utilisateur(id: "42") {
    nom
    articles {
      titre
      commentaires {
        texte
      }
    }
  }
}
```

```json
{
  "data": {
    "utilisateur": {
      "nom": "Zachary Lewis",
      "articles": [
        {
          "titre": "Découvrir GraphQL",
          "commentaires": [{ "texte": "Très clair, merci !" }]
        }
      ]
    }
  }
}
```

> [!info]
> Cet exemple est illustratif : le type `Commentaire` n'est pas défini dans le schéma de ce cours.

### 1.3 Architecture générale et transport HTTP

Une API GraphQL repose sur __3 piliers__ :

1. __Un point d'entrée unique__ qui reçoit les opérations formulées par le client.
2. __Un contrat fortement typé__ (le schéma) qui définit précisément les données exposées et les opérations possibles.
3. __Un moteur d'exécution__ qui valide la requête contre le schéma, puis appelle les fonctions de résolution (*resolvers*) correspondantes.

### 1.4 Transport HTTP

Selon la spécification *GraphQL over HTTP*, le client envoie généralement ses opérations avec une requête HTTP `POST` dont le corps JSON contient :

| Champ | Rôle | Obligatoire |
|-------|------|:-----------:|
| `query` | Le texte de l'opération | Oui |
| `variables` | Les valeurs des paramètres de l'opération | Non |
| `operationName` | Le nom de l'opération à exécuter si le document en contient plusieurs | Non |

```json
{
  "query": "query Profil($id: ID!) { utilisateur(id: $id) { nom } }",
  "variables": { "id": "42" },
  "operationName": "Profil"
}
```

Les réponses utilisent le type MIME `application/graphql-response+json` ou `application/json`. Le corps de la réponse contient la clé `data` (les résultats) et, au besoin, la clé `errors`.

--- 

## 2. Modélisation et langage de définition de schéma (SDL)

Le __SDL__ (*Schema Definition Language*) permet de décrire le contrat de l'API indépendamment du langage de programmation utilisé par le serveur.

### 2.1 Types scalaires

GraphQL définit __5 types scalaires__ intégrés :

| Type | Description |
|------|-------------|
| `Int` | Entier signé de 32 bits |
| `Float` | Nombre à virgule flottante |
| `String` | Chaîne de caractères UTF-8 |
| `Boolean` | `true` ou `false` |
| `ID` | Identifiant unique, sérialisé comme une chaîne |

Des scalaires personnalisés peuvent être ajoutés par le serveur (ex. `DateTime`, `Email`, ...).

### 2.2 Types objets

Un type objet regroupe des champs. C'est la brique de base du schéma :

```graphql
type Utilisateur {
  id: ID!
  nom: String!
  courriel: String!
  bio: String
  articles: [Article!]!
}
```

#### Nullabilité et listes

Par défaut, tout champ peut être `null`. Le `!` signifie qu'un champ est __non nullable__.

| Déclaration | La liste peut être `null` ? | Un élément peut être `null` ? |
|-------------|:---:|:---:|
| `[Article]` | Oui | Oui |
| `[Article!]` | Oui | Non |
| `[Article]!` | Non | Oui |
| `[Article!]!` | Non | Non |

> [!info]
> Dans le cas `[Article!]!`, la liste n'est jamais `null` (elle peut toutefois être vide : `[]`) et aucun élément à l'intérieur ne peut être `null`.

### 2.3 Énumérations, interfaces et unions

* Énumération (`enum`) : restreint une valeur à une liste finie de choix: 
```graphql
enum Role{
    ETUDIANT
    ENSEIGNANT
    ADMIN
}
```
* Interface (`interface`): définit un ensemble de champs obligatoires partagés par plusieurs types objets:
```graphql
interface Contenu{
    id: ID!
    titre: String!
}

type Article implements Contenu{
    id: ID!
    titre: String!
    corps: String!
}
```
* Union (`union`): exprime qu'un champ peut retourner l'un ou l'autre de plusieurs types objets sans exiger de champs communs:
```graphql
union ResultatRecherche = Utilisateur | Article
```

> [!tip]
> __Interface ou union ?__ Utilisez une `interface` quand les types partagent des champs (ex. `id` et `titre`). Utilisez une `union` quand ils n'ont rien en commun mais peuvent apparaître au même endroit (ex. un résultat de recherche).

### 2.4 Types d'entrée

Les paramètres complexes d'une requête ou d'une mutation utilisent le mot-clé `input` (et non `type`, car un type objet peut contenir des arguments ou des cycles incompatibles avec une entrée JSON) :

```graphql
input CreationArticleInput{
    titre: String!
    corps: String!
    auteurId: ID!
}
```

> [!tip]
> La directive `@oneOf` permet de définir un type d'entrée polymorphe où __exactement un__ des champs doit être fourni (par exemple rechercher un utilisateur soit par `id`, soit par `courriel`, mais pas les deux) :
>
> ```graphql
> input CritereUtilisateur @oneOf {
>   id: ID
>   courriel: String
> }
> ```
>
> Les champs d'un type `@oneOf` doivent être nullables.


### 2.5 Évolution du schéma

Pour faire évoluer le schéma sans casser les clients existants, on marque les anciens champs avec `@deprecated` :

```graphql
type Utilisateur {
  nomComplet: String!
  nom: String @deprecated(reason: "Utiliser nomComplet à la place.")
}
```

Les clients existants continuent de fonctionner, et les outils (ex. l'éditeur de requêtes) avertissent les développeurs qu'un champ est obsolète.

--- 

## 3. Opérations clientes et écriture de requêtes

Le client communique avec l'API en envoyant des __opérations__. GraphQL en distingue trois types, chacune correspondant à un type racine du schéma: 

| Opération | Rôle | Type racine |
|-----------|------|-------------|
| `query` | Lecture | `Query` |
| `mutation` | Écriture | `Mutation` |
| `subscription` | Temps réel | `Subscription` |

### 3.1 Anatomie d'une requête

Une requête décrit __exactement la structure JSON attendue en retour__ : la réponse a la même forme que la requête.

```graphql
query ObtenirUtilisateur {
  utilisateur(id: "42") {
    nom
    articles {
      titre
    }
  }
}
```

| Élément | Exemple | Rôle |
|---------|---------|------|
| Type d'opération | `query` | Indique s'il s'agit d'une lecture, d'une écriture ou d'un abonnement |
| Nom de l'opération | `ObtenirUtilisateur` | Facultatif, mais recommandé (débogage, journaux, `operationName`) |
| Champ racine | `utilisateur` | Point d'entrée, défini dans le type `Query` |
| Argument | `(id: "42")` | Paramètre du champ |
| Ensemble de sélection | `{ nom articles { titre } }` | Les champs demandés, imbriqués autant que nécessaire |

> [!info]
> Un champ ne peut recevoir des arguments que si le schéma les déclare :
>
> ```graphql
> type Utilisateur {
>   articles(premier: Int = 10): [Article!]!
> }
> ```

### 3.2 Variables

Plutôt que d'écrire les valeurs directement dans le texte de la requête, on les déclare comme __variables__ :

```graphql
query ObtenirTableauDeBord($idProf: ID!, $limite: Int = 5) {
  enseignant: utilisateur(id: $idProf) {
    nom
    articles(premier: $limite) {
      id
      titre
    }
  }
}
```

Les valeurs sont envoyées séparément, dans le champ `variables` du corps JSON (voir la section [1.4](#14-transport-http)) :

```json
{
  "query": "query ObtenirTableauDeBord($idProf: ID!, $limite: Int = 5) { ... }",
  "variables": { "idProf": "u-17" }
}
```

Les variables :

- évitent la __concaténation de chaînes__ côté client ;
- préviennent les __injections__ ;
- facilitent la __mise en cache__ (le texte de la requête reste identique d'un appel à l'autre) ;
- ont un __type__ obligatoire (`$idProf: ID!`) et peuvent avoir une __valeur par défaut__ (`$limite: Int = 5`).

### 3.3 Alias

Les __alias__ (ex. `enseignant:`) renomment un champ dans la réponse. Ils permettent d'interroger le __même champ plusieurs fois avec des arguments différents__ dans une seule requête :

```graphql
query {
  enseignant: utilisateur(id: "u-17") {
    nom
  }
  etudiantVedette: utilisateur(id: "u-102") {
    nom
  }
}
```

```json
{
  "data": {
    "enseignant": { "nom": "Marie Gagnon" },
    "etudiantVedette": { "nom": "Karim Haddad" }
  }
}
```

> [!warning]
> Sans alias, ces deux sélections de `utilisateur` entreraient en conflit, car elles produiraient la même clé dans la réponse.

### 3.4 Fragments

Les fragments permettent de __réutiliser des sélections de champs__ et d'interroger des __types spécifiques__ au sein d'une interface ou d'une union.

#### Fragments nommés

Un fragment nommé est déclaré une fois, puis réutilisé avec l'opérateur de décomposition (`...`) :

```graphql
fragment InfosBaseUtilisateur on Utilisateur {
  id
  nom
}
```

#### Fragments en ligne

Un fragment en ligne (`... on Type`) applique une sélection seulement si l'objet retourné est du type indiqué. C'est indispensable pour les champs qui retournent une __union__ ou une __interface__ (comme `ResultatRecherche`, voir la section [2.3](#23-énumérations-interfaces-et-unions)) :

```graphql
query Recherche($terme: String!) {
  rechercher(terme: $terme) {
    __typename
    ... on Utilisateur {
      ...InfosBaseUtilisateur
    }
    ... on Article {
      id
      titre
    }
  }
}
```

> [!tip]
> Le méta-champ `__typename` retourne le nom du type de chaque objet. Le client s'en sert pour savoir s'il a reçu un `Utilisateur` ou un `Article`.

### 3.5 Directives `@include` et `@skip`

Deux directives intégrées permettent d'inclure ou d'exclure un champ selon une variable booléenne :

```graphql
query Profil($id: ID!, $avecArticles: Boolean!) {
  utilisateur(id: $id) {
    nom
    articles @include(if: $avecArticles) {
      titre
    }
  }
}
```

- `@include(if: true)` : le champ est inclus seulement si la condition est vraie.
- `@skip(if: true)` : le champ est ignoré si la condition est vraie.

### 3.6 Mutations

Une mutation __modifie les données__ dans le backend :

```graphql
mutation PublierArticle($input: CreationArticleInput!) {
  creerArticle(input: $input) {
    id
    titre
    auteur {
      nom
    }
  }
}
```

```json
{
  "input": {
    "titre": "Découvrir GraphQL",
    "corps": "GraphQL est un langage de requête...",
    "auteurId": "u-17"
  }
}
```

Deux points à retenir :

- __Exécution séquentielle.__ Les champs racines d'une `Query` peuvent être résolus en parallèle, alors que ceux d'une `Mutation` sont exécutés __l'un après l'autre__, dans l'ordre, afin d'éviter les conflits d'état.
- __Retour de l'entité modifiée.__ Une mutation retourne généralement l'objet créé ou modifié. Le client peut ainsi mettre à jour son cache immédiatement, sans refaire de requête.

### 3.7 Abonnements

Les abonnements permettent au serveur de __pousser des événements__ vers le client (notifications, suivi en direct) :

```graphql
subscription SurveillerArticles {
  articlePublie {
    id
    titre
    auteur {
      nom
    }
  }
}
```

Contrairement à une requête ou à une mutation, qui produisent __une seule réponse__, un abonnement produit __une réponse à chaque événement__, tant que la connexion reste ouverte.

Cela repose sur une __connexion persistante__, par exemple __WebSockets__ ou __Server-Sent Events__ (SSE).

> [!info]
> Le choix du protocole de transport n'est pas défini par la spécification GraphQL elle-même : il dépend de l'implémentation du serveur et du client. Une opération `subscription` ne doit contenir qu'un seul champ racine.

### 3.8 Introspection

GraphQL intègre des __méta-champs__ qui permettent à un client ou à un outil (comme GraphiQL) d'interroger __le schéma lui-même__ :

| Méta-champ | Rôle |
|------------|------|
| `__schema` | Décrit l'ensemble du schéma (types, directives, types racines) |
| `__type(name: "...")` | Décrit un type précis |
| `__typename` | Retourne le nom du type de l'objet courant (utilisable partout) |

```graphql
{
  __type(name: "Utilisateur") {
    name
    fields {
      name
      type {
        name
        kind
      }
    }
  }
}
```

C'est ce qui rend possibles l'__autocomplétion__ et la __documentation auto-générée__ en développement.

> [!warning]
> L'introspection est souvent désactivée en production, car elle révèle toute la structure de l'API à qui l'interroge.

---

## 4. Développement côté serveur et résolution

### 4.1 Approches de conception

### 4.2 Cycle de vie d'une requête

### 4.3 Résolveurs

### 4.4 Agrégation de sources de données

---

## 5. Consommation côté client et outillage

### 5.1 Appels réseau et clients

### 5.2 Typage et génération de code

### 5.3 Outils d'exploration et de test

---

## 6. Comparaison avec REST et chois d'architecture

### 6.1 Comparaison technique avec REST

### 6.2 Mise en cache

### 6.3 Critères de décision

### 6.4 Architectures distribuées

---

## 7. Performance et optimisation

### 7.1 Problème N+1

### 7.2 Patron DataLoader

### 7.3 Pagination

### 7.4 Livraison incrémentale

---

## 8. Sécurité des API GraphQL

### 8.1 Vulnérabilités liées à la flexibilité des requêtes

### 8.2 Limitation et contrôle de la charge

### 8.3 Authentification et autorisation

### 8.4 Durcissement en production