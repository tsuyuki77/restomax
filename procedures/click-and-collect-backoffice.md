# Click & Collect dans le back-office (relevé le 03/12/2026 sur organisation de démonstration)

Exemple relevé : storefront 377 « KDE CLICK AND COLLECT » (organisation de démonstration), thème 512 « KDE - CLICK AND COLLECT », domaines exemple.order.restomax.com et demo-click-and-collect.order.restomax.com. Lecture seule.

## Menu Click & Collect (4 écrans)
| Écran | URL | Rôle |
|---|---|---|
| Point de ventes (storefronts) | /fr/click-and-collect/storefronts | Liste des boutiques en ligne : icône, nom, canaux, magasins, entités, site web |
| Customisation (thèmes) | /fr/branding | Thèmes visuels (couleurs, composants) + Modèles d'email |
| Timeslots (créneaux) | /fr/timeslot | Créneaux de commande par jour et par canal |
| Profils de paiement | /fr/payment-providers | Mollie, Viva Wallet, Yavin |

⚠️ Sur la liste des storefronts, le **bouton rouge** en bout de ligne = **« Fermer les storefronts »** (met tous les magasins hors ligne, plus de commandes). Le crayon (bleu, à gauche) = modifier. Ouvert par erreur le 03/12, annulé sans conséquence.

## Storefront (crayon) : 6 onglets
1. **Général** : nom, entités, branding (thème), logos carré 1024×1024 et rectangle 2048×1024, image de boutique (localisateur), client (commande en invité, connexion avec identifiant client), langues disponibles / par défaut, devise.
2. **Cashless** : Actif.
3. **Canaux** :
   - Paramètres Web : actif, titre / slogan / description FR-NL-EN (SEO), mots-clés, **nom de domaine** (+ bouton Vérifier), nom de domaine généré (*.order.restomax.com), favicon 256×256.
   - Paramètres mobiles : identifiant d'application, schéma d'URL, langue du store, mots-clés, icône 512×512, graphique 1024×500, écran de démarrage 1024×1024, descriptions brève/complète.
   - Android : actif, nom, version minimale, URL store, fichier Firebase .json.
   - iOS : actif, nom, version minimale, URL store, fichier Firebase .plist ; Apple Store (team ID, key ID, issuer ID, clé API) ; connexion Apple.
   - (Mobile : demande des permissions spécifiques, sinon transmettre à la Web Team.)
4. **Magasins** : ajouter un store (ex. organisation de démonstration), infos spécifiques C&C, liste de prix, Fulfilment (À emporter / Sur place / Livraison) + activer le paiement.
5. **Heures d'ouverture** : purement informatives (ex. KDE : lundi-vendredi 08:00-20:00, week-end fermé).
6. **Analytics/Tracking** : Google Analytics, Google Tag Manager, Facebook app ID + pixel.
Boutons : Annuler / Enregistrer / Enregistrer et fermer.

## Timeslots
Onglets Configuration / Exceptions / Vacances / Agenda. Paramètres : durée du créneau (ex. 15 min), nombre de commandes par créneau, capacité max par commande ; par jour : plages horaires, commandes, capacité, et canaux POS / Click and collect / Kiosk.

## Profils de paiement
« Créer un nouveau profil » : **Mollie** (clé API, activer, profil par défaut), **Viva Wallet** (config auto via Merchant ID du terminal, ou ancienne méthode redirection + webhooks), **Yavin**. Puis sélectionner le profil dans Magasins > Fulfilment.

## Domaine personnalisé (FAQ CRM)
DNS chez le client : A → [IP publique Click & Collect à confirmer] ; TXT asuid.<domaine> → clé de validation (voir FAQ « Configurer un domaine pour Click & Collect ») ; domaine racine : + CNAME www. Puis saisir le domaine dans Canaux > Web et Enregistrer (erreur = DNS pas encore correct).

## Côté caisse (rappel)
Téléchargement auto des commandes (POS > Commandes) + « télécharger avant clôture » (store), puis synchro.

## Ce que Claude peut faire
Lire et vérifier toute la config d'un storefront (rapide, en texte) ; créer/modifier thème, storefront (onglets Général, Web, Magasins, horaires, tracking), créneaux, profil Mollie/Viva — uniquement sur demande explicite. Ne jamais cliquer « Fermer les storefronts » ni enregistrer sans accord. Ne pas recopier clés API / secrets.
