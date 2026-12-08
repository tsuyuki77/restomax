# Base de connaissances Odoo Restomax – résumé support (lu le 30/11/2026)

Source : https://restomax.odoo.com/odoo/knowledge (283 articles, workspace « 🧠 Restomax Knowledge Base »). Lu en entier : branches Support, Caisse, Ticket, Utilisateurs, Rapport, Kiosk, Plan de table, Click&Collect (Support), Customer Experience, Onboarding & Install, Boîte noire/FDM, Config Devices, Vivawallet, WorldLine, Glory, RDM, carte, Peppol. Pas encore lu : Product, App/Click & Collect (produit), Integrations (HubRise, Deliverect produit…), Book, Sales/Marketing, Revenue, People, Developer's How-To.
⚠️ La KB contient des mots de passe / codes d'accès (terminaux, routeurs, comptes). Ne jamais les recopier ici ni dans un mail : aller les lire dans la KB si besoin.

## Back-office / caisse App (Restomax / Plug&Pos)
- Toujours, après une modif BOW : **synchroniser la configuration vers la caisse** (et souvent redémarrer l'app) sinon rien n'est appliqué.
- **Listes de prix** (art. 418) : créer dans BOW > Listes de prix (règle de remise ou prix manuels). Association aux articles : méthode recommandée **via RDM** ; Tools > Affectation par lot annoncé comme corrigé/opérationnel mais a renvoyé une erreur 400 le 27/11 sur organisation de démonstration. Tester en caisse après sync + redémarrage.
- **Cashless** (art. 326) : 1) activer l'option dans le **journal** ; 2) BOW > Clients > Finance & comptabilité > Wallet cashless (ou sur la caisse dans la fiche client) ; 3) sur la caisse, activer le cashless et ajouter un **code-barres** créé au préalable ; 4) reboot caisse ; 5) sélectionner le client > Autres actions > Recharger cashless. Au paiement : bouton « Utiliser cashless ».
- **Lier des propositions** : Settings > Tools > Lier des propositions (catégorie, articles, propositions + ordre).
- **Ventilation de TVA sur propositions** : fiche article > Propositions > activer, puis sync.
- **Menus** : il faut des **rangs** existants ; activer Menu dans l'onglet Rang de l'article sur la caisse, puis client de démonstrationon du menu (propositions par rang). La suite de la config menu se fait sur la tablette.
- **Droits utilisateurs** : Settings > POS > Utilisateur > Modèles. Pointage nécessite le **registre national** dans la fiche utilisateur si FDM.
- **Envoi du Z / clôture par mail** : Paramètres > POS > Clôture (ou gestion de caisse) > activer l'envoi + adresses, puis sync.
- **Entête / pied de ticket** : Settings > Store. **Logo ticket** : via RDM, fiche du store (PNG ~150-350 px).
- **Ticket séparé par article** : BOW, article > générer une tâche.
- **Réimpression** : seulement depuis la caisse ; en mode FDM, pas de duplicata TVA (illégal) ; sans FDM duplicata possible via Tiroir caisse.
- **Réencaissement** (changer cash → carte après coup) : Tiroir caisse > ticket > Réencaissement > nouveau mode de paiement (annule et recrée le ticket).
- **Paiement passé sur le Bancontact mais pas sur la caisse** : addition de la table > Admin > délier le Bancontact > relancer le paiement.
- **Proforma** : seulement sur la caisse (Paramètres > POS > configuration du POS). **Clavier de quantité** : même endroit.
- **Stock** : activer stock LOCAL dans Magasin + « Affichage du stock » dans la matrice + gestion de stock dans chaque article ; corrections via Autres actions.
- **Article caution** : sur la caisse, appui long sur le bouton > Éditer l'article > type Caution.
- **Voucher / chèque cadeau** : Autres actions > Vente chèque cadeau (validité 1 an, ticket code-barres) ; utilisation : Autres actions > Utiliser voucher ; solde : Vérifier solde voucher. Pas de TVA à l'achat (moyen de paiement), pas de facture TVA ; proposer un reçu non fiscal.
- **FDJ / loterie** : pas une vente ; option : touche « gain client » prix variable TVA 0 % (négatif) + « paiement FDJ » dans une hiérarchie dédiée, total doit revenir à 0.
- **Joyn** : config compte Joyn dans le magasin, points ou % dans l'entité ; QR Joyn imprimé si articles fidélité sans réduction.
- **Module de facturation** : via RDM (droits Commercial/Ventes, journal de facturation, layout 188).
- **Peppol** : B2B uniquement, n° TVA obligatoire ; activer l'intégration (Settings > Intégrations, données société + IBAN/BIC) puis Peppol dans la fiche client (Finance). Envoi via Scrada ; facture envoyée = verrouillée. Sans Peppol : envoi par mail. Bouton RDM pour vérifier en masse les clients Peppol d'une orga.
- **Contrôle anti-vol** : Dashboard > Contrôle anti-vol > Tracer lines (annulations de lignes par utilisateur).
- **Rapport par mode de paiement/jour toutes caisses** : Dashboard > Ventes > vue journalière.
- **Time out inactivité** : Settings > POS > Table. **Kiosk vidéo** : Settings > Store > Media (MP4, 200 Mo max).
- **Kiosk Slave** : ajouter une caisse, licence Master encodée d'abord, type Kiosk > Kiosk Slave (Client), pointer l'IP du Master port 6000 ; erreur de sync → redémarrer Master puis Slave.
- **Slave/Master** : même version d'app obligatoire (MAJ Play Store).
- **Économie d'énergie (lag)** : retirer les restrictions batterie de l'app Restomax.
- **Sunmi affichage décalé** : Paramètres Android > Affichage > Taille minimum.
- **iPad** : IP manuelle, désactiver « Limiter le suivi de l'adresse IP », DNS manuel obligatoire.
- **Licence bloquée** : activer la licence dans la page de démarrage du BOW (démonstration).
- **Import RDM** : lancer RDM, clic droit sur le client > Lancer en tant qu'administrateur > Paramètres > Entité > import.
- **Deliverect** : compte/store créé par Deliverect ; POS Location ID = n° de store ; dans RDM remplir Store Location ID et associer les articles (onglet Deliverect).
- **Click & Collect** : activer dans l'organisation > Customisation (template) > Point de vente (storefront) ; DNS : A record « order » + TXT de validation ; webhook Vivawallet pour les paiements C&C ; activer le téléchargement auto des commandes (Settings > POS) + « télécharger avant clôture » (store), puis sync ; Slogan/Description = SEO. Outil QR codes tables (fichier Excel, format Axxx/Bxxx).
- **App mobile client** : mail type pour demander nom, langues, mots-clés, icône 512, graphique 1024×500, splash 1024, descriptions, et compte Apple Developer au nom de la société (ajouter un utilisateur Restomax).

