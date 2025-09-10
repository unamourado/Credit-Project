# Diagramme de Navigation - Système POS

## Architecture de Navigation

```
┌─────────────────────────────────────────────────────────────────┐
│                        FRM_Login                                │
│                   (Authentification)                           │
└─────────────────────┬───────────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────────┐
│                   FRM_MenuPrincipal                            │
│                  (Menu Principal)                              │
│  ┌─────────────┬─────────────┬─────────────┬─────────────┐    │
│  │   Caisse    │   Stocks    │   Clients   │Fournisseurs │    │
│  │             │             │             │             │    │
│  └─────────────┴─────────────┴─────────────┴─────────────┘    │
│  ┌─────────────┬─────────────┬─────────────┬─────────────┐    │
│  │  Rapports   │    Admin    │   Alertes   │ Paramètres  │    │
│  │             │             │             │             │    │
│  └─────────────┴─────────────┴─────────────┴─────────────┘    │
└─────┬───────────┬───────────┬───────────┬───────────┬─────────┘
      │           │           │           │           │
      ▼           ▼           ▼           ▼           ▼

┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│   MODULE    │ │   MODULE    │ │   MODULE    │ │   MODULE    │ │   MODULE    │
│   CAISSE    │ │   STOCKS    │ │   CLIENTS   │ │FOURNISSEURS │ │   ADMIN     │
└─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘
```

## MODULE CAISSE - Flux de Navigation

```
FRM_MenuPrincipal
        │
        ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   FRM_Caisse    │◄──►│FRM_HistoriqueVentes│◄──►│  FRM_Retours    │
│   (Caisse)      │    │  (Historique)   │    │   (Retours)     │
└─────────────────┘    └─────────────────┘    └─────────────────┘
        │                       │                       │
        ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│ Nouveau Client  │    │ Détails Vente   │    │ Sélection Vente │
│                 │    │                 │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

## MODULE STOCKS - Flux de Navigation

```
FRM_MenuPrincipal
        │
        ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  FRM_Produits   │◄──►│ FRM_Categories  │    │FRM_GestionStock │
│   (Produits)    │    │ (Catégories)    │◄──►│   (Stocks)      │
└─────────────────┘    └─────────────────┘    └─────────────────┘
        │                                              │
        ▼                                              ▼
┌─────────────────┐                            ┌─────────────────┐
│ Fiche Produit   │                            │FRM_ProduitsPerdu│
│                 │                            │ (Pertes/Casse)  │
└─────────────────┘                            └─────────────────┘
```

## MODULE CLIENTS - Flux de Navigation

```
FRM_MenuPrincipal
        │
        ▼
┌─────────────────┐    ┌─────────────────┐
│   FRM_Clients   │◄──►│  FRM_Fidelite   │
│   (Clients)     │    │  (Fidélité)     │
└─────────────────┘    └─────────────────┘
        │                       │
        ▼                       ▼
┌─────────────────┐    ┌─────────────────┐
│  Fiche Client   │    │ Config Fidélité │
│                 │    │                 │
└─────────────────┘    └─────────────────┘
```

## MODULE FOURNISSEURS - Flux de Navigation

```
FRM_MenuPrincipal
        │
        ▼
┌─────────────────┐    ┌─────────────────┐
│FRM_Fournisseurs │◄──►│ FRM_Receptions  │
│ (Fournisseurs)  │    │  (Réceptions)   │
└─────────────────┘    └─────────────────┘
        │                       │
        ▼                       ▼
┌─────────────────┐    ┌─────────────────┐
│Fiche Fournisseur│    │ Nouvelle        │
│                 │    │ Réception       │
└─────────────────┘    └─────────────────┘
```

## MODULE ADMINISTRATION - Flux de Navigation

```
FRM_MenuPrincipal
        │
        ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  FRM_Employes   │◄──►│   FRM_Roles     │◄──►│FRM_Utilisateurs │
│  (Employés)     │    │   (Rôles)       │    │ (Utilisateurs)  │
└─────────────────┘    └─────────────────┘    └─────────────────┘
        │                       │                       │
        ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│ Fiche Employé   │    │Config Permissions│    │ Compte          │
│                 │    │                 │    │ Utilisateur     │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

## MODULE RAPPORTS - Flux de Navigation

```
FRM_MenuPrincipal
        │
        ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│ FRM_Dashboard   │◄──►│FRM_RapportsVentes│◄──►│FRM_RapportsStock│
│ (Tableau Bord)  │    │ (Rapp. Ventes)  │    │ (Rapp. Stock)   │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                │                       
                                ▼                       
                       ┌─────────────────┐              
                       │FRM_TopProduits  │              
                       │ (Top Produits)  │              
                       └─────────────────┘              
```

## FENÊTRES UTILITAIRES - Navigation Transversale

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  FRM_Alertes    │    │ FRM_Promotions  │    │FRM_Parametres   │
│   (Alertes)     │    │ (Promotions)    │    │ (Paramètres)    │
└─────────────────┘    └─────────────────┘    └─────────────────┘
        ▲                       ▲                       ▲
        │                       │                       │
        └───────────────────────┼───────────────────────┘
                                │
                       FRM_MenuPrincipal
```

## Règles de Navigation

### 1. Navigation Principale
- **Menu Principal** : Point central accessible depuis toutes les fenêtres
- **Barre de navigation** : Toujours visible avec modules principaux
- **Fil d'Ariane** : Indication du chemin de navigation actuel

### 2. Navigation Contextuelle
- **Boutons de relation** : Navigation directe entre entités liées
- **Onglets** : Pour les vues multiples d'une même entité
- **Fenêtres modales** : Pour les actions rapides sans perte de contexte

### 3. Raccourcis Clavier
- **F1** : Aide contextuelle
- **F2** : Nouveau
- **F3** : Rechercher
- **F4** : Modifier
- **F5** : Actualiser
- **F12** : Menu principal
- **Ctrl+S** : Sauvegarder
- **Échap** : Fermer/Annuler

### 4. États des Fenêtres
- **Maximisée** : Fenêtres principales (Caisse, Produits)
- **Normale** : Fenêtres de consultation
- **Modale** : Formulaires de saisie rapide
- **Flottante** : Alertes et notifications

### 5. Gestion des Droits
- **Masquage** : Fenêtres non autorisées invisibles
- **Grisage** : Fonctions non autorisées désactivées
- **Redirection** : Accès refusé avec message explicatif

Cette architecture de navigation assure une utilisation fluide et intuitive du système POS, avec des chemins logiques entre les différentes fonctionnalités et un respect des droits utilisateurs.