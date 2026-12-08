+++
title = "Notes de cours - GraphQL"
weight = 2
+++

## 1. Introduciton

__GraphQL__ est une des technologies les plus utilisé dans les applications web récentes. GraphQL est un langage de requête open source pour les API et c'est aussi un environnement d'exécution pour le backend. GraphQL est aujourd'hui utilisé par plusieurs compagnies qui mène l'industrie tel que __Meta, AWS, Github et Paypal__, pour en nommer quelques uns.

### 1.1 Origines

GraphQL fu créé en 2012 par __Meta (Facebook)__ pour répondres aux problèmes que les applicaitons mobiles avaient, soit le réseaux lents, les écrants complexes et les données relationnelles riches. Après 3 ans d'existance Meta le publie en open source. Depuis 2018, le language et ses spécifications sont gouverné par la __GraphQL Foundation__ (hébergé aau sein de la Linux Foundation). À ce jour la fondation font encore des mises à jour régulière des spécifications du langage et des son transport HTTP avec la denière mise à jour lors de l'écriture de ce cours étant en septembre 2026.

### 1.2 Problématiques résolues

* __Over-fetching__ : Avec une API classique une demande te retourne souvent l'intégralité d'une ressource (par exemple 25 champs pour un seul utilisateur) alors que l'interface n'a besoin que 2 de ces champs. Cela augmente inutilement la bande passante et le temps d'analyse du JSON.

* __Under-fetching__ : À L'inverse du over-fetching, des fois nous voulons afficher une vue complète d'une ressource ce qui prend plusieurs appels en cascade (exemple: `/users/42`, puis `/users/42/posts`, puis `/posts/9/comments`).

* __Évolution sans multiplication des versions__: Pour une API classique, lorsqu'une maintenance est fait sur l'API nous créons une nouvelle version. Alors au lieu d'avoir `/api/v1/...`, `/api/v2/...`, etc. GraphQL se base sur une approche de graph évolutif où l'on ajoute de nouveaux champs et où l'on rend progressivement obsolète les anciens.

### 1.3 Architecture générale et transport HTTP

Une API GraphQL repose sur 3 piliers:

1. Un point d'entrée unique qui reçoit des opérations formulées par le client.
2. Un contrat fortement typé (le schéma) qui définit précisément les données exposées et les opérations possibles.
3. Un moteur d'exécutoin qui valide la requête contre le schéma et appelle les fonctions de résolution corresponmdantes.

La spécification HTTP de GraphQL requière généralement d'envoyés les requêtes via HTTP `POST` avec un corps JSON contenant query, variables et éventuellement operationName. Les réponse utilisent les types MIME `application/graphql-response+json` ou `applicaiton/json`.

--- 

## 2. Modélisation et langage de définition de schéma

### 2.1 Types scalaires et types objets

### 2.2 Types abstraits et composés

### 2.3 Types d'entrée

### 2.4 Évolution du schéma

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