# Le carnet de crédit de l'épicerie

## Le problème
Les épiciers de quartier vendent à crédit et notent tout dans un carnet.
L'épicier a du mal à voir qui doit combien, et depuis quand.
La base calcule les dettes, repère les retards et aide à décider à qui faire encore crédit.

## Les tables
- `clients` : les personnes qui prennent à crédit
- `produits` : les articles notés dans le carnet
- `achats` : un passage à crédit (qui, quand)
- `lignes_achat` : le détail d'un achat (produit, quantité, prix)
- `paiements` : les sommes remboursées

```mermaid
erDiagram
    clients ||--o{ achats : fait
    clients ||--o{ paiements : effectue
    achats ||--o{ lignes_achat : contient
    produits ||--o{ lignes_achat : figure_dans
    clients {
        NUMBER client_id PK
        VARCHAR2 nom
        VARCHAR2 telephone UK
    }
    produits {
        NUMBER produit_id PK
        VARCHAR2 nom UK
        NUMBER prix
    }
    achats {
        NUMBER achat_id PK
        NUMBER client_id FK
        DATE date_achat
    }
    lignes_achat {
        NUMBER achat_id PK, FK
        NUMBER produit_id PK, FK
        NUMBER quantite
        NUMBER prix_unitaire
    }
    paiements {
        NUMBER paiement_id PK
        NUMBER client_id FK
        NUMBER montant
        DATE date_paiement
    }
```

## Exécution
Sur un schéma Oracle vide, lancer dans l'ordre : `01_schema.sql`, `02_data.sql`, `03_queries.sql`, `04_transaction.sql`.

## Ce qui est nouveau
La base ne fait pas que garder les dettes : elle propose une décision (accorder, prudence, refuser) selon la date du dernier paiement.

Toutes les données sont inventées.
