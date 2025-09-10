# Spécifications Détaillées des Fenêtres Principales

## 1. FENÊTRE DE CAISSE (FRM_Caisse)

### Layout Principal
```
┌─────────────────────────────────────────────────────────────────────────────────┐
│ CAISSE - Session: [Utilisateur] | Date: [Date/Heure] | Caisse N°: [1]          │
├─────────────────────────────────────────────────────────────────────────────────┤
│ ┌─────────────────────────┐ ┌─────────────────────────┐ ┌───────────────────────┐ │
│ │     ZONE PRODUITS       │ │      ZONE PANIER        │ │     ZONE CLIENT       │ │
│ │                         │ │                         │ │                       │ │
│ │ [Recherche: ________]   │ │ Article  │Qté│Prix│Tot  │ │ Client: [Recherche]   │ │
│ │ [Code Barres: ______]   │ │ ──────────────────────── │ │ ───────────────────   │ │
│ │                         │ │ Produit1 │ 2 │15€ │30€  │ │ Nom: Jean Dupont      │ │
│ │ Catégorie: [Toutes ▼]   │ │ Produit2 │ 1 │25€ │25€  │ │ Tél: 01.23.45.67.89   │ │
│ │                         │ │ ──────────────────────── │ │ Points: 1250          │ │
│ │ ┌─────────────────────┐ │ │                         │ │                       │ │
│ │ │ Produit A    15.50€ │ │ │ Sous-total HT:   45.83€ │ │ [Nouveau Client]      │ │
│ │ │ Stock: 25           │ │ │ TVA (20%):        9.17€ │ │ [Utiliser Points]     │ │
│ │ └─────────────────────┘ │ │ TOTAL TTC:       55.00€ │ │                       │ │
│ │ ┌─────────────────────┐ │ │                         │ │                       │ │
│ │ │ Produit B    25.00€ │ │ │ [Modifier] [Supprimer]  │ │                       │ │
│ │ │ Stock: 12           │ │ │                         │ │                       │ │
│ │ └─────────────────────┘ │ └─────────────────────────┘ └───────────────────────┘ │
├─────────────────────────────────────────────────────────────────────────────────┤
│ ┌─────────────────────────────────────────────────────────────────────────────┐ │
│ │                           ZONE PAIEMENT                                     │ │
│ │ Mode: [Espèces ▼] | Montant: 55.00€ | Reçu: [____] | Rendu: [____]        │ │
│ │ [VALIDER VENTE] [SUSPENDRE] [ANNULER] [IMPRIMER TICKET]                    │ │
│ └─────────────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### Spécifications Fonctionnelles

#### Zone Produits
- **Recherche textuelle** : Nom produit (recherche partielle, insensible à la casse)
- **Recherche code-barres** : Scanner ou saisie manuelle
- **Filtre catégorie** : ComboBox avec toutes les catégories (CATEGORIES)
- **Grille produits** : 
  - Affichage : Nom, Prix TTC, Stock disponible
  - Double-clic ou bouton pour ajouter au panier
  - Couleur différente si stock < seuil d'alerte
  - Produit grisé si stock = 0

#### Zone Panier
- **Liste articles** : Table avec colonnes modifiables
- **Modification quantité** : Clic sur cellule quantité
- **Suppression article** : Bouton ou touche Suppr
- **Calculs automatiques** :
  - Sous-total HT = Σ(Prix HT × Quantité)
  - TVA = Sous-total HT × Taux TVA
  - Total TTC = Sous-total HT + TVA

#### Zone Client
- **Recherche client** : Par nom ou téléphone
- **Affichage infos** : Nom, téléphone, points fidélité
- **Nouveau client** : Ouverture formulaire rapide
- **Utilisation points** : Application automatique des réductions

#### Zone Paiement
- **Modes de paiement** : Liste depuis MODE_PAIEMENT
- **Calcul rendu** : Automatique si paiement espèces
- **Validation** : Contrôles avant enregistrement
- **Actions** :
  - Valider : Enregistre vente + détails + met à jour stock
  - Suspendre : Sauvegarde temporaire
  - Annuler : Vide le panier
  - Imprimer : Génère ticket de caisse

### Règles de Gestion

1. **Stock** : Vérification disponibilité avant ajout panier
2. **TVA** : Calcul selon taux produit (PRODUITS.tva)
3. **Fidélité** : Attribution points selon règles définies
4. **Numérotation** : Auto-incrémentation VENTES.IDVENTES
5. **Traçabilité** : Enregistrement employé connecté

---

## 2. FENÊTRE GESTION PRODUITS (FRM_Produits)

### Layout Principal
```
┌─────────────────────────────────────────────────────────────────────────────────┐
│ GESTION DES PRODUITS                                                            │
├─────────────────────────────────────────────────────────────────────────────────┤
│ ┌─────────────────────────┐ ┌─────────────────────────────────────────────────┐ │
│ │    FICHE PRODUIT        │ │             LISTE DES PRODUITS                  │ │
│ │                         │ │                                                 │ │
│ │ Code: [____________]    │ │ Recherche: [____________] Catégorie: [Tous ▼]   │ │
│ │ Nom: [_____________]    │ │ ─────────────────────────────────────────────── │ │
│ │ Code-barres: [_______]  │ │ │Code │Nom      │Catégorie│Prix │Stock│Statut│ │ │
│ │                         │ │ ├─────┼─────────┼─────────┼─────┼─────┼──────┤ │ │
│ │ Catégorie: [Alimentaire▼│ │ │P001 │Produit A│Aliment. │15.50│  25 │ OK   │ │ │
│ │                         │ │ │P002 │Produit B│Boisson  │25.00│  12 │ OK   │ │ │
│ │ Prix vente: [______] €  │ │ │P003 │Produit C│Aliment. │ 8.90│   3 │⚠Faible│ │ │
│ │ TVA: [____] %           │ │ │P004 │Produit D│Hygiène  │12.30│   0 │❌Vide │ │ │
│ │ Marge: [____] %         │ │ └─────┴─────────┴─────────┴─────┴─────┴──────┘ │ │
│ │                         │ │                                                 │ │
│ │ ┌─────────────────────┐ │ │ [Nouveau] [Modifier] [Supprimer] [Historique]   │ │
│ │ │   STOCK ACTUEL      │ │ │                                                 │ │
│ │ │ Quantité: 25        │ │ │                                                 │ │
│ │ │ Seuil alerte: 5     │ │ │                                                 │ │
│ │ │ Date expir.: 31/12  │ │ │                                                 │ │
│ │ └─────────────────────┘ │ │                                                 │ │
│ │                         │ │                                                 │ │
│ │ [Enregistrer] [Annuler] │ │                                                 │ │
│ └─────────────────────────┘ └─────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### Spécifications Fonctionnelles

#### Fiche Produit
- **Code produit** : Auto-généré ou manuel, unique
- **Nom** : Obligatoire, 100 caractères max
- **Code-barres** : Unique, validation format
- **Catégorie** : Sélection depuis CATEGORIES
- **Prix/TVA/Marge** : Contrôles numériques, cohérence
- **Stock** : Liaison avec table STOCK

#### Liste Produits
- **Recherche** : Temps réel sur nom/code
- **Filtrage** : Par catégorie, statut stock
- **Tri** : Colonnes cliquables
- **Indicateurs visuels** :
  - ⚠️ Stock faible (< seuil)
  - ❌ Stock vide (= 0)
  - 📅 Proche expiration

#### Actions
- **Nouveau** : Vide le formulaire
- **Modifier** : Charge données sélectionnées
- **Supprimer** : Avec confirmation + vérification utilisation
- **Historique** : Mouvements de stock du produit

---

## 3. FENÊTRE HISTORIQUE VENTES (FRM_HistoriqueVentes)

### Layout Principal
```
┌─────────────────────────────────────────────────────────────────────────────────┐
│ HISTORIQUE DES VENTES                                                           │
├─────────────────────────────────────────────────────────────────────────────────┤
│ FILTRES: Du [01/09/2025] Au [10/09/2025] Employé:[Tous▼] Client:[Tous▼]        │
│ Mode paiement:[Tous▼] [Rechercher] [Réinitialiser]                              │
├─────────────────────────────────────────────────────────────────────────────────┤
│ ┌─────────────────────────────────────────────────────────────────────────────┐ │
│ │                           LISTE DES VENTES                                  │ │
│ │ ─────────────────────────────────────────────────────────────────────────── │ │
│ │ │N°Vente│Date/Heure     │Client      │Employé  │Mode Paiem.│Total │Actions││ │
│ │ ├───────┼───────────────┼────────────┼─────────┼───────────┼──────┼───────┤│ │
│ │ │V00001 │10/09 14:30:25 │Jean Dupont │Marie L. │Espèces    │55.00€│[👁][🖨]││ │
│ │ │V00002 │10/09 14:35:12 │-           │Marie L. │Carte      │23.50€│[👁][🖨]││ │
│ │ │V00003 │10/09 14:42:08 │Sophie M.   │Marie L. │Espèces    │78.90€│[👁][🖨]││ │
│ │ └───────┴───────────────┴────────────┴─────────┴───────────┴──────┴───────┘│ │
│ │ Total période: 157.40€ | Nombre ventes: 3 | Panier moyen: 52.47€            │ │
│ └─────────────────────────────────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────────────────────────────┤
│ ┌─────────────────────────────────────────────────────────────────────────────┐ │
│ │                         DÉTAILS VENTE SÉLECTIONNÉE                          │ │
│ │ Vente N°: V00001 | Date: 10/09/2025 14:30:25 | Client: Jean Dupont         │ │
│ │ ─────────────────────────────────────────────────────────────────────────── │ │
│ │ │Produit        │Quantité│Prix Unit.│Total │TVA │                          ││ │
│ │ ├───────────────┼────────┼──────────┼──────┼────┤                          ││ │
│ │ │Produit A      │   2    │  15.50€  │31.00€│20% │                          ││ │
│ │ │Produit B      │   1    │  25.00€  │25.00€│20% │                          ││ │
│ │ └───────────────┴────────┴──────────┴──────┴────┘                          │ │
│ │ Sous-total HT: 46.67€ | TVA: 9.33€ | Total TTC: 55.00€                     │ │
│ │ [Retour Produit] [Réimprimer Ticket] [Dupliquer Vente]                     │ │
│ └─────────────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### Spécifications Fonctionnelles

#### Filtres de Recherche
- **Période** : DatePicker avec raccourcis (Aujourd'hui, Semaine, Mois)
- **Employé** : ComboBox avec tous les employés actifs
- **Client** : ComboBox avec recherche incrémentale
- **Mode paiement** : Depuis table MODE_PAIEMENT
- **Bouton Rechercher** : Applique filtres avec pagination
- **Bouton Réinitialiser** : Remet filtres par défaut

#### Liste des Ventes
- **Pagination** : 50 ventes par page
- **Tri** : Par date (desc par défaut), montant, client
- **Actions** :
  - 👁️ Voir détails (charge section du bas)
  - 🖨️ Réimprimer ticket
- **Statistiques** : Totaux période en temps réel

#### Détails Vente
- **Informations générales** : N°, date, client, employé
- **Détails produits** : Table avec calculs TVA
- **Actions spéciales** :
  - Retour produit : Ouvre FRM_Retours
  - Dupliquer : Recharge panier en caisse
  - Réimprimer : Génère nouveau ticket

---

## 4. FENÊTRE TABLEAU DE BORD (FRM_Dashboard)

### Layout Principal
```
┌─────────────────────────────────────────────────────────────────────────────────┐
│ TABLEAU DE BORD - Aujourd'hui: 10/09/2025                                      │
├─────────────────────────────────────────────────────────────────────────────────┤
│ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ │
│ │ CA DU JOUR  │ │NB VENTES    │ │PANIER MOYEN │ │CLIENTS      │ │ ALERTES     │ │
│ │   1,247€    │ │     23      │ │   54.22€    │ │     18      │ │      3      │ │
│ │ ↗️ +12.5%   │ │ ↗️ +8.7%    │ │ ↗️ +3.2%    │ │ ↗️ +2       │ │ ⚠️ Stock    │ │
│ └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘ │
├─────────────────────────────────────────────────────────────────────────────────┤
│ ┌─────────────────────────────────────┐ ┌─────────────────────────────────────┐ │
│ │       ÉVOLUTION CA (7 JOURS)        │ │         TOP 5 PRODUITS              │ │
│ │  1400€ ┌─┐                          │ │ ─────────────────────────────────── │ │
│ │  1200€ │ │ ┌─┐                      │ │ 1. Produit A        45 ventes       │ │
│ │  1000€ │ │ │ │ ┌─┐                  │ │ 2. Produit B        38 ventes       │ │
│ │   800€ │ │ │ │ │ │ ┌─┐              │ │ 3. Produit C        32 ventes       │ │
│ │   600€ │ │ │ │ │ │ │ │ ┌─┐          │ │ 4. Produit D        28 ventes       │ │
│ │   400€ │ │ │ │ │ │ │ │ │ │ ┌─┐      │ │ 5. Produit E        25 ventes       │ │
│ │   200€ │ │ │ │ │ │ │ │ │ │ │ │      │ │                                     │ │
│ │     0€ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘      │ │ [Voir détails]                     │ │
│ │        4   5   6   7   8   9  10    │ │                                     │ │
│ └─────────────────────────────────────┘ └─────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────────────────────────────┤
│ ┌─────────────────────────────────────┐ ┌─────────────────────────────────────┐ │
│ │     RÉPARTITION PAIEMENTS           │ │           ALERTES SYSTÈME           │ │
│ │                                     │ │ ─────────────────────────────────── │ │
│ │    Espèces: 45% (561€)             │ │ ⚠️ Stock faible: 5 produits         │ │
│ │    Carte: 35% (437€)               │ │ 📅 Expiration proche: 2 produits    │ │
│ │    Chèque: 15% (187€)              │ │ 💰 Compte client négatif: 1         │ │
│ │    Autre: 5% (62€)                 │ │                                     │ │
│ │                                     │ │ [Traiter alertes]                   │ │
│ └─────────────────────────────────────┘ └─────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### Spécifications Fonctionnelles

#### KPI Principaux
- **CA du jour** : Somme VENTES.total pour date courante
- **Nb ventes** : Comptage VENTES pour date courante
- **Panier moyen** : CA / Nb ventes
- **Clients** : Nombre clients distincts du jour
- **Alertes** : Comptage ALERTES avec statut = 'En attente'
- **Évolution** : Comparaison avec jour précédent (% et flèche)

#### Graphiques
- **Évolution CA** : Histogramme 7 derniers jours
- **Top produits** : Requête sur DETAILS_VENTE avec SUM(quantite)
- **Répartition paiements** : Camembert depuis MODE_PAIEMENT

#### Alertes Système
- **Stock faible** : STOCK.quantite < STOCK.seuil_alerte
- **Expiration proche** : STOCK.date_expiration dans les 7 jours
- **Comptes négatifs** : COMPTES_CLIENTS.solde < 0

#### Actualisation
- **Automatique** : Toutes les 5 minutes
- **Manuelle** : Bouton actualiser
- **Temps réel** : Mise à jour après chaque vente

Cette conception détaillée assure une interface utilisateur optimale pour les fonctions critiques du système POS, avec une attention particulière à l'ergonomie et à la performance.