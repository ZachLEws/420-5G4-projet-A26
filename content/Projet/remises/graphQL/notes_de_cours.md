+++
title = "Notes de cours - GraphQL"
weight = 2
+++

## 1. Introduciton

__GraphQL__ est l'une des technologies les plus utilisé dans les applications web récentes. C'est à la fois :

* un __langage de requête__ open source pour les API ;
* un __environnement d'exécution__ côté backend, qui répond à ces requêtes avec les données existantes.

Il est aujourd'hui utilisé par plusieurs entreprises qui mènent l'industrie, comme **Meta, AWS, GitHub et PayPal**, pour n'en nommer que quelques-unes.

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

Dans une API classique, une modification importante entraîne souvent la création d'une nouvelle version (`/api/v1/...`, `/api/v2/...`, etc.). GraphQL repose plutôt sur un **graphe évolutif** : on ajoute de nouveaux champs et on rend progressivement obsolètes les anciens (voir la section [2.5](#25-évolution-du-schéma)).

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

Une API GraphQL repose sur **3 piliers** :

1. **Un point d'entrée unique** qui reçoit les opérations formulées par le client.
2. **Un contrat fortement typé** (le schéma) qui définit précisément les données exposées et les opérations possibles.
3. **Un moteur d'exécution** qui valide la requête contre le schéma, puis appelle les fonctions de résolution (*resolvers*) correspondantes.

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

Le **SDL** (*Schema Definition Language*) permet de décrire le contrat de l'API indépendamment du langage de programmation utilisé par le serveur.

### 2.1 Types scalaires

GraphQL définit **5 types scalaires** intégrés :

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

Par défaut, tout champ peut être `null`. Le `!` signifie qu'un champ est **non nullable**.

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
> **Interface ou union ?** Utilisez une `interface` quand les types partagent des champs (ex. `id` et `titre`). Utilisez une `union` quand ils n'ont rien en commun mais peuvent apparaître au même endroit (ex. un résultat de recherche).

### 2.3 Types d'entrée

Les paramètres complexes d'une requête ou d'une mutation utilisent le mot-clé `input` (et non `type`, car un type objet peut contenir des arguments ou des cycles incompatibles avec une entrée JSON) :

```graphql
input CreationArticleInput{
    titre: String!
    corps: String!
    auteurId: ID!
}
```

> [!tip]
> La directive `@oneOf` permet de définir un type d'entrée polymorphe où **exactement un** des champs doit être fourni (par exemple rechercher un utilisateur soit par `id`, soit par `courriel`, mais pas les deux) :
>
> ```graphql
> input CritereUtilisateur @oneOf {
>   id: ID
>   courriel: String
> }
> ```
>
> Les champs d'un type `@oneOf` doivent être nullables.

### 2.4 Types racines : Query, Mutation et Subscription

Les types racines sont les **points d'entrée** du schéma : tout ce qu'un client peut demander part de l'un d'eux.

| Type racine | Rôle | Exemple |
|-------------|------|---------|
| `Query` | Lire des données | Obtenir un utilisateur |
| `Mutation` | Modifier des données | Créer un article |
| `Subscription` | Recevoir des données en continu | Être notifié à la publication d'un article |

```graphql
type Query {
  utilisateur(id: ID!): Utilisateur
  trouverUtilisateur(critere: CritereUtilisateur!): Utilisateur
  rechercher(terme: String!): [ResultatRecherche!]!
}

type Mutation {
  creerArticle(input: CreationArticleInput!): Article!
}

type Subscription {
  articlePublie: Article!
}
```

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

### 3.1 Requêtes

### 3.2 Fragments

### 3.3 Mutations

### 3.4 Abonnements

### 3.5 Introspection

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