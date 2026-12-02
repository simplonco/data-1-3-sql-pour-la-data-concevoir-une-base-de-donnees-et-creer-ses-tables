---
title: "1.3 SQL pour la Data - Concevoir une base de données et créer ses tables - Solution"
description: "Découvre le langage SQL, les types de données, les clés et les contraintes d'intégrité, puis crée ta première base de données MySQL et ses tables."
show_toc: true
parent: "1.3 SQL pour la Data - Concevoir une base de données et créer ses tables"
---

```sql
-- Table Category

CREATE TABLE category (
    id INT AUTO_INCREMENT PRIMARY KEY,
    category_name VARCHAR(50) NOT NULL UNIQUE,
    description TEXT
);


-- Ajouter une clé étrangère dans la table product

ALTER TABLE product 
   ADD COLUMN category_id INT,
   ADD FOREIGN KEY (category_id) REFERENCES category(id);
```
