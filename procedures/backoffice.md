# Back-office Restomax (backoffice.restomax.com) – procédure testée le 27/11/2026 sur organisation de démonstration (org démo du responsable, "Connecté en tant que Admin [MASQUÉ]")

Accès : ouvrir https://backoffice.restomax.com/fr/... dans un onglet Claude (session Chrome du responsable). Ne JAMAIS cliquer "Envoyer la configuration" sans accord explicite du responsable (pousse vers les caisses).

## Outils de masse (conseil du responsable, à privilégier) : Paramètres > Tools (/fr/tools)
- Affectation par lot (/fr/tools/batch-assign) : onglets Articles / Hiérarchies / Listes de prix. Cocher les articles, cocher le champ à modifier (Unités Kitchen, Hiérarchie, Deliverect, TVA sur place, TVA à emporter) puis Exécuter. Onglet "Listes de prix" = attribuer une liste de prix (ex. happy hour) en masse.
- Aussi : Liens imprimantes, Liens propositions (lier une proposition à plusieurs articles), Liens rangs, Liens templates de matrices, Association des layouts aux imprimantes, Imports rapides, import Lightspeed.

## Article (Articles > Nouvel article)
- Remplir FR, NL ET EN (sinon erreur "Un nom d'article est nécessaire").
- Famille (hiérarchie) : liste déroulante (organisation de démonstration : PETIT DEJ, SNACK, SOFTS).
- Prix de vente TVAC : séparateur virgule ("0,80" ; "0.8" donne 8,00).
- TVA sur place / à emporter : listes 21 / 12 / 6 / 0 %. Nourriture : 12 % / 6 %.
- "Enregistrer" puis "Dupliquer" pour créer vite des variantes (renommer les 3 langues + changer le prix).

## Proposition (Articles > Propositions > Nouvelle proposition)
- Nom FR/NL/EN, Type de quantité (Single select = un seul choix), "Récupérer prix" ON = le supplément est facturé, "Obligatoire" si le choix est forcé.
- Section Articles > "Ajouter un produit" > bouton Ajouter sur chaque article.
- Lier à un article : fiche article > section Propositions > "Ouverture automatique" ON (la caisse ouvre le choix) + "Proposition à ajouter". En masse : Tools > Liens propositions.

## Matrice (écran caisse) : Articles > Matrices > icône grille du template (ex. "Restomax POS")
- "Nouvelle matrice" = nouvel onglet/page de boutons (nom FR/NL/EN, 4x4 par défaut).
- Le glisser-déposer ne marche pas via Claude : filtrer les articles à droite (Rechercher) puis "Remplir" > "Ligne par ligne", puis "Enregistrer".

## Liste de prix avec remise sur tout (ex. client -30 %)
- Articles > Listes de prix > Nouvelle : nom FR/NL/EN, Mode TVAC, "Remise calculée (%)" = 30 (remise sur les prix des articles ; "Remise par défaut" = remise ligne de vente). Sauver, puis "Vérifier les articles" > tout cocher > "Appliquer la remise" > "Oui, je mets à jour mes prix" (ne change que les prix de cette liste).

## Happy hour (2 étapes, sinon ça ne fonctionne pas)
1. Articles > Listes de prix > Nouvelle liste : nom FR/NL/EN, Mode TVAC, section Happy Hour > "Utilisée pour les Happy Hours" ON (irréversible). Prix par article : fiche article > Prix > "Listes de prix Happy Hours" > Prix TVAC (ou en masse via Tools > Affectation par lot > Listes de prix).
2. Marketing > Happy hours > Nouveau happy hour : Nom, Store, Liste de prix, Horaire (jours + "Toute la journée" OFF + heures), Canaux.

## Client (Clients > Nouveau client B2C / B2B)
- Prénom, Nom ; section "Finance & comptabilité" : Liste de prix, "Wallet cashless" ON pour le cashless, Compte ouvert, Facture, etc.

## Utilisateurs / modèles de droits : Paramètres > Utilisateurs (/fr/global-users), onglet Modèles > Nouveau template (part d'un modèle d'origine : ETUDIANT / STAFF / MANAGER), puis section Permissions.

