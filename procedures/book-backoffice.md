# Restomax Book (réservations) dans le back-office (relevé le 03/12/2026 sur organisation de démonstration)

Lecture seule. Menu Booking (sélecteur de store en haut du menu, à choisir d'abord) :
| Écran | URL | Rôle |
|---|---|---|
| Planning | /fr/booking/planning | Vue des réservations par jour |
| Réservations | /fr/booking/reservations | Liste du jour, boutons « + Réservation » et « Walk-in », filtres de statut : Demandé / Confirmé / Arrivé / Installé, bouton Fermer (jour) |
| Timeline | /fr/booking/timeline | Vue chronologique par table |
| Tables groupées | /fr/booking/tables | Regroupement de tables |
| Paramétrage | /fr/booking/settings | Configuration par store (« Ajouter un magasin » pour activer Book sur un store) |
| Customisation | (thèmes partagés avec le Click & Collect) | Modèle de branding du widget |
| Profils de paiement | /fr/payment-providers | Viva Wallet pour la pré-autorisation |

## Paramétrage d'un store : 8 onglets
1. **Général** : actif ; nom du restaurant FR/NL/EN ; informations du restaurant FR/NL/EN ; email de contact (gestion des réservations) ; téléphone ; adresse ; modèle de branding (thème) ; langue par défaut ; logos carré 1024×1024 et rectangle 2048×1024 ; couleur de fond des logos ; Google Tag Manager (GTM-XXXX) ; « Supprimer » l'outil de réservation (⚠️ ne jamais cliquer sans accord).
2. **Paiement** : pré-autorisation de carte à la réservation (ON/OFF) ; calcul par personne ou frais fixes ; montant ; devise ; profil de paiement **Viva Wallet** ; ignorer pour la liste d'attente ; aperçu (ex. 4 personnes = x €).
3. **Créneaux** : intervalle entre créneaux (min) ; durée par défaut d'une réservation (hh:mm) ; minimum de jours / de temps à l'avance ; maximum de jours à l'avance ; afficher les zones disponibles du plan de salle ; message général d'indisponibilité et message « aujourd'hui impossible » FR/NL/EN.
4. **Services** : utiliser des services (petit-déj, lunch, dîner…) ; créer des services (plage par défaut 08:00-20:00, intervalle 15) avec limite d'hôtes ; périodes par jour (lundi → dimanche) = seules périodes où l'on accepte des réservations.
5. **Guests** : nombre minimum / maximum d'hôtes par réservation ; message si dépassement FR/NL/EN.
6. **Réservation** : attribution automatique d'une table (Manuel / auto) ; autoriser annulation/modification par le client + délai ; statut par défaut (Confirmé) ; liste d'attente ; message d'information (allergènes…), message si complet, message de confirmation FR/NL/EN ; heure + texte de l'email de rappel ; notification et rappel **WhatsApp** + délai.
7. **Notifications** : envoyer au restaurant les emails de nouvelle réservation et de changement de statut.
8. **Accueil & Widget** : domaine de la page de réservation (+ Vérifier) ; domaine généré automatiquement ; **code widget** à coller dans le `<head>` du site du client (`window.RestomaxBook = { storeUid: '<UID du store>' }` + script injecteur).
Boutons : Annuler / Enregistrer.

## Côté caisse
POS > Book / Réservations : « Notification de réservation pour les jours à venir » (ex. Seulement aujourd'hui). Les réservations se voient sur le POS (plan de salle).

## Ce que Claude peut faire
Lire / vérifier la config Book d'un client ; sur demande explicite : activer Book sur un store, régler créneaux, services, nb d'hôtes, messages, rappels, notifications, pré-autorisation Viva, et fournir le code widget au client. Jamais « Supprimer » ni Enregistrer sans accord.
