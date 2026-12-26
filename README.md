# Le carnet de crédit de l'épicerie

## Le problème
Les épiciers de quartier vendent à crédit et notent tout dans un carnet.
L'épicier a du mal à voir qui doit combien, qui dépasse son plafond, et depuis quand un client ne paie plus.
La base calcule les dettes, repère les retards de 30 jours et aide à décider à qui faire encore crédit.

## Les tables
- `clients` : les personnes qui prennent à crédit (contact et plafond)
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
