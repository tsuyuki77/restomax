# Paramètres d'une caisse Restomax app (relevé le 03/12/2026)

Source : caisse de test [MASQUÉ] – [environnement de test], Restomax app v4.2.52 (patch 1, API v8), Android 14, via TeamViewer WebClient (onglet Chrome partagé par un utilisateur autorisé). Relevé en lecture seule, rien modifié.

## Accès à distance (TeamViewer WebClient)
- L'utilisateur autorisé ouvre la session TeamViewer dans Chrome et met l'onglet dans le groupe de travail autorisé.
- Clic : le premier clic donne parfois seulement le focus, refaire le clic.
- Défilement : la molette fonctionne dans les panneaux de paramètres (≈ 130 px par 10 crans) ; le glisser fonctionne dans le menu de gauche.
- Attention : après un défilement, l'écran distant se redessine avec un léger retard → reprendre une capture avant de cliquer (un clic est tombé sur la mauvaise section le 03/12, sans conséquence).
- Très lent pour un relevé complet : pour lire des paramètres POS, préférer le back-office web (mêmes paramètres, lisibles en texte).
- Jamais sans accord : vente, encaissement, annulation, tiroir, cash in/out, clôture, reset synchro, mise à jour, suppression, mot de passe / PIN, bouton SAUVER.

## Écran de vente
- Barre du haut : commandes (compteur +), tables/en cours, Choisir client, Liste de prix, Tiroir caisse, Paramètres, Fermer.
- Gauche : catégories (matrice). Centre : articles. Droite : pavé numérique, ticket, À emporter / Livraison.
- Bas : Chercher, Quantité, Prix, Remise, Propositions, Autres actions.
- **Autres actions** : Vente (annuler toutes les lignes, annuler ticket, ouvrir tiroir caisse, réimprimer bons de préparation) · Client et fidélité (adresse de livraison) · Mouvements (entrée cash, cash out, retour articles) · Transferts et stock (rentrée et sortie de stock, transfert/réappro, dashboard des transferts) · Options en haut : vue par rang, articles groupés, lignes annulées, process en cours.
- Barre d'état en bas : n° POS – nom ([MASQUÉ] – [environnement de test]), Wi-Fi, IP, Android, version, drapeau langue, statuts FDM/synchro, heure.

## Menu Paramètres
- **Stats & Synchro** : Tableau de bord · Synchro · Lock · Tracer · Liste des tickets · Liste des stock IN/OUT
- **Articles** : Articles · Matrices · Propositions · Familles (hiérarchies) · Catégories
- **Gestion** : Utilisateurs · Clients · Plan de salle · Postes d'impression · Sorties · Layout d'impression · Rang · Remise · Raison remise · Raison de retour · Paiement libre · Unités de mesure · Consommations · Filtres
- **Paramètres** : Pos · Magasin · Entité · Journal · Licence
- **Outils** : Logs · URL · Mises à jour
- En bas : utilisateur connecté (compte autorisé).

### Synchro
- Bouton « Téléchargement différentiel » ; « Reset date synchro… » (ne pas utiliser sans accord).
- Une tuile par donnée avec compteur, date de dernière synchro, flèche download et badge upload en attente (ex. « 0 ↑ ») : clients, règles panier, genres, fonts, matrices, articles, catégories, familles, listes de prix, utilisateurs, gestion de caisse, ventes, raisons remise, remises, raisons retour, allergènes, filtres, propositions, postes d'impression, store printers, POS, print layouts…
- Caisse de test : 23 articles, 4 matrices, 3 listes de prix, 4 utilisateurs, 6 clients, 5 propositions, 2 postes d'impression, 1 store printer, 14 allergènes, 41 ventes, 10 gestion de caisse, 0 upload en attente.

## Paramètres > Pos
Titre : « Pos ([MASQUÉ]) – Template de Matrice : Restomax POS (5518) ». Champ de recherche « Rechercher options dans Pos… » (utile pour trouver un paramètre). Bouton **SAUVER** en bas à droite. Sections repliables :
Configuration du POS · Matrice · Imprimante ticket · Imprimante ticket résumé commande · Imprimante d'étiquettes · Imprimante d'étiquettes avec DLC · Affichage client · Affichage client Sunmi · Lecteur Eid · Lecteur NFC · Balance Aviator 7000 · Zebra scanner barcode · (suite éventuelle à relever)