## Monnayeur Glory → "Gérer la caisse" (demande du responsable, 30/11/2026, client client de démonstration)
- Paramètres > Organisation > onglet POS (/fr/pos) : avec tous les stores cochés dans le sélecteur du haut, la liste montre tous les postes avec la colonne Store (pas besoin de faire store par store). Le sélecteur est partagé avec la session du responsable : vérifier qu'il y a bien tous les postes (48 chez client de démonstration) avant de chercher un ID, sinon recharger /fr/pos.
- Pour chaque caisse MASTER puis SLAVE : crayon (pas l'icône verte = matrices) > onglet Matériel > Monnayeurs. Glory sélectionné → onglet Paramètres > Clôture > "Gérer la caisse" ON, mode Variable, "Sauver et fermer". Cashdro / Aucun → Annuler, suivant.
- PIÈGE : après activation de "Gérer la caisse", le mode par défaut varie (souvent Variable, parfois Fixe avec Montant 0). Zoomer : si Variable est déjà en surbrillance, NE PAS recliquer (ça le désélectionne → erreur "Null object cannot be converted to a value type") ; si Fixe est en surbrillance, cliquer Variable.
- Résultat MASTER (30/11) : activé sur MOLTO DELTA SHOP, COSY BORDET SHOP, CANTINA ST JEAN ; déjà actif (Glory) sur MOLTO DELTA BRASSERIE, COSY ST PIERRE, COSY BRUGMANN HORTA ; Cashdro : FABIOLA, MOLTO ST ANNE, MOLTO BRAINE ; Aucun : COSY BORDET BRASSERIE.
- Résultat SLAVE (30/11) : activé sur MOLTO DELTA BRASSERIE SLAVE1 (Fixe par défaut → Variable) ; déjà actifs en Variable (Glory) : MOLTO DELTA SHOP SLAVE4 à 1, COSY SHOP BORDET SLAVE 2 et 1, COSY ST PIERRE, CANTINA ST JEAN, COSY BRUGMANN HORTA ; Cashdro : FABIOLA SLAVE1, MOLTO BRAINE SLAVE1.
- Configuration non envoyée aux caisses.

## Réalisé le 27/11 sur organisation de démonstration (test)
- Articles FRITES PETITE 3,00 / MOYENNE 3,50 / GRANDE 4,00 (SNACK, 12/6 %), MAYONNAISE et KETCHUP 0,80 ; proposition SAUCE (#84955) liée aux 3 frites ; matrice FRITES dans le template Restomax POS.
- Liste de prix HAPPY HOUR FRITES (#2809, -50 % : 1,50 / 1,75 / 2,00) + happy hour #402 vendredi 12h00-14h00.
- Liste de prix CLIENT -30% (remise calculée 30 %, appliquée aux 13 articles) ; client B2C "le responsable Test" avec Wallet cashless ON et liste CLIENT -30%.
- Template "Responsable" : annulé à la demande du responsable.
- Configuration non envoyée aux caisses.

## Imports rapides (Paramètres > Tools > Imports rapides, appris le 07/12/2026 – Piccolo Padrino)
- Articles > « Nouvel import rapide » : Entités (cocher l'entité), Fichier d'import (Excel au format du template), Validation, puis Import (« Lancer l'import des données »).
- Template : Template_Import_Article_BOW.xlsx (colonnes ID, active, name_fr/nl/en, reference, barcode, level1 (hiérarchie), vat_rate, vat_rate_takeaway, price_vat_included, description_fr/nl/en, purchase_price, category1, stock, net_weight, ask_weight, sale_quantity_decimal).
- Plus rapide : partir de l'**Export de données** (même format). active = « yes »/« no », TVA en décimal (0.21). Une ligne avec ID = mise à jour de l'article ; sans ID = création.
- Remplacer une carte : 1) désactiver les anciens articles (export filtré, active = no) ; 2) importer les nouveaux ; 3) matrices ; 4) « Envoyer la configuration » avec accord.
- Garder les noms au plus près de la carte du client.

## Matrices (appris le 07/12/2026)
- Articles > Matrices > icône grille du template. Changer de matrice demande d'enregistrer la matrice en cours.
- Placer un article précis : cliquer l'article dans la liste de droite (filtre Hiérarchie) puis cliquer la case vide (la sélection passe à l'article suivant). « Remplir » > « Ligne par ligne » remplit dans l'ordre de la liste.
- Retirer un bouton : corbeille (pas de confirmation). « Vider la matrice » demande « Really empty ? ».
- Couleur d'un bouton : engrenage > Color (red, orange, gold, yellow, green field, green emerald, blue sky, blue royal, purple, coal, steel, steel half tone, silver, pumpkin, pink) > Valider.
- « Retirer la matrice » = délier la matrice du template ; supprimer ensuite son bouton-lien dans la matrice parente.
- Convention vins : verre à côté de la bouteille, ordre alphabétique.

## Recettes et ingrédients (appris le 07/12/2026 sur organisation de démonstration)
- Activer : Articles > Recettes > « Activer les recettes » (crée un magasin et un journal PRODUCTION).
- Ingrédient = article marqué ingrédient, sur aucune matrice : nom, prix d'achat HTVA, unité, entité, allergènes. Sans prix d'achat, la recette est « incomplète ».
- BUG v2.13.5 : l'unité kg / L n'est pas enregistrée (toujours « pièce »). Contournement : prix par kg/L et quantité en fraction (0,25 = 250 g).
- Recette : Nouvelle recette > choisir l'article > Ajouter les ingrédients > quantités par portion > Enregistrer la recette. Objectif 33 % du prix HTVA (×3,03). Classement : Excellent ≤ 28 %, Bon 28-33 %, À surveiller 33-38 %, Trop élevé > 38 %.
