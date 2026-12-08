# Rapports du back-office (Dashboard) – relevé du 08/12/2026 sur organisation de démonstration (v2.13.5), complété sur une org multi-stores avec données (consultation seule)

Accès : back-office > icône Dashboard (/fr/dashboard/...). URL directe : `https://backoffice.restomax.com/fr/dashboard/<chemin>` (L = `listing/<id>`, D = `datawarehouse/<id>`).

## Fonctionnement commun
- **Période** en haut à droite (date début → date fin) + **Rafraîchir**. Les heures d'ouverture des magasins servent de bornes (une journée = ouverture → ouverture suivante).
- Sélecteurs **Entité / Store** en haut à gauche (partagés avec la session du responsable).
- **Listings (L)** : tableau triable, filtre texte sous chaque colonne, bouton « Téléchargez le XLSX » (export = téléchargement, demander avant). Certains n'affichent leurs colonnes que s'il y a des données (marqués *colonnes non relevées*).
- **Rapports dynamiques (D)** : tableau croisé (pivot) : glisser les champs en lignes / colonnes / données, « Personnaliser mon rapport ». Ne PAS cliquer « Save », « Save as » ni « Save default layout » sans accord (modifie le modèle pour tous).
- organisation de démonstration = org démo sans ventes : rapports vides. Colonnes relevées sur les en-têtes, complétées sur une org client avec données.
- **Période par défaut = aujourd'hui** : chaque rechargement de page remet la période sur le jour. Raccourcis du sélecteur : Aujourd'hui, Hier, Semaine, Semaine précédente, 7 derniers jours, Mois, Mois précédent, 30 derniers jours, Trimestre, Dernier trimestre, Semestre, Année civile, Année civile précédente, 365 derniers jours, ou Personnalisée (2 calendriers). Changer la période ne modifie rien chez le client.
- **Rapports lourds** : sur une org multi-stores, une semaine de listing détaillé (ex. Facturation et paiements) peut figer ou faire planter l'onglet Chrome. Commencer par une journée ou un seul store, puis élargir.
- Rapports « pivot » : une colonne par utilisateur, famille, store ou mois (Par utilisateur, Pointages, Par famille, L266, L267, L313, L292, L361, L364). Le nombre de colonnes dépend des données.

## Index rapide : « je cherche… »
| Besoin | Rapport |
|---|---|
| CA d'une période, panier moyen, couverts | Dashboard > Chiffre d'affaires |
| Rapport Z (clôtures, totaux TVA) | Dashboard > Rapport Z ; 01 > Rapport Z / Origin (L328) |
| CA par mode de paiement / jour, toutes caisses | 01 > Vue journalière (L262) ; 02 > Encaissement par store (L223) |
| Retrouver un ticket précis | 01 > Tickets (L228) ou Tickets détaillés (L229) ; 10 > Visu détaillé V2 (L407) |
| Paiement carte / terminal / transaction | 02 > Paiements détaillés (L273), Liste des transactions numérique (L290) |
| Rendu cash sur paiement carte | 02 > L329 (par Z) / L331 (par ticket) |
| Écart de caisse, fond de caisse, Glory | 03 > client de démonstrationon de caisse (L252) ; Cash In/Out (L253) |
| Caisse pas clôturée | 03 > Caisses non clôturées (L259) |
| Annulations, lignes supprimées, vol | 10 > Tracer lines (L251), Tracer documents (L260), annulation après PROFORMA (L311/L312) |
| Remises | 10 > Remises par caissier (L381), par jour/Z (L380), par raison (L382), détaillées (L241) |
| Ventes par serveur / utilisateur | Dashboard > Par utilisateur ; 01 > Rapport de marge par utilisateur (L284) |
| Ventes par article / famille | Dashboard > Par famille ; 04 (quantités) ; 13 > Top 50 articles / Top 30 familles |
| Ventes par heure | 01 > Tickets par heure (L222), Ventes familles par heure (L243) ; 13 > CA / heure / store |
| Marge | 01 > Rapport de marge (L248), détaillés (L282) |
| TVA | 01 > Détails TVA par article (L296 / L314) ; 02 > Par taux de TVA (L321 / L325) |
| Deliveroo / Uber / Takeaway | 01b > L386 (détail) / L389 (par jour) |
| Comptabilité | 08 > Exports comptables (L336 / L337 / L394), Tickets non facturés (L399) |
| Facture envoyée par mail / Peppol | 08 > Factures envoyées par mail (L299) |
| Solde cashless / client / voucher | 05a / 05b / 05c |
| Stock | 04 > Stock courant et prix (L300) ; 07 > Stock actuel (L309) |
| Comparaison année -1 | 01 > Rapport de gestion comparatif (L392) |
| Badgeuse, pointage employés | 11 > RH work in work out (L219) ; Dashboard > Horaires employés (D165) |
| Temps de préparation cuisine | 11 > Temps de production (L226 / L333) |
| Réservations | 12 > Aperçu (L327) |
| SMS / WhatsApp / mails envoyés | Dashboard > Messages logs ; 14 > Historique des envois email (L295) |