### Configuration du POS (valeurs de la caisse de test)
| Paramètre | Valeur |
|---|---|
| Layout (Changer l'affichage) | TABLETLANDSCAPE |
| Theme | Light / **Dark** |
| Journal ID | [MASQUÉ] — bouton **Installation FDM** à côté |
| Proforma journal ID | [MASQUÉ] |
| Langue par défaut | Français |
| Consommations | Livraison et à emporter |
| Mode de gestion des lignes | Rank |
| Retourner à l'écran de login après une vente ? | Non |
| Upload auto vente ? | Oui |
| Download auto au démarrage ? | Oui |
| Activer le module de commandes | Oui |
| Download des commandes | Non |
| Afficher bouton connexion avec code PIN | Oui |
| Activer la sélection multiple d'articles | Non |
| Notification pour nouvelle commande | Bottom card with sound |
| Imprimer commandes téléchargées | Non |
| Impression ticket de préparation à partir de la commande téléchargée | Non |
| Activer la création des tuiles Kitchen | Oui |
| Activer la création des tuiles Kitchen au téléchargement de la commande | Non |
| Utiliser les horaires de production kitchen | Non |
| Transfert auto des commandes payées téléchargées | Non |
| Transfert automatique des commandes non payées en préparation | Non |
| Notification pour nouveau transfert de magasin | Bottom card with sound |
| Cacher menu gauche login sur coté ? | Non |
| Numéro appel client simple (1-99) | Non |
| Regrouper article identique sur ticket envois cuisine ? | Oui (+ lien vers layout d'impression pour personnaliser les bons) |
| Regrouper article identique au pointage ? | Non |
| Vue en mode regroupé | Oui |
| Groupé par | Rang |
| Afficher la sélection des vues dans le panier | Oui |
| Compteur fermeture écran paiement | Oui |
| Délais fermeture (Sec) | 5 |
| Prefix numéro de commande | (vide) |
| Check file permission | bouton |
| Zip backups | Oui |
| Sale log file | Non |
| Résultat historique client (Top x) | 200 |
| Montrer lignes annulées | Non |
| Supprimer les rangs sur les commandes à livrer | Non |
| Comportement propositions – max atteint | Aucun |
| Afficher le clavier des quantités | À gauche du panier |
| Afficher le bouton proforma sur le panier | Oui |
| Client request timeout (sec) | 30 |
| Vue rang/séparation optimisée | Non |
| Afficher la sélection de lignes au changement d'ordre de ligne | Non |

Chaque paramètre a une bulle « ? » d'aide.

### Matrice
| Paramètre | Valeur |
|---|---|
| Couleur | Dark |
| Son bouton matrice | Aucun |
| Taille bouton sélection de matrice | Grand |
| Bouton de matrice – taille du texte | Normal |
| Bouton de matrice – max lignes texte | 3 |
| Un mot peut être coupé en 2 lignes ? | Non |

### Imprimante d'étiquettes avec DLC
Champs : Active (non) · Adresse IP (vide) + bouton « imprimer » (test) · Port **9100** + bouton « discover » (recherche réseau) · Modèle d'imprimante · Largeur de l'étiquette 80 · Hauteur 0 · Espacement (GAP) 3.
Les autres sections imprimante (ticket, résumé commande, étiquettes) ont a priori la même structure (IP, port, test, modèle) : à confirmer.

## À relever ensuite (de préférence via le back-office web)
Imprimante ticket, Imprimante ticket résumé commande, Imprimante d'étiquettes, Affichage client, Affichage client Sunmi, Lecteur Eid, Lecteur NFC, Balance Aviator 7000, Zebra scanner barcode ; Magasin, Entité, Journal, Licence, Logs, URL, Mises à jour, Postes d'impression, Layout d'impression, Tableau de bord.
