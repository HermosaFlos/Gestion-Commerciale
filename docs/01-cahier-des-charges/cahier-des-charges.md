<div align="center">

# Cahier des charges
### Application de gestion commerciale

*Informatisation d'un commerce de mode et de cosmétiques approvisionné en Afrique de l'Ouest*

**Phase 1 · Version 1.0 · validée le 8 décembre 2026**

</div>

---

| | |
| --- | --- |
| **Maître d'ouvrage** | La propriétaire du commerce, Yaoundé (Cameroun) |
| **Chef de projet** | Florelle TCHINDA |
| **Date** | 8 décembre 2026 |
| **Portée** | Besoins, règles métier, périmètre et critères d'acceptation. |

> Ce document est le premier livrable d'une démarche en quatre phases : cahier des charges, cahier d'analyse, cahier de conception, réalisation. Chaque phase est validée avant de passer à la suivante.

## Table des matières

- [1. Présentation générale](#1-présentation-générale)
- [2. Contexte du projet](#2-contexte-du-projet)
   - [2.1 Marchandises](#21-marchandises)
   - [2.2 Approvisionnement](#22-approvisionnement)
   - [2.3 Vente](#23-vente)
   - [2.4 Pratique actuelle de suivi](#24-pratique-actuelle-de-suivi)
- [3. Justification et problématique](#3-justification-et-problématique)
   - [3.1 Difficultés constatées](#31-difficultés-constatées)
   - [3.2 Problématique](#32-problématique)
- [4. Objectifs](#4-objectifs)
   - [4.1 Objectif général](#41-objectif-général)
   - [4.2 Objectifs spécifiques](#42-objectifs-spécifiques)
- [5. Parties prenantes et utilisateurs](#5-parties-prenantes-et-utilisateurs)
   - [5.1 Parties prenantes](#51-parties-prenantes)
   - [5.2 Utilisateurs de l'application](#52-utilisateurs-de-lapplication)
   - [5.3 Profil de l'utilisatrice future](#53-profil-de-lutilisatrice-future)
- [6. Périmètre](#6-périmètre)
- [7. Besoins fonctionnels](#7-besoins-fonctionnels)
   - [7.1 Catalogue](#71-catalogue)
   - [7.2 Approvisionnement](#72-approvisionnement)
   - [7.3 Stock](#73-stock)
   - [7.4 Clients](#74-clients)
   - [7.5 Commandes et ventes](#75-commandes-et-ventes)
   - [7.6 Paiements et dettes](#76-paiements-et-dettes)
   - [7.7 Dépenses et résultats](#77-dépenses-et-résultats)
   - [7.8 Tableau de bord](#78-tableau-de-bord)
   - [7.9 Administration](#79-administration)
- [8. Règles métier](#8-règles-métier)
   - [8.1 Approvisionnement](#81-approvisionnement)
   - [8.2 Stock](#82-stock)
   - [8.3 Commandes et ventes](#83-commandes-et-ventes)
   - [8.4 Statuts d'une commande](#84-statuts-dune-commande)
   - [8.5 Paiements et dettes](#85-paiements-et-dettes)
   - [8.6 Résultats](#86-résultats)
   - [8.7 Traçabilité](#87-traçabilité)
- [9. Exigences non fonctionnelles](#9-exigences-non-fonctionnelles)
- [10. Contraintes](#10-contraintes)
- [11. Résultats attendus et critères d'acceptation](#11-résultats-attendus-et-critères-dacceptation)
   - [11.1 Résultats attendus](#111-résultats-attendus)
   - [11.2 Critères d'acceptation](#112-critères-dacceptation)
- [12. Risques et limites](#12-risques-et-limites)
   - [12.1 Risques](#121-risques)
   - [12.2 Limites](#122-limites)
- [13. Glossaire et points à confirmer](#13-glossaire-et-points-à-confirmer)
   - [13.1 Glossaire](#131-glossaire)
   - [13.2 Points à confirmer](#132-points-à-confirmer)

---

## 1. Présentation générale

Le projet remplace les registres papier d'un commerce de mode et de cosmétiques par une application simple, utilisée d'abord sur ordinateur par la gestionnaire du commerce. Une version mobile destinée à la propriétaire est prévue dans un second temps. Elle suivra la marchandise de chaque voyage d'approvisionnement jusqu'à sa remise au client, ainsi que tout l'argent versé et dû.

Ce document fixe les besoins, les règles métier, le périmètre et les critères d'acceptation. Il sert de référence aux phases suivantes : cahier d'analyse, cahier de conception, puis réalisation. Il ne contient aucun choix technique. La seule exigence technologique posée à ce stade est le recours à des solutions open source.

Les informations sont classées en trois natures :

- **Fait établi** : information donnée par la propriétaire ou par le chef de projet.
- **Décision validée** : recommandation acceptée pendant la collecte des besoins.
- **Point à confirmer** : information encore manquante, listée en section 13.

---

## 2. Contexte du projet

Le commerce est tenu à Yaoundé par la propriétaire, qui vend des articles de mode et des cosmétiques achetés en gros en Afrique de l'Ouest. Il n'existe aujourd'hui aucun outil informatique : tout est noté dans un cahier.

### 2.1 Marchandises

| Catégorie | Exemples | Variantes |
| --- | --- | --- |
| Vêtements africains | Ensembles hommes et femmes, tenues hommes et femmes | Modèle, taille, couleur |
| Chaussures | Hommes, femmes, enfants | Modèle, pointure, couleur, marque |
| Maroquinerie et accessoires | Sacs à main, accessoires de mode | Modèle, couleur |
| Bijoux | Hommes, femmes | Modèle |
| Cosmétiques et soins | Huiles, savons (dont savon noir et autres), soins corporels | Marque, contenance |

### 2.2 Approvisionnement

- Environ deux voyages par an, d'une durée d'environ trois semaines.
- Achats principalement au Bénin, parfois deux jours au Togo et un jour au Nigeria.
- Fournisseurs : grossistes, vendeurs professionnels et couturiers.
- Achats toujours en gros, auprès de fournisseurs informés qu'il s'agit de revente. Chaque article a son propre prix d'achat en gros, y compris dans un lot ou un ballot.
- Avant le voyage, l'argent est transféré vers le Bénin. Le transfert coûte 8 % du montant envoyé, soit 80 000 F pour 1 000 000 F. L'argent est retiré en banque à l'arrivée.
- Au Bénin et au Togo, les achats se règlent en franc CFA d'Afrique de l'Ouest. Au Nigeria, ils se règlent en naira, après change. La propriétaire connaît toujours le montant exact dépensé en FCFA.

### 2.3 Vente

- Vente à domicile, à Yaoundé.
- Les articles sont publiés dans un groupe WhatsApp qui réunit la plupart des clients.
- Livraisons à Yaoundé et expéditions vers d'autres villes du Cameroun, aujourd'hui aux frais de la propriétaire. Ces frais seront désormais ajoutés au compte du client, selon un tarif fixé par le commerce.
- Paiements en espèces, par MTN Mobile Money et par Orange Money, en FCFA d'Afrique centrale.
- Les prix se négocient : un article affiché à 30 000 F peut être cédé à 25 000 F selon le client.
- Les clients composent librement leur panier, par exemple 3 ensembles bazin, 5 paires de chaussures et 2 sacs.
- La famille aide parfois à la vente. Toutes les ventes sont notées dans le cahier de la propriétaire.

### 2.4 Pratique actuelle de suivi

Chaque soir, la propriétaire transmet au chef de projet les comptes de la journée, tirés de son cahier. Pour chaque client, elle indique les articles (modèle, nombre), leurs prix, le total, l'avance versée et le reste à payer. Elle ne remet aujourd'hui aucun reçu au client.

---

## 3. Justification et problématique

Le cahier papier ne permet pas de répondre rapidement aux trois questions que la propriétaire se pose le plus souvent : **qui me doit de l'argent ? quel est le compte de ce client ? combien j'ai gagné ?**

### 3.1 Difficultés constatées

| Domaine | Difficulté |
| --- | --- |
| Commandes | Anciennes commandes difficiles à retrouver. Commandes anticipées et commandes sur stock non distinguées. |
| Stock | Quantités disponibles mal connues. Provenance par voyage non identifiable. |
| Paiements | Montants déjà versés et paiements partiels difficiles à suivre. Dettes et crédits mal identifiés. |
| Clients | Aucune fiche centralisée ni historique. |
| Résultats | Recettes encaissées, marges et bénéfices inconnus. Pas de bilan par période ni par voyage. |
| Données | Risque de perte ou de détérioration du cahier. Aucune traçabilité. |

### 3.2 Problématique

Comment donner à la gestionnaire un outil assez rapide pour saisir chaque soir les comptes de la journée, et assez simple pour être confié plus tard à la propriétaire, tout en conservant une trace fiable de chaque article, de chaque commande et de chaque franc versé ?

La justification est donc double. D'une part, sécuriser l'argent dû par les clients, qui représente une part importante de l'activité puisque les paiements échelonnés sont très fréquents. D'autre part, savoir si chaque voyage a été rentable, ce qui est aujourd'hui impossible.

---

## 4. Objectifs

### 4.1 Objectif général

Centraliser et informatiser les opérations du commerce, de l'achat en voyage jusqu'à l'encaissement du dernier franc, avec une traçabilité de chaque article par voyage d'approvisionnement.

### 4.2 Objectifs spécifiques

| N° | Objectif | Version |
| --- | --- | --- |
| OS1 | Gérer les catégories de produits | V1 |
| OS2 | Enregistrer les produits et leurs variantes | V1 |
| OS3 | Gérer les fournisseurs (nom, pays, type) | V1 |
| OS4 | Gérer les voyages d'approvisionnement | V1 |
| OS5 | Enregistrer les achats de chaque voyage et leur coût en FCFA | V1 |
| OS6 | Suivre les frais de chaque voyage, dont les frais de transfert | V1 |
| OS7 | Gérer les entrées, réservations et sorties de stock | V1 |
| OS8 | Connaître les quantités disponibles par variante et par voyage | V1 |
| OS9 | Gérer les clients et leurs coordonnées | V1 |
| OS10 | Enregistrer les commandes anticipées | V1 |
| OS11 | Enregistrer les commandes sur marchandise disponible | V1 |
| OS12 | Enregistrer les ventes de plusieurs articles avec prix négocié | V1 |
| OS13 | Enregistrer les versements complets et partiels | V1 |
| OS14 | Suivre le solde de chaque client et la liste des débiteurs | V1 |
| OS15 | Conserver l'historique de toutes les opérations | V1 |
| OS16 | Suivre les recettes et les dépenses | V1 |
| OS17 | Calculer les marges par article vendu | V1 |
| OS18 | Afficher le bilan de chaque voyage : investi, récupéré, attendu, bénéfice | V1 |
| OS19 | Consulter les performances par période | V2 |
| OS20 | Comparer la rentabilité des voyages et produire des statistiques par catégorie et par produit | V1 |

---

## 5. Parties prenantes et utilisateurs

### 5.1 Parties prenantes

| Partie prenante | Rôle dans le projet |
| --- | --- |
| La propriétaire du commerce | Maître d'ouvrage. Source des informations métier. Utilisatrice future, avec la version mobile. |
| Florelle TCHINDA | Chef de projet, future développeuse, administratrice et gestionnaire : utilisatrice principale de la V1. |
| Famille (sœur, père) | Aident parfois à la vente. Pas d'accès à l'application en V1. |
| Clients | Ne se connectent pas. Reçoivent le relevé de compte par WhatsApp. |
| Fournisseurs | Ne se connectent pas. Sont enregistrés comme provenance des achats. |

### 5.2 Utilisateurs de l'application

| Profil | Qui | Usage | Droits |
| --- | --- | --- | --- |
| Administratrice et gestionnaire (V1) | Florelle TCHINDA | Saisie quotidienne sur ordinateur, à distance, à partir des comptes transmis chaque soir, pour une durée indéterminée. | Toutes les opérations, plus la gestion des comptes, des réglages et des sauvegardes. |
| Utilisatrice (étape ultérieure) | La propriétaire | Consultation puis saisie sur téléphone, une fois la version mobile disponible. | Toutes les opérations courantes : produits, voyages, achats, clients, commandes, ventes, versements, corrections, consultation des bénéfices. |

### 5.3 Profil de l'utilisatrice future

- Utilise uniquement un téléphone. Ne sait pas se servir d'un ordinateur.
- Lit et écrit le français sur téléphone avec effort.
- Maîtrise déjà WhatsApp et la logique de son cahier : articles, total, avance, reste.
- Dispose d'une connexion internet stable à domicile.

Ce profil guidera la conception de la version mobile. Dès la V1, l'interface reprend le vocabulaire et la logique de son cahier, pour faciliter la transition le moment venu.

---

## 6. Périmètre

La V1 couvre le cycle complet : achat, stock, commande, vente, versement et bilan. Tout ce qui n'est pas nécessaire à un usage quotidien est reporté.

| Domaine | V1, indispensable | V2, complémentaire | Hors périmètre |
| --- | --- | --- | --- |
| Produits | Catégories, produits, variantes décrites par du texte | Photos des articles | |
| Approvisionnement | Voyages, pays, fournisseurs simples, achats et frais en FCFA | Fiches fournisseurs détaillées | |
| Stock | Quantités par variante et par voyage, réservations, sorties hors vente | Inventaire assisté | |
| Clients | Fiche unique, coordonnées, historique | | |
| Commandes et ventes | Commandes anticipées, commandes sur stock, ventes de plusieurs articles, prix négocié, frais de livraison ajoutés au compte du client | | Boutique en ligne |
| Paiements | Versements (espèces, MTN Mobile Money, Orange Money), solde client, débiteurs, relevé WhatsApp, signalement des clients à relancer | | Encaissement automatique par mobile money |
| Résultats | Tableau de bord des trois questions, bilan par voyage, marge par article vendu, comparaison des voyages, statistiques par catégorie et par produit | Statistiques par période, exports | Comptabilité officielle, déclarations fiscales |
| Supports | Ordinateur, dans un navigateur | Version mobile pour la propriétaire | |
| Administration | Compte administratrice, sauvegarde et restauration, traçabilité des corrections | Compte de la propriétaire, comptes supplémentaires pour la famille | |
| Communication | Relevé envoyable par WhatsApp | | Publication automatique dans le groupe WhatsApp |

La reprise des données est limitée au voyage dont la propriétaire vient de rentrer, enregistré comme voyage n°1. On y reprend son stock restant et les commandes en cours liées à ce voyage. Les ventes antérieures et les soldes antérieurs des clients ne sont pas repris : le système démarre à zéro, et les dettes antérieures continuent d'être suivies par la propriétaire, comme aujourd'hui.

---

## 7. Besoins fonctionnels

Les besoins sont regroupés en neuf domaines. Chacun est noté BF suivi d'un numéro et d'une priorité : **I** pour indispensable en V1, **C** pour complémentaire en V2.

### 7.1 Catalogue

| N° | Besoin | Priorité |
| --- | --- | --- |
| BF01 | Créer, modifier et consulter les catégories de produits. | I |
| BF02 | Créer un produit avec sa catégorie et sa description. | I |
| BF03 | Définir les variantes d'un produit : modèle, taille, couleur, pointure ou autre caractéristique. | I |
| BF04 | Rechercher un produit ou une variante par nom, catégorie ou caractéristique. | I |
| BF05 | Associer une photo à un produit. | C |

### 7.2 Approvisionnement

| N° | Besoin | Priorité |
| --- | --- | --- |
| BF06 | Créer un voyage : dates, pays visités, statut (en préparation, en cours, terminé). | I |
| BF07 | Enregistrer un fournisseur : nom, pays, type (grossiste, vendeur, couturier), contact facultatif. | I |
| BF08 | Enregistrer un achat : voyage, pays, fournisseur facultatif, variante, quantité, prix d'achat unitaire en FCFA. | I |
| BF09 | Enregistrer les frais d'un voyage par nature : transfert d'argent, transport, hébergement, bagages ou fret, douane, autres. | I |
| BF10 | Consulter tous les achats et frais d'un voyage, avec leurs totaux. | I |

### 7.3 Stock

| N° | Besoin | Priorité |
| --- | --- | --- |
| BF11 | Faire entrer en stock les articles achetés, rattachés à leur voyage. | I |
| BF12 | Consulter le stock par variante : en stock, réservé, disponible. | I |
| BF13 | Consulter le stock restant de chaque voyage. | I |
| BF14 | Enregistrer une sortie hors vente avec son motif : cadeau, usage personnel, article abîmé, autre. | I |
| BF15 | Enregistrer le retour d'un article par un client, suivi d'un remboursement ou d'un échange contre un autre article. | I |
| BF16 | Corriger une quantité après comptage, avec une trace de l'écart. | I |

### 7.4 Clients

| N° | Besoin | Priorité |
| --- | --- | --- |
| BF17 | Créer une fiche client unique : noms et prénoms, sexe, téléphone, ville, observations. | I |
| BF18 | Retrouver un client rapidement par nom ou téléphone. | I |
| BF19 | Consulter l'historique d'un client : commandes, articles, versements, solde. | I |
| BF20 | Éviter les doublons de clients lors de la création. | I |

### 7.5 Commandes et ventes

| N° | Besoin | Priorité |
| --- | --- | --- |
| BF21 | Enregistrer une commande anticipée décrite par du texte, avec ou sans acompte et sans prix. | I |
| BF22 | Fixer le prix d'une commande anticipée après le voyage et la rattacher aux articles achetés. | I |
| BF23 | Enregistrer une commande sur stock comprenant plusieurs articles de catégories différentes. | I |
| BF24 | Pour chaque ligne, saisir la quantité, le prix demandé et le prix accordé. | I |
| BF25 | Réserver les articles d'une commande jusqu'à leur remise au client. | I |
| BF26 | Enregistrer la remise des articles au client, totale ou partielle, y compris avant paiement complet. | I |
| BF27 | Ajouter au compte du client les frais de livraison ou d'expédition quand il demande à être livré ou expédié, au tarif fixé par le commerce. | I |
| BF28 | Annuler une commande en indiquant le sort de l'acompte : remboursé ou laissé au crédit du client. | I |
| BF29 | Saisir rapidement au clavier les ventes d'une journée, client par client, dans l'ordre du cahier. | I |
| BF30 | Consulter les commandes par statut. | I |

### 7.6 Paiements et dettes

| N° | Besoin | Priorité |
| --- | --- | --- |
| BF31 | Enregistrer un versement : client, date, montant, moyen de paiement. | I |
| BF32 | Afficher en permanence le solde de chaque client. | I |
| BF33 | Afficher la liste des clients débiteurs avec le montant dû et la date du dernier versement. | I |
| BF34 | Générer un relevé de compte client à envoyer par WhatsApp : articles, prix accordés, frais de livraison, versements, reste à payer. | I |
| BF35 | Enregistrer un remboursement à un client. | I |
| BF36 | Signaler automatiquement les clients sans versement depuis une durée fixée (30 jours par défaut, modifiable), pour aider à la relance. | I |

### 7.7 Dépenses et résultats

| N° | Besoin | Priorité |
| --- | --- | --- |
| BF37 | Définir et modifier les tarifs de livraison par quartier de Yaoundé et les tarifs d'expédition par ville. | I |
| BF38 | Enregistrer le coût réel payé au livreur ou au transporteur. | I |
| BF39 | Afficher le bilan d'un voyage : argent investi, argent récupéré, encore attendu, bénéfice. | I |
| BF40 | Calculer la marge de chaque article vendu : prix accordé moins prix d'achat. | I |
| BF41 | Afficher le montant total des remises accordées. | I |
| BF42 | Consulter ventes, encaissements et bénéfice sur une période choisie. | C |
| BF43 | Comparer les voyages entre eux et produire des statistiques par catégorie et par produit. | I |
| BF44 | Exporter les données sous forme de tableau. | C |

### 7.8 Tableau de bord

| N° | Besoin | Priorité |
| --- | --- | --- |
| BF45 | Afficher en page d'accueil le total dû par les clients et les principaux débiteurs. | I |
| BF46 | Donner accès en un geste au compte d'un client. | I |
| BF47 | Afficher le bénéfice du voyage en cours et les encaissements récents. | I |

### 7.9 Administration

| N° | Besoin | Priorité |
| --- | --- | --- |
| BF48 | Se connecter avec un compte personnel protégé. | I |
| BF49 | Gérer les comptes et leurs droits (administrateur uniquement). | I |
| BF50 | Sauvegarder et restaurer les données (administrateur uniquement). | I |
| BF51 | Consulter l'historique des modifications : qui, quand, quoi. | I |

---

## 8. Règles métier

Ces règles décrivent le fonctionnement réel du commerce. Elles s'imposent à toutes les phases suivantes.

### 8.1 Approvisionnement

- **RG01.** Chaque article acheté est rattaché à un voyage, à un pays d'achat et, s'il est connu, à un fournisseur.
- **RG02.** Les achats se font toujours en gros. Chaque article a un prix d'achat unitaire connu, y compris dans un lot ou un ballot.
- **RG03.** Tout achat est enregistré en FCFA, au montant réellement dépensé que la propriétaire connaît. Le montant en monnaie locale (franc CFA d'Afrique de l'Ouest ou naira) peut être noté, sans être obligatoire.
- **RG04.** Les frais d'un voyage sont rattachés à ce voyage. Ils comprennent les frais de transfert d'argent vers le Bénin, de 8 % du montant envoyé.

### 8.2 Stock

- **RG05.** Le stock est suivi par variante. On sait toujours de quel voyage provient chaque article restant.
- **RG06.** Un article réservé pour un client reste en stock mais n'est plus disponible pour les autres clients.
- **RG07.** Toute sortie de stock hors vente est enregistrée avec son motif. Un article retourné par un client revient en stock et donne lieu à un échange (cas occasionnel) ou à un remboursement (cas rare). Aucun avoir n'est émis.
- **RG08.** Le stock disponible ne peut pas devenir négatif. Un article non possédé ne peut pas être vendu.

### 8.3 Commandes et ventes

- **RG09.** Une commande anticipée est une demande décrite par du texte. Elle n'a pas de prix avant le voyage et peut recevoir un acompte. Elle n'est jamais une vente.
- **RG10.** Le prix d'une commande anticipée est fixé après le voyage, quand les articles achetés lui sont rattachés.
- **RG11.** Une commande sur stock réserve ses articles. Par défaut, ils sont remis au client après paiement complet.
- **RG12.** Pour un client de confiance, et sur décision de la propriétaire au cas par cas, les articles peuvent être remis avant paiement complet. Le reste dû devient une dette du client.
- **RG13.** Une vente est constatée à la remise des articles au client. C'est à cette date qu'elle compte dans les résultats.
- **RG14.** Une commande peut contenir plusieurs articles de catégories différentes. Chaque ligne porte une quantité, un prix demandé et un prix accordé.
- **RG15.** Quand un client demande une livraison ou une expédition, les frais correspondants sont ajoutés à son compte, au tarif fixé par le commerce pour le quartier de Yaoundé ou la ville d'expédition. Le coût réel payé au livreur ou au transporteur est enregistré comme une dépense.

### 8.4 Statuts d'une commande

| Statut | Signification |
| --- | --- |
| Anticipée | Demande enregistrée avant le voyage, sans prix. |
| À confirmer | Articles achetés au retour, prix à fixer et à annoncer au client. |
| Réservée | Articles disponibles et mis de côté pour le client. |
| Remise partiellement | Une partie des articles a été remise au client. |
| Remise | Tous les articles ont été remis au client. La vente est constatée. |
| Annulée | Commande abandonnée. L'acompte est remboursé ou reste au crédit du client. |

L'état du paiement se lit sur le compte du client (RG17), pas sur la commande. Une commande peut donc être remise sans être réglée, en application de la RG12.

### 8.5 Paiements et dettes

- **RG16.** Un versement est enregistré avec sa date, son montant et son moyen de paiement : espèces, MTN Mobile Money ou Orange Money.
- **RG17.** Un versement s'impute sur le compte du client, pas sur une commande précise. Quand un client doit de l'argent sur plusieurs voyages, le versement règle par défaut la dette la plus ancienne. La gestionnaire peut l'affecter à un autre voyage si le client le précise.
- **RG18.** Le solde d'un client est égal au total des articles qui lui sont remis ou réservés, plus les frais facturés, moins ses versements et plus ses remboursements. Un solde en faveur du client correspond à un acompte ou à un trop-perçu.
- **RG19.** Il n'y a ni plafond ni échéance de crédit. La décision d'accorder un crédit appartient à la propriétaire. Un client débiteur sans versement depuis la durée fixée (30 jours par défaut) est signalé comme à relancer.
- **RG20.** Après chaque versement, un relevé de compte peut être envoyé au client. Ce relevé n'est pas une facture au sens légal.

### 8.6 Résultats

- **RG21.** La marge d'un article vendu est égale à son prix accordé moins son prix d'achat unitaire.
- **RG22.** Le bilan d'un voyage se lit en quatre montants :
    - **argent investi** : achats plus frais du voyage ;
    - **argent récupéré** : versements reçus pour les articles de ce voyage ;
    - **encore attendu** : montant dû par les clients pour les articles de ce voyage ;
    - **bénéfice** : argent récupéré moins argent investi. Il est négatif tant que la mise n'est pas récupérée.
- **RG23.** La différence entre les frais de livraison facturés et leur coût réel entre dans le bénéfice.

### 8.7 Traçabilité

- **RG24.** Aucune opération n'est supprimée. Une correction crée une nouvelle opération qui laisse visible l'opération d'origine, son auteur et sa date.
- **RG25.** Tous les montants sont en FCFA, sans décimales. L'application est entièrement en français.

---

## 9. Exigences non fonctionnelles

En V1, la rapidité de saisie sur ordinateur prime. La simplicité sur téléphone guidera la version mobile.

| N° | Domaine | Exigence |
| --- | --- | --- |
| ENF01 | Ergonomie | V1 conçue pour l'ordinateur. L'affichage sur téléphone n'est pas exigé en V1, mais l'interface ne doit pas l'empêcher plus tard. |
| ENF02 | Ergonomie | Saisie rapide au clavier : passage d'un champ à l'autre sans souris, recherche par les premières lettres, choix dans des listes, montants sans décimales. |
| ENF03 | Ergonomie | Montants très lisibles, présentation proche du cahier, vocabulaire du commerce (« avance », « reste », « mettre de côté »). |
| ENF04 | Ergonomie | Les trois questions du tableau de bord obtiennent leur réponse en un geste au plus depuis l'accueil. |
| ENF05 | Ergonomie | La saisie d'une vente type (un client, plusieurs articles, une avance) prend moins d'une minute au clavier. |
| ENF06 | Ergonomie | Confirmation claire avant toute opération importante (annulation, remboursement, correction). |
| ENF07 | Fiabilité | Aucun montant ni opération ne peut être perdu après validation. |
| ENF08 | Fiabilité | Sauvegarde automatique au moins quotidienne, copie conservée hors de l'appareil, restauration testée. |
| ENF09 | Cohérence | Les soldes, stocks et bilans sont toujours recalculés à partir des opérations, jamais saisis à la main. |
| ENF10 | Sécurité | Accès protégé par compte personnel. Droits distincts entre administratrice et utilisatrice. |
| ENF11 | Sécurité | Les données des clients (noms, téléphones, dettes) ne sont visibles que des utilisateurs autorisés. |
| ENF12 | Traçabilité | Chaque opération conserve son auteur, sa date et son heure. |
| ENF13 | Performance | Les écrans courants s'affichent en moins de 3 secondes sur une connexion ordinaire. Volumétrie indicative : environ 150 clients (134 membres dans le groupe WhatsApp) et un nombre élevé d'articles par voyage, non chiffré à ce jour. |
| ENF14 | Réseau | Fonctionnement en ligne. Aucun mode hors ligne n'est exigé, la connexion étant stable. |
| ENF15 | Accès à distance | L'application est utilisable à distance : depuis le centre-ville de Yaoundé par l'administratrice et depuis Soa par la propriétaire. |
| ENF16 | Maintenabilité | Code source versionné, documenté et modifiable par le chef de projet seul. |
| ENF17 | Formation | Un guide d'utilisation court, illustré et en français simple, accompagne la version mobile. |
| ENF18 | Évolutivité | La version mobile (V2) offre un écran de téléphone, de gros boutons et un minimum de texte à taper, adaptés au profil de la propriétaire. |

---

## 10. Contraintes

| Type | Contrainte |
| --- | --- |
| Technologique | Solution entièrement open source, administrable et modifiable sans dépendre d'un éditeur payant. Aucun choix technique avant la phase de conception. |
| Environnement | Développement sous Ubuntu, versionnement sur un dépôt GitHub. |
| Langue et devise | Interface en français. Montants en FCFA d'Afrique centrale. |
| Utilisateurs | Une seule gestionnaire, sur ordinateur, en V1. Utilisatrice future peu à l'aise avec l'écrit et équipée seulement d'un téléphone. |
| Organisation | Saisie à distance par la gestionnaire, à partir des comptes transmis chaque soir, pour une durée indéterminée. |
| Ressources | Projet mené par une seule personne, sur son temps personnel. |
| Budget | Coûts d'exploitation à limiter au strict nécessaire. |
| Méthode | Quatre phases successives (cahier des charges, analyse, conception, réalisation), chacune validée explicitement avant la suivante. |
| Calendrier | Aucune échéance imposée. La priorité est un outil simple, utilisé chaque jour. |

---

## 11. Résultats attendus et critères d'acceptation

### 11.1 Résultats attendus

- Le cahier papier n'est plus la seule trace : toutes les ventes du voyage n°1 sont saisies dans l'application.
- La propriétaire sait à tout moment qui lui doit de l'argent et combien.
- Chaque client peut recevoir un relevé clair de son compte.
- Le bilan de chaque voyage est connu sans calcul manuel.
- La saisie quotidienne d'une journée de comptes devient une tâche courte et routinière pour la gestionnaire.

### 11.2 Critères d'acceptation

La V1 est acceptée quand chacun des tests suivants est réussi sur des données réelles du voyage n°1.

| N° | Critère | Vérification |
| --- | --- | --- |
| CA01 | Un achat saisi pendant un voyage apparaît dans le stock de ce voyage avec son prix en FCFA. | Saisie d'un lot de 10 articles, contrôle du stock et du total du voyage. |
| CA02 | Un article réservé n'est plus proposé à un autre client. | Tentative de vente du dernier exemplaire réservé. |
| CA03 | Une commande anticipée sans prix ni paiement peut être suivie jusqu'à sa remise. | Parcours complet d'une commande anticipée avec acompte. |
| CA04 | Le prix accordé après négociation est conservé à côté du prix demandé. | Vente à 25 000 F d'un article affiché à 30 000 F. |
| CA05 | Le solde d'un client est juste après plusieurs versements échelonnés. | Comparaison avec un calcul manuel sur 3 clients réels. |
| CA06 | La liste des débiteurs correspond aux dettes nées depuis le démarrage du système. | Rapprochement avec le cahier, pour les ventes du voyage n°1, au jour du test. |
| CA07 | Le relevé envoyé par WhatsApp est compris par un client sans explication. | Envoi à 2 clients volontaires. |
| CA08 | Le bilan du voyage n°1 donne l'argent investi, récupéré, attendu et le bénéfice. | Contrôle sur la base des achats, frais et versements saisis. |
| CA09 | Une correction laisse visible l'opération d'origine. | Correction d'un versement erroné, consultation de l'historique. |
| CA10 | Une sauvegarde peut être restaurée sans perte. | Restauration complète sur un environnement de test. |
| CA11 | Les comptes d'une journée type sont saisis rapidement. | Saisie de 10 clients en moins de 15 minutes. |
| CA12 | Une vente type est saisie en moins d'une minute au clavier. | Chronométrage de 5 saisies. |

---

## 12. Risques et limites

### 12.1 Risques

| Risque | Conséquence | Mesure proposée |
| --- | --- | --- |
| Décalage entre la vente et la saisie à distance | Stock affiché faux, article promis à deux clients | Comptes transmis et saisis chaque soir. Rapprochement hebdomadaire avec le cahier. |
| Saisie quotidienne trop longue | Retards de saisie, données incomplètes | Saisie optimisée au clavier, formulaire calqué sur le cahier, V1 limitée à l'essentiel. |
| Erreurs de saisie des montants | Soldes clients faux, litiges | Confirmation avant validation, relevé envoyé au client, corrections tracées. |
| Données incomplètes du voyage n°1 | Bilan du premier voyage approximatif | Reprise soignée du stock restant, bilan du voyage n°1 signalé comme partiel. |
| Perte de données | Disparition des dettes et de l'historique | Sauvegarde automatique hors de l'appareil, restauration testée. |
| Disponibilité limitée du chef de projet | Retard ou abandon du développement | Périmètre V1 réduit, livraison par étapes. |
| Exposition des données des clients | Atteinte à la confidentialité | Accès par compte personnel, droits limités. |

### 12.2 Limites

- L'application n'est pas un logiciel de comptabilité. Elle ne produit ni facture légale ni déclaration fiscale.
- Le bilan d'un voyage dépend de l'exactitude des frais saisis, que la propriétaire connaît de façon approximative.
- Les ventes et les soldes clients antérieurs au voyage n°1 ne sont pas repris. Les statistiques et les soldes commencent donc à ce voyage. Les dettes antérieures restent suivies hors de l'application.
- Les clients n'ont pas accès à l'application.

---

## 13. Glossaire et points à confirmer

### 13.1 Glossaire

| Terme | Définition |
| --- | --- |
| Gestionnaire | Personne qui tient l'application au quotidien. En V1, Florelle TCHINDA. |
| Voyage | Séjour d'approvisionnement d'environ trois semaines en Afrique de l'Ouest, auquel sont rattachés achats et frais. |
| Lot ou ballot | Ensemble d'articles achetés en gros, identiques ou différents, chacun avec son prix unitaire. |
| Variante | Déclinaison d'un produit selon le modèle, la taille, la couleur, la pointure ou une autre caractéristique. |
| Commande anticipée | Demande d'un client enregistrée avant le voyage, décrite par du texte, sans prix. |
| Acompte ou avance | Somme versée par le client avant la remise des articles. |
| Réservation | Mise de côté d'un article pour un client. |
| Remise | Moment où le client emporte ou reçoit les articles. Il constate la vente. |
| Tarif de livraison | Montant fixé par le commerce selon le quartier de Yaoundé ou la ville d'expédition, ajouté au compte du client. |
| Prix demandé | Prix annoncé par la propriétaire avant négociation. |
| Prix accordé | Prix final convenu avec le client. |
| Solde client | Ce que le client doit, ou ce qui lui est dû. |
| Relevé de compte | Récapitulatif envoyé au client : articles, versements, reste à payer. |
| FCFA | Franc CFA d'Afrique centrale (XAF), devise de vente au Cameroun. |
| Franc CFA d'Afrique de l'Ouest | Devise du Bénin et du Togo (XOF), à parité fixe avec le FCFA. |
| Naira | Devise du Nigeria. |

### 13.2 Points à confirmer

Tous les points soulevés pendant la collecte des besoins ont été tranchés. Le nombre d'articles par voyage reste à estimer lors de la saisie du voyage n°1, sans incidence sur les exigences de ce document.
