<div align="center">

# Application de gestion commerciale

**Phase 2 · Cahier d'analyse**

*Informatisation d'un commerce de mode et de cosmétiques approvisionné en Afrique de l'Ouest*

`Version 1.0 · validée le 8 décembre 2026`

</div>

| | |
| --- | --- |
| **Maître d'ouvrage** | La propriétaire du commerce, Yaoundé (Cameroun) |
| **Chef de projet** | Florelle TCHINDA |
| **Date** | 8 décembre 2026 |
| **Portée** | Acteurs, cas d'utilisation, diagrammes et modèle du domaine. Aucun choix technique. |

## Table des matières

- [1. Introduction](#1-introduction)
  - [Objet du document](#objet-du-document)
  - [Périmètre](#périmètre)
  - [Références et conventions](#références-et-conventions)
- [2. Acteurs](#2-acteurs)
- [3. Inventaire des cas d'utilisation](#3-inventaire-des-cas-dutilisation)
- [4. Diagrammes de cas d'utilisation](#4-diagrammes-de-cas-dutilisation)
  - [Légende](#légende)
  - [A. Catalogue](#a-catalogue)
  - [B. Approvisionnement](#b-approvisionnement)
  - [C. Stock](#c-stock)
  - [D. Clients](#d-clients)
  - [E1. Commandes](#e1-commandes)
  - [E2. Ventes et saisie quotidienne](#e2-ventes-et-saisie-quotidienne)
  - [F. Livraison](#f-livraison)
  - [G. Paiements et dettes](#g-paiements-et-dettes)
  - [H. Dépenses et résultats](#h-dépenses-et-résultats)
  - [I. Administration](#i-administration)
- [5. Descriptions des cas d'utilisation](#5-descriptions-des-cas-dutilisation)
  - [UC01 · Gérer les catégories](#uc01--gérer-les-catégories)
  - [UC02 · Gérer les produits et leurs variantes](#uc02--gérer-les-produits-et-leurs-variantes)
  - [UC03 · Rechercher un produit](#uc03--rechercher-un-produit)
  - [UC04 · Gérer les fournisseurs](#uc04--gérer-les-fournisseurs)
  - [UC05 · Gérer les voyages](#uc05--gérer-les-voyages)
  - [UC06 · Enregistrer les achats d'un voyage](#uc06--enregistrer-les-achats-dun-voyage)
  - [UC07 · Enregistrer les frais d'un voyage](#uc07--enregistrer-les-frais-dun-voyage)
  - [UC08 · Consulter le stock](#uc08--consulter-le-stock)
  - [UC09 · Enregistrer une sortie hors vente](#uc09--enregistrer-une-sortie-hors-vente)
  - [UC10 · Corriger une quantité après comptage](#uc10--corriger-une-quantité-après-comptage)
  - [UC11 · Enregistrer et modifier un client](#uc11--enregistrer-et-modifier-un-client)
  - [UC12 · Consulter le compte d'un client](#uc12--consulter-le-compte-dun-client)
  - [UC13 · Enregistrer une commande anticipée](#uc13--enregistrer-une-commande-anticipée)
  - [UC14 · Confirmer une commande anticipée](#uc14--confirmer-une-commande-anticipée)
  - [UC15 · Enregistrer une commande sur stock](#uc15--enregistrer-une-commande-sur-stock)
  - [UC16 · Enregistrer la vente](#uc16--enregistrer-la-vente)
  - [UC17 · Annuler une commande](#uc17--annuler-une-commande)
  - [UC18 · Enregistrer un retour d'article](#uc18--enregistrer-un-retour-darticle)
  - [UC19 · Consulter les commandes par statut](#uc19--consulter-les-commandes-par-statut)
  - [UC20 · Saisir les comptes d'une journée](#uc20--saisir-les-comptes-dune-journée)
  - [UC21 · Gérer les tarifs de livraison et d'expédition](#uc21--gérer-les-tarifs-de-livraison-et-dexpédition)
  - [UC22 · Enregistrer un versement](#uc22--enregistrer-un-versement)
  - [UC23 · Enregistrer un remboursement](#uc23--enregistrer-un-remboursement)
  - [UC24 · Consulter la liste des débiteurs](#uc24--consulter-la-liste-des-débiteurs)
  - [UC25 · Générer un relevé de compte](#uc25--générer-un-relevé-de-compte)
  - [UC26 · Consulter les clients à relancer](#uc26--consulter-les-clients-à-relancer)
  - [UC27 · Enregistrer une dépense de livraison](#uc27--enregistrer-une-dépense-de-livraison)
  - [UC28 · Consulter le bilan d'un voyage](#uc28--consulter-le-bilan-dun-voyage)
  - [UC29 · Comparer les voyages et consulter les statistiques](#uc29--comparer-les-voyages-et-consulter-les-statistiques)
  - [UC30 · Consulter le tableau de bord](#uc30--consulter-le-tableau-de-bord)
  - [UC31 · S'authentifier](#uc31--sauthentifier)
  - [UC32 · Gérer les comptes utilisateurs](#uc32--gérer-les-comptes-utilisateurs)
  - [UC33 · Sauvegarder et restaurer les données](#uc33--sauvegarder-et-restaurer-les-données)
  - [UC34 · Consulter l'historique des modifications](#uc34--consulter-lhistorique-des-modifications)
  - [UC35 · Régler le délai de relance](#uc35--régler-le-délai-de-relance)
- [6. Diagrammes d'états](#6-diagrammes-détats)
  - [Cycle de vie d'une commande](#cycle-de-vie-dune-commande)
  - [Cycle de vie d'un voyage](#cycle-de-vie-dun-voyage)
- [7. Diagramme d'activité : saisie d'une journée](#7-diagramme-dactivité--saisie-dune-journée)
- [8. Modèle du domaine](#8-modèle-du-domaine)
  - [Lecture du modèle](#lecture-du-modèle)
  - [Dictionnaire des classes](#dictionnaire-des-classes)
  - [Choix de modélisation à noter](#choix-de-modélisation-à-noter)

## 1. Introduction

### Objet du document

Ce cahier d'analyse décrit ce que l'application de gestion commerciale doit faire, du point de vue de ses utilisatrices : qui l'utilise, pour quelles tâches, dans quel ordre, et quelles informations elle conserve. Il traduit en modèles les besoins du cahier des charges v1.0, validé le 8 décembre 2026.

Comme le cahier des charges, il ne contient **aucun choix technique**. Les langages, outils, bases de données et écrans seront décidés dans le cahier de conception (phase 3), à partir de ce document.

### Périmètre

L'analyse couvre la version 1 : saisie sur ordinateur par la gestionnaire. Les besoins prévus pour la version 2 (BF05, BF42, BF44), dont l'utilisation par la propriétaire sur téléphone, en sont exclus.

### Références et conventions

- Les références **BF** (besoins fonctionnels), **ENF** (exigences non fonctionnelles) et **RG** (règles de gestion) renvoient au cahier des charges v1.0.
- Chaque cas d'utilisation porte un identifiant **UC** (de l'anglais *use case*), de UC01 à UC35.
- La règle RG24 (aucune suppression, toute correction est tracée) s'applique à tous les cas qui modifient des données.

## 2. Acteurs

Un acteur est un rôle tenu par une personne qui utilise directement l'application.

| Acteur | Type | Rôle |
| --- | --- | --- |
| Gestionnaire | Principal | Toutes les opérations courantes : catalogue, voyages, stock, clients, commandes, versements, résultats. |
| Administratrice | Principal, spécialisation de la Gestionnaire | Tout ce que fait la gestionnaire, plus les comptes utilisateurs, les sauvegardes, l'historique des modifications et le réglage du délai de relance. En version 1, la même personne tient les deux rôles, mais ils restent distincts pour les droits. |

**Ne sont pas des acteurs**, car ils n'utilisent pas l'application : les clients, les fournisseurs, les livreurs et le groupe WhatsApp. Le relevé de compte est produit par l'application, mais c'est la gestionnaire qui l'envoie. La propriétaire deviendra actrice en version 2.

La liste des clients à relancer est calculée chaque fois que l'application est ouverte : aucun acteur extérieur, comme une horloge, n'est nécessaire.

## 3. Inventaire des cas d'utilisation

| Cas | Intitulé | Domaine | Acteur | Besoins |
| --- | --- | --- | --- | --- |
| UC01 | Gérer les catégories | Catalogue | Gestionnaire | BF01 |
| UC02 | Gérer les produits et leurs variantes | Catalogue | Gestionnaire | BF02, BF03 |
| UC03 | Rechercher un produit | Catalogue | Gestionnaire | BF04 |
| UC04 | Gérer les fournisseurs | Approvisionnement | Gestionnaire | BF07 |
| UC05 | Gérer les voyages | Approvisionnement | Gestionnaire | BF06 |
| UC06 | Enregistrer les achats d'un voyage | Approvisionnement | Gestionnaire | BF08, BF11 |
| UC07 | Enregistrer les frais d'un voyage | Approvisionnement | Gestionnaire | BF09 |
| UC08 | Consulter le stock | Stock | Gestionnaire | BF12, BF13 |
| UC09 | Enregistrer une sortie hors vente | Stock | Gestionnaire | BF14 |
| UC10 | Corriger une quantité après comptage | Stock | Gestionnaire | BF16 |
| UC11 | Enregistrer et modifier un client | Clients | Gestionnaire | BF17, BF20 |
| UC12 | Consulter le compte d'un client | Clients | Gestionnaire | BF18, BF19, BF32, BF46 |
| UC13 | Enregistrer une commande anticipée | Commandes et ventes | Gestionnaire | BF21 |
| UC14 | Confirmer une commande anticipée | Commandes et ventes | Gestionnaire | BF22 |
| UC15 | Enregistrer une commande sur stock | Commandes et ventes | Gestionnaire | BF23, BF24, BF25, BF27 |
| UC16 | Enregistrer la vente | Commandes et ventes | Gestionnaire | BF26 |
| UC17 | Annuler une commande | Commandes et ventes | Gestionnaire | BF28 |
| UC18 | Enregistrer un retour d'article | Commandes et ventes | Gestionnaire | BF15 |
| UC19 | Consulter les commandes par statut | Commandes et ventes | Gestionnaire | BF30 |
| UC20 | Saisir les comptes d'une journée | Commandes et ventes | Gestionnaire | BF29 |
| UC21 | Gérer les tarifs de livraison et d'expédition | Livraison | Gestionnaire | BF37 |
| UC22 | Enregistrer un versement | Paiements et dettes | Gestionnaire | BF31 |
| UC23 | Enregistrer un remboursement | Paiements et dettes | Gestionnaire | BF35 |
| UC24 | Consulter la liste des débiteurs | Paiements et dettes | Gestionnaire | BF33 |
| UC25 | Générer un relevé de compte | Paiements et dettes | Gestionnaire | BF34 |
| UC26 | Consulter les clients à relancer | Paiements et dettes | Gestionnaire | BF36 |
| UC27 | Enregistrer une dépense de livraison | Dépenses et résultats | Gestionnaire | BF38 |
| UC28 | Consulter le bilan d'un voyage | Dépenses et résultats | Gestionnaire | BF10, BF39, BF40 |
| UC29 | Comparer les voyages et consulter les statistiques | Dépenses et résultats | Gestionnaire | BF41, BF43 |
| UC30 | Consulter le tableau de bord | Dépenses et résultats | Gestionnaire | BF45, BF46, BF47 |
| UC31 | S'authentifier | Administration | Gestionnaire, Administratrice | BF48 |
| UC32 | Gérer les comptes utilisateurs | Administration | Administratrice | BF49 |
| UC33 | Sauvegarder et restaurer les données | Administration | Administratrice | BF50 |
| UC34 | Consulter l'historique des modifications | Administration | Administratrice | BF51 |
| UC35 | Régler le délai de relance | Administration | Administratrice | BF36 |

<div class="pb"></div>

## 4. Diagrammes de cas d'utilisation

### Légende

| Élément | Signification |
| --- | --- |
| Ellipse pleine | Cas d'utilisation du domaine représenté. |
| Ellipse en pointillés | Cas d'utilisation d'un autre domaine, montré pour ses liens. |
| «include» | Le cas de départ réalise toujours le cas pointé. Exemple : saisir une journée inclut toujours l'enregistrement d'une commande. |
| «extend» | Le cas de départ s'ajoute parfois au cas pointé, sous condition. Exemple : un versement peut s'ajouter à la saisie d'une journée, si le client paie. |
| Flèche à triangle entre acteurs | L'administratrice peut faire tout ce que fait la gestionnaire, plus ses propres cas. |

### A. Catalogue

![](diagrammes/a-catalogue.png)

### B. Approvisionnement

![](diagrammes/b-approvisionnement.png)

### C. Stock

![](diagrammes/c-stock.png)

### D. Clients

![](diagrammes/d-clients.png)

### E1. Commandes

![](diagrammes/e1-commandes.png)

### E2. Ventes et saisie quotidienne

![](diagrammes/e2-ventes.png)

### F. Livraison

![](diagrammes/f-livraison.png)

### G. Paiements et dettes

![](diagrammes/g-paiements.png)

### H. Dépenses et résultats

![](diagrammes/h-resultats.png)

### I. Administration

![](diagrammes/i-administration.png)

<div class="pb"></div>

## 5. Descriptions des cas d'utilisation

Chaque cas d'utilisation est décrit selon le même modèle : une fiche d'identité, un scénario nominal (le déroulement normal), des scénarios alternatifs (variantes normales du déroulement) et des scénarios d'exception (situations d'erreur). Les numéros entre parenthèses renvoient aux étapes du scénario nominal. Les références BF et RG renvoient au cahier des charges v1.0.

Les cas sont présentés dans l'ordre de leur numéro.

### UC01 · Gérer les catégories

| Rubrique | Contenu |
| --- | --- |
| Acteur | Gestionnaire |
| Objectif | Créer, renommer et consulter les catégories de produits. |
| Références | BF01 · RG24 |
| Préconditions | La gestionnaire est authentifiée. |
| Postconditions | La catégorie est enregistrée et disponible pour classer les produits. |

**Scénario nominal**

1. La gestionnaire ouvre la liste des catégories.
2. Le système affiche les catégories existantes et le nombre de produits de chacune.
3. La gestionnaire crée une catégorie en saisissant son nom.
4. Le système enregistre la catégorie.

**Scénarios alternatifs**

- **A1 · Renommer (3).** La gestionnaire modifie le nom d'une catégorie existante. Les produits rattachés restent dans la catégorie.
- **A2 · Désactiver (3).** Une catégorie qui n'est plus utilisée est désactivée et n'est plus proposée, sans être supprimée (RG24).

**Scénarios d'exception**

- **E1 · Doublon (4).** Une catégorie du même nom existe déjà : le système refuse la création.

<div class="pb"></div>

### UC02 · Gérer les produits et leurs variantes

| Rubrique | Contenu |
| --- | --- |
| Acteur | Gestionnaire |
| Objectif | Décrire un produit et ses variantes, pour pouvoir suivre le stock de chacune. |
| Références | BF02, BF03 · RG05 |
| Préconditions | La gestionnaire est authentifiée. La catégorie existe. |
| Postconditions | Le produit et ses variantes sont enregistrés. Leur stock est à zéro tant qu'aucun achat n'est enregistré. |

**Scénario nominal**

1. La gestionnaire crée un produit : nom, catégorie, description.
2. La gestionnaire définit les caractéristiques qui distinguent ses variantes, par exemple la taille et la couleur.
3. La gestionnaire saisit les variantes, par exemple « taille M, bleu ».
4. Le système vérifie que chaque variante est unique.
5. La gestionnaire valide.
6. Le système enregistre le produit et ses variantes.

**Scénarios alternatifs**

- **A1 · Produit sans variante (2).** Le produit n'a qu'une seule forme : le système crée une variante unique.
- **A2 · Ajouter une variante plus tard (3).** La gestionnaire ajoute une variante à un produit existant, par exemple une nouvelle couleur.
- **A3 · Création pendant un achat.** Le cas est déclenché depuis UC06. Une fois le produit créé, le système revient à l'achat en cours.

**Scénarios d'exception**

- **E1 · Variante en double (4).** Deux variantes ont les mêmes caractéristiques : le système le signale.

<div class="pb"></div>

### UC03 · Rechercher un produit

| Rubrique | Contenu |
| --- | --- |
| Acteur | Gestionnaire |
| Objectif | Retrouver rapidement un produit ou une variante. |
| Références | BF04 · ENF02 |
| Préconditions | La gestionnaire est authentifiée. |
| Postconditions | Aucune modification des données. |

**Scénario nominal**

1. La gestionnaire tape les premières lettres du nom, ou choisit une catégorie.
2. Le système affiche au fur et à mesure les produits correspondants, avec leurs variantes et leur quantité disponible.
3. La gestionnaire sélectionne la variante voulue.

**Scénarios alternatifs**

- **A1 · Filtrer par caractéristique (1).** La gestionnaire filtre par taille, couleur ou pointure.

**Scénarios d'exception**

- **E1 · Aucun résultat (2).** Le système indique qu'aucun produit ne correspond et propose d'en créer un (UC02).

<div class="pb"></div>

### UC04 · Gérer les fournisseurs

| Rubrique | Contenu |
| --- | --- |
| Acteur | Gestionnaire |
| Objectif | Enregistrer les fournisseurs pour connaître la provenance des achats. |
| Références | BF07 · RG01 |
| Préconditions | La gestionnaire est authentifiée. |
| Postconditions | Le fournisseur est enregistré et peut être associé aux achats. |

**Scénario nominal**

1. La gestionnaire saisit le nom, le pays et le type du fournisseur : grossiste, vendeur ou couturier.
2. La gestionnaire saisit, si elle le souhaite, un contact.
3. Le système enregistre le fournisseur.

**Scénarios alternatifs**

- **A1 · Modifier (1).** La gestionnaire met à jour les informations d'un fournisseur existant.

**Scénarios d'exception**

- **E1 · Doublon (3).** Un fournisseur du même nom existe déjà dans le même pays : le système le signale.

<div class="pb"></div>

### UC05 · Gérer les voyages

| Rubrique | Contenu |
| --- | --- |
| Acteur | Gestionnaire |
| Objectif | Créer un voyage et suivre son statut. |
| Références | BF06 · RG01, RG04 |
| Préconditions | La gestionnaire est authentifiée. |
| Postconditions | Le voyage est enregistré. Achats, frais et commandes anticipées peuvent lui être rattachés. |

**Scénario nominal**

1. La gestionnaire crée un voyage : dates prévues et pays visités.
2. Le système lui attribue un numéro et le statut « En préparation ».
3. Le système rattache au voyage les commandes anticipées qui n'en ont pas encore.
4. Au départ, la gestionnaire passe le voyage au statut « En cours ».
5. Au retour, la gestionnaire passe le voyage au statut « Terminé ».

**Scénarios alternatifs**

- **A1 · Modifier les dates ou les pays (1).** La gestionnaire corrige les informations du voyage.

**Scénarios d'exception**

- **E1 · Voyage déjà en préparation (1).** Un autre voyage est déjà en préparation : le système demande une confirmation.

<div class="pb"></div>

### UC06 · Enregistrer les achats d'un voyage

| Rubrique | Contenu |
| --- | --- |
| Acteur | Gestionnaire |
| Objectif | Enregistrer la marchandise rapportée d'un voyage, avec son coût, pour la rendre disponible à la vente. |
| Références | BF08, BF11 · RG01, RG02, RG03, RG05 |
| Déclencheur | La marchandise d'un voyage est arrivée à Yaoundé. |
| Préconditions | La gestionnaire est authentifiée. Le voyage existe. La marchandise est arrivée. |
| Postconditions | Les articles sont en stock, disponibles à la vente et rattachés au voyage. Le coût total du voyage est à jour. |

**Scénario nominal**

1. La gestionnaire sélectionne le voyage.
2. La gestionnaire indique le pays d'achat et, s'il est connu, le fournisseur.
3. La gestionnaire recherche l'article acheté (UC03) et choisit sa variante.
4. La gestionnaire saisit la quantité et le prix d'achat unitaire en FCFA. Elle peut aussi noter le montant en monnaie locale.
5. Le système calcule le montant de la ligne et le total des achats du voyage.
6. Les étapes 2 à 5 sont répétées pour chaque article.
7. La gestionnaire valide.
8. Le système enregistre les achats et ajoute les quantités au stock disponible, rattachées au voyage.

**Scénarios alternatifs**

- **A1 · Article ou variante inexistant (3).** La gestionnaire crée le produit ou la variante (UC02), puis le scénario reprend à l'étape 4.
- **A2 · Nouveau fournisseur (2).** La gestionnaire crée le fournisseur (UC04).
- **A3 · Lot ou ballot (3).** Pour un lot, la gestionnaire saisit chaque article qu'il contient avec son prix unitaire (RG02).
- **A4 · Article destiné à une commande anticipée (8).** Le système signale les commandes anticipées du voyage qui peuvent être confirmées (UC14).

**Scénarios d'exception**

- **E1 · Quantité ou prix invalide (4).** La quantité ou le prix est nul : le système refuse la ligne.
- **E2 · Erreur découverte après validation.** L'achat n'est jamais supprimé : la gestionnaire enregistre une correction, qui laisse visible l'opération d'origine (RG24).

<div class="pb"></div>

### UC07 · Enregistrer les frais d'un voyage

| Rubrique | Contenu |
| --- | --- |
| Acteur | Gestionnaire |
| Objectif | Enregistrer les dépenses liées au voyage, pour en calculer le résultat réel. |
| Références | BF09 · RG04, RG22 |
| Préconditions | La gestionnaire est authentifiée. Le voyage existe. |
| Postconditions | Le frais est rattaché au voyage. L'argent investi du voyage est mis à jour. |

**Scénario nominal**

1. La gestionnaire sélectionne le voyage.
2. La gestionnaire choisit la nature du frais : transfert d'argent, transport, hébergement, bagages ou fret, douane, autre.
3. La gestionnaire saisit le montant en FCFA, la date et une observation éventuelle.
4. Le système enregistre le frais et met à jour l'argent investi du voyage.

**Scénarios alternatifs**

- **A1 · Frais de transfert (2).** Pour un transfert d'argent, la gestionnaire saisit le montant envoyé. Le système propose 8 % de ce montant, modifiable.

**Scénarios d'exception**

- **E1 · Montant invalide (3).** Le montant est nul ou négatif : le système refuse la saisie.

<div class="pb"></div>

### UC08 · Consulter le stock

| Rubrique | Contenu |
| --- | --- |
| Acteur | Gestionnaire |
| Objectif | Connaître les quantités en stock, réservées et disponibles. |
| Références | BF12, BF13 · RG05, RG06 |
| Préconditions | La gestionnaire est authentifiée. |
| Postconditions | Aucune modification des données. |

**Scénario nominal**

1. La gestionnaire ouvre le stock.
2. Le système affiche, pour chaque variante, la quantité en stock, la quantité réservée et la quantité disponible.
3. La gestionnaire filtre par catégorie, produit ou voyage.

**Scénarios alternatifs**

- **A1 · Stock d'un voyage (3).** La gestionnaire choisit un voyage : le système affiche ce qui reste de ce voyage.
- **A2 · Détail d'une variante (2).** La gestionnaire ouvre une variante : le système affiche ses mouvements (achats, ventes, sorties, retours, corrections).

<div class="pb"></div>

### UC09 · Enregistrer une sortie hors vente

| Rubrique | Contenu |
| --- | --- |
| Acteur | Gestionnaire |
| Objectif | Retirer du stock un article qui n'est pas vendu. |
| Références | BF14 · RG07, RG08 |
| Préconditions | La gestionnaire est authentifiée. L'article est en stock. |
| Postconditions | La quantité disponible est diminuée. La sortie est tracée avec son motif. |

**Scénario nominal**

1. La gestionnaire recherche la variante (UC03).
2. La gestionnaire saisit la quantité et le motif : cadeau, usage personnel, article abîmé, autre.
3. Le système vérifie la quantité disponible.
4. La gestionnaire valide.
5. Le système enregistre la sortie et met à jour le stock.

**Scénarios d'exception**

- **E1 · Quantité insuffisante (3).** La quantité dépasse le stock disponible : le système refuse (RG08).
- **E2 · Motif « autre » sans précision (2).** Le système demande une précision.

<div class="pb"></div>

### UC10 · Corriger une quantité après comptage

| Rubrique | Contenu |
| --- | --- |
| Acteur | Gestionnaire |
| Objectif | Aligner le stock du système sur le stock réellement compté. |
| Références | BF16 · RG24 |
| Préconditions | La gestionnaire est authentifiée. Un comptage physique a été fait. |
| Postconditions | Le stock est corrigé. L'écart est tracé. |

**Scénario nominal**

1. La gestionnaire recherche la variante (UC03).
2. Le système affiche la quantité en stock selon le système.
3. La gestionnaire saisit la quantité comptée et une explication.
4. Le système affiche l'écart.
5. La gestionnaire valide.
6. Le système enregistre une correction égale à l'écart, avec son auteur et sa date.

**Scénarios d'exception**

- **E1 · Quantité inférieure aux réservations (3).** La quantité comptée est inférieure aux articles réservés : le système avertit que des commandes ne pourront pas être honorées.

<div class="pb"></div>

### UC11 · Enregistrer et modifier un client

| Rubrique | Contenu |
| --- | --- |
| Acteur | Gestionnaire |
| Objectif | Créer ou mettre à jour la fiche unique d'un client. |
| Références | BF17, BF20 · RG24 |
| Préconditions | La gestionnaire est authentifiée. |
| Postconditions | La fiche du client est enregistrée, avec un solde de départ à zéro. |

**Scénario nominal**

1. La gestionnaire saisit les noms et prénoms, le sexe, le téléphone, la ville et d'éventuelles observations.
2. Le système recherche des clients ressemblants, par le nom ou le téléphone.
3. Aucun doublon n'est trouvé : la gestionnaire valide.
4. Le système enregistre la fiche.

**Scénarios alternatifs**

- **A1 · Modification (1).** La gestionnaire ouvre une fiche existante et modifie ses informations. L'ancienne valeur reste visible dans l'historique.
- **A2 · Création pendant une commande.** Le cas est déclenché depuis UC13 ou UC15. Une fois la fiche créée, le système revient à la commande.

**Scénarios d'exception**

- **E1 · Doublon probable (2).** Un client avec le même téléphone ou un nom très proche existe : le système l'affiche. La gestionnaire utilise la fiche existante ou confirme qu'il s'agit d'une autre personne.
- **E2 · Information obligatoire manquante (3).** Le nom ou le téléphone manque : le système refuse la validation.

<div class="pb"></div>

### UC12 · Consulter le compte d'un client

| Rubrique | Contenu |
| --- | --- |
| Acteur | Gestionnaire |
| Objectif | Voir en un coup d'œil la situation d'un client. |
| Références | BF18, BF19, BF32, BF46 · RG18 |
| Préconditions | La gestionnaire est authentifiée. |
| Postconditions | Aucune modification des données. |

**Scénario nominal**

1. La gestionnaire recherche le client par son nom ou son téléphone.
2. Le système affiche son solde, ses commandes en cours, l'historique de ses achats et de ses versements.
3. La gestionnaire peut lancer depuis cet écran un versement (UC22), une commande (UC13, UC15) ou un relevé (UC25).

**Scénarios alternatifs**

- **A1 · Détail par voyage (2).** Le client doit de l'argent sur plusieurs voyages : le système affiche le détail par voyage.

<div class="pb"></div>

### UC13 · Enregistrer une commande anticipée

| Rubrique | Contenu |
| --- | --- |
| Acteur | Gestionnaire |
| Objectif | Enregistrer la demande d'un client pour un article que la propriétaire achètera lors d'un prochain voyage. |
| Références | BF21 · RG09, RG10 |
| Déclencheur | Un client exprime un besoin avant un voyage. |
| Préconditions | La gestionnaire est authentifiée. Le client existe. |
| Postconditions | La commande est enregistrée au statut « Anticipée », sans prix. L'éventuel acompte figure au crédit du client. |

**Scénario nominal**

1. La gestionnaire sélectionne le client.
2. La gestionnaire décrit la demande : catégorie, modèle, taille ou pointure, couleur, quantité.
3. Le système propose de rattacher la commande au prochain voyage en préparation.
4. La gestionnaire confirme le rattachement.
5. La gestionnaire valide.
6. Le système enregistre la commande au statut « Anticipée », sans prix (RG09).

**Scénarios alternatifs**

- **A1 · Acompte versé (5).** Le client verse un acompte : la gestionnaire l'enregistre (UC22). Il figure au crédit du client jusqu'à la fixation du prix.
- **A2 · Aucun voyage en préparation (3).** La commande est enregistrée sans voyage. Elle sera rattachée au voyage lors de sa création.
- **A3 · Nouveau client (1).** La gestionnaire crée la fiche du client (UC11).

**Scénarios d'exception**

- **E1 · Description vide (5).** La demande n'est pas décrite : le système refuse la validation.

<div class="pb"></div>

### UC14 · Confirmer une commande anticipée

| Rubrique | Contenu |
| --- | --- |
| Acteur | Gestionnaire |
| Objectif | Rattacher une commande anticipée aux articles rapportés et en fixer le prix. |
| Références | BF22 · RG10, RG18 |
| Déclencheur | Les achats du voyage sont enregistrés. |
| Préconditions | La commande est au statut « Anticipée ». Les articles correspondants sont en stock. |
| Postconditions | La commande est « Réservée » et a un prix. L'éventuel acompte est déduit du montant dû. |

**Scénario nominal**

1. La gestionnaire ouvre la liste des commandes anticipées du voyage.
2. La gestionnaire sélectionne une commande et lit la description de la demande.
3. La gestionnaire choisit les variantes en stock qui correspondent.
4. La gestionnaire saisit le prix demandé et le prix accordé de chaque article.
5. Le système réserve les articles et calcule le total, l'acompte déjà versé et le reste à payer.
6. La gestionnaire valide.
7. Le système passe la commande au statut « Réservée ».

**Scénarios alternatifs**

- **A1 · Confirmation partielle (3).** Une partie seulement de la demande a été trouvée : la gestionnaire confirme les articles trouvés et annule le reste (UC17).
- **A2 · Prix à annoncer (6).** Le prix doit d'abord être annoncé au client : la gestionnaire enregistre la commande au statut « À confirmer ». Elle la validera après accord du client.

**Scénarios d'exception**

- **E1 · Article introuvable en stock (3).** Aucun article correspondant n'est en stock : le système le signale.

<div class="pb"></div>

### UC15 · Enregistrer une commande sur stock

| Rubrique | Contenu |
| --- | --- |
| Acteur | Gestionnaire |
| Objectif | Enregistrer les articles choisis par un client parmi la marchandise disponible et les mettre de côté. |
| Références | BF23, BF24, BF25, BF27 · RG06, RG08, RG11, RG14, RG15, RG18 |
| Déclencheur | Un client choisit des articles disponibles. |
| Préconditions | La gestionnaire est authentifiée. Le client existe. Les articles sont en stock. |
| Postconditions | La commande est enregistrée au statut « Réservée ». Les articles sont réservés. Le solde du client est augmenté du total de la commande. |

**Scénario nominal**

1. La gestionnaire sélectionne le client.
2. La gestionnaire recherche un article par son nom, sa catégorie ou une caractéristique (UC03).
3. Le système affiche les variantes de l'article et la quantité disponible de chacune.
4. La gestionnaire choisit la variante et saisit la quantité, le prix demandé et le prix accordé.
5. Le système vérifie la disponibilité, puis calcule le montant de la ligne et la remise accordée.
6. Les étapes 2 à 5 sont répétées pour chaque article.
7. La gestionnaire indique le mode de remise : sur place, livraison à Yaoundé ou expédition.
8. Le système affiche le total de la commande.
9. La gestionnaire valide.
10. Le système enregistre la commande au statut « Réservée », réserve les articles et met à jour le solde du client.

**Scénarios alternatifs**

- **A1 · Nouveau client (1).** Le client n'existe pas : la gestionnaire crée sa fiche (UC11), puis le scénario reprend à l'étape 2.
- **A2 · Prix sans négociation (4).** Le prix accordé est égal au prix demandé : la gestionnaire ne saisit qu'un seul prix.
- **A3 · Livraison ou expédition (7).** La gestionnaire choisit le quartier de Yaoundé ou la ville d'expédition. Le système ajoute à la commande les frais correspondants, selon le tarif en vigueur (RG15).
- **A4 · Retrait d'une ligne (8).** La gestionnaire retire une ligne avant de valider : le système recalcule le total.

**Scénarios d'exception**

- **E1 · Stock insuffisant (5).** La quantité dépasse le stock disponible : le système refuse la ligne et indique la quantité disponible (RG08).
- **E2 · Tarif inexistant (A3).** Aucun tarif n'existe pour le quartier ou la ville choisi : le système le signale. La gestionnaire définit le tarif (UC21), puis le scénario reprend.
- **E3 · Prix accordé supérieur au prix demandé (5).** Le système demande une confirmation, cette situation étant probablement une erreur de saisie.

<div class="pb"></div>

### UC16 · Enregistrer la vente

| Rubrique | Contenu |
| --- | --- |
| Acteur | Gestionnaire |
| Objectif | Enregistrer que le client a emporté ou reçu ses articles, ce qui constate la vente. |
| Références | BF26 · RG11, RG12, RG13, RG21 |
| Déclencheur | Le client emporte ses articles, ou les reçoit par livraison ou expédition. |
| Préconditions | La gestionnaire est authentifiée. Le client a une commande au statut « Réservée » ou « Remise partiellement ». |
| Postconditions | Les articles remis sortent définitivement du stock. La vente est comptée à la date de remise. La marge de chaque article vendu est calculée. |

**Scénario nominal**

1. La gestionnaire ouvre la commande du client.
2. Le système affiche les articles réservés et non encore remis, ainsi que le solde du client.
3. La gestionnaire saisit la date de remise. Tous les articles sont sélectionnés par défaut.
4. Le système vérifie que le client a réglé la totalité de son solde.
5. La gestionnaire valide.
6. Le système sort les articles du stock, passe la commande au statut « Remise » et calcule la marge de chaque article (RG21).

**Scénarios alternatifs**

- **A1 · Remise à crédit (4).** Le solde n'est pas entièrement réglé : le système avertit la gestionnaire et affiche le reste à payer. La gestionnaire confirme la remise, sur décision de la propriétaire (RG12). Le reste à payer devient une dette du client.
- **A2 · Remise partielle (3).** Le client n'emporte qu'une partie des articles : la gestionnaire désélectionne les autres. La commande passe au statut « Remise partiellement ».

**Scénarios d'exception**

- **E1 · Aucune commande réservée (1).** Le client n'a aucune commande en cours : le système le signale et propose d'enregistrer une commande sur stock (UC15).

<div class="pb"></div>

### UC17 · Annuler une commande

| Rubrique | Contenu |
| --- | --- |
| Acteur | Gestionnaire |
| Objectif | Abandonner une commande et traiter l'acompte éventuel. |
| Références | BF28 · RG24 |
| Préconditions | La commande est « Anticipée », « À confirmer » ou « Réservée ». |
| Postconditions | La commande est « Annulée ». Les articles réservés redeviennent disponibles. Le solde du client est à jour. |

**Scénario nominal**

1. La gestionnaire ouvre la commande.
2. La gestionnaire saisit le motif de l'annulation.
3. Le système affiche l'acompte éventuel.
4. La gestionnaire choisit le sort de l'acompte : laissé au crédit du client ou remboursé.
5. La gestionnaire valide.
6. Le système passe la commande au statut « Annulée », libère les articles réservés et met à jour le solde.

**Scénarios alternatifs**

- **A1 · Remboursement (4).** L'acompte est remboursé : la gestionnaire enregistre le remboursement (UC23).
- **A2 · Aucun acompte (3).** Le scénario passe directement à l'étape 5.

**Scénarios d'exception**

- **E1 · Commande déjà remise (1).** Une commande au statut « Remise » ne peut pas être annulée : le système propose d'enregistrer un retour (UC18).

<div class="pb"></div>

### UC18 · Enregistrer un retour d'article

| Rubrique | Contenu |
| --- | --- |
| Acteur | Gestionnaire |
| Objectif | Remettre en stock un article rapporté par un client et traiter l'échange ou le remboursement. |
| Références | BF15 · RG07 |
| Préconditions | L'article a été vendu au client. |
| Postconditions | L'article est de nouveau en stock. Le solde du client est à jour. |

**Scénario nominal**

1. La gestionnaire ouvre l'historique des achats du client.
2. La gestionnaire sélectionne l'article retourné et saisit le motif.
3. La gestionnaire choisit le traitement : échange ou remboursement.
4. Pour un échange, la gestionnaire choisit l'article donné en remplacement.
5. Le système calcule la différence de prix éventuelle.
6. La gestionnaire valide.
7. Le système remet l'article retourné en stock, sort l'article de remplacement et met à jour le solde du client.

**Scénarios alternatifs**

- **A1 · Remboursement (3).** La gestionnaire enregistre le remboursement (UC23). Les étapes 4 et 5 sont sautées.
- **A2 · Article abîmé (2).** L'article retourné ne peut pas être revendu : le système le remet en stock, puis la gestionnaire enregistre une sortie hors vente (UC09).

**Scénarios d'exception**

- **E1 · Article de remplacement indisponible (4).** Le système refuse l'échange (RG08).

<div class="pb"></div>

### UC19 · Consulter les commandes par statut

| Rubrique | Contenu |
| --- | --- |
| Acteur | Gestionnaire |
| Objectif | Suivre l'avancement des commandes. |
| Références | BF30 |
| Préconditions | La gestionnaire est authentifiée. |
| Postconditions | Aucune modification des données. |

**Scénario nominal**

1. La gestionnaire ouvre la liste des commandes.
2. Le système affiche les commandes groupées par statut, avec le client, la date et le montant.
3. La gestionnaire filtre par statut, voyage, client ou période.

**Scénarios alternatifs**

- **A1 · Liste d'achats d'un voyage (3).** La gestionnaire filtre les commandes anticipées d'un voyage en préparation : le système affiche la liste des articles à rechercher pendant le voyage.

<div class="pb"></div>

### UC20 · Saisir les comptes d'une journée

| Rubrique | Contenu |
| --- | --- |
| Acteur | Gestionnaire |
| Objectif | Reporter dans le système les comptes d'une journée transmis par la propriétaire. |
| Références | BF29 · RG11 à RG14, RG16 à RG18 |
| Déclencheur | La propriétaire transmet les comptes de la journée. |
| Préconditions | La gestionnaire est authentifiée. Les articles vendus sont enregistrés en stock. |
| Postconditions | Les commandes, ventes et versements de la journée sont enregistrés. Le stock et les soldes des clients sont à jour. |

**Scénario nominal**

1. La gestionnaire indique la date de la journée à saisir.
2. Le système affiche les opérations déjà saisies pour cette date.
3. La gestionnaire recherche le client par son nom ou son téléphone.
4. Le système affiche le solde actuel du client et ses commandes en cours.
5. La gestionnaire saisit les articles achetés par le client (inclusion d'UC15).
6. La gestionnaire indique que les articles ont été remis au client (inclusion d'UC16).
7. La gestionnaire saisit l'avance versée par le client (extension par UC22).
8. Le système affiche le récapitulatif du client : total, montant versé, reste à payer, nouveau solde.
9. La gestionnaire valide.
10. Le système enregistre les opérations du client. Le scénario reprend à l'étape 3 pour le client suivant.
11. Une fois tous les clients saisis, la gestionnaire termine la journée.
12. Le système affiche le bilan de la journée : total des ventes, encaissements par moyen de paiement.

**Scénarios alternatifs**

- **A1 · Nouveau client (3).** Le client n'existe pas : la gestionnaire crée sa fiche (UC11), puis le scénario reprend à l'étape 4.
- **A2 · Articles mis de côté (6).** Le client ne repart pas avec ses articles : la gestionnaire n'enregistre pas la remise. La commande reste « Réservée ». Le scénario reprend à l'étape 7.
- **A3 · Retrait d'articles déjà réservés (5).** Le client vient chercher des articles réservés un autre jour : la gestionnaire sélectionne la commande existante au lieu d'en saisir une nouvelle. Le scénario reprend à l'étape 6.
- **A4 · Versement seul (5).** Le client vient seulement verser de l'argent : la gestionnaire passe directement à l'étape 7.
- **A5 · Aucun versement (7).** Le client ne verse rien : la gestionnaire passe directement à l'étape 8.

**Scénarios d'exception**

- **E1 · Article indisponible (5).** La quantité demandée dépasse le stock disponible : le système refuse la ligne et indique la quantité disponible (RG08). La gestionnaire vérifie auprès de la propriétaire avant de poursuivre.
- **E2 · Abandon (9).** La gestionnaire abandonne avant de valider : rien n'est enregistré pour ce client.

<div class="pb"></div>

### UC21 · Gérer les tarifs de livraison et d'expédition

| Rubrique | Contenu |
| --- | --- |
| Acteur | Gestionnaire |
| Objectif | Fixer les frais facturés aux clients pour une livraison ou une expédition. |
| Références | BF37 · RG15 |
| Préconditions | La gestionnaire est authentifiée. |
| Postconditions | Le tarif est enregistré et proposé lors des commandes. |

**Scénario nominal**

1. La gestionnaire ouvre la liste des tarifs.
2. La gestionnaire ajoute un tarif de livraison pour un quartier de Yaoundé, ou un tarif d'expédition pour une ville.
3. La gestionnaire saisit le montant en FCFA.
4. Le système enregistre le tarif.

**Scénarios alternatifs**

- **A1 · Modification d'un tarif (2).** Le nouveau montant s'applique aux commandes futures. Les commandes déjà enregistrées gardent leur montant.

**Scénarios d'exception**

- **E1 · Tarif déjà existant (2).** Un tarif existe déjà pour ce quartier ou cette ville : le système propose de le modifier.

<div class="pb"></div>

### UC22 · Enregistrer un versement

| Rubrique | Contenu |
| --- | --- |
| Acteur | Gestionnaire |
| Objectif | Enregistrer une somme versée par un client et mettre à jour son solde. |
| Références | BF31 · RG16, RG17, RG18, RG19, RG20 |
| Déclencheur | Un client verse de l'argent. |
| Préconditions | La gestionnaire est authentifiée. Le client existe. |
| Postconditions | Le versement est enregistré. Le solde du client et la liste des clients à relancer sont à jour. |

**Scénario nominal**

1. La gestionnaire sélectionne le client.
2. Le système affiche le solde du client et, s'il doit de l'argent sur plusieurs voyages, le détail par voyage.
3. La gestionnaire saisit la date, le montant et le moyen de paiement : espèces, MTN Mobile Money ou Orange Money.
4. Le système affiche le nouveau solde et la répartition du versement, la dette la plus ancienne étant réglée en premier (RG17).
5. La gestionnaire valide.
6. Le système enregistre le versement, met à jour le solde et retire le client de la liste à relancer.

**Scénarios alternatifs**

- **A1 · Affectation demandée par le client (4).** Le client précise que son versement concerne un autre voyage : la gestionnaire choisit ce voyage.
- **A2 · Acompte (2).** Le client ne doit rien, par exemple pour un acompte sur une commande anticipée : le versement crée un solde en faveur du client (RG18).
- **A3 · Relevé de compte (6).** La gestionnaire génère le relevé du client pour le lui envoyer (UC25).

**Scénarios d'exception**

- **E1 · Montant invalide (3).** Le montant est nul ou négatif : le système refuse la saisie.
- **E2 · Montant supérieur à la dette (4).** Le système demande une confirmation. Si elle est donnée, l'excédent reste au crédit du client.
- **E3 · Erreur découverte après validation.** Le versement n'est jamais supprimé : la gestionnaire enregistre une correction, qui laisse visible l'opération d'origine (RG24).

<div class="pb"></div>

### UC23 · Enregistrer un remboursement

| Rubrique | Contenu |
| --- | --- |
| Acteur | Gestionnaire |
| Objectif | Enregistrer une somme rendue à un client. |
| Références | BF35 · RG18 |
| Préconditions | Le client a un solde en sa faveur, ou un remboursement est décidé lors d'une annulation ou d'un retour. |
| Postconditions | Le remboursement est enregistré. Le solde du client est à jour. |

**Scénario nominal**

1. La gestionnaire sélectionne le client.
2. Le système affiche le solde en faveur du client.
3. La gestionnaire saisit la date, le montant, le moyen de paiement et le motif.
4. La gestionnaire valide.
5. Le système enregistre le remboursement et met à jour le solde.

**Scénarios d'exception**

- **E1 · Montant supérieur au solde en faveur du client (3).** Le système demande une confirmation.

<div class="pb"></div>

### UC24 · Consulter la liste des débiteurs

| Rubrique | Contenu |
| --- | --- |
| Acteur | Gestionnaire |
| Objectif | Savoir qui doit de l'argent et combien. |
| Références | BF33 · RG18 |
| Préconditions | La gestionnaire est authentifiée. |
| Postconditions | Aucune modification des données. |

**Scénario nominal**

1. La gestionnaire ouvre la liste des débiteurs.
2. Le système affiche chaque client débiteur, le montant dû et la date de son dernier versement, ainsi que le total dû.
3. La gestionnaire trie par montant ou par ancienneté, puis ouvre le compte d'un client (UC12).

<div class="pb"></div>

### UC25 · Générer un relevé de compte

| Rubrique | Contenu |
| --- | --- |
| Acteur | Gestionnaire |
| Objectif | Produire un récapitulatif à envoyer au client par WhatsApp. |
| Références | BF34 · RG20 |
| Préconditions | Le client a au moins une opération. |
| Postconditions | Le relevé est produit. Aucune donnée n'est modifiée. |

**Scénario nominal**

1. La gestionnaire ouvre le compte du client.
2. La gestionnaire demande le relevé.
3. Le système produit un relevé : articles avec prix accordés, frais de livraison, versements avec dates et moyens de paiement, reste à payer.
4. La gestionnaire copie ou télécharge le relevé et l'envoie au client par WhatsApp.

**Scénarios alternatifs**

- **A1 · Après un versement.** Le relevé est proposé directement à la fin d'UC22.
- **A2 · Période choisie (2).** La gestionnaire limite le relevé à un voyage ou à une période.

<div class="pb"></div>

### UC26 · Consulter les clients à relancer

| Rubrique | Contenu |
| --- | --- |
| Acteur | Gestionnaire |
| Objectif | Savoir quels clients relancer pour le paiement de leur dette. |
| Références | BF36 · RG19 |
| Préconditions | La gestionnaire est authentifiée. Le délai de relance est réglé (UC35). |
| Postconditions | Aucune modification des données, sauf l'éventuelle date de relance. |

**Scénario nominal**

1. La gestionnaire ouvre la liste des clients à relancer, ou la voit sur le tableau de bord.
2. Le système affiche les clients débiteurs sans versement depuis le délai réglé, avec le montant dû et le nombre de jours depuis le dernier versement.
3. La gestionnaire relance le client par ses propres moyens, puis note la date de relance.

**Scénarios alternatifs**

- **A1 · Envoi d'un relevé (3).** La gestionnaire génère le relevé du client pour accompagner la relance (UC25).

<div class="pb"></div>

### UC27 · Enregistrer une dépense de livraison

| Rubrique | Contenu |
| --- | --- |
| Acteur | Gestionnaire |
| Objectif | Enregistrer le coût réel payé au livreur ou au transporteur. |
| Références | BF38 · RG15, RG23 |
| Préconditions | La commande comporte une livraison ou une expédition. |
| Postconditions | La dépense est enregistrée. Le résultat de la livraison (frais facturés moins coût réel) est calculé. |

**Scénario nominal**

1. La gestionnaire ouvre la commande livrée ou expédiée.
2. La gestionnaire saisit le coût réel, la date et le livreur ou transporteur.
3. Le système enregistre la dépense et affiche l'écart avec les frais facturés.

**Scénarios alternatifs**

- **A1 · Une livraison pour plusieurs commandes (1).** La gestionnaire répartit le coût entre les commandes concernées.

<div class="pb"></div>

### UC28 · Consulter le bilan d'un voyage

| Rubrique | Contenu |
| --- | --- |
| Acteur | Gestionnaire |
| Objectif | Savoir si un voyage a été rentable. |
| Références | BF10, BF39, BF40 · RG21, RG22, RG17 |
| Préconditions | Le voyage existe. |
| Postconditions | Aucune modification des données. |

**Scénario nominal**

1. La gestionnaire sélectionne un voyage.
2. Le système affiche les quatre montants : argent investi, argent récupéré, encore attendu, bénéfice.
3. Le système affiche le détail des achats et des frais, ainsi que les ventes avec leur marge par article.

**Scénarios alternatifs**

- **A1 · Voyage n°1 (2).** Le système signale que le bilan du voyage n°1 est partiel, une partie des ventes ayant eu lieu avant la mise en service.

<div class="pb"></div>

### UC29 · Comparer les voyages et consulter les statistiques

| Rubrique | Contenu |
| --- | --- |
| Acteur | Gestionnaire |
| Objectif | Comparer la rentabilité des voyages et identifier les produits qui rapportent le plus. |
| Références | BF41, BF43 |
| Préconditions | Au moins un voyage est enregistré. |
| Postconditions | Aucune modification des données. |

**Scénario nominal**

1. La gestionnaire ouvre les statistiques.
2. Le système affiche, pour chaque voyage, l'argent investi, récupéré, attendu et le bénéfice.
3. La gestionnaire choisit une vue par catégorie ou par produit.
4. Le système affiche les quantités vendues, le chiffre d'affaires, la marge et le total des remises accordées.

<div class="pb"></div>

### UC30 · Consulter le tableau de bord

| Rubrique | Contenu |
| --- | --- |
| Acteur | Gestionnaire |
| Objectif | Répondre d'un coup d'œil aux trois questions : qui me doit de l'argent, quel est le compte de ce client, combien j'ai gagné. |
| Références | BF45, BF46, BF47 · ENF04 |
| Préconditions | La gestionnaire est authentifiée. |
| Postconditions | Aucune modification des données. |

**Scénario nominal**

1. La gestionnaire ouvre l'application.
2. Le système affiche le total dû par les clients, les principaux débiteurs, les clients à relancer, le bénéfice du voyage en cours et les derniers encaissements.
3. La gestionnaire ouvre directement le compte d'un client (UC12) ou une liste détaillée.

<div class="pb"></div>

### UC31 · S'authentifier

| Rubrique | Contenu |
| --- | --- |
| Acteur | Gestionnaire, Administratrice |
| Objectif | Accéder à l'application de façon sécurisée. |
| Références | BF48 · ENF10 |
| Préconditions | L'utilisatrice possède un compte actif. |
| Postconditions | L'utilisatrice est connectée avec les droits de son rôle. |

**Scénario nominal**

1. L'utilisatrice saisit son identifiant et son mot de passe.
2. Le système vérifie les informations.
3. Le système ouvre le tableau de bord (UC30).

**Scénarios d'exception**

- **E1 · Identifiants incorrects (2).** Le système refuse l'accès sans préciser lequel des deux est faux.
- **E2 · Tentatives répétées (2).** Après plusieurs échecs, le système bloque temporairement le compte.

<div class="pb"></div>

### UC32 · Gérer les comptes utilisateurs

| Rubrique | Contenu |
| --- | --- |
| Acteur | Administratrice |
| Objectif | Créer, désactiver les comptes et fixer leurs droits. |
| Références | BF49 · ENF10 |
| Préconditions | L'administratrice est authentifiée. |
| Postconditions | Le compte est créé ou modifié. |

**Scénario nominal**

1. L'administratrice crée un compte : nom, identifiant, rôle (gestionnaire ou administratrice).
2. Le système enregistre le compte et demande de définir un mot de passe.

**Scénarios alternatifs**

- **A1 · Désactiver un compte (1).** Le compte ne peut plus se connecter. Ses opérations passées restent attribuées à son nom.
- **A2 · Réinitialiser un mot de passe (1).** L'administratrice définit un nouveau mot de passe provisoire.

**Scénarios d'exception**

- **E1 · Dernière administratrice (A1).** Le système refuse de désactiver le dernier compte administratrice.

<div class="pb"></div>

### UC33 · Sauvegarder et restaurer les données

| Rubrique | Contenu |
| --- | --- |
| Acteur | Administratrice |
| Objectif | Protéger les données contre toute perte. |
| Références | BF50 · ENF08 |
| Préconditions | L'administratrice est authentifiée. |
| Postconditions | Une sauvegarde est disponible, ou les données sont restaurées. |
| Exigences | Une sauvegarde par jour au minimum : au plus une journée de saisie perdue, ressaisie depuis le cahier. Conservation des 7 dernières sauvegardes quotidiennes, 4 hebdomadaires et 12 mensuelles. Au moins une copie hors de l'ordinateur de saisie. Chaque sauvegarde permet à elle seule de restaurer les données à sa date. Test de restauration une fois par trimestre. |

**Scénario nominal**

1. Le système effectue une sauvegarde automatique chaque jour et en conserve une copie hors de l'ordinateur de saisie.
2. Le système supprime les sauvegardes qui sortent de la durée de conservation.
3. L'administratrice consulte la liste des sauvegardes et la date de la dernière réussie.
4. L'administratrice peut lancer une sauvegarde manuelle.

**Scénarios alternatifs**

- **A1 · Restauration (3).** L'administratrice choisit une sauvegarde à restaurer. Le système demande une double confirmation, en avertissant que les opérations postérieures seront perdues.
- **A2 · Rappel du test de restauration (3).** Chaque trimestre, le système rappelle à l'administratrice de vérifier qu'une sauvegarde récente se restaure correctement.

**Scénarios d'exception**

- **E1 · Échec de sauvegarde (1).** Le système signale l'échec sur le tableau de bord de l'administratrice.

<div class="pb"></div>

### UC34 · Consulter l'historique des modifications

| Rubrique | Contenu |
| --- | --- |
| Acteur | Administratrice |
| Objectif | Savoir qui a fait quoi et quand. |
| Références | BF51 · RG24, ENF12 |
| Préconditions | L'administratrice est authentifiée. |
| Postconditions | Aucune modification des données. |

**Scénario nominal**

1. L'administratrice ouvre l'historique.
2. Le système affiche les opérations : date, heure, auteur, type d'opération, valeur avant et après.
3. L'administratrice filtre par période, utilisatrice, client ou type d'opération.

<div class="pb"></div>

### UC35 · Régler le délai de relance

| Rubrique | Contenu |
| --- | --- |
| Acteur | Administratrice |
| Objectif | Fixer après combien de jours sans versement un client débiteur est à relancer. |
| Références | BF36 · RG19 |
| Préconditions | L'administratrice est authentifiée. |
| Postconditions | Le nouveau délai s'applique immédiatement à la liste des clients à relancer. |

**Scénario nominal**

1. L'administratrice ouvre les réglages.
2. Le système affiche le délai actuel, 30 jours par défaut.
3. L'administratrice saisit un nouveau délai en jours, par exemple 21.
4. Le système enregistre le délai et recalcule la liste des clients à relancer.

**Scénarios d'exception**

- **E1 · Délai invalide (3).** Le délai est nul ou négatif : le système refuse la saisie.

<div class="pb"></div>

## 6. Diagrammes d'états

### Cycle de vie d'une commande

Une commande naît de deux façons : comme commande anticipée (UC13), avant que l'article soit acheté, ou comme commande sur stock (UC15), quand le client choisit un article disponible.

![](diagrammes/etats-commande.png)

| Statut | Signification | Articles |
| --- | --- | --- |
| Anticipée | Demande d'un client pour un article à acheter lors d'un voyage. Pas encore de prix. | Aucun article réservé. |
| À confirmer | Articles trouvés, prix annoncé au client, accord du client attendu. | Aucun article réservé. |
| Réservée | Prix accepté, articles mis de côté pour le client. | Réservés : plus disponibles pour la vente. |
| Remise partiellement | Le client a emporté une partie des articles. | Les articles remis sont sortis du stock, les autres restent réservés. |
| Remise | Le client a emporté tous les articles. La vente est comptée. | Tous sortis du stock. |
| Annulée | Commande abandonnée. L'acompte reste au crédit du client ou lui est remboursé. | Les articles réservés redeviennent disponibles. |

**Règles du cycle de vie**

- Une commande « Remise » ou « Remise partiellement » ne peut plus être annulée. Un article rendu passe par un retour (UC18).
- Le statut de la commande ne dit rien du paiement. Ce qui reste à payer est suivi sur le compte du client, une remise à crédit étant possible (RG12).

### Cycle de vie d'un voyage

![](diagrammes/etats-voyage.png)

<div class="pb"></div>

## 7. Diagramme d'activité : saisie d'une journée

La saisie d'une journée (UC20) est l'opération la plus fréquente : la gestionnaire reporte chaque jour les comptes transmis par la propriétaire. Le diagramme montre l'enchaînement pour chaque client et le partage des tâches entre la gestionnaire et le système.

![](diagrammes/activite-saisie-journee.png)

## 8. Modèle du domaine

![](diagrammes/modele-domaine.png)

### Lecture du modèle

Chaque rectangle est une **classe** : une famille d'informations que le commerce manipule. Un trait entre deux classes est une **association**. Les nombres à ses extrémités sont les **multiplicités** : « 1 » veut dire exactement un, « 0..1 » au plus un, « 0..* » un nombre quelconque, « 1..* » au moins un. Le losange plein indique qu'une partie n'existe pas sans son tout : une ligne de commande n'existe pas sans sa commande.

### Dictionnaire des classes

| Classe | Rôle | Cas liés |
| --- | --- | --- |
| Catégorie | Classement des produits (par exemple chaussures, vêtements, cosmétiques). | UC01 |
| Produit | Modèle d'article vendu. | UC02, UC03 |
| Variante | Déclinaison concrète d'un produit (taille, couleur, pointure). C'est la variante qui a un stock. | UC02, UC08 |
| Mouvement de stock | Sortie hors vente ou correction après comptage, avec son motif. | UC09, UC10 |
| Fournisseur | Grossiste, vendeur ou couturier chez qui la propriétaire achète. | UC04 |
| Voyage | Voyage d'approvisionnement, avec ses dates, ses pays et son statut. | UC05, UC28, UC29 |
| Ligne d'achat | Article acheté lors d'un voyage, avec son prix unitaire en FCFA. | UC06 |
| Frais de voyage | Transport, hébergement, transfert d'argent, bagages… | UC07 |
| Client | Personne qui achète, avec son compte. | UC11, UC12 |
| Commande | Ensemble d'articles demandés ou choisis par un client, avec son statut et son mode de remise. | UC13 à UC17, UC19 |
| Ligne de commande | Article d'une commande, avec le prix demandé et le prix accordé. | UC14, UC15, UC16 |
| Retour | Article rapporté par un client, traité par échange ou remboursement. | UC18 |
| Versement | Argent reçu d'un client, réparti sur ses dettes par voyage (RG17). | UC22 |
| Remboursement | Argent rendu à un client. | UC23 |
| Tarif de livraison | Frais facturés au client pour un quartier de Yaoundé ou une ville d'expédition. | UC21 |
| Dépense de livraison | Coût réel payé au livreur ou au transporteur, pour une ou plusieurs commandes. | UC27 |
| Utilisateur | Personne qui se connecte, avec son rôle (gestionnaire, administratrice). | UC31, UC32 |
| Modification | Trace de chaque opération : qui, quand, avant, après. | UC34 |

### Choix de modélisation à noter

- **La ligne de commande porte sur 0 ou 1 variante.** Une commande anticipée n'a qu'une description tant que l'article n'est pas acheté. La variante est rattachée lors de la confirmation (UC14).
- **Le versement est imputé à un ou plusieurs voyages.** C'est ce qui permet de connaître la dette d'un client par voyage et d'appliquer RG17 (la dette la plus ancienne est réglée en premier).
- **Le prix de vente est sur la ligne de commande, pas sur le produit.** Il n'existe pas de prix de vente habituel : chaque vente est négociée.
- **Le solde du client, le stock d'un voyage et le résultat d'un voyage sont calculés** à partir des opérations. Ils ne sont jamais saisis, ce qui évite les incohérences.