## Matériel / réseau
- Ports à ouvrir (App) : ws-pos-02.plugandpos.com, activate.restomax.com, stockage Azure (80/443 + autres) ; Classic : 3050, 3051, 4899.
- **Terminal Worldline Yomani** : caisse IP fixe (ex. 192.168.1.100), POS > terminal type Yomani port 9000 ; terminal : protocole ECR = CTEP, config caisse TCP/IP avec l'IP de la caisse, port 9000, SSL non.
- **Viva PAX A35** : Ethernet DHCP, app Viva Wallet POS, Support ECR/ERP actif ; test 1 €.
- **Loyaltek** : Transhandler new-th.loyaltek.com port 5000 TLS1.2 ; n° de série dans la config terminal Restomax.
- **Imprimante étiquettes** : TSC T200 203 DPI, IP fixe, POS > Imprimante étiquette ; formats 57-32-3 ou 76-51-3 ; calibrage Media > Calibration ; DLC via onglet DLC.
- **Balance** (Ohaus Aviator 7000 via MOXA) : réglages 18=3, 19=2, 20=6 ; article à poids + lien balance.
- **Glory / Cashdro / buzzers Catel / Mifare** : procédures dans Config Devices (codes dans la KB).
- **Standards réseau** : routeur ER605, SSID = RMAX + n° projet. Comptes standards : Google/Apple par client « RMAX + store ID », TeamViewer host, nommage « PnP – storeID – Nom », appareils « Nom - MASTER1 / SLAVE1 / KITCHEN1… ». Partner code Restomax pour créer une orga.

## Boîte noire / FDM / fiscal
- Obligation SCE si > 25 000 € HTVA/an de repas consommés sur place (hors boissons, emporter, activités annexes), par établissement. Sur place = 12 % (nourriture) / 21 % (boissons) ; emporter/livraison = 6 % ou 21 %.
- SCE = caisse certifiée + FDM + carte VSC (SPF Finances). Enregistrement sur geregistreerdkassasysteem.be : rôle fabricant (Advensys pour App, modèle BEAS ; Restomax pour Classic, BRES) puis rôle distributeur Restomax (livraison avec n° TVA + **n° d'établissement BCE**, cause n°1 d'échec).
- Carte VSC + PIN envoyés en recommandé au **siège social**, ~10 jours (KB Install FDM : 2 à 4 semaines) → à anticiper dans le planning.
- Install FDM App : vérifier FDM sur la licence (BOW > Activer), discover port 5555 (MOXA), POS > configuration > install FDM > PIN carte ; **registre national obligatoire** pour chaque utilisateur sinon plus de pointage.
- Changement de société FDM 2.0 : Initialisation > Paramètres ; sinon Paramètres > Liste tâches > tâche d'installation ; URL d'init https://public.gks2-0.be/init.
- Rapport Z : NS (ventes signées, fiscales), PS (proforma, non fiscales), NR (remboursements signés), PR (retours non signés). Ne jamais utiliser PS/PR en compta.
- Contrôle fiscal : le client doit fournir détail des caisses, contrat terminaux de paiement, document d'identification de la boîte noire, date d'activation.
- Remboursement d'un article d'un menu : prix au prorata (coef = prix menu ÷ somme des prix des composants).

## Méthodologie installation (Customer Experience)
- Pas de projet sans acompte ; ~10 jours ouvrables après réception des données (carte, photos) ; pas d'installation le vendredi sauf suivi garanti ; prérequis client : internet stable, 2 câbles réseau + 4 prises par poste.
- Rôles : Sales (transmet, prérequis), Coach (faisabilité, délais), POS Experience Designer (responsable du projet 2 semaines après install, suivi proactif).
- Formation : encaisser/clôturer, corriger, gérer produits et plan de table, lire les rapports. Suivi J+1 après le premier service.
- **Success pack** : minimum 2 h = 180 € (90 €/h) ; formation possible aux bureaux de Wavre ; e-learning sur le site et YouTube ; formation à distance déconseillée.

## Garde / support
- Softphone : entrer en garde *21 + groupe, sortir *22 + groupe ; groupes Classic 6, App (PnP) 12. Horaires de garde : App 7h-23h, Classic 9h-1h.
- Restomax Classic : commandes restocmd (/INFO, /GDRIVELIST, /GDRIVERESTORE, /REBUILD…), EOL via restocmd /eol, export DB Classic vers BOW (requête SQL), install rmxFDM (/install /createini /createdata /createconfig /listen /start /status), restauration Ghost, badge USB en COM.
