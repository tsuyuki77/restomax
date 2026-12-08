# BACK-OFFICE WEB : tous les paramètres POS, Store et Entité (relevé le 03/12/2026)

Où : backoffice.restomax.com > Paramètres > Organisation > onglets **POS** / **Stores** / **Entités** > crayon de la ligne. Les sections sont des accordéons ; tout est déjà dans la page (lecture rapide possible par JS : `.pos-edition-dialog .p-accordion-tab` → `.bo-formline`, switch = `.p-inputswitch-checked`, liste = `.p-dropdown-label`).
Fermer avec **Annuler** (jamais Sauver / Envoyer la configuration sans accord).
Exemple relevé : POS [MASQUÉ] « Kob-01 » (borne client de démonstration, Android 4.2.36, layout kiosk portrait), store [MASQUÉ] store de démonstration, entité [MASQUÉ] client de démonstration. Les valeurs sont celles de ce client, la STRUCTURE est la même partout.
Correspondance caisse ↔ BO : la plupart des réglages de « Paramètres > Pos » sur la caisse (Configuration du POS, Matrice, imprimantes, affichage client, balance…) se retrouvent ici sous POS > crayon, répartis en : Layout générale, Tables, Layout matrices, Configuration générale, Paiements, Clôture, Production, Commandes, Book/Réservations, Informations techniques, Licenses, Freedelity, Kiosk, Autres (Bonsai, Click&collect, File d'attente), Fonctionnalités BETA ; onglet **Matériel** : Imprimante ticket, étiquettes, étiquettes DLC, résumé de commande, Affichage client, Lecteur Eid, **Monnayeurs**, Lecteur NFC, Balance Aviator 7000, **Configuration terminal de paiement**, Options pocket hors ligne, Autres.

Points utiles repérés :
- Ports par défaut : imprimantes **9100**, affichage client **6001**, balance Aviator **5555**, Freedelity **9005**, terminal **Yomani 9000**.
- Arrondi espèces : réglage **Entité > client de démonstrationon de l'arrondi** (ON chez client de démonstration).
- Email du rapport Z : POS > Clôture « Email rapport Z » et Store > Clôture « Email rapport Z » / « Email factures ».
- Clôture auto : Store > Clôture « Activer la clôture automatique » + heure.
- Gérer la caisse (monnayeur) : POS > Clôture « Gérer la caisse » + Montant (voir procedure-backoffice.md pour Glory).
- Le code PIN admin du store est dans Store > Configuration générale : ne jamais le recopier.

# POS

## Layout générale
- Layout : [kiosk portrait]
- Theme : [Light]
- Retourner à l'écran de login après une vente? : off
- Activer la sélection multiple d'articles : off
- Cacher menu gauche login sur coté ? : off
- Regrouper article identique sur ticket envois cuisine ? : ON
- Groupé par : [Rang]
- Afficher la sélection des vues dans le panier : ON
- Montrer lignes annulées : off
- Comportement propositions - max atteint : [Aucun]
- Afficher le clavier des quantités : [A gauche du panier]
- Mode mobile? : off
- Revenir sur le plan de salle ? : off
- Demander le nombre de couvert au changement de table ? : off
- Time-out d'inactivité sur une table (minutes) : "30"
- Délai de rafraîchissement du plan de salle (minutes) : "0"

## Layout matrices
- Couleur : [Dark] · Son bouton matrice : [None] · Taille bouton sélection de matrice : [Grand] · Taille du texte : [Normal] · Max lignes texte : [3] · Un mot peut être coupé en 2 lignes ? : off · Sauver les matrices pour les POS : off

## Configuration générale
- Langue par défaut : [Français] · Consommations · Upload auto vente ? : ON · Download auto au démarrage ? : ON · Afficher bouton connexion avec code PIN : ON · Notification pour nouveau transfert de magasin · Numéro appel client simple (1-99) : off · Compteur fermeture écran paiement : ON · Délais fermeture (Sec) : "3" · Résultat historique client (Top x) : "200" · Redirection automatique sur l'écran de commande après une vente : off

## Paiements
- Activer les paiements : ON · Activer paiements cash : ON · Activer paiements par terminal : ON · Ouverture tiroir caisse après paiements par terminal : off

## Clôture
- Gérer la caisse : off · Montant : "0" · Comptage manuel : off · Impression automatique du rapport Z à la clôture : ON · Email rapport Z · Afficher détail CA sur rapport X et Z : ON · Impression du rapport financier étendu à la clôture de caisse : ON

## Production
- client de démonstrationon des impressions de dispatch dans une file d'impression : off · Mode de gestion des lignes : [Rank] · Activer la création des tuiles Kitchen : off · … au téléchargement de la commande : off · Mode d'affichage : [Kanban] · Limite d'affichage des bons de productions futurs (min) : "0" · Warning temps de production dépassée (min) : "10" · Vue en mode regroupé : ON · Supprimer les rangs sur les commandes à livrer : off · Vue rang/séparation optimisée : off · Regrouper article identique sur ticket envois cuisine : ON

## Commandes
- Module de commande : off · Téléchargement des commandes : off · Notification nouvelle commande : [None] · Imprimer commandes téléchargées : off · Impression ticket de préparation à partir de la commande téléchargée : off · Transfert automatique des commandes payées / non payées en préparation : off · Préfix numéro de commande

## Book / Réservations
- Notification de réservation pour les jours à venir : ON [Seulement aujourd'hui]

## Informations techniques
- Journal · Journal de proforma · Zip backups : ON · Fichier log vente : off · Délais attente client (sec) : [30]

## Licenses
- ID de l'appareil : "[MASQUÉ]" · Nom : "Kob-01" · Code licence : "[MASQUÉ]" · Type de license : [POS Master for android / IOS : Licence / Update / Cloud / Support Std]

## Freedelity
- Adresse IP · Port : "9005"

## Kiosk
- Type d'application : "Kiosk" · Kiosk associé · Activer la recharge cashless · Activer le self-service : ON · Languages · Délai sans activité : "5" · Délai après vente/recharge : "5" · Max erreurs d'impression · Max ventes non uploadées · Écran de maintenance · Primary color · Theme du Kiosk : [Clair] · Logo slideshow · Buzzer order tracking url · Téléchargement media : [Auto au démarrage]
- Textes : page d'identification client, bouton/description « pas de badge », identification optionnelle, avec/sans compte client, compte client obligatoire, nouvelle identification au paiement, page de démarrage self-service, type de consommation, mosaïque, choix de la table, paiement, succès (FR/NL/EN).
- Demander le type de consommation : [Au démarrage] · Identification client : [Désactivé] · Page de menu mosaïque : [Désactivé] · Menu latéral : [Vertical] · Comportement article indisponible : [Désactiver (grisé)] · Matrix item padding : "15" · Rechercher par filtres : off · Afficher les descriptions des articles matrice : off · Layout proposition : [Large - étapes au dessus, articles en pleine largeur] · Plan de salle sur place / à emporter : [Désactivé] · Demander le numéro de téléphone : [Désactivé] · Autoriser 'Payer au comptoir' ? : off · Mode d'affichage succès : [Animation imprimante] · Couleurs (menu latéral, footer, vignettes)

## Autres (Bonsai, Click & collect, File d'attente)
- Joyn (mode QR code offline, QR dynamique, API Key, Profile Id), URL de base, Buzzer app, Mollie paiement + API Key, VivaWallet paiements (production mode, Account ID, Merchant ID, API Key, Client ID, Client Secret), expéditeur e-mail, options de commande (autoriser commande, sans paiement, création compte, sans compte, langue, consommation, convives, seulement aujourd'hui, calendrier picking, notes avant paiement FR/EN/NL), type de vue / login, cashless, remboursement, modes table / nom / email / commentaire, son.

## Fonctionnalités BETA
- Utiliser la calibration des dots graphiques : off

# POS – onglet Matériel

## Imprimante ticket
- Actif : ON · Nom : "Ticket Printer" · Adresse IP : "[MASQUÉ]" · Port : "9100" · Modèle : [Epson POS80D] · Layout d'impression · Ouverture auto du tiroir · QrCode · Impression manuelle · Impression voucher manuelle · Envoi automatique des tickets par mail · Tickets sans prix · Montrer détails voucher · Taille titre ticket : [Petit]

## Imprimante d'étiquettes / avec DLC
- Actif · Adresse IP · Port : "9100" · Modèle · Largeur de l'étiquette : "80" · Hauteur : "0" · Espacement (GAP) : "3"

## Imprimante résumé de commande
- Actif · Nom : "Order Printer" · Adresse IP · Port · Modèle · Largeur du papier · Layout d'impression · Impression manuelle

## Affichage client
- Actif · Adresse IP · Port : "6001"

## Lecteur Eid · Monnayeurs (Type de monnayeur : Aucun / Glory / Cashdro) · Lecteur NFC (vérification carte client pour le cashless)

## Balance aviator 7000
- Actif · Adresse IP · Port : "5555" · Popup de confirmation : ON

## Configuration terminal de paiement
- Accepter Edenred/Sodexo : ON · Yomani port : "9000"

## Options pocket hors ligne
- Maximum document en file d'attente : "100" · Vibration : ON · Bip : off

## Autres
- Upload picker : [Upload Webservice] · Adresse IP / Port de la caisse Restomax

# STORE (onglets Paramètres | Divers)

## Informations
- Actif · Ordre · Entité · Langage · Nom FR/EN/NL · N° TVA · Adresse · Code postal · Ville · Pays · Email · Téléphone · Iban · BIC/SWIFT · Note entête · Note pieds

## Configuration générale
- Code pin admin : (masqué, ne jamais recopier) · Moyens de consommation disponibles : [Sur place et à emporter] · Moyen de consommation par défaut · Mode de sélection des moyens de consommation : [BUTTON] · Langue du document · Mode de gestion des stocks : [Local Stock] · Module de transfert de stock : off · Envoi direct en préparation depuis l'écran de commande : ON

## Layout
- X · Z · Résumé des X commandes du

## Vente
- Impression des articles à 0 € · Vendre avec du stock négatif · Client obligatoire sur les ventes · Pointage utilisateur depuis un POS esclave · Lancement automatique du Mix & Match · Notification d'indisponibilité d'article · Notification sonore en cas de scan sans résultat · Blocage de table par utilisateur · Identifiants simplifiés pour commandes et ventes : [4] · Imprimer la remarque sur le ticket final · Autoriser la vente sur le client comptoir : ON · Type d'encodage des menus : [Rang] · Gérer le split des paiements : ON · Capacité de table à 0 couvert · Boutons écran quantité · Interdire la modification des lignes provenant de document externe · Modification du statut du document · Fidélité sur lignes avec remises · Tarif par défaut · Autoriser les ventes avec gestion de caisse ouverte depuis plus de 24h : ON

## Production
- Envoi direct des bons de préparation · Comportement alternatif du bouton ENVOYER · Confirmation d'envoi des bons de préparation : ON · Réclamer suite en mode simplifié · Écran de production : [Aucun] · Liaison kitchenmax · Tâches kitchen depuis cette caisse · Split les tâches kitchen par rang : ON · Temps d'affichage des tâches prêtes

## Clôture
- Email factures · Email rapport Z · Heure d'ouverture · Remonter les ventes avant de pouvoir clôturer : ON · Activer la clôture automatique + heure · Transfert automatique avant clôture · Affichage du montant théorique précédent · Rapports utilisateurs par service

## Commande
- Bouton de commande (journal) · Confirmation lors du transfert en ticket · Éditer les commandes sur différents POS

## Informations techniques
- Archivage automatique des données locales : ON · Durée de conservation : "120" · Module de ventes d'occasion (RETAIL)

## Divers
- Facturation (libellé de la ligne consolidée) · Configuration secondaire (journal de devis) · Taxes et accises · JOYN (référence boutique, clé partenaire, mot de passe) · Kiosk · Click & Collect - Kiosk (langues, temps minimum à l'avance) · SAYL (QR, URL, token) · Email (modèle, sujet, contenu) · Comptabilité (mail comptable) · Avancé (rétention des données, archivage stats et historique)

# ENTITÉ

## Informations
- ID · Actif · Nom · Email · Pays · Devise "EUR (€)" · N° TVA · Iban · BIC/SWIFT · Recherche article automatique : ON · Recherche client automatique : ON · Article TRAVAIL IN / OUT · Article générique comptable · client de démonstrationon de l'arrondi : ON · Forcer prix · Module de régimes TVA avancés · Édition factures caisses · Termes de paiement

## Facturation
- Centraliser la facturation pour l'entité · Émetteur légal (store)

## Kiosk
- Couleur des boutons

## Fidélité
- Programme de fidélité : [Plug & pos] · Type : [Pourcent] · Facteur de conversion Points/€ : "1,0" · Voucher valide après (jours) : "1"