## Dashboard (menu principal)
| Rapport | Chemin | Contenu |
|---|---|---|
| Dashboard du jour | daily-ca | Ventes du jour (MAJ toutes les 10 min) : nb ventes, articles, panier moyen, CA, en cours (commandes/tickets), couverts |
| Chiffre d'affaires | ca | Mêmes tuiles sur la période + graphique CA (Total / Sur place / À emporter / Retail / Livraison). Choix TVA incl./excl. Tableau « Statistiques du C.A. » (1 ligne par jour et par magasin, XLSX) : TTC, TTC EATIN / TAKEAWAY / RETAIL / DELIVERY, TTC / HTVA / TVA par taux (21/12/6/0), Tickets, Arrondi, puis une colonne par moyen de paiement (Carte bancaire, Cash, Virement à effectuer, CORRECTION CARTE…) |
| Rapport Z | reportz | Liste des Z : ouverture, fermeture, magasin, journal, total TVAC / HTVA, nb tickets, TTC / HTVA / TVA par taux. XLSX |
| Par famille | itemlevels | CA par famille : 1 ligne par date et store, 1 colonne par famille |
| Par utilisateur | caglobalusers | CA : 1 ligne par date et magasin, 1 colonne par utilisateur, totaux en bas |
| Pointages | pointglobalusers | Pointages (articles encodés) : même présentation que Par utilisateur |
| Détails des ventes | salesdetails | Article, Quantité, Prix, Nb remises, Total remises, Total, Hiérarchie, Magasin |
| Par service | caservices | Date, Magasin, Service, Heure début / fin (tranches d'1 h), Tickets, Couverts, HTVA, TTC, TVA |
| Messages logs | message-logs | SMS / WhatsApp : envoyé à, type, référence, nom, téléphone, canal, origine, statut (livré / échoué), template, langue, magasin |
| Consignes gobelets (Aucxis) | rfid-deposits | Consignes RFID (Aucxis) |

## 00. « NEW » Rapports dynamiques (pivots)
- Ventes multi magasins (D174) – par défaut lignes Ticket / Article, valeurs Qté, Total HTVA, Total TVAC. Champs disponibles (« Personnaliser mon rapport ») : Article Cat1-4, Famille, ID, Nom, PA / PA2 / PA3, Ref. int. ; DATA Qté, Total HTVA, Total TVAC, TVAC avant remise, Remise ; Date, Jour, Entité, STORE, POS, Table, Ticket, Ticket Note, Nombre remises, Prix unit, TVA %
- Ventes 1 magasin, déprécié (D159)
- Paiements, date ticket (D164) / date paiement (D161)
- Horaires employés (D165)
- Chiffre d'affaires (L256) : renvoie vers Dashboard > Chiffre d'affaires

## 01. Ventes
- Rapport de marge par utilisateur (L284) : Utilisateur, Qté, Vente TVAC/HTVA, Achat, Marge, Marge %
- Tickets par heure (L222) / Pointage par heure (L221) : Créneau horaire, Entité, Store, Total
- Rapport de marge (L248) : Société, Nom, Prénom, Store, FrontOffice, POS, Ticket, Date, Utilisateur, Qté, Vente TVAC/HTVA, Achat, Marge, Marge %
- Rapport de marge détaillés (L282) : idem + Article, Prix unit, Remise %, TVA %, Prix achat 1/2/3 et marges
- Ventes – détail propositions (L224) : Article, Hiérarchie, Qté, Total
- Tickets par jour tous stores (L287) / par store (L289) : Jour, (Store), Nb ventes, Total
- Tickets (L228) : client, IdMapping, Utilisateur, Store, Front Office, POS, Ticket, Date, Total, Type, Détail carte, Montant
- Tickets (Beta) (L338) – vide même sur une org active : colonnes non relevées
- Tickets détaillés (L229) : client, Liste de prix, Store, POS, Ticket, Date, Article, Qté, Prix, Remise %, TVA %, Total TVAC, Note
- À facturer : participation société (L257) : Z, client, Store, POS, Date, Ticket, Article, Qté, Prix, Remise, Total TVAC, Prix standard, À facturer entreprise / client, TVA %
- Ventes familles par heure (L243) : Créneau, Entité, Store, Famille, Qté, Total
- Vue journalière (L262) : Store, Date, Z, Transactions, Nb couverts, Total TVAC
- Client – Vouchers (L231) : Type, Nom, Barcode, Montant initial / actuel, Use count, Dates création / validité
- Facturation et paiements (L238) : Date facture, N° facture, Id client, Client facturé, N° TVA, N° ticket, Client ticket, Type de conso, TVA %, HTVA, TVAC, puis 1 colonne par moyen de paiement (lourd)
- Détails des ventes sans proposition (L269) : Article, Qté, Prix, Nb remises, Total remises, Total, Date, Hiérarchie, Catégorie 1, Ref. int., Store
- Détails TVA par article (L296) : TVA %, Type de conso, Article, Qté, HTVA, TVA, TVAC ; journalier par store (L314)
- CA POS / Origin (L285) : Date, Store, Origin, Journal, CA HTVA, TTC/HTVA/TVA par taux (21/12/6/0)
- CA POS + B2B (L237) : Date, Store, Type, CA HTVA, ventilation par taux
- Détails des ventes / Chiffre d'affaires avec date d'enlèvement (L274 / L275) : pour commandes à retirer
- Pointage par famille (L292) : Store, Utilisateur, Date, puis 1 colonne par famille
- Ventes par commercial, détail (L303) / groupé (L304) : comparaison date filtre vs année -1 et -2 (Qté, HTVA)
- Vente par cols (L307) : client, code postal, catégorie, fournisseur, Store, Article, Qté, Cols, HTVA, Utilisateur
- Rapport Z / Origin (L328) : Z, ouverture, clôture, Store, Journal, Total TVAC, Origine
- Rapport de gestion comparatif −1 an (L392) : Entity, Store, nb tickets, CA HTVA, panier moyen vs −1 an, % var, effet volume / effet prix
- Pointages employés (D155), PIVOT ventes par commercial (D157), DW BOWeb CA ticket (D158) : pivots

## 01b. Commandes
- Deliveroo / Uber / Takeaway (L386) : Magasin, Platform, Order n°, Ticket n°, Date commande / ticket, Total, Référence, Client, Note
- Deliveroo / Uber / Takeaway par jour (L389) : Magasin, Platform, Date, Total
- Commandes à préparer (L322) : Store, Date enlèvement / livraison, Numéro, Hiérarchie, Client, Qté, Article, Note, Détail

## 02. Paiements
- Liste des transactions numériques (L290) : Store, Journal, Date, Ticket/Order, Total, PaymentType, Amount, TransactionDate, CardNumber (masqué), CardType, TransactionId
- Encaissement par store (L223) : Entité, Store, Z, Total
- Carte bancaire par type (L258) : Entité, Store, Z, Date ouverture / clôture, Entrée caisse, Sortie caisse, Total, Cash
- Paiement online par type (L268) – vide si pas de paiement en ligne : colonnes non relevées
- Encaissement par POS (L261) : Entité, Store, Z, POS, Total, puis 1 colonne par moyen de paiement (Carte bancaire, Cash, Virement, CORRECTION CARTE, Arrondi…) + graphique
- Par taux de TVA (L321) : Store, Date, Paiement, 1 colonne par taux (0 / 6 / 12 / 21 %) + graphique
- Paiements détaillés (L273) : Entité, Store, Z, POS, Client, N°, Date, Détail carte, ID terminal, Total
- Par taux de TVA par client (L325) : Store, client, Date ticket, N° ticket, Paiement, TVA %, TVAC, HTVA
- Rendu cash sur paiement électronique / Z (L329) : Z, dates, Store, TVAC, HTVA, Tickets, Panier moyen, Sur place, À emporter, Livraison, Annulation, Remises, Retour, Convives, Remboursement cash, Carte, Cash
- Rendu cash sur paiement électronique / Ticket (L331) : Store, Date, Journal, N°, Total TVAC, Rendu cash, Total carte

## 03. Caisses
- client de démonstrationon de caisse (L252) : Store, Date clôture, POS, Type, Montant fixé, Z, Montant ouverture / fermeture + erreurs et messages, Montant remise en banque
- Cash In/Out (L253) : Store, POS, Z, Type, Date, Montant, Note
- Caisses non clôturées (L259) : Store, POS, Ticket, Date, Total, Utilisateur, Type, Montant

## 04. Articles
- Quantité articles par store (L263) / par type de conso (L264) / par heure (L265) : Hiérarchie, Catégorie 1, Article, Total
- Quantité articles par mois (L266) : Hiérarchie, Catégorie 1, Article, 1 colonne par « store (mois) », Total
- Total articles encaissés par user (L267) / pointés par user (L313) : Hiérarchie, Catégorie 1, Article, 1 colonne par utilisateur, Total
- Stock courant et prix (L300) : ID, Actif, Ref. int., Catégorie 1, Nom, Store, Stock, TVA %, Prix TVAC, Prix achat + une colonne par liste de prix

## 05a. Compte cashless
- Historique consommation / alimentation (L249) : Entité, ID, client, Code, Solde, Date, Montant
- Historique alimentation (L245) : ID, Client, Journal, Alimenté par / le, Email, N° TVA, Carte cashless, Montant, Solde, Expiration
- Virement à effectuer / ticket (L330) : Store, Date, N°, client, Virement à effectuer, TTC et HTVA par taux
- Solde par voucher (L384) : Actif, Voucher ID, client, Montant initial / actuel, Type, Dates, Ticket
- Solde par client (L385) : client, Total alimenté, Solde

## 05b. Comptes clients (virement)
- Solde client (L270) : Société, Nom, Prénom, IdMapping, Total

## 05c. Vouchers
- Gift vouchers (L398) : Entité, Type, Actif, Montant initial, Solde, Valide depuis, Expire le, Créé le
- Fidelity vouchers (L401) : Entité, client, Points initiaux, Solde de points, Montant initial, Solde

## 06. Fournisseur
- Facturation par fournisseur (L281) : Fournisseur, Store, Article, Catégorie, Hiérarchie, Qté, HTVA
- TOP CA fournisseur (L308) : Fournisseur, client, Commercial, Qté, Cols, HTVA, TVAC

## 07. Stock, transfert, inventaire
- Stock correction (L288) : Date, Journal, Numéro, Store, Tiers, Article, Ref. int., Qté
- Inventaire à date (L305, période de fin = début de journée) : Store, Hiérarchie, Catégorie, Article, Prix achat, Stock, Total
- Stock actuel (L309) : Store, Article, Actif, Code-barres, Ref. int., Cat 1-4, Hiérarchie, Fournisseur, Prix achat 1/2/3, Stock
- Inventaire : IN vs OUT (L310) : Store, Date clôture, Article, Q OUT, Q IN, Prix achat
- Sorties de stock (L315) : Store, Vers, Référence, Article, Fournisseur, Qté, Hiérarchie, Cat 1-4

## 08. Comptabilité
- Factures envoyées par mail (L299) : client, Store, Journal, Numéro, Date, TVAC, HTVA, Destinataires, Date email, Distribué ?, Date Peppol, Compta ?
- Export comptable / famille (L336) et / TVA (L337) : Entité, Store, N° Z, dates/heures, Journal, Compte général, Description, TVA, Débit, Crédit
- Export comptable / compte général (L394) : Entité, Store, dates, Journal, Compte général, Débit, Crédit
- Tickets non facturés (L399) : Store, client, À facturer ?, Fréquence, Ticket ID, Date, Total, Paiement
- NC client comptoir, rapport Z (L233) : Store, Journal, Mois, Société, TVA %, HTVA, TVA, TVAC

## 09. Intrastat, taxes & accises
- Intrastat réception (L276) : Type, Pays, Opérations, Code, Libellé, Poids, Unité supp., Valeur, Région, Dates
- Accises (L277) : Code, Date, Store, Tiers, Article, Contenance, Titrage, Qté, Litrage, Litrage 100°, Hectolitre 100°
- Accises par degré d'alcool (L283), Stock courant par code accise (L297)

## 10. Contrôle antivol
- Remises par caissier (L381) / par jour-Z (L380) / par raison (L382) : Store, (Utilisateur / Raison), Z, dates, Total discount
- Remises détaillées avec raison (L241) : Utilisateur, Store, Z, POS, Client, Table, Ticket, Date, Qté, Prix, Montant initial, Remise %, Total remises, TVAC, Description, Raison
- Raison de remise sans proposition (L301) ; Raison de retour (L242) : Utilisateur, Store, Z, Table, Ticket, Date, Article, Qté, Prix, Remise %, Raison
- Tracer documents (L260) : Store, Utilisateur, Type, Table, Ticket, Ancienne / Nouvelle valeur, Date création / tracer / clôture, minutes après création / avant clôture
- Tracer lines (L251) : idem au niveau ligne (Qté, Article) – annulations de lignes par utilisateur
- Résumé / Détail annulation après PROFORMA (L311 / L312)
- Visu détaillé (L326) : une ligne par ligne de ticket avec Date, Heure, Store, Table, Couverts, POS, User, Ticket, article, qté, prix, remise, TVA, date d'impression, total + jusqu'à 5 paiements
- Visu détaillé V2 (L407) : Date, Heure, Store, Table, Couverts, POS, Utilisateur, Ticket, Événement, Description (journal des événements du ticket)

## 11. Planning & RH
- Temps de production, moyenne 7 j (L226) : Article, Hiérarchie, Théorique, Min, Max, Moyenne
- Temps de production, historique 2 j (L333) : Date, Ticket, Ready, User, Order Theory, durée
- RH work in / work out (L219) : Entité, Store, User, Date, Heure, In/Out

## 12. Booking
- Aperçu (L327) : Store, Numéro, Date, Plage horaire, Zone, Convives, Statut, Montant, Client, contact, Note, Créé le

## 13. Retail
- Top 50 articles / quantité (L367) ; Top 30 familles / quantité (L365) et / CA (L366) ; Top 50 clients / CA (L368)
- CA / heure / store (L360) et / store / heure (L372) ; CA / jour / store (L361 : Date + 1 colonne par store + Total) et / store / jour (L374)
- Panier moyen / jour / store (L364 : Date + 1 colonne par store) et / store / jour (L376)
- CA période vs période −7 jours (L362) : Store, Jour, Date, Date −7 j, Total, Total −7 j

## 14. Marketing
- Historique des envois email (L295) : expéditeur, destinataires, CC, sujet, date d'envoi, statut
- Email – Newsletter (L286) / par store (L324) : fiche client complète (contact, langue, newsletter, adresse, B2B, dernier achat)
