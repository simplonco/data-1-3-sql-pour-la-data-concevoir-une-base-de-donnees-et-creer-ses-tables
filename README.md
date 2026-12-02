---
title: "1.3 SQL pour la Data - Concevoir une base de données et créer ses tables"
description: "Découvre le langage SQL, les types de données, les clés et les contraintes d'intégrité, puis crée ta première base de données MySQL et ses tables."
show_toc: true
---

## Introduction

Dans la ressource 1.1, tu as appris à modéliser une base de données, puis dans la ressource 1.2, tu as installé **MySQL**, un système de gestion de bases de données relationnelles (SGBDR) open-source très répandu.

Il est maintenant temps de passer à la pratique et de créer ta première base de données dans MySQL.

Tu vas découvrir **SQL (Structured Query Language)**, le langage standardisé qui te permettra de communiquer avec MySQL pour créer et manipuler des bases de données.

## Objectifs

- ✅ Comprendre les concepts de base du langage SQL
- ✅ Maîtriser les types de données adaptés à chaque besoin
- ✅ Créer ta première base de données et ses tables
- ✅ Établir des relations entre les tables avec les contraintes d'intégrité fonctionnelle

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "1.2 SQL pour la Data - Installer un SGBD (MySQL comme exemple)"](https://simplonco.github.io/data-1-2-sql-pour-la-data-installer-un-sgbd-mysql-comme-exemple/)

## 1. Le langage SQL

SQL (Structured Query Language) est un langage informatique normalisé permettant d'interagir avec des bases de données relationnelles.  
Imagine SQL comme une langue commune que tous les systèmes de gestion de bases de données peuvent comprendre.

**Analogie simple** :  
Si les bases de données sont des bibliothèques, SQL est le langage que tu utilises pour demander au bibliothécaire de trouver, ranger, ajouter ou retirer des livres.
{:.alert-info}

Créé dans les années 1970, SQL est aujourd'hui normalisé par l'ISO (International Organization for Standardization) afin d'assurer la compatibilité entre différents SGBD.  
Il permet également de réaliser des opérations complexes comme les jointures multiples, la gestion des transactions et la création de vues pour simplifier les requêtes.

Le site sql.sh est une excellente ressource pour approfondir tes connaissances en SQL, pense à le rajouter à tes favoris.

[https://sql.sh/](https://sql.sh/)
{:.alert-info}

### Définition et caractéristiques

SQL présente plusieurs particularités :
- **Langage déclaratif** : Tu indiques ce que tu veux obtenir sans préciser comment le SGBD doit réaliser l'opération.
- **Optimisation automatique** : Le SGBD optimise l'exécution des requêtes pour fournir le résultat de la manière la plus efficace possible.
- **Standardisation** : SQL est universel et fonctionne avec la majorité des bases de données relationnelles.
- **Extensibilité** : Grâce aux procédures stockées, triggers et vues, SQL permet d'automatiser des tâches répétitives et de créer des solutions complexes.

Contrairement à des langages comme Python, SQL ne nécessite pas de détailler l'ordre d'exécution des instructions. L'optimiseur de requêtes du SGBD détermine l'ordre le plus efficace pour exécuter tes commandes.
{:.alert-warning}

### Les 4 types de requêtes SQL

Découvrons les principales familles de commandes SQL. Nous reviendrons sur chacune d'elles en détail par la suite.

**1. Requêtes d’interrogation (Data Query Language - DQL)**
{:.alert-info}

- Permettent d’extraire des données.
- Utilisent principalement le mot-clé `SELECT`.
{:.alert-info}

Exemple :

```sql
SELECT 
   * 
FROM 
   customer;
```

Ce code sélectionne toutes les colonnes de la table `customer`.

**2. Requêtes de manipulation des données (Data Manipulation Language - DML)**
{:.alert-info}

- Permettent d’ajouter, modifier ou supprimer des données.
- Utilisent des commandes comme `INSERT`, `UPDATE`, `DELETE`.
{:.alert-info}

Exemple :

```sql
INSERT INTO 
   customer (name, email) 
VALUES
   ('John', 'john.doe@wcs.com');
```

Cette commande insère un nouvel enregistrement dans la table `customer`.

**3. Requêtes de définition des données (Data Definition Language - DDL)**
{:.alert-info}

- Permettent de créer et de modifier la structure des bases de données et des tables.
- Incluent des instructions comme `CREATE`, `ALTER`, `DROP`.
{:.alert-info}

Exemple :

```sql
CREATE TABLE 
   customer (id INT, name VARCHAR(50));
```

Ce code crée une table `customer` avec deux colonnes.

```sql
ALTER TABLE customer
ADD email VARCHAR(100);
```

Cette commande ajoute la colonne `email` sans affecter les données existantes.

```sql
DROP TABLE customer;
```

Attention, cette commande **efface définitivement** la table `customer` et toutes ses données.

**4. Requêtes de contrôle des données (Data Control Language - DCL)**
{:.alert-info}

- Permettent de gérer les permissions et la sécurité des données.
- Utilisent des commandes comme `GRANT`, `REVOKE`.
{:.alert-info}

Exemple :

```sql
GRANT SELECT ON 
   customer 
TO 
   user1;
```

Cette commande autorise `user1` à effectuer des requêtes `SELECT` sur la table `customer`.

**EN RÉSUMÉ** :
{:.alert-info}

- Tu vas manipuler MySQL, l'un des SGBDR les plus utilisés.
- Tu communiqueras avec la base de données en utilisant SQL, un langage à la fois puissant et accessible.
{:.alert-info}

## 2. Les types de données en SQL

Les types de données structurent et contrôlent les informations stockées dans une base SQL, garantissant intégrité et performance.  
Choisir le bon type est crucial pour optimiser l’espace de stockage et assurer la fiabilité de tes données.

Voici les **principaux** types que tu utiliseras, bien qu'il en existe d'autres :

![](images/types-de-donnees-sql.png)

Le choix du type de données est essentiel :
{:.alert-warning}

- Un type trop large gaspille de l'espace.
- Un type trop restrictif peut entraîner des erreurs ou la perte de données.
- Le bon type améliore les performances des requêtes.
{:.alert-warning}

Exemple pour les types numériques :

![](images/types-numeriques-sql.png)

Imaginons que nous devons créer une table avec 100 000 articles. Utiliser un type `SMALLINT` pour l'identifiant peut être judicieux car il occupe moins d'espace qu'un `INTEGER/INT` classique.

## 3. Les clés et les contraintes d'intégrité en SQL

### Qu'est-ce qu'une clé ?

Une clé est comme l'adresse d'une maison dans une ville : elle identifie de manière unique un enregistrement ou relie différentes tables entre elles.

**Analogie**  
Si une base de données est un grand immeuble, les clés sont les numéros d'appartement permettant de retrouver chaque logement avec précision.
{:.alert-info}

### Les différents types de clés

#### Clé primaire (PRIMARY KEY - PK)

**Caractéristiques** :
{:.alert-info}

- Identifie de manière unique chaque enregistrement dans une table.
- Ne peut pas contenir de valeurs NULL.
- Est souvent un identifiant auto-incrémenté ou un code unique.
- Une table ne peut avoir qu'une seule clé primaire.
{:.alert-info}

Exemple :

```sql
CREATE TABLE customer (
    id INT AUTO_INCREMENT PRIMARY KEY,
    firstname VARCHAR(50) NOT NULL,
    lastname VARCHAR(50) NOT NULL
);
```

Dans cet exemple, `id` est la clé primaire qui garantit l'unicité de chaque client.

#### Clé étrangère (FOREIGN KEY - FK)

**Caractéristiques** :
{:.alert-info}

- Établit une relation entre deux tables.
- Fait référence à la clé primaire d'une autre table.
- Garantit l'intégrité référentielle en s'assurant que les données référencées existent.
{:.alert-info}

Exemple :

```sql
CREATE TABLE sale (
    id INT AUTO_INCREMENT PRIMARY KEY,
    sale_date DATE NOT NULL,
    customer_id INT NOT NULL,
    FOREIGN KEY (customer_id) REFERENCES customer(id)
);
```

Ici, `customer_id` dans la table `sale` est une clé étrangère liant chaque vente à un client.

**RELATION** :  
Dans la relation entre `sale` et `customer`, la clé étrangère `customer_id` montre qu'un client peut avoir plusieurs ventes, alors que chaque vente est associée à un seul client.
{:.alert-warning}

#### Clé composée (COMPOSITE KEY)

**Caractéristiques** :
{:.alert-info}

- Formée de deux ou plusieurs colonnes combinées.
- Peut servir de clé primaire ou de clé unique pour garantir l'unicité sur plusieurs colonnes.
{:.alert-info}

Exemple : Une table `reservation` pourrait utiliser une clé composée de `room_number` et `reservation_date`.

**INFORMATION** :  
D'autres types de clés existent, mais nous nous concentrerons sur les principaux dans cette ressource.
{:.alert-warning}

### Les autres contraintes d'intégrité

**1. NOT NULL**
{:.alert-info}

- Empêche une colonne de contenir des valeurs NULL.
- Assure que les informations essentielles sont toujours présentes.
{:.alert-info}

Exemple :

```sql
CREATE TABLE product (
    id INT AUTO_INCREMENT PRIMARY KEY,
    product_name VARCHAR(100) NOT NULL
);
```

**2. UNIQUE**
{:.alert-info}

- Garantit que toutes les valeurs d'une colonne sont distinctes.
- Utile pour des données comme les emails ou les numéros de téléphone.
{:.alert-info}

Exemple :

```sql
CREATE TABLE customer (
    id INT AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(100) UNIQUE
);
```

**3. AUTO_INCREMENT**
{:.alert-info}

- Génère automatiquement une valeur unique pour chaque nouvel enregistrement.
- Souvent utilisé pour les clés primaires.
{:.alert-info}

Exemple :

```sql
CREATE TABLE customer (
    id INT AUTO_INCREMENT PRIMARY KEY
);
```

#### Pourquoi les clés et contraintes sont-elles importantes ?

Les clés et contraintes d'intégrité apportent :
{:.alert-info}

- **Organisation** : Une structure logique pour tes données.
- **Intégrité** : La prévention des données incohérentes.
- **Performance** : Des recherches et jointures accélérées.
- **Relations claires** : Des liens précis entre les tables.
{:.alert-info}

**EN RÉSUMÉ** :
{:.alert-info}

- La clé primaire assure l'unicité de chaque enregistrement.
- La clé étrangère lie les tables entre elles.
- Les contraintes (NOT NULL, UNIQUE, AUTO_INCREMENT) garantissent la cohérence et la performance des données.
{:.alert-info}

{% capture quiz_data %}
[{"question": "Dans une table SQL, une clé primaire peut contenir des valeurs NULL ?", "options": ["VRAI", "FAUX"], "correct": 1}, {"question": "À quoi sert une clé étrangère ?", "options": ["À établir une relation entre deux tables", "À empêcher les valeurs NULL dans une colonne", "À générer automatiquement des identifiants uniques"], "correct": 0}, {"question": "Dans la relation \"un client peut avoir plusieurs ventes\", où se trouve la clé étrangère ?", "options": ["Dans la table customer", "Dans la table sale", "Les deux tables ont une clé étrangère"], "correct": 1}, {"question": "Parmi ces contraintes, lesquelles garantissent l'unicité des valeurs ?", "options": ["PRIMARY KEY", "UNIQUE", "NOT NULL", "FOREIGN KEY"], "correct": [0, 1]}, {"question": "Quelle contrainte ci-dessous n'est PAS une contrainte d'intégrité standard en SQL ?", "options": ["FOREIGN KEY", "PRIMARY KEY", "UNIQUE", "AUTO_INCREMENT"], "correct": 3}]
{% endcapture %}
{% include quiz.html data=quiz_data %}

## 4. Challenge guidé

Nous allons créer une base de données et ses tables pour gérer un système de ventes.

### Créer la base de données

````stepper
# Lancer MySQL Workbench
Ouvre MySQL Workbench, ton outil principal pour les ressources SQL.  
Clique sur "New Query Tab" comme illustré ci-dessous :

![](images/workbench-new-query-tab.png)

Tu verras un onglet nommé "SQL File 1" (le nom peut varier).

# Créer la base de données
Crée ta première base de données et sélectionne-la avec :

```sql
-- Créer la base de données
CREATE DATABASE sales_db;

-- Utiliser cette base
USE sales_db;
```

Pour exécuter ce code :
1. Copie-colle le code dans l'onglet "SQL File 1".
2. Sélectionne tout le code.
3. Clique sur l'icône en forme d'éclair pour exécuter.

![](images/workbench-executer-requete.png)

Si tout fonctionne, ta base de données apparaîtra dans la section "SCHEMAS" de MySQL Workbench.  
Sinon, rafraîchis la vue en cliquant sur l'icône de rafraîchissement :

![](images/workbench-rafraichir-schemas.png)
````

**BRAVO !** 🎉  
Tu viens de créer ta première base de données MySQL !
{:.alert-info}

- `CREATE DATABASE` pour la créer.
- `USE` pour la sélectionner.
{:.alert-info}

### Créer les tables

Ta base est vide, nous allons créer quatre tables pour notre système de ventes :
- **customer** : Pour gérer les clients.
- **product** : Pour gérer les produits.
- **sale** : Pour enregistrer les ventes.
- **sale_product** : Table intermédiaire pour gérer les produits de chaque vente.

**La table Customer**

Copie-colle le code suivant :

```sql
-- Table Customer
CREATE TABLE customer (
    id INT AUTO_INCREMENT PRIMARY KEY,
    firstname VARCHAR(50) NOT NULL,
    lastname VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    phone VARCHAR(15)
);
```

![](images/workbench-creation-table-customer.png)

Exécute la requête en plaçant le curseur après le point-virgule et en cliquant sur l'icône éclair.
{:.alert-warning}

Vérifie la création en rafraîchissant la vue des schémas :

![](images/workbench-schemas-table-customer.png)

**La table Product**

Crée la table des produits :

```sql
-- Table Product
CREATE TABLE product (
    id INT AUTO_INCREMENT PRIMARY KEY,
    product_name VARCHAR(100) NOT NULL,
    description VARCHAR(100) NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    stock INT NOT NULL
);
```

Cette table inclut :
- `id` : Identifiant unique.
- `product_name` : Nom du produit.
- `description` : Description (max 100 caractères).
- `price` : Prix avec 2 décimales.
- `stock` : Quantité en stock.

**La table Sale**

Créons la table des ventes :

```sql
-- Table Sale
CREATE TABLE sale (
    id INT AUTO_INCREMENT PRIMARY KEY,
    sale_date DATE NOT NULL,
    customer_id INT NOT NULL,
    FOREIGN KEY (customer_id) REFERENCES customer(id)
);
```

Les attributs :
- `id` : Identifiant unique.
- `sale_date` : Date de la vente.
- `customer_id` : Référence vers `customer`.

**La table Sale_Product**

Crée la table intermédiaire pour la relation plusieurs-à-plusieurs :

```sql
-- Table Sale_Product (relation n:m)
CREATE TABLE sale_product (
    sale_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL,
    PRIMARY KEY (sale_id, product_id),
    FOREIGN KEY (sale_id) REFERENCES sale(id),
    FOREIGN KEY (product_id) REFERENCES product(id)
);
```

Les points clés :
- `sale_id` : Référence vers `sale`.
- `product_id` : Référence vers `product`.
- `quantity` : Quantité du produit vendu.
- Clé primaire composée de `sale_id` et `product_id`.

Cette table est particulière car :
{:.alert-warning}

- Elle n'a pas d'identifiant propre.
- Sa clé primaire est composée de deux clés étrangères.
- Elle gère la relation plusieurs-à-plusieurs entre ventes et produits.
- Elle stocke la quantité de chaque produit dans une vente.
{:.alert-warning}

**EN CONCLUSION**
{:.alert-info}

MySQL est apprécié pour sa rapidité, sa fiabilité et sa simplicité d'utilisation.  
Ses fonctionnalités principales incluent :
{:.alert-info}

- Création de bases de données et de tables.
- Insertion, mise à jour et suppression de données.
- Requêtes pour extraire des informations.
- Jointures entre tables pour relier des données connexes.
- Fonctions d'agrégation (SUM, COUNT, AVG, etc.).
- Transactions pour garantir l'intégrité des données.
- Procédures stockées et déclencheurs pour automatiser des opérations.
{:.alert-info}

## 5. Challenge

Pour ce challenge, assure-toi d'avoir terminé le challenge guidé et compris la modélisation.

**1. Créer une nouvelle table `category`**  
Cette table doit posséder :
- `id` : entier, auto-incrémenté et clé primaire.
- `category_name` : texte obligatoire (max 50 caractères).
- `description` : texte (facultatif).

**2. Modifier la table `product`**  
Ajoute une colonne :
- `category_id` : référence vers la table `category`.

**LET'S DO THIS !**

### Critères de réussite

* La base de données et ses tables sont correctement créées.
* Les contraintes d'intégrité fonctionnelle sont bien appliquées.

---

[Voir la solution](solution){:.alert-info}
